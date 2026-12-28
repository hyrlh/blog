---
title: FFmpeg 线程、性能、日志、调试与故障排查
date: 2026-12-28 13:00:00
tags:
  - FFmpeg
  - 性能
  - 线程
  - 日志
  - 调试
  - 故障排查
categories:
  - FFmpeg
comments: true
---
本文给出 FFmpeg 性能、线程、日志、调试、FATE 和故障排查方法。

## 1. 线程层次

线程可能来自 codec frame/slice threading、filter graph、demux/mux、设备、外部库和硬件后端。`-threads` 不是所有组件的统一线程开关。

## 2. 性能指标

记录：

```text
wall time
fps / speed
CPU per core
memory peak
queue depth
encode/decode latency
bitrate / quality
I/O throughput
```

## 3. 日志

常用：

```bash
-loglevel error|warning|info|verbose|debug|trace
-report
-stats
```

生产排障应保存命令、buildconf、输入 URL、codec、format、协议、日志和系统环境。

## 4. FATE 与回归

FATE 结果需要绑定源码版本、配置和平台。媒体处理改动至少做 API 示例、CLI 回环、目标容器和 codec 样本回归。

## 5. 故障树

```text
打开失败 → URL/权限/协议/AVIO
无 stream → probing/demux/format
无 frame → decoder/parser/packet/flush
滤镜失败 → graph/pad/format/time base
无输出 → encoder/muxer/timestamp/codec
性能下降 → threads/SIMD/I/O/外部库/hardware
```

## 6. 调试工具

可组合 `ffmpeg -report`、`ffprobe`、`-loglevel trace`、FATE、gdb/lldb、Instruments/perf、系统抓包和硬件厂商工具。不要只看最后一行错误。

## 7. 常见问题

- 速度低但 CPU 空闲，可能被 I/O、设备、锁或单线程阶段限制。
- 码率变高，检查 preset、线程、外部 encoder、VBV 和输入时间戳。
- 只在 release 包失败，比较 configure、外部库和 license features。

## 8. 总结

性能与排错必须同时记录版本、构建、输入、线程、外部依赖、日志和可复现实验。
