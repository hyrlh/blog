---
title: WebRTC 接收端 NACK、发送端 PacketHistory 与 RTX 重传
date: 2026-12-27 23:55:00
tags:
  - WebRTC
  - NACK
  - RTX
  - PacketHistory
  - 丢包恢复
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文沿着一条完整的丢包恢复链路分析 WebRTC 的接收端 NACK、发送端 RTP packet history 和 RTX 重传。重点不是只介绍 RTCP NACK 的包格式，而是说明“接收端什么时候认为包丢了、如何延迟或批量发送反馈、发送端如何判断某个包仍可重传、RTX 如何避免重复请求，以及何时转而请求关键帧”。

源码基线为 WebRTC commit `bec03ed3519f28e587be0ba6119a2c153185cf72`。主要证据来自：

- `modules/video_coding/nack_requester.cc`
- `modules/video_coding/nack_requester.h`
- `video/rtp_video_stream_receiver2.cc`
- `modules/rtp_rtcp/source/rtp_packet_history.cc`
- `modules/rtp_rtcp/source/rtp_packet_history.h`
- `modules/rtp_rtcp/source/rtp_sender_egress.cc`
- `modules/rtp_rtcp/source/rtcp_receiver.cc`
- `modules/rtp_rtcp/source/rtcp_packet/nack.cc`

## 1. 文章定位

### 1.1 学习目标

读完本文后，应能回答：

1. WebRTC 接收端如何从 RTP sequence number 间隙推导 NACK。
2. 为什么新包到达时会立即发送一批 NACK，而周期任务还会再次发送。
3. `NackRequester` 如何处理乱序、FEC/RTX 恢复、最大重试和关键帧回退。
4. 发送端 `RtpPacketHistory` 保存什么，为什么受到 RTT 和 pacer pending 状态限制。
5. 原始 RTP 重传与 RTX 封装之间如何衔接。
6. 如何从日志和源码区分“反馈没发出”“反馈发出但历史已清理”和“重传包发出但接收端仍无法解码”。

### 1.2 边界

本文覆盖视频接收链路中的 NACK 和发送端历史缓存。FEC 的恢复算法、拥塞控制、完整的 PLI/FIR 状态机和视频解码参考帧由其他专题展开。NACK 只处理“已经知道缺了某个 sequence number”的反馈，并不能恢复接收端从未观察到的整段 SSRC 切换或不可恢复的关键帧依赖。

## 2. 先看完整数据流

```text
RTP packet(seq=N+2) 到达
        ↓
RtpVideoStreamReceiver2::ReportPacketToNackModule
        ↓
NackRequester::OnReceivedPacket
        ├─ 把 N+1 放进 nack_list_
        ├─ 按序号阈值尝试发送 NACK
        └─ 周期任务按 RTT 再次发送未恢复项
                ↓ RTCP Generic NACK
RTCPReceiver::HandleNack
        ↓
RtpRtcpInterface::OnReceivedNack
        ↓
RtpSenderEgress / RTP sender
        ↓
RtpPacketHistory::GetPacketAndMarkAsPending
        ↓
可选 RTX 封装、进入 pacer、实际发送
        ↓
RtpPacketHistory::OnPacketSent 更新发送时间和重传次数
```

接收端和发送端分别维护自己的状态。接收端保存“哪些序列号疑似缺失、已经请求了几次、何时允许下一次请求”，发送端保存“哪些原始媒体包仍可取出、是否在 pacer 中、距离上次发送是否已经超过 RTT 保护窗口”。

## 3. 接收端 NACK 的状态机

### 3.1 创建条件

`RtpVideoStreamReceiver2::MaybeConstructNackModule` 在 `config_.rtp.nack.rtp_history_ms != 0` 时创建 `NackRequester`。创建 NACK 模块后，接收统计的最大乱序阈值被设置为 `kMaxPacketAgeToNack`，当前源码中的值为 450 个 RTP 包。

```cpp
if (nack.rtp_history_ms == 0)
  return nullptr;
return std::make_unique<NackRequester>(...);
```

源码中有 TODO，说明 `rtp_history_ms` 目前并没有直接传入 NACK 模块。因此配置字段表示启用意图，但实际丢包年龄限制还受 `NackRequester` 内部常量和接收器配置影响。阅读新版本时不能假定这个 TODO 永久存在。

### 3.2 首包初始化

第一次收到包时，`newest_seq_num_` 直接设置为当前 sequence number，NACK 列表为空。首包不能证明之前的序列号丢失，因为接收器没有更早的观察点。

