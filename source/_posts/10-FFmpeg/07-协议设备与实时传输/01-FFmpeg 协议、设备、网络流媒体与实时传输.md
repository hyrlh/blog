---
title: FFmpeg 协议、设备、网络流媒体与实时传输
date: 2026-12-28 12:50:00
tags:
  - FFmpeg
  - RTP
  - RTSP
  - RTMP
  - SRT
  - 设备
  - 实时传输
categories:
  - FFmpeg
comments: true
---
本文梳理 FFmpeg protocols、devices、网络输入输出、缓冲、超时、实时传输和抓包边界。

## 1. Protocol 与 Format

Protocol 负责字节流传输，format 负责容器/媒体组织。RTSP 可能使用 RTP/UDP 或 TCP interleaving，HTTP 是访问路径，不等于媒体容器。

## 2. 常见路径

```text
文件/HTTP/SRT/RTMP/RTSP
  → AVIO/protocol
  → libavformat demux
  → Packet
  → decode/filter/encode
  → mux
  → protocol output
```

## 3. Devices

`libavdevice` 连接摄像头、麦克风、屏幕和平台设备。设备输入的 format、buffer、timestamp、permission 和平台 API 与普通文件不同。

## 4. 实时选项

需要结合：

- `timeout`、`rw_timeout`。
- `reconnect`。
- `rtbufsize`。
- `fflags=nobuffer`。
- `probesize`、`analyzeduration`。
- muxer flush 和 pacing。

降低缓冲可以减少延迟，也会降低抗抖动能力。

## 5. 源码入口

- `libavformat/protocols.c`
- `libavformat/rtsp.c`
- `libavformat/rtpdec.c`
- `libavdevice/avdevice.c`
- `libavformat/network.c`

## 6. 验证

```bash
ffmpeg -protocols
ffmpeg -devices
ffmpeg -loglevel trace -i input_url -f null -
ffmpeg -report -i input_url -f null -
```

网络协议回环要记录 URL、协议、封装、codec、超时、buffer、RTT、丢包和重连。

## 7. 常见问题

- 首帧慢，可能是 probing/analyzeduration 太大。
- 低延迟但频繁卡顿，可能是 buffer 过小或网络抖动。
- RTSP 有 RTP 包但没有 frame，检查 SDP、payload type、clock rate 和 depacketizer。
- 设备时间戳与系统时钟不同，需建立统一时间基。

## 8. 总结

协议、设备、format 和实时缓冲是不同层次，故障排查要分开验证。
