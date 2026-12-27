---
title: OpenH264 编译、跨平台、API/ABI 与集成
date: 2026-12-28 03:15:00
tags:
  - OpenH264
  - 编译
  - 跨平台
  - API
  - ABI
  - 集成
categories:
  - OpenH264
comments: true
---
本文梳理 OpenH264 的构建入口、平台汇编、公共 ABI、动态库集成和 WebRTC/FFmpeg 接入边界。源码基线为 `d6f1960cdd746f6dc2702d90a4162d483b932782`。

## 1. 构建入口

OpenH264 的构建依赖 Makefile、平台 make include、汇编工具和目标架构配置。完整源码构建前应确认 `codec/*/targets.mk`、编译器、汇编器和平台变量齐全。

## 2. API/ABI

公共头文件位于 `codec/api/wels`。集成时要固定：

- public header 版本。
- library release/commit。
- bit depth/chroma format。
- C ABI 和符号导出。
- 动态库路径和运行时加载方式。

不要混用不同 release 的 header 和 shared library。

## 3. 跨平台

x86、ARM/AArch64、LoongArch 等平台可能走不同 SIMD 汇编和 CPU feature dispatch。交付包要记录架构、编译器、优化级别和是否启用汇编。

## 4. WebRTC/FFmpeg 集成

集成层需要完成：

```text
RTP packet / AVFrame
  → I420/NV12 / stride conversion
  → OpenH264 input
  → Access Unit / NALU
  → RTP packetizer / muxer
```

API 成功不代表封装器接受码流，必须检查 Annex-B、AVCC、SPS/PPS、profile-level-id 和 timestamp。

## 5. 验证

```bash
make -C .research/openh264 -j2
# 在完整源码中执行 API sample、encoder/decoder tests
```

当前本地 partial clone 缺少构建文件，完整构建未完成。已用 Homebrew OpenH264 2.7.0 完成 API 烟测。

## 6. 总结

1. OpenH264 集成必须固定 header、库、架构和 ABI。
2. SIMD/汇编是平台相关行为，不能直接推广 benchmark。
3. WebRTC/FFmpeg 接入还需要处理颜色格式、NALU、参数集和时间戳。
