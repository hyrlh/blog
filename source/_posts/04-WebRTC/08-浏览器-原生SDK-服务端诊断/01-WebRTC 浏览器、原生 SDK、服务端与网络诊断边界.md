---
title: WebRTC 浏览器、原生 SDK、服务端与网络诊断边界
date: 2026-12-28 02:40:00
tags:
  - WebRTC
  - 浏览器
  - 原生SDK
  - 服务端
  - 网络诊断
  - PeerConnection
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文基于 WebRTC commit bec03ed3519f28e587be0ba6119a2c153185cf72，整理浏览器 JavaScript、Android/iOS 原生 SDK、C++ PeerConnection 核心和服务端 WebRTC 端点之间的边界，并给出网络诊断路径。

四类环境共享 ICE、DTLS、SRTP、RTP/RTCP 等协议语义，但入口、线程、回调、日志和可配置参数不同。

## 1. 四层边界

~~~text
浏览器 JavaScript API
  ↓ WebIDL / 浏览器内部绑定
浏览器 WebRTC 实现
  ↓
C++ PeerConnection / media / p2p
  ↓ JNI / Objective-C++ / C API
Android、iOS、桌面原生 SDK
~~~

服务端可能使用同一套 C++ WebRTC 核心作为 PeerConnection 端点，也可能使用其他语言或媒体服务器实现 RTP/SRTP/SFU/MCU。

## 2. C++ 核心入口

PeerConnection::InitializeNetworkThread 位于 pc/peer_connection.cc:624，负责连接 transport controller 的回调和网络组件。

核心回调包括：

- signal_ice_candidates_gathered
- signal_ice_connection_state
- signal_connection_state
- signal_standardized_ice_connection_state
- signal_ice_gathering_state
- signal_ice_candidate_error
- signal_ice_candidate_pair_changed

这些回调在 network thread 产生，再投递到 signaling thread。应用层不应假设回调与调用 API 同步发生。

## 3. Android 原生 SDK 边界

Android Java API 主要位于 sdk/android/api/org/webrtc。Native PeerConnection JNI 入口位于：

- sdk/android/src/jni/pc/peer_connection.cc
- sdk/android/src/jni/pc/peer_connection_factory.cc
- sdk/android/src/jni/pc/ice_candidate.cc

典型路径如下：

~~~text
Java PeerConnection
  ↓ JNI
Native PeerConnection wrapper
  ↓
C++ PeerConnectionInterface
  ↓
PeerConnection / JsepTransportController / P2PTransportChannel
~~~

诊断 Android 问题时需要同时保留 Java 回调顺序和线程、JNI 参数转换、native signaling/network thread 日志、网络权限、网络切换和 ICE server 配置。

## 4. iOS 原生 SDK 边界

Objective-C API 主要位于 sdk/objc/api/peerconnection，常见入口包括：

- RTCPeerConnection.h/.mm
- RTCIceCandidate.h/.mm
- RTCConfiguration.h/.mm
- RTCPeerConnectionFactory.h/.mm

Objective-C++ wrapper 将配置、track、sender、receiver 和 callback 转换为 C++ 接口。诊断时需要保留 Objective-C 回调线程、ARC 对象生命周期和 native transport 状态。

## 5. 浏览器 JavaScript 边界

浏览器脚本可以观察：

- iceGatheringState
- iceConnectionState
- connectionState
- signalingState
- candidate
- icecandidateerror
- selected candidate pair stats
- inbound-rtp、outbound-rtp 和 remote-inbound-rtp stats

浏览器 API 的状态由内部 PeerConnection 映射出来。内部源码中的 IceTransportState、DtlsTransportState 和 PeerConnectionState 不一定与 JavaScript 回调一一同步。

浏览器诊断时建议把三类证据放在同一时间轴：

1. JavaScript 状态和 getStats。
2. 浏览器内部 WebRTC event log。
3. 服务端或远端 PeerConnection 的 ICE、DTLS 和 RTP 统计。

## 6. 服务端边界

服务端如果是 SFU，通常会维护 participant/session、publishing tracks、subscription graph、每个下行连接的 ICE/DTLS/SRTP、RTP 转发和反馈、码率层选择以及日志指标。

服务端的 room 状态不能替代 PeerConnection 状态。房间显示 participant connected，可能只表示信令在线，媒体 transport 仍在 checking 或 failed。

## 7. 网络诊断顺序

### 7.1 ICE

检查候选类型、STUN binding、TURN allocate、远端 candidate、candidate pair 和 selected pair。

### 7.2 DTLS

检查 local certificate、remote fingerprint、DTLS role、handshake state、fingerprint verification 和 DTLS connected。

### 7.3 SRTP

检查 DtlsSrtpTransport::MaybeSetupDtlsSrtp、crypto suite、exporter keying material、send/receive key 方向以及 RTP/RTCP protect/unprotect。

### 7.4 RTP 和媒体

检查 RTP sender、SSRC、MID、RID、payload type、receiver、关键帧、解码器和渲染器。

## 8. 源码和验证入口

~~~bash
git -C .research/webrtc rev-parse HEAD
git -C .research/webrtc grep -n 'InitializeNetworkThread|OnTransportControllerConnectionState' HEAD -- pc/peer_connection.cc
git -C .research/webrtc grep -n 'PeerConnection' HEAD -- sdk/android/src/jni/pc/peer_connection.cc
git -C .research/webrtc grep -n 'RTCPeerConnection' HEAD -- sdk/objc/api/peerconnection
~~~

本文已核对 C++、Android JNI 和 Objective-C API 的源码入口。没有在本机运行浏览器、Android 或 iOS SDK，也没有连接真实 STUN/TURN 服务。平台特定权限、系统网络切换和浏览器内部日志格式未在本次验证中覆盖。

## 9. 常见问题

| 现象 | 常见误判 | 更合适的检查 |
|---|---|---|
| 浏览器 iceConnectionState connected | 认为媒体一定可播放 | 查看 DTLS、SRTP 和 inbound-rtp stats |
| Android 回调没有触发 | 认为 native 没有状态变化 | 检查 JNI observer 和线程投递 |
| iOS 只有 host candidate | 认为 TURN 配置错误 | 检查网络权限、candidate filter 和 STUN 请求 |
| 服务端 participant online | 认为音视频已连通 | 分开查看信令、ICE、DTLS 和 RTP |
| 远端 track 事件触发但无画面 | 认为 receiver 创建失败 | 查看 RTP 包、解码器、关键帧和 payload type |

## 10. 工程建议

- 为每个环境保存 call id、peer id、mid、transport name、candidate pair、DTLS role 和 SSRC。
- 将 signaling、ICE、DTLS、SRTP 和 RTP 事件使用同一时钟或可转换时间戳。
- Android/iOS wrapper 日志不要丢弃 native error code。
- 浏览器 getStats 和 native RTCStats 要保留采样时刻和选定 candidate pair。
- 服务端房间状态和媒体状态分开建模。
- 生产诊断优先记录结构化事件，再按需要打开高等级日志和抓包。

## 11. 总结

浏览器、原生 SDK、C++ 核心和服务端共享协议栈，但各层拥有不同的 API、线程和诊断证据。网络问题应按 ICE、DTLS、SRTP、RTP、解码的顺序逐层缩小范围，不能只凭一个平台的高层回调作结论。
