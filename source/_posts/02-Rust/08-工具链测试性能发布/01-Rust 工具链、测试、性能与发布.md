---
title: Rust 工具链、测试、性能与发布
date: 2026-12-28 01:00:00
tags:
  - Rust
  - Cargo
  - 测试
  - 性能
  - 发布
  - Rust 2024
categories:
  - Rust
comments: true
---
本文把 Rust 工程从源码检查推进到可交付产物，覆盖 rustup、rustc、Cargo、rustfmt、Clippy、测试目标、文档测试、性能测量、profile、workspace、feature、锁文件和发布流程。

## 0. 文章定位和验证基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85 |
| 验证平台 | macOS arm64，stable-aarch64-apple-darwin |
| 前置知识 | Cargo package、模块、类型系统、trait 和基础测试 |
| 覆盖范围 | 工具链、格式化、lint、单元/集成/文档测试、profile、性能测量、workspace 和发布 |
| 不覆盖 | CI 厂商配置、完整供应链审计平台和特定云发布服务 |

本文命令均以稳定工具链为基线。外部工具如 cargo-nextest、criterion、cargo-deny 和 cross 会作为扩展说明，版本和安装状态需要在项目中单独锁定。

## 1. Rust 工具链的组成

### 1.1 rustup、rustc 和 Cargo

| 工具 | 作用 |
|---|---|
| rustup | 安装、切换和管理 toolchain、target、component |
| rustc | 编译单个 crate |
| cargo | 管理 package、依赖、构建、测试、文档和发布 |
| rustfmt | 格式化 Rust 源码 |
| clippy | lint 和工程建议 |
| rustdoc | 生成 API 文档和文档测试 |

查看当前环境：

```bash
rustup show active-toolchain
rustc --version --verbose
cargo --version
rustfmt --version
cargo clippy --version
```

### 1.2 toolchain 文件

项目可以使用 `rust-toolchain.toml` 声明工具链和目标：

```toml
[toolchain]
channel = "1.93.1"
components = ["rustfmt", "clippy"]
targets = ["aarch64-apple-darwin"]
```

团队项目通常应固定 channel 或至少固定 MSRV，并在 CI 中使用同一套组件。

### 1.3 Edition 和 MSRV

Edition 表示语言规则，MSRV 表示项目最低支持的 rustc 版本。两者必须分别记录：

```toml
[package]
edition = "2024"
rust-version = "1.85"
```

新增标准库 API、derive 宏或依赖版本可能提高 MSRV。发布前应在最低版本工具链上运行 `cargo check` 和测试。

## 2. Cargo 常用命令和检查层级

| 命令 | 作用 |
|---|---|
| `cargo check` | 快速类型检查，不生成最终可执行文件 |
| `cargo build` | debug 构建 |
| `cargo build --release` | release 构建 |
| `cargo run` | 构建并运行 binary |
| `cargo test` | 编译并运行测试 |
| `cargo doc` | 生成文档和文档测试目标 |
| `cargo fmt --check` | 检查格式是否已规范化 |
| `cargo clippy` | 运行 lint |
| `cargo tree` | 查看依赖图 |
| `cargo metadata` | 输出机器可读项目元数据 |
| `cargo package` | 打包待发布的 crate |
| `cargo publish --dry-run` | 模拟发布检查 |

推荐顺序：

```bash
cargo fmt --check
cargo check --all-targets --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
cargo doc --no-deps
cargo build --release
```

## 3. 测试目标和组织方式

### 3.1 单元测试

单元测试通常放在模块文件的 `#[cfg(test)]` 子模块中，可以访问模块私有项。

```rust
pub fn add(left: u32, right: u32) -> u32 {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_values() {
        assert_eq!(add(2, 3), 5);
    }
}
```

### 3.2 集成测试

`tests/` 下的每个文件是独立 crate，只能通过公开 API 使用库。

```text
project/
├── src/lib.rs
└── tests/api.rs
```

集成测试适合验证公共接口、feature 组合和端到端行为。

### 3.3 文档测试

rustdoc 中的 Rust 代码块默认可以作为测试运行：

```rust
/// Adds two numbers.
///
/// ```
/// assert_eq!(demo::add(2, 3), 5);
/// ```
pub fn add(left: u32, right: u32) -> u32 {
    left + right
}
```

文档测试让 API 示例和代码保持同步，但需要控制示例的外部环境和执行时间。

### 3.4 测试属性

常用属性包括：

- `#[test]`
- `#[should_panic(expected = "...")]`
- `#[ignore]`
- `#[cfg(test)]`
- `#[cfg(feature = "...")]`

`#[ignore]` 不应成为永久垃圾桶。长时测试应有清晰的运行命令和 CI 计划。

## 4. 格式化和 Clippy

### 4.1 rustfmt

项目根目录可使用 `rustfmt.toml` 统一部分格式选项。CI 通常执行：

