---
title: WebRTC SFU、MCU、级联与多方会议架构
date: 2026-12-28 02:30:00
tags:
  - WebRTC
  - SFU
  - MCU
  - 级联
  - 多方会议
  - PeerConnection
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文解释 SFU、MCU、级联和多方会议架构，并把这些架构映射回 WebRTC 源码中可以确认的 PeerConnection、RTP transport、编码器和统计边界。

需要先说明范围。WebRTC 上游仓库主要提供端点、媒体引擎、RTP/RTCP、拥塞控制和传输能力，不包含一个通用的 SFU 或 MCU 服务端实现。因此本文把源码已确认事实和架构推断分开说明。

源码基线为 WebRTC commit bec03ed3519f28e587be0ba6119a2c153185cf72。

## 1. 三种多方架构

### 1.1 Mesh

每个客户端和其他客户端建立 PeerConnection。发送端数量随参与者数量增长，客户端上行带宽和编码负担快速增加。

### 1.2 SFU

SFU 通常接收每个发布者的 RTP 包，再按订阅关系转发给其他参与者。SFU 不对每个包做完整解码和重新编码，主要处理 RTP/RTCP 转发、SSRC/MID/RID、simulcast 层选择、订阅关系和下行带宽控制。

### 1.3 MCU

MCU 接收媒体后解码、混合或合成，再编码成一个或少数几个输出流。它减少客户端接收流数量，但服务器消耗更多 CPU、内存和编码延迟。

## 2. WebRTC 端点在多方架构中的位置

每个浏览器或原生客户端仍然是一个 PeerConnection 端点：

~~~text
Client PeerConnection
  ├── ICE/STUN/TURN
  ├── DTLS-SRTP
  ├── RTP Sender/Receiver
  ├── Congestion Controller
  └── DataChannel/SCTP
~~~

SFU 或 MCU 会为每个参与者建立独立传输会话，或者使用服务端内部的 RTP pipeline。不要把 SFU 理解成 PeerConnection 内部的一个对象。它通常是多个 PeerConnection、RTP 转发器和会议状态机组成的服务。

## 3. SFU 数据流

~~~text
Publisher A
  │ RTP/RTCP
  ▼
SFU ingress
  │ 解析 MID、SSRC、RID
  │ 记录序列号、时间戳和层信息
  ▼
Subscription router
  │ 根据订阅关系和下行估计选择包
  ▼
SFU egress
  │ 为每个订阅者生成或转发反馈
  ▼
Subscriber B/C
~~~

上游 WebRTC 源码可以确认端点侧 Sender、Receiver、RTP transport、NACK、PLI 和拥塞控制接口。服务端如何重写 SSRC、是否终止 DTLS、如何生成下行 Transport-CC，则属于具体 SFU 实现，不能从上游 PeerConnection 代码直接推断。

## 4. MCU 数据流

~~~text
多个 Publisher
  ↓
RTP 接收和抖动缓冲
  ↓
解码器
  ↓
混音、布局、合成或转码
  ↓
编码器
  ↓
面向 Subscriber 的 RTP 发送
~~~

MCU 必须处理编码器关键帧、码率控制、音频混音、视频布局和时间戳重建。WebRTC 的 Call、编解码器、RtpReceiver 和 RtpSender 可以作为端点媒体能力，但 MCU 的混合调度通常是服务器自定义组件。

## 5. 级联

多个 SFU 或媒体服务器通过级联连接时，需要把一个服务器的发布流传递到另一个服务器。级联可以采用 RTP 级联、WebRTC PeerConnection 级联、专有媒体总线或混合方式。

级联设计必须明确：

- 谁负责 ICE、DTLS 和 SRTP 终止。
- 哪一侧负责 NACK、PLI 和 FEC。
- Transport-CC 是按每一段路径计算，还是由端到端反馈驱动。
- 时间戳、SSRC、MID 和 RID 在级联边界是否重写。
- 关键帧请求如何跨服务器传播。

## 6. 与上游源码的映射

