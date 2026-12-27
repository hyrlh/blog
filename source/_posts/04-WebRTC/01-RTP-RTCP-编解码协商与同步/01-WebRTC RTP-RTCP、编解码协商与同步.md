---
title: WebRTC RTP/RTCP、编解码协商与同步
date: 2026-12-27 23:40:00
tags:
  - WebRTC
  - RTP
  - RTCP
  - 编解码协商
  - 音视频同步
categories:
  - WebRTC
comments: true
---
本文是 WebRTC “RTP/RTCP、编解码协商和同步”章节的源码分析专题，重点拆解三个小模块：

1. RTP/RTCP 数据流、包结构、反馈和状态机。
2. SDP/编解码协商、PayloadType、能力匹配和重协商。
3. RTP 时间戳、RTCP Sender Report、绝对捕获时间、抖动缓冲和帧依赖同步。

## 0. 源码快照和证据范围

本文使用本地 WebRTC 源码快照：

- 源码仓库 `https://webrtc.googlesource.com/src`
- 分析提交 `bec03ed3519f28e587be0ba6119a2c153185cf72`
- 提交时间 2026-12-27 00:38:30 -0800
- 主要验证环境 macOS、Apple Clang 21、C++20 工具链

本文的关键结论来自以下源码位置：

| 主题 | 主要源码 |
|---|---|
| Offer/Answer 和 RTP 扩展协商 | `pc/media_session.cc` |
| Transceiver 编解码能力和媒体通道 | `pc/rtp_transceiver.cc` |
| 视频编码帧进入 RTP 发送 | `call/rtp_video_sender.cc` |
| RTP 发送出口、扩展和发送历史 | `modules/rtp_rtcp/source/rtp_sender_egress.cc` |
| RTCP 接收、SR/RR/NACK/PLI 处理 | `modules/rtp_rtcp/source/rtcp_receiver.cc` |
| RTCP 发送、SR/RR/反馈构建 | `modules/rtp_rtcp/source/rtcp_sender.cc` |
| RTP 到 NTP 的时钟映射 | `modules/rtp_rtcp/source/remote_ntp_time_estimator.cc` |
| 视频接收、绝对捕获时间和帧完成 | `video/rtp_video_stream_receiver2.cc` |
| 视频帧依赖关系 | `modules/video_coding/rtp_frame_reference_finder.cc` |

本文区分源码已确认事实、基于调用关系的推断和未在本机完整构建验证的部分。WebRTC 完整构建依赖 Chromium 工具链、GN、Ninja、平台 SDK 和大量第三方依赖，本文先做源码路径和最小静态验证。

## 1. 三条链路如何连接

### 1.1 发送链路

```text
应用采集帧
    ↓
编码器输出 EncodedImage
    ↓
RtpVideoSender::OnEncodedImage
    ↓
RTPSenderVideo 生成 RTP 分片和头部
    ↓
RtpSenderEgress::SendPacket
    ↓
Pacer、FEC、RTX、RTP Header Extension
    ↓
网络发送
    ↓
对端 RTCP 反馈
```

### 1.2 协商链路

```text
本地能力
  + 媒体方向
  + RTP Header Extensions
  + Codec 列表
        ↓
CreateMediaContentOffer
        ↓
SDP Offer
        ↓
远端能力和约束
        ↓
CreateMediaContentAnswer
        ↓
Codec、PayloadType、扩展、方向和 RTCP 参数
        ↓
RtpTransceiver / MediaChannel
```

### 1.3 同步链路

```text
发送端捕获时间 + RTP Timestamp
        ↓
RTCP Sender Report 的 NTP/RTP 映射
        ↓
接收端 RemoteNtpTimeEstimator
        ↓
RTP Timestamp → 接收端时间域
        ↓
Absolute Capture Time、Video Timing、帧依赖
        ↓
抖动缓冲、解码顺序和渲染调度
```

## 2. RTP/RTCP 数据流

### 2.1 视频帧如何进入 RTP

当前源码中，视频编码器输出首先进入 `RtpVideoSender::OnEncodedImage`。源码里有几个关键步骤：

