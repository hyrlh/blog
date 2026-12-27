---
title: WebRTC ICE、STUN/TURN、DTLS-SRTP 与连接建立状态机
date: 2026-12-28 01:35:00
tags:
  - WebRTC
  - ICE
  - STUN
  - TURN
  - DTLS
  - SRTP
  - PeerConnection
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文从 WebRTC 源码分析 PeerConnection 建立连接时，`PeerConnection`、`JsepTransportController`、`P2PTransportChannel`、DTLS transport 和 `DtlsSrtpTransport` 如何串联。重点是区分候选收集、远端候选注入、ICE connectivity checks、selected connection、DTLS 握手和 SRTP 密钥导出的状态边界。

源码基线为 WebRTC commit `bec03ed3519f28e587be0ba6119a2c153185cf72`。主要证据来自：

- `pc/peer_connection.cc`
- `pc/jsep_transport_controller.cc`
- `p2p/base/p2p_transport_channel.cc`
- `p2p/dtls/dtls_transport.cc`
- `pc/dtls_srtp_transport.cc`
- `api/ice_transport_interface.h`

## 1. 文章定位

读完后应能回答：

1. `SetLocalDescription` 为什么会影响 ICE candidate gathering。
2. `AddIceCandidate` 如何把远端候选交给具体 transport。
3. ICE selected connection 成功后，DTLS 为什么还没有完成。
4. DTLS exporter 如何生成 SRTP keying material。
5. “ICE connected 但媒体不通”和“DTLS connected 但 SRTP 未建立”分别如何排查。

本文不展开 SDP codec、RTP/RTCP 和 TURN server 部署参数，相关内容见其他专题。

## 2. 连接建立分层

```text
PeerConnection
  ↓ SDP handler / JsepTransportController
ICE transport
  ↓ P2PTransportChannel
Candidate gathering + connectivity checks
  ↓ selected connection
DTLS transport
  ↓ certificate / fingerprint / role
DTLS handshake
  ↓ exporter keying material
DtlsSrtpTransport
  ↓ SRTP/SRTCP crypto context
RTP/RTCP media transport
```

每层都有自己的状态和失败原因。ICE 成功只说明 UDP/TCP/relay 路径选出来，DTLS 还要验证 fingerprint 并完成握手，SRTP 还要完成密钥导出和 crypto suite 配置。

## 3. PeerConnection 初始化网络线程

`PeerConnection::InitializeNetworkThread` 根据 ICE server 配置创建 transport controller 所需的网络组件。STUN/TURN server 只是候选收集和 relay 分配的配置，不能直接代表最终选中的传输路径。

建立连接前需要同时具备：

- 本地 ICE username fragment 和 password。
- 本地候选或可供 gathering 的端口。
- 远端 ICE credentials。
- 远端候选，或双方支持 trickle ICE。
- SDP 中一致的 media section、MID 和 transport parameters。

## 4. `SetLocalDescription` 到候选收集

`PeerConnection::SetLocalDescription` 进入 SDP handler，最终调用 `JsepTransportController::SetLocalDescription`。控制器处理 offer/answer 角色和每个 media section 的 transport 参数。

在 `JsepTransportController::MaybeStartGathering` 中，控制器遍历每个 DTLS transport，并调用底层 ICE transport 的 `MaybeStartGathering`：

```text
SetLocalDescription
  ↓
JsepTransportController::MaybeStartGathering
  ↓
DtlsTransport::ice_transport()
  ↓
P2PTransportChannel::MaybeStartGathering
```

如果使用 trickle ICE，本地候选会通过 `OnCandidatesReady` 逐步通知上层。若等待 gathering complete，应用则需要等待全部 candidate 事件后再发送 SDP。

## 5. P2PTransportChannel 的候选状态机

### 5.1 本地候选

`P2PTransportChannel::MaybeStartGathering` 创建或启动 UDP、TCP、STUN/TURN port。每个 port 产生 candidate 后，`OnCandidatesReady` 将候选交给上层 transport controller。

候选类型通常包括：

- host candidate。
- server reflexive candidate，由 STUN 反射地址得到。
- relay candidate，由 TURN 分配。
- TCP passive/active candidate，取决于平台和配置。

候选优先级和 foundation 影响配对顺序，但最终路径还要经过 connectivity check 和 nomination。

### 5.2 远端候选

