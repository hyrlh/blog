---
title: FFmpeg FilterGraph、格式协商与音视频滤镜
date: 2026-12-28 12:40:00
tags:
  - FFmpeg
  - FilterGraph
  - libavfilter
  - framesync
  - 滤镜
categories:
  - FFmpeg
comments: true
---
本文分析 libavfilter 的 graph、pad、格式协商、buffer source/sink 和 framesync。

## 1. Graph 模型

```text
AVFrame
  → buffersrc
  → filter chain
  → buffersink
  → AVFrame
```

多输入 graph 使用标签和 pad 连接，滤镜负责声明输入输出格式、时间基和支持的 media type。

## 2. CLI 与 API

CLI：

```bash
ffmpeg -i input.mp4 -vf "scale=1280:-2,fps=30,format=yuv420p" output.mp4
```

API：

```c
avfilter_graph_alloc();
avfilter_graph_create_filter(&src, buffersrc, "in", ...);
avfilter_graph_parse_ptr(graph, description, &inputs, &outputs, NULL);
avfilter_graph_config(graph, NULL);
av_buffersrc_add_frame(src, frame);
av_buffersink_get_frame(sink, filtered);
```

## 3. 格式协商

格式协商包含像素格式、采样格式、采样率、声道布局、分辨率、帧率和时间基。一个滤镜支持的格式集合和相邻滤镜的交集决定最终 graph 配置。

## 4. Framesync

overlay、amix、concat 等多输入滤镜需要协调不同输入的时间戳和 EOF。framesync 可能等待、重复、丢弃或补齐输入帧。不同 time base 和不规则 PTS 会直接影响结果。

## 5. 源码入口

- `libavfilter/avfilter.c`
- `libavfilter/graphparser.c`
- `libavfilter/formats.c`
- `libavfilter/buffersrc.c`
- `libavfilter/buffersink.c`
- `libavfilter/framesync.c`

## 6. 验证

```bash
ffmpeg -filters
ffmpeg -filter_complex "testsrc2,scale=160:90" -f null -
ffmpeg -i input.mp4 -vf showinfo -f null -
```

源码示例：`decode_filter_video.c`、`decode_filter_audio.c`、`filter_audio.c`。

## 7. 常见问题

- graph 无输出，可能是没有 request sink 或没有 drain。
- 像素格式协商失败，可能是硬件 frame 或 filter 支持集合不交集。
- 多输入不同步，先检查 PTS 和 time base，再看 framesync 选项。

## 8. 总结

FilterGraph 是有状态的数据流图，格式协商、时间基、EOF 和多输入同步都必须显式考虑。
