---
title: FFmpeg 版本演进、API/ABI、跨平台与工程集成
date: 2026-12-28 13:05:00
tags:
  - FFmpeg
  - 版本演进
  - ABI
  - API
  - 跨平台
  - 工程集成
categories:
  - FFmpeg
comments: true
---
本文整理 FFmpeg release、libav* API/ABI、外部库、license、跨平台和工程集成边界。

## 1. 版本记录

每次集成固定：

```text
FFmpeg release/tag/commit
libav* major/minor/micro
compiler / OS / CPU
configure flags
external libraries
hardware backend
pkg-config prefix
container/codec/protocol matrix
```

## 2. API/ABI

FFmpeg 的 libav* major 变化通常意味着 ABI 边界变化。应用应避免依赖私有结构和未公开字段，使用公共头文件、版本宏和官方 API。运行时动态库必须与编译时 headers 匹配。

## 3. 外部库与 license

x264、x265、AOM、OpenH264、dav1d、openssl、SDL、SRT 等外部依赖会改变功能集合、license 和发布义务。`configure` 的 GPL/nonfree 选项需要进入构建记录。

## 4. 跨平台

macOS、Linux、Windows、Android、iOS 的设备、硬件加速、动态库命名、汇编器和路径规则不同。不要直接复制另一平台的 configure 命令。

## 5. 集成方式

推荐使用：

- pkg-config 固定 include/lib。
- CMake toolchain 和明确版本检查。
- 运行时库路径自检。
- 最小 API sample。
- stream/container/codec/protocol 兼容矩阵。

## 6. 升级回归

升级前后运行：

```bash
ffmpeg -version
ffmpeg -buildconf
ffprobe -show_streams -show_format -of json sample.mp4
```

再执行 demux/decode/filter/encode/mux、硬件、网络和目标播放器回归。

## 7. 当前基线限制

本文系列使用 FFmpeg 9.1 源码作为静态分析基线，本机 CLI 烟测使用 Homebrew 7.1.1。两者不混写为同一版本事实。当前未完成 GPG 签名验证、FATE 全量和全部硬件平台矩阵。

## 8. 总结

FFmpeg 工程集成的核心是版本、ABI、configure、外部依赖、license、平台和验证矩阵。升级必须以可复现实验和目标环境回归为准。
