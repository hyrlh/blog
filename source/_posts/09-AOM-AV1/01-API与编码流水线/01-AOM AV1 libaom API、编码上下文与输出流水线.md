---
title: AOM AV1 libaom API、编码上下文与输出流水线
date: 2026-12-28 00:45:00
tags:
  - AOM AV1
  - AV1
  - libaom
  - 编码器
  - OBU
  - 源码分析
categories:
  - AOM-AV1
comments: true
---
本文从 libaom 的公共 C API 和 AV1 encoder interface 出发，分析配置、初始化、输入图像、编码输出、flush、ABI 检查、高位深、控制参数和 OBU/封装边界。源码来自官方发布源码包 `libaom-3.15.1`，因为当前环境无法连接官方 Git 服务，本文不把本地导入提交当作上游 Git commit。

本地源码研究快照：

- 上游版本：`libaom-3.15.1`
- 源码目录：`.research/aom-3.15.1`
- 本地导入提交：`05614d87288d534e54d0f1fc918d3d6e094d6411`
- 主要文件：`aom/src/aom_encoder.c`、`aom/aom_encoder.h`、`av1/av1_cx_iface.c`、`examples/simple_encoder.c`

## 1. 文章定位

本文适合需要集成 libaom、理解 `aom_codec_encode` 返回模型或排查 AV1 编码输出的人。AV1 的分区搜索、帧内帧间预测、熵编码、CDEF、Loop Restoration、Film Grain 和 SIMD 会继续拆成专题。本文重点是高层 API 到 AV1 编码器内部接口的边界。

## 2. libaom 的高层对象

```text
aom_codec_iface_t
    ↓ 选择 AV1 encoder interface
aom_codec_enc_cfg_t
    ↓ 配置分辨率、timebase、bitrate、usage
aom_codec_ctx_t
    ↓ 持有 iface、priv、错误状态
aom_codec_alg_priv_t
    ↓ AV1 encoder 私有上下文
CX packet iterator
    ↓
aom_codec_cx_pkt_t
```

应用侧使用 `aom_codec_ctx_t`，不直接访问 encoder 私有结构。`aom_codec_iface_t` 描述编码器能力、ABI 版本、初始化函数和 encode/get-cx-data 回调。

## 3. 最小编码生命周期

```c
aom_codec_ctx_t ctx;
aom_codec_enc_cfg_t cfg;
aom_codec_iface_t* iface = aom_codec_av1_cx();

aom_codec_enc_config_default(iface, &cfg, 0);
cfg.g_w = width;
cfg.g_h = height;
cfg.g_timebase.num = 1;
cfg.g_timebase.den = 30;
cfg.rc_target_bitrate = 200;

aom_codec_enc_init(&ctx, iface, &cfg, 0);

aom_codec_encode(&ctx, &image, pts, duration, flags);

for (aom_codec_iter_t iter = NULL;;) {
    const aom_codec_cx_pkt_t* pkt = aom_codec_get_cx_data(&ctx, &iter);
    if (!pkt) break;
    // 处理 AOM_CODEC_CX_FRAME_PKT 等输出
}

// 输入结束时反复 encode(ctx, NULL, ...)，直到 get_cx_data 无输出

aom_codec_destroy(&ctx);
```

官方 `examples/simple_encoder.c` 也采用这一模式。`aom_codec_encode` 接收一帧，`aom_codec_get_cx_data` 通过 iterator 取出当前编码调用产生的所有 packet。

## 4. 配置默认值和 usage

`aom_codec_enc_config_default` 遍历 interface 提供的配置数组，根据 `usage` 选择默认配置。usage 可以代表离线质量、实时编码或其他算法预设，具体支持取决于构建和 codec interface。

默认配置并不意味着可以直接编码任意输入。应用通常还要设置：

- `g_w`、`g_h`。
- `g_timebase`。
- `rc_target_bitrate`。
- `g_error_resilient`。
- `g_threads`、帧级和 tile 级参数。
- 码率控制、keyframe、两遍编码或 SVC 配置。

配置对象是值结构。初始化后，编码器会复制或引用其中的参数，应用不能在未定义边界下同时从多个线程修改它。

## 5. ABI 与能力检查

`aom_codec_enc_init_ver` 在 `aom/src/aom_encoder.c` 中检查：

1. 传入 ABI 版本是否等于当前 `AOM_ENCODER_ABI_VERSION`，或代码明确兼容的历史版本。
2. `ctx`、`iface`、`cfg` 是否为空。
3. interface 是否具备 encoder capability。
4. PSNR、高位深等 flags 是否被 interface 支持。
5. `cfg->g_bit_depth > 8` 时是否同时传入 `AOM_CODEC_USE_HIGHBITDEPTH`。

