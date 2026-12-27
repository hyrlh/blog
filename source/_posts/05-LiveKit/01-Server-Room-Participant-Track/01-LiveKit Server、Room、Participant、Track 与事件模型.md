---
title: LiveKit Server、Room、Participant、Track 与事件模型
date: 2026-12-27 23:50:00
tags:
  - LiveKit
  - Server
  - Room
  - Participant
  - Track
  - 源码分析
categories:
  - LiveKit
comments: true
---
本文分析 LiveKit Server 中最核心的一条对象链路：`Server` 如何启动，`Room` 如何被分配和创建，`Participant` 如何从信令连接进入活动状态，`Track` 如何发布、订阅和移除，以及这些状态变化如何通过监听器、持久化和 telemetry 事件向外传播。

这篇文章的目标不是列举 API，而是回答几个源码阅读时最容易混淆的问题：

- `RoomService`、`RoomManager` 和 `rtc.Room` 分别负责什么？
- 一个房间的“存在”为什么同时出现在对象存储、路由表和内存 map 中？
- `Participant` 什么时候算加入，什么时候才算真正建立媒体连接？
- `MediaTrack` 如何从发布者进入房间级 track 索引，再被订阅者解析？
- participant update、room store、webhook 和 analytics 事件之间是什么关系？
- 创建和删除同名房间同时发生时，源码怎样避免半删除状态？

## 0. 源码快照和证据范围

本文使用本地源码快照 `.research/livekit-server`。

| 项目 | 值 |
|---|---|
| 仓库 | `livekit-server` |
| 分析提交 | `fb1bd90963fd79cb0f6fd61926497a802c159682` |
| 提交时间 | 2026-12-27 12:31:21 +02:00 |
| Server 版本 | `1.14.1`，见 `version/version.go` |
| Go 模块版本 | `go 1.26.9`，见 `go.mod` |
| 本文验证环境 | macOS arm64，Go 1.27.5 |
| 主要范围 | Server、Room、Participant、MediaTrack、DataTrack、事件和生命周期 |

关键结论对应的源码位置如下。

| 主题 | 主要源码位置 | 关键符号 |
|---|---|---|
| 进程启动和依赖装配 | `cmd/server/main.go`、`pkg/service/wire_gen.go` | `startServer`、`InitializeServer` |
| HTTP/Twirp 服务 | `pkg/service/server.go` | `NewLivekitServer`、`LivekitServer.Start` |
| 控制面房间 API | `pkg/service/roomservice.go` | `RoomService.CreateRoom`、`DeleteRoom` |
| 房间分配和持久化 | `pkg/service/roomallocator.go` | `StandardRoomAllocator.CreateRoom`、`SelectRoomNode` |
| 节点和跨节点路由 | `pkg/routing/localrouter.go`、`pkg/routing/redisrouter.go` | `LocalRouter`、`RedisRouter` |
| RTC 节点房间管理 | `pkg/service/roommanager.go` | `RoomManager.getOrCreateRoom`、`StartSession`、`deleteRoom` |
| 信令接入 | `pkg/service/signal.go` | `SignalServer.RelaySignal`、`defaultSessionHandler.HandleSession` |
| 房间和参与者 | `pkg/rtc/room.go` | `Room`、`NewRoom`、`Join`、`RemoveParticipant` |
| 参与者状态和媒体 | `pkg/rtc/participant.go` | `ParticipantImpl`、`NewParticipant`、`Close`、`updateState` |
| 房间级 track 索引 | `pkg/rtc/roomtrackmanager.go` | `RoomTrackManager`、`ResolveMediaTrackForSubscriber` |
| 媒体和数据 track | `pkg/rtc/mediatrack.go`、`pkg/rtc/datatrack.go` | `MediaTrack`、`DataTrack` |
| 监听器和事件入口 | `pkg/rtc/types/interfaces.go`、`pkg/rtc/room.go` | `LocalParticipantListener`、`ParticipantTelemetryListener` |
| webhook 和 analytics | `pkg/telemetry/events.go`、`telemetryservice.go` | `RoomStarted`、`ParticipantActive`、`TrackPublished` |
| 生命周期和竞态测试 | `pkg/rtc/room_test.go`、`pkg/service/roommanager_teardown_test.go`、`test/createdelete_race_test.go` | `TestRoomClosure`、`TestCreateRoomRacesDeleteRoom` |

本文区分三种证据。

1. **源码事实**。可以直接由结构体、函数和调用关系确认。
2. **调用链推断**。由多个源码位置串起来得到，文中会说明推断边界。
3. **实验结果**。来自本文记录的测试命令和运行环境，不把单机结果扩大成所有平台都相同。

## 1. Server 不是一个对象，它是几条职责链的装配结果

### 1.1 进程入口

启动路径从 `cmd/server/main.go` 的 `startServer` 开始。它依次完成配置读取、API key 校验、TURN 配置加载、节点创建、Prometheus 初始化和 `service.InitializeServer` 调用，最后调用 `server.Start()`。

```text
cmd/server/main.go:startServer
        ↓
service.InitializeServer
        ↓
LivekitServer
        ↓
router、room allocator、room manager、signal server
        ↓
HTTP/Twirp、RTC signal、WHIP、Prometheus、debug handler
```

`pkg/service/wire_gen.go` 是 Wire 生成的装配代码。它把 Redis client、PSRPC message bus、router、object store、room allocator、telemetry、RoomService、RTCService、RoomManager、SignalServer 和 `LivekitServer` 串在一起。

### 1.2 控制面和 RTC 节点面

LiveKit Server 中至少可以区分两条职责链。

| 链路 | 主要对象 | 负责内容 |
|---|---|---|
| 控制面 | `RoomService`、`StandardRoomAllocator`、`Router`、ObjectStore | API 权限、房间元数据、节点选择、持久化和跨节点 RPC |
| RTC 节点面 | `RoomManager`、`rtc.Room`、`ParticipantImpl` | 信令会话、PeerConnection、发布订阅、房间内状态和数据转发 |
| 观测面 | `TelemetryService`、Prometheus、Webhook notifier | analytics、webhook、统计 worker 和指标 |
| 进程面 | `LivekitServer` | HTTP 服务、信令服务、路由启动和优雅停止 |