`PeerConnection::AddIceCandidate` 经过 SDP handler 进入 `JsepTransportController::AddRemoteCandidates`，再转交对应 MID 的 ICE transport。底层 `P2PTransportChannel::AddRemoteCandidate` 会把候选加入远端候选集合，并尝试创建 candidate pair。

```text
AddIceCandidate(mid, candidate)
  ↓
JsepTransportController::AddRemoteCandidates
  ↓
P2PTransportChannel::AddRemoteCandidate
  ↓
CreateConnections
  ↓
Port::CreateConnection
```

如果远端候选先于 transport 创建到达，SDP handler 可能暂存候选，待对应 media section 建立后再注入。排查时需要确认候选的 MID、m-line index 和 ufrag 是否属于当前 generation。

## 6. Candidate pair 与 connectivity checks

`CreateConnections` 根据本地 port 和远端 candidate 生成连接对象。每个 connection 会进行 STUN binding request/response 检查，验证：

- 地址可达。
- ICE credentials 正确。
- 对端响应来自预期路径。
- candidate pair 没有被淘汰或过期。

`P2PTransportChannel::UpdateTransportState` 汇总连接状态。当有可用连接但尚未完成 nomination 时，状态仍可能是 checking。selected connection 选出后，ICE transport 才能向上层报告 writable/receiving 状态。

## 7. ICE Connected 不等于媒体加密完成

WebRTC 的安全边界分两步：

```text
ICE selected pair
  → 网络路径可达
DTLS handshake
  → 对端身份和密钥协商
SRTP setup
  → RTP/RTCP 加密上下文可用
```

因此下面的组合都可能出现：

| ICE | DTLS | 现象 |
| --- | --- | --- |
| failed | 未开始 | 没有可用网络路径 |
| connected/checking | 未完成 | NAT 路径选出但握手仍未完成 |
| connected | failed | fingerprint、证书或握手问题 |
| connected | connected | 还需确认 SRTP crypto setup 和 RTP 包发送 |

## 8. DTLS 启动条件

`DtlsTransportInternalImpl` 在 ICE transport writable 后通过 `OnWritableState` 触发 `MaybeStartDtls`。启动前需要：

- ICE transport 已选出可写连接。
- 本地 DTLS identity/certificate 已配置。
- 远端 fingerprint 和 role 已从 SDP 应用。
- DTLS transport 尚未关闭或失败。

`MaybeStartDtlsInStun` 处理 DTLS over ICE/端口的启动时机。`OnDtlsEvent` 汇总底层 DTLS 状态变化，并向上层传递 connected、failed 或 closed。

## 9. Fingerprint、role 和重协商

DTLS fingerprint 用于把握手中的证书绑定到 SDP 信令。ICE controlling/controlled 角色与 DTLS client/server role 相关，但不能简单认为“ICE controlling 就一定是 DTLS client”，实际角色还受 SDP setup 属性和重协商规则影响。

重协商时需要关注：

- 证书是否复用或更换。
- DTLS role 是否与对端一致。
- MID 对应的 transport 是否复用。
- ICE restart 是否导致 ufrag/password 变化。
- SRTP context 是否需要重新导出。

## 10. DtlsSrtpTransport 的密钥导出

`pc/dtls_srtp_transport.cc` 在 DTLS 状态变化和 writable 事件中调用 `MaybeSetupDtlsSrtp`。核心流程：

1. 确认 RTP/RTCP DTLS transport 都具备可用状态。
2. 读取协商的 SRTP crypto suite。
3. 从 DTLS exporter 导出 client/server key 和 salt。
4. 根据 DTLS role 分配发送与接收方向。
5. 创建 SRTP/SRTCP crypto context。
6. 通知上层媒体 transport 可以发送加密 RTP/RTCP。

`ExtractParams` 负责从指定 DTLS transport 读取 suite 和 keying material。只要 exporter 参数、role 或 crypto suite 不匹配，SRTP 就不会完成。

## 11. ICE restart 与 full reconnect

ICE restart 会生成新的 ICE credentials，候选 pair 重新检查。它不一定要求完整 PeerConnection 销毁，但会影响：

- ufrag/password。
- candidate generation。
- selected connection。
- DTLS transport 是否复用。
- SRTP context 是否重建。

应用收到 `iceConnectionState` 变化时，不能只调用 `createOffer` 就认为重启完成。必须等待新的 local/remote description、candidate 注入和最终 selected pair。

