---
title: AOM AV1 码流分析、容器、解码兼容与生态
date: 2026-12-28 04:55:00
tags:
  - AOM AV1
  - OBU
  - IVF
  - MP4
  - RTP
  - 解码兼容
categories:
  - AOM-AV1
comments: true
---
本文梳理 AV1 OBU、sequence header、temporal delimiter、IVF、Matroska、ISOBMFF、RTP 和解码兼容。

## 1. OBU

编码输出需要识别 sequence header、frame header、tile group、metadata 和 temporal delimiter。OBU 不能直接等同于容器 sample。

## 2. 容器与 RTP

IVF 适合测试，MP4/WebM 需要写容器 metadata，RTP 需要遵守 AV1 payload 规范。时间戳、keyframe、OBU aggregation 和 fragmentation 必须一致。

## 3. 兼容性

使用目标浏览器、硬件解码器、FFmpeg 和 RTP packetizer 进行回归。
