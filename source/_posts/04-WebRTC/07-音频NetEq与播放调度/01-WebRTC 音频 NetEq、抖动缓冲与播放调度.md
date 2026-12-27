---
title: WebRTC 音频 NetEq、抖动缓冲与播放调度
date: 2026-12-28 00:55:00
tags:
  - WebRTC
  - NetEq
  - 音频抖动缓冲
  - PLC
  - 音视频同步
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文从 WebRTC `NetEqImpl` 源码分析音频 RTP 包进入抖动缓冲、解码、丢包隐藏、时间伸缩、舒适噪声和 10 ms 播放输出的过程。它补上视频 RTP-NTP 专题中的音频侧边界，说明音频同步并不只是“按 RTP timestamp 播放”，还包含动态 target delay、packet buffer、sync buffer 和播放操作决策。

源码基线为 WebRTC commit `bec03ed3519f28e587be0ba6119a2c153185cf72`。主要证据来自：

- `modules/audio_coding/neteq/neteq_impl.h`
- `modules/audio_coding/neteq/neteq_impl.cc`
- `modules/audio_coding/neteq/decision_logic.cc`
- `modules/audio_coding/neteq/delay_manager.cc`
- `modules/audio_coding/neteq/packet_buffer.cc`
- `modules/audio_coding/neteq/sync_buffer.cc`
- `modules/audio_coding/neteq/normal.cc`
- `modules/audio_coding/neteq/expand.cc`
- `api/neteq/neteq_controller.h`

## 1. 文章定位

### 学习目标

读完后应能回答：

1. `InsertPacket` 如何处理 RTP header、RED、DTMF、CNG 和 codec payload。
2. `GetAudio` 为什么固定以 10 ms 为一次播放决策。
3. NetEq 如何在 normal、expand、accelerate、preemptive expand、merge 和 CNG 之间选择。
4. packet buffer、sync buffer 和 target delay 分别保存什么。
5. 丢包隐藏 PLC 如何与后续迟到包合并。
6. 如何用 NetEq 统计和操作状态排查音频卡顿、延迟增大和音视频不同步。

### 覆盖边界

本文聚焦 NetEq 的缓冲与播放调度。具体 Opus、G.711、RED payload 格式、音频设备时钟和完整 A/V render synchronizer 继续拆分。NetEq 的 PLC 质量还取决于具体 decoder 和输入音频内容，不能只从调度代码推断最终主观质量。

## 2. NetEq 在接收链路中的位置

```text
RTP packet
  ↓ RTPHeader + payload
NetEqImpl::InsertPacket
  ├─ timestamp scaling
  ├─ RED split
  ├─ DTMF/CNG handling
  ├─ codec payload parse
  └─ PacketBuffer
          ↓
NetEqController / DelayManager
          ↓ every 10 ms
NetEqImpl::GetAudio
  ├─ decode normal packet
  ├─ PLC expand
  ├─ accelerate / preemptive expand
  ├─ merge late packet
  └─ SyncBuffer
          ↓
AudioFrame / audio device playout
```

NetEq 的目标是让输出节奏稳定，即使网络包以抖动、乱序和丢失方式到达。它不负责把音频送到声卡，也不直接控制视频渲染，但它提供播放 timestamp、buffer delay 和操作状态给上层同步和统计模块。

## 3. `NetEqImpl` 的依赖组件

`NetEqImpl::Dependencies` 默认创建：

- `TickTimer`：以播放周期推进内部时间。
- `StatisticsCalculator`：记录解码、PLC、抖动和操作统计。
- `DecoderDatabase`：PayloadType 到音频 decoder 的映射。
- `DtmfBuffer` 与 tone generator。
- `PacketBuffer`：保存已解析的音频包。
- `NetEqController`：根据 buffer、delay 和网络样本选择操作。
- `RedPayloadSplitter`：解析 RTP RED。
- `TimestampScaler`：在 RTP timestamp 与内部采样域之间转换。
- `Expand/Accelerate/PreemptiveExpand` factories。

这些组件不是独立插件。替换 `PacketBuffer` 或 controller 可能需要同步调整统计和 timestamp scaler，否则 `NetEqImpl` 的状态不再一致。

