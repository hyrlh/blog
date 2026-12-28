---
title: FFmpeg ffmpeg、ffprobe、ffplay 与 libav* API
date: 2026-12-28 12:15:00
tags:
  - FFmpeg
  - ffmpeg
  - ffprobe
  - ffplay
  - libavcodec
  - libavformat
  - API
categories:
  - FFmpeg
comments: true
---
本文是 FFmpeg 推荐章节的第 2 章，分析 `ffmpeg`、`ffprobe`、`ffplay` 三个工具和 libav* API 的职责边界、命令模型、媒体数据流以及最小验证方法。

源码基线为 FFmpeg 9.1，官方 Git tag `n9.1`，peeled commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5`，本地源码目录为 `.research/ffmpeg-9.1`。

## 1. 文章定位

### 学习目标

读完后应能解释：

- `ffmpeg`、`ffprobe`、`ffplay` 分别解决什么问题。
- `-map`、stream selection、filtergraph、codec options 和输出格式如何组合。
- `AVFormatContext`、`AVCodecContext`、`AVPacket`、`AVFrame` 如何连接。
- `avcodec_send_packet`/`receive_frame` 为什么是异步风格。
- `ffprobe` 的 JSON 输出如何作为自动化诊断输入。
- CLI 验证结果如何迁移到 C/C++ API 集成。

### 覆盖边界

本文聚焦工具使用模型和 API 主线。Demux/Mux 的内部实现、时间戳、filter graph、硬件加速和网络协议继续拆为后续章节。CLI 在本机 Homebrew FFmpeg 7.1.1 上验证，源码文章基线仍是 FFmpeg 9.1，二者的版本差异会单独标注。

## 2. 三个工具的职责

| 工具 | 主要用途 | 典型输出 |
| --- | --- | --- |
| `ffmpeg` | 转码、封装、解封装、滤镜、流复制和推流 | 文件、管道、网络流 |
| `ffprobe` | 探测 format、stream、packet、frame、side data 和 metadata | 文本、JSON、XML、CSV |
| `ffplay` | 播放媒体，观察解码、时钟、同步和滤镜效果 | 音视频渲染 |

三者共享 libav* 库，但应用层状态机不同。`ffprobe` 不应该被当成播放器，`ffplay` 也不是生产级播放器框架，`ffmpeg` 命令的成功不代表输出一定满足目标播放器的全部约束。

## 3. `ffmpeg` 命令模型

一个命令通常由以下部分组成：

```text
全局选项
  → 输入选项 -i input
  → 输入流选择和解码器选项
  → filter_complex / filtergraph
  → 输出流映射 -map
  → 编码器、码率、时间戳和封装选项
  → output URL
```

例如：

```bash
ffmpeg -i input.mp4 \
  -map 0:v:0 -map 0:a:0 \
  -vf scale=1280:-2 \
  -c:v libx264 -preset medium -crf 23 \
  -c:a aac -b:a 128k \
  output.mp4
```

### 3.1 Stream selection 和 `-map`

没有显式 `-map` 时，FFmpeg 会根据输出格式和默认选择规则挑选流。复杂输入、多个音轨、字幕、多路视频或多输出场景中，建议显式使用：

```bash
-map 0:v:0
-map 0:a:0
-map 0:s:0?
```

`?` 可以让可选流不存在时不直接失败。`-map` 只选择流，不能替代 filter graph 中的输入标签和输出标签。

### 3.2 Stream copy 与转码

```bash
# 不解码、不编码，直接重封装
ffmpeg -i input.mkv -map 0 -c copy output.mp4

# 视频经过滤镜，必须解码和重新编码
ffmpeg -i input.mp4 -vf scale=640:-2 -c:v libx264 output.mp4
```

stream copy 仍可能涉及 demux、timestamp rewrite、bitstream filter、muxer 约束和容器兼容性。看到 `-c copy` 不能推断完全没有媒体处理。

### 3.3 `-filter_complex`

多个输入、多个输出或音视频组合时使用标签连接 graph：

```bash
ffmpeg -i video.mp4 -i logo.png \
  -filter_complex "[0:v][1:v]overlay=10:10[v]" \
  -map "[v]" -map 0:a? \
  -c:v libx264 -c:a copy output.mp4