`RoomService` 可以接收一个创建房间的 API 请求，但它不直接持有 `rtc.Room`。真正的内存房间对象由被选中的 RTC 节点上的 `RoomManager` 创建。

### 1.3 组件关系图

```text
HTTP/Twirp API
    │
    ▼
RoomService ──► StandardRoomAllocator ──► ObjectStore
    │                         │
    │                         └──────────► Router
    │                                        ├─ LocalRouter
    │                                        └─ RedisRouter
    │
    └─ router.CreateRoom
                    │
                    ▼
             RoomManager RPC
                    │
                    ▼
             rtc.Room
              ├─ ParticipantImpl
              │    ├─ TransportManager
              │    ├─ UpTrackManager
              │    ├─ UpDataTrackManager
              │    └─ SubscriptionManager
              └─ RoomTrackManager
                   ├─ MediaTrack
                   └─ DataTrack

ParticipantImpl ── listener ──► Room
ParticipantImpl ── telemetry listener ──► TelemetryService
Room callbacks ──► ObjectStore、Router cleanup、Webhook、Analytics
```

## 2. RoomService 创建房间时发生了什么

### 2.1 API 层先做权限和限制检查

`pkg/service/roomservice.go` 中的 `RoomService.CreateRoom` 主要做四件事。

1. 记录 API 请求和日志字段。
2. 检查创建权限、房间名长度、metadata 大小、agent dispatch 数量和相关限制。
3. 调用 `roomAllocator.SelectRoomNode` 选择或保留 RTC 节点。
4. 调用 `router.CreateRoom`，把请求路由到目标节点。

因此，RoomService 是控制面入口。它负责请求合法性和路由，不负责创建房间中的 participant map 或 WebRTC transport。

### 2.2 StandardRoomAllocator 维护共享房间记录

`StandardRoomAllocator.CreateRoom` 先对房间名加 store lock，锁的默认等待时间是 5 秒。随后它尝试加载已有的 `livekit.Room` 和 `livekit.RoomInternal`。

如果房间不存在，allocator 会创建：

- 房间 SID
- 房间名
- 创建时间和毫秒级创建时间
- TURN password
- 默认空房间超时、离开超时和最大 participant 数
- 默认启用的 codec
- `RoomInternal` 中的 playout delay、sync streams、agent、egress 等配置

如果房间已经存在，allocator 会在现有记录上应用请求中的 timeout、metadata、egress、agents、playout delay 和 sync streams 等字段。命名 room preset 也在这一层展开。

最后，allocator 把房间 proto 和 internal proto 写入 ObjectStore。

```text
CreateRoomRequest
    ↓
LockRoom(roomName)
    ↓
LoadRoom(roomName)
    ├─ 不存在，创建 Room 和 RoomInternal
    └─ 已存在，合并请求和 preset
    ↓
StoreRoom(room, internal)
    ↓
返回给 RoomManager
```

这里的 `livekit.Room` 是共享状态的序列化表示。它不是 `pkg/rtc/room.go` 中的内存 `Room`。

### 2.3 节点选择和房间归属

`StandardRoomAllocator.SelectRoomNode` 先查询 `Router.GetNodeForRoom`。

- 已有可用节点时，继续使用该节点。
- 节点不可用或没有记录时，从可用节点中选择一个。
- 如果请求指定了 `node_id`，优先使用指定节点。
- 选定后调用 `Router.SetNodeForRoom` 写入房间到节点的映射。

单节点环境使用 `LocalRouter`，所有房间都返回当前节点。启用 Redis 时使用 `RedisRouter`，房间到节点的映射保存在 Redis hash `room_node_map`，节点信息保存在 `nodes` hash。

`RedisRouter.GetOrClaimNodeForRoom` 使用 Redis 脚本执行一次性的 `HSETNX`。这一步保证两个节点同时尝试接管一个房间时，只有一个节点能够完成 claim。

### 2.4 RoomManager 才创建内存房间

路由完成后，RoomManager 的 `CreateRoom` 调用 `getOrCreateRoom`。关键步骤是：

1. 查找当前节点的 `rooms` map。
2. 如果找到房间，先调用 `room.Hold()`，防止后台清理在请求结束前关闭它。
3. 如果找到正在 teardown 的同名房间，等待它的 `Cleaned()` 通知。
4. 使用 `nameLocks` 对单个房间名串行化创建和 teardown。
5. 调用 `claimRoomNode`，防止当前节点在别的节点持有房间时创建第二份房间。
6. 调用 `roomAllocator.CreateRoom` 获取共享房间状态。
7. 创建 `rtc.NewRoom`。
8. 注册 room topic 和 agent dispatch topic。
9. 安装 `OnClose`、`OnRoomUpdated` 和 `OnParticipantChanged` 回调。
10. 将 `rtc.Room` 放入 `RoomManager.rooms`，释放 name lock，再对新房间增加 hold。

```text
RoomManager.getOrCreateRoom
    ↓
currentRoom / Hold / Cleaned
    ↓
per-name nameLocks
    ↓
claimRoomNode
    ↓
roomAllocator.CreateRoom
    ↓
rtc.NewRoom
    ↓
register RPC topics
    ↓
install lifecycle callbacks
    ↓
rooms[roomName] = newRoom
```

`RoomManager` 的 `rooms` map 是 RTC 节点本地状态。ObjectStore 里的房间记录是共享控制面状态。Redis router 中的 room-node entry 是路由状态。三者需要在创建和删除流程中保持一致。

## 3. 同名创建和删除为什么需要两层保护

当前提交修复的就是 CreateRoom 和 DeleteRoom 竞态。核心问题是，一个旧房间 teardown 可能还在删除 store 记录，而同名新房间已经开始创建。如果两者顺序处理不当，可能出现以下半删除状态：

- CreateRoom 已经返回成功。
- 新房间的对象已经短暂存在。
- 旧房间的 teardown 又把同名 store 记录删除。
- 后续 ListRooms 看不到新房间，但继续 CreateRoom 仍然返回成功。

### 3.1 `nameLocks` 串行化同名房间

