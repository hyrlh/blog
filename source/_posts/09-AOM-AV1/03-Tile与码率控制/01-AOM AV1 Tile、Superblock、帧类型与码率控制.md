---
title: AOM AV1 Tile、Superblock、帧类型与码率控制
date: 2026-12-28 04:35:00
tags:
  - AOM AV1
  - Tile
  - Superblock
  - 码率控制
  - 帧类型
categories:
  - AOM-AV1
comments: true
---
本文梳理 libaom 的 superblock、tile、keyframe/inter frame、quantizer、rate control 和 SVC 边界。源码基线为 `libaom-3.15.1`。

## 1. Superblock 与 Tile

Superblock 是 AV1 编码和并行的基本空间单位，Tile 把帧划分为可独立处理的区域。Tile 数量影响并行度、码流开销、跨区域预测和解码器能力。

## 2. 帧类型

Key frame、inter frame、switch frame 和 show-existing-frame 会影响参考帧、随机访问、低延迟和错误恢复。

## 3. 码率控制

usage、cpu-used、target bitrate、quantizer、buffer model、lookahead 和 keyframe interval 共同决定输出。实时和离线模式目标不同。

## 4. 验证

记录 tile、frame type、Q index、frame bits、keyframe interval、latency 和质量指标。