```bash
cargo fmt --all -- --check
```

不要把手工格式化和功能修改混在同一个大提交中，否则代码审查难以区分实际变化。

### 4.2 Clippy

开发阶段可以直接运行：

```bash
cargo clippy --all-targets --all-features
```

CI 需要把 warning 当错误时：

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

不要无差别地添加 `#[allow(clippy::all)]`。应针对具体 lint 说明原因、范围和后续删除条件。

## 5. Cargo features 和 workspace

### 5.1 Features

```toml
[features]
default = ["json"]
json = ["dep:serde", "dep:serde_json"]

[dependencies]
serde = { version = "1", optional = true, features = ["derive"] }
serde_json = { version = "1", optional = true }
```

验证所有 feature 组合：

```bash
cargo check --all-targets --all-features
cargo check --all-targets --no-default-features
```

feature 应该表达可选能力，而不是隐藏互相矛盾的行为。新增 feature 会扩大测试矩阵。

### 5.2 Workspace

```toml
[workspace]
members = ["app", "core", "cli"]
resolver = "3"
```

workspace 的好处包括共享 `Cargo.lock`、统一 target 目录和跨 package 测试。成员间依赖建议使用 `path` 加版本约束，避免本地和发布行为不一致。

```toml
[dependencies]
core = { path = "../core", version = "0.1" }
```

## 6. Cargo.lock 和可复现构建

应用和二进制项目通常应提交 `Cargo.lock`。库项目是否提交要结合生态策略，但 CI 仍应使用锁文件验证依赖图。

常用命令：

```bash
cargo update --dry-run
cargo tree -d
cargo tree -i some-crate
cargo metadata --format-version 1
```

可复现构建还需要固定：

- Rust toolchain
- target 和 linker
- Cargo.lock
- feature 集合
- profile
- 环境变量和生成代码
- 本地或远程依赖来源

## 7. Profile 和发布产物

### 7.1 debug 和 release 的差异

`dev` profile 侧重编译速度和调试。`release` profile 侧重优化和体积。

```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
panic = "abort"
strip = "symbols"
```

这些选项会影响性能、链接时间、调试能力和 panic 行为。不要复制配置而不测量。

### 7.2 构建产物检查

```bash
cargo build --release
file target/release/app
size target/release/app
```

需要分析二进制时，可以使用平台工具、`cargo-bloat` 或 `cargo-llvm-lines`。第三方工具需要单独安装和锁版本。

### 7.3 静态和动态库

库 crate 的 `crate-type` 决定产物形式。发布前要检查符号、依赖、许可证、目标平台和运行时要求。

## 8. 性能测量而不是猜测

### 8.1 微基准的基本要求

简单测量可以使用 `Instant`：

```rust
use std::time::Instant;

fn main() {
    let start = Instant::now();
    let mut sum = 0u64;
    for value in 0..10_000_000 {
        sum = sum.wrapping_add(value);
    }
    println!("sum={sum}, elapsed={:?}", start.elapsed());
}
```

这个示例容易受到编译器优化、CPU 频率、系统负载和输出影响。正式基准应使用统计框架、黑盒阻止优化、预热和多轮采样。

### 8.2 性能分析层次

| 问题 | 工具方向 |
|---|---|
| 算法复杂度 | 代码审查、输入规模实验 |
| CPU 热点 | Instruments、perf、采样 profiler |
| 内存分配 | allocator 统计、heap profiler |
| 二进制体积 | cargo-bloat、size、link map |
| 异步阻塞 | tracing、runtime metrics、任务 dump |
| 编译时间 | `cargo build -Z timings` 或稳定替代方案 |

基准要记录输入、目标平台、profile、toolchain 和统计方法。

## 9. 发布流程

### 9.1 package 检查

```bash
cargo package --allow-dirty
cargo publish --dry-run
```

检查 package 内容：

- `Cargo.toml` metadata
- README、LICENSE、CHANGELOG
- 公开 API 文档
- 排除私有文件
- 依赖版本和 MSRV
- examples、tests 和 build script

### 9.2 版本管理

遵循 SemVer 时，应区分：

- patch，修复兼容 bug
- minor，向后兼容功能
- major，不兼容 API 或语义变化

Rust 公共库还要考虑 MSRV 变化。即使 API 不变，提高 rust-version 也可能影响下游。

### 9.3 二进制发布

二进制项目需要额外记录：

- target triple
- libc 或系统运行时
- 配置文件和环境变量
- 动态库依赖
- debug symbol 和崩溃符号化
- 升级和回滚方式

## 10. 综合示例：最小工程验收

创建 package：

```bash
cargo new --lib quality_demo
cd quality_demo
```

`src/lib.rs`：