`getOrCreateRoom` 发现同名房间正在关闭时，不会立即替换。它等待旧房间的 `Cleaned()` channel，最多等待 `closingRoomWait`。默认等待超时后返回 `ErrRoomClosing`。

这条规则只针对同一个房间名。`TestCreateRoomDoesNotWaitForAnotherRoomsTeardown` 验证房间 A 的 teardown 被阻塞时，房间 B 仍然可以创建。

### 3.2 teardown 的删除顺序

`RoomManager.deleteRoom` 有一个关键顺序：

```text
roomStore.DeleteRoom
        ↓
router.ClearRoomState
        ↓
从 RoomManager.rooms 删除旧对象
        ↓
room.MarkCleaned
```

先删除共享 store，再删除 room-node entry。这样在节点映射仍然存在时，新的 CreateRoom 会继续被路由到正在 teardown 的节点，并等待 `Cleaned()`，而不会被另一个节点重新创建。

如果先清除 room-node entry，新的请求可能被分配到其他节点。其他节点看到旧 store 记录后可能复用它，最后又被原节点的 teardown 删除。

### 3.3 创建完成后恢复节点映射

旧房间 teardown 可能清除了 room-node entry。新的 `getOrCreateRoom` 在完成等待后会再次执行 `claimRoomNode`，保证新房间仍然有节点归属。

`TestCreateRoomRestoresNodeEntryClearedByTeardown` 专门覆盖了这个多节点场景。

### 3.4 测试反映的实际不变量

`pkg/service/roommanager_teardown_test.go` 和 `test/createdelete_race_test.go` 验证了以下不变量：

| 不变量 | 保护逻辑 |
|---|---|
| 删除未完成时不能替换同名房间 | `Cleaned()` 和 `closingRoomWait` |
| 一个房间名同时只有一个创建或 teardown | `nameLocks` |
| 不同房间名互不阻塞 | 每个名称独立加锁 |
| 另一节点持有房间时不能本地创建 | `claimRoomNode` |
| room store 删除和 room-node 删除有固定顺序 | `deleteRoom` |
| 创建返回成功后房间必须仍可列出 | store 写入和 teardown 串行化 |

## 4. `rtc.Room` 的状态和生命周期

### 4.1 Room 内部保存什么

`pkg/rtc/room.go` 的 `Room` 同时保存共享 proto 视图和 RTC 运行时状态。

| 字段 | 作用 |
|---|---|
| `protoRoom` | 房间对外的 proto 状态，例如 SID、metadata、timeout 和 participant 数量 |
| `internal` | egress、agent、playout delay、sync streams 等内部配置 |
| `participants` | `identity -> LocalParticipant` 的本地 participant map |
| `participantOpts` | auto subscribe 等 join 选项 |
| `participantRequestSources` | participant 信令请求源 |
| `trackManager` | 房间级媒体 track 和 data track 索引 |
| `closed` | 房间是否开始关闭 |
| `cleaned` | ObjectStore、路由和 RoomManager map 是否已完成 teardown |
| `holds` | 正在使用房间的临时引用数量 |
| `onParticipantChanged` | 房间管理层的持久化回调 |
| `onRoomUpdated` | room proto 更新后的持久化回调 |
| `onClose` | 房间关闭后的管理层回调 |

`NewRoom` 会复制传入的 room proto，补齐 empty timeout、departure timeout 和 creation time，创建 `RoomTrackManager`，创建 data message cache，并启动音量、连接质量、状态更新和模拟清理 worker。

### 4.2 Hold 和 Release

RoomManager 在 API 和 session 处理期间调用 `Hold`。`Hold` 会先获取 room lock，再判断房间是否已经关闭。关闭中的房间无法增加新的 hold。

后台 `CloseIfEmpty` 检查 `holds`。只要仍有 hold，就不会关闭房间。这避免了房间刚被请求取出就被后台 idle worker 关闭。

### 4.3 Join 的顺序

`Room.Join` 在 room lock 下执行以下操作：

1. 拒绝已关闭的房间。
2. 拒绝相同 identity 已存在的 participant。
3. 检查最大 participant 数，agent 和 egress 等 dependent participant 不计入普通数量。
4. 记录第一个普通 participant 的 `joinedAt`。
5. 启动 room agent 的 participant job。
6. 写入 participant、options 和 request source map。
7. 执行 `onParticipantChanged`。
8. 注册一分钟 join watchdog，未完成 `Verify` 的 participant 会被移除。
9. 构造 `JoinResponse` 并发送给 participant。
10. 根据协议能力启动已有 track 的订阅或 subscriber negotiation。

`JoinResponse` 发送成功后，participant 状态才从 JOINING 进入 JOINED。这样可以避免 participant update 先于 JoinResponse 发给客户端。

### 4.4 CloseIfEmpty 的两种超时

`Room.CloseIfEmpty` 会区分两个时间点：

- 从未有普通 participant 加入时，使用 `EmptyTimeout`。
- 曾经有人加入，最后一个普通 participant 离开后，使用 `DepartureTimeout`。

函数还会跳过以下情况：

- 房间已经关闭。
- 仍有 hold。
- 仍有非 dependent participant。

`LivekitServer.backgroundWorker` 每秒调用 `RoomManager.CloseIdleRooms`，再由每个 room 判断是否真的达到超时。

### 4.5 Room.Close 和 Cleaned 不是同一时刻

`Room.Close` 先关闭 `closed` channel，再关闭所有 participant，停止 proto proxy，最后执行 `onClose` 回调。

`Cleaned` channel 由 `RoomManager.deleteRoom` 在 ObjectStore 删除、router 清理和 `rooms` map 删除完成后调用 `MarkCleaned` 才关闭。

```text
Room.Close
    ↓
participant.Close
    ↓
room onClose callback
    ↓
ObjectStore.DeleteRoom
    ↓
Router.ClearRoomState
    ↓
remove RoomManager.rooms entry
    ↓
Room.MarkCleaned
```

因此，`IsClosed()` 只表示房间不再接受新的运行时操作。`Cleaned()` 才表示同名房间可以安全地开始下一轮创建。

## 5. Participant 从信令连接到活动媒体连接

### 5.1 信令接入路径

