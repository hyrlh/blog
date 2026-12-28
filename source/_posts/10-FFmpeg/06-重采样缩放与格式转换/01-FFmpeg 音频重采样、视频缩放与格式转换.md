---
title: FFmpeg 音频重采样、视频缩放与格式转换
date: 2026-12-28 12:45:00
tags:
  - FFmpeg
  - libswresample
  - libswscale
  - 重采样
  - 缩放
  - 像素格式
categories:
  - FFmpeg
comments: true
---
本文梳理 libswresample、libswscale 和 FFmpeg 格式转换中的 stride、采样率、声道布局、色彩空间与质量边界。

## 1. 音频重采样

重采样可能同时改变：

- sample rate。
- sample format。
- channel layout。
- planar/packed 表示。
- 时间长度和延迟。

`SwrContext` 需要输入和输出参数一致，处理完输入后要 drain 延迟样本。

## 2. 视频缩放

`SwsContext` 负责宽高、像素格式和色彩空间转换。YUV420 的宽高、chroma subsampling、stride 和 alignment 都会影响结果。

```c
sws_scale(sws, src_data, src_linesize, 0, src_h, dst_data, dst_linesize);
```

## 3. Frame 与 filter

简单转换可以直接调用 libswscale/libswresample，复杂处理通常放入 libavfilter graph。API 集成要决定在哪里做格式转换，避免重复转换和额外拷贝。

## 4. 质量与性能

缩放算法、色彩矩阵、range、dither、音频重采样 filter size 和 channel layout 会影响质量、CPU 和延迟。不能只检查输出尺寸。

## 5. 源码与示例

- `libswscale/swscale.c`
- `libswresample/swresample.c`
- `doc/examples/scale_video.c`
- `doc/examples/resample_audio.c`

## 6. 验证

```bash
ffmpeg -i input.mp4 -vf scale=1280:720 -pix_fmt yuv420p output.mp4
ffmpeg -i input.wav -ar 48000 -ac 2 -sample_fmt fltp output.wav
```

## 7. 总结

重采样和缩放是媒体数据模型的一部分，必须同时记录格式、stride、time base、质量参数和性能。