```text
initialized_ = false
收到 seq=100
    → newest_seq_num_=100
    → initialized_=true
    → 不发送 NACK
```

### 3.3 乱序包到达

如果新到达的包序列号落在 `newest_seq_num_` 之前，`AheadOf(newest_seq_num_, seq_num)` 为真，代码把它视为乱序到达的旧包。若这个序列号已在 `nack_list_`，它会被移除，并返回该包此前发送过的 NACK 次数。

这一步有两个作用：

- 让迟到包抵消等待中的 NACK。
- 通过 `reordering_histogram_` 统计真实乱序距离，为后续 NACK 延迟估计提供样本。

因此，出现一次 NACK 并不等同于包永久丢失。NACK 只是对“当前观察窗口中尚未到达”的推测。

### 3.4 前向跳跃和缺口创建

当收到比 `newest_seq_num_` 更新的包时，`AddPacketsToNack(newest_seq_num_ + 1, seq_num)` 会把中间所有序列号加入 NACK 候选。例如：

```text
已收到 100
收到 103
推断缺口 101、102
```

每个 `NackInfo` 保存：

- `seq_num`
- `send_at_seq_num`
- `sent_at_time`
- `retries`

`send_at_seq_num` 不是固定的 `seq_num + 1`，而是使用乱序直方图的中位或指定分位估计。这样可以为正常乱序留出少量包到达时间，降低误报。

### 3.5 两种触发时间

`GetNackBatch` 支持两个过滤条件：

- `kSeqNumOnly`：根据收到的新 sequence number 判断等待窗口已到。
- `kTimeOnly`：根据当前时间和 RTT 判断重试时间已到。

新包到达后调用 `GetNackBatch(kSeqNumOnly)`，因此可以把反馈和当前收到的 RTP 事件绑定在一起。`NackPeriodicProcessor` 以固定间隔调用 `ProcessNacks`，通过 `GetNackBatch(kTimeOnly)` 补发仍未恢复的序列号。

```text
新 RTP 包到达
    → 按 sequence number 检查首次 NACK
周期任务
    → 按 RTT 检查重试 NACK
```

NACK 的周期重试不是无限的。达到 `kMaxNackRetries` 后，序列号会从列表移除，避免持续占用状态和反馈带宽。

### 3.6 FEC 或 RTX 已恢复的包

`OnReceivedPacket(seq_num, is_recovered=true)` 会把序列号放入 `recovered_list_`，并阻止后续缺口推导再次发送 NACK。接收端必须把 FEC 或 RTX 恢复结果报告给 NACK 模块，否则恢复成功的包仍可能触发重复反馈。

`RtpVideoStreamReceiver2` 在 `ReportPacketToNackModule` 中把 `rtp_packet.recovered()` 传入模块。恢复包、正常到达包和迟到包的路径因此不同：

```text
FEC/RTX 恢复包
    → recovered_list_
    → 不再对它发送 NACK

正常迟到包
    → 从 nack_list_ 删除
    → 更新乱序统计
```

### 3.7 NACK 列表溢出时请求关键帧

源码限制 NACK 列表大小。当新缺口会让列表超过 `kMaxNackPackets` 时，代码清空 NACK 列表并调用 `keyframe_request_sender_->RequestKeyFrame()`。

这不是简单的内存保护，而是解码可恢复性的判断：大量连续丢包意味着逐包重传可能已经无法在可接受时延内恢复参考帧，重新请求关键帧通常比继续堆积数百个 NACK 更可控。

## 4. RTCP NACK 如何离开接收器

`RtpVideoStreamReceiver2::RtcpFeedbackBuffer` 是网络任务队列上的反馈缓冲器。它把多个 `SendNack` 请求合并到 `nack_sequence_numbers_`，并支持两种行为：

- `buffering_allowed=true`：先缓存，等待当前网络任务合并更多反馈。
- `buffering_allowed=false`：立即刷新，但仍允许把之前缓存的序列号一起发送。

当同时存在关键帧请求和 NACK 时，`SendBufferedRtcpFeedback` 优先发送关键帧请求，并丢弃当前缓冲的 NACK。原因是关键帧可以建立新的解码参考，继续发送旧的逐包重传请求收益较低。

## 5. RTCP 接收端如何分派 NACK

发送方收到 RTCP 后，`RTCPReceiver::HandleNack` 解析 `rtcp::Nack`，检查：

- 本地是否处于 receiver-only 模式。
- NACK 的 media SSRC 是否对应本地发送流。
- packet IDs 是否为空。

有效序列号会被放入 `packet_information->nack_sequence_numbers`，同时更新 NACK 统计。复合 RTCP 包解析结束后，`RTCPReceiver` 调用 `rtp_rtcp_->OnReceivedNack(...)`，把反馈交给发送路径。

