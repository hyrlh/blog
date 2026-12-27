---
title: x265 API、参数配置与 HEVC 编码流水线
date: 2026-12-28 00:35:00
tags:
  - x265
  - HEVC
  - 编码器
  - CMake
  - 源码分析
categories:
  - x265
comments: true
---
本文从 x265 的 C API 和 `Encoder` 实现出发，分析参数复制、profile/tier/level 校验、VPS/SPS/PPS 生成、输入帧排队、NAL 输出、flush、重配置和多位深 API 分派。重点放在编码器的工程边界，CTU 划分、帧内帧间搜索、SAO、WPP 和 SIMD 会继续拆成独立专题。

源码基线为 x265 commit `b81f650e21e8aacbe6a9ad04ce14aefc05b932c6`。主要文件：

- `source/x265.h`
- `source/encoder/api.cpp`
- `source/encoder/encoder.cpp`
- `source/encoder/encoder.h`
- `source/encoder/frameencoder.cpp`
- `source/encoder/framefilter.cpp`
- `source/encoder/ratecontrol.cpp`
- `source/encoder/slicetype.cpp`

## 1. API 生命周期

x265 的典型调用顺序：

```cpp
x265_param* param = x265_param_alloc();
x265_param_default_preset(param, "medium", "zerolatency");
param->sourceWidth = width;
param->sourceHeight = height;
param->fpsNum = 30;
param->fpsDenom = 1;

x265_encoder* enc = x265_encoder_open(param);
x265_nal* headers = nullptr;
uint32_t header_count = 0;
x265_encoder_headers(enc, &headers, &header_count);

// 循环 x265_encoder_encode(enc, ...)
// 输入结束后用 pic_in = nullptr flush

x265_encoder_close(enc);
x265_param_free(param);
```

`x265_encoder` 是不透明句柄。`x265_nal::payload` 在下一次 `x265_encoder_encode` 前有效，异步发送必须复制数据。

## 2. 多位深和 API 分派

x265 支持 8、10、12 bit 构建。`source/encoder/api.cpp` 在 `x265_encoder_open` 入口检查编译时 `X265_DEPTH` 与当前构建是否一致。多位深打包时，外部 API 可能通过不同 namespace 的 `x265_api` 选择对应实现。

这意味着：

- 头文件中的参数类型相同，不代表所有位深实现可以混用。
- 二进制包需要明确导出哪个 bit-depth API。
- 10/12 bit 输入的像素类型、色彩空间和下游封装必须匹配。

## 3. `x265_encoder_open` 的初始化链

源码在 open 阶段依次完成：

1. 创建 `Encoder` 对象。
2. 为基础参数、最新参数和 zone 参数分配三份 `x265_param`。
3. 使用默认值初始化，再复制用户参数。
4. 记录版本和 build info。
5. 配置可选的 zone 与 zonefile。
6. 初始化 SIMD/primitives。
7. 执行 `x265_check_params`。
8. 应用 fast first pass 等参数变换。
9. 调用 `Encoder::configure` 推导线程、CTU、参考帧和内部资源。
10. 调用 level/profile/tier 校验和推导。
11. 创建编码器内部结构和线程。
12. 初始化 CSV 日志和最新配置副本。

配置失败可能来自：

- 输入色彩空间和位深不兼容。
- profile/tier/level 约束不满足。
- 参考帧、B 帧、CTU 或 VBV 组合超出级别限制。
- NUMA、线程或 SIMD 初始化失败。
- CSV 日志路径不可写。

## 4. Profile、Tier、Level 不是只写入 VPS

`Encoder::configure` 和 `enforceLevel` 会根据分辨率、帧率、码率、参考帧和 DPB 需求检查 HEVC level。`determineLevel` 把推导结果写入 VPS 的 PTL 信息。

工程排查应同时查看：

```text
用户参数
  ↔ x265_param 经过 configure 后的值
  ↔ VPS profile/tier/level
  ↔ SPS 的分辨率、bit depth、chroma format
  ↔ 封装器和解码器能力
```

