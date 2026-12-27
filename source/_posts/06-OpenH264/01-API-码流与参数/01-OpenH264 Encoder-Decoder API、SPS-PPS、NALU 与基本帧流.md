---
title: OpenH264 Encoder-Decoder API、SPS-PPS、NALU 与基本帧流
date: 2026-12-27 23:45:00
tags:
  - OpenH264
  - H264
  - 编解码
  - Encoder
  - Decoder
  - NALU
  - 源码分析
categories:
  - OpenH264
comments: true
---
本文从 OpenH264 的公共 API 和解码器内部码流结构出发，串起一条可以实际运行的基本链路：创建编码器、配置输入、编码一帧、读取 `SFrameBSInfo` 中的 NALU，再把 Annex-B 码流交给解码器，最后从 `SBufferInfo` 判断是否得到一帧 I420 图像。

本文重点回答几个问题：

- `ISVCEncoder` 和 `ISVCDecoder` 的生命周期如何组织？
- `SEncParamExt`、`SSourcePicture`、`SFrameBSInfo`、`SLayerBSInfo` 之间是什么关系？
- SPS、PPS 和普通 slice NALU 在输出中怎样区分？
- 为什么编码器输出要按 layer 和 NAL 长度数组读取？
- `DecodeFrameNoDelay`、`DecodeFrame2`、`FlushFrame` 和 `DecodeParser` 分别适合什么场景？
- 源码中的 `ParseSps`、`ParsePps`、`SNalUnit` 和 `SAccessUnit` 如何把字节流变成解码状态？

**源码基线**：OpenH264 commit `d6f1960cdd746f6dc2702d90a4162d483b932782`，提交标题为 `Actually use aarch64 assembly when built with MSVC (#4089)`，提交日期为 2026 年 12 月 16 日。

**所属知识域**：OpenH264

**文章定位**：Encoder/Decoder API、参数集合和基本码流的专题母篇

**前置知识**：C/C++ 指针和结构体、YUV420/I420、H.264 中的 SPS、PPS、slice、IDR 和 Annex-B 基础概念。

**覆盖范围**：公共 C/C++ API、基本参数、帧输入输出、NALU 边界、SPS/PPS 作用、访问单元、解码输出状态、源码中的关键数据结构和可运行烟测。

**暂不覆盖**：完整的 CABAC/CAVLC 语法、运动估计、宏块模式决策、码率控制细节、SVC 全部扩展语法、SIMD 优化和 WebRTC RTP packetization。这些内容放到后续专题。

**关联篇目**：[OpenH264 知识体系总览](/blog/2026/12/27/06-OpenH264/00-OpenH264%20%E7%9F%A5%E8%AF%86%E4%BD%93%E7%B3%BB%E6%80%BB%E8%A7%88/)。

## 1. 从一帧输入到一帧输出的总体模型

OpenH264 的基本调用可以抽象成下面的链路：

```text
原始 I420 图像
    │
    ▼
SSourcePicture
    │
    ▼
ISVCEncoder::EncodeFrame
    │
    ▼
SFrameBSInfo
    ├── SLayerBSInfo[0]
    │     ├── pBsBuf
    │     └── pNalLengthInByte[]
    ├── SLayerBSInfo[1] ...       （可能存在多个时间层或空间层）
    └── eFrameType / iFrameSizeInBytes
    │
    ▼
Annex-B NALU 字节流
    │
    ▼
ISVCDecoder::DecodeFrameNoDelay / DecodeFrame2
    │
    ▼
SBufferInfo
    ├── iBufferStatus
    ├── pDst[0] / pDst[1] / pDst[2]
    └── width / height / stride / timestamp
```

这里有三个需要先建立的边界：

1. 编码器输出不是单个连续的“帧指针”概念，而是 `SFrameBSInfo` 下的多个 `SLayerBSInfo`。
2. 每个 layer 的 `pBsBuf` 可能包含多个 NALU，必须使用 `pNalLengthInByte` 逐个切分。
3. 解码器返回“调用成功”和“得到一帧图像”两个维度。`DECODING_STATE == dsErrorFree` 不等于 `SBufferInfo::iBufferStatus == 1`。

## 2. 源码地图与证据边界

本篇使用的主要源码文件如下。链接均固定到同一个源码提交，避免把不同版本的字段和行为混在一起。

