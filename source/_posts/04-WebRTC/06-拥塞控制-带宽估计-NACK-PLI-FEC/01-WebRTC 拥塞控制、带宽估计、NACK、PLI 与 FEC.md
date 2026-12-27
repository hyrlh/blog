---
title: WebRTC 拥塞控制、带宽估计、NACK、PLI 与 FEC
date: 2026-12-28 02:20:00
tags:
  - WebRTC
  - 拥塞控制
  - 带宽估计
  - GoogCC
  - NACK
  - PLI
  - FEC
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文基于 WebRTC commit bec03ed3519f28e587be0ba6119a2c153185cf72，串起 RTP 发送、Transport-CC 反馈、GoogCC 网络控制、NACK、PLI、FEC 和发送码率调整的源码路径。

拥塞控制估计路径容量和排队延迟，决定允许发送多少。NACK 请求重传已经丢失的 RTP 包。PLI/FIR 请求编码器生成新的关键帧。FEC 提前发送冗余，尝试在不重传的情况下恢复丢包。

## 1. 源码地图

主要源码路径：

- modules/congestion_controller/goog_cc/goog_cc_network_control.cc
- modules/congestion_controller/goog_cc/delay_based_bwe.cc
- modules/congestion_controller/goog_cc/acknowledged_bitrate_estimator.cc
- modules/congestion_controller/goog_cc/loss_based_bwe_v2.cc
- modules/congestion_controller/rtp/transport_feedback_adapter.cc
- modules/pacing/rtp_packet_pacer.h
- modules/video_coding/nack_requester.cc
- modules/rtp_rtcp/source/rtcp_packet/nack.cc
- modules/rtp_rtcp/source/rtcp_packet/pli.cc
- modules/rtp_rtcp/source/ulpfec_generator.cc
- modules/rtp_rtcp/source/flexfec_receiver.cc

## 2. 反馈闭环

~~~text
发送 RTP
  ↓
TransportSequenceNumber 和 packet send time
  ↓
接收端生成 Transport-CC feedback
  ↓
TransportFeedbackAdapter
  ↓
AcknowledgedBitrateEstimator 和 DelayBasedBwe
  ↓
GoogCcNetworkController
  ↓
TargetRate、Pacing、CongestionWindow
  ↓
RtpPacketPacer 和发送端
~~~

恢复链路如下：

~~~text
接收端检测序列号缺口
  ↓
NACK
  ↓
发送端 PacketHistory
  ↓
RTX 或原包重传

解码器无法继续
  ↓
PLI 或 FIR
  ↓
编码器生成关键帧

发送端或接收端启用 FEC
  ↓
ULPFEC、RED 或 FlexFEC
  ↓
接收端恢复部分丢包
~~~

## 3. Transport-CC 到带宽估计

modules/congestion_controller/rtp/transport_feedback_adapter.cc 负责把 RTP transport feedback 转成网络控制模块能够消费的反馈结构。它需要关联发送包时间、序列号、接收时间和网络路由。

AcknowledgedBitrateEstimator 通过已确认到达的包估计有效吞吐。DelayBasedBwe 观察包组间延迟趋势，判断排队是增长还是减少。LossBasedBweV2 结合丢包和吞吐补充估计。

GoogCcNetworkController 位于 modules/congestion_controller/goog_cc/goog_cc_network_control.cc，输出目标码率、探测结果、拥塞窗口和 pacing 决策。它不是一个单独的码率变量，而是接收多个网络事件后重新计算目标状态的网络控制器。

## 4. 延迟、丢包与探测

常见输入包括：

- Transport-CC 到达时间反馈。
- RTT 估计。
- 丢包率和连续丢包。
- Probe cluster 的吞吐结果。
- ALR 状态。
- 网络路由变化。
- 编码器申请的最小和最大码率。

ProbeController 通过短时间的探测包估计可用容量。ALR detector 用来区分应用空闲和网络不给发送机会，避免把应用没有数据误判为网络容量下降。

DelayBasedBwe 的趋势判断关注排队延迟变化。单次延迟尖峰不一定马上降码率，连续趋势和反馈窗口才会影响状态转移。输出还会受到安全上限、最小码率、编解码器约束和 pacing 约束。

## 5. Pacer 和拥塞窗口

目标码率输出后，RtpPacketPacer 负责将待发送 RTP 包按时间分布发送。pacer 解决发送节奏问题，拥塞控制解决允许发送多少的问题。

CongestionWindowPushbackController 在发送队列增长时可以限制媒体发送，避免大量数据堆在 pacer 后面。排查“估计带宽正常但延迟很高”时，不能只看 BWE，还要看 pacer queue、拥塞窗口和应用发送节奏。

## 6. NACK 和 RTX

