# FFmpeg 知识系列

## 目标

将 FFmpeg 作为与 WebRTC、LiveKit、OpenH264、x264、x265、AOM AV1 同级的一级知识域，按 AGENTS.md 的母篇、专题篇、实践篇和排错篇节奏持续输出。

## 基线

- 官方 Git：`https://git.ffmpeg.org/ffmpeg.git`
- Release：FFmpeg 9.1
- Tag：`n9.1`
- Peeled commit：`74e4393595cf2b5857f0da925c4e0dd74ea306e5`
- 源码目录：`.research/ffmpeg-9.1`
- 源码包 SHA-256：`1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433`

## 推荐章节

1. 架构、代码布局和构建系统
2. CLI 工具和 libav* API
3. Demux、Mux、AVIO 和时间戳
4. 解码、编码、Packet/Frame 和硬件加速
5. FilterGraph 和 libavfilter
6. 音频重采样、视频缩放和媒体数据模型
7. 协议、设备、网络流和实时传输
8. 字幕、元数据、Side Data 和容器
9. 性能、线程、调试和故障排查
10. 版本演进、API/ABI、跨平台和工程集成

## 已完成

- [x] 登记 FFmpeg 9.1 官方源码基线
- [x] 完成 macOS AArch64 最小 shared-library 构建
- [x] 创建 FFmpeg 知识体系总览
- [x] 创建整体架构、代码布局与构建系统首篇
- [x] 创建 `ffmpeg`、`ffprobe`、`ffplay` 与 libav* API 第二章
- [x] 创建 Demux/Mux、Codec、FilterGraph、重采样、协议、容器、性能和集成的第 3-10 章

## 构建验证

已执行：

```bash
cd .research/ffmpeg-9.1
./configure --disable-programs --disable-doc --disable-autodetect --disable-network --enable-shared --disable-static
make -j2
```

命令成功生成 libavutil、libavcodec、libavformat、libavfilter、libavdevice、libswresample 和 libswscale 动态库。未完成 FATE 全量测试、硬件加速矩阵、网络协议回环和 GPG 签名验证。

## 第 3-10 章交付

已完成剩余八个一级章节文章，覆盖 demux/mux/AVIO、编解码与硬件加速、FilterGraph、重采样与缩放、协议设备与实时传输、字幕/metadata/side data/容器、性能调试排错、版本 ABI 和工程集成。