只看 CLI 参数而不看实际生成的 VPS/SPS，无法确认码流是否符合目标设备约束。

## 5. `x265_encoder_headers`

headers API 通过 `Encoder::getStreamHeaders` 生成 VPS、SPS、PPS 以及必要的前缀 SEI。返回的 NAL 列表属于编码器内部缓冲，下一次 encode 后可能被覆盖。

是否在每个关键帧重复 headers，取决于 `bRepeatHeaders` 等配置和封装器策略：

- Annex-B 裸流常在序列开始或关键帧附近携带 VPS/SPS/PPS。
- MP4/HEVC 通常把参数集写入 `hvcC`，样本中使用长度前缀。
- RTP/HEVC 需要按 packetization mode 拆分 NAL，并保持参数集可获得。

## 6. 输入帧和输出帧的异步关系

`x265_encoder_encode` 接收 `x265_picture* pic_in`，也允许传入空指针表示 flush。编码器内部可能积累：

- lookahead 帧。
- B 帧重排队列。
- frame encoder 线程中的工作项。
- WPP 或 slice 任务。
- ratecontrol 和 VBV 状态。

因此一次 encode 调用可能返回 0 个 NAL，也可能在一次调用中返回多个 NAL。调用者必须根据返回值、`pi_nal` 和 delayed 状态处理，而不能假设一进一出。

## 7. Encoder、FrameEncoder 和 FrameFilter 的分工

x265 的编码主线可以抽象为：

```text
x265_encoder_encode
  ↓
Encoder 输入队列 / lookahead
  ↓
帧类型、场景切换和参考计划
  ↓
FrameEncoder
  ├─ CTU 分析和搜索
  ├─ 熵编码
  ├─ deblock / SAO
  └─ slice / NAL 输出
  ↓
FrameFilter 与帧级后处理
  ↓
x265_nal 列表
```

`FrameEncoder` 负责一帧的主要编码任务，`FrameFilter` 处理去块、SAO 等帧内流水线阶段。线程同步和行级并行会让编码阶段交错执行，但 API 对调用者仍表现为一个编码句柄。

## 8. Lookahead、GOP 和参考关系

x265 的 lookahead 会影响：

- I/P/B 帧类型。
- scenecut。
- B-pyramid。
- reference picture set。
- VBV 和码率控制。
- open GOP 与 random access。

增加 lookahead 通常提高帧类型决策质量，却会增加延迟和内存。`zerolatency` 取向的参数会减少 B 帧和 lookahead，但可能降低压缩率。

HEVC 的参考关系不仅是简单的前一帧。RPS、B 帧、open GOP 和 CRA/IDR 会影响解码器需要保留的 DPB 内容。工程上需要同时确认输出 NAL 类型、POC 和封装器 DTS/PTS。

## 9. 编码、flush 和 delayed pictures

输入结束后：

```cpp
while (x265_encoder_encode(enc, &nal, &nal_count,
                           nullptr, &pic_out) > 0) {
    for (uint32_t i = 0; i < nal_count; ++i) {
        write_nal(nal[i]);
    }
}
```

具体返回值和 flush 结束条件应结合当前 API 文档和版本验证。编码器还可能在结束阶段生成 EOS/EOB NAL，是否启用受参数影响。

不要把 `nal_count == 0` 直接当作完成。编码器可能暂时没有产出，但仍有 delayed picture 或线程任务。

## 10. 运行时重配置

`x265_encoder_reconfig` 会比较新旧参数，并区分：

- 可以在线重配置的码率控制参数。
- 需要异步处理的参数。
- 会影响 headers、scaling list 或 profile 的参数。
- `bRepeatHeaders` 关闭时不能安全改变某些 scaling list。

源码会保存最新参数副本，重配置失败时恢复旧参数。生产系统应记录返回值和实际生效时间，不能假设调用成功就立即改变当前帧。

## 11. zones 和多段配置