1. 更新 FEC 控制器的编码数据统计。
2. 生成共享帧 ID 和 `RTPVideoHeader`。
3. 把编码器的 RTP 时间戳加上该 RTP 流的 `StartTimestamp`。
4. 调用 `OnSendingRtpFrame`，把 RTP 时间戳、捕获时间、PayloadType 和关键帧信息交给 RTCP 模块。
5. 根据编码器输出和 `payload_name` 选择视频 codec 类型。
6. 调用 `RTPSenderVideo::SendEncodedImage` 生成 RTP 包。

关键源码逻辑位于 `call/rtp_video_sender.cc` 的 `RtpVideoSender::OnEncodedImage`。其中有一个容易忽略的边界：

> RTCPSender 还维护自己的 timestamp offset，所以发送视频帧时不能重复把 offset 加入传给 RTCP 的原始时间戳。

这说明 RTP Sender 和 RTCP Sender 之间存在共享状态，但 timestamp offset 的职责没有完全集中在同一个对象里。后续排查 RTP/RTCP 时间戳不一致时，需要同时检查两条路径。

### 2.2 RTP Egress 做了什么

`RtpSenderEgress::SendPacket` 位于 RTP 发送出口，源码中可以确认它负责：

- 检查媒体 SSRC 和 RTX SSRC 的序列号连续性。
- 维护 RTP 序列号到帧时间戳的映射。
- 把 RTP 包放入发送历史，用于 RTX 重传。
- 对 RED/FEC 包提取媒体 Payload 并生成保护数据。
- 在真正发送前更新 Transmission Offset。
- 更新 Absolute Send Time。
- 写入 Transport Sequence Number。
- 写入 Video Timing Extension 的 pacer 或网络时间。
- 交给网络发送回调或批量发送队列。

源码中的顺序很重要。FEC 保护和发送前头部修改不是完全同一个阶段，源码注释还特别指出，在 FEC 计算之后再修改某些头部可能影响恢复包中的数据。这类问题不能只看 RTP 头部是否存在，还要看扩展写入发生在 FEC 保护之前还是之后。

### 2.3 RTP 包中的关键标识

| 字段或扩展 | 主要用途 |
|---|---|
| SSRC | 区分 RTP 媒体源 |
| Sequence Number | 检测丢包、排序和 RTX 映射 |
| RTP Timestamp | 表示媒体时钟中的采样或帧时间 |
| PayloadType | 关联当前协商的 codec 和时钟率 |
| Marker | 表示帧或访问单元边界的协议语义 |
| Transport Sequence Number | 供传输层反馈和带宽估计使用 |
| Absolute Send Time | 估计发送时间和网络时序 |
| Absolute Capture Time | 表达发送端捕获时间，辅助跨设备同步 |
| Video Timing Extension | 记录捕获、编码、排队和发送阶段时间 |

这些字段的解释不能脱离协商结果。相同 PayloadType 在不同会话里可能代表不同 codec，接收端必须使用当前会话的 RTP 参数映射。

## 3. RTCP 反馈和状态机

### 3.1 RTCP Sender 的构建器

`RTCPSender` 构造时注册了一组 RTCP packet builder：

- Sender Report
- Receiver Report
- SDES
- PLI
- FIR
- REMB
- BYE
- TMMBR
- TMMBN
- NACK
- Extended Reports

发送器通过 `RtcpMode`、发送状态、报告周期和待发送 flags 决定何时构建哪类报告。它不是一个“收到事件立刻发一个包”的简单队列，而是带有周期评估和强制发送机制的状态机。

### 3.2 Sender Report 如何生成

源码中的 `RTCPSender::BuildSR` 使用以下信息构造 Sender Report：

- 发送端 SSRC。
- 当前 NTP 时间。
- 估算出的 RTP Timestamp。
- 已发送 RTP packet count。
- 已发送 media byte count。
- 当前 report blocks。

RTP Timestamp 的估算不是直接读取“当前系统时间乘时钟率”，而是：

```text
最近视频帧的 RTP Timestamp
    + 当前时间 - 最近帧捕获时间
    × RTP clock rate
    + timestamp offset
```

源码还会把当前时间按毫秒边界处理，因为 NTP 转换本身会进行毫秒级舍入。这个细节会影响 RTP/NTP 映射的微小误差。

### 3.3 Receiver Report 和反馈

