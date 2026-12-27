---
title: WebRTC 视频 PacketBuffer、FrameBuffer 与可解码帧调度
date: 2026-12-28 00:05:00
tags:
  - WebRTC
  - PacketBuffer
  - FrameBuffer
  - Jitter Buffer
  - 视频解码
  - 源码分析
categories:
  - WebRTC
comments: true
---
本文分析 WebRTC 视频接收端从 RTP 包到可解码帧的两级缓冲。第一级 `PacketBuffer` 负责按 RTP sequence number 收包、判断一帧是否完整并处理 padding。第二级 `FrameBuffer` 负责按 frame ID 和 temporal unit 组织编码帧，传播参考帧连续性，并只把已经满足依赖的帧交给解码器。

源码基线为 WebRTC commit `bec03ed3519f28e587be0ba6119a2c153185cf72`。主要证据来自：

- `modules/video_coding/packet_buffer.h`
- `modules/video_coding/packet_buffer.cc`
- `api/video/frame_buffer.h`
- `api/video/frame_buffer.cc`
- `video/rtp_video_stream_receiver2.cc`
- `modules/video_coding/rtp_frame_reference_finder.cc`

## 1. 两级缓冲解决不同问题

```text
RTP packet
  ↓ sequence number 连续性
PacketBuffer
  ↓ 完整 RTP frame
RtpFrameReferenceFinder
  ↓ frame ID / codec reference
FrameBuffer
  ↓ 可解码 temporal unit
解码调度器
```

`PacketBuffer` 关注网络包是否收齐，`FrameBuffer` 关注帧之间的参考依赖是否满足。一个 RTP frame 的所有包都收齐，仍然可能因为参考帧没有解码而不能立即交给解码器。

## 2. PacketBuffer 的数据结构

`PacketBuffer::Packet` 包含：

- RTP sequence number 的展开值 `int64_t sequence_number`。
- RTP timestamp。
- payload type 和视频 codec header。
- `is_first_packet_in_frame`、`is_last_packet_in_frame`。
- `continuous`，表示前序包已在缓冲区连续存在。
- `times_nacked`，记录该包经历过的 NACK 次数。
- RTP packet info 和 payload。

缓冲区本身使用固定大小的环形数组，大小必须是 2 的幂。索引通过：

```cpp
index = sequence_number & (buffer_size - 1);
```

这让序列号回绕和快速查找可以在常数时间内处理，但也要求实现额外检查槽位中保存的序列号，不能只看数组索引。

## 3. 插入 RTP 包的状态机

### 3.1 第一个包和大幅回退

第一个包到达时，`first_seq_num_` 设置为它的序列号。后续如果收到更小的 sequence number：

- 若此前已经清理到该位置，说明它是过期包，直接丢弃。
- 若回退距离超过缓冲区一半，认为发生了大的序列号跳变，清空 buffer 并把新包作为起点。
- 否则调整 `first_seq_num_`，允许有限乱序插入。

这个逻辑把正常乱序和 SSRC 重启、序列号回绕后的大跳变区分开。

### 3.2 重复包和扩容

如果环形槽位已有同一个 sequence number，包被视为重复包并丢弃。如果槽位有其他序列号，PacketBuffer 会尝试把容量扩大到两倍，直到达到 `max_size_`。

扩容后，所有现存包按照新容量重新计算索引。达到最大容量仍然无法插入时，PacketBuffer 会清空自身并返回 `buffer_cleared=true`。上层收到这个标志后应请求关键帧，因为继续保留不连续的旧包已经无法可靠组帧。

### 3.3 缺口集合

`UpdateMissingPackets` 维护 `missing_packets_`：

- 新序列号比 `newest_inserted_seq_num_` 大时，把中间序列号加入缺口集合。
- 收到缺失序列号时，从集合删除。
- 对大序列号跳跃设置最大缺口年龄，避免一次异常跳跃生成过多无意义条目。

这个集合用于组帧连续性和调试。真正的 RTCP NACK 由 `NackRequester` 管理，不能把 `PacketBuffer::missing_packets_` 直接当作发送反馈列表。

## 4. FindFrames 如何判断 RTP frame 完整

`FindFrames` 从候选 sequence number 开始向后扫描：

1. 如果中间是已经接收的 padding，继续向后。
2. 如果当前包不存在，或者和前包的 timestamp 不一致，停止连续性判断。
3. 如果当前包标记为一帧首包，或者前包已经 `continuous=true`，则当前包可以成为连续链的一部分。
4. 遇到 `is_last_packet_in_frame` 后，向前回溯到帧首包。
5. 把整帧包从环形数组取出，修正首尾标记，返回给上层。

