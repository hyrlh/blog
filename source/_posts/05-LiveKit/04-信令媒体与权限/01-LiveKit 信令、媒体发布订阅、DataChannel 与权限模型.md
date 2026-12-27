---
title: LiveKit 信令、媒体发布订阅、DataChannel 与权限模型
date: 2026-12-28 02:35:00
tags:
  - LiveKit
  - 信令
  - 发布订阅
  - DataChannel
  - 权限
  - WebRTC
categories:
  - LiveKit
comments: true
---
本文把 LiveKit 的 JOIN、发布、订阅、DataChannel 和权限放在同一条状态链路中分析。源码和协议证据来自 LiveKit Server `fb1bd90963fd79cb0f6fd61926497a802c159682`、JS SDK `e2af19f5f17ea1005ddb998fe967da63027335e3` 及 `@livekit/protocol`。

## 1. JOIN 是会话建立，不是媒体就绪

```text
token + URL
  → signal connect
  → JoinRequest
  → JoinResponse
  → participant state
  → publisher/subscriber transport
  → media track / data channel
```

JoinResponse 可能包含 room 信息、participant 信息、server features、ICE/transport 参数和已有 participant 列表。客户端收到 JOIN 成功后仍要等待 PeerConnection、track subscription 和媒体元素播放。

## 2. 发布状态

本地发布一般经历：

1. capture 获取 LocalTrack。
2. token grant 允许 publish source/codec。
3. signal 发送 publish request。
4. publisher PeerConnection 创建或复用 sender。
5. SDP offer/answer 完成。
6. server 创建 TrackPublication。
7. 远端 participant 收到 publication update。

`LocalTrackPublication`、sender、capture stream 和服务器 publication 是不同对象。任一层失败都可能造成“本地看到已发布但远端没有媒体”。

## 3. 订阅状态

远端订阅也分多层：

```text
客户端订阅意图
  → server permission
  → subscription update
  → subscriber PeerConnection receiver
  → MediaStreamTrack
  → attach/play
```

`RemoteTrackPublication.setSubscribed` 表达客户端意图，服务器还要检查 participant permissions、track source、subscription policy 和 room 状态。收到 TrackSubscribed 事件后仍要处理 autoplay、设备输出和浏览器解码。

## 4. DataChannel

LiveKit 通常在 publisher/subscriber PeerConnection 上协商 DataChannel。消息类型可以分为：

- reliable ordered。
- lossy/低延迟。
- data stream 分片和压缩。
- RPC 或扩展协议。

DataChannel 的 buffered amount 和网络拥塞会影响发送延迟。媒体恢复与 DataChannel 恢复相互独立，不能用 data channel open 判断音视频 ready。

## 5. 权限边界

权限通常来自 JWT grant 和 server-side participant state。需要区分：

- 是否允许加入 room。
- 是否允许 publish。
- 是否允许 publish 特定 source。
- 是否允许 subscribe。
- 是否允许更新 metadata/attributes。
- 是否允许 room admin 操作。

客户端隐藏按钮不是安全边界。服务器必须在 signal handler、room state 和 API handler 中再次校验。

## 6. 权限变更

Participant permission 可能在连接期间更新。客户端会收到 permissions update，并影响后续 publish、subscribe、data 或 room API 操作。已经建立的 sender/receiver 是否立即关闭取决于服务端版本和操作类型，排查时要同时看事件和 PeerConnection 状态。

## 7. 重连和状态同步

Signal reconnect 期间客户端会缓存或丢弃部分事件，恢复后发送 sync state。Full reconnect 会重新 JOIN，并重新建立 publisher/subscriber transport。发布和订阅应具备幂等性，避免重连逻辑重复创建 track。

## 8. 常见故障

### 发布成功但远端无轨道

检查 token grant、publish response、publisher sender、server track publication、远端 participant update 和 subscriber subscription。

### 订阅 true 但无 MediaStreamTrack

检查 server permission、订阅请求、subscriber PeerConnection、RTCRtpReceiver、浏览器 track ended 和 attach/play。

### DataChannel 消息丢失

检查 channel 类型、buffered amount、消息大小、reliable/lossy 配置和重连期间的重新建立。

## 9. 验证命令

```bash
cd .research/livekit-client-sdk-js
cat package.json | grep -E 'version|test|type:check'
# 结合源码检查 CoreRoom、RTCEngine、Participant、TrackPublication、DataChannelManager
cd ../livekit-server
grep -R -n -E 'Join|Publish|Subscribe|Permission|DataPacket' pkg cmd | head -100
```

完整测试受依赖下载和浏览器环境影响，需要在目标 SDK/Server 版本中运行。

## 10. 总结

1. JOIN 成功只建立会话上下文，发布、订阅和播放仍有多个阶段。
2. publication、sender、receiver、MediaStreamTrack 和 HTML 播放对象必须分别验证。
3. 权限必须在服务端执行，客户端 UI 只负责体验。
4. DataChannel、媒体和信令具有不同恢复路径。
5. 重连代码需要保持 publish/subscribe 幂等，并在恢复后同步最终状态。