```

filter 输出要通过 `-map` 显式连接到输出流。未连接的 pad、格式协商失败或时间基不一致会导致命令失败或产生意外结果。

## 4. `ffprobe` 作为诊断入口

### 4.1 容器和流信息

```bash
ffprobe -v error \
  -show_format -show_streams \
  -of json input.mp4
```

重点字段包括：

- format name、duration、bit rate。
- stream index、codec name、codec tag。
- width、height、pix_fmt、sample_rate、channels。
- time_base、start_time、duration、r_frame_rate、avg_frame_rate。
- disposition、metadata、side data。

### 4.2 Frame 和 packet 级诊断

```bash
ffprobe -v error \
  -select_streams v:0 \
  -show_frames -show_entries frame=best_effort_timestamp_time,pict_type,key_frame,pkt_size \
  -of json input.mp4
```

Frame 级输出适合排查关键帧间隔、PTS、帧类型、duration 和码率峰值。Packet 级输出更接近 demux 和压缩码流边界，适合排查 DTS/PTS、丢包后的 packet 序列和封装异常。

### 4.3 自动化使用

生产脚本应固定：

```text
-v error
-show_entries
-of json
```

不要直接解析默认人类可读文本。JSON schema 仍会随版本和 show_entries 配置变化，自动化需要记录 FFmpeg 版本并对缺失字段容错。

## 5. `ffplay` 与同步观察

`ffplay` 将 demux、decode、filter、audio/video clock 和渲染组合起来。它适合快速验证：

- 文件是否可以解码。
- 音视频是否明显不同步。
- filter graph 是否生效。
- 网络流是否有首帧或缓冲问题。

常用诊断选项：

```bash
ffplay -loglevel info input.mp4
ffplay -vf "scale=640:-2" input.mp4
ffplay -stats input.mp4
```

`ffplay` 的播放结果受本机设备、音频输出、窗口刷新、硬件解码和同步策略影响，不能替代目标浏览器、硬件播放器或 WebRTC 接收端验证。

## 6. 从 CLI 迁移到 libav* API

### 6.1 输入打开和 demux

```c
AVFormatContext *fmt_ctx = NULL;
int ret = avformat_open_input(&fmt_ctx, filename, NULL, NULL);
if (ret < 0) {
    // 处理错误
}

ret = avformat_find_stream_info(fmt_ctx, NULL);
```

对应源码入口和示例：

- `libavformat/demux.c`
- `libavformat/format.c`
- `libavformat/utils.c`
- `doc/examples/demux_decode.c`
- `doc/examples/remux.c`

### 6.2 Codec 查找和打开

应用通常先根据 stream 的 `codecpar` 找 decoder，再分配 `AVCodecContext` 并复制参数：

```c
const AVCodec *decoder = avcodec_find_decoder(codecpar->codec_id);
AVCodecContext *dec_ctx = avcodec_alloc_context3(decoder);
avcodec_parameters_to_context(dec_ctx, codecpar);
avcodec_open2(dec_ctx, decoder, NULL);
```

编码器路径则相反，需要配置像素格式、采样格式、time_base、width/height、bitrate、GOP 和线程等参数。

### 6.3 send/receive 解码循环

```c
while (av_read_frame(fmt_ctx, packet) >= 0) {
    if (packet->stream_index != video_stream_index) {
        av_packet_unref(packet);
        continue;
    }

    avcodec_send_packet(dec_ctx, packet);
    av_packet_unref(packet);

    while (avcodec_receive_frame(dec_ctx, frame) >= 0) {
        // 处理一个或多个解码帧
    }
}

