# led 随记

[在线阅读](https://hyrlh.github.io/blog/) · [文章归档](https://hyrlh.github.io/blog/archives/) · [订阅 Atom](https://hyrlh.github.io/blog/atom.xml)

这里收录了编程语言、实时通信和音视频处理的中文技术笔记。文章结合代码示例和源码分析，讨论语言规则、协议行为，以及工程中如何验证和排查问题。

## 从哪里开始读

[知识体系总览](source/_posts/00-知识体系总览.md) 串起了各个系列的学习顺序。也可以直接从下面的问题读起。

- [C++ 指针非空，为什么仍可能指向已经销毁的对象？](source/_posts/01-C++/04-对象模型与生命周期/01-C++%20对象模型与生命周期.md)
- [WebRTC 发现视频丢包后，什么时候请求重传，什么时候请求关键帧？](source/_posts/04-WebRTC/05-NACK与RTX状态机/01-WebRTC%20接收端%20NACK、发送端%20PacketHistory%20与%20RTX%20重传.md)
- [FFmpeg 中，为什么不能直接比较音频流和视频流的 PTS？](source/_posts/10-FFmpeg/03-Demux-Mux-AVIO与时间戳/01-FFmpeg%20Demux、Mux、AVIO%20与时间戳模型.md)

| 方向 | 系列总览 | 主要内容 |
| --- | --- | --- |
| 编程语言 | [C++](source/_posts/01-C++/00-C++%20知识体系总览.md) · [Rust](source/_posts/02-Rust/00-Rust%20知识体系总览.md) · [Python](source/_posts/03-Python/00-Python%20知识体系总览.md) | 对象生命周期、所有权、异步与并发 |
| 实时通信 | [WebRTC](source/_posts/04-WebRTC/00-WebRTC%20知识体系总览.md) · [LiveKit](source/_posts/05-LiveKit/00-LiveKit%20知识体系总览.md) | 连接建立、媒体传输、房间与轨道订阅 |
| 视频编解码 | [OpenH264](source/_posts/06-OpenH264/00-OpenH264%20知识体系总览.md) · [x264](source/_posts/07-x264/00-x264%20知识体系总览.md) · [x265](source/_posts/08-x265/00-x265%20知识体系总览.md) · [AOM AV1](source/_posts/09-AOM-AV1/00-AOM%20AV1%20知识体系总览.md) | H.264、HEVC、AV1 的编码流程与性能调优 |
| 音视频工具链 | [FFmpeg](source/_posts/10-FFmpeg/00-FFmpeg%20知识体系总览.md) | 命令行与库接口、封装、时间戳、滤镜和硬件加速 |

复现源码分析时，可以在[项目源码研究清单](docs/research/project-source-manifest.md)中查找上游仓库和对应的版本或提交。仅预览博客时无需下载这些源码。

## 本地预览

站点使用 Hexo 8 和定制的 [Landscape 主题](themes/landscape/)。准备好 Git、Node.js 22 和 npm 后，在终端运行以下命令。

```sh
git clone https://github.com/hyrlh/blog.git
cd blog
npm ci
npm run server -- --ip 127.0.0.1
```

打开 [http://127.0.0.1:4000/blog/](http://127.0.0.1:4000/blog/)。地址中的 `/blog/` 来自 [`_config.yml`](_config.yml) 的 `root` 设置。按 `Ctrl+C` 停止预览。

## 添加文章

文章保存在 [`source/_posts/`](source/_posts/)。下面的命令会使用[文章模板](scaffolds/post.md)，在 FFmpeg 的时间戳章节下创建一篇实践笔记。

```sh
npx hexo new post "用 ffprobe 检查时间戳" --path "10-FFmpeg/03-Demux-Mux-AVIO与时间戳/02-用 ffprobe 检查时间戳"
```

1. 打开生成的 Markdown 文件，补充文件头中的 `tags` 和 `categories`，在第二个 `---` 下方写正文。
2. 预览首页和文章页，检查目录位置与文内链接。[目录脚本](scripts/docs-tree.js) 按目录名和文件名排序，用两位数字前缀安排阅读顺序。
3. 移动或重命名已发布的文章时，在文件头用 `permalink` 保留原有路径，避免旧链接失效。Giscus 也通过页面路径关联评论。

## 构建与发布

```sh
npm run clean
npm run build
```

`clean` 清理缓存和上次构建的文件，`build` 将静态站点写入 `public/`。该目录已被 Git 忽略，提交文章和配置即可。

推送到 `main` 后，[GitHub Actions 工作流](.github/workflows/pages.yml) 会安装依赖、构建站点，检查 `public/css/style.css` 和 `public/js/script.js` 非空，再将 `public/` 发布到 GitHub Pages。也可以在仓库的 **Actions** 页面手动运行 **Deploy Hexo to GitHub Pages**。
