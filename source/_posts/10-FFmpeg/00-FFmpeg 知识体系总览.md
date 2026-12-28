---
title: FFmpeg 知识体系总览
date: 2026-12-28 12:00:00
tags:
  - FFmpeg
  - 音视频
  - 编解码
  - 知识体系
categories:
  - FFmpeg
comments: true
---
本文把 FFmpeg 作为与 WebRTC、LiveKit、OpenH264、x264、x265、AOM AV1 同级的一级知识域，建立从命令行工具、libav* 库、媒体数据模型到构建、性能和故障排查的完整路线。

**知识域类型**：音视频工具链和媒体框架
**文章定位**：知识域总览母篇
**源码基线**：FFmpeg 9.1，Git tag `n9.1`，peeled commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5`
**官方源码**：`https://git.ffmpeg.org/ffmpeg.git`

## 推荐一级章节

1. FFmpeg 整体架构、代码布局和构建系统
2. `ffmpeg`、`ffprobe`、`ffplay` 与 libav* API
3. Demux、Mux、AVIO 和时间戳模型
4. 解码、编码、CodecContext、Packet/Frame 和硬件加速
5. FilterGraph、音视频滤镜和 libavfilter
6. 音频重采样、视频缩放和 libswresample/libswscale
7. 协议、设备、网络流媒体和实时传输
8. 字幕、元数据、Side Data、容器和媒体数据模型
9. 线程、性能、日志、调试和故障排查
10. 版本演进、API/ABI、跨平台和工程集成

## 核心源码地图

```text
fftools/
  ffmpeg.c       命令行转码和处理流程
  ffprobe.c      媒体信息探测
  ffplay.c       播放器和同步示例

libavutil/       AVFrame、AVPacket、时间基、日志、硬件上下文
libavformat/     demux、mux、AVIO、容器和协议
libavcodec/      encoder、decoder、parser、bitstream filter、HWAccel
libavfilter/     filter graph、格式协商、source/sink、framesync
libswscale/      像素格式和图像缩放
libswresample/   音频格式、采样率和声道布局转换
libavdevice/     摄像头、音频设备和平台设备
configure        外部库、平台和功能检测
tests/fate/      回归测试、参考输出和 FATE
```

## 版本与兼容性维度

每篇 FFmpeg 文章记录：

- release、Git tag 和 peeled commit。
- 各 libav* 的 major/minor/micro 版本。
- `configure` 选项、外部依赖和 license flags。
- 编译器、操作系统、CPU/SIMD 和硬件加速后端。
- 容器、codec、protocol、device 和封装兼容矩阵。
- CLI 选项、API/ABI 变化、弃用和移除。
- 示例命令、输入样本、验证结果和未验证范围。

FFmpeg 的开发主线、release branch 和发行包可能存在差异。文章会把 release 行为、Git master 行为和本机发行包实测分开记录。

## 已发布专题

- [FFmpeg 整体架构、代码布局与构建系统](./01-架构与构建/01-FFmpeg%20整体架构、代码布局与构建系统/)
- [FFmpeg ffmpeg、ffprobe、ffplay 与 libav* API](./02-CLI与libavAPI/01-FFmpeg%20ffmpeg、ffprobe、ffplay%20与%20libav%20API/)

## 后续拆分方向

- CLI stream selection、mapping、filtergraph 和 progress
- libavformat demux/mux、format probing、AVIO 和时间戳
- libavcodec send/receive、parser、Packet/Frame 和 HWAccel
- libavfilter graph、格式协商、framesync 和 buffer source/sink
- AVPacket/AVFrame、PTS/DTS、time_base、音视频同步
- RTP/RTSP/RTMP/SRT/HTTP、设备和实时传输
- bitstream filters、stream copy、质量和性能
- API/ABI、pkg-config、外部库、license 和跨平台集成
- FATE、trace/debug、抓包、互操作和版本排错
- [FFmpeg Demux、Mux、AVIO 与时间戳模型](./03-Demux-Mux-AVIO与时间戳/01-FFmpeg%20Demux、Mux、AVIO%20与时间戳模型/)
- [FFmpeg 解码、编码、CodecContext、Packet/Frame 与硬件加速](./04-解码编码与硬件加速/01-FFmpeg%20解码、编码、CodecContext、Packet-Frame%20与硬件加速/)
- [FFmpeg FilterGraph、格式协商与音视频滤镜](./05-FilterGraph与滤镜/01-FFmpeg%20FilterGraph、格式协商与音视频滤镜/)
- [FFmpeg 音频重采样、视频缩放与格式转换](./06-重采样缩放与格式转换/01-FFmpeg%20音频重采样、视频缩放与格式转换/)
- [FFmpeg 协议、设备、网络流媒体与实时传输](./07-协议设备与实时传输/01-FFmpeg%20协议、设备、网络流媒体与实时传输/)
- [FFmpeg 字幕、元数据、Side Data、容器与媒体数据模型](./08-字幕元数据与容器/01-FFmpeg%20字幕、元数据、Side%20Data、容器与媒体数据模型/)
- [FFmpeg 线程、性能、日志、调试与故障排查](./09-性能调试与故障排查/01-FFmpeg%20线程、性能、日志、调试与故障排查/)
- [FFmpeg 版本演进、API/ABI、跨平台与工程集成](./10-版本ABI与工程集成/01-FFmpeg%20版本演进、API-ABI、跨平台与工程集成/)
