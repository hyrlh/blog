---
title: LiveKit JS SDK Room、RTCEngine 与发布订阅状态机
date: 2026-12-28 01:05:00
tags:
  - LiveKit
  - JavaScript SDK
  - RTCEngine
  - Room
  - 发布订阅
  - WebRTC
  - 源码分析
categories:
  - LiveKit
comments: true
---
本文从 LiveKit JavaScript SDK 源码分析前端 `Room`、`CoreRoom`、`RTCEngine`、Participant、TrackPublication 和重连状态机。重点是把“调用 `room.connect()`”拆成信令连接、Publisher/Subscriber PeerConnection、发布预留、订阅意图、事件缓冲和重连恢复几个阶段。

源码基线：

- 仓库：`livekit/client-sdk-js`
- package 版本：`2.26.3`
- commit：`e2af19f5f17ea1005ddb998fe967da63027335e3`
- 主要源码：`src/room/CoreRoom.ts`、`src/room/RTCEngine.ts`、`src/room/Room.ts`、`src/room/participant/Participant.ts`、`src/room/participant/LocalParticipant.ts`、`src/room/track/RemoteTrackPublication.ts`、`src/room/data-channel/*`

## 1. 文章定位

本文面向需要在 Web 前端集成 LiveKit、排查“连接成功但媒体没出来”“重连后订阅状态异常”或理解 SDK 事件时序的读者。Server 侧的 Room/Participant/Track 生命周期见 LiveKit Server 专题。本文不展开浏览器 WebRTC 原生 ICE/DTLS 细节，而是分析 SDK 如何编排这些对象。

## 2. 前端对象地图

```text
Room
  └─ CoreRoom
      ├─ localParticipant: LocalParticipant
      ├─ remoteParticipants: Map<identity, RemoteParticipant>
      ├─ engine: RTCEngine
      │   ├─ signal client
      │   ├─ PCTransportManager
      │   │   ├─ publisher PeerConnection
      │   │   └─ subscriber PeerConnection
      │   ├─ DataChannelManager
      │   └─ reconnect policy
      └─ event emitter

Participant
  └─ TrackPublication
      ├─ LocalTrackPublication
      └─ RemoteTrackPublication
```

`Room` 是应用层入口，`RTCEngine` 承担连接和传输编排，Participant 保存用户状态，TrackPublication 保存发布/订阅意图与媒体对象。把这些层混在一起会导致错误的重连和事件处理。

## 3. `CoreRoom` 的连接状态

`CoreRoom` 的 `state` 至少区分：

- `Disconnected`
- `Connecting`
- `Connected`
- `Reconnecting`
- `SignalReconnecting`

状态不是简单的 WebSocket readyState。SDK 需要区分信令恢复、完整 PeerConnection 重建和初次连接，因为不同阶段应否发出 `Connected`、`Reconnected`、`ParticipantConnected` 或媒体事件不同。

### 3.1 `connect()` 的高层流程

```text
Room.connect(url, token)
    ↓
创建/复用 RTCEngine
    ↓
建立信令连接并发送 JOIN
    ↓
服务器返回 join response
    ↓
创建 publisher/subscriber transports
    ↓
应用 offer/answer 与初始订阅
    ↓
连接状态 Connected
    ↓
发布本地轨道、处理远端 participant/track 事件
```

`CoreRoom` 使用 AbortController 取消过期连接尝试。新的 `connect()` 可以替换旧 attempt，`disconnect()` 也会中止正在等待 transport 的流程。

## 4. RTCEngine 的职责

### 4.1 信令和 PeerConnection 分离

`RTCEngine` 同时管理：

- 信令 client。
- publisher PeerConnection。
- subscriber PeerConnection。
- DataChannel。
- 重新连接策略。
- server region failover。
- join response 和 session 信息。

信令恢复不一定要求媒体 PeerConnection 全部重建。源码把 `Resuming`、`Resumed`、`SignalRestarted`、`Restarted` 和 `Offline` 分开事件化，CoreRoom 再根据事件决定是否进入 reconnecting 或直接恢复 connected。

### 4.2 初始 Offer 和 sender reservation

在正式连接前，SDK 可以为预发布轨道保留 sender。这样本地摄像头在 JOIN 阶段已经知道预期的 transceiver，减少后续 renegotiation。

核心边界是：

```text
预留 sender
  ≠ 已发布 Track
  ≠ 已经有媒体帧
```

