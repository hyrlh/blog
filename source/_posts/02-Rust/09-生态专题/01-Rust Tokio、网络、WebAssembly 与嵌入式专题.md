---
title: Rust Tokio、网络、WebAssembly 与嵌入式专题
date: 2026-12-28 01:10:00
tags:
  - Rust
  - Tokio
  - 网络
  - WebAssembly
  - 嵌入式
  - Rust 2024
categories:
  - Rust
comments: true
---
本文是 Rust 生态专题母篇，介绍 Tokio 异步运行时、网络服务、WebAssembly 和嵌入式 Rust 的共同边界与差异。它不试图替代每个生态的完整 API 文档，而是帮助读者选择运行模型、目标平台和验证路径。

## 0. 文章定位和版本基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85，具体生态 crate 可能更高 |
| 验证平台 | macOS arm64，stable-aarch64-apple-darwin |
| 前置知识 | Cargo、trait、集合、异步、并发、unsafe 和 FFI |
| 覆盖范围 | Tokio 运行时、网络分层、WASM/WASI、no_std、嵌入式 runtime 和工程选型 |
| 不覆盖 | 某一个 Web 框架的完整 API、具体芯片 HAL、浏览器 bundler 和生产部署平台 |

生态 crate 的版本和 MSRV变化很快。本文使用 `tokio = "1"` 作为 API 代际示意，不把未锁定的依赖版本当作验证事实。

## 1. 先按目标平台选择生态边界

Rust 生态可以先按运行环境分成四类。

| 环境 | 典型能力 | 主要限制 |
|---|---|---|
| 原生服务端 | Tokio、TCP/UDP、文件、线程、TLS | 依赖系统、网络和运行时配置 |
| 浏览器 WASM | `wasm32-unknown-unknown`、JS interop、Web API | 不能直接使用原生 socket、线程和文件系统 |
| WASI | WASM 沙箱、文件和命令行能力 | 能力由 WASI 版本和宿主提供 |
| 嵌入式 `no_std` | HAL、RTIC、Embassy、裸机外设 | 内存、链接脚本、中断和实时性 |

同一份 Rust 业务代码可以复用数据模型、解析器和算法，但网络、线程、文件、时间和日志层通常需要平台适配。

## 2. Tokio 运行时的核心结构

### 2.1 runtime 负责调度 Future

Rust 语言只提供 Future 和 `async`/`await`。Tokio runtime 负责：

- poll task
- 管理 worker thread
- 定时器
- 异步 I/O reactor
- channel 和同步原语
- 任务取消和关闭

最小 Tokio 程序：

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let value = tokio::spawn(async { 42u32 }).await?;
    println!("{value}");
    Ok(())
}
```

`Cargo.toml` 示例：

```toml
[package]
name = "tokio_demo"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"

[dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

### 2.2 current-thread 和 multi-thread

Tokio 可以运行单线程或多线程 runtime。

- current-thread 适合单线程事件循环、测试和资源受限场景。
- multi-thread 适合多个阻塞边界明确的异步任务。

并发任务不等于并行计算。CPU 密集工作应使用专用线程、`spawn_blocking` 或独立 worker，避免阻塞 runtime worker。

### 2.3 task 生命周期

`tokio::spawn` 返回 `JoinHandle`。任务可能因为：

- 正常返回
- `JoinHandle` 被 drop 后继续运行
- runtime 关闭被取消
- 任务 panic

工程代码需要明确哪些 task 是常驻 worker，哪些 task 可以随请求取消。

## 3. Tokio 网络服务的数据流

一个 TCP/HTTP 服务通常可以分成：

```text
socket accept
    ↓
connection task
    ↓
protocol decode
    ↓
request validation
    ↓
application handler
    ↓
response encode
    ↓
flush / shutdown
```

每一层都应定义：

- 缓冲区大小
- 超时
- 取消方式
- 错误分类
- 最大并发
- 背压策略

### 3.1 Tokio TCP 最小结构

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;

    loop {
        let (mut stream, peer) = listener.accept().await?;
        tokio::spawn(async move {
            let mut buffer = [0u8; 1024];
            let size = stream.read(&mut buffer).await?;
            stream.write_all(&buffer[..size]).await?;
            println!("served {peer}");
            Ok::<_, std::io::Error>(())
        });
    }
}
```

这只是 echo server 结构，不包含认证、协议 framing、连接上限和 graceful shutdown。生产服务不能把每个未经限制的连接都无限 spawn。

### 3.2 超时和取消

网络操作必须有时间边界。

```rust
use std::time::Duration;