这里的关键边界是 SSRC。一个会话中可能有主媒体 SSRC、RTX SSRC、FEC SSRC 和多个 simulcast SSRC。NACK 的 media SSRC 必须能映射到正确的发送流，否则“RTCP 包已收到”仍不会产生重传。

## 6. 发送端 RtpPacketHistory 保存什么

### 6.1 存储模式

`RtpPacketHistory` 有两种模式：

- `kDisabled`：完全不保存包。
- `kStoreAndCull`：保存一定容量，并根据时间、RTT 和确认状态清理。

最大容量是 9600 个包。实际容量由发送器配置决定。启用 history 并不代表所有 RTP 包都会保存，只有媒体包且 `allow_retransmission()` 为真时才会进入历史。

### 6.2 `StoredPacket` 状态

每个条目至少包含：

| 字段 | 含义 |
| --- | --- |
| `packet_` | 原始 `RtpPacketToSend` |
| `send_time_` | 最近一次发送时间 |
| `pending_transmission_` | 是否已经取出并等待 pacer 发送 |
| `times_retransmitted_` | 重传次数，不包含首次发送 |
| `earliest_allowed_retransmission_` | 某些未立即发送包的最早重传时间 |
| `insert_order_` | 插入顺序，用于清理和排序 |

历史使用 `std::deque`，逻辑上按 sequence number 排序，但必须处理 16 位序列号回绕和乱序插入。被中间删除的条目可能留下空洞，首尾条目仍保持有效。

### 6.3 为什么要按 RTT 限制重传

`GetPacketAndMarkAsPending` 在返回包前调用 `VerifyRtt`。如果距离上一次发送太近，函数返回空指针。这避免在网络还没有足够时间反馈时重复发送同一个包，也避免一个持续重复的 NACK 让发送器在 pacer 中创建无意义的副本。

默认 RTT 为 200 ms，真实 RTT 通过 `SetRtt` 更新。`SetRtt` 还会触发旧包清理，因此 RTT 变化可能直接改变 history 的有效范围。

### 6.4 pending 状态避免重复入队

取出包时，history 将 `pending_transmission_` 设置为真。若同一序列号在 pacer 中尚未发送，再次收到 NACK 时会返回空指针。实际发送成功或中止后，发送路径必须调用 `OnPacketSent` 或 `MarkPacketAsSent` 清除 pending 状态。

如果中止的重传没有回写状态，条目会一直处于 pending，后续 NACK 看起来像“发送端没有可重传包”。`RtpSenderEgress::OnAbortedRetransmissions` 专门遍历序列号调用 `MarkPacketAsSent`，用于修复这类状态。

## 7. 原始 RTP 重传与 RTX 封装

`GetPacketAndMarkAsPending` 支持一个封装函数。默认路径复制原始 RTP 包，RTX 配置启用时，调用方可以把原始包放进 RTX 容器，修改：

- RTX SSRC。
- RTX PayloadType。
- 新的 RTX sequence number。
- 原始 sequence number 的两字节 OSN。
- 原始媒体 payload。

history 仍以原始媒体序列号作为索引。这样 RTCP NACK 中报告的是丢失的媒体 sequence number，而不是 RTX 包的新 sequence number。

```text
NACK seq=500
    → history 查找媒体包 500
    → 封装为 RTX seq=9000，OSN=500
    → 发送端发送 RTX
    → 接收端解包后按 OSN 恢复媒体包 500
```

若未启用 RTX，发送器可以直接复制原始 RTP 包。两种方式都要求 history 中的原始包仍未被清理。

## 8. `RtpSenderEgress` 的关键时序

发送阶段的源码顺序可以概括为：

1. 生成或接收待发送 RTP 包。
2. 根据 pacer、FEC 和 header extension 设置发送前字段。
3. 调用 `SendPacketToNetwork`。
4. 无论实际发送成功与否，调用 `packet_history_->OnPacketSent` 更新 history。
5. 对重传包更新原始条目的发送时间和重传次数。

`OnPacketSent` 会对包做 sealing。sealing 的目的包括复用同一组线上字节，避免后续非 RTX 重传因为发送时间扩展变化而产生与原始包不同的内容。某些实验开关可以改变 plain retransmission extension 的处理，文章结论应以具体 commit 和 field trial 为准。

## 9. FEC、NACK 和关键帧的选择关系

三种恢复方式解决的问题不同：