预留失败时，SDK 会在 capture 后走普通 publish 流程。调用方不应把 reservation 成功当作远端已经可订阅。

## 5. 事件缓冲和重连

### 5.1 为什么需要 buffered events

连接恢复期间，服务器可能继续发送 participant、track、speaker 和 room update。若 SDK 立即把事件交给 UI，UI 看到的顺序可能和恢复后的最终状态不一致。

`CoreRoom` 在 resuming/restarting 阶段缓冲部分事件，恢复完成后再 `emitBufferedEvents`。初始 connect 期间的旧事件也可能被清空，因为 `Connected` 事件之前的状态会重新以 join response 为准。

### 5.2 Signal reconnect 与 full reconnect

两种恢复路径：

- Signal reconnect：信令连接暂时中断，但媒体传输仍可能存活，SDK 尝试恢复信令并同步状态。
- Full reconnect：关闭并重建 engine/transports，重新加入房间、恢复本地发布和远端订阅。

源码中 `ReconnectPolicy`、重试计数、区域 URL provider 和 abort controller 共同决定是否继续尝试。不能把“浏览器网络恢复”直接等价成“房间已恢复”。

## 6. Participant 状态和更新

`Participant` 通过 participant info 更新：

- identity、sid、metadata、name。
- permissions。
- connection quality。
- active/speaking 状态。
- published track 列表。

更新时，SDK 对比前后状态并发出细粒度事件，如 metadata changed、permissions changed、isSpeaking changed 和 connection quality changed。

### 6.1 远端 Participant 的创建

CoreRoom 收到 Engine 的 participant update 后：

1. 按 identity 查找已有 participant。
2. 创建或更新 `RemoteParticipant`。
3. 把 track publication 更新挂到 participant。
4. 对已消失的 participant 触发断开和资源清理。
5. 再向应用层发出 Room 事件。

UI 层应使用 identity 或 sid 做稳定 key，不能依赖对象实例每次重连都不变。

## 7. TrackPublication 的发布订阅语义

### 7.1 LocalTrackPublication

本地 publication 代表：

- 已发布的 track SID。
- 本地 `LocalTrack`。
- codec、source、muted 状态。
- publish options。
- 重连时是否需要 republish。

“publication 存在”不等于轨道当前有媒体。track 可能被 mute、unpublish、sender 被重新绑定或等待浏览器设备权限。

### 7.2 RemoteTrackPublication

远端 publication 保存客户端对订阅的意图。源码中的 subscribed 状态可以表达：

- 自动订阅。
- 显式取消订阅。
- 服务器尚未确认权限。
- 已订阅但 media track 尚未 attach。
- 重连后等待重新建立。

`setSubscribed(true/false)` 会产生订阅请求，服务端通过信令返回允许或拒绝。应用应区分：

```text
subscription intent
  → subscription permission/status
  → media track subscribed
  → attach 到 HTMLMediaElement
```

### 7.3 远端视频质量和 FEC

RemoteTrackPublication 还可以更新订阅质量、视频层和 FEC protection。某些能力在重连后保留，不一定需要重新进行完整 SDP 协商。排查“视频黑屏但订阅状态为 true”时，要继续检查 receiver、stream state、quality layer 和 media element autoplay。

## 8. 本地发布流程

`LocalParticipant` 在 publish 过程中协调：

1. 等待 signal connected 或使用 reservation。
2. 获取 LocalTrack 和 capture stream。
3. 在 publisher transport 上创建/复用 sender。
4. 生成 offer，等待 answer。
5. 等待服务器确认 publication。
6. 创建 `LocalTrackPublication` 并发出事件。

发布调用可能跨越连接建立和重连。源码使用 Future/Promise 保存等待中的 publish 操作，连接中断时拒绝或重新排队。应用应对 `publishTrack` 的异常做幂等处理，避免在重连期间重复创建摄像头和 sender。

## 9. 远端订阅和浏览器 MediaStream

当 subscriber PeerConnection 收到 `MediaStreamTrack`，RTCEngine 通过 `MediaTrackAdded` 事件通知 CoreRoom。CoreRoom 再根据 track SID 找到 RemoteTrackPublication 和 RemoteParticipant，完成：

```text
RTCRtpReceiver track
  → SDK track wrapper
  → RemoteTrackPublication
  → RemoteParticipant
  → RoomEvent.TrackSubscribed
  → attach(element)
```