初始化失败会把错误状态写入上下文，并在必要时销毁私有上下文。应用可以调用：

```c
const char* detail = aom_codec_error_detail(&ctx);
```

获取更具体的失败信息。ABI 不匹配通常应该重新编译应用和 libaom，而不是继续调用后续 API。

## 6. 高位深边界

高位深是配置和图像格式的双重约束：

- encoder config 的 `g_bit_depth` 必须正确。
- 初始化 flags 必须包含 `AOM_CODEC_USE_HIGHBITDEPTH`。
- 输入 `aom_image_t` 的 format 必须带 `AOM_IMG_FMT_HIGHBITDEPTH`。
- 目标平台和构建必须包含相应 high-bit-depth capability。

`aom_codec_encode` 会检查图像 high bit-depth 标志与 context 初始化 flags 是否一致。只修改配置、不修改 image format，或者反过来，都会返回 invalid parameter。

## 7. `aom_codec_encode` 的输入和 flush

高层 API 对 `img` 和 `duration` 做基本校验：

- `ctx` 不能为空。
- 非空图像需要非零 duration。
- duration 不能超出平台支持范围。
- 编码器已经初始化并具备 encoder capability。

之后调用 interface 的 `enc.encode` 回调。对 AV1 来说，这个回调在 `av1/av1_cx_iface.c` 的 `encoder_encode` 中实现，并负责把公共 `aom_image_t` 转成 AV1 内部帧输入。

当 `img == NULL` 时表示 flush。编码器可能仍有 lookahead、参考帧或多线程任务，应用必须持续调用并读取输出，直到 `aom_codec_get_cx_data` 不再返回 packet。

## 8. 输出 iterator 和 packet 类型

`aom_codec_get_cx_data` 通过 `aom_codec_iter_t` 逐个返回 packet。常见 packet 类型包括：

- `AOM_CODEC_CX_FRAME_PKT`：编码帧数据。
- `AOM_CODEC_STATS_PKT`：两遍编码统计。
- `AOM_CODEC_FPMB_STATS_PKT`：帧级宏块统计，取决于配置。
- 其他由 interface 支持的控制或统计输出。

`AOM_CODEC_CX_FRAME_PKT` 通常包含：

- 压缩数据指针和长度。
- PTS。
- duration。
- frame flags，例如 keyframe。
- 可能的 temporal/spatial layer 信息。

应用应根据 `pkt->kind` 分派，而不能把每个 packet 都当作一帧码流。

### 8.1 输出缓冲区

`aom_codec_get_cx_data` 支持应用提供的 destination buffer。若 codec 输出不在目标缓冲区且大小足够，高层封装会复制数据，并在 packet 中返回修改后的指针。这样可以减少应用层再次复制，但必须遵守 destination buffer 的生命周期和剩余容量。

## 9. AV1 interface 到内部 encoder

`av1/av1_cx_iface.c` 的 interface 定义把公共回调绑定到：

```text
encoder_encode
encoder_get_cxdata
encoder_set_config
encoder_destroy
```

`encoder_encode` 负责：

1. 检查和转换公共配置。
2. 处理帧尺寸、时间戳、duration 和 flags。
3. 处理强制关键帧、错误恢复和 SVC 配置。
4. 把图像送入 AV1 编码流水线。
5. 产生压缩 packet 或统计 packet。

`encoder_get_cxdata` 再从 encoder 的 packet 队列中按 iterator 返回数据。这个设计把“提交编码任务”和“拉取编码输出”分成两个 API 阶段，允许内部编码延迟和一次调用产生多个输出。

## 10. Keyframe 与错误恢复

官方示例通过 `AOM_EFLAG_FORCE_KF` 强制关键帧，同时说明编码器仍可能根据场景切换自动生成其他关键帧。关键帧策略还可能受：

- `kf_min_dist`、`kf_max_dist`。
- 场景切换检测。
- realtime usage。
- SVC layer。
- error resilient 配置。

影响。

`g_error_resilient` 不是网络丢包恢复的完整实现。它调整码流和参考关系，使解码器在部分丢帧时更容易继续工作，但仍需要 RTP/QUIC/封装层正确传输 OBU 和时间戳。

## 11. OBU、IVF 和封装边界

libaom 输出的是编码数据 packet，不自动等于 WebM、MP4 或 RTP。官方 simple encoder 将压缩 frame 写入 IVF，IVF 负责文件级 frame header 和时间戳。

