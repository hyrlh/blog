---
title: WebRTC RTP/RTCP 反馈状态机与 RTX-FEC
date: 2026-12-28 00:10:00
tags:
  - WebRTC
  - RTP
  - RTCP
  - RTX
  - FEC
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文继续分析 WebRTC RTP/RTCP 小模块，聚焦反馈闭环和发送端恢复路径：

- NACK、PLI、FIR 和 Transport Feedback 如何从接收端进入 RTCP。
- `RTCPReceiver` 如何解析 compound packet 并触发回调。
- `RTCPSender` 如何调度周期报告和立即反馈。
- RTP packet history 如何为 RTX 重传提供序列号和原包。
- RED、ULPFEC、FlexFEC 和重传之间如何协同。
- 为什么只看到 NACK 并不能证明重传一定成功。

## 0. 源码快照

本文使用 WebRTC 提交 `bec03ed3519f28e587be0ba6119a2c153185cf72`，主要证据来自：

- `modules/rtp_rtcp/source/rtcp_receiver.cc`
- `modules/rtp_rtcp/source/rtcp_sender.cc`
- `modules/rtp_rtcp/source/rtp_sender_egress.cc`
- `call/rtp_video_sender.cc`
- `modules/rtp_rtcp/source/rtp_sender_video.cc`
- `modules/rtp_rtcp/source/packet_history.cc`
- `modules/rtp_rtcp/source/forward_error_correction.cc`

完整源码构建未在本机完成。本文把源码函数、状态字段、发送历史和测试入口分开记录。

## 1. 反馈闭环

```text
接收端检测丢包或解码问题
        ↓
生成 NACK / PLI / FIR / Transport Feedback
        ↓
RTCP Sender 调度和打包
        ↓
网络发送 RTCP
        ↓
发送端 RTCP Receiver 解析
        ↓
NACK 查询 Packet History
PLI/FIR 触发关键帧请求
Transport Feedback 更新拥塞控制
        ↓
RTX / FEC / 新关键帧
        ↓
接收端恢复和重新组帧
```

这条链路至少包含三个独立状态机：

1. 接收端丢包和解码状态。
2. RTCP 报告调度状态。
3. 发送端历史包、重传和 FEC 状态。

只检查其中一个状态机，无法判断恢复链路是否闭合。

## 2. RTCPReceiver 的分派状态机

### 2.1 Compound Packet 解析

`RTCPReceiver::ParseCompoundPacket` 对 compound packet 逐个解析 common header，然后根据 RTCP type 和 FMT 分派：

| RTCP 类型 | 处理函数 | 主要作用 |
|---|---|---|
| Sender Report | `HandleSenderReport` | 更新 NTP/RTP 映射和发送统计 |
| Receiver Report | `HandleReceiverReport` | 处理报告块和丢包统计 |
| SDES | `HandleSdes` | 处理 CNAME 等源描述 |
| Extended Reports | `HandleXr` | RTT、参考时间和扩展统计 |
| RTPFB/NACK | `HandleNack` | 请求重传 RTP 序列号 |
| RTPFB/Transport | `HandleTransportFeedback` | 传输层反馈和带宽估计 |
| PSFB/PLI | `HandlePli` | 请求刷新关键帧 |
| PSFB/FIR | `HandleFir` | 更强制的关键帧请求 |
| BYE | `HandleBye` | 源离开 |

解析器会累计不支持或损坏 block 的数量，并以周期性日志提示。对于关键反馈，解析成功还不等于上层已经执行动作，还要检查 `PacketInformation` flags 和回调链路。

### 2.2 NACK 处理

NACK 携带丢失 RTP 序列号。接收端的序列号推断可能受到：

- RTP 序列号回绕。
- 重排序。
- FEC 恢复后重复到达。
- 发送端重传包到达。
- 多 SSRC 和 RTX SSRC 映射。

因此 NACK 不能简单等同于“最后一个序列号之后连续缺包”。接收端需要结合 RTP 接收统计、帧组装和解码状态决定何时请求。

### 2.3 PLI 和 FIR

PLI 更偏向“当前解码状态无法继续，需要一个可解码刷新点”。FIR 通常要求发送方生成更强制的全帧刷新，并带有序列号状态。

发送端收到 PLI/FIR 后，不是直接构造 RTP 包，而是通过回调通知视频编码器或发送模块生成关键帧。实际恢复时间取决于：

- RTCP 是否送达。
- 编码器是否接受请求。
- 关键帧生成耗时。
- 关键帧分片是否再次丢包。
- 接收端是否清理了旧帧依赖。

## 3. RTCPSender 的报告和即时反馈

