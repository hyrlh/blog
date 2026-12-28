---
title: FFmpeg 字幕、元数据、Side Data、容器与媒体数据模型
date: 2026-12-28 12:55:00
tags:
  - FFmpeg
  - 字幕
  - Metadata
  - Side Data
  - 容器
  - AVPacket
  - AVFrame
categories:
  - FFmpeg
comments: true
---
本文梳理 FFmpeg 中字幕、metadata、AVPacket/AVFrame side data、容器 extradata 和媒体数据模型。

## 1. Metadata

Metadata 可以存在 format、stream、chapter、packet 或 frame 相关层次。不同 muxer 是否保留 metadata 取决于映射和容器能力。

## 2. Subtitle

字幕可能是独立 stream、容器内文本/图形字幕或经过 filter 渲染到视频。字幕 stream copy 与烧录字幕的链路完全不同。

## 3. Side Data

Side data 用于携带 HDR、display matrix、stereo3d、skip samples、replaygain、encryption、palette 等附加信息。它不是普通 payload，可能在 demux、decode、filter、encode 或 mux 阶段被读取或丢弃。

## 4. Extradata

Codec extradata 常保存 SPS/PPS、AudioSpecificConfig 或其他初始化信息。容器、codec 和 RTP packetizer 对 extradata 的位置要求不同。

## 5. 验证

```bash
ffprobe -v error -show_entries format_tags:stream_tags:stream_side_data -of json input.mp4
ffmpeg -i input.mp4 -map 0 -c copy -map_metadata 0 output.mkv
```

源码和 API 侧重点：`AVDictionary`、`AVPacketSideData`、`AVFrameSideData`、`AVCodecParameters.extradata`。

## 6. 常见问题

- 转码后 HDR metadata 丢失，可能是 filter/encoder/muxer 不保留 side data。
- 字幕存在但播放器不显示，检查 stream mapping 和容器字幕支持。
- extradata 为空，可能是调用时机、codec parser 或封装器行为不同。

## 7. 总结

字幕、metadata、side data 和 extradata 都是媒体语义的一部分，不能只检查 packet payload。