## 4. `InsertPacket` 的输入路径

### 4.1 基本校验和 packet 构造

`InsertPacket` 首先拒绝空 payload，并记录收到包统计。随后把 RTP header 的 payload type、sequence number 和 timestamp 复制到内部 `Packet`。

```text
RTPHeader
  → payload_type
  → sequence_number
  → timestamp
  → payload
  → RtpPacketInfo(receive_time)
```

如果是首包，NetEq 会重置 timestamp scaler，并根据首包重新初始化部分 codec、packet buffer、DTMF buffer 和 sync buffer 状态。

### 4.2 timestamp scaling

不同 codec 的 RTP clock rate 可能不同。`TimestampScaler` 在 decoder database 的帮助下把 RTP timestamp 转换到 NetEq 内部统一采样域。RED payload 在拆分前后各有一次相关处理，因为 RED 内部可能携带不同 timestamp 的多个音频块。

同步排查时要区分：

- RTP header 原始 timestamp。
- RED block timestamp。
- NetEq internal timestamp。
- `AudioFrame.timestamp_`。
- 声卡实际播放时间。

直接比较原始 RTP timestamp 和声卡时间会得到错误结论。

### 4.3 RED、DTMF 和 CNG

如果 payload type 是 RED，`RedPayloadSplitter` 把多个 block 拆成内部 packet，并限制可接受的主数据、DTMF 和 comfort noise 类型。

DTMF 包不会进入语音 decoder，而是解析后放入 `DtmfBuffer`，播放阶段由 tone generator 生成音频。

舒适噪声包可能走两条路径：

- RFC 3389 CNG，由 `ComfortNoise` 生成。
- codec internal CNG，由具体 decoder 在没有语音包时生成。

### 4.4 decoder payload parse

对普通语音包，`DecoderDatabase` 找到对应 decoder，调用 `ParsePayload`。一个 RTP packet 可能被解析成多个内部 `AudioDecoder::ParseResult`，每个结果带有自己的 timestamp、frame 和优先级。

如果 payload type 没有对应 decoder，`InsertPacket` 返回失败。生产日志需要同时打印 payload type 和当前 codec map，因为“网络包到达”不等于“NetEq 能够解码”。

## 5. PacketBuffer 与 target delay

### 5.1 PacketBuffer

NetEq 的音频 `PacketBuffer` 保存已经解析的音频 frame，按 sequence number 和 timestamp 组织。它需要处理：

- 乱序包。
- 重复包。
- RED 拆分后的多个 timestamp。
- 迟到包。
- 同一 timestamp 的多包 frame。
- 包间空洞。

`PacketBuffer` 的容量限制和 `max_packets_in_buffer` 会影响长期延迟。容量过小会更早丢弃旧包，容量过大则可能让网络异常时延迟不断堆积。

### 5.2 Target delay

`NetEqController` 根据 packet buffer level、延迟管理器和网络峰值估计 target delay。它不是简单取当前 buffer 长度，而是带有平滑、峰值和最小/最大 delay 约束。

NetEq 对外提供：

```cpp
TargetDelayMs()
FilteredCurrentDelayMs()
NetworkStatistics()
```

`FilteredCurrentDelayMs` 还会把 sync buffer 未来音频长度加到 packet buffer level 中，因此它比单独统计 RTP 包数量更接近实际播放延迟。

## 6. `GetAudio` 的 10 ms 周期

`NetEqImpl` 的默认输出块是 10 ms：

```cpp
static const int kOutputSizeMs = 10;
```

构造时根据采样率计算 `output_size_samples_`，例如 48 kHz 下每次输出 480 个 samples per channel。`decoder_frame_length_` 默认是 20 ms，用于 decoder frame 和 jitter buffer 统计。

每次 `GetAudio`：

1. 推进 `TickTimer`。
2. 检查 muted state。
3. 调用 `GetDecision` 选择操作。
4. 按 operation 解码、PLC 或时间伸缩。
5. 把结果写入 `SyncBuffer`。
6. 从 `SyncBuffer` 取出 10 ms 到 `AudioFrame`。
7. 更新 playout timestamp、stats 和 operation state。

