---
title: OpenH264 多线程、SIMD、内存与性能边界
date: 2026-12-28 03:05:00
tags:
  - OpenH264
  - 多线程
  - SIMD
  - 性能
  - 内存
  - 源码分析
categories:
  - OpenH264
comments: true
---
本文整理 OpenH264 的线程、slice 并行、平台 SIMD、帧缓存和性能测量边界。源码基线为 `d6f1960cdd746f6dc2702d90a4162d483b932782`。

## 1. 并行层次

OpenH264 可能在以下层次并行：

- slice 或 slice segment。
- 空间层和时间层。
- 编码帧流水线。
- 解码线程和 picture queue。
- 平台 SIMD 函数。

并行参数需要与分辨率、slice 数、CPU 核数和实时延迟一起调。

## 2. 编码器线程边界

编码器内部通过 `slice_multi_threading`、task base 和 encoder context 组织工作项。线程数增加后，帧缓存、同步等待和输出排序成本也会上升。低分辨率输入可能无法获得线性收益。

## 3. 解码线程

解码器使用 picture queue 和 decoder thread 处理 NALU、slice 和重建帧。应用调用 `DecodeFrame2` 后，输出帧可能依赖内部队列，必须正确处理 `buffer_status` 和 delayed output。

## 4. SIMD dispatch

OpenH264 针对 x86、ARM/AArch64、LoongArch 等平台提供汇编或 C fallback。性能对：

- 编译器和汇编启用状态。
- CPU feature detection。
- 对齐和 stride。
- bit depth/chroma format。
- 参考帧访问局部性。

敏感。不能用一个架构的 benchmark 推导所有平台。

## 5. 内存与零拷贝

Encoder/Decoder API 的 buffer 生命周期、stride 和对齐要求直接影响复制次数。应用应复用输入帧和输出 buffer，避免在编码线程和渲染线程之间频繁深拷贝。

## 6. 性能指标

至少记录：

```text
encode fps / decode fps
p50/p95/p99 frame time
CPU per core
memory peak
queue depth
frame latency
bitrate / quality
```

## 7. 源码路径

- `codec/encoder/core/inc/slice_multi_threading.h`
- `codec/encoder/core/src/slice_multi_threading.cpp`
- `codec/encoder/core/inc/wels_task_base.h`
- `codec/decoder/core/inc/wels_decoder_thread.h`
- `codec/decoder/core/src/wels_decoder_thread.cpp`
- `codec/encoder/core/arm64/*`
- `codec/encoder/core/x86/*`

## 8. 验证范围

当前源码仓库是 partial clone，无法完成完整构建。文章使用源码结构和 Homebrew OpenH264 2.7.0 API 烟测，SIMD 和多线程性能结论需要在完整源码和目标平台重新验证。

## 9. 总结

1. OpenH264 的并行既有 slice/frame 层，也有 SIMD 层。
2. 线程数增加会同时增加同步、内存和输出排序成本。
3. 性能测试必须固定平台、编译器、输入、位深、线程和质量指标。
4. buffer 生命周期和 stride 是性能与稳定性的共同边界。
