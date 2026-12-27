---
title: WebRTC RTP-NTP 时间戳与视频同步
date: 2026-12-28 00:50:00
tags:
  - WebRTC
  - 音视频同步
  - RTP
  - NTP
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文从 WebRTC 源码分析 RTP Timestamp、RTCP Sender Report、RemoteNtpTimeEstimator、Absolute Capture Time、Video Timing 和视频帧依赖之间的同步关系。

源码快照使用 `bec03ed3519f28e587be0ba6119a2c153185cf72`，主要关注：

- `modules/rtp_rtcp/source/rtcp_sender.cc`
- `modules/rtp_rtcp/source/remote_ntp_time_estimator.cc`
- `video/rtp_video_stream_receiver2.cc`
- `modules/video_coding/rtp_frame_reference_finder.cc`
- `call/rtp_video_sender.cc`

## 1. 时间域不能直接混用

WebRTC 中至少存在这些时间域：

| 时间域 | 典型用途 |
|---|---|
| RTP Timestamp | 媒体时钟、采样和帧顺序 |
| NTP Timestamp | 跨端时钟和报告时间 |
| 本地单调时钟 | 延迟、超时、调度 |
| Capture Time | 摄像头或音频采集时刻 |
| Receive Time | 网络包到达本端的时刻 |
| Render Time | 解码后准备显示或播放的时刻 |

同步逻辑的目标不是让所有值相等，而是建立可转换关系：

```text
RTP Timestamp
    ↔ Sender NTP
    ↔ Receiver NTP
    ↔ Capture Time / Receive Time
    ↔ Decode / Render scheduling
```

## 2. Sender Report 的时间映射

### 2.1 Sender Report 生成

`RTCPSender::BuildSR` 需要生成：

- Sender SSRC。
- 当前 NTP 时间。
- RTP Timestamp。
- 已发送包数和字节数。
- Report Blocks。

源码中的 RTP Timestamp 估算逻辑是：

```text
最后一帧 RTP Timestamp
  + 当前时间与最后捕获时间的差值 × RTP clock rate
  + timestamp offset
```

这意味着 SR 的 RTP Timestamp 不是简单取最后一个 RTP 包值，而是根据当前捕获时间向前外推。

### 2.2 时钟率和 PayloadType

`RTCPSender::SetRtpClockRate` 维护 PayloadType 到 RTP clock rate 的映射。构建 SR 时会根据 last payload type 找到时钟率。

如果没有找到有效时钟率，源码会使用音频或视频的 fallback clock rate。排查同步异常时，必须检查 PayloadType 到 clock rate 的映射是否与协商结果一致。

## 3. RemoteNtpTimeEstimator

### 3.1 更新样本

`RemoteNtpTimeEstimator::UpdateRtcpTimestamp` 接收：

- RTT。
- Sender Report 的 sender_send_time。
- Sender Report 的 RTP timestamp。

它首先更新 RTP 到 NTP 的关系，然后估计远端时钟与本地时钟的 offset：

```text
receiver_arrival_ntp
  - sender_send_ntp
  - RTT / 2
= remote_to_local_clock_offset
```

源码将 offset 放入平滑估计器，而不是只使用最后一个 SR 样本。

### 3.2 RTP Timestamp 到本地 NTP

`EstimateNtp(rtp_timestamp)` 会：

1. 用 RTP→NTP 外推器获得 sender capture NTP。
2. 加上平滑后的 remote-to-local clock offset。
3. 得到接收端 NTP 时间域中的估计。

这对把远端 RTP 时间和本端的音频、视频或渲染调度联系起来很重要。

### 3.3 误差来源

这个估计依赖链路对称假设。误差来源包括：

- 上下行网络延迟不对称。
- RTT 测量抖动。
- SR 发送间隔较长。
- 远端时钟漂移。
- RTP clock rate 配置错误。
- RTP timestamp 回绕和样本外推边界。

因此，NTP 映射是工程估计，不是绝对精确的共享时钟。

## 4. Absolute Capture Time

### 4.1 接收端插值

`RtpVideoStreamReceiver2` 使用 `absolute_capture_time_interpolator_` 处理 RTP 包的 Absolute Capture Time：

```text
收到 RTP packet
    ↓
读取 Absolute Capture Time Header Extension
    ↓
结合历史样本
    ↓
缺失时尝试插值或外推
    ↓
写入 PacketInfo
```

之后 absolute capture time 会进入视频 RTP header 或 frame metadata，供后续同步和 timing 使用。

### 4.2 为什么需要捕获时间

只使用 Receive Time 会把网络排队和抖动混入媒体时间。Absolute Capture Time 可以提供发送端采集时刻，使接收端区分：

- 画面本身产生得晚。
- 网络传输得慢。
- 接收后排队得久。
- 解码或渲染调度延迟。

## 5. 视频帧依赖和同步边界

### 5.1 RTP 包收齐不等于帧可解码

`RtpVideoStreamReceiver2` 在组装完成 RTP frame 后，会把 frame 交给 `RtpFrameReferenceFinder`。该对象根据 codec header 和 dependency descriptor 判断参考帧是否就绪。

```text
RTP packets complete
    ↓
RtpFrameObject
    ↓
RtpFrameReferenceFinder
    ↓
参考帧满足
    ↓
OnCompleteFrame
    ↓
解码器
```

### 5.2 不同 codec 的参考关系

