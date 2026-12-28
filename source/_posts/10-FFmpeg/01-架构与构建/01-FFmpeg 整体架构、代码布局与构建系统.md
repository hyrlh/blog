---
title: FFmpeg 整体架构、代码布局与构建系统
date: 2026-12-28 12:05:00
tags:
  - FFmpeg
  - 架构
  - 构建
  - libavcodec
  - libavformat
  - 源码分析
categories:
  - FFmpeg
comments: true
---
本文以 FFmpeg 9.1、Git tag `n9.1`、peeled commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5` 为基线，建立 `fftools`、libav*、configure、外部依赖和 FATE 测试之间的架构关系。

## 1. 文章定位

### 学习目标

读完后应能回答：

- `ffmpeg`、`ffprobe`、`ffplay` 与 libav* 库如何分工。
- `AVFormatContext`、`AVCodecContext`、`AVPacket`、`AVFrame` 在处理链路中的位置。
- `configure` 如何决定 codec、format、protocol、device、外部库和硬件后端。
- FFmpeg 源码目录、构建产物、pkg-config 和 FATE 测试如何连接。
- 为什么同一个命令在不同发行包中可能支持不同功能。

### 覆盖边界

本文关注架构和构建入口。demux/mux 细节、codec send/receive、filter graph、时间戳和硬件加速会拆成后续专题。本文不把单一本机发行包的编译选项当作所有 FFmpeg 构建的默认行为。

## 2. 从命令到媒体数据流

```text
ffmpeg CLI
  ↓ 参数解析、stream selection、graph 配置
Input AVFormatContext
  ↓ demux
AVPacket
  ↓ parser / decoder
AVFrame
  ↓ filter graph / swscale / swresample
AVFrame
  ↓ encoder 或 stream copy
AVPacket
  ↓ muxer / protocol / AVIO