track 事件和 publication 事件可能不是同一时刻。先收到 publication 再收到 MediaStreamTrack 是常见顺序，UI 不应要求两者在同一个 tick 内完成。

## 10. DataChannel 和流控

SDK 对 publisher/subscriber DataChannel 做了不同包装，并提供 reliable、lossy、data stream 等抽象。`DCBufferStatusChanged` 用于向上层反映浏览器 buffered amount。

工程上要区分：

- reliable DataChannel 的消息顺序和重传。
- lossy channel 的实时性。
- data stream 的分片、压缩和生命周期。
- signal message 与 RTCDataChannel message 的不同路径。

网络抖动时，媒体恢复和数据通道恢复可能不同步。不能把 data channel open 当作远端视频已经 ready。

## 11. 常见故障排查

### 11.1 `connect()` resolved，但没有远端画面

检查顺序：

1. `Room.state` 是否为 Connected。
2. subscriber PeerConnection 是否建立并收到 `MediaTrackAdded`。
3. RemoteTrackPublication 的 subscribed intent 和 permission 是否允许。
4. TrackSubscribed 事件是否触发。
5. HTMLMediaElement 是否执行 `attach()` 和 `play()`。
6. 浏览器 autoplay、解码器和页面可见性策略是否阻止播放。

### 11.2 重连后本地轨道重复发布

检查：

1. `LocalParticipant` 是否复用了原 LocalTrack。
2. republish promise 是否仍在等待。
3. sender reservation 是否和新的 publisher PeerConnection 绑定。
4. 旧 engine 是否已经关闭。
5. 应用是否在 `Reconnecting` 和 `Reconnected` 事件中再次调用 publish。

### 11.3 订阅状态 true，但没有 track

检查：

1. 服务器是否返回 subscription permission error。
2. 订阅请求是否发到正确 participant/track SID。
3. subscriber transport 是否在 full reconnect 后重新协商。
4. `MediaTrackAdded` 是否因为浏览器 track ended 被丢弃。
5. RemoteTrackPublication 是否仍引用旧的 track wrapper。

## 12. 源码验证命令

```bash
cd .research/livekit-client-sdk-js

# SDK 版本和脚本
cat package.json | sed -n '1,100p'

# Room 状态和 engine 事件
git show e2af19f5f17ea1005ddb998fe967da63027335e3:src/room/CoreRoom.ts

# RTCEngine 信令、发布和重连
git show e2af19f5f17ea1005ddb998fe967da63027335e3:src/room/RTCEngine.ts

# Participant 与 track publication
git show e2af19f5f17ea1005ddb998fe967da63027335e3:src/room/participant/Participant.ts
git show e2af19f5f17ea1005ddb998fe967da63027335e3:src/room/track/RemoteTrackPublication.ts

# 公开测试与类型检查
pnpm test -- --runInBand
pnpm type:check
pnpm lint
```

当前源码仓库的测试脚本是 Vitest，公开类型检查使用 TypeScript。完整测试需要安装 pnpm 依赖，文章只记录命令，不把未运行结果写成通过。

## 13. 版本与兼容性

本文基于 `livekit-client` `2.26.3`。以下实现细节可能随 SDK 版本变化：

- `CoreRoom` 连接状态和事件缓冲策略。
- publisher/subscriber PeerConnection 的复用或重建。
- sender reservation 和 fast publish。
- RemoteTrackPublication 的 FEC、质量层和订阅状态。
- DataChannel stream API 和 worker bundle。

浏览器兼容性还受到 WebRTC codec、autoplay、permissions policy、设备枚举和后台页面策略影响。应同时记录浏览器版本、SDK 版本、Server 版本和协议版本。

## 14. 总结

1. `Room/CoreRoom` 管理应用状态和事件，`RTCEngine` 管理信令、PeerConnection、DataChannel 和重连。
2. `Connecting`、`SignalReconnecting`、`Reconnecting` 和 `Connected` 对应不同恢复阶段，不能只看一个布尔值。
3. sender reservation、LocalTrackPublication、RemoteTrackPublication 和实际 MediaStreamTrack 是四个不同层次。
4. 订阅意图、服务器权限、接收器建立和 HTML 播放分别需要验证。
5. signal reconnect 可以保留媒体连接，full reconnect 则会重建 engine/transports 并恢复发布订阅。
6. 排查前端问题时必须同时对照 SDK 事件、浏览器 WebRTC 状态和 Server participant/track 事件。