普通信令连接经过 `SignalServer.RelaySignal`。它读取第一个 `StartSession`，转换成 `routing.ParticipantInit`，创建消息 source 和 sink，再交给 `defaultSessionHandler.HandleSession`。

`HandleSession` 会查询房间的 RTC node。只有当前节点是房间的 owner 时，才调用 `RoomManager.StartSession`。跨节点环境中，RedisRouter 负责把信令流转发到正确节点。

```text
SignalServer.RelaySignal
    ↓
ParticipantInitFromStartSession
    ↓
defaultSessionHandler.HandleSession
    ↓
Router.GetNodeForRoom
    ↓
RoomManager.StartSession
```

### 5.2 StartSession 的三个分支

`RoomManager.StartSession` 先检查 connect limits，再获取或创建房间。

之后根据当前 participant 状态进入三条分支。

#### 新 participant

创建新的 SID 和 logger，读取客户端配置，构造 `rtc.ParticipantParams`，调用 `rtc.NewParticipant`，最后调用 `room.Join`。

#### reconnect

如果 identity 已经存在且 `pi.Reconnect` 为真，保留原 participant SID，替换 request source 和 response sink，执行 `room.ResumeParticipant`，发送 reconnect response，重新触发 ICE restart，并异步处理 sync state。

#### duplicate identity

如果 identity 已经存在但不是 reconnect，当前 session 会调用 `room.RemoveParticipant`，原因是 `ParticipantCloseReasonDuplicateIdentity`，然后创建新的 session。

如果 reconnect 请求找不到原 participant，Server 会给客户端发送要求 full reconnect 的 leave response，而不会创建一个状态不完整的新 session。

### 5.3 NewParticipant 组装的子系统

`ParticipantImpl` 不是只有一个 PeerConnection。它在构造时初始化多组相互协作的管理器。

| 子系统 | 作用 |
|---|---|
| `TransportManager` | publisher、subscriber、ICE、SDP、DataChannel 和连接状态 |
| `UpTrackManager` | 本 participant 发布的媒体 track |
| `UpDataTrackManager` | 本 participant 发布的 data track |
| `SubscriptionManager` | 订阅其他 participant 的媒体和数据 track |
| `signalling`、`signalHandler`、`signaller` | 信令消息解析、排队和发送 |
| `supervisor` | publication error 等连接级监督 |
| `metricsCollector`、`metricsReporter` | participant 和传输统计 |
| `participantListener` | 把状态和 track 事件交给 Room |
| `telemetryListener` | 把发布订阅事件交给 telemetry |

RoomManager 把 `room.LocalParticipantListener()` 和 `room.ParticipantTelemetryListener()` 注入到 `ParticipantParams`。这一步把 participant 层和 room 层连接起来。

### 5.4 Participant 状态机

源码中的基本状态顺序是：

```text
JOINING
   ↓ SendJoinResponse 成功
JOINED
   ↓ 主传输初次建立
ACTIVE
   ↓ ParticipantImpl.Close
DISCONNECTED
```

对应实现位置如下：

- `NewParticipant` 把初始状态设为 `JOINING`。
- `SendJoinResponse` 在 JoinResponse 写出后调用 `updateState(JOINED)`。
- `onPrimaryTransportInitialConnected` 调用 `updateState(ACTIVE)`。
- `Close` 调用 `updateState(DISCONNECTED)`，关闭 `disconnected` channel。
- `updateState` 使用 atomic CAS，并忽略逆序状态更新。

`IsReady` 对普通 session 认为 JOINED 和 ACTIVE 都可发送 participant update。迁移中的 participant 还要等待 reconnect response 发出，这部分是迁移专用约束。

### 5.5 Session worker

`RoomManager.rtcSessionWorker` 在独立 goroutine 中运行。它监听：

- participant 的 `Disconnected()` channel
- 五分钟 token refresh ticker
- request source 的信令消息

信令 source 关闭时，worker 根据当前 source 是否仍然属于该 participant，调用 `HandleSignalSourceClose`，避免旧连接关闭误伤已恢复的新连接。

## 6. Track 从发布请求到房间订阅

### 6.1 Pending track 和 published track

客户端的 AddTrack 请求不会立刻变成可转发的 `MediaTrack`。Participant 先把请求放入 pending track 集合，等待后续 SDP、codec、MID、RID 和实际 RTP receiver 对齐。

`ParticipantImpl.addMediaTrack` 负责创建 `MediaTrack`，并把它加入 `UpTrackManager`。这个过程会保存：

- track ID
- signal CID、codec CID 和 SDP CID
- TrackInfo
- publisher 身份和 participant SID
- codec 列表和 simulcast layer
- MediaTrackReceiver
- audio loss proxy
- video 或 audio dynacast manager

当第一路 receiver 成功绑定后，`handleTrackPublished` 通过 participant listener 发出 `OnTrackPublished`。

### 6.2 Participant listener 如何进入 Room

Participant 的监听器接口定义在 `pkg/rtc/types/interfaces.go`。Room 在 `pkg/rtc/room.go` 中用 `localParticipantListener` 实现它。

```text
ParticipantImpl.listener().OnTrackPublished
    ↓
localParticipantListener.OnTrackPublished
    ↓
Room.onTrackPublished
    ↓
RoomTrackManager.AddTrack
    ↓
broadcastParticipantState
    ↓
对已有 participant 触发 SubscribeToTrack
```

`OnTrackUpdated`、`OnTrackUnpublished`、`OnDataTrackPublished` 和 `OnDataTrackUnpublished` 也沿着同一条 listener 链路进入 Room。

### 6.3 Room.onTrackPublished 的工作

`Room.onTrackPublished` 不是简单地把 track 放进 map，它还负责房间级副作用。

1. 调用 `trackManager.AddTrack`。
2. 广播 publisher 的 participant state。
3. 在 room lock 外筛选可自动订阅的 active participant。
4. 对每个订阅者调用 `SubscribeToTrack`。
5. 更新 `hasPublished`。
6. 第一次发布时启动 publisher agent job。
7. 根据 room egress 配置启动 participant 或 track egress。
8. 调用 `onParticipantChanged`，让 RoomManager 持久化 participant。

