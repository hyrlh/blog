---
title: FFmpeg Demux、Mux、AVIO 与时间戳模型
date: 2026-12-28 12:30:00
tags:
  - FFmpeg
  - Demux
  - Mux
  - AVIO
  - PTS
  - DTS
  - time_base
categories:
  - FFmpeg
comments: true
---
本文分析 FFmpeg 9.1 中输入探测、demux、mux、AVIO 和 PTS/DTS/time_base。源码基线为 tag `n9.1`，peeled commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5`。

## 1. 数据流

```text
URL / file / device
  ↓ AVIOContext
format probing
  ↓ AVFormatContext
av_read_frame
  ↓ AVPacket
parser / decoder

AVPacket
  ↓ muxer
AVIOContext
  ↓ output URL
```

Demux 把容器中的交错数据拆成 packet，Mux 把 packet 按目标容器规则重新组织。

## 2. `AVFormatContext`

输入侧保存 `iformat`、stream、metadata、duration、start_time、protocol 和 demux 状态。输出侧保存 `oformat`、输出 stream、metadata、packet interleave 和 muxer 私有参数。

典型输入流程：

```c
avformat_open_input(&fmt, url, NULL, &options);
avformat_find_stream_info(fmt, NULL);
av_read_frame(fmt, packet);
avformat_close_input(&fmt);
```

输出流程：

```c
avformat_alloc_output_context2(&fmt, NULL, NULL, url);
avformat_new_stream(fmt, codec);
avformat_write_header(fmt, NULL);
av_interleaved_write_frame(fmt, packet);
av_write_trailer(fmt);
avformat_free_context(fmt);
```

## 3. AVIO

`AVIOContext` 抽象文件、内存、HTTP、管道和自定义回调。自定义输入可以实现 read/seek/write 回调，但 seek 能力会影响 probing、拖动、长度判断和某些 muxer 行为。

源码入口：

- `libavformat/avio.c`
- `libavformat/aviobuf.c`
- `libavformat/url.c`
- `doc/examples/avio_read_callback.c`

## 4. 时间基

每个 stream 有自己的 `time_base`。PTS/DTS 是以该 time base 表示的整数时间戳。不同对象之间传递时间时必须使用：

```c
av_rescale_q(value, source_time_base, target_time_base);
```

直接把两个 stream 的 PTS 整数相加或比较通常是错误的。

## 5. PTS、DTS 与 B 帧

PTS 表示展示时间，DTS 表示解码顺序。B 帧可能导致 DTS 早于 PTS。编码器、muxer、播放器和网络 packetizer 对这两个时间的使用不同。

排查时记录：

```text
stream index
codec time_base
stream time_base
packet pts/dts/duration
frame best_effort_timestamp
muxer output timestamp
```

## 6. Interleave 和 muxer 约束

`av_interleaved_write_frame` 会按 muxer 需要交错音视频 packet。某些容器要求单调 DTS、合理 duration 或特定 extradata。stream copy 仍需满足目标 muxer 的时间和 codec 约束。

## 7. 验证命令

```bash
ffprobe -v error -show_format -show_streams -of json input.mp4
ffprobe -v error -select_streams v:0 -show_packets -of json input.mp4
ffmpeg -copyts -start_at_zero -i input.mp4 -c copy output.mkv
```

源码示例：`doc/examples/demux_decode.c`、`remux.c`、`mux.c`。

## 8. 常见问题

- duration 为 N/A，可能是不可 seek 的网络输入。
- DTS non-monotonic，可能是编码重排、time base 转换或 muxer 顺序问题。
- 音视频漂移，通常需要检查各自 time base、采样时钟和 rescale。
- 自定义 AVIO 无法探测，可能是 read/seek 回调和 buffer 行为不符合预期。

## 9. 总结

Demux/Mux 的核心是 `AVFormatContext`、`AVIOContext`、`AVPacket` 和时间基转换。PTS/DTS 结论必须带 stream time base，不能只看整数值。