### 3.1 周期报告

`RTCPSender` 维护 `RtcpMode`、下一次评估时间、report interval 和发送状态。周期性报告通常包括：

- Sender Report 或 Receiver Report。
- SDES CNAME。
- Report Blocks。
- Extended Reports。

发送器不会在每次 RTP 包发送时都生成 RTCP。它通过调度时间和 flags 控制带宽和反馈频率。

### 3.2 即时反馈

当收到新的 REMB、PLI、FIR 或其他需要立即反馈的信息时，发送器可以把下一次 RTCP 评估时间设为零，尽快构造反馈包。

源码中的 `SetRemb` 会：

1. 检查 RTCP 是否开启。
2. 保存 bitrate 和 SSRC 列表。
3. 设置 REMB flag。
4. 让下一次 RTCP 评估立即发生。

这个模式也解释了为什么日志里“收到反馈”和“网络上看到 RTCP 包”之间存在调度延迟，但通常不会无限等待。

### 3.3 复合 RTCP 约束

`RtcpMode::kCompound` 会影响 Sender Report、Receiver Report 和 SDES 的组合方式。`rtcp_mux`、reduced-size RTCP 和反馈包类型也会受到 SDP 协商结果影响。

排查 RTCP 没发出时，先检查：

- `RtcpMode` 是否为 off。
- 发送状态是否打开。
- `next_time_to_send_rtcp_` 是否到期。
- 反馈 flag 是否设置。
- RTCP transport callback 是否有效。
- 是否因为 packet size 限制无法组合。

## 4. Packet History 和 RTX

### 4.1 为什么需要发送历史

NACK 只携带序列号。发送端必须保存原始 RTP 包，才能重传。`RtpSenderEgress::SendPacket` 在特定条件下把 RTP 包放入 packet history：

- 包属于媒体发送流。
- 包允许重传。
- 包被发送或明确需要保留。
- SSRC 和 RTX 配置有效。

发送历史需要设置容量、时间窗口和内存上限。历史太短会导致 NACK 到达时原包已经被驱逐，历史太长会增加内存和锁竞争。

### 4.2 RTX 重传过程

```text
RTCP NACK(seq)
    ↓
PacketHistory.Lookup(seq)
    ↓
复制原 RTP 包
    ↓
切换 RTX SSRC 和序列号
    ↓
写入原始序列号到 RTX Payload
    ↓
Pacer 重新发送
```

RTX 包不是简单把原包再次发出。它通常使用不同 SSRC、独立序列号空间和 RTX Payload 格式。接收端根据协商的 RTX `apt` 映射恢复原始 PayloadType 和序列号。

### 4.3 RTX 失败的常见原因

- NACK 到达太晚，历史包已被清除。
- NACK 序列号属于另一个 SSRC。
- RTX PayloadType 没有正确协商。
- RTX SSRC 没有注册或映射错误。
- Pacer 或网络发送队列丢弃重传。
- 重传包再次丢失。
- 原包属于不可重传的 FEC 或特殊包类型。

因此要同时看 NACK、packet history 命中率、RTX 包计数和接收端恢复统计。

## 5. FEC 路径

### 5.1 RED 和 ULPFEC

发送端可能把媒体包封装进 RED，再由 FEC generator 生成保护包。`RtpSenderEgress::SendPacket` 中会对 RED 包取出媒体 Payload，交给 FEC generator 计算保护数据。

源码注释特别提醒，FEC 保护计算和发送前 RTP Header Extension 修改存在时序关系。若在 FEC 计算后修改了受保护数据区域，恢复包中的字段可能不一致。

### 5.2 FlexFEC

FlexFEC 使用独立的 RTP PayloadType 和恢复机制。它与 RTX 的目标不同：

- RTX 依赖 RTCP NACK，按需重传原包。
- FEC 预先发送冗余，接收端可以在没有重传往返的情况下恢复部分丢包。

两者可以组合，但会增加码率和状态复杂度。工程中要根据延迟、带宽、丢包模式和 CPU 选择。

### 5.3 发送端配置边界

`call/rtp_video_sender.cc` 中的配置会综合：

- 是否启用 NACK。
- 是否启用 FEC。
- Payload name 和 PayloadType。
- RED/ULPFEC/FlexFEC 配置。
- RTX SSRC 和 PayloadType。
- 编码帧是否允许重传。

如果 Codec 协商阶段没有建立正确的关联，后续 FEC/RTX 代码即使运行，也可能生成对端无法理解的包。

## 6. Transport Feedback 和拥塞控制

Transport Feedback 关注传输层的序列号、到达时间和网络反馈。它与媒体层 NACK 不同：