zone 可以按帧区间改变码率或复杂度。x265 在 open 阶段为 zone 配置分配参数和相对复杂度数组，并在编码过程中根据 frame number 切换。

zone 与在线 reconfig 叠加时，参数来源可能包括：

```text
基础 param
  + latestParam
  + zoneParam
  + 当前帧 zone
  + reconfig 状态
```

调试“某段视频 QP 突变”时，应把 zone、场景切换、VBV 和手动 reconfig 一起纳入日志。

## 12. 线程、NUMA 和性能边界

x265 的性能受以下因素共同影响：

- frame threads。
- WPP 和 slice 并行。
- lookahead threads。
- NUMA 分区。
- SIMD primitives。
- CTU 大小、搜索范围和参考帧数量。
- bit depth 与像素格式。

增加线程不一定线性提速。线程同步、内存带宽、跨 NUMA 访问、WPP 行依赖和 ratecontrol 串行阶段都可能形成瓶颈。性能测试应记录 preset、分辨率、帧率、位深、线程参数、CPU 型号和输出码率。

## 13. 源码验证命令

```bash
cd .research/x265

# C API open、headers、encode、stats
git show b81f650e21e8aacbe6a9ad04ce14aefc05b932c6:source/encoder/api.cpp | \
  grep -n -E 'x265_encoder_open|x265_encoder_headers|x265_encoder_encode|x265_encoder_get_stats'

# 编码器对象和帧线程
git show b81f650e21e8aacbe6a9ad04ce14aefc05b932c6:source/encoder/encoder.h

# CMake 构建入口
git show b81f650e21e8aacbe6a9ad04ce14aefc05b932c6:source/CMakeLists.txt
```

仓库中的 `doc/reST/api.rst`、`doc/reST/cli.rst`、`doc/reST/threading.rst` 可与源码对照阅读。文档描述的是公共行为，源码用于确认内部队列和状态变化。

## 14. 工程选型和常见误区

### 14.1 把 x265 当作同步函数

API 调用可能只把图片送入内部队列。实时服务需要监控 delayed picture、输出时间戳和编码线程队列。

### 14.2 只修改 bitrate，不检查 level/VBV

码率改变可能影响 VBV 和 level 约束。生产中要同时检查输出 headers、瞬时码率和设备解码能力。

### 14.3 直接保存 `x265_nal::payload`

payload 生命周期受下一次 encode 影响。跨线程发送必须复制。

### 14.4 以 preset 比较所有性能

preset 同时改变搜索、参考、lookahead、线程和分析深度。性能比较必须固定输入、封装、位深、线程和质量指标。

## 15. 版本与验证范围

本文基于 x265 commit `b81f650e21e8aacbe6a9ad04ce14aefc05b932c6`。文章重点是 API 与源码结构，不把某个发行包的默认 preset、编译选项或 SVT-HEVC 分支行为扩展到所有构建。

已完成静态分析：

- `x265_encoder_open` 的参数复制、校验、configure 和 create。
- headers 生成路径。
- encode 输入、输出、flush 和 stats 路径。
- reconfig、zones、多位深和线程边界。

未在本文运行完整 x265 构建和样本编码。后续实践篇补充 CMake 构建、YUV 输入、Annex-B/length-prefix 转换、VMAF/PSNR 测试和 preset 对比。

## 16. 总结

1. x265 公共 API 以不透明 `x265_encoder` 管理内部 Encoder、队列和线程。
2. open 阶段会复制参数、检查 profile/tier/level、初始化 primitives、创建内部线程和日志。
3. headers 输出 VPS/SPS/PPS，NAL payload 只能在下一次 encode 前使用或复制。
4. lookahead、GOP、RPS、VBV、frame threads 和 WPP 共同决定延迟与压缩效率。
5. encode 可能暂时没有输出，flush 需要持续调用直到 delayed picture 清空。
6. 在线 reconfig、zones 和多位深会改变配置边界，必须记录实际构建和运行环境。