```text
packet A(first)
packet B
packet C(last)
    ↓
A、B、C 连续且 timestamp 相同
    ↓
返回完整 frame 的 packet vector
```

### 4.1 H.264 的特殊边界

H.264 某些 RTP 分片场景没有可靠的 frame-begin 标志。源码会按相同 RTP timestamp 向前回溯，并根据 SPS、PPS、IDR 判断关键帧。可选配置 `sps_pps_idr_is_h264_keyframe_` 要求同一帧同时观察到 SPS、PPS 和 IDR，避免只看到 IDR 就误判为可独立解码关键帧。

因此，`is_last_packet_in_frame` 仅表示 RTP 层面的最后分片到达，不等同于 H.264 码流已经具备独立解码所需的参数集。

### 4.2 Padding 参与连续性

`InsertPadding` 不生成媒体 payload，但会把序列号放入 `received_padding_`，并再次调用 `FindFrames`。这样，RTP padding 可以填补 sequence number 连续性，防止 PacketBuffer 因为无 payload 的包而误认为媒体帧缺包。

## 5. 清理策略和关键帧请求

`ClearTo(seq_num)` 会删除该序列号之前的包，更新 `first_seq_num_`、`missing_packets_` 和 padding 集合。视频帧已经交给更高层或确认解码后，调用清理可以避免环形缓冲长期占用。

当 buffer 达到最大容量仍无法容纳新包时，`InsertPacket`：

```text
清空 PacketBuffer
    ↓
InsertResult.buffer_cleared = true
    ↓
上层请求关键帧
```

这是一种恢复边界。它优先恢复未来可解码的视频，而不是继续保留无法连接的旧 frame。

## 6. RtpVideoStreamReceiver2 的组帧路径

`RtpVideoStreamReceiver2` 在完成 depacketize 后：

1. 展开 sequence number。
2. 把 RTP packet 和视频 header 包装成 `PacketBuffer::Packet`。
3. 把 `times_nacked` 写入 packet 元数据。
4. 调用 `packet_buffer_.InsertPacket` 或 H.26x 专用 packet buffer。
5. 处理返回的完整 packet 集合。
6. 把完整 frame 送入 `RtpFrameReferenceFinder`。

NACK 模块在 packet 进入 PacketBuffer 前就会获知到达事件。因此，即使包因为解析失败、SFrame 等待或后续丢弃，NACK 状态仍能反映网络层已经收到该序列号。这可以避免同一个包既被网络层视为已到达，又被反馈层重复请求。

## 7. FrameBuffer 的核心模型

`FrameBuffer` 的高层定义是：按 frame ID 排序，并按 RTP timestamp 把帧组织成 temporal unit。每个帧只能引用更早的帧，且不能有重复引用。

内部主要状态包括：

- `frames_`：frame ID 到 `FrameInfo` 的有序映射。
- `continuous`：该帧引用的所有前序帧是否间接可达。
- `next_decodable_temporal_unit_`：当前可解码 temporal unit 的首尾帧。
- `decoded_frame_history_`：已经解码过的 frame ID 历史。
- `last_continuous_frame_id_`：最后一个连续帧。
- `num_dropped_frames_`：被丢弃的帧数量。

### 7.1 InsertFrame 的接受条件

插入帧时，FrameBuffer 会拒绝：

- 重复 frame ID。
- 已经在 decoded history 中的帧。
- 引用非法或向前引用的帧。
- buffer 已满且新帧不是关键帧。

当 buffer 满时保留关键帧的策略，目标是让解码器尽快建立新的参考起点。具体实现仍受 field trial 和版本影响。

### 7.2 连续性传播

`IsContinuous` 检查当前帧的所有 reference frame 是否已经连续或已解码。`PropagateContinuity` 会把连续性向后传播到依赖它的帧。

```text
关键帧 F100
   ↓ reference
F101
   ↓ reference
F102
```

当 F100 被标记为连续后，F101 可能变为连续，随后 F102 也可能变为连续。这个过程不是简单按 frame ID 递增，因为 B 帧、可伸缩视频和不同 temporal layer 可能形成更复杂的引用图。

### 7.3 Temporal unit 的可解码边界

