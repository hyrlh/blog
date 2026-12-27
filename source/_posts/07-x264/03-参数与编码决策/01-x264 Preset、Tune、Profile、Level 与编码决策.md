---
title: x264 Preset、Tune、Profile、Level 与编码决策
date: 2026-12-28 03:30:00
tags:
  - x264
  - Preset
  - Tune
  - Profile
  - Level
  - 编码决策
categories:
  - x264
comments: true
---
本文解释 x264 CLI/API 参数如何影响分析深度、profile/level、GOP、码率和延迟。源码基线为 `0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee`。

## 1. 参数层次

```text
preset/tune
  → param defaults
  → profile/level constraints
  → analyse / rc / threading
  → encoder open validation
```

Preset 是一组参数，不是单一速度开关。Tune 会针对 zerolatency、film、grain 等场景覆盖部分默认值。

## 2. Profile/Level

Profile 限制色彩格式、熵编码、B 帧和工具能力。Level 限制分辨率、帧率、DPB、码率和宏块处理能力。编码器 open 阶段会校验参数，码流 SPS/VUI 会反映实际结果。

## 3. 编码决策

Preset 影响 motion estimation、subme、reference、B-frame、lookahead、trellis、AQ 和线程。速度、质量、内存和延迟需要一起评估。

## 4. 验证

固定输入，比较 preset/tune 时记录 frame type、QP、bitrate、fps、延迟和质量。不要只比较 wall time。

## 5. 总结

1. Preset 是参数组合，Tune 是场景偏置。
2. Profile/Level 是解码兼容边界，不应在输出后才发现不匹配。
3. 参数实验必须记录完整配置和源码版本。