固定输出周期让声卡和上层音频 pipeline 获得稳定节奏，网络包到达时间只影响缓冲和操作选择。

## 7. 播放操作状态机

NetEq 的主要 operation 包括：

| Operation | 作用 |
| --- | --- |
| Normal | 取出下一组语音包并解码 |
| Merge | 迟到语音与已有 PLC/音频缓冲合并 |
| Expand | 无可用包时执行 PLC 或噪声扩展 |
| Accelerate | 缓冲过多时压缩播放时间 |
| PreemptiveExpand | 缓冲偏少时提前拉长输出，降低后续 underrun 风险 |
| RFC3389 CNG | 使用舒适噪声参数生成输出 |
| Codec internal CNG | 调用 decoder 内部 CNG |
| DTMF | 生成按键音 |

### 7.1 Normal

当 packet buffer 中存在与当前 playout timestamp 连续的音频包，controller 选择 normal。`Decode` 调用具体 decoder，`DoNormal` 把解码样本写入 sync buffer。

### 7.2 Expand 和 PLC

当没有可用的下一包，或者包时间戳明显晚于当前播放点，controller 选择 expand。NetEq 可能：

- 调用 codec PLC。
- 调用通用 `Expand`。
- 生成 CNG。
- 在 muted state 下输出静音。

PLC 产生的样本会进入 sync buffer，等待迟到包到达后通过 merge 连接。

### 7.3 Merge

迟到包不能简单覆盖已经播放的 PLC。`DoMerge` 会把解码的真实语音与已有 sync buffer 内容合并，尽量减少能量和波形突变。merge 的质量取决于 PLC 产生的历史长度和 decoder 的 frame 边界。

### 7.4 Accelerate 与 Preemptive Expand

当 packet buffer 过多，accelerate 会略微压缩播放内容，降低未来 delay。它不是删除一个 RTP packet，而是改变音频样本的播放长度。

当 buffer 偏少，preemptive expand 会略微拉长输出，争取在下一个包到达前保持连续。两者都可能被 `allow_time_stretching` 配置关闭。

## 8. SyncBuffer 的作用

`SyncBuffer` 不是普通 packet queue，它保存即将播放的 PCM 样本和内部时间线。它承担：

- 拼接 normal、PLC、CNG 和 time-stretch 输出。
- 维护 `end_timestamp`。
- 为 merge 和 expand 提供历史样本。
- 向 `AudioFrame` 提取固定 10 ms。
- 计算 future length。

因此，音频延迟应同时观察 packet buffer 和 sync buffer。packet buffer 为空时，sync buffer 可能仍有未来样本，不能立即判断 underrun。

## 9. PayloadType 切换和 Flush

`MaybeChangePayloadType` 识别 speech codec、CNG 和 DTMF 的变化。改变语音 codec 或不兼容的 CNG sample rate 时，NetEq 会清理部分状态并重新配置 decoder。

`FlushBuffers` 会：

1. 清空 packet buffer。
2. 清空 sync buffer。
3. 调整 expand overlap。
4. 设置 `first_packet_ = true`，等待新 codec/首包重新建立时间线。

SSRC 切换、通话重建或切换音频流时，如果只清理 packet buffer 而不清理 sync buffer，可能造成旧流 PCM 和新流 PCM 交叉。

## 10. 与视频同步的连接

NetEq 可以提供：

- 当前 playout RTP timestamp。
- 当前输出采样率。
- target delay 和 current delay。
- 当前 operation。
- network statistics。

视频接收端则通过 RTP/NTP、capture time 和 frame timing 估计视频播放时间。上层 A/V sync 需要把音频 playout timestamp 映射到本地 render clock，再与视频 render timestamp 比较。

```text
音频 RTP timestamp
  → NetEq internal timestamp
  → SyncBuffer
  → AudioFrame.timestamp_
  → 音频设备播放时钟

视频 RTP/NTP/capture time
  → jitter/frame buffer
  → video render timestamp

两条链路在 render scheduler 汇合
```