源码刻意在释放 room read lock 后再调用 `SubscribeToTrack`。WHIP one-shot participant 的 track resolver 可能重新获取 room lock。如果持锁调用订阅，会形成死锁。

`TestTrackPublishedSubscribesWithoutRoomLock` 和 `TestNewTrack` 覆盖了这一约束。

### 6.4 Track unpublished 的清理

`MediaTrack` 在 `addMediaTrack` 中注册 close callback。track 关闭时会：

- 清除 supervisor 中的 published track。
- 发送 telemetry `OnTrackUnpublished`。
- 处理同一 CID 后面的 queued replacement。
- 清理 pending track。
- 调用 participant listener 的 `OnTrackUnpublished`。

Room 收到回调后调用 `RoomTrackManager.RemoveTrack`，广播更新，并触发 `onParticipantChanged`。如果 participant 整体关闭，`Room.RemoveParticipant` 还会遍历并移除其所有媒体和 data track。

### 6.5 DataTrack 的路径

DataTrack 走独立的 `UpDataTrackManager` 和 `DataTrack` 类型，但房间层仍然使用同一套 listener 和 `RoomTrackManager` 思路。

- `Room.onDataTrackPublished` 将 data track 加入 data track map。
- 按 `AutoSubscribeDataTrack` 选择已有 participant。
- 订阅请求进入 `SubscribeToDataTrack`。
- `Room.ResolveDataTrackForSubscriber` 返回 data track、publisher 和变更/移除 notifier。
- data message 由 `Room.onDataMessage` 统一规范化、缓存可靠消息并广播。

Reliable data message 在缓存前就会被规范化，保证 joining participant replay 到的消息和在线 participant 收到的消息一致。`Room` 还通过 `UserPacketDeduper` 防止重复 user packet 被再次广播。

## 7. RoomTrackManager 如何让订阅解析稳定

`RoomTrackManager` 维护两个索引：

```text
tracks    map[TrackID][]*TrackInfo
dataTracks map[TrackID][]*DataTrackInfo
```

一个 track ID 可能暂时对应多个 track。源码选择最早加入的 open track 作为当前解析结果，直到它被移除。

### 7.1 AddTrack

`AddTrack` 先检查 `track.IsOpen()`。如果 track 已关闭，直接忽略。插入后再次检查 open 状态，处理“插入前后刚好关闭”的竞态。

同一 track 对象重复加入会被忽略。成功加入后调用 `NotifyTrackChanged`。

### 7.2 RemoveTrack

`RemoveTrack` 只删除传入的同一个 track 对象，不会因为 track ID 相同而删除其他对象。最后一个对象被删除时，它会：

- 通知 remove notifier。
- 移除 changed notifier。
- 移除 removed notifier。

这使得订阅者可以等待 track 出现、替换或删除，而不需要轮询整个房间。

### 7.3 ResolveMediaTrackForSubscriber

Room 解析媒体 track 时会返回：

- 当前 `TrackInfo`
- publisher identity 和 publisher SID
- track changed notifier
- track removed notifier
- publisher 对 subscriber 的权限结果

如果 track 不存在，函数返回空结果，并且不会为未知 track ID 创建 notifier。`TestUnknownTracksDoNotCreateRoomNotifiers` 验证了这一点。

权限检查位于 Room 层。只有找到 publisher participant 后，才调用 publisher 的 `HasPermission(trackID, subscriberIdentity)`。隐藏 participant 和特殊角色会走豁免逻辑。

### 7.4 MediaTrack 不是单纯的 RTP 包容器

`MediaTrack` 嵌入 `MediaTrackReceiver` 和 `MediaLossProxy`，并可能拥有 dynacast manager。

它负责承接：

- RTP receiver 绑定
- codec 和 simulcast layer
- subscriber receiver 创建
- audio loss feedback
- dynacast 订阅需求
- codec regression
- track restart 和迁移状态
- track 级 RTP 统计

房间层只负责把它注册为可解析的 published track。真正的包转发、receiver、pacer 和 codec 选择继续由 `pkg/sfu` 和 `MediaTrackReceiver` 完成。

## 8. 事件模型分成状态广播和 telemetry 两层

### 8.1 第一层是协议状态广播

Room 使用 `broadcastParticipantState` 向客户端发送 participant update。它处理：

- hidden participant 过滤
- source participant 是否接收自己的更新
- participant update 合并
- publisher update 节流
- disconnected update 不被普通节流延迟
- 按 target size 批量发送
- participant 侧的 version cache 和乱序保护

Participant 的 `SendParticipantUpdate` 还会在 JoinResponse 发送前把更新放进 `queuedUpdates`，等 signaller handshake 打开后再发送。

这一层的目标是让客户端看到一致的房间状态。它不等同于 webhook 或 analytics。

### 8.2 第二层是 ParticipantTelemetryListener

`Room.ParticipantTelemetryListener()` 返回 `participantTelemetryListener`。它把 participant 和 track 级事件转到 `TelemetryService`。

这个监听器的 `eventRoom()` 根据配置决定 webhook 和 analytics 中携带完整房间信息，或者只携带房间 SID 和名称。

常见事件映射如下。

| 触发点 | Room/Participant 回调 | Telemetry 方法 | 外部含义 |
|---|---|---|---|
| Room 创建完成 | `RoomManager.getOrCreateRoom` | `RoomStarted` | 房间开始存在 |
| 信令 session 加入 | `StartSession` | `ParticipantJoined` | 已建立信令连接 |
| 主传输建立 | `Room.onStateChange(ACTIVE)` | `ParticipantActive` | 已建立媒体连接 |
| participant 恢复 | `ResumeParticipant` | `ParticipantResumed` | reconnect 或 ICE restart 成功进入恢复流程 |
| Track 发布请求 | `ParticipantImpl` telemetry listener | `TrackPublishRequested` | 收到发布意图 |
| Track 发布成功 | `handleTrackPublished` | `TrackPublished` | track 已绑定并进入 Room |
| Track 订阅成功 | `SubscriptionManager` 回调 | `TrackSubscribed` | subscriber 建立下行 track |
| Track 取消订阅 | `SubscriptionManager` 回调 | `TrackUnsubscribed` | 下行 track 被移除 |
| participant 关闭 | RoomManager close callback | `ParticipantLeft` | session 结束或连接中止 |
| Room teardown 完成前 | `RoomManager` 的 `OnClose` | `RoomEnded` | 房间结束 |

