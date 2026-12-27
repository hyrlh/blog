---
title: AOM AV1 低延迟、实时编码与离线高质量模式
date: 2026-12-28 04:50:00
tags:
  - AOM AV1
  - 低延迟
  - 实时编码
  - 离线转码
categories:
  - AOM-AV1
comments: true
---
本文比较 libaom realtime usage、cpu-used、lag-in-frames、keyframe 和 offline quality 配置。

## 1. 实时模式

实时模式降低 lookahead 和搜索深度，优先控制延迟和吞吐。需要同时限制队列、帧间隔和输出 pacing。

## 2. 离线模式

离线模式可以使用更深 lookahead、更高搜索和多遍码率控制，提高压缩效率，但延迟和资源消耗更高。

## 3. 选型

固定内容和目标质量做两套基准，比较 bitrate、VMAF、fps、延迟和资源。
