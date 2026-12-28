---
title: FFmpeg 解码、编码、CodecContext、Packet/Frame 与硬件加速
date: 2026-12-28 12:35:00
tags:
  - FFmpeg
  - 解码
  - 编码
  - AVPacket
  - AVFrame
  - HWAccel
categories:
  - FFmpeg
comments: true
---
本文梳理 FFmpeg 9.1 的 libavcodec 解码、编码、parser、Packet/Frame 和硬件加速边界。

## 1. CodecContext 生命周期

```text
codecpar
  ↓ avcodec_parameters_to_context
AVCodecContext
  ↓ avcodec_open2
send/receive
  ↓ flush
avcodec_free_context
```

`AVCodecContext` 保存 codec、尺寸、像素/采样格式、time_base、线程和硬件配置。它通常不能在多个线程中并发修改。

## 2. Decoder send/receive

```c
avcodec_send_packet(dec_ctx, packet);
while (avcodec_receive_frame(dec_ctx, frame) >= 0) {
    process(frame);
}
```

一次 packet 可能产生多个 frame，也可能暂时没有 frame。输入结束时发送 NULL packet 进入 drain。

## 3. Encoder send/receive

```c
avcodec_send_frame(enc_ctx, frame);
while (avcodec_receive_packet(enc_ctx, packet) >= 0) {
    av_packet_rescale_ts(packet, enc_ctx->time_base, stream->time_base);
    av_interleaved_write_frame(fmt, packet);
}
```

编码器可能因为 lookahead、B 帧或线程暂时没有输出。不能假设一帧输入对应一个 packet。

## 4. Parser 和 bitstream filter

Parser 从压缩数据边界恢复 frame 或 access unit。Bitstream filter 在不完整解码的情况下修改码流，例如 Annex-B/length-prefix、参数集和 codec-specific header。它与 decoder/filter graph 是不同层次。

源码入口：

- `libavcodec/decode.c`
- `libavcodec/encode.c`
- `libavcodec/parser.c`
- `libavcodec/packet.c`
- `libavcodec/bsf/`

## 5. AVFrame 所有权

Frame 通过 `AVBufferRef` 引用计数管理数据。跨线程传递时要使用 `av_frame_ref`、`av_frame_clone` 或明确的所有权转移，不能把栈上或复用中的 frame 指针异步保存。

## 6. 硬件加速

硬件解码通常涉及：

```text
AVHWDeviceContext
  ↓ AVHWFramesContext
AVCodecContext.hw_device_ctx / hw_frames_ctx
  ↓
硬件 AVFrame
  ↓ av_hwframe_transfer_data
软件帧或继续硬件滤镜
```

硬件 frame、软件 frame、零拷贝和颜色格式转换要明确区分。VideoToolbox、VAAPI、NVDEC、QSV、CUDA、Vulkan 等后端的能力和限制不同。

## 7. 验证

```bash
ffmpeg -hwaccels
ffmpeg -decoders
ffmpeg -encoders
ffmpeg -pix_fmts
```

源码示例：`doc/examples/decode_video.c`、`encode_video.c`、`hw_decode.c`、`vaapi_transcode.c`。

## 8. 常见问题

- `EAGAIN` 不是永久失败，表示需要先推进另一侧。
- drain 不完整会丢失 delayed frame/packet。
- 硬件 frame 直接交给只支持软件像素的滤镜会失败。
- `codecpar`、CodecContext 和输出 stream 参数不一致会导致 mux/decoder 问题。

## 9. 总结

libavcodec 的核心是 CodecContext、Packet/Frame、send/receive、parser、bitstream filter 和 hardware frames。所有权、flush 和时间基是集成重点。