### 8.3 ParticipantJoined 和 ParticipantActive 不是同一个事件

Telemetry 接口的注释已经明确区分：

- `ParticipantJoined` 表示 participant 建立了信令连接。
- `ParticipantActive` 表示 participant 建立了媒体连接。
- `ParticipantLeft` 只在 participant 曾经进入 active 统计状态时才算完整离开。

`telemetry/events.go` 中，真正的 `webhook.EventParticipantJoined` 是在 `ParticipantActive` 中发送的。若 participant 从未 active，最终可能发送 `EventParticipantConnectionAborted`，而不是正常的 participant left。

所以调试“客户端已连接但 webhook 没有 participant_joined”时，不能只检查 `StartSession` 是否成功，还要检查 `onPrimaryTransportInitialConnected` 是否走到 ACTIVE。

### 8.4 Telemetry 是异步队列

`telemetryService` 使用 `jobsQueue` 排队事件，并为 participant 维护 stats worker。`RoomStarted`、participant 事件和 track 事件都会进入队列，之后再发送 webhook 或 analytics。

这带来两个工程事实：

1. 回调函数返回，不代表 webhook 已经发出。
2. Server 停止时必须调用 `TelemetryService.Stop`，源码会等待已经入队的任务，最长等待由 `stopTimeout` 约束。

`ReferenceGuard` 用于把 participant joined、active 和 left 的统计 worker 生命周期连接起来，避免迟到的 active 事件在 participant 已经结束后重新创建一个无法释放的 worker。

## 9. 一次完整的发布流程

下面把一个普通 participant 发布摄像头的过程串起来。

```text
1. 客户端建立信令连接
        ↓
2. SignalServer.RelaySignal 读取 StartSession
        ↓
3. Router 找到房间 owner
        ↓
4. RoomManager.StartSession 获取或创建 rtc.Room
        ↓
5. NewParticipant 创建 ParticipantImpl
        ↓
6. Room.Join 写入 participants map 并发送 JoinResponse
        ↓
7. JoinResponse 后 participant = JOINED
        ↓
8. 主传输建立，participant = ACTIVE
        ↓
9. Room.onStateChange 触发 ParticipantActive 和已有 track 订阅
        ↓
10. AddTrack 请求进入 pendingTracks
        ↓
11. SDP、codec、MID、RTP receiver 对齐
        ↓
12. addMediaTrack 创建 MediaTrack
        ↓
13. handleTrackPublished 调用 OnTrackPublished
        ↓
14. Room.onTrackPublished 加入 RoomTrackManager
        ↓
15. 向 active 且允许自动订阅的 participant 调用 SubscribeToTrack
        ↓
16. SubscriptionManager 解析 TrackInfo，创建订阅下行
        ↓
17. TelemetryService 异步发送 track published/subscribed 事件
```

这里有两个容易误读的点：

- `AddTrack` 请求成功不等于 track 已发布。必须等待 receiver 绑定和 `handleTrackPublished`。
- RoomTrackManager 中有 track 只表示房间可以解析它，不代表每个订阅者都已经成功建立下行。

## 10. 离开流程和房间 teardown

participant 离开时，典型路径如下：

```text
Transport failure / LeaveRequest / Admin remove
        ↓
ParticipantImpl.Close
        ↓
state = DISCONNECTED
        ↓
Room.onStateChange
        ↓
Room.RemoveParticipant
        ↓
删除 participants map 和 participant options
        ↓
移除所有 MediaTrack 和 DataTrack
        ↓
关闭 participant，执行 onClose callbacks
        ↓
删除 participant store 记录，更新 room participant count
        ↓
广播 participant disconnected update
        ↓
房间空闲检查
        ↓
Room.CloseIfEmpty
        ↓
Room.Close
        ↓
RoomManager.deleteRoom
```

`Room.RemoveParticipant` 会用 identity 和 participant SID 双重确认。若同一 identity 已经被新 session 替换，旧 session 的 delayed callback 不会删除新 participant。

`Room.onStateChange` 也有同样的保护。它会检查当前 room 中的 participant 是否仍然是同一个 SID。替换后的旧 session 状态变化会被忽略，但一个已经从 room 删除的旧 session 如果最终报告 DISCONNECTED，仍然允许清理相关状态。`TestReplacedParticipantStateIsIgnored` 验证了这个边界。

## 11. 并发边界和锁的职责

源码中存在多层锁，每层锁保护的对象不同。

| 锁 | 保护范围 | 不能做的事情 |
|---|---|---|
| `RoomManager.lock` | `rooms` map | 不应长时间包住 store I/O |
| `roomNameLocks` | 同名房间创建和 teardown | 不应阻塞其他房间 |
| `Room.lock` | participant map、room proto、options | 不应包住可能再次解析 room 的订阅调用 |
| `ParticipantImpl.lock` | participant 参数、sink、timer、close callback | 不应包住长时间的 PeerConnection 操作 |
| `pendingTracksLock` | pending/published track 匹配状态 | 不应和 room lock 形成反向嵌套 |
| `RoomTrackManager.lock` | track 索引和 notifier map | 不负责 participant 权限状态 |
| `batchedUpdatesMu` | participant update batching | 只保护队列，不保护 participant 本身 |

### 11.1 回调常常异步执行

`ParticipantImpl.updateState` 在更新 atomic state 后用 goroutine 调用 `listener().OnStateChange`。因此状态值的改变和 Room 回调的完成并非同一时刻。

调试时需要区分：

- participant 已经是 DISCONNECTED。
- Room 是否已经执行 `RemoveParticipant`。
- participant store 是否已经删除。
- webhook 是否已经从 telemetry 队列发送。

这些状态可能有短暂时间差。

### 11.2 Room lock 不能跨越订阅调用

`Room.onTrackPublished` 先在 read lock 下收集订阅者，释放锁后才调用 `SubscribeToTrack`。这不是单纯的性能优化，而是避免 WHIP one-shot 的同步 track resolver 重新获取 room lock 时死锁。