输出文件或网络
```

`ffprobe` 主要读取并展示 format、stream、packet、frame 和 side data。`ffplay` 把 demux、decode、filter、时钟和渲染组合成可运行播放器。三者共享 libav*，但应用层状态机不同。

## 3. libav* 的职责边界

| 组件 | 主要职责 |
|---|---|
| `libavutil` | 基础类型、日志、时间基、字典、内存、硬件上下文 |
| `libavformat` | 容器 demux/mux、AVIO、协议和 format probing |
| `libavcodec` | 编解码器、parser、Packet/Frame、bitstream filter、HWAccel |
| `libavfilter` | filter graph、格式协商、source/sink、framesync |
| `libswscale` | 图像缩放、像素格式和色彩空间转换 |
| `libswresample` | 音频采样率、格式、声道布局转换 |
| `libavdevice` | 摄像头、声卡和平台设备输入输出 |

这些库相互依赖，但不等于每个应用必须使用全部组件。stream copy 可以绕过解码/编码，纯分析工具可能只使用 libavformat 和 libavcodec 的探测能力。

## 4. 关键对象的生命周期

### 4.1 `AVFormatContext`

输入端负责打开 URL、探测 format、读取 stream metadata 和 demux packet。输出端负责选择 muxer、创建 stream、写 header、写 packet、写 trailer。

### 4.2 `AVCodecContext`

编码或解码上下文保存 codec、像素/音频格式、时间基、线程、硬件配置和私有参数。旧版本中部分字段和 API 已经弃用，集成代码必须按基线版本检查。

### 4.3 `AVPacket`

Packet 通常承载压缩码流、stream index、PTS/DTS、duration、flags 和 side data。demux 得到的 packet 与 encoder 产生的 packet 可能来自不同所有权和 buffer 生命周期。

### 4.4 `AVFrame`

Frame 保存解码或滤镜阶段的音视频数据、格式、宽高/采样率、PTS、颜色/HDR metadata、硬件 frame context 和 side data。引用计数和 buffer ownership 是多线程集成的关键。

## 5. `configure` 是功能边界的来源

FFmpeg 的 `configure` 会检测：

- 编译器、汇编器和 CPU features。
- 操作系统和平台 API。
- 外部库，例如 x264、x265、AOM、OpenH264、dav1d、SDL、openssl 等。
- 是否启用 GPL、nonfree 或其他 license 相关功能。
- hardware acceleration 后端。
- shared/static、debug、optimizations 和安装路径。

因此，`ffmpeg -codecs`、`-formats`、`-filters`、`-protocols` 和 `-devices` 的输出是当前构建能力的实测结果，不是所有发行包共同拥有的集合。

## 6. 构建产物和安装接口

典型构建会产生：

```text
ffmpeg / ffprobe / ffplay
libavutil
libavformat
libavcodec
libavfilter
libswscale
libswresample
libavdevice
pkg-config files
headers and version files
```

应用集成通常通过：

- pkg-config。
- CMake 查找模块。
- 明确的 include/lib 路径。
- shared library 的运行时搜索路径。
- 静态链接时的依赖库顺序和 license 约束。

头文件版本、链接库版本和运行时加载到的动态库必须一致。只更新 headers 或只替换某一个 libav* 可能造成 ABI 不匹配。

## 7. FATE 和测试层次

FFmpeg 测试大致分为：

- 单元/组件测试。
- codec、format、filter 的样本回归。
- `tests/ref` 参考输出。
- FATE 远程测试和平台矩阵。
- CLI 端到端命令测试。
- 外部播放器、硬件解码器和网络互操作测试。

编码器和解码器改动不能只跑一次 CLI。应该至少覆盖对应 FATE 样本、封装回环和目标平台构建。

## 8. 最小验证清单

```bash
ffmpeg -version
ffmpeg -buildconf
ffmpeg -formats
ffmpeg -codecs
ffmpeg -filters
ffmpeg -protocols
ffmpeg -devices
ffprobe -show_streams -show_format -of json input.mp4
```

源码构建后还应记录：

```bash
./configure --help
make -j2
make fate
pkg-config --modversion libavcodec
nm -gU lib/libavcodec.*  # macOS 示例
pkg-config --cflags --libs libavformat libavcodec libavutil
```

具体命令会受操作系统、构建系统和外部依赖影响。未安装的工具不能写成已通过。

## 9. 常见问题

### 为什么 `ffmpeg` 有某 codec，但应用链接不到？

CLI 可能加载了发行包中的完整功能，而应用链接的是另一套 headers/libav*，或者只安装了运行时库没有开发包。先检查 `ffmpeg -version`、pkg-config 和动态库路径。

### 为什么同一命令在两台机器输出不同？

检查 release/commit、configure flags、外部库版本、CPU/SIMD、硬件后端、线程和输入文件。FFmpeg 命令文本本身不足以描述全部运行环境。

### 为什么 stream copy 结果仍然有时间戳问题？

stream copy 绕过解码/编码，但 demux、timestamp rewrite、muxer 约束和协议时间基仍会影响输出。

## 10. 版本与验证范围

本文基于 FFmpeg 9.1 的官方 release/tag 证据，源码研究目录为 `.research/ffmpeg-9.1`，源码包 SHA-256 为 `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`。已在 macOS AArch64、Apple Clang 21.0.0、GNU Make 3.81 上运行 `./configure --disable-programs --disable-doc --disable-autodetect --disable-network --enable-shared --disable-static && make -j2`，生成 libav* shared libraries 并成功退出。当前未运行 FATE 全量测试、硬件加速矩阵和网络协议回环，GPG 签名也尚未验证。

## 11. 总结

1. FFmpeg 是命令行工具、libav* 库、外部依赖和测试体系的组合。
2. AVFormatContext、AVCodecContext、AVPacket 和 AVFrame 贯穿媒体处理链路。
3. `configure` 决定当前构建真正支持的 codec、format、protocol、device 和硬件后端。
4. 运行时版本、开发 headers、pkg-config 和动态库必须保持一致。
5. FFmpeg 的深入学习要沿着 demux、codec、filter、时间戳、协议、性能和 FATE 测试继续拆分。