在其他系统中需要明确：

```text
libaom frame packet
  ↓
AV1 OBU / temporal delimiter / frame header
  ↓
IVF、Matroska、ISOBMFF 或 RTP payload
```

封装器需要根据输出格式处理：

- OBU size field。
- temporal delimiter。
- sequence header。
- keyframe 标志。
- PTS/DTS 和 duration。
- 附加 metadata 和 film grain 参数。

不能把 IVF frame header 写入 RTP，也不能把 RTP payload 当作完整 IVF frame。

## 12. 控制参数和运行时配置

`aom_codec_control` 通过 codec-specific control ID 修改编码器选项，例如官方示例中的 `AOME_SET_CPUUSED`。控制项是否可用取决于 interface 和构建配置。

工程上应记录：

- control ID。
- 参数类型和取值范围。
- 调用时机，是 init 前、init 后还是逐帧可调。
- 对已有队列和后续帧的影响。
- 版本和 ABI 是否支持。

直接依赖内部 config 字段或未公开 control ID，会把应用绑定到特定 libaom 版本。

## 13. 线程、实时模式和性能

libaom 的 usage、cpu-used、tile、row-mt、threads 和 lookahead 会改变吞吐、延迟和码率。实时模式往往减少搜索和延迟，离线模式则可以使用更深的分析。

性能实验至少固定：

```text
libaom release
CPU 型号与 SIMD
编译器和编译选项
bit depth / chroma format
分辨率、帧率和输入内容
usage、cpu-used、threads、tile 参数
质量指标和目标码率
```

只比较 wall time，不记录输出码率和质量，会把“更快”误认为“更优”。

## 14. 最小源码验证

```bash
cd .research/aom-3.15.1

# 高层 encoder wrapper
sed -n '1,240p' aom/src/aom_encoder.c

# AV1 interface 回调
grep -n -E 'encoder_encode|encoder_get_cxdata|aom_codec_iface' av1/av1_cx_iface.c

# 官方编码循环
sed -n '70,230p' examples/simple_encoder.c

# 编译配置和测试入口
find . -maxdepth 2 -name 'CMakeLists.txt' -o -name 'aomenc.c'
```

官方示例的可复现关键步骤是：获取默认配置、修改宽高和 timebase、初始化 encoder、循环提交图像并 drain packet、提交 `NULL` flush、销毁上下文。

## 15. 版本和验证范围

本文基于 `libaom-3.15.1` 发布源码包。官方 Git 服务在当前研究环境无法连接，因此源码证据不是某个上游 Git commit，而是带版本号的发布包和本地导入提交。后续如果获得官方 Git 快照，需要重新核对 ABI、control ID 和内部 encoder 路径。

已静态分析：

- ABI 和 capability 检查。
- high bit-depth 参数边界。
- encode/get-cx-data/flush 的调用模型。
- AV1 interface 回调绑定。
- 官方 simple encoder 的完整生命周期。

未在本文运行完整 libaom 构建、aomenc 编码和 RTP/MP4 封装实验。后续实践篇补充 CMake 构建、IVF 解析、OBU 检查、实时参数和质量对比。

## 16. 常见问题

### 为什么 `aom_codec_encode` 成功却没有 frame packet？

编码器可能仍在 lookahead 或线程队列中处理，或者当前调用只产生统计 packet。应持续调用 `aom_codec_get_cx_data`，并在 flush 阶段继续提交 `img == NULL`。

### 为什么高位深初始化失败？

检查 config bit depth、`AOM_CODEC_USE_HIGHBITDEPTH` flag 和 `aom_image_t` format 三者是否一致，同时确认库是否编译了对应 capability。

### 为什么 IVF 能播放，RTP 却无法解码？

IVF 只是文件容器。RTP 还需要按 AV1 RTP payload 规范拆分 OBU、处理聚合标志、时间戳和 sequence number。

## 17. 总结

1. libaom 把 codec interface、配置、context、私有 encoder 和输出 iterator 分层。
2. `aom_codec_enc_init_ver` 会先检查 ABI、能力和高位深边界，再创建私有编码上下文。
3. `aom_codec_encode` 负责提交图像，`aom_codec_get_cx_data` 负责拉取一个或多个输出 packet。
4. `img == NULL` 是 flush 信号，编码结束必须 drain 到 iterator 无输出。
5. libaom 输出 packet 不等于 IVF、MP4 或 RTP，OBU 和封装需要单独处理。
6. 版本、ABI、control ID、bit depth、usage 和线程配置必须和部署环境一起记录。