### 11.3 Hold 只保护 RoomManager 生命周期

`Hold` 不能阻止 participant 关闭，也不能保证 track 一直存在。它只表示当前调用仍在使用这个 `rtc.Room`，因此后台 idle close 不应在调用期间清理它。

## 12. 版本、平台和实现差异

### 12.1 当前源码基线

本文基于 Server `1.14.1` 和提交 `fb1bd90963fd79cb0f6fd61926497a802c159682`。提交主题是修复 CreateRoom 和 DeleteRoom 竞态下可能出现的半删除房间。

后续版本可能改变：

- room store 的实现
- Router 和 PSRPC 的调用方式
- participant 迁移策略
- WHIP one-shot 行为
- telemetry event payload
- room-name lock 的容量和超时

因此源码定位应优先记录 commit，而不能只记录发布版本号。

### 12.2 LocalRouter 和 RedisRouter

| 环境 | Router | 房间 owner 记录 | 信令转发 |
|---|---|---|---|
| 单节点测试 | `LocalRouter` | 当前节点内存逻辑 | 本地 message channel |
| 多节点部署 | `RedisRouter` | Redis `room_node_map` | Redis/PSRPC message bus |

单节点测试能验证 Room、Participant 和 Track 的本地状态机，但不能证明 Redis node claim、跨节点 signal relay 或多节点 teardown 一定正确。多节点竞态需要 `test/createdelete_race_test.go` 或等价的 Redis 集成环境。

### 12.3 普通信令和 WHIP one-shot

普通信令 session 会运行 `rtcSessionWorker`，持续处理信令消息和 token refresh。WHIP one-shot 通过 `whipService.Create` 调用 `StartSession`，使用 Null message source/sink，提交 offer 后等待所需 track 订阅完成，再返回一次性 answer。

这也是为什么 Room 的 track publish 路径必须在释放 room lock 后调用订阅。WHIP 的同步订阅路径更容易暴露锁顺序错误。

### 12.4 Webhook 中的 Room 信息

`participantTelemetryListener.eventRoom()` 受 `EnableFullRoomInWebhooks` 配置控制。关闭时，事件只携带 SID 和名称。分析 webhook payload 时不能假设一定包含完整的 `Room` proto。

## 13. 源码验证命令

当前研究目录的工作树为了保留多个专题快照，部分 tracked 文件可能没有展开到工作区。本文验证时使用 `git archive HEAD` 导出完整 commit 到临时目录，再运行 Go 测试，避免修改 `.research/livekit-server`。

### 13.1 查看源码版本和关键符号

```bash
git -C .research/livekit-server rev-parse HEAD
git -C .research/livekit-server log -1 --format='%H%n%aI%n%s'
git -C .research/livekit-server show HEAD:version/version.go
git -C .research/livekit-server show HEAD:pkg/service/roommanager.go | grep -nE 'getOrCreateRoom|StartSession|deleteRoom'
git -C .research/livekit-server show HEAD:pkg/rtc/room.go | grep -nE 'func \(r \*Room\) (Join|CloseIfEmpty|Close|RemoveParticipant|onTrackPublished)'
```

### 13.2 导出完整源码并运行 Room/Participant 测试

```bash
tmpdir=$(mktemp -d /tmp/livekit-server-XXXXXX)
git -C .research/livekit-server archive HEAD | tar -x -C "$tmpdir"
cd "$tmpdir"
go test ./pkg/rtc -run 'Test(RoomJoin|RoomClosure|TrackPublishedSubscribesWithoutRoomLock|ReplacedParticipantStateIsIgnored)$' -count=1
```

这些测试分别覆盖：

- JoinResponse 和已有 participant 信息
- 空房间与离开后的关闭
- track publish 不持有 room lock 调用订阅
- 被替换 session 的过期 state callback 不影响新 session

### 13.3 运行房间 teardown 测试

```bash
go test ./pkg/service -run 'Test(CreateRoomRacesDeleteRoom|CreateRoomFailsWhileTeardownIsStuck|CreateRoomRestoresNodeEntryClearedByTeardown|TeardownClearsNodeEntryAfterStoreDelete)$' -count=1
```

多节点 race 测试需要 Redis 和测试环境脚本。它们不应在没有依赖服务时被误判为源码逻辑失败。

### 13.4 静态验证关键调用关系

```bash
grep -R -nE 'ParticipantTelemetryListener|LocalParticipantListener' pkg/rtc/types pkg/rtc/room.go
grep -R -nE 'OnTrackPublished|OnTrackUnpublished|OnStateChange' pkg/rtc/participant.go pkg/rtc/room.go
grep -R -nE 'RoomStarted|ParticipantActive|ParticipantLeft|TrackPublished' pkg/telemetry pkg/service pkg/rtc
```

## 14. 工程排查和选型表

### 14.1 房间 API 返回成功，但后续找不到房间

按以下顺序排查：

1. `RoomService.CreateRoom` 是否通过了权限和限制检查。
2. `StandardRoomAllocator.CreateRoom` 是否成功写入 ObjectStore。
3. `SelectRoomNode` 是否记录了 room-node mapping。
4. `Router.CreateRoom` 是否成功调用目标 RoomManager。
5. `RoomManager.getOrCreateRoom` 是否因同名 teardown 返回 `ErrRoomClosing`。
6. DeleteRoom 是否在并发场景中清除了新房间的 store 记录。
7. 检查对应 commit 是否包含当前的 teardown race 修复。

### 14.2 Participant 已连接，但没有 participant_joined webhook

需要区分信令连接和媒体连接。

1. `SignalServer.RelaySignal` 是否收到 StartSession。
2. `RoomManager.StartSession` 是否成功创建 participant。
3. `Room.Join` 是否成功发送 JoinResponse。
4. participant 是否进入 JOINED。
5. `onPrimaryTransportInitialConnected` 是否进入 ACTIVE。
6. `TelemetryService` 的 jobsQueue 和 webhook notifier 是否正常运行。

只有进入 ACTIVE 后，telemetry 才会发送正常的 participant joined webhook。

### 14.3 Track 已发布，但订阅者没有收到

推荐按这条链路定位：

