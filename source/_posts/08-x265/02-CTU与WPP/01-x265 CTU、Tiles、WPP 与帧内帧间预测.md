---
title: x265 CTU、Tiles、WPP 与帧内帧间预测
date: 2026-12-28 02:05:00
tags:
  - x265
  - HEVC
  - CTU
  - WPP
  - Tiles
  - 并行
  - 源码分析
categories:
  - x265
comments: true
---
本文分析 x265 中 CTU 划分、帧内帧间预测、Tiles、Wavefront Parallel Processing、frame threads 和线程边界。文章基于 x265 commit `b81f650e21e8aacbe6a9ad04ce14aefc05b932c6`，重点说明参数如何映射到编码器对象和任务依赖。

## 1. CTU 是 HEVC 编码调度的基本单位

x265 的最大 CTU 通常由 `maxCUSize` 决定。编码器根据源图像尺寸计算 CTU 行列数，并在 `Encoder::configure` 阶段校验：

- 图像至少包含一个 CTU。
- CTU 尺寸符合 profile/level 和构建约束。
- WPP 需要足够的行数和列数。
- Tiles、slices 和 WPP 的组合不产生非法边界。

每个 CTU 内部还会递归划分 CU/PU/TU，做帧内方向、帧间运动估计、merge、skip、变换和量化决策。

## 2. 帧内预测与帧间预测

### 帧内预测

帧内预测只使用当前帧已重建邻居，常见方向包括 planar、DC 和 angular。CTU 边界、Tiles 和 WPP 会影响可用邻居范围。

### 帧间预测

帧间预测从 DPB 参考帧读取运动信息，涉及：

- list0/list1 reference。
- motion estimation。
- merge/skip。
- weighted prediction。
- B 帧双向预测。
- RPS 管理。

搜索范围和参考帧数量会明显改变 CTU 计算量。preset 主要通过调整这些分析深度改变质量、吞吐和延迟。

## 3. Tiles 的空间分区

Tiles 把一帧划分成多个矩形区域，区域之间可以降低部分依赖并便于并行和错误隔离。代价包括：

- 跨 tile 的预测和滤波受限。
- tile header 增加开销。
- 小 tile 可能降低压缩效率。
- RTP/封装和解码器需要支持对应 tile 码流。

Tiles 适合大分辨率和并行解码场景，但不能只为增加线程数而盲目切分。

## 4. WPP 的行级并行

x265 在 `Encoder::configure` 中检查 WPP 条件。源码明确避免在只有一行或列数太少时启用 WPP，因为并行收益不足且稳定性边界更差。

WPP 以 CTU row 为基本调度单位。后续行通常等待前一行达到足够的进度，以保证左上邻居和熵编码上下文可用：

```text
row 0: CTU0 → CTU1 → CTU2 → ...
row 1:       等待 row0 进度后开始
row 2:             等待 row1 进度后开始
```

WPP 不是完全独立的行并行。行间依赖、loop filter、SAO 和 entropy context 同步都会影响可扩展性。

## 5. frame threads 与 WPP 的层次

x265 可能同时使用：

- frame threads，多个帧并行。
- WPP，单帧内多行并行。
- slice threads，按 slice 分割任务。
- lookahead threads，提前分析输入帧。
- ThreadedME，运动估计任务并行。

多层并行会增加吞吐，也会增加：

- DPB 和重建帧内存。
- 线程同步开销。
- 输出顺序管理。
- NUMA 和缓存压力。
- 实时延迟的不可预测性。

性能分析需要分层记录，不能只看总线程数。

## 6. `FrameEncoder::compressFrame` 的任务边界

FrameEncoder 负责一帧的主要编码。压缩阶段包括：

1. 初始化 slice 和 frame context。
2. 为 CTU 建立编码数据。
3. 运行帧内/帧间分析和 RDO。
4. 生成熵编码结果。
5. 触发 deblock、SAO 和 frame filter。
6. 汇总 NAL 和统计。

行级任务完成顺序不一定等于 CTU 逐个串行顺序。调试 output mismatch 时，应记录 POC、slice type、CTU row、WPP wait 和 frame thread 状态。

## 7. Loop filter 与跨行依赖

去块滤波和 SAO 可能需要相邻 CTU 的重建结果。WPP 行完成不等于整帧可输出，后处理阶段还要等待必要的 row/slice 依赖。

如果启用 Tiles，tile 边界可能限制滤波或改变邻居访问。性能上，编码器有时会在 CTU 分析完成后等待 filter pipeline，形成“分析快但输出慢”的现象。

## 8. 参数选择

| 目标 | 关注参数 |
| --- | --- |
| 低延迟 | frame threads、B 帧、lookahead、WPP、VBV |
| 高吞吐 | frame threads、WPP、Tiles、NUMA、SIMD |
| 高质量 | CTU 大小、搜索范围、参考帧、RDO、lookahead |
| 并行解码 | Tiles、slices、码流封装支持 |
| 稳定码率 | VBV、frame type、lookahead、AQ |

参数必须和解码器、封装器及部署 CPU 一起验证。增加 tile 数量可能提高并行度，却可能损失压缩效率和跨 tile 预测收益。

## 9. 源码验证命令

```bash
cd .research/x265

git show b81f650e21e8aacbe6a9ad04ce14aefc05b932c6:source/encoder/encoder.cpp | \
  grep -n -E 'WPP|wpp|CTU|FrameEncoder|compressFrame'
git show b81f650e21e8aacbe6a9ad04ce14aefc05b932c6:source/common/param.cpp | \
  grep -n -E 'WaveFront|bEnableWavefront|maxCUSize|Tile'
git show b81f650e21e8aacbe6a9ad04ce14aefc05b932c6:source/encoder/frameencoder.cpp
```

建议实验固定一段 4K YUV，比较 WPP、Tiles、frame threads 和关闭并行时的：

- 编码 fps。
- CPU 利用率。
- 内存峰值。
- frame delay。
- 码率和 VMAF/PSNR。
- 输出 NAL 顺序和解码兼容性。

## 10. 常见误区

### WPP 等于无依赖并行

WPP 仍受行间邻居、熵上下文和滤波依赖约束。

### Tiles 只影响编码速度

Tiles 也改变预测边界、码流开销、错误恢复和解码器并行方式。

### 线程越多越快

线程同步、内存带宽、NUMA、frame delay 和负载不均会形成收益上限。

## 11. 版本与验证范围

本文基于 x265 commit `b81f650e21e8aacbe6a9ad04ce14aefc05b932c6`，完成 CTU、WPP、Tiles 和 FrameEncoder 的静态分析。未运行完整 4K 性能矩阵，具体参数收益需要在目标 CPU、位深、分辨率和解码器组合中实测。

## 12. 总结

1. CTU 是 x265 内部分析和线程调度的基本单位，内部还会递归划分 CU/PU/TU。
2. 帧内、帧间预测和 RDO 决定 CTU 码率与质量，参考帧和搜索深度决定主要计算成本。
3. WPP 以行级并行提高吞吐，但受到邻居、熵上下文和滤波依赖约束。
4. Tiles 提供空间分区和并行机会，同时改变压缩效率和解码边界。
5. frame threads、WPP、Tiles、lookahead 和 NUMA 必须联合评估，不能只比较线程数。
