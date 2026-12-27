---
title: WebRTC SDP 编解码协商与 RTP Header Extension
date: 2026-12-28 00:30:00
tags:
  - WebRTC
  - SDP
  - 编解码协商
  - RTP Header Extension
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文从 WebRTC 源码分析 SDP Offer/Answer 中的编解码协商、PayloadType、RTP Header Extension、RTCP mux、媒体方向和 Transceiver 能力校验。

源码快照使用 `bec03ed3519f28e587be0ba6119a2c153185cf72`，主要证据来自：

- `pc/media_session.cc`
- `pc/rtp_transceiver.cc`
- `call/rtp_video_sender.cc`
- `media/base/codec.cc`

## 1. 协商对象不是只有 Codec

一次 RTP 媒体协商至少同时处理：

```text
Codec 列表
  + PayloadType
  + clock rate / channels
  + fmtp
  + RTX / RED / FEC 关联
  + RTP Header Extension URI/ID/加密属性
  + RTCP mux / reduced size
  + 媒体方向
  + simulcast / SFrame
  + SSRC / stream params
```

因此，SDP 中 codec 看起来匹配，并不代表最终 RTP 通道一定能工作。PayloadType、Header Extension ID、方向和辅助 codec 的关联都可能单独失败。

## 2. Offer 生成源码路径

`CreateMediaContentOffer` 首先把传入 codec 列表加入媒体描述：

```cpp
offer->AddCodecs(codecs);
```

然后添加 stream parameters，进入 `CreateContentOffer` 处理：

- RTCP mux。
- RTCP reduced size。
- RTP Header Extensions。
- Simulcast。
- RTCP XR receiver reference time。
- 媒体方向和 sender options。

### 2.1 RTP Header Extension ID

Offer 生成时，WebRTC 会为 RTP header extensions 分配 ID，并通过 `PayloadTypeSuggester` 等对象保持 MID、URI 和 ID 的一致性。

Header Extension 的协商单位不是只有 URI：

| 属性 | 影响 |
|---|---|
| URI | 标识扩展语义 |
| ID | RTP 包中实际的扩展编号 |
| encrypt | 是否使用加密扩展形式 |
| direction | 当前媒体方向是否启用 |
| MID/domain | 在哪个 transceiver 或媒体域生效 |

## 3. Answer 生成和扩展匹配

`CreateMediaContentAnswer` 会读取 offer 的扩展和 RTCP 属性，然后调用 `NegotiateRtpHeaderExtensions`。

源码中的核心约束是：

> Answer 对已经 offered 的扩展使用对方 offer 中的 ID。

这避免双方对同一个扩展 URI 使用不同 ID。匹配流程大致是：

```text
本地支持扩展
    ↓ 按 URI 和加密属性查找 offer
找到匹配
    ↓ 使用 offer 的 ID
加入 answer 的 negotiated extensions
```

### 3.1 加密 Header Extension

源码会根据 `enable_encrypted_rtp_header_extensions` 选择：

- 优先使用加密扩展。
- 丢弃本地无法加密的扩展。
- 接受非加密扩展。

这是一个能力和策略问题。即使对端提供了加密扩展，本端也可能因为实现能力或配置选择不使用。

### 3.2 特殊扩展

源码对以下扩展有额外兼容逻辑：

- Generic Frame Descriptor
- Dependency Descriptor
- Absolute Capture Time

即使本地 capability 列表里没有某个 frame descriptor，本端也可能根据 offer 处理兼容路径。不能只从普通扩展循环的第一层逻辑推断最终 answer 列表。

## 4. Codec 匹配和 PayloadType

### 4.1 PayloadType 的会话语义

RTP 包只携带一个数值 PayloadType。真正的 codec 解释来自当前会话映射：

```text
PayloadType
    ↓
Codec name
clock rate / channels
fmtp
RTX/RED/FEC 关联
```

同一个 PayloadType 数值在不同会话里可以代表不同 codec。日志和抓包分析必须关联对应 SDP。

### 4.2 RTX/RED/FEC 不是普通主 codec

辅助 PayloadType 需要关联媒体 codec：

- RTX 使用 `apt` 指向原媒体 PayloadType。
- RED 可能封装多个 PayloadType。
- ULPFEC/FlexFEC 有自己的恢复参数和 SSRC/PayloadType。

只检查 VP8、VP9、H264 或 AV1 主 codec，会遗漏实际重传和恢复路径。