```rust
/// Adds two values.
///
/// ```
/// assert_eq!(quality_demo::add(2, 3), 5);
/// ```
pub fn add(left: u32, right: u32) -> u32 {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_values() {
        assert_eq!(add(2, 3), 5);
    }
}
```

验证：

```bash
cargo fmt --all -- --check
cargo check --all-targets --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
cargo doc --no-deps
cargo build --release
cargo package --allow-dirty
```

## 11. 版本、平台和兼容性

| 项目 | 本文基线 |
|---|---|
| Edition | 2024 |
| rustc/Cargo | 1.93.1 |
| MSRV | 1.85 |
| 默认目标 | `aarch64-apple-darwin` |
| profile | Cargo dev/release |
| CI 约束 | fmt、check、clippy、test、doc、release build |

`cargo clippy` 的 lint 集合会随工具链变化。不要把某个版本的 warning 文本当作稳定 API。依赖升级和 MSRV 变化必须在兼容矩阵中记录。

## 12. 实验和验证清单

### 12.1 验证格式和 lint

故意加入未使用变量，运行 `cargo clippy -- -D warnings`，观察 CI 如何阻止提交。

### 12.2 验证文档测试

修改 doc comment 中的断言，运行 `cargo test --doc`，确认文档示例和实现同步失败。

### 12.3 验证 profile

分别运行 debug 和 release，比较时间、二进制大小和 panic 行为。记录目标平台和是否启用 LTO。

### 12.4 验证 feature 矩阵

运行 all-features、no-default-features 和每个关键 feature 组合，避免只验证默认路径。

### 12.5 本文验证命令

```bash
rustc --version
cargo --version
cargo new --lib quality_demo
cd quality_demo
cargo fmt --all -- --check
cargo check --all-targets --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
cargo test --doc
cargo doc --no-deps
cargo build --release
cargo package --allow-dirty
```

最小工程的格式、检查、Clippy、测试、文档、release 构建和 package 检查已在 Rust 1.93.1、Cargo 1.93.1、macOS arm64 验证。未验证第三方 benchmark、供应链审计服务、其他 CI 平台和跨平台发布产物。

## 13. 工程选型

| 需求 | 默认方案 | 风险控制 |
|---|---|---|
| 快速反馈 | `cargo check` | 不等于最终链接成功 |
| 代码质量 | rustfmt + Clippy | 记录 lint 例外 |
| 单元行为 | `cargo test` | 覆盖 feature 和目标 |
| API 约束 | doc tests + integration tests | 文档和公共接口同步 |
| 性能 | release + 统计基准 | 固定输入和环境 |
| 可复现 | toolchain + lockfile + feature | 记录 linker 和目标 |
| 发布库 | package + publish dry-run | 检查 metadata 和内容 |
| 发布二进制 | release profile + target matrix | 符号、依赖、回滚 |

## 14. 常见问题与排错

### 14.1 cargo check 通过但 cargo build 失败，为什么？

check 不完成最终代码生成和链接。链接器、系统库、build script 或目标平台问题可能只在 build 阶段出现。

### 14.2 Clippy warning 应该全部关闭吗？

不应该。先理解 lint 的建议，必要时在最小范围使用 allow，并写原因。全局关闭会隐藏后续问题。

### 14.3 release 版本更快但为什么结果不同？

优化级别、整数溢出检查、panic 策略和竞态暴露时间都可能不同。程序不能依赖 debug profile 的偶然行为。

### 14.4 为什么要测试 no-default-features？

默认 feature 可能掩盖可选依赖、条件编译和最小构建路径的问题。库项目尤其需要验证 feature 组合。

### 14.5 MSRV 只写在 README 够吗？

不够。应在 `Cargo.toml` 的 `rust-version`、CI、发布说明和依赖升级流程中保持一致。

### 14.6 cargo publish 前为什么要跑 package？

发布的文件集合可能和工作目录不同。package 检查能提前发现 README、许可证、排除文件和路径依赖问题。

## 15. 总结

1. rustup、rustc、Cargo、rustfmt、Clippy 和 rustdoc 共同构成 Rust 工具链。
2. 工程验收至少覆盖格式、check、lint、测试、文档和 release build。
3. feature、workspace、lockfile、toolchain 和 MSRV 决定可复现性和兼容性。
4. 性能必须在固定环境中测量，不能用 debug 结果或直觉替代基准。
5. 发布既包括 API 版本，也包括依赖、产物、目标平台、符号和回滚策略。

## 16. 参考依据和关联篇目

### 参考依据

- Cargo Book
- rustup、rustc、rustfmt、Clippy 和 rustdoc 文档
- Rust Reference 和 Rust 2024 Edition Guide
- Cargo profiles、features、workspaces 和 package 文档

### 关联篇目

- [Rust unsafe、FFI 与 ABI](../07-unsafe-FFI-ABI/01-Rust%20unsafe、FFI%20与%20ABI/)
- Rust 并发、Send/Sync 与内存模型
- Rust Tokio、网络、WebAssembly 与嵌入式专题
