---
title: x265 CLI、Preset、Tune、Profile 与参数体系
date: 2026-12-28 04:00:00
tags:
  - x265
  - CLI
  - Preset
  - Tune
  - Profile
  - 参数
categories:
  - x265
comments: true
---
本文梳理 x265 CLI、API 参数、preset/tune/profile/tier/level 和参数校验。

## 1. 参数来源

CLI 解析、`x265_param_default`、preset/tune、API reconfig 和 zone 都可能影响最终参数。应记录最终打印参数，而不是只保存命令行。

## 2. Preset/Tune

Preset 改变分析深度、搜索、参考帧、lookahead、线程和 RDO。Tune 影响 grain、zerolatency 等场景。Profile/tier/level 约束码流兼容和资源上限。

## 3. 验证

保存 CLI、x265 build、VPS/SPS/PPS 和目标解码器能力。参数变更后重新检查 level 和 VBV。
