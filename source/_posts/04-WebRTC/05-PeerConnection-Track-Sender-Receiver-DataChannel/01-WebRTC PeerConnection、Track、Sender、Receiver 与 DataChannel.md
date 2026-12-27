---
title: WebRTC PeerConnection、Track、Sender、Receiver 与 DataChannel
date: 2026-12-28 02:10:00
tags:
  - WebRTC
  - PeerConnection
  - Track
  - Sender
  - Receiver
  - DataChannel
  - SCTP
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文基于 WebRTC commit bec03ed3519f28e587be0ba6119a2c153185cf72，分析 PeerConnection 中媒体轨道、RTP Sender/Receiver、Transceiver 和 DataChannel 的创建、关联、状态变化及线程边界。

本文回答 AddTrack、AddTransceiver、Sender、Receiver、Transceiver 和 DataChannel 如何关联，以及如何从源码和回调判断媒体层、传输层或 SCTP 层的问题。

## 1. 对象关系总览

~~~text
PeerConnection
  ├── RtpTransmissionManager
  │     ├── RtpTransceiver
  │     │     ├── RtpSender
  │     │     └── RtpReceiver
  │     └── MediaEngine / Channel
  ├── DataChannelController
  │     └── SctpTransport
  │           └── DTLS transport
  └── JsepTransportController
        └── RTP/RTCP transport
~~~

MediaStreamTrack 表达采集或接收的媒体轨道。RtpSender 和 RtpReceiver 表达 RTP 发送与接收端点。RtpTransceiver 把一个发送端和一个接收端放在同一个 m-section 语义下，并参与 offer/answer 协商。

## 2. AddTrack 到发送端

PeerConnection::AddTrack 位于 pc/peer_connection.cc:837。实现先在 signaling thread 检查媒体配置、轨道非空、轨道类型和 PeerConnection 是否已关闭，然后把工作交给 RtpTransmissionManager。

Unified Plan 路径调用 RtpTransmissionManager::AddTrackUnifiedPlan，位置在 pc/rtp_transmission_manager.cc:209。Plan B 兼容路径调用 AddTrackPlanB，位置在同文件 163 行附近。

~~~text
PeerConnection::AddTrack
  ↓
RtpTransmissionManager::AddTrackUnifiedPlan
  ↓
查找或创建 RtpTransceiver
  ↓
创建或复用 RtpSender
  ↓
设置 sender 的 track 和 stream_ids
  ↓
触发 negotiation needed
  ↓
CreateOffer / SetLocalDescription
~~~

AddTrack 不等于立即发送 RTP。它先改变协商模型。只有完成 SDP 协商、建立 transport，并且发送端被配置到底层媒体 channel 后，编码和发送流程才会启动。

## 3. AddTransceiver 和方向

PeerConnection::AddTransceiver 位于 pc/peer_connection.cc:962、972、998 和 1003。它可以用已有 MediaStreamTrack 创建，也可以只用 MediaType 创建一个尚未绑定轨道的 transceiver。

| 方向 | 含义 |
|---|---|
| sendrecv | 发送并接收 |
| sendonly | 只发送 |
| recvonly | 只接收 |
| inactive | 暂停发送和接收 |

Transceiver 的方向会进入 SDP m-section。远端 answer 可能改变最终 current direction。应用调用 sender 的 SetTrack 或方向接口时，通常还需要再次协商才能让远端看到新的媒体方向。

## 4. Sender 和 Receiver 的职责

Sender 负责保存发送轨道、stream id、编码参数并把变化通知到底层媒体 channel。Receiver 负责表达远端 RTP 接收端点、关联 SSRC 和解码器，并把远端轨道状态通知应用。

AudioRtpSender 和 VideoRtpSender 的实现分别位于 pc/rtp_sender.cc:1487 和 1669。OnChanged、AttachTrack、ClearSend 等函数把高层状态同步到底层发送模块。

不要把 RtpSender 当成编码器。编码器、RTP packetizer、拥塞控制和网络发送通常位于 media channel、Call 和 RTP transport 更下层。

## 5. DataChannel 到 SCTP

PeerConnection::CreateDataChannelOrError 位于 pc/peer_connection.cc:1432。它调用 DataChannelController::InternalCreateDataChannelWithProxy。

DataChannelController 位于 pc/data_channel_controller.cc，负责创建和保存 SctpDataChannel、分配 stream id、处理远端 OPEN 消息、转发发送和 buffered amount 事件，并在 transport 关闭时通知所有 DataChannel。

~~~text
PeerConnection::CreateDataChannel
  ↓
DataChannelController::CreateDataChannel
  ↓
ReserveOrAllocateSid
  ↓
SctpDataChannel
  ↓
SctpTransport::OpenChannel
  ↓
DTLS transport
  ↓
ICE selected connection
~~~

PeerConnection::CreateDataChannelTransport 位于 pc/peer_connection.cc:2411。DataChannel 不是直接跑在 ICE UDP socket 上，而是 SCTP over DTLS over ICE。

SctpTransport::Start 位于 pc/sctp_transport.cc:174。SCTP 只有在 DTLS transport 可用并完成协商后才具备发送条件。

## 6. 线程和关闭

PeerConnection API 和 SDP 状态主要在 signaling thread。ICE、DTLS、媒体和 SCTP 底层对象主要在 network thread 或 worker thread。状态回调会跨线程投递，不能假设 API 调用和回调同步发生。

关闭流程会先使 observer 失效，再准备 SDP handler、停止 transceiver、获取媒体 channel teardown task，最后关闭 transport 和 call。应用仍持有的 Sender、Receiver 或 DataChannel 引用可能继续收到关闭状态，但不能再发送数据。

## 7. 源码验证和未验证范围

~~~bash
git -C .research/webrtc rev-parse HEAD
git -C .research/webrtc grep -n 'PeerConnection::AddTrack' HEAD -- pc/peer_connection.cc
git -C .research/webrtc grep -n 'AddTrackUnifiedPlan' HEAD -- pc/rtp_transmission_manager.cc
git -C .research/webrtc grep -n 'DataChannelController::OnDataReceived' HEAD -- pc/data_channel_controller.cc
~~~

已确认源码 commit 为 bec03ed3519f28e587be0ba6119a2c153185cf72。本文未运行完整 Chromium/WebRTC GN 构建，也未执行真实摄像头、麦克风或 SCTP 互操作测试。

## 8. 排错建议

| 现象 | 首先检查 |
|---|---|
| AddTrack 成功但没有 RTP | SDP、sender、ICE、DTLS 和底层 media channel |
| 收到远端 RTP 但没有 track | MID、SSRC、payload type、transceiver 方向 |
| DataChannel 一直 connecting | data m-line、DTLS fingerprint、SCTP Start 和 ICE |
| DataChannel open 后发送失败 | OnReadyToSend、SctpTransport::IsReadyToSend |
| remove track 后仍有旧包 | sender detach、media channel teardown 和旧 SSRC |
| 关闭后仍有回调 | signaling/network safety flag 和 observer 生命周期 |

## 9. 总结

PeerConnection 是协调层，不直接承担所有媒体工作。AddTrack 和 AddTransceiver 先改变协商对象，Sender 和 Receiver 再把协商状态连接到底层媒体通道。DataChannel 经过 DataChannelController、SCTP、DTLS 和 ICE transport，必须按层确认状态。

## 10. 参考依据

- pc/peer_connection.cc
- pc/rtp_transmission_manager.cc
- pc/rtp_sender.cc
- pc/rtp_receiver.cc
- pc/data_channel_controller.cc
- pc/sctp_transport.cc
- pc/jsep_transport_controller.cc
