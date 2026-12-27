---
title: AOM AV1 参考帧、环路滤波、工具开关与质量
date: 2026-12-28 04:40:00
tags:
  - AOM AV1
  - 参考帧
  - CDEF
  - Loop Restoration
  - 质量
categories:
  - AOM-AV1
comments: true
---
本文分析 AV1 reference frame、intra/inter prediction、CDEF、loop restoration、film grain 和工具开关。

## 1. 参考帧

AV1 维护多种 reference slots。错误的 reference 映射、show-existing-frame 和 refresh flags 会影响解码顺序和随机访问。

## 2. 环路工具

CDEF、loop restoration 和 film grain 影响主观质量、码率、计算量和解码复杂度。工具开关需要结合内容和硬件解码器测试。

## 3. 质量验证

固定输入和码率，记录 PSNR/SSIM/VMAF、主观质量、编码耗时和解码耗时。
