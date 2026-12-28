# 项目源码研究清单

本清单记录本地源码分析使用的仓库、来源和快照。仓库本体保存在项目 `.research/`，该目录已加入 `.gitignore`，不纳入博客提交。

| 项目 | 来源 | 当前快照 | 状态 |
|---|---|---|---|
| WebRTC | `https://webrtc.googlesource.com/src.git` | `bec03ed3519f28e587be0ba6119a2c153185cf72` | 已完成 RTP/RTCP、协商、同步首篇源码分析 |
| LiveKit Server | `https://github.com/livekit/livekit.git` | `fb1bd90963fd79cb0f6fd61926497a802c159682` | 已下载，待深入分析 |
| LiveKit JS SDK | `https://github.com/livekit/client-sdk-js.git` | `e2af19f5f17ea1005ddb998fe967da63027335e3` | 已下载，待深入分析 |
| OpenH264 | `https://github.com/cisco/openh264.git` | `d6f1960cdd746f6dc2702d90a4162d483b932782` | 已下载，待深入分析 |
| x264 | `https://code.videolan.org/videolan/x264.git` | `0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee` | 已下载，待深入分析 |
| x265 | `https://bitbucket.org/multicoreware/x265_git.git` | `b81f650e21e8aacbe6a9ad04ce14aefc05b932c6` | 已下载，待深入分析 |
| AOM AV1 | `https://aomedia.googlesource.com/aom.git`，官方发布源码包 `libaom-3.15.1` | 上游发布包 `libaom-3.15.1`，本地导入 `05614d87288d534e54d0f1fc918d3d6e094d6411` | 已获取发布源码包，完成 libaom API 与编码流水线首篇分析。官方 Git 服务仍无法连接，未记录上游 Git commit |
| FFmpeg | `https://git.ffmpeg.org/ffmpeg.git`，官方发布源码包 `ffmpeg-9.1` | release `9.1`，tag `n9.1`，peeled commit `74e4393595cf2b5857f0da925c4e0dd74ea306e5`，源码包 SHA-256 `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433` | 已获取 `.research/ffmpeg-9.1` 并完成禁用程序/文档/网络的 shared-library 构建，开始架构与 libav* 专题分析。GPG 签名尚未验证 |

## 研究约束

- 每篇源码分析文章记录使用的 commit，避免把单个快照的实现细节写成永久结论。
- 关键结论至少对应源码路径、函数或数据结构。
- 源码没有完整构建验证时，文章明确标注静态分析和未验证范围。
- 研究目录只用于本地分析，不作为博客内容提交。