avcodec_send_packet(dec_ctx, NULL); // flush
while (avcodec_receive_frame(dec_ctx, frame) >= 0) {
    // drain delayed frames
}
```

`send` 和 `receive` 是生产者/消费者接口。一次 send 可能产生零个、一个或多个 frame，`EAGAIN` 表示当前阶段需要先从另一侧继续推进，`EOF` 表示 drain 完成。不能把一次 packet 调用等同于一次 frame 输出。

## 7. 编码、滤镜和输出 API 的组合

完整转码通常包含：

```text
avformat_open_input
  → av_read_frame
  → avcodec_send_packet / receive_frame
  → av_buffersrc_add_frame
  → avfilter_graph_request_oldest
  → avcodec_send_frame / receive_packet
  → av_interleaved_write_frame
  → av_write_trailer
```

对应官方示例：

- `doc/examples/transcode.c`
- `doc/examples/transcode_aac.c`
- `doc/examples/decode_filter_video.c`
- `doc/examples/filter_audio.c`
- `doc/examples/mux.c`

每个阶段都有自己的所有权和时间基。Frame 进入 filter graph 后，PTS 必须和 graph time base 一致。Encoder 输出 packet 后，需要转换到输出 stream time base 再交给 muxer。

## 8. CLI 选项、API 版本和构建差异

### 8.1 本机验证环境

本机 Homebrew FFmpeg 为 7.1.1，使用 Apple Clang 16.0.0，启用了 x264、x265、AOM、dav1d、SRT、VideoToolbox 等外部库。FFmpeg 9.1 源码文章使用独立 release 基线，不能把本机 CLI 输出直接当作 9.1 的 API/ABI 结论。

### 8.2 API/ABI 检查

应用集成应记录：

```bash
ffmpeg -version
ffmpeg -buildconf
pkg-config --modversion libavcodec
pkg-config --cflags --libs libavformat libavcodec libavutil
```

同时检查头文件、动态库、pkg-config 文件和运行时加载路径是否来自同一安装前缀。

## 9. 最小实验记录

本机已完成：

```bash
ffmpeg -f lavfi -i testsrc2=size=320x180:rate=10 \
  -f lavfi -i sine=frequency=1000:sample_rate=48000 -t 1 \
  -c:v libx264 -c:a aac -pix_fmt yuv420p sample.mp4

ffprobe -v error -show_streams -show_format -of json sample.mp4
ffmpeg -i sample.mp4 -vf scale=160:90 -f null -
```

观察结果：生成 1 秒视频和音频，`ffprobe` 输出 format/stream JSON，scale filter 命令成功处理 10 帧视频。该实验验证的是本机 FFmpeg 7.1.1 CLI 行为，不能替代 FFmpeg 9.1 源码构建验证。

## 10. 常见问题

### 为什么 `ffprobe` 有 stream，但 `ffmpeg` 默认没有输出它？

默认 stream selection 可能跳过字幕、附加数据或不适合目标 muxer 的流。使用 `-map` 显式选择，并检查输出容器是否支持。

### 为什么 `avcodec_receive_frame` 一直没有输出？

可能还在缓冲、packet 属于其他 stream、发送 packet 失败、codec 参数不完整或需要 flush。检查返回值，区分 `EAGAIN`、`EOF` 和实际错误。

### 为什么 CLI 命令成功，API 程序失败？

CLI 可能自动完成 stream selection、格式转换、时间基处理、filter graph 和外部库初始化。API 程序必须显式实现这些步骤。

## 11. 版本与验证范围

本文使用 FFmpeg 9.1 源码路径和文档示例做静态分析，使用本机 Homebrew FFmpeg 7.1.1 做 CLI 烟测。已验证 CLI、ffprobe、filter、send/receive API 代码路径和官方 examples 入口，未在本文完成 FFmpeg 9.1 全量 FATE、硬件编解码和跨平台 API 编译矩阵。

## 12. 总结

1. `ffmpeg` 负责媒体处理，`ffprobe` 负责结构化探测，`ffplay` 负责快速播放和同步观察。
2. CLI 的 stream selection、filtergraph、codec options 和封装选项必须转化为清晰的 API 状态机。
3. `AVFormatContext`、`AVCodecContext`、`AVPacket` 和 `AVFrame` 构成 libav* 主数据链路。
4. send/receive 接口允许一进多出和延迟输出，flush 是完整生命周期的一部分。
5. CLI 验证应与源码版本、构建配置、pkg-config 和目标平台一起记录。