视频接收端通过序列号缺口发现丢包，NackRequester 维护待请求的序列号集合，并按退避策略发送 RTCP NACK。发送端 PacketHistory 保存近期 RTP 包，收到 NACK 后查找原包并通过 RTX 或原 SSRC 重发。

NACK 的边界包括：

- 丢包太旧，发送端 PacketHistory 中已经没有。
- 丢包连续增长，NACK 自身也可能丢失。
- 重传包到达时，解码器已经跳过依赖关系。
- 重传占用 pacing 和拥塞预算，可能进一步增加排队。
- 音频和视频的丢包恢复策略不同。

## 7. PLI、FIR 和关键帧

PLI 位于 modules/rtp_rtcp/source/rtcp_packet/pli.cc。它表达接收端无法继续正确解码，希望发送端刷新参考帧。FIR 的语义更强，通常用于需要新的完整关键帧的场景。

PLI 不是重传请求。发送端收到请求后，需要通知编码器生成关键帧。关键帧会带来瞬时码率峰值，因此拥塞控制、pacer 和关键帧策略必须配合。

常见触发原因包括关键参考帧丢失、解码器检测到不可恢复的参考帧缺口、新订阅者加入以及媒体路径重新建立。

## 8. FEC

WebRTC 源码中同时存在 ULPFEC、RED 和 FlexFEC 路径：

- ulpfec_generator 生成 RTP 级冗余。
- RED 组合主编码和冗余编码。
- FlexFEC 有独立的 RTP payload 和接收恢复逻辑。
- video_coding/fec_controller_default 根据丢包和码率决定 FEC 比例。

FEC 使用发送带宽换取恢复能力。配置过高会减少主媒体码率，配置过低则无法覆盖当前丢包模式。FEC 与 NACK 可以同时使用，但两者共享发送预算和接收端处理资源。

## 9. 状态组合和典型现象

| 现象 | 可能状态组合 |
|---|---|
| 带宽估计下降但丢包不高 | 延迟趋势上升、队列增长或路由变化 |
| NACK 很多但画面仍卡 | PacketHistory 不足、依赖帧缺失或重传超时 |
| PLI 频繁 | 关键帧丢失、解码器状态反复失效或新订阅者反复加入 |
| FEC 码率很高 | 丢包模型估计偏高、FEC controller 配置或恢复率异常 |
| BWE 很高但发送码率低 | pacer queue、拥塞窗口、编码器上限或应用发送不足 |
| RTT 正常但视频延迟增加 | 排队延迟、pacer backlog 或解码器缓冲增长 |

## 10. 测试和验证入口

源码中可优先查看：

- modules/congestion_controller/goog_cc/*_unittest.cc
- modules/congestion_controller/rtp/transport_feedback_adapter_unittest.cc
- test/peer_scenario/bwe_integration_tests/goog_cc_test.cc
- video/end_to_end_tests/transport_feedback_tests.cc
- video/end_to_end_tests/fec_tests.cc
- modules/rtp_rtcp/source/nack_rtx_unittest.cc
- modules/rtp_rtcp/source/flexfec_receiver_unittest.cc

~~~bash
git -C .research/webrtc rev-parse HEAD
git -C .research/webrtc grep -n 'DelayBasedBwe|AcknowledgedBitrateEstimator|GoogCcNetworkController' HEAD -- modules/congestion_controller/goog_cc
git -C .research/webrtc grep -n 'TransportFeedbackAdapter' HEAD -- modules/congestion_controller/rtp
git -C .research/webrtc grep -n 'NackRequester|Flexfec' HEAD -- modules modules/video_coding
~~~

本文完成了源码路径和调用关系核对，但没有在本机执行完整 WebRTC GN 构建、网络仿真或端到端 BWE 测试。具体阈值和 field trial 行为应以该 commit 的测试和运行配置为准。

## 11. 排错顺序

1. 确认 RTP 包是否实际发出，以及是否带有 transport sequence number。
2. 确认接收端是否生成 Transport-CC feedback，feedback 是否回到发送端。
3. 检查 TransportFeedbackAdapter 是否关联到正确的发送包。
4. 查看 delay、loss、RTT、probe 和 ALR 输入是否更新。
5. 看 GoogCC 输出目标码率是否变化。
6. 对照 pacer queue、拥塞窗口和编码器实际输出。
7. 发生丢包时分别看 NACK、RTX、PLI/FIR 和 FEC 是否出现。
8. 避免只凭最终画面卡顿判断是带宽、丢包还是解码器问题。

## 12. 总结

WebRTC 的拥塞控制是事件驱动的闭环。反馈适配器把包级观测送进带宽估计器，网络控制器输出目标状态，pacer 和编码器执行发送节奏。NACK、PLI 和 FEC 处理恢复问题，它们会反过来影响发送预算和排队，需要放到同一条数据流中分析。