`RTCPSender::BuildRR` 生成 Receiver Report，并在复合 RTCP 模式或存在 report block 时发送。Report Block 中包含接收质量、丢包、序列号和延迟相关数据。

RTCP 反馈包根据状态调用不同 builder：

- NACK 请求重传丢失的 RTP 序列号。
- PLI 请求发送方刷新关键帧。
- FIR 请求更强制的全帧刷新。
- REMB/TMMBR/TMMBN 表达带宽或码率约束。
- Extended Reports 携带更细的统计和参考时间信息。

### 3.4 RTCP Receiver 的复合包解析

`RTCPReceiver::ParseCompoundPacket` 按 RTCP common header 逐块解析 compound packet，然后根据 packet type 和 FMT 分派：

```text
Sender Report       → HandleSenderReport
Receiver Report     → HandleReceiverReport
SDES                → HandleSdes
Extended Reports    → HandleXr
BYE                 → HandleBye
RTPFB/NACK          → HandleNack
RTPFB/Transport     → HandleTransportFeedback
PSFB/PLI            → HandlePli
PSFB/FIR            → HandleFir
```

解析器会：

1. 校验每个 RTCP block 的长度和格式。
2. 记录 remote SSRC。
3. 更新远端 Sender Report 状态。
4. 处理报告块和 RTT。
5. 把 NACK、PLI、FIR、Transport Feedback 交给上层回调。
6. 对不支持或格式错误的 block 计数并周期性报警。

源码还区分 Sender Report 和 DLRR 的接收状态。当已经收到 SR，但一段时间没有匹配的 DLRR 时，会让非发送端 RTT 统计失效。这体现了 RTT 统计不是永久值，而是依赖有效反馈链路的状态。

### 3.5 RTP/RTCP 反馈闭环

```text
RTP 丢包或接收质量下降
        ↓
Receiver 生成 NACK/PLI/Transport Feedback
        ↓
RTCP Sender 发送反馈
        ↓
发送端 RTCP Receiver 解析反馈
        ↓
RTP Sender 查找历史包、重传或刷新关键帧
        ↓
接收端重新组帧和解码
```

因此，排查“画面卡顿”不能只看 RTP 是否发出，还要同时检查：

- NACK 是否生成。
- RTCP 是否发送。
- 发送端是否收到 NACK。
- packet history 是否保留了对应序列号。
- RTX PayloadType 和 SSRC 是否正确。
- PLI/FIR 是否触发编码器关键帧。

## 4. 编解码协商

### 4.1 Offer 侧的 Codec 和扩展

`CreateMediaContentOffer` 会把传入的 codec 列表加入 media description，并添加 stream parameters。之后 `CreateContentOffer` 处理：

- RTCP mux。
- RTCP reduced size。
- Receiver reference time 扩展能力。
- RTP header extensions。
- Simulcast。
- 媒体方向和 sender options。

Offer 不是只列出 codec 名称。RTP header extension、SSRC、MID、方向、RTCP 约束和安全属性都会影响最终媒体通道。

### 4.2 RTP Header Extension 协商

`NegotiateRtpHeaderExtensions` 的主要逻辑是：

1. 遍历本地支持的扩展。
2. 在远端 offered extensions 中按 URI 和加密属性查找匹配项。
3. Answer 使用 offer 中的 extension ID。
4. 对 frame descriptor、dependency descriptor 和 absolute capture time 做额外兼容处理。
5. 通过 `PayloadTypeSuggester` 记录 MID、扩展 URI 和 ID 的映射。

源码注释明确指出，Answer 必须使用 offer 中的扩展 ID。不能只按 URI 匹配后重新随意分配 ID，否则双方可能在同一个 RTP header extension ID 上解释出不同语义。

### 4.3 Answer 侧的 Codec 和扩展

`CreateMediaContentAnswer` 会：

- 从 offer 读取 `extmap-allow-mixed`。
- 根据本地能力和加密策略过滤 header extensions。
- 调用 `NegotiateRtpHeaderExtensions` 生成 answer extensions。
- 协商 RTCP mux。
- 继承 RTCP reduced size。
- 协商 non-sender RTT reference time。
- 设置 remote estimate、simulcast、方向和 SFrame。