let result = tokio::time::timeout(Duration::from_secs(3), async_operation()).await;
match result {
    Ok(value) => println!("done: {value:?}"),
    Err(_) => println!("timed out"),
}
```

超时只结束等待方。底层 task 是否真的停止，取决于 Future 的取消安全性和资源清理逻辑。

### 3.3 背压和连接上限

网络服务要限制：

- 最大连接数
- 每连接缓冲区
- 请求体大小
- 并发 handler 数
- 单用户速率
- 队列长度

有界 channel 和 semaphore 是常见基础工具。无界队列会把网络拥塞转化为内存增长。

## 4. HTTP、TLS 和生态分层

Rust 网络生态通常分成几层：

| 层 | 典型职责 |
|---|---|
| socket | TCP、UDP、Unix socket |
| transport | TLS、QUIC、连接复用 |
| protocol | HTTP、WebSocket、DNS、自定义协议 |
| framework | routing、middleware、extractor、response |
| application | 业务、鉴权、数据库和观测 |

Tokio 只负责 runtime 和一部分基础 I/O。HTTP/TLS 框架需要单独记录依赖版本、feature、证书策略和运行时兼容。

## 5. WebAssembly 的目标和边界

### 5.1 `wasm32-unknown-unknown`

浏览器 WebAssembly 常用目标：

```bash
rustup target add wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown --release
```

这个 target 没有操作系统，不能直接假设文件、socket、线程和系统时间存在。通常需要 `wasm-bindgen`、JavaScript glue 或宿主提供的 API。

### 5.2 wasm-bindgen 交互边界

Rust 导出给 JavaScript 时，要明确：

- 字符串复制和编码
- JS 异常转 Result
- Promise 和 Future 的映射
- 对象生命周期
- 线程和 SharedArrayBuffer 条件

示意代码：

```rust
#[cfg(target_arch = "wasm32")]
use wasm_bindgen::prelude::*;

#[cfg_attr(target_arch = "wasm32", wasm_bindgen)]
pub fn add(left: i32, right: i32) -> i32 {
    left + right
}
```

没有 `wasm-bindgen` 依赖时，host 编译不会验证 JS glue。应在单独 workspace member 中锁定 wasm-bindgen 和构建工具。

### 5.3 WASI

WASI 为 WASM 提供更接近系统调用的能力，例如文件和命令行。WASI 版本、运行时和权限模型都可能不同，不能把 WASI 程序直接当作浏览器模块。

工程上要记录：

- WASI 版本
- 宿主 runtime
- 允许的目录和环境变量
- 网络扩展是否存在
- 组件模型或模块 ABI

## 6. WebAssembly 的资源和性能边界

WASM 运行时通常有线性内存。大对象、频繁 JS/Rust 边界复制和同步阻塞会影响性能。

优化方向包括：

- 减少跨边界字符串复制
- 使用批量 API
- 明确内存所有权
- 避免每个事件创建大量临时对象
- 让计算密集工作留在 Rust
- 用浏览器 profiler 和 Rust benchmark 分别测量

WASM 性能不能只用原生 release benchmark 推断，必须在目标浏览器或 runtime 实测。

## 7. no_std 和嵌入式 Rust

### 7.1 no_std 的含义

```rust
#![no_std]