### 4.3 `RtpTransceiver` 的能力校验

`pc/rtp_transceiver.cc` 中的 `VerifyCodecPreferences` 会验证 codec preference 是否存在于发送和接收能力中，并处理媒体 codec 与辅助 codec 的关系。

当设置 codec preferences 时，需要同时满足：

- 至少存在一种媒体 codec。
- Codec 能在发送能力和接收能力中找到。
- 辅助 codec 不会脱离主 codec 孤立出现。
- 媒体类型匹配当前 transceiver。

失败时，问题可能出现在 `SetCodecPreferences`、SDP 生成前的能力检查或媒体通道创建阶段。

## 5. 媒体方向和 RTCP 属性

`CreateMediaContentAnswer` 会根据 offer 和本地方向调用 `NegotiateRtpTransceiverDirection`，并设置：

- `sendrecv`
- `sendonly`
- `recvonly`
- `inactive`

同时协商：

- `rtcp-mux`
- `rtcp-rsize`
- non-sender RTT reference time
- remote estimate
- SFrame
- simulcast

方向不是 UI 状态，而是决定 transceiver、sender、receiver 和媒体通道能否发送或接收的协议结果。

## 6. 从协商到发送器配置

`RtpVideoSender::OnEncodedImage` 最终使用当前 stream config 的：

- `payload_type`
- `payload_name`
- codec 类型
- simulcast index
- RTX/FEC 配置

这说明 SDP 协商结果必须最终落到发送器实际配置。排查“SDP 看起来正确但包不通”时，建议对比：

```text
SDP answer PayloadType
    ↔ RtpConfig payload_type
    ↔ RTP packet PayloadType
    ↔ 接收端 codec map
```

任何一层不一致，都可能造成解码失败、RTX 失效或错误的 codec 选择。

## 7. 源码验证命令

```bash
cd .research/webrtc

# Offer 生成和 Header Extension 协商
git show HEAD:pc/media_session.cc | sed -n '393,730p'

# Transceiver Codec preference 校验
git show HEAD:pc/rtp_transceiver.cc | sed -n '80,140p'

# 视频发送器最终使用 PayloadType
git show HEAD:call/rtp_video_sender.cc | sed -n '590,680p'
```

## 8. 常见故障路径

### 8.1 对端拒绝某个 Codec

检查：

1. Offer 中是否真的包含 codec。
2. Answer 是否保留 codec。
3. fmtp 参数是否兼容。
4. Profile/Level 是否超出对端能力。
5. RTX/RED/FEC 关联是否完整。
6. `RtpTransceiver` preference 是否通过能力校验。

### 8.2 RTP Header Extension 解析错误

检查：

1. SDP offer 和 answer 的 URI。
2. answer 是否沿用了 offer 的 ID。
3. 加密属性是否一致。
4. RTP packet 实际 ID 是否和 negotiated map 一致。
5. MID、Dependency Descriptor 和 Absolute Capture Time 是否在正确 transceiver 生效。

### 8.3 RTCP mux 不生效

检查：

- offer 是否有 `rtcp-mux`。
- answer 是否接受。
- Session options 是否启用。
- 传输层是否把 RTP 和 RTCP 共用正确的 transport。
- RTCP Sender/Receiver 是否因为 mode 或 transport 配置关闭。

## 9. 总结

WebRTC 编解码协商的核心不是“找到相同的 codec name”，而是建立一套完整的会话映射：

1. Codec name、PayloadType、clock rate、channels 和 fmtp 必须一致。
2. RTX、RED、FEC 等辅助 PayloadType 必须关联主媒体 codec。
3. RTP Header Extension 必须同时协商 URI、ID、加密属性和方向。
4. RTCP mux、方向、simulcast、SFrame 和 receiver reference time 会影响媒体通道行为。
5. `RtpTransceiver` 的能力校验是 SDP 之前的重要边界。
6. 最终要把 SDP 协商结果和发送器、接收器实际配置对照起来。

## 10. 参考依据

- [WebRTC `pc/media_session.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/pc/media_session.cc)
- [WebRTC `pc/rtp_transceiver.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/pc/rtp_transceiver.cc)
- [WebRTC `call/rtp_video_sender.cc`](https://webrtc.googlesource.com/src/+/bec03ed3519f28e587be0ba6119a2c153185cf72/call/rtp_video_sender.cc)
