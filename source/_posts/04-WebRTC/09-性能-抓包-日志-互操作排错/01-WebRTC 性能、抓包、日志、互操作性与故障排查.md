---
title: WebRTC 性能、抓包、日志、互操作性与故障排查
date: 2026-12-28 02:50:00
tags:
  - WebRTC
  - 性能分析
  - 抓包
  - RTCEventLog
  - 互操作性
  - 故障排查
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文基于 WebRTC commit bec03ed3519f28e587be0ba6119a2c153185cf72，整理性能分析、抓包、RTC event log、统计、互操作性和分层故障排查方法。

一次 WebRTC 故障应同时记录控制面、传输面和媒体面证据。只看最终画面或一个连接状态，无法定位问题发生在哪一层。

## 1. 证据分层

~~~text
信令证据
  SDP、candidate、ICE credentials、fingerprint、MID

传输证据
  ICE state、candidate pair、DTLS state、SRTP suite、RTT、route

媒体证据
  RTP/RTCP、packet loss、NACK、PLI、FEC、jitter、decode time

性能证据
  pacer queue、BWE、CPU、线程调度、编码器耗时、渲染耗时
~~~

每条证据都要带时间戳、PeerConnection 标识、mid、SSRC 或 candidate pair 标识。

## 2. RTCEventLog 和日志

源码中 event log 入口分布在：

- logging/rtc_event_log
- logging/rtc_event_log/ice_logger.cc
- p2p/base/p2p_transport_channel.cc
- p2p/dtls/dtls_transport.cc
- pc/peer_connection.cc

P2PTransportChannel 在候选 pair 添加、销毁、状态变化和 selected pair 切换时记录事件。DTLS transport 在 state、握手版本和 role 变化时记录事件。PeerConnection 负责把上层状态回调给 observer。

日志排查时要区分 RTC_LOG 文本日志、RTCEventLog、RTCStats 和 packet capture。它们回答的问题不同。

## 3. 抓包的边界

抓包可以确认：

- STUN Binding request/response 是否到达。
- TURN Allocate、Refresh、CreatePermission 是否成功。
- DTLS ClientHello、ServerHello 和握手记录是否存在。
- RTP/RTCP 是否通过 selected route 发送。
- SRTP 包长度、序列号和时间戳是否变化。

抓包不能直接证明应用是否消费了远端 track、解码器是否接受了 RTP、BWE 内部状态如何变化、某个包是否被 pacer 延迟后才发送或 FEC 是否成功恢复。因此抓包应与 event log 和 stats 联合使用。

## 4. 分层故障树

### 4.1 没有 candidate

检查 SetLocalDescription、ICE ufrag/pwd、BasicPortAllocatorSession、网络接口过滤、UDP/STUN/TURN phase、STUN DNS 和权限、TURN credentials、realm、nonce 和 allocate。

### 4.2 有 candidate 但 ICE failed

检查远端 candidate、candidate generation 和 ufrag、candidate family/protocol/component、P2PTransportChannel Connection、STUN connectivity check、message integrity、role conflict、timeout 和 remote credential invalidation。

### 4.3 ICE connected 但 DTLS failed

检查 local certificate、remote fingerprint、DTLS role、ICE writable、handshake timeout、DTLS packet demux 和网络设备过滤。

### 4.4 DTLS connected 但媒体不通

检查 DtlsSrtpTransport key exporter、crypto suite、key length、send/receive role、SRTP protect/unprotect、MID、SSRC、payload type、receiver、关键帧和解码器。

## 5. 性能指标

| 指标 | 说明 |
|---|---|
| RTT | 传输往返时间 |
| target bitrate | 拥塞控制输出 |
| actual send bitrate | 实际发送 |
| pacer queue | 发送排队 |
| packet loss | 接收或反馈估计 |
| jitter | RTP 到达抖动 |
| NACK count | 重传请求数量 |
| PLI/FIR count | 关键帧请求数量 |
| FEC rate | 冗余发送比例 |
| encode/decode time | 编解码耗时 |
| render delay | 渲染前额外等待 |
| CPU load | 线程和进程负载 |

不要把 target bitrate 当成实际码率，也不要把 packet loss 直接当成网络丢包。统计指标可能来自不同方向和不同时间窗口。

## 6. 互操作性检查

两端互操作时优先比较：

- SDP 的 m-line、MID、BUNDLE 和 rtcp-mux。
- ICE mode、ufrag、pwd、candidate generation。
- DTLS fingerprint、role 和版本。
- RTP payload type、codec fmtp 和 header extension。
- RTX、RED、ULPFEC、FlexFEC 和 NACK 支持。
- Transport-CC 或 REMB 的反馈方式。
- simulcast/SVC 的 RID、dependency descriptor 和层选择。
- IPv4/IPv6、UDP/TCP/TLS/relay 候选兼容性。

同一个问题在浏览器、原生 SDK 和服务端可能表现为不同错误码。互操作记录应保存完整 SDP、候选、日志和 event log，而不是只保存截图。

## 7. 源码测试入口

关键测试和工具路径包括：

- pc/peer_connection_integrationtest.cc
- p2p/dtls/dtls_ice_integration_test.cc
- pc/dtls_srtp_transport_integrationtest.cc
- video/end_to_end_tests/transport_feedback_tests.cc
- video/end_to_end_tests/fec_tests.cc
- test/peer_scenario/bwe_integration_tests/goog_cc_test.cc
- test/fuzzers/congestion_control_feedback_report_fuzzer.cc
- logging/rtc_event_log

~~~bash
git -C .research/webrtc rev-parse HEAD
git -C .research/webrtc grep -n 'RtcEvent|LogCandidatePair|DtlsTransportState' HEAD -- logging p2p pc
git -C .research/webrtc grep -n 'integrationtest|bwe|fec|transport_feedback' HEAD -- pc p2p video test
~~~

本次未在本机编译完整 WebRTC、运行浏览器互操作、采集真实 pcap 或回放 RTCEventLog。验证范围是源码路径和测试入口核对。

## 8. 最小诊断记录模板

~~~text
call_id:
peer_id:
source_commit:
platform:
browser_or_sdk:
mid:
ssrc:
ice_state:
selected_candidate_pair:
dtls_state:
srtp_suite:
rtt_ms:
target_bitrate_bps:
actual_send_bitrate_bps:
packet_loss:
nack_count:
pli_count:
fec_mode:
event_log_path:
pcap_path:
first_failure_timestamp:
~~~

把控制面和媒体面字段放在同一个记录中，能避免 ICE 看起来成功但媒体没有进入 receiver 的误判。

## 9. 性能优化顺序

1. 先确认连接路径和协议协商正确。
2. 再确认没有持续重传、PLI 风暴或 SRTP 解密失败。
3. 再看 BWE、pacer queue 和编码器输出。
4. 再看 CPU、线程阻塞和渲染调度。
5. 最后调整码率、分辨率、FEC、RTX、simulcast 或 SVC。

不要在连接状态未确认时直接调整编码器参数。性能问题可能只是错误路径导致的反复重连或关键帧请求。

## 10. 总结

WebRTC 排错需要将 SDP、ICE、DTLS、SRTP、RTP/RTCP、拥塞控制、解码和渲染放在同一条时间线上。源码中的事件、统计和测试入口提供了可追溯证据。抓包是重要工具，但它只能证明线上发生了什么，必须和内部状态及媒体统计结合。