这条路径说明“编解码协商”和“RTP 扩展协商”在同一个 SDP media content 流程中协同完成，但它们的匹配条件并不相同。Codec 需要匹配媒体能力和参数，Header Extension 需要匹配 URI、ID、加密方式和会话方向。

### 4.4 `RtpTransceiver` 的能力检查

`pc/rtp_transceiver.cc` 中有 codec preference 校验逻辑。它会确认：

- 至少存在一种媒体 codec。
- 本地设置的 codec preference 能在发送和接收能力中找到对应 codec。
- 非媒体 codec，例如 RTX、RED、FlexFEC，需要和关联媒体 codec 一起处理。
- 额外视频 header extensions 要和 transceiver 的媒体类型匹配。

这说明设置 codec preference 不是简单替换一个 vector。它会影响发送器、接收器、媒体通道和后续 SDP 生成。

### 4.5 PayloadType 不是 codec 名称

RTP 包中只携带 PayloadType 数值。真实 codec 需要通过当前会话的协商映射解释：

```text
PayloadType
    ↓
RTP codec 参数映射
    ↓
codec name、clock rate、channels、fmtp、RTX/FEC 关联
```

`RtpVideoSender::OnEncodedImage` 同时使用 PayloadType 和 `payload_name` 生成 RTP 视频包。排查“对端识别成错误 codec”时，要同时检查：

- SDP offer/answer 中的 PayloadType。
- `a=rtpmap` 和 `a=fmtp`。
- RTX 的 `apt` 关联。
- RED/FEC 的 PayloadType。
- 发送端配置中的 payload type。
- 接收端当前 transceiver 的 codec map。

## 5. 同步和时间戳

### 5.1 RTP Timestamp 和捕获时间不是同一个时间域

RTP Timestamp 使用媒体 clock rate。视频通常以 90 kHz 时钟表达帧时间，音频使用 codec 对应采样时钟。捕获时间通常使用系统时间或更高精度的内部时间戳。

不能直接比较：

```text
RTP Timestamp 90kHz
系统微秒时间
NTP 时间
```

需要通过 RTCP Sender Report、Absolute Capture Time 或其他时间扩展建立映射。

### 5.2 发送端的 RTP 时间戳

`RtpVideoSender::OnEncodedImage` 使用：

```text
encoded_image.RtpTimestamp()
    + stream StartTimestamp
```

随后把不带重复 offset 的原始 RTP 时间戳和捕获时间传给 `OnSendingRtpFrame`。真正构建 RTCP SR 时，`RTCPSender::BuildSR` 根据最近帧和当前时间估算对应 RTP Timestamp。

这条路径的关键点是：

- RTP 发送包有自己的 timestamp offset。
- RTCP Sender 也保存 timestamp offset。
- 发送视频和构建 SR 需要避免重复加 offset。
- 最近一帧捕获时间用于把本地时钟推进到当前 SR 时间。

### 5.3 RTCP Sender Report 建立 NTP/RTP 映射

Sender Report 携带一对关键值：

```text
NTP Timestamp
RTP Timestamp
```

接收端可以把远端 RTP Timestamp 映射到远端 NTP 时间。连续的 SR 样本还可以帮助估计 RTP clock 和 NTP clock 的关系。

### 5.4 `RemoteNtpTimeEstimator`

源码中的 `RemoteNtpTimeEstimator::UpdateRtcpTimestamp` 接收：

- RTT。
- Sender Report 中的 sender NTP。
- Sender Report 中的 RTP Timestamp。

它先更新 RTP 到 NTP 的估计，然后用：

```text
接收端当前 NTP
    - 发送端 SR NTP
    - RTT / 2
```

估算远端时钟到本地时钟的 offset，并放入平滑估计器。之后 `EstimateNtp(rtp_timestamp)` 会：

1. 用 RTP/NTP 关系估算发送端捕获时间。
2. 加上远端到本地时钟 offset。
3. 返回接收端时间域中的估计值。

这是假设链路大体对称的工程估计。RTT 抖动、排队不对称和 SR 样本不足都会影响结果。

### 5.5 Absolute Capture Time

`RtpVideoStreamReceiver2` 在接收 RTP 包时会调用 `absolute_capture_time_interpolator_`：

```text
RTP Header Extension 中的 Absolute Capture Time
    ↓
接收包时间和历史样本
    ↓
缺失时尝试插值或外推
    ↓
PacketInfo.absolute_capture_time
```