| 反馈 | 关注点 |
|---|---|
| NACK | 哪些 RTP 序列号缺失，需要重传 |
| PLI/FIR | 解码器需要关键帧刷新 |
| Transport Feedback | 包何时到达、网络是否拥塞 |
| REMB/TMMBR | 码率或带宽约束 |

Transport Feedback 不直接恢复视频帧，而是驱动发送端带宽估计、Pacer 和编码器目标码率调整。网络反馈过时或丢失时，拥塞控制会使用后续样本继续估计。

## 7. 源码分析验证路径

```bash
cd .research/webrtc

# RTCP 反馈分派
git show HEAD:modules/rtp_rtcp/source/rtcp_receiver.cc | sed -n '330,520p'

# RTCP Sender 状态和报告构建
git show HEAD:modules/rtp_rtcp/source/rtcp_sender.cc | sed -n '150,360p'

# RTP 发送出口、FEC 和发送历史
git show HEAD:modules/rtp_rtcp/source/rtp_sender_egress.cc | sed -n '150,360p'

# 视频发送配置和反馈开关
git show HEAD:call/rtp_video_sender.cc | sed -n '229,370p'
```

完整验证需要进一步运行 WebRTC RTP/RTCP 单元测试和端到端测试，当前文章完成源码静态分析，未声称已经执行完整 Chromium 构建。

## 8. 故障排查顺序

### 8.1 丢包后画面恢复慢

按顺序检查：

1. 接收端是否生成 NACK。
2. NACK 是否进入 RTCP Sender。
3. RTCP 是否通过网络发送。
4. 发送端 RTCP Receiver 是否解析 NACK。
5. Packet History 是否命中。
6. RTX 包是否生成并送入 Pacer。
7. 接收端是否按 RTX apt 恢复原包。
8. 帧依赖是否满足并交付解码。

### 8.2 关键帧请求没有效果

检查：

- PLI/FIR 是否被对端接收。
- 发送端是否把请求传给编码器。
- 编码器是否生成真正的 IDR/关键帧。
- 关键帧的 PayloadType 和分片是否正确。
- 接收端是否清理旧 frame reference 状态。

### 8.3 FEC 恢复失败

检查：

- FEC PayloadType 和关联媒体 PayloadType。
- 保护包是否按预期发送。
- FEC 计算前后是否修改了受保护字段。
- 丢包模式是否超过 FEC 能力。
- 接收端是否完成 FEC 解码并把恢复包送入帧组装。

## 9. 常见误区

### 9.1 NACK 越多越好吗？

不是。NACK 会增加 RTCP 和重传流量。持续 NACK 可能说明网络严重丢包、发送历史太短、接收端乱序或码率已经超过链路能力。

### 9.2 RTX 和 FEC 可以互相替代吗？

不能。RTX 需要反馈往返，FEC 需要预先付出冗余码率。低延迟和突发丢包场景的取舍不同。

### 9.3 RTCP Sender Report 只是统计包吗？

不是。SR 还提供 NTP 和 RTP 的映射，是接收端估计远端时间和同步关系的重要输入。

### 9.4 收到 PLI 就一定会马上有关键帧吗？

不一定。PLI 还要经过 RTCP、发送端回调、编码器调度和关键帧输出，任何阶段延迟或失败都会影响结果。

## 10. 总结

当前 WebRTC 源码中的 RTP/RTCP 反馈闭环可以概括为：

1. RTCPReceiver 按 packet type 和 FMT 分派反馈。
2. RTCPSender 通过周期调度和 flags 生成报告或即时反馈。
3. NACK 触发发送端 Packet History 查询，RTX 使用独立序列号和 SSRC 重传。
4. FEC 在发送前生成冗余，和 RTX 形成不同的恢复策略。
5. PLI/FIR 通过编码器刷新关键帧，恢复链路依赖后续帧重新建立。
6. Transport Feedback 驱动带宽估计和 Pacer，不等同于媒体层重传反馈。

后续可以继续分析 `packet_history.cc`、`rtp_sender_video.cc` 和接收端 NACK 生成路径，补齐从“检测丢包”到“生成反馈”的另一半源码链路。

## 11. 参考依据

本文源码快照为 `bec03ed3519f28e587be0ba6119a2c153185cf72`。

- [RTCP Receiver](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtcp_receiver.cc)
- [RTCP Sender](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtcp_sender.cc)
- [RTP Sender Egress](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtp_sender_egress.cc)
- [RTP Video Sender](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/call/rtp_video_sender.cc)
- [RTP Frame Reference Finder](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/video_coding/rtp_frame_reference_finder.cc)
