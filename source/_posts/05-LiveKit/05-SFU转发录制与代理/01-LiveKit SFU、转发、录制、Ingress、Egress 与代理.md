---
title: LiveKit SFU、转发、录制、Ingress、Egress 与代理
date: 2026-12-28 05:20:00
tags:
  - LiveKit
  - SFU
  - Ingress
  - Egress
  - 录制
  - 代理
categories:
  - LiveKit
comments: true
---
本文梳理 LiveKit SFU 的发布订阅转发、Simulcast/Dynacast、录制、Ingress、Egress 和代理边界。

## 1. SFU 转发

Publisher 把 RTP 发到 room owner，SFU 根据 subscriber 的订阅、层级和带宽选择转发。Server 通常不对每个订阅者重新编码，扩展性依赖路由、网络和接收端解码能力。

## 2. Simulcast/Dynacast

Simulcast 提供多个空间/质量层，Dynacast 根据订阅者需求关闭不必要的层。排查画质时要同时看发布层、订阅层、RTCP feedback 和客户端解码。

## 3. 录制和 Egress

Egress 是异步任务，可能输出 MP4、HLS、RTMP 或对象存储。room 媒体可用不代表文件已经完成。任务需要状态、重试、幂等和存储生命周期。

## 4. Ingress

Ingress 把 RTMP、WHIP、SIP 等输入转换成 room participant/track。输入协议、转码、音视频同步和 source metadata 需要单独验证。

## 5. 代理和级联

代理或级联会改变网络路径、延迟、带宽和 room owner。多区域部署需要记录 region、node、room owner、route 和媒体路径。

## 6. 排错

检查 track publication、subscriber permission、layer selection、RTP stats、Egress task、Ingress state 和 Redis/router 日志。

## 7. 总结

SFU、Ingress、Egress 和代理具有不同生命周期。媒体转发、任务状态和客户端订阅必须分层排查。