源码随后把 absolute capture time 放进接收帧的 `video_header`，用于后续帧处理和视频 timing。

Absolute Capture Time 的价值是把“发送端捕获时间”带过网络，而不是只依赖接收端到达时间。它对跨设备音视频同步和网络抖动分析更有帮助。

### 5.6 接收端组帧和依赖关系

`video/rtp_video_stream_receiver2.cc` 会：

- 更新最新媒体序列号和 RTP Timestamp。
- 给包附加接收时间、absolute capture time 和视频 header。
- 组装 `RtpFrameObject`。
- 把完整帧交给 `RtpFrameReferenceFinder`。
- 根据 codec header 选择帧依赖查找器。
- 只把依赖已经满足的帧交给 complete frame callback。

`RtpFrameReferenceFinder` 根据不同 codec 和 RTP video header 选择：

- Generic frame reference finder。
- Frame ID only finder。
- Sequence number only finder。
- VP8 reference finder。
- VP9 reference finder。

因此，接收端的“同步”不只是时间戳同步，还包括帧依赖和解码顺序同步。一个 RTP frame 即使包已经收齐，如果它依赖的参考帧还没有完成，也不能直接交给解码器。

## 6. 三个小模块的根因分析方法

### 6.1 RTP/RTCP 异常

先沿着以下路径检查：

```text
编码输出
→ RTP packetizer
→ Pacer/Egress
→ 网络
→ Receiver Parse
→ NACK/PLI/Transport Feedback
→ 发送端重传或关键帧刷新
```

证据优先级：

1. RTP/RTCP 抓包。
2. WebRTC event log。
3. `RtpSenderEgress`、`RTCPReceiver` 和 `RTCPSender` 日志。
4. packet history、NACK 序列号和 RTX 映射。
5. 端到端画面和解码统计。

### 6.2 编解码协商异常

先检查 SDP 和 transceiver：

```text
Offer codecs
→ Answer codec intersection
→ PayloadType map
→ RTX/RED/FEC 关联
→ Header Extension map
→ RtpTransceiver codec preferences
→ MediaChannel 配置
```

常见证据缺口：

- 只看 codec name，没有看 PayloadType。
- 只看 offer，没有看 answer。
- 只看媒体 codec，没有看 RTX/FEC。
- 只看 header extension URI，没有看 ID 和加密属性。
- 只看 SDP，没有检查发送器实际配置。

### 6.3 同步异常

按时间域拆分：

```text
采集时间
→ 编码时间
→ RTP Timestamp
→ Sender Report NTP
→ Receiver NTP estimate
→ jitter buffer / frame buffer
→ decode / render time
```

每一段都要记录：

- 时间单位。
- 时钟来源。
- 是否发生 offset。
- 是否发生平滑或插值。
- 是否受 RTT 或网络排队影响。

## 7. 源码验证命令

下面的命令可以直接针对本文登记的 WebRTC 快照执行：

```bash
cd .research/webrtc

# 查看源码提交
 git show -s --format=fuller HEAD

# 查看 Offer/Answer codec 和扩展协商
 git show HEAD:pc/media_session.cc | sed -n '393,730p'

# 查看 RTP 视频帧进入发送器
 git show HEAD:call/rtp_video_sender.cc | sed -n '590,680p'

# 查看 RTCP 复合包分派
 git show HEAD:modules/rtp_rtcp/source/rtcp_receiver.cc | sed -n '330,520p'

# 查看 RTCP Sender Report 构建
 git show HEAD:modules/rtp_rtcp/source/rtcp_sender.cc | sed -n '300,360p'

# 查看 RTP/NTP 时间映射
 git show HEAD:modules/rtp_rtcp/source/remote_ntp_time_estimator.cc | sed -n '45,125p'

# 查看接收端帧依赖选择
 git show HEAD:modules/video_coding/rtp_frame_reference_finder.cc | sed -n '35,170p'
```

完整 WebRTC 构建还需要 Chromium depot_tools、GN、Ninja、平台 SDK 和依赖同步。本文当前完成源码路径和关键函数静态验证，尚未在本机完成完整 `autoninja` 构建。

## 8. 版本和兼容性