`RtpFrameReferenceFinderImpl` 根据 RTP video header 选择不同 finder：

- Generic frame reference。
- Frame ID only。
- Sequence number only。
- VP8 reference finder。
- VP9 reference finder。

这说明同步不仅是时间排序，还包含帧依赖图的正确恢复。

### 5.3 ClearTo 和旧帧清理

源码在清理旧帧时同时参考 sequence number 和 RTP timestamp，避免序列号回绕或长时间解码停顿造成误判。清理条件不是简单地“序列号更小就丢弃”。

## 6. Video Timing 和发送阶段时间

`RtpSenderEgress::SendPacket` 会在发送前更新一些时间扩展：

- Transmission Offset。
- Absolute Send Time。
- Transport Sequence Number。
- Video Timing Extension。
- Pacer exit time 或 network2 time。

这些时间帮助分析：

```text
capture → encode → packetize → queue → pacer → network send
```

它们不能直接替代 RTCP SR。Video Timing 更偏向单帧流水线阶段，SR 更偏向 RTP/NTP 时钟映射和 RTCP 报告。

## 7. 同步问题的源码排查

### 7.1 画面延迟突然变大

检查：

1. RTP 到达时间是否增加。
2. Pacer exit time 和 network time 是否增加。
3. 解码队列是否积压。
4. frame reference finder 是否等待参考帧。
5. SR/NTP offset 是否跳变。
6. Absolute Capture Time 是否缺失或异常。

### 7.2 音视频不同步

检查时间链路：

```text
音频采集时钟
  ↔ 音频 RTP clock
视频捕获时钟
  ↔ 视频 RTP clock
  ↔ RTCP SR / NTP
  ↔ 接收端本地时钟
  ↔ 音视频 render scheduling
```

本文源码重点覆盖视频 RTP/NTP 和视频帧依赖。完整 A/V sync 还需要继续分析音频 NetEq、音频 playout、渲染时钟和接收端同步模块，不能仅凭视频模块下结论。

### 7.3 关键帧后同步恢复

关键帧通常会清空或重建一部分解码依赖。检查：

- PLI/FIR 是否触发关键帧。
- 新关键帧 RTP timestamp 是否连续。
- reference finder 是否清理旧状态。
- absolute capture time 是否延续。
- jitter buffer 是否重新建立稳定延迟。

## 8. 验证命令

```bash
cd .research/webrtc

# Sender Report RTP/NTP 计算
git show HEAD:modules/rtp_rtcp/source/rtcp_sender.cc | sed -n '300,360p'

# RTP/NTP 映射
git show HEAD:modules/rtp_rtcp/source/remote_ntp_time_estimator.cc | sed -n '45,125p'

# 接收端 Absolute Capture Time 和帧完成路径
git show HEAD:video/rtp_video_stream_receiver2.cc | sed -n '730,820p'
git show HEAD:video/rtp_video_stream_receiver2.cc | sed -n '1030,1165p'

# 帧依赖判断
git show HEAD:modules/video_coding/rtp_frame_reference_finder.cc | sed -n '35,170p'
```

## 9. 常见误区

### 9.1 RTP Timestamp 越大，画面一定越新吗？

只在同一 SSRC、同一媒体时钟和正确处理回绕的前提下才能比较。跨 SSRC、跨 codec 或跨时钟直接比较没有意义。

### 9.2 SR 到达时间就是发送时间吗？

不是。SR 内部携带 sender NTP，接收端还要结合 RTT 和时钟 offset 进行映射。

### 9.3 Absolute Capture Time 能消除所有网络延迟吗？

不能。它提供捕获时间参考，仍需要接收时间、抖动缓冲、解码和渲染调度共同决定最终延迟。

### 9.4 RTP 帧组装完成就能立即解码吗？

不一定。帧引用和解码依赖可能尚未满足，`RtpFrameReferenceFinder` 会继续等待或丢弃无法恢复的 frame。

## 10. 总结

WebRTC 同步链路的源码结论可以概括为：

1. RTP Timestamp 表达媒体时钟，NTP 表达跨端时间参考，两者必须通过 SR 样本映射。
2. `RTCPSender::BuildSR` 用最后帧时间、RTP clock rate 和 offset 外推 SR RTP Timestamp。
3. `RemoteNtpTimeEstimator` 使用 SR、RTT/2 和平滑 offset 估计远端 RTP 时间在本地时间域中的位置。
4. Absolute Capture Time 和 Video Timing 把捕获、排队、pacer 和发送阶段信息带入接收端。
5. 视频同步还包含参考帧依赖和解码顺序，RTP 包收齐不是帧可解码的充分条件。
6. 完整音视频同步还需要音频时钟、NetEq、渲染调度和端到端状态共同分析。

## 11. 参考依据

- [WebRTC `modules/rtp_rtcp/source/rtcp_sender.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtcp_sender.cc)
- [WebRTC `modules/rtp_rtcp/source/remote_ntp_time_estimator.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/remote_ntp_time_estimator.cc)
- [WebRTC `video/rtp_video_stream_receiver2.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/video/rtp_video_stream_receiver2.cc)
- [WebRTC `modules/video_coding/rtp_frame_reference_finder.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/video_coding/rtp_frame_reference_finder.cc)
- [WebRTC `modules/rtp_rtcp/source/rtp_sender_egress.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/modules/rtp_rtcp/source/rtp_sender_egress.cc)