## 12. 常见故障路径

### 12.1 没有本地 candidate

检查：

1. `MaybeStartGathering` 是否被调用。
2. ICE server URL 是否解析成功。
3. UDP/TCP port 是否创建。
4. TURN allocate 是否失败。
5. candidate 事件是否被信令层转发。

### 12.2 candidate 已交换但 ICE failed

检查：

1. candidate 的 MID 和 m-line index。
2. ufrag/password 是否来自同一 SDP generation。
3. NAT、防火墙和 TURN relay 是否可达。
4. candidate pair 是否被创建。
5. `UpdateTransportState` 是否收到 writable/receiving 变化。

### 12.3 ICE connected 但 DTLS failed

检查：

1. SDP fingerprint 是否被正确设置。
2. setup role 是否冲突。
3. DTLS certificate 是否有效。
4. DTLS transport 是否在 ICE writable 后启动。
5. `OnDtlsEvent` 的失败错误和底层日志。

### 12.4 DTLS connected 但没有 RTP

检查：

1. `DtlsSrtpTransport::MaybeSetupDtlsSrtp` 是否成功。
2. crypto suite 是否协商一致。
3. SRTP key/salt 方向是否正确。
4. RTP sender 是否启用并绑定正确 SSRC。
5. RTCP mux、PayloadType 和 header extension 是否与 SDP 一致。

## 13. 源码验证命令

```bash
cd .research/webrtc

# PeerConnection 入口
git show bec03ed3519f28e587be0ba6119a2c153185cf72:pc/peer_connection.cc | \
  grep -n -E 'InitializeNetworkThread|SetLocalDescription|AddIceCandidate|AddRemoteCandidate'

# transport controller
git show bec03ed3519f28e587be0ba6119a2c153185cf72:pc/jsep_transport_controller.cc | \
  grep -n -E 'SetLocalDescription|MaybeStartGathering|AddRemoteCandidates|CreateIceTransport|CreateDtlsTransport'

# ICE channel
git show bec03ed3519f28e587be0ba6119a2c153185cf72:p2p/base/p2p_transport_channel.cc | \
  grep -n -E 'MaybeStartGathering|OnCandidatesReady|AddRemoteCandidate|CreateConnections|CreateConnection|UpdateTransportState'

# DTLS 和 SRTP
git show bec03ed3519f28e587be0ba6119a2c153185cf72:p2p/dtls/dtls_transport.cc | \
  grep -n -E 'OnWritableState|OnDtlsEvent|MaybeStartDtls'
git show bec03ed3519f28e587be0ba6119a2c153185cf72:pc/dtls_srtp_transport.cc | \
  grep -n -E 'MaybeSetupDtlsSrtp|ExtractParams'
```

建议实验记录：

```text
local candidate gathering 时间
candidate 类型和 foundation
remote candidate 注入时间
ICE connection state
selected candidate pair
DTLS state / role / fingerprint
SRTP crypto suite
首个 RTP/RTCP 包时间
```

## 14. 版本和验证范围

本文基于 WebRTC commit `bec03ed3519f28e587be0ba6119a2c153185cf72`。浏览器、原生 SDK 和服务端可能对 trickle ICE、mDNS host candidate、TURN transport、DTLS 版本和 SRTP suite 有不同默认值。

本文完成源码静态分析，未在真实 NAT、TURN relay、IPv6-only 和 ICE restart 网络中运行端到端实验。生产故障需要结合 `getStats()`、ICE candidate pair、DTLS transport state、抓包和服务器日志共同确认。

## 15. 总结

1. `SetLocalDescription` 触发 transport controller 处理媒体 transport，并可启动 ICE gathering。
2. 本地 candidate 通过 `OnCandidatesReady` 上报，远端 candidate 通过 `AddRemoteCandidate` 注入并创建 candidate pair。
3. `P2PTransportChannel` 负责 connectivity checks、连接选择和 transport state 更新。
4. ICE selected pair 只代表网络路径可达，DTLS 仍需完成证书 fingerprint、角色和握手。
5. `DtlsSrtpTransport` 从 DTLS exporter 导出密钥，建立 SRTP/SRTCP crypto context 后才真正具备安全媒体传输能力。
6. 排查连接问题时，应按 ICE → DTLS → SRTP → RTP/RTCP 分层验证，避免把一个层的成功误判为整条媒体链路成功。