`FindNextAndLastDecodableTemporalUnit` 会查找下一组可解码 temporal unit。`ExtractNextDecodableTemporalUnit` 取出该组帧并更新 decoded history。

可解码条件包含两个层面：

- temporal unit 外部的引用帧已经解码或连续可达。
- 该 temporal unit 内部按 frame ID 排序后可以形成完整解码顺序。

因此，FrameBuffer 的输出单位不一定是单个 frame，而可能是一组相同 RTP timestamp 的帧。

## 8. 丢包、恢复和帧调度的交互

```text
缺少 seq=N+1
    ↓
PacketBuffer 不生成完整 frame
    ↓
NackRequester 请求 N+1
    ↓
RTX/FEC 恢复 N+1
    ↓
PacketBuffer 重新组帧
    ↓
FrameReferenceFinder 检查引用
    ↓
FrameBuffer 标记 temporal unit 可解码
    ↓
解码调度器提取 frame
```

如果 RTP frame 已经收齐但参考帧一直缺失，继续发送 NACK 只能恢复某个 packet，不能保证 FrameBuffer 立刻可解码。此时要结合 frame dependency、PLI/FIR、关键帧和解码器状态判断恢复路径。

## 9. 常见故障路径

### 9.1 PacketBuffer 频繁清空

检查：

1. 是否存在大幅 sequence number 跳变。
2. `max_buffer_size` 是否过小。
3. 是否有异常 padding 或错误 SSRC 混入。
4. 关键帧请求是否真的被发送并收到新的关键帧。

### 9.2 RTP 包收齐但画面仍不解码

检查：

1. `RtpFrameReferenceFinder` 是否等待参考帧。
2. FrameBuffer 是否拒绝了重复或已解码 frame ID。
3. dependency descriptor 或 codec picture ID 是否解析错误。
4. 关键帧的 SPS/PPS/IDR 是否完整。
5. 解码器是否因加密、格式或 profile 不匹配拒绝帧。

### 9.3 只调大 jitter buffer 后延迟升高

PacketBuffer 和 FrameBuffer 变大可以减少短时乱序造成的丢帧，却会增加等待和内存占用。实时视频应同时观察：

- RTP 到达抖动。
- NACK 重试次数。
- frame decode queue 深度。
- render delay。
- 关键帧间隔和恢复时间。

## 10. 验证命令

```bash
cd .research/webrtc

# PacketBuffer 插入、扩容、组帧和清理
git show bec03ed3519f28e587be0ba6119a2c153185cf72:modules/video_coding/packet_buffer.cc

# FrameBuffer 接受和提取条件
git show bec03ed3519f28e587be0ba6119a2c153185cf72:api/video/frame_buffer.cc

# 接收器接入点
git show bec03ed3519f28e587be0ba6119a2c153185cf72:video/rtp_video_stream_receiver2.cc | \
  grep -n -E 'InsertDepacketizedPacket|InsertPadding|OnInsertedPacket|OnCompleteFrames'
```

建议编写最小单元测试覆盖：重复包、乱序包、padding、buffer 扩容失败、H.264 SPS/PPS/IDR 组合和 FrameBuffer 参考帧缺失。源码仓库中已有 `modules/video_coding/video_packet_buffer_unittest.cc`、`api/video/frame_buffer_unittest.cc` 和 H.26x packet buffer 测试，可作为回归入口。

## 11. 版本与实现边界

本文基于指定 WebRTC 快照。后续版本可能改变：

- PacketBuffer 默认和最大容量。
- H.264 关键帧识别策略。
- Dependency Descriptor 对 frame reference 的输入方式。
- FrameBuffer 的 field trial 和丢帧策略。
- H.26x 专用 packet buffer 与通用 PacketBuffer 的切换条件。

文章中“包收齐”和“帧可解码”被明确分成两个层次。任何只观察 RTP 包数量、不检查帧依赖的诊断结论都应视为不完整。

## 12. 总结

1. `PacketBuffer` 用 sequence number 环形缓冲和 timestamp/首尾标记判断 RTP frame 是否完整。
2. padding 可以填补序列号连续性，但不产生媒体 payload。
3. H.264 关键帧识别还可能需要 SPS、PPS 和 IDR 的组合。
4. `FrameBuffer` 用 frame ID 和 reference graph 判断 temporal unit 是否可解码。
5. RTP frame 收齐只是解码的前提，参考帧连续性仍需单独满足。
6. 缓冲区溢出时请求关键帧是恢复策略的一部分，不能只增加 buffer 容量。
