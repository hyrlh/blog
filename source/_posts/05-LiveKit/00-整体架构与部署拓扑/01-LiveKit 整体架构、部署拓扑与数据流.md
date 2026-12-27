---
title: LiveKit 整体架构、部署拓扑与数据流
date: 2026-12-28 02:30:00
tags:
  - LiveKit
  - 架构
  - SFU
  - Redis
  - 部署
  - 源码分析
categories:
  - LiveKit
comments: true
---
本文建立 LiveKit Server、客户端 SDK、信令、媒体传输、Redis、Ingress/Egress 和多节点部署的整体地图。源码基线为 LiveKit Server `fb1bd90963fd79cb0f6fd61926497a802c159682`，客户端 SDK 基线为 `e2af19f5f17ea1005ddb998fe967da63027335e3`。

## 1. 组件地图

```text
Browser / Native SDK
  ├─ WebSocket / signal protocol
  ├─ Publisher PeerConnection
  ├─ Subscriber PeerConnection
  └─ DataChannel
          ↓
LiveKit Server
  ├─ HTTP/API/Auth
  ├─ Signal service
  ├─ RoomService / RoomManager
  ├─ LocalRouter / RedisRouter
  ├─ Participant / Track
  ├─ SFU media router
  ├─ Ingress / Egress / Agent
  └─ metrics / telemetry
          ↓
Redis / shared state / RPC / routing
```

LiveKit 的控制面和媒体面需要分开理解。信令负责 JOIN、发布、订阅、权限、状态同步和重连，媒体面由 WebRTC PeerConnection 承载 RTP、RTCP、DataChannel 和加密传输。

## 2. 单节点部署

单节点适合开发和小规模测试。客户端直接连接一个 LiveKit Server，RoomManager 在本进程创建 room，LocalRouter 管理本节点 participant 和 track。

单节点仍然需要：

- TLS 或反向代理。
- API key/secret token 签发。
- UDP/TCP/ICE 端口。
- 监控和日志。
- 录制或 Egress 时的额外资源。

开发环境中省略 Redis 会让架构看起来简单，但不能推导出多节点部署行为。

## 3. 多节点和 RedisRouter

多节点部署中，任意节点都可能接收客户端 JOIN。Room 需要被分配到一个 owner 节点，其他节点通过 RedisRouter 或 RPC 找到 room 和 participant。

```text
Client A → Node 1 (room owner)
Client B → Node 2
                ↓ RedisRouter / RPC
          Node 1 participant/track state
```

Redis 在这里承担共享路由、room owner、节点发现和消息转发的一部分职责。它不是媒体转发面，RTP 通常仍在客户端和 room owner 之间直接流动。

## 4. Room owner 和迁移

RoomManager 负责创建、查找和销毁 room。Room owner 需要处理：

- 同名 room 的并发创建。
- participant join/leave。
- track publish/unpublish。
- 节点关闭和 room teardown。
- room move 或重新路由。

客户端在 room moved 或 full reconnect 时需要重新建立信令和媒体状态。应用不能只把 Redis key 当成 room 生命周期的唯一事实，必须结合 server event 和 participant state。

## 5. 媒体数据流

```text
Publisher SDK
  → SRTP/RTP
  → LiveKit SFU ingress
  → track router / dynacast / subscriber selection
  → SRTP/RTP
  → Subscriber SDK
```

Server 主要做转发、订阅层选择、带宽控制、RTCP 反馈和 participant/track 管理。它一般不对所有媒体进行解码和重新编码，因此 CPU、内存和网络瓶颈与 MCU 不同。

## 6. 信令数据流

```text
connect(token)
  → WebSocket signal connection
  → JoinRequest
  → JoinResponse
  → participant/track updates
  → publish/subscribe requests
  → reconnect / sync state
```

Server 的 signal service 和客户端 `CoreRoom`/`RTCEngine` 共同维护会话状态。信令断开并不总是媒体断开，客户端会先尝试 signal resume，失败后才 full reconnect。

## 7. Ingress、Egress 和 Agent

Ingress 把 RTMP、WHIP、SIP 或其他输入接入 room。Egress 把 room 中的媒体写入文件、HLS、RTMP 或对象存储。Agent 处理任务型工作，例如转码、AI 或 SIP 等扩展流程。

这些组件通常有独立生命周期和资源约束：

- 输入输出任务不应阻塞 signal goroutine。
- 任务状态需要可重试和可观测。
- room 关闭时要处理未完成任务。
- Redis/RPC 断开时要区分控制面故障和媒体面故障。

## 8. 线程、goroutine 和队列边界

LiveKit Server 以 Go goroutine、channel、worker pool、WebRTC callback 和 router event 组织并发。源码排查应区分：

- signal handler goroutine。
- room/participant state mutation。
- media packet callback。
- Redis pub/sub 和 RPC。
- telemetry/metrics 异步写入。

共享状态必须遵循 room/participant 的锁或串行队列约束。一个事件被成功发送给客户端，不代表媒体 sender 已立即完成 renegotiation。

## 9. 部署拓扑选择

| 场景 | 拓扑 |
| --- | --- |
| 本地开发 | 单节点，内置 room manager |
| 单区域生产 | 多节点 + Redis + LB |
| 多区域 | region routing + Redis/控制面 + room owner |
| 录制密集 | 独立 Egress worker 和对象存储 |
| 大规模输入 | 独立 Ingress 节点和队列 |
| 高安全要求 | TLS、短期 token、隔离 API 和媒体网段 |

## 10. 版本和验证范围

本文使用 LiveKit Server commit `fb1bd90963fd79cb0f6fd61926497a802c159682`。部署参数、Redis key、RPC 协议和客户端重连细节会随版本变化。本文完成架构和源码路径分析，未在本地运行多节点、Redis 故障转移和跨区域实验。

## 11. 总结

1. LiveKit 控制面、媒体面、路由面和任务面需要分层理解。
2. 单节点 LocalRouter 和多节点 RedisRouter 的一致性边界不同。
3. room owner 是媒体和 participant 状态的核心归属，客户端通过信令感知迁移和重连。
4. Ingress/Egress/Agent 具有独立资源和任务生命周期。
5. 部署选型必须同时考虑信令、媒体 UDP、Redis、录制任务、监控和故障恢复。