| 机制 | 触发 | 状态依据 | 代价 |
| --- | --- | --- | --- |
| FEC | 接收端已有冗余包 | FEC block 和恢复状态 | 发送端持续增加冗余码率 |
| NACK + RTX | 接收端观察到缺口 | sequence number、RTT、history | 反馈往返延迟和重传带宽 |
| PLI/FIR/关键帧 | 参考链路不可恢复 | 解码器/帧依赖状态 | 关键帧码率和编码延迟 |

WebRTC 的接收器会把 `recovered` 状态传给 NACK 模块，也会在 NACK 列表溢出、SFrame 帧无法恢复等情况下请求关键帧。工程上不能只调大 NACK history 而忽略关键帧频率、RTX history、pacer 排队和 FEC 保护范围。

## 10. 最小验证方法

### 10.1 静态源码验证

```bash
cd .research/webrtc

# NACK 状态机
git show bec03ed3519f28e587be0ba6119a2c153185cf72:modules/video_coding/nack_requester.cc

# 接收器接入点
git show bec03ed3519f28e587be0ba6119a2c153185cf72:video/rtp_video_stream_receiver2.cc | \
  grep -n -E 'MaybeConstructNackModule|ReportPacketToNackModule|SendBufferedRtcpFeedback|FrameContinuous'

# 发送端历史
git show bec03ed3519f28e587be0ba6119a2c153185cf72:modules/rtp_rtcp/source/rtp_packet_history.cc
```

### 10.2 日志和抓包检查

建议同时记录：

```text
RTP 入包: SSRC, sequence number, timestamp, recovered
NACK 生成: sequence number, retries, send_at_seq_num, RTT
RTCP 出包: media SSRC, PID/BLP
发送端查找: history 命中/未命中, pending, times_retransmitted
RTX 出包: RTX SSRC, RTX sequence number, OSN, payload type
```

遇到“已收到 NACK 但没有重传”时，按这个顺序排查：

1. RTCP NACK 的 media SSRC 是否命中发送流。
2. history 是否启用且包允许重传。
3. packet 是否已被 RTT 保护窗口拒绝。
4. packet 是否处于 pending 状态。
5. history 是否已经因容量或超时清理。
6. RTX 封装是否成功，pacer 是否实际出队。
7. 接收端是否把 RTX 包按 OSN 恢复成媒体序列号。

## 11. 版本与实现边界

本文基于指定源码快照。以下内容可能随后续版本变化：

- NACK 最大包年龄和重试次数。
- `rtp_history_ms` 是否直接传入 NACK 模块。
- packet history 的 sealing 实验开关。
- RTX、FEC 和 SFrame 的组合路径。
- 视频接收器对 padding、恢复包和关键帧请求的优先级。

当前文章只把源码中已确认的调用关系写成结论。关于某个 field trial 在生产环境的默认状态，需要结合部署版本、构建参数和运行时 field trial 日志验证。

## 12. 常见问题

### Q1：为什么收到一个新序列号后没有马上为所有缺口发 NACK？

NACK 模块会先根据乱序统计推迟一段序号窗口，以区分正常乱序和真正丢包。只有满足 sequence number 或 RTT 条件的条目才会进入本次反馈。

### Q2：为什么 NACK 重试几次后变成关键帧请求？

当缺口数量或重试状态表明逐包恢复已经不经济时，模块会清空 NACK 状态并请求关键帧。关键帧可以重建帧依赖，通常比无限重传旧包更适合恢复实时视频。

### Q3：为什么 history 中有包，`GetPacketAndMarkAsPending` 仍返回空？

可能原因包括 RTT 保护窗口未结束、包已经处于 pending、包被标记为不可重传，或 history 模式已禁用。

### Q4：RTX sequence number 和 NACK sequence number 为什么不同？

NACK 以原始媒体序列号为索引，RTX 发送时使用独立的 RTX 序列号，并在 OSN 字段中携带原始序列号。接收端依赖 OSN 把 RTX 映射回媒体包。

## 13. 总结

源码级丢包恢复链路可以压缩为六个结论：

1. 接收端通过观察 sequence number 前向跳跃建立 NACK 候选，而不是直接知道网络丢包。
2. 乱序直方图、sequence number 窗口和 RTT 共同决定首次反馈与重试时机。
3. FEC 或 RTX 恢复的包必须显式报告为 recovered，避免重复 NACK。
4. 发送端 history 受存储模式、容量、RTT、pending 状态和重传许可共同约束。
5. RTX 只是对 history 原始媒体包的重新封装，NACK 索引仍是原始媒体序列号。
6. 当逐包恢复超出可控范围时，系统会转向关键帧请求，而不是无限堆积反馈。
