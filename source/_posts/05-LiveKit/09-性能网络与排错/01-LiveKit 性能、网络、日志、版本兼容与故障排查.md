---
title: LiveKit 性能、网络、日志、版本兼容与故障排查
date: 2026-12-28 02:50:00
tags:
  - LiveKit
  - 性能
  - 网络诊断
  - 日志
  - 故障排查
  - 版本兼容
categories:
  - LiveKit
comments: true
---
本文给出 LiveKit 生产故障的分层排查方法，覆盖连接、信令、媒体、DataChannel、Server、Redis、录制任务和版本兼容。

## 1. 先区分故障面

```text
DNS/TLS/URL
  → signal JOIN
  → ICE/DTLS/SRTP
  → publish/subscribe
  → RTP/RTCP/codec
  → render/playback
  → server/router/Redis/task
```

“没有画面”可能是 token、订阅权限、PeerConnection、RTP、浏览器 autoplay 或视频元素问题。必须先定位层次。

## 2. 客户端证据

采集：

- Room state 和 reconnect events。
- signal error/reason。
- publisher/subscriber PeerConnection state。
- ICE candidate pair。
- RTCRtpSender/Receiver stats。
- track publication/subscription state。
- DataChannel buffered amount。
- MediaStreamTrack readyState。

## 3. Server 证据

采集：

- room/participant/track ID。
- server node/region。
- join/publish/subscribe response。
- router state。
- Redis latency/error。
- RTCP feedback和带宽估计。
- egress/ingress task state。
- webhook event ID。

## 4. 性能指标

重点观察：

- 每个 room/participant 的 bitrate。
- server CPU、内存、GC 和 goroutine。
- UDP packet loss、RTT、jitter。
- subscriber 层级、dynacast 和 simulcast。
- Redis p95/p99 latency。
- client decode/render delay。

## 5. 版本兼容矩阵

至少记录：

```text
LiveKit Server
client SDK
@livekit/protocol
浏览器或原生 WebRTC
编解码器
Redis
Ingress/Egress
部署模板
```

只升级客户端或只升级 Server 可能造成协议、权限、重连、DataChannel 或 codec 行为差异。

## 6. 常见故障

### 连接随机失败

检查 DNS、TLS、token 时钟、区域 URL、ICE server、UDP 防火墙和 server readiness。

### 只有部分订阅者卡顿

比较 subscriber 的网络、设备、codec、simulcast layer、RTCP stats 和浏览器负载。不要先假设 room owner 故障。

### 重连后重复 track

检查 LocalParticipant republish、旧 engine teardown、server participant SID 和应用层重复 publish。

### Redis 正常但跨节点异常

检查 room owner、节点心跳、router topic、时钟、网络 ACL 和协议版本。

## 7. 抓包和日志关联

建议使用统一 correlation ID，把：

```text
客户端日志
  ↔ signal message
  ↔ Server room/participant log
  ↔ WebRTC stats
  ↔ packet capture
  ↔ Redis/task log
```

抓包时优先确认 ICE selected pair、DTLS、SRTP、RTP sequence/timestamp、RTCP feedback 和首帧时间。

## 8. 版本和验证范围

本文基于 LiveKit Server `fb1bd90963fd79cb0f6fd61926497a802c159682` 和 JS SDK `e2af19f5f17ea1005ddb998fe967da63027335e3`。未在本地运行完整生产压测和多区域故障演练，具体指标阈值应来自目标环境基线。

## 9. 总结

1. 故障排查必须从 URL、信令、ICE/DTLS、媒体、渲染和后端依赖逐层推进。
2. 客户端事件、Server 日志、WebRTC stats、抓包和 Redis 状态需要关联分析。
3. 性能问题通常是网络、编解码、订阅层级、浏览器负载和 Server 资源的组合。
4. 版本矩阵是兼容性排查的基础。