```text
pendingTracks
    ↓
addMediaTrack
    ↓
MediaTrack receiver bind
    ↓
handleTrackPublished
    ↓
Room.onTrackPublished
    ↓
RoomTrackManager.AddTrack
    ↓
AutoSubscribe / permission
    ↓
SubscriptionManager
    ↓
DownTrack
```

常见原因包括：

- 实际 RTP receiver 没有和 pending track 对齐。
- track 已关闭，未通过 `RoomTrackManager.AddTrack`。
- subscriber 尚未 ACTIVE。
- subscriber 的 `AutoSubscribe` 为 false。
- publisher 的 track permission 拒绝了订阅者。
- codec 或 simulcast layer 没有匹配。
- 订阅建立了，但下行 transport 或 sender 侧失败。

### 14.4 同名 participant 被替换后，旧连接又上报 DISCONNECTED

检查 `Room.RemoveParticipant` 的 participant SID 判断和 `Room.onStateChange` 的 identity/SID 校验。旧连接的 delayed callback 应该被忽略，不应删除新连接的 participant 或新连接的 track。

### 14.5 RoomService、RoomManager、rtc.Room 如何选择

| 需求 | 入口 |
|---|---|
| API 权限、参数、room preset、node 选择 | `RoomService`、`StandardRoomAllocator` |
| 本节点房间创建、session、跨节点 RPC topic | `RoomManager` |
| participant map、track、data、状态广播 | `rtc.Room` |
| participant 的 PeerConnection、信令、发布订阅 | `ParticipantImpl` |
| track 索引、解析、变更和移除 notifier | `RoomTrackManager` |
| webhook、analytics、统计 worker | `TelemetryService` |

## 15. 常见问题

### 15.1 ObjectStore 中有 Room，为什么 RoomManager.GetRoom 仍然是 nil？

ObjectStore 只表示共享房间记录存在。`RoomManager.GetRoom` 只读取当前 RTC 节点的内存 map。两者之间需要经过 Router 将请求送到 owner node，再由 `getOrCreateRoom` 创建内存房间。

### 15.2 `livekit.Room` 和 `rtc.Room` 是同一个类型吗？

不是。前者是 protocol 包中的可序列化 proto，后者是 Server 内部的运行时对象。`rtc.Room.ToProto()` 会生成对外状态。

### 15.3 ParticipantJoined 和 ParticipantActive 为什么都存在？

前者是信令层建立，后者是媒体层建立。一个 participant 可以建立信令连接，却在媒体连接失败前离开。Telemetry 也因此区分正常加入和 connection aborted。

### 15.4 `TrackPublished` 事件发出后，所有 subscriber 一定都收到 track 吗？

不一定。TrackPublished 表示发布者的 track 已经在本地 Room 中成功注册。订阅者还要经过自动订阅、权限检查、codec 匹配、SubscriptionManager 和下行 transport。

### 15.5 为什么 Room 关闭后还要等 Cleaned？

关闭 participant 和停止 room worker 只是运行时关闭。ObjectStore 删除、room-node 清理和 RoomManager map 删除还需要完成。Cleaned 是同名房间可以安全重建的边界。

### 15.6 RoomTrackManager 为什么返回 notifier，而不是直接阻塞等待 track？

发布和订阅是异步过程。notifier 让订阅者等待 track 出现、替换或删除，同时避免持续扫描整个房间。它也能把“track 不存在”和“track 已移除”区分开。

## 16. 总结

LiveKit Server 的核心对象链路可以压缩成六个结论。

1. `LivekitServer` 负责进程级装配和生命周期，`RoomService` 负责控制面 API，`RoomManager` 负责 RTC 节点房间，`rtc.Room` 负责房间内运行时状态。
2. 房间存在于 ObjectStore、Router room-node map 和 RoomManager 内存 map 三个层次，创建和删除必须保持顺序一致。
3. `RoomManager.getOrCreateRoom` 通过 per-name lock、room hold、node claim 和 Cleaned channel 解决同名创建与 teardown 竞态。
4. Participant 先建立信令连接，再在主传输建立后进入 ACTIVE。JOINED 和 ACTIVE 的事件语义不同。
5. Track 发布必须经过 pending track、receiver 绑定、MediaTrack 创建和 Room listener，RoomTrackManager 只负责房间级解析和变更通知。
6. 客户端状态广播、Room store 持久化和 webhook/analytics 是三条不同的事件路径。它们由不同回调触发，也可能有异步时间差。

阅读后续 LiveKit 源码时，可以从以下路径继续展开：

- SFU 转发、DownTrack、pacer 和 dynacast
- 信令、PSRPC、RedisRouter 和跨节点迁移
- Token、权限、Participant track permission 和 data packet
- Ingress、Egress、WHIP 和 agent dispatch
- telemetry stats worker、Prometheus 和 webhook notifier

## 17. 参考依据和关联篇目

### 源码依据

- `cmd/server/main.go`
- `pkg/service/wire_gen.go`
- `pkg/service/server.go`
- `pkg/service/roomservice.go`
- `pkg/service/roomallocator.go`
- `pkg/service/roommanager.go`
- `pkg/service/signal.go`
- `pkg/routing/localrouter.go`
- `pkg/routing/redisrouter.go`
- `pkg/rtc/room.go`
- `pkg/rtc/participant.go`
- `pkg/rtc/participant_signal.go`
- `pkg/rtc/roomtrackmanager.go`
- `pkg/rtc/mediatrack.go`
- `pkg/rtc/datatrack.go`
- `pkg/rtc/types/interfaces.go`
- `pkg/telemetry/events.go`
- `pkg/telemetry/telemetryservice.go`

### 测试依据

- `pkg/rtc/room_test.go`
- `pkg/rtc/participant_internal_test.go`
- `pkg/rtc/mediatrack_test.go`
- `pkg/service/roommanager_teardown_test.go`
- `pkg/service/roommanager_test.go`
- `test/createdelete_race_test.go`

### 关联文章

- [LiveKit 知识体系总览](../../00-LiveKit%20知识体系总览/)
- 后续可继续输出 LiveKit 信令、SFU 转发、Token 权限、Ingress/Egress 和部署专题。