| 需求 | 上游源码入口 |
|---|---|
| 创建 PeerConnection | pc/peer_connection.cc |
| RTP transport | pc/jsep_transport_controller.cc、pc/rtp_transport.cc |
| Sender/Receiver | pc/rtp_sender.cc、pc/rtp_receiver.cc |
| RTP/RTCP 发送接收 | pc/srtp_transport.cc、pc/rtp_transport.cc |
| 拥塞控制 | modules/congestion_controller |
| NACK/PLI/FEC | modules/rtp_rtcp、modules/video_coding |
| 统计 | api/stats、pc/peer_connection.cc |
| Event log | logging/rtc_event_log |

这些源码说明 WebRTC 端点如何发送和接收媒体，但不等于一个 SFU 的实现。SFU 的路由、订阅和服务端扩展需要另一个源码仓库或明确的服务实现。

## 7. 多方会议中的反馈边界

SFU 场景最容易出错的地方是反馈边界。常见策略有：

1. 端到端反馈。SFU 尽量透明转发 NACK、PLI 和 Transport-CC。
2. 分段反馈。SFU 对每个下行连接独立估计，并根据订阅层选择发送。
3. 混合反馈。媒体包透明转发，但序列号、发送时间和反馈由 SFU 重写。

不同策略会影响下行码率是否独立、NACK 是否能找到原包、PLI 是否能传回正确的发布者，以及 FEC 和 RTX 的预算由谁控制。

## 8. 多方会议状态机

~~~text
连接鉴权
  ↓
创建 participant/session
  ↓
建立 PeerConnection 或媒体传输
  ↓
ICE gathering/checking
  ↓
DTLS/SRTP connected
  ↓
发布 track
  ↓
更新订阅关系
  ↓
选择 simulcast/SVC 层
  ↓
转发或混合媒体
~~~

参与者离开时，要先停止发送和订阅，再释放 transport、RTP stream、统计和会议状态。若只释放 PeerConnection 而不清理订阅表和缓存，服务端可能继续向不存在的目标调度数据。

## 9. 选型建议

| 场景 | 更适合的架构 | 主要代价 |
|---|---|---|
| 少量参与者、低延迟直连 | Mesh | 客户端上行和编码开销高 |
| 大多数实时会议 | SFU | 服务端转发、订阅和反馈复杂 |
| 云端布局、录制或统一输出 | MCU | CPU、编码延迟和质量损失 |
| 跨地域多房间 | SFU 级联 | 路由、反馈和时钟边界复杂 |
| 需要统一合成画面 | MCU 或混合 | 编码成本和端到端延迟高 |

## 10. 验证和未验证范围

~~~bash
git -C .research/webrtc rev-parse HEAD
git -C .research/webrtc grep -n 'CreateDtlsTransport|CreateRtpTransport' HEAD -- pc/jsep_transport_controller.cc
git -C .research/webrtc grep -n 'AddTrackUnifiedPlan' HEAD -- pc/rtp_transmission_manager.cc
git -C .research/webrtc grep -n 'GoogCcNetworkController|NackRequester|Flexfec' HEAD -- modules
~~~

未验证范围包括具体 SFU/MCU 服务实现、服务器侧 DTLS 终止、级联协议、路由策略和生产部署。这里的 SFU/MCU 数据流是基于 WebRTC 端点能力和行业架构的工程推断，不能当作上游仓库已经实现的事实。

## 11. 排错要点

- 单个端点 ICE 连接成功，不代表会议内其他订阅者都连通。
- SFU 上行正常但下行卡顿，应区分订阅层选择、下行 BWE、pacer 和转发缓存。
- PLI 到达 SFU 不代表它被转发到正确的发布者。
- NACK 在 SFU 内部重写序列号时，需要确认 PacketHistory 的查找键是否仍然有效。
- MCU 中音视频同步问题通常发生在解码、混合或重新编码时间戳，而不是 ICE。
- 级联问题要分段测量 RTT、丢包、码率和关键帧请求，不能只看端到端统计。

## 12. 总结

SFU、MCU 和级联是会议服务器架构，PeerConnection、RTP transport、拥塞控制和反馈模块是端点或媒体处理能力。源码分析时必须把已确认的端点行为和服务端架构推断分开，先画出每一段 transport 和反馈边界，再决定路由、混合、级联和排错方法。