pub fn checksum(data: &[u8]) -> u8 {
    data.iter().fold(0, |sum, value| sum.wrapping_add(*value))
}
```

`no_std` 移除标准库，但仍可使用 `core`。需要动态分配时还要配置 `alloc` 和全局 allocator。

### 7.2 嵌入式需要哪些层

```text
应用状态机
    ↓
Embassy / RTIC / 自定义 executor
    ↓
HAL
    ↓
PAC / 寄存器访问
    ↓
芯片和板级支持
    ↓
链接脚本、启动代码、中断向量
```

每层都有独立版本和安全约束。HAL 版本通常绑定芯片型号、PAC 版本和工具链。

### 7.3 Embassy async

Embassy 提供面向嵌入式的异步 runtime 和外设抽象。它与 Tokio 的资源模型不同，通常没有操作系统线程，任务和中断共享有限内存。

选择 Embassy 时要记录：

- 芯片和 target triple
- HAL/PAC 版本
- executor 运行位置
- 中断优先级
- heap 或静态内存布局
- panic 和日志输出

### 7.4 实时性和内存

嵌入式系统不能只看吞吐，还要看最坏响应时间、栈深度、DMA 缓冲和中断阻塞。动态分配、长锁和不可预测的日志输出可能违反实时约束。

## 8. 统一业务层和平台适配层

推荐将项目拆成：

```text
core crate
    ├─ domain types
    ├─ parsing
    ├─ state machine
    └─ pure algorithms

platform crate
    ├─ Tokio / std
    ├─ WASM bindings
    └─ embedded HAL

application binary
    ├─ configuration
    ├─ logging
    └─ deployment
```

共享 core crate 应尽量依赖 `core`、`alloc` 或可移植接口。平台 crate 负责 socket、timer、filesystem、browser API 和 HAL。

## 9. 综合示例：平台无关的校验核心

`core` 代码：

```rust
#![cfg_attr(not(feature = "std"), no_std)]

