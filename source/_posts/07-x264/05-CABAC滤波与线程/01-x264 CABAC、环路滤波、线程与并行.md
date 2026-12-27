---
title: x264 CABAC、环路滤波、线程与并行
date: 2026-12-28 03:35:00
tags:
  - x264
  - CABAC
  - deblock
  - 线程
  - 并行
categories:
  - x264
comments: true
---
本文分析 x264 的 CABAC/CAVLC、deblock、frame threads、sliced threads 和 lookahead threads。

## 1. CABAC/CAVLC

CABAC 通常提高压缩效率，但增加计算复杂度和解码成本。Profile 和下游解码能力必须匹配。

## 2. 环路滤波

deblocking 作用于重建图像和参考帧，会影响主观质量、参考质量和边界伪影。线程边界与 slice/tile 不同，不能把滤波看作独立后处理。

## 3. 线程层次

x264 包含 frame threads、sliced threads、lookahead threads 和 threadpool。线程数影响 frame delay、DPB、内存和输出顺序。

## 4. 性能验证

记录每帧编码耗时、线程利用率、delayed frames、缓存峰值、质量和码率。用相同 CPU affinity 比较。

## 5. 总结

CABAC、滤波和线程共同影响压缩率、质量、吞吐和延迟，必须联合测试。