NetEq target delay 变化会导致音频播放时钟相对网络时间前移或后移。A/V sync 诊断不能只看视频 SR 或单独看音频 packet loss。

## 11. 网络统计和排错

### 11.1 常用状态

```cpp
NetEqNetworkStatistics stats;
neteq->NetworkStatistics(&stats);

NetEqOperationsAndState state = neteq->GetOperationsAndState();
```

建议记录：

- `current_buffer_size_ms`。
- `preferred_buffer_size_ms`。
- `jitter_peaks_found`。
- PLC、accelerate、preemptive expand 次数。
- `next_packet_available`。
- 当前 decoder format。
- `GetPlayoutTimestamp()`。

### 11.2 音频卡顿

排查路径：

1. `InsertPacket` 是否持续失败。
2. payload type 是否能找到 decoder。
3. packet buffer 是否频繁为空。
4. target delay 是否过低或突然下降。
5. expand/PLC 是否连续触发。
6. `SyncBuffer` 是否已经耗尽。
7. 音频设备是否以正确采样率消费 `AudioFrame`。

### 11.3 音频延迟持续升高

检查：

1. packet buffer 是否因网络排队持续增长。
2. DelayManager 是否检测到 jitter peak。
3. accelerate 是否被禁用。
4. 最大 delay 是否设置过大。
5. 声卡消费速率是否低于采样率。
6. RTP timestamp scaling 是否错误导致时间线膨胀。

### 11.4 音视频不同步

同时采集：

```text
音频 GetPlayoutTimestamp
音频 TargetDelayMs / FilteredCurrentDelayMs
视频 RemoteNtpTimeEstimator offset
视频 render timestamp
音视频设备实际播放时间
```

只看 RTP sequence number 或 RTCP SR 到达时间无法定位 render 端偏移。

## 12. 验证命令

```bash
cd .research/webrtc

# NetEq 主路径
git show bec03ed3519f28e587be0ba6119a2c153185cf72:modules/audio_coding/neteq/neteq_impl.cc | \
  grep -n -E 'NetEqImpl::InsertPacket|NetEqImpl::GetAudio|FlushBuffers|DoExpand|DoAccelerate|DoMerge'

# 延迟管理和决策
git show bec03ed3519f28e587be0ba6119a2c153185cf72:modules/audio_coding/neteq/decision_logic.cc
git show bec03ed3519f28e587be0ba6119a2c153185cf72:modules/audio_coding/neteq/delay_manager.cc

# 单元测试
git ls-tree -r --name-only bec03ed3519f28e587be0ba6119a2c153185cf72 | grep 'modules/audio_coding/neteq/.*unittest'
```

建议实验：构造固定 20 ms 音频帧，按正常、乱序、丢包、突发丢包和延迟恢复五种网络序列送入 NetEq，记录每次 `GetAudio` 的 operation、buffer size 和 playout timestamp。

## 13. 版本与实现边界

本文基于指定 WebRTC 快照。NetEq 的 target delay、操作阈值、PLC 选择和 field trial 可能随版本变化。不同音频 decoder 也可能提供不同的 codec PLC 和 CNG 行为。

本文已静态分析 `NetEqImpl`、PacketBuffer、SyncBuffer 和决策接口，未运行完整 WebRTC 音频测试、声卡回环和主观 MOS 实验。后续实践篇应补充网络仿真、NetEq simulator、音频设备时钟和 A/V render scheduler 的联合验证。

## 14. 总结

1. NetEq 接收的是 RTP packet，但输出的是固定 10 ms PCM 播放块。
2. `InsertPacket` 负责 timestamp scaling、RED/DTMF/CNG 处理和 decoder payload parse。
3. `NetEqController` 根据 packet buffer、delay 和网络峰值选择 normal、PLC、time stretch 或 CNG。
4. PacketBuffer 保存待解码包，SyncBuffer 保存即将播放的 PCM 和时间线。
5. 迟到包通过 merge 与先前 PLC 输出衔接，不能简单覆盖已经生成的样本。
6. 完整音视频同步必须把 NetEq playout timestamp、视频 RTP/NTP/capture time 和设备时钟放在同一条诊断链路中。