pub fn checksum(data: &[u8]) -> u8 {
    data.iter().fold(0, |sum, byte| sum.wrapping_add(*byte))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn computes_checksum() {
        assert_eq!(checksum(&[1, 2, 3]), 6);
    }
}
```

host binary、WASM 和嵌入式平台都可以复用这个纯函数。网络、日志和时间应放在平台层，不要把 Tokio 类型泄漏进 core crate 的公共接口。

## 10. 版本、平台和依赖差异

| 主题 | 当前基线 | 需要单独锁定 |
|---|---|---|
| Rust | 1.93.1 stable | toolchain 和 MSRV |
| Tokio | 1.x API 代际 | 具体版本和 features |
| HTTP 框架 | 未指定 | axum/hyper/actix 等版本 |
| WASM target | `wasm32-unknown-unknown` | wasm-bindgen、wasm-pack、浏览器 |
| WASI | 依 runtime | WASI 版本、权限和宿主 |
| 嵌入式 | `no_std` | 芯片、HAL、PAC、linker |
| async executor | Tokio/Embassy/其他 | 调度、内存和取消语义 |

### MSRV 和生态兼容

Tokio、wasm-bindgen、Embassy、HAL 和网络框架有各自的 MSRV。项目不能只看 rustc 主版本，还应检查依赖的 `rust-version`、feature 和目标支持。

## 11. 实验和验证清单

### 11.1 验证 host core crate

运行：

```bash
cargo test
cargo clippy --all-targets --all-features -- -D warnings
```

### 11.2 验证 Tokio 项目

锁定 Tokio 版本后运行：

```bash
cargo check
cargo test
cargo run
```

需要补充连接超时、关闭信号和并发上限测试。

### 11.3 验证 WASM

目标已安装时：

```bash
rustup target add wasm32-unknown-unknown
cargo check --target wasm32-unknown-unknown
cargo build --target wasm32-unknown-unknown --release
```

若使用 wasm-bindgen，还要运行对应的 bindgen/pack 工具和浏览器测试。

### 11.4 验证嵌入式

需要目标芯片的 target、linker、HAL 和板级 runner。至少运行：

```bash
cargo check --target <target-triple>
cargo build --target <target-triple> --release
```

### 11.5 本文验证命令

```bash
rustc --version
cargo --version
cargo new --lib ecosystem_core
cd ecosystem_core
cargo fmt --all -- --check
cargo test
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
```

平台无关 core 示例已在 Rust 1.93.1、Cargo 1.93.1、macOS arm64 验证。Tokio、WASM target、WASI runtime、Embassy、具体网络框架和嵌入式 HAL 未在本机完整验证，文章中的命令是验证清单而不是已完成结果。

## 12. 工程选型

| 需求 | 选择方向 | 关键问题 |
|---|---|---|
| 原生异步服务 | Tokio + 网络框架 | runtime、超时、背压和 graceful shutdown |
| 浏览器模块 | WASM + wasm-bindgen | JS 边界、内存复制和浏览器 API |
| 沙箱执行 | WASI | 权限、runtime 和系统能力 |
| 裸机实时控制 | no_std + HAL/Embassy/RTIC | 中断、栈、DMA 和最坏延迟 |
| 共享算法 | `core`/`alloc` crate | 避免平台类型泄漏 |
| 跨平台协议 | 独立编码/解析模块 | 字节序、ABI 和错误模型 |

## 13. 常见问题与排错

### 13.1 Tokio 能直接编译到 WASM 吗？

取决于目标和功能。原生 Tokio 的网络和线程能力不能直接假设存在于浏览器 WASM。需要选择支持目标的 runtime 或使用浏览器 API 适配层。

### 13.2 WASM 和 WASI 是同一个目标吗？

不是。浏览器 WASM 依赖宿主 JavaScript/Web API，WASI 提供另一套系统能力和权限模型。目标、工具链和运行时不同。

### 13.3 no_std 是否不能使用动态内存？

`no_std` 默认没有 allocator，但可以通过 `alloc` 和平台提供的全局 allocator 使用动态内存。嵌入式工程通常更关注确定性和静态内存。

### 13.4 为什么网络服务需要背压？

没有背压时，输入速度超过处理速度会导致队列和缓冲增长。最终表现为延迟、内存耗尽或连接雪崩。

### 13.5 业务代码如何同时支持 Tokio 和嵌入式？

把纯数据模型、协议解析和状态机放在独立 core crate，平台相关的网络、计时器、日志和存储通过适配层提供。

### 13.6 只在 macOS host 上 cargo test 通过，能证明嵌入式正确吗？

不能。嵌入式还需要目标编译、链接脚本、HAL、启动代码和硬件/模拟器验证。

## 14. 总结

1. Tokio 是原生异步 runtime，负责 task、I/O、timer、channel 和关闭流程。
2. 网络服务必须设计协议分层、超时、连接限制、背压和取消。
3. WASM、WASI 和嵌入式 `no_std` 的宿主能力完全不同，不能直接把原生程序外推。
4. 共享 core crate、平台适配层和应用 binary 是跨平台复用的常见组织方式。
5. 生态依赖的版本、feature、MSRV、target 和 linker 都必须记录和验证。

## 15. 参考依据和关联篇目

### 参考依据

- Tokio runtime、net、sync 和 time 文档
- Rust WebAssembly Book、wasm-bindgen 文档
- WASI 规范和对应 runtime 文档
- Rust Embedded Book、Embassy/RTIC 文档
- Rust 2024 Edition Guide

### 关联篇目

- [Rust 集合、迭代器与异步运行时](../05-集合迭代器异步/01-Rust%20集合、迭代器与异步运行时/)
- [Rust unsafe、FFI 与 ABI](../07-unsafe-FFI-ABI/01-Rust%20unsafe、FFI%20与%20ABI/)
- [Rust 工具链、测试、性能与发布](../08-工具链测试性能发布/01-Rust%20工具链、测试、性能与发布/)
