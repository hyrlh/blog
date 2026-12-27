---
title: AOM AV1 多线程、SIMD、内存与编码性能
date: 2026-12-28 04:45:00
tags:
  - AOM AV1
  - 多线程
  - SIMD
  - 性能
  - 内存
categories:
  - AOM-AV1
comments: true
---
本文梳理 libaom threads、tile/row-mt、CPU-used、SIMD dispatch、内存和性能实验。

## 1. 并行层次

Tile、row-mt、frame queue 和 SIMD 共同影响吞吐。线程增加会带来同步、内存带宽和延迟成本。

## 2. 性能矩阵

固定 release、编译器、SIMD、bit depth、分辨率、usage、cpu-used、threads、tile 和质量指标，记录 fps、p95 frame time、内存和码率。