本文针对 WebRTC 源码提交 `bec03ed3519f28e587be0ba6119a2c153185cf72`。后续源码可能调整：

- PayloadType 分配和扩展映射策略。
- RTCP XR 和非发送端 RTT 的 field trial。
- Absolute Capture Time 和 Dependency Descriptor 的默认启用策略。
- 视频帧引用查找器和解码器接口。
- Pacer、Transport Feedback 和拥塞控制的调用关系。

后续文章必须记录源码 commit、构建环境和验证命令，不能把当前提交的调用关系直接扩展为所有 WebRTC 版本的永久结论。

## 9. 常见误区与 FAQ

### 9.1 RTP Timestamp 就是系统时间吗？

不是。RTP Timestamp 属于媒体时钟，系统时间或 NTP 属于另一时间域，需要通过 SR 或捕获时间扩展建立映射。

### 9.2 RTCP 只负责统计吗？

不是。RTCP 还承载 NACK、PLI、FIR、Transport Feedback、带宽反馈和时钟映射等控制信息。

### 9.3 Codec name 相同就一定兼容吗？

不一定。还要检查 PayloadType、clock rate、channels、fmtp、Profile、RTX/FEC 关联和双方的解码能力。

### 9.4 Header Extension URI 相同就可以直接使用吗？

不够。双方还必须协商一致的 extension ID、加密属性、媒体方向和实现能力。

### 9.5 收到完整 RTP 帧就一定可以解码吗？

不一定。帧可能依赖尚未完成的参考帧，`RtpFrameReferenceFinder` 会根据 codec 和依赖描述决定是否交付。

### 9.6 RTT/2 一定等于单向网络延迟吗？

不是。`RemoteNtpTimeEstimator` 使用对称链路假设进行工程估计，网络上下行不对称、排队和时钟漂移都会造成误差。

## 10. 总结

本文从当前 WebRTC 源码确认了三条相互连接的主线：

1. RTP 发送从编码输出开始，经过 `RtpVideoSender`、`RTPSenderVideo` 和 `RtpSenderEgress`，在出口处完成发送历史、FEC、RTX 和时间类扩展处理。
2. RTCP 由 `RTCPSender` 周期性或按反馈构建，由 `RTCPReceiver` 解析 compound packet，并通过 NACK、PLI、FIR、Transport Feedback 和报告块形成闭环。
3. 编解码协商由 `pc/media_session.cc` 和 `RtpTransceiver` 协同完成，codec、PayloadType、RTP Header Extension、RTCP mux、方向和 SFrame 属于同一 SDP 媒体协商流程的不同维度。
4. 同步依赖 RTP Timestamp、RTCP SR 的 RTP/NTP 映射、RemoteNtpTimeEstimator、Absolute Capture Time、Video Timing 和帧依赖查找器共同完成。
5. 音视频同步问题必须按时间域、状态机、对象生命周期和网络反馈逐段取证，不能只看最终渲染延迟。

下一步可以继续拆分为三篇更细的文章：

- WebRTC RTP/RTCP 反馈状态机和 RTX/FEC 发送历史
- WebRTC SDP Codec/RTPExtension/Transceiver 协商源码
- WebRTC RTP/NTP/Absolute Capture Time 与视频帧同步源码

## 11. 参考依据

- [WebRTC `pc/media_session.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/pc/media_session.cc)
- [WebRTC `pc/rtp_transceiver.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/pc/rtp_transceiver.cc)
- [WebRTC `call/rtp_video_sender.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/call/rtp_video_sender.cc)
- [WebRTC `modules/rtp_rtcp/source/rtcp_receiver.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtcp_receiver.cc)
- [WebRTC `modules/rtp_rtcp/source/rtcp_sender.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtcp_sender.cc)
- [WebRTC `modules/rtp_rtcp/source/rtp_sender_egress.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtp_sender_egress.cc)
- [WebRTC `modules/rtp_rtcp/source/remote_ntp_time_estimator.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/remote_ntp_time_estimator.cc)
- [WebRTC `video/rtp_video_stream_receiver2.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/video/rtp_video_stream_receiver2.cc)
- [WebRTC `modules/video_coding/rtp_frame_reference_finder.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/video_coding/rtp_frame_reference_finder.cc)
