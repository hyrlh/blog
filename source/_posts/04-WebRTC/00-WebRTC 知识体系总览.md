---
title: WebRTC 知识体系总览
date: 2026-12-27 23:30:00
tags:
  - WebRTC
  - 实时通信
  - 知识体系
categories:
  - WebRTC
comments: true
---
本文是 **WebRTC** 知识域的总览母篇，先建立地图、边界、版本维度和后续输出顺序。详细机制会继续拆成专题篇、实践篇和排错篇。

WebRTC 知识域覆盖协议、浏览器、原生 SDK、服务端和网络诊断。内容会把信令、ICE、DTLS/SRTP、RTP/RTCP、拥塞控制和 SFU 放在同一条媒体数据流中理解。

**知识域类型**：协议和系统
**文章定位**：知识域总览母篇
**后续首篇**：WebRTC 整体架构和媒体数据流

## 推荐一级章节

1. 整体架构和媒体数据流
2. SDP、信令、ICE、STUN 和 TURN
3. DTLS、SRTP、密钥和安全边界
4. RTP/RTCP、编解码协商和同步
5. PeerConnection、Track、Sender/Receiver 和 DataChannel
6. 拥塞控制、带宽估计、NACK、PLI 和 FEC
7. SFU、MCU、级联和多方会议
8. 浏览器、原生 SDK、服务端和网络诊断
9. 抓包、日志、互操作性和性能排错

## 版本与兼容性维度

本知识域重点记录：协议规范、浏览器版本、原生 SDK、编解码器、服务端实现和互操作性矩阵。

每篇专题文章都需要说明当前基线、适用环境、实现差异、验证命令和工作草案或实验特性的状态。单一平台的实测结果会标注平台，避免直接扩大为通用结论。

## 统一文章节奏

后续文章沿用通用知识规范：

1. 文章定位、前置知识和覆盖边界
2. 概念总览和整体架构
3. 最小示例、核心 API、协议或数据流
4. 内部机制和状态变化
5. 边界、错误模式、安全、兼容性和性能
6. 版本、平台、工具和实现差异
7. 综合实验、案例、工程选型和排错
8. 总结、参考依据和关联篇目

## 当前状态

该知识域已建立目录和输出路线，后续按需求继续产出详细母篇和专题篇。

## 已发布专题

- [RTP/RTCP 数据流、反馈和状态机](./02-RTP-RTCP-反馈状态机/01-WebRTC%20RTP-RTCP%20反馈状态机与%20RTX-FEC/)
- [SDP 编解码协商与 RTP Header Extension](./03-SDP-编解码协商/01-WebRTC%20SDP%20编解码协商与%20RTP%20Header%20Extension/)
- [RTP-NTP 时间戳与视频同步](./04-时间戳与同步/01-WebRTC%20RTP-NTP%20时间戳与视频同步/)
- [接收端 NACK、PacketHistory 与 RTX 重传](./05-NACK与RTX状态机/01-WebRTC%20接收端%20NACK、发送端%20PacketHistory%20与%20RTX%20重传/)
- [视频 PacketBuffer、FrameBuffer 与可解码帧调度](./06-视频包缓冲与帧依赖/01-WebRTC%20视频%20PacketBuffer、FrameBuffer%20与可解码帧调度/)
- [音频 NetEq、抖动缓冲与播放调度](./07-音频NetEq与播放调度/01-WebRTC%20音频%20NetEq、抖动缓冲与播放调度/)
- [ICE、STUN/TURN、DTLS-SRTP 与连接建立状态机](./08-ICE-DTLS-连接建立/01-WebRTC%20ICE、STUN-TURN、DTLS-SRTP%20与连接建立状态机/)
- [PeerConnection、Track、Sender、Receiver 与 DataChannel](./05-PeerConnection-Track-Sender-Receiver-DataChannel/01-WebRTC%20PeerConnection、Track、Sender、Receiver%20与%20DataChannel/)
- [拥塞控制、带宽估计、NACK、PLI 与 FEC](./06-拥塞控制-带宽估计-NACK-PLI-FEC/01-WebRTC%20拥塞控制、带宽估计、NACK、PLI%20与%20FEC/)
- [SFU、MCU、级联与多方会议架构](./07-SFU-MCU-级联-多方会议/01-WebRTC%20SFU、MCU、级联与多方会议架构/)
- [浏览器、原生 SDK、服务端与网络诊断边界](./08-浏览器-原生SDK-服务端诊断/01-WebRTC%20浏览器、原生%20SDK、服务端与网络诊断边界/)
- [性能、抓包、日志、互操作性与故障排查](./09-性能-抓包-日志-互操作排错/01-WebRTC%20性能、抓包、日志、互操作性与故障排查/)