| 主题 | 源码路径 | 关注内容 |
|---|---|---|
| 公共 API | [`codec/api/wels/codec_api.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/api/wels/codec_api.h) | `ISVCEncoder`、`ISVCDecoder`、创建和销毁函数 |
| 应用结构体 | [`codec/api/wels/codec_app_def.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/api/wels/codec_app_def.h) | `SEncParamExt`、`SFrameBSInfo`、`SLayerBSInfo`、`SSourcePicture`、`SDecodingParam` |
| 基础枚举 | [`codec/api/wels/codec_def.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/api/wels/codec_def.h) | `videoFrameType`、NAL 类型、`SBufferInfo` |
| 编码 API 实现 | [`codec/encoder/plus/src/welsEncoderExt.cpp`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/encoder/plus/src/welsEncoderExt.cpp) | 参数校验、`EncodeFrame`、`EncodeParameterSets`、强制 IDR |
| 解码 API 实现 | [`codec/decoder/plus/src/welsDecoderExt.cpp`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/plus/src/welsDecoderExt.cpp) | `DecodeFrame2`、`DecodeFrameNoDelay`、flush、parse-only |
| SPS/PPS 语法结构 | [`codec/decoder/core/inc/parameter_sets.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/core/inc/parameter_sets.h) | `SSps`、`SPps` 字段 |
| NALU 和访问单元 | [`codec/decoder/core/inc/nalu.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/core/inc/nalu.h) | `SNalUnit`、`SAccessUnit` |
| 码流解析入口 | [`codec/decoder/core/inc/au_parser.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/core/inc/au_parser.h) | 起始码检测、NAL 解析、SPS/PPS 解析、访问单元边界 |
| 编码器 NAL 封装 | [`codec/encoder/core/inc/nal_encap.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/encoder/core/inc/nal_encap.h) | 原始 NAL、NAL 列表和防竞争字节封装 |

源码证据和实际运行结果要分开理解。后文涉及实现细节时，会标注“接口契约”“源码行为”或“本地烟测观察”。本地烟测使用源码基线的公共头文件，并链接当前机器上安装的 OpenH264 2.7.0 动态库。它验证 API 形状和基本帧流，不能替代对 `d6f1960` 源码本身的完整构建。

## 3. 公共 API 的对象和生命周期

### 3.1 编码器接口

`codec_api.h` 中的 `ISVCEncoder` 是一个抽象接口，核心方法包括：

| 方法 | 作用 |
|---|---|
| `WelsCreateSVCEncoder` | 创建编码器对象 |
| `GetDefaultParams` | 获取一份可修改的扩展参数默认值 |
| `Initialize` | 使用 `SEncParamBase` 初始化 |
| `InitializeExt` | 使用 `SEncParamExt` 初始化 |
| `EncodeParameterSets` | 单独输出参数集合 |
| `EncodeFrame` | 输入一帧原始图像并得到码流信息 |
| `ForceIntraFrame` | 请求后续编码出 IDR 帧 |
| `SetOption` / `GetOption` | 修改或读取运行时选项 |
| `Uninitialize` | 释放编码上下文内部资源 |
| `WelsDestroySVCEncoder` | 销毁接口对象 |

推荐生命周期是：

```text
WelsCreateSVCEncoder
    ↓
GetDefaultParams
    ↓
填写 SEncParamExt
    ↓
InitializeExt
    ↓
可选 EncodeParameterSets
    ↓
循环 EncodeFrame
    ├── 必要时 SetOption / ForceIntraFrame
    └── 处理 SFrameBSInfo
    ↓
Uninitialize
    ↓
WelsDestroySVCEncoder
```

`Initialize` 和 `InitializeExt` 不能被当作普通的“写几个字段就一定成功”的函数。源码中的 `InitializeInternal` 会检查空间层数量、时间层数量、GOP 大小、帧内周期和若干参数组合。初始化失败时应先记录返回值和参数，而不是直接开始调用 `EncodeFrame`。

### 3.2 解码器接口

`ISVCDecoder` 的主要方法是：

| 方法 | 作用 |
|---|---|
| `WelsCreateDecoder` | 创建解码器对象 |
| `Initialize` | 使用 `SDecodingParam` 初始化 |
| `DecodeFrame` | 传统的宽高和 stride 输出接口 |
| `DecodeFrameNoDelay` | 面向 AVC 的推荐无延迟解码入口 |
| `DecodeFrame2` | 以 `SBufferInfo` 返回输出状态 |
| `FlushFrame` | 取出重排序缓冲区中剩余的帧 |
| `DecodeParser` | 只解析码流，不重建图像 |
| `SetOption` / `GetOption` | 错误恢复、线程和统计选项 |
| `Uninitialize` | 释放解码上下文 |
| `WelsDestroyDecoder` | 销毁接口对象 |

解码器的生命周期是：

```text
WelsCreateDecoder
    ↓
填写 SDecodingParam
    ↓
Initialize
    ↓
循环 DecodeFrameNoDelay / DecodeFrame2
    ├── 读取 DECODING_STATE
    ├── 检查 SBufferInfo::iBufferStatus
    └── 使用 pDst[0..2] 或复制输出
    ↓
FlushFrame（需要排空重排序缓存时）
    ↓
Uninitialize
    ↓
WelsDestroyDecoder
```

解码输出的 `pDst` 是解码器管理的输出指针。应用应在下一次解码调用前消费或复制自己需要的数据，不应调用 `free` 释放这些指针。

### 3.3 C++ 和 C 接口的差异

在 C++ 下，`ISVCEncoder` 和 `ISVCDecoder` 是带虚函数的抽象类。在 C 下，头文件提供对应的 vtable 结构和函数指针。`codec_api.h` 同时保留了两种接口形式，因此 C/C++ 调用者要使用同一版本的头文件和库，避免 ABI 不匹配。

仓库中的 [`test/api/c_interface_test.c`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/test/api/c_interface_test.c) 会按 vtable 成员逐项检查编码器和解码器接口。这个测试说明公共接口不只是 C++ 语法糖，而是有明确的 C ABI 形状。

## 4. Encoder 参数模型与原始输入

### 4.1 `SEncParamBase` 和 `SEncParamExt`

`SEncParamBase` 只包含使用类型、最大分辨率、目标码率、码率控制模式和最大帧率。需要空间层、时间层、GOP、SPS/PPS ID 策略、slice、参考帧、线程和预处理选项时，应从 `GetDefaultParams` 获得 `SEncParamExt`，只修改确实需要的字段。

扩展参数的核心字段包括：

| 字段 | 含义 |
|---|---|
| `iUsageType` | 摄像头实时、屏幕实时、非实时等使用场景 |
| `iPicWidth` / `iPicHeight` | 最大输入尺寸 |
| `iTargetBitrate` | 目标码率，单位 bps |
| `fMaxFrameRate` | 最大输入帧率 |
| `iTemporalLayerNum` | 时间层数量 |
| `iSpatialLayerNum` | 空间层数量 |
| `sSpatialLayers[]` | 每个空间层的分辨率、帧率、码率和 slice 配置 |
| `uiIntraPeriod` | 帧内周期 |
| `iNumRefFrame` | 参考帧数量 |
| `eSpsPpsIdStrategy` | SPS/PPS ID 生成策略 |
| `bPrefixNalAddingCtrl` | 是否添加 SVC prefix NAL |
| `bSimulcastAVC` | 多空间层时是否按多个 AVC 码流处理 |
| `uiMaxNalSize` | 动态 slice 场景下的最大 NAL 尺寸 |

`iSpatialLayerNum` 和 `iTemporalLayerNum` 影响的不是简单的“输出数组长度”。它们会改变编码器内部的层次结构，最终反映到 `SFrameBSInfo::iLayerNum`、`SLayerBSInfo::uiSpatialId` 和 `uiTemporalId`。

### 4.2 一个最小的 I420 输入

OpenH264 的基本编码路径要求输入颜色格式为 `videoFormatI420`。源码中的 `CWelsH264SVCEncoder::EncodeFrame` 会检查 `kpSrcPic`、初始化状态、输出结构体和颜色格式，非 I420 输入会返回参数错误。

I420 的内存布局是：

```text
Y plane: width × height
U plane: (width / 2) × (height / 2)
V plane: (width / 2) × (height / 2)
```

示例：

```cpp
const int width = 640;
const int height = 360;
const int y_size = width * height;
const int uv_size = (width / 2) * (height / 2);

std::vector<unsigned char> frame(y_size + uv_size * 2);

SSourcePicture picture{};
picture.iColorFormat = videoFormatI420;
picture.iPicWidth = width;
picture.iPicHeight = height;
picture.iStride[0] = width;
picture.iStride[1] = width / 2;
picture.iStride[2] = width / 2;
picture.pData[0] = frame.data();
picture.pData[1] = frame.data() + y_size;
picture.pData[2] = picture.pData[1] + uv_size;
picture.uiTimeStamp = 0;
```

真实项目中要注意 stride 可能大于可见宽度。不能根据 `width * height` 盲目推算每一行的起始地址，应按每个 plane 的 `iStride[]` 处理。

### 4.3 编码器初始化的源码检查

`welsEncoderExt.cpp` 的 `InitializeInternal` 会检查：

- 空间层数量必须在实现允许的范围内。
- 时间层数量不能超过实现上限。
- GOP 大小必须有效，并且当前实现要求满足相应的二次幂约束。
- 非零帧内周期必须不小于 GOP，并满足周期关系。
- 参考帧、长期参考帧、环路滤波和码率控制参数会被进一步归一化。

因此，应用层更稳妥的做法是从默认参数开始修改，而不是手工把整个 `SEncParamExt` 置零后只填写几个字段。置零结构体可以作为 C ABI 的初始化手段，但正式配置仍应通过 `GetDefaultParams` 建立默认值。

## 5. `EncodeFrame` 输出：从 `SFrameBSInfo` 到 NALU

### 5.1 三层结构

编码输出的结构关系是：

```text
SFrameBSInfo
├── iLayerNum
├── eFrameType
├── iFrameSizeInBytes
├── uiTimeStamp
└── sLayerInfo[i]
    ├── uiTemporalId
    ├── uiSpatialId
    ├── uiQualityId
    ├── eFrameType
    ├── uiLayerType
    ├── iNalCount
    ├── pNalLengthInByte[]
    └── pBsBuf
```

`SFrameBSInfo` 表示一次编码调用返回的帧级结果。`SLayerBSInfo` 表示其中一个层的输出。一个 layer 内的 NALU 在 `pBsBuf` 中连续排列，边界由 `pNalLengthInByte[0..iNalCount-1]` 给出。

不要这样处理：

```cpp
// 错误思路：把 pBsBuf 当成只有一个 NALU 的指针。
consume_one_nal(layer.pBsBuf, layer.iNalCount);
```

应该这样遍历：

```cpp
for (int layer_index = 0; layer_index < bs_info.iLayerNum; ++layer_index) {
    const SLayerBSInfo& layer = bs_info.sLayerInfo[layer_index];
    const unsigned char* nal = layer.pBsBuf;

    for (int nal_index = 0; nal_index < layer.iNalCount; ++nal_index) {
        const int nal_size = layer.pNalLengthInByte[nal_index];
        consume_nal(nal, nal_size,
                    layer.uiSpatialId,
                    layer.uiTemporalId,
                    layer.eFrameType);
        nal += nal_size;
    }
}
```

源码中的 `CWelsH264SVCEncoder::EncodeFrameInternal` 也按照 `iNalCount` 遍历长度数组，再把 `pBsBuf` 的累计长度写入码流文件。这是一个很直接的证据，说明长度数组是切分 layer 输出的边界信息。

### 5.2 `iFrameSizeInBytes` 和长度数组

通常可以把所有 layer 的 NAL 长度求和，与 `iFrameSizeInBytes` 交叉校验：

```cpp
int total_bytes = 0;
for (int i = 0; i < bs_info.iLayerNum; ++i) {
    const SLayerBSInfo& layer = bs_info.sLayerInfo[i];
    for (int n = 0; n < layer.iNalCount; ++n) {
        total_bytes += layer.pNalLengthInByte[n];
    }
}

// 对 EncodeFrame 的常规输出进行一致性检查。
assert(total_bytes == bs_info.iFrameSizeInBytes);
```

这个断言适合用于应用层调试。`EncodeParameterSets` 的输出结构在不同版本或调用路径下可能只填充 layer 和 NAL 信息，不要只依赖 `iFrameSizeInBytes` 判断是否有参数集合。

### 5.3 输出指针的生命周期

编码器内部的 `SWelsEncoderOutput` 记录了可复用的整体 bitstream buffer、NAL 列表和长度数组。由此可以得出工程上的安全规则：

- `pBsBuf` 和 `pNalLengthInByte` 应在下一次可能复用编码器输出之前消费或复制。
- 需要跨线程发送时，复制每个 NALU 的字节和必要的 layer 元数据。
- 不要把 `pBsBuf` 当作由调用者 `free` 的内存。
- 如果发送队列需要延迟处理，应设计明确的 ownership，例如 `std::vector<uint8_t>` 或引用计数对象。

这是基于源码中“recycling use”缓冲区设计的工程推断。具体二进制包仍应以对应版本的 API 文档和测试为准。

## 6. H.264 NALU：SPS、PPS、slice 和起始码

### 6.1 Annex-B 的基本形状

OpenH264 的解码 API 文档要求输入的编码 bitstream 包含 start code prefix。常见 Annex-B 形状是：

```text
00 00 00 01  [NAL header] [RBSP payload]
00 00 00 01  [NAL header] [RBSP payload]
```

有些码流也会使用三字节起始码 `00 00 01`。解析时不能固定跳过四个字节，而应先检测起始码长度。

`au_parser.h` 中的 `DetectStartCodePrefix` 就是专门负责这一步的入口。解析到 NAL 头后，编码器和解码器还需要处理 emulation-prevention three-byte，防止 RBSP 中的字节序列被误识别为起始码。

### 6.2 NAL 头部的最低五位

H.264 NAL 单元的第一个字节可以按下面方式拆分：

```cpp
const unsigned char header = nal_header;
const unsigned int forbidden_zero_bit = (header >> 7) & 0x01;
const unsigned int nal_ref_idc = (header >> 5) & 0x03;
const unsigned int nal_unit_type = header & 0x1f;
```

`codec_def.h` 中列出的基础 NAL 类型包括：

| 类型值 | OpenH264 枚举 | 作用 |
|---:|---|---|
| 1 | `NAL_SLICE` | 非 IDR 片 |
| 5 | `NAL_SLICE_IDR` | IDR 片 |
| 6 | `NAL_SEI` | 补充增强信息 |
| 7 | `NAL_SPS` | 序列参数集 |
| 8 | `NAL_PPS` | 图像参数集 |

SVC 或带 prefix 的码流还可能出现扩展 NAL 类型。不要仅凭“第一帧通常有 SPS/PPS”就把所有非 slice NALU 丢弃。

### 6.3 SPS 和 PPS 的角色

SPS 描述一组图像序列共享的解码约束和图像结构。OpenH264 的 `SSps` 结构中可以看到：

- `iSpsId`
- profile 和 level
- `uiChromaFormatIdc`
- 亮度和色度位深
- `iMbWidth`、`iMbHeight`
- POC、参考帧和裁剪信息
- VUI、SAR 和时序信息

PPS 描述某类图像或 slice 使用的图片级参数。`SPps` 中包含：

- `iPpsId`
- `iSpsId`
- 熵编码模式
- 初始 QP
- slice group
- 去块滤波控制
- 变换和加权预测相关配置

PPS 通过 `iSpsId` 引用 SPS。解码器先建立参数集合，再根据 slice header 中的 PPS ID 找到 PPS，最后由 PPS 继续关联 SPS。参数集合缺失时，解码器可能返回 `dsNoParamSets` 或无法重建图像。

### 6.4 `EncodeParameterSets` 的作用

`ISVCEncoder::EncodeParameterSets` 提供显式输出参数集合的入口。它适合以下场景：

- 在发送首个媒体帧前先发送 SPS/PPS。
- 发生关键帧切换或下游重新入网时补发参数集合。
- 将 SPS/PPS 放入容器或会话描述的 extradata。
- 对编码器参数集合生成过程做独立测试。

它和 `EncodeFrame` 的关系是：

- `EncodeParameterSets` 只请求参数集合输出。
- `EncodeFrame` 输出某个输入图像对应的帧码流，首个 IDR 或参数策略可能同时带出参数集合。
- 应用不应把二者简单拼成固定模板，而应按实际 `SFrameBSInfo` 的 NAL 类型和下游封装要求处理。

## 7. 解码器如何消费基本帧流

### 7.1 AVC 解码初始化

处理普通 AVC/H.264 码流时，应用应设置：

```cpp
SDecodingParam decoding_param{};
decoding_param.sVideoProperty.size = sizeof(decoding_param.sVideoProperty);
decoding_param.sVideoProperty.eVideoBsType = VIDEO_BITSTREAM_AVC;
decoding_param.bParseOnly = false;

ISVCDecoder* decoder = nullptr;
WelsCreateDecoder(&decoder);
decoder->Initialize(&decoding_param);
```

`VIDEO_BITSTREAM_AVC` 和 `VIDEO_BITSTREAM_SVC` 会影响解码器如何解释层和依赖关系。不要因为输入来自同一编码库，就省略这个字段。

### 7.2 `DecodeFrameNoDelay` 和 `DecodeFrame2`

源码将 `DecodeFrameNoDelay` 作为 AVC 输入的推荐主入口。单线程路径中，它会调用 `DecodeFrame2`，然后再用空输入尝试立即排出当前可重建的结果。多线程路径则会等待内部缓冲和重排序队列。

`DecodeFrame2` 是更底层的四参数接口。输入可以是：

```cpp
DECODING_STATE state = decoder->DecodeFrame2(
    bitstream.data(),
    static_cast<int>(bitstream.size()),
    dst,
    &buffer_info);
```

当输入结束或需要推动重建时，可以按 API 约定调用空输入：

```cpp
state = decoder->DecodeFrame2(nullptr, 0, dst, &buffer_info);
```

空输入不是“发送一帧空视频”，而是通知解码器当前输入暂时结束或需要处理内部缓存。调用它之后仍然要检查状态和 `iBufferStatus`。

### 7.3 `SBufferInfo` 的判断方式

`SBufferInfo` 的关键字段包括：

| 字段 | 作用 |
|---|---|
| `iBufferStatus` | `0` 表示当前没有完整输出帧，`1` 表示有一帧可用 |
| `uiInBsTimeStamp` | 输入码流时间戳 |
| `uiOutYuvTimeStamp` | 输出图像时间戳 |
| `UsrData.sSystemBuffer.iWidth` | 输出宽度 |
| `UsrData.sSystemBuffer.iHeight` | 输出高度 |
| `UsrData.sSystemBuffer.iFormat` | 输出格式，常见为 `videoFormatI420` |
| `UsrData.sSystemBuffer.iStride[]` | 输出 plane stride |
| `pDst[0..2]` | Y、U、V plane 指针 |

推荐判断顺序：

```cpp
DECODING_STATE state = decoder->DecodeFrameNoDelay(
    bitstream.data(),
    static_cast<int>(bitstream.size()),
    dst,
    &buffer_info);

if (state != dsErrorFree) {
    // 记录状态位，并根据场景决定是否请求 IDR 或启用错误隐藏。
}

if (buffer_info.iBufferStatus == 1) {
    const int width = buffer_info.UsrData.sSystemBuffer.iWidth;
    const int height = buffer_info.UsrData.sSystemBuffer.iHeight;
    consume_i420(dst, width, height,
                 buffer_info.UsrData.sSystemBuffer.iStride);
}
```

`dsFramePending` 只说明当前调用还没有得到完整输出。它不是必然的致命错误。`dsNoParamSets`、`dsBitstreamError`、`dsRefLost` 等状态则需要结合码流是否丢失、参数集合是否更新和错误隐藏策略处理。

### 7.4 `FlushFrame` 的作用

存在帧重排序时，输入码流处理完不代表所有图像都已经交付。`FlushFrame` 用于取出解码器内部剩余的可输出帧。工程上应区分两种操作：

- `DecodeFrame2(nullptr, 0, ...)` 推动当前输入路径完成重建。
- `FlushFrame(...)` 排空重排序缓冲区中仍待交付的图像。

结束播放、切换码流或销毁解码器前，应根据实际 profile、B 帧和线程设置决定是否 flush，而不是只看最后一次 `DecodeFrameNoDelay` 的返回值。

## 8. Parse-only 模式：只解析，不重建图像

OpenH264 还提供 `DecodeParser`，用于把输入码流解析成可供后续硬件解码或自定义处理的结构。

初始化时必须设置：

```cpp
SDecodingParam parsing_param{};
parsing_param.sVideoProperty.size = sizeof(parsing_param.sVideoProperty);
parsing_param.sVideoProperty.eVideoBsType = VIDEO_BITSTREAM_AVC;
parsing_param.bParseOnly = true;
```

源码中的 `DecodeParser` 会检查 `bParseOnly`。如果调用者没有以 parse-only 初始化就调用它，函数会返回 `dsInvalidArgument`。反过来，`DecodeFrame2` 在 parse-only 模式下也会拒绝调用。

`SParserBsInfo` 可以提供：

- `iNalNum`：当前访问单元中的 NAL 数量
- `pNalLenInByte`：各 NAL 的长度
- `pDstBuff`：改写或整理后的码流缓冲区
- `iSpsWidthInPixel` / `iSpsHeightInPixel`：从 SPS 解析出的尺寸
- 输入和输出时间戳

parse-only 不是“跳过所有 H.264 解析”。源码仍然需要检测起始码、解析 NAL header、识别参数集合和访问单元边界，只是不进入像素重建路径。

## 9. 源码内部：NALU、访问单元和参数集合

### 9.1 `SNalUnit`

`codec/decoder/core/inc/nalu.h` 中的 `SNalUnit` 保存一个已经进入解码器内部表示的 NAL 单元：

```text
SNalUnit
├── sNalHeaderExt
├── sNalData
│   ├── sVclNal
│   │   ├── slice header
│   │   ├── slice bit reader
│   │   ├── original NAL position
│   │   └── NAL length
│   └── sPrefixNal
└── uiTimeStamp
```

VCL NAL 和 prefix NAL 的数据结构不同。VCL NAL 需要保存 slice header 和解析位流状态，prefix NAL 则服务于 SVC 相关扩展信息。

### 9.2 `SAccessUnit`

`SAccessUnit` 保存属于同一个访问单元的 NAL 指针列表，并记录：

- 当前列表可用容量
- 实际 NAL 数量
- 分配数量
- 起止位置
- `bCompletedAuFlag`

这解释了为什么“网络收到一个包”不能直接等同于“一帧”。一个访问单元可能跨越多个传输包，也可能包含 SPS、PPS、SEI 和多个 slice。应用层必须在 packet reassembly、NAL 拼接和 AU 组装完成后，再把数据交给解码器。

### 9.3 解析顺序

`au_parser.h` 声明的关键步骤可以抽象为：

```text
DetectStartCodePrefix
    ↓
ParseNalHeader
    ↓
ParseNonVclNal / 解析 slice
    ├── ParseSps
    ├── ParsePps
    ├── ParseVui
    └── ParseSei
    ↓
CheckAccessUnitBoundary
    ↓
形成 SAccessUnit
```

`ParseSps` 会把 profile、level、宏块尺寸、裁剪、POC、VUI 等字段写入 `SSps`。`ParsePps` 会把 PPS ID、关联 SPS ID、熵编码、QP、slice group 和滤波控制等字段写入 `SPps`。

### 9.4 参数集合为什么是解码状态的一部分

SPS/PPS 不是普通的“描述信息”。它们会影响：

- 图像宽高和裁剪
- 色度格式和位深
- 参考帧和 POC 计算
- slice header 如何解释
- 熵编码和去块参数
- 输出缓冲区的分配尺寸

因此，参数集合切换时要把它当作解码上下文变化处理。一个常见错误是只转发 IDR slice，却丢弃同一访问单元前面的 SPS/PPS。这样解码器可能出现 `dsNoParamSets`、尺寸错误或参考帧链断裂。

## 10. 编码器 NAL 封装：从 RBSP 到输出字节

`codec/encoder/core/inc/nal_encap.h` 定义了几层内部对象：

- `SWelsNalRaw`：原始 NAL payload、payload 长度、NAL header 扩展和起始位置。
- `SWelsEncoderOutput`：一帧或一层的整体 bitstream buffer、NAL 列表、NAL 长度数组和当前索引。
- `SWelsSliceBs`：slice 级别的 bitstream buffer，最多同时记录 prefix NAL 和 slice NAL。

`WelsEncodeNal` 负责把原始 NAL 封装为输出形式，并处理 emulation-prevention three-byte。它的存在说明 `pBsBuf` 不是简单把内部 RBSP 指针原样暴露给应用，而是已经经过 NAL header 和字节流封装。

对应用来说，最重要的边界是：

```text
RBSP / 内部语法
    ↓ WelsEncodeNal
Annex-B NALU
    ↓ pBsBuf + pNalLengthInByte
应用层发送、封装或存储
```

如果下游需要 AVCC 或 ISO BMFF 的长度前缀格式，应在应用层明确完成转换，不能把 Annex-B 起始码直接当作 MP4 sample entry 的 payload。

## 11. 一个完整的 Encoder → Decoder 最小示例

下面的示例使用 16×16 I420 图像，目标是验证 API 顺序和帧流闭环。真实项目应替换为摄像头、文件或采集模块提供的 stride 和像素数据。

```cpp
#include <wels/codec_api.h>
#include <wels/codec_app_def.h>
#include <wels/codec_def.h>

#include <algorithm>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <vector>

int main() {
    constexpr int width = 16;
    constexpr int height = 16;
    constexpr int y_size = width * height;
    constexpr int uv_size = (width / 2) * (height / 2);

    std::vector<unsigned char> input(y_size + uv_size * 2, 128);
    std::fill(input.begin(), input.begin() + y_size, 80);

    ISVCEncoder* encoder = nullptr;
    assert(WelsCreateSVCEncoder(&encoder) == 0 && encoder != nullptr);

    SEncParamExt enc_param{};
    assert(encoder->GetDefaultParams(&enc_param) == 0);
    enc_param.iUsageType = CAMERA_VIDEO_REAL_TIME;
    enc_param.iPicWidth = width;
    enc_param.iPicHeight = height;
    enc_param.iTargetBitrate = 100000;
    enc_param.fMaxFrameRate = 15.0f;
    enc_param.iSpatialLayerNum = 1;
    enc_param.sSpatialLayers[0].iVideoWidth = width;
    enc_param.sSpatialLayers[0].iVideoHeight = height;
    enc_param.sSpatialLayers[0].fFrameRate = 15.0f;
    enc_param.sSpatialLayers[0].iSpatialBitrate = 100000;
    assert(encoder->InitializeExt(&enc_param) == 0);

    SSourcePicture source{};
    source.iColorFormat = videoFormatI420;
    source.iPicWidth = width;
    source.iPicHeight = height;
    source.iStride[0] = width;
    source.iStride[1] = width / 2;
    source.iStride[2] = width / 2;
    source.pData[0] = input.data();
    source.pData[1] = input.data() + y_size;
    source.pData[2] = source.pData[1] + uv_size;
    source.uiTimeStamp = 1;

    SFrameBSInfo encoded{};
    assert(encoder->EncodeFrame(&source, &encoded) == 0);

    std::vector<unsigned char> annexb;
    for (int layer_index = 0; layer_index < encoded.iLayerNum; ++layer_index) {
        const SLayerBSInfo& layer = encoded.sLayerInfo[layer_index];
        const unsigned char* nal = layer.pBsBuf;
        for (int nal_index = 0; nal_index < layer.iNalCount; ++nal_index) {
            const int nal_size = layer.pNalLengthInByte[nal_index];
            annexb.insert(annexb.end(), nal, nal + nal_size);
            nal += nal_size;
        }
    }

    encoder->Uninitialize();
    WelsDestroySVCEncoder(encoder);

    ISVCDecoder* decoder = nullptr;
    assert(WelsCreateDecoder(&decoder) == 0 && decoder != nullptr);

    SDecodingParam dec_param{};
    dec_param.sVideoProperty.size = sizeof(dec_param.sVideoProperty);
    dec_param.sVideoProperty.eVideoBsType = VIDEO_BITSTREAM_AVC;
    dec_param.bParseOnly = false;
    assert(decoder->Initialize(&dec_param) == 0);

    unsigned char* output[3] = {nullptr, nullptr, nullptr};
    SBufferInfo output_info{};
    const DECODING_STATE state = decoder->DecodeFrameNoDelay(
        annexb.data(), static_cast<int>(annexb.size()), output, &output_info);

    std::cout << "decode_state=" << static_cast<int>(state) << '\n';
    std::cout << "buffer_status=" << output_info.iBufferStatus << '\n';
    if (output_info.iBufferStatus == 1) {
        std::cout << "size="
                  << output_info.UsrData.sSystemBuffer.iWidth << 'x'
                  << output_info.UsrData.sSystemBuffer.iHeight << '\n';
    }

    decoder->Uninitialize();
    WelsDestroyDecoder(decoder);
    return state == dsErrorFree && output_info.iBufferStatus == 1 ? 0 : 1;
}
```

这个示例有几个刻意保留的工程边界：

- 没有把编码器内部的 `pBsBuf` 指针交给异步线程，而是立即复制到 `annexb`。
- 没有把 `iLayerNum` 假设为 1，而是遍历所有 layer。
- 没有把 `dsErrorFree` 当作唯一成功条件，而是同时检查 `iBufferStatus`。
- 没有释放 `output[0..2]`，因为它们由解码器管理。

## 12. 可运行实验与源码验证

### 12.1 研究快照

本篇读取的源码目录是：

```text
.research/openh264
```

源码提交：

```text
d6f1960cdd746f6dc2702d90a4162d483b932782
```

关键 API 声明和内部结构均来自这个提交。`.research/openh264` 是一个 blobless partial clone，当前工作树并未恢复全部源文件，因此需要把“源码阅读证据”和“本地完整构建”分开记录。

### 12.2 完整源码构建尝试

执行：

```bash
make -C .research/openh264 -j2
```

当前环境结果是构建前置失败，原因是工作树缺少部分 source file 和 target 文件：

```text
Makefile:241: codec/common/targets.mk: No such file or directory
Makefile:242: codec/decoder/targets.mk: No such file or directory
Makefile:243: codec/encoder/targets.mk: No such file or directory
Makefile:244: codec/processing/targets.mk: No such file or directory
make: *** No rule to make target `codec/console/common/targets.mk'.  Stop.
```

这不是 OpenH264 编译器错误，也不能据此判断源码提交不可构建。要完成源码构建，需要先恢复 partial clone 中缺失的 blobs，或者使用完整源码包重新导入。

### 12.3 公共头文件与动态库烟测

当前机器已安装 Homebrew OpenH264 2.7.0 动态库。使用源码快照中的公共头文件，链接本机动态库，执行了 16×16 I420 的编码和解码闭环：

```bash
c++ -std=c++17 -Wall -Wextra -pedantic \
  /tmp/openh264_smoke.cpp \
  -I.research/openh264/codec/api \
  -L/opt/homebrew/lib -lopenh264 \
  -Wl,-rpath,/opt/homebrew/lib \
  -o /tmp/openh264_smoke_source_headers

/tmp/openh264_smoke_source_headers
```

实际输出：

```text
frame_type=1 layers=2 bytes=38
layer=0 nal_count=2
 nal[0]=15
 nal[1]=8
layer=1 nal_count=1
 nal[0]=15
decode_state=0 buffer_status=1 width=16 height=16 format=23
```

其中：

- `frame_type=1` 对应 `videoFrameTypeIDR`。
- `decode_state=0` 对应 `dsErrorFree`。
- `buffer_status=1` 说明解码器交付了一帧完整图像。
- `format=23` 对应 `videoFormatI420`。
- `layers=2` 说明输出层数不能简单等同于“空间层数量”。时间层或其他编码配置也可能影响 layer 输出。

这次烟测验证的是公共头文件定义、调用顺序、NAL 长度遍历和基本解码输出。由于链接的是 Homebrew 2.7.0，而不是从 `d6f1960` 工作树重新编译的库，不能把它当作该 commit 的完整回归测试。

## 13. 工程选型与常见边界

### 13.1 什么时候使用 `Initialize`，什么时候使用 `InitializeExt`

- 只需要基本分辨率、帧率和码率时，可以使用 `SEncParamBase` 和 `Initialize`。
- 需要空间层、时间层、slice、SPS/PPS ID 策略、长期参考帧或线程选项时，使用 `GetDefaultParams` 加 `InitializeExt`。
- 不要把 `SEncParamExt` 当作稳定的跨版本 ABI 数据库。它是版本相关的公共结构，升级 OpenH264 时要重新核对字段和默认值。

### 13.2 什么时候单独调用 `EncodeParameterSets`

- 新会话开始时需要先发送解码参数。
- RTP/容器层希望把 SPS/PPS 作为 extradata 保存。
- 下游丢失参数集合，需要在 IDR 前补发。
- 做码流分析时希望独立验证 SPS/PPS 生成。

如果下游只接受完整 Annex-B 访问单元，则仍要按实际 NAL 顺序和长度组装，不能只传一个 `pBsBuf` 指针。

### 13.3 什么时候使用 `DecodeParser`

- 硬件解码器需要先得到整理后的 NAL 列表。
- 只想获得 SPS 尺寸、NAL 数量和重写后的 bitstream。
- 需要在不分配像素重建资源的情况下做码流检查。

如果需要 YUV 输出，就使用正常解码模式，不能把 parse-only 和 `DecodeFrame2` 混用。

### 13.4 什么时候请求 IDR

遇到以下情况时，接收端通常需要通过上层协议请求关键帧：

- 参数集合缺失。
- 参考帧丢失，返回 `dsRefLost`。
- 码流错误导致当前参考链无法继续。
- 解码器切换到新的分辨率或参数集合。

`ForceIntraFrame(true, layer_id)` 是编码器本地请求，不是网络层的完整恢复协议。实时系统仍需要把请求、发送端实际 IDR、参数集合补发和接收端恢复串起来。

## 14. 常见误区与 FAQ

### 14.1 `iLayerNum` 是不是等于 `iSpatialLayerNum`？

不是。`iSpatialLayerNum` 是配置的空间层数量，`iLayerNum` 是一次编码输出中实际返回的 layer 数量。时间层、质量层和 SVC 输出策略都可能影响结果。

### 14.2 `pBsBuf` 是一个完整 NALU 吗？

不一定。一个 `SLayerBSInfo` 可以包含多个 NALU。必须按 `pNalLengthInByte[]` 切分。

### 14.3 `EncodeFrame` 返回 0 就一定有码流吗？

不一定。编码器可能返回成功但输出帧类型是 `videoFrameTypeSkip`，或者当前调用只产生了内部状态变化。应检查 `eFrameType`、`iLayerNum` 和每个 layer 的 `iNalCount`。

### 14.4 `dsErrorFree` 就一定有 YUV 输出吗？

不一定。解码状态和输出状态是两个维度，必须同时检查 `SBufferInfo::iBufferStatus`。

### 14.5 为什么首帧经常包含 SPS/PPS？

编码器需要让解码器先获得参数集合。具体是否在首个 IDR 一起输出，还受到 `EncodeParameterSets` 调用、SPS/PPS ID 策略和编码器版本实现影响。应用应按 NAL 类型识别，而不是只按帧序号猜测。

### 14.6 可以直接把 `pDst` 交给下一层长期保存吗？

不建议。`pDst` 由解码器内部管理，下一次解码可能复用或改变其内容。需要跨线程、异步渲染或长期缓存时复制图像。

### 14.7 Annex-B 可以直接放进 MP4 吗？

通常不可以直接当作 MP4 sample 的最终格式。Annex-B 使用起始码，ISO BMFF 常使用长度前缀和独立的 AVCDecoderConfigurationRecord。封装层需要完成格式转换和参数集合提取。

### 14.8 parse-only 初始化后可以调用 `DecodeFrame2` 吗？

不可以。源码明确检查 `bParseOnly`，parse-only 上下文应调用 `DecodeParser`，普通解码上下文应调用 `DecodeFrame2` 或 `DecodeFrameNoDelay`。

## 15. 总结

OpenH264 的基本帧流可以归纳为八个关键点：

1. `ISVCEncoder` 和 `ISVCDecoder` 都有清晰的创建、初始化、处理、反初始化和销毁生命周期。
2. 编码器从 `SSourcePicture` 接收 I420 输入，从 `SFrameBSInfo` 返回帧级输出。
3. `SFrameBSInfo` 下面有多个 `SLayerBSInfo`，每个 layer 用 `pBsBuf + pNalLengthInByte[]` 表示多个连续 NALU。
4. NALU 的类型可以通过 NAL header 识别，SPS 是 7，PPS 是 8，IDR slice 是 5，普通 slice 是 1。
5. PPS 通过 `iSpsId` 引用 SPS，参数集合决定解码器如何解释后续 slice。
6. `DecodeFrameNoDelay` 和 `DecodeFrame2` 返回状态，`SBufferInfo::iBufferStatus` 决定当前是否真的得到一帧 YUV。
7. `DecodeParser` 只在 `bParseOnly=true` 的上下文中使用，它仍然会解析 NAL、参数集合和访问单元边界。
8. 当前研究环境完成了公共头文件加动态库烟测，但 `.research/openh264` 的 partial clone 缺少完整工作树，因此没有把 `make` 失败伪装成源码回归结果。

## 16. 参考依据

- [OpenH264 commit `d6f1960cdd746f6dc2702d90a4162d483b932782`](https://github.com/cisco/openh264/commit/d6f1960cdd746f6dc2702d90a4162d483b932782)
- [`codec_api.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/api/wels/codec_api.h)
- [`codec_app_def.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/api/wels/codec_app_def.h)
- [`codec_def.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/api/wels/codec_def.h)
- [`welsEncoderExt.cpp`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/encoder/plus/src/welsEncoderExt.cpp)
- [`welsDecoderExt.cpp`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/plus/src/welsDecoderExt.cpp)
- [`parameter_sets.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/core/inc/parameter_sets.h)
- [`nalu.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/core/inc/nalu.h)
- [`au_parser.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/decoder/core/inc/au_parser.h)
- [`nal_encap.h`](https://github.com/cisco/openh264/blob/d6f1960cdd746f6dc2702d90a4162d483b932782/codec/encoder/core/inc/nal_encap.h)
- [H.264/AVC 基本概念与 Annex-B 码流说明](https://www.itu.int/rec/T-REC-H.264)
