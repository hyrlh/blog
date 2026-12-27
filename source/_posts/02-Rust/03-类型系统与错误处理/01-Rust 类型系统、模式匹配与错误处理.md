---
title: Rust 类型系统、模式匹配与错误处理
date: 2026-12-28 00:10:00
tags:
  - Rust
  - 类型系统
  - 模式匹配
  - 错误处理
  - Rust 2024
categories:
  - Rust
comments: true
---
本文承接 Rust 的编译模型、所有权、借用和生命周期，集中解释 Rust 如何用类型表达状态，用模式匹配拆解数据，并用 `Option`、`Result` 和自定义错误类型组织失败路径。

## 0. 文章定位和验证基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85，Rust 2024 首个稳定版本 |
| 验证平台 | macOS arm64，stable-aarch64-apple-darwin |
| 前置知识 | 变量、函数、所有权、借用和生命周期 |
| 覆盖范围 | 类型分类、结构体、枚举、泛型基础、模式匹配、Option/Result、错误转换和工程选型 |
| 不覆盖 | trait 体系、宏、异步运行时、并发、unsafe 和 FFI 的完整规则 |

本文中的标准库示例使用上述工具链直接编译。第三方错误库只作为扩展方向介绍，没有把它们当成验证结果。

## 1. Rust 类型系统解决什么问题

Rust 的类型系统同时承担三项职责。

1. 表达值的形状，例如一个结构体有哪几个字段。
2. 表达状态的分支，例如请求可能成功、失败或尚未完成。
3. 把资源和错误路径交给编译器检查，减少隐式约定。

一个函数如果返回 `bool`，调用者还需要猜测 `false` 代表什么。如果返回 `Result<T, E>`，成功值和失败值的结构已经写进接口。

```rust
fn read_port(text: &str) -> Result<u16, String> {
    let port = text
        .parse::<u16>()
        .map_err(|error| format!("invalid port: {error}"))?;

    if port == 0 {
        return Err("port must be non-zero".to_string());
    }

    Ok(port)
}
```

调用者不能忽略 `Result` 而继续假设一定成功。它必须匹配、传播或显式丢弃结果。

## 2. 类型分类和内存表示

### 2.1 标量类型

常见标量类型包括：

| 类型 | 含义 |
|---|---|
| `bool` | `true` 或 `false` |
| `char` | 一个 Unicode scalar value，通常占 4 字节 |
| `i8` 到 `i128` | 有符号整数 |
| `u8` 到 `u128` | 无符号整数 |
| `isize`、`usize` | 与指针宽度相关的整数 |
| `f32`、`f64` | 浮点数 |
| `()` | unit 类型，表示没有有用值 |
| `!` | never 类型，表示不会正常返回 |

整数溢出在 debug 构建中通常触发检查，在 release 构建中默认采用二进制回绕。需要明确语义时，应使用 `checked_add`、`saturating_add` 或 `wrapping_add`，不要依赖 profile 默认行为。

### 2.2 复合类型

元组和数组是最基础的复合类型。

```rust
let pair: (u32, &str) = (200, "ok");
let values: [u8; 4] = [1, 2, 3, 4];
let first = values[0];
let view: &[u8] = &values[1..3];
```

数组长度属于类型的一部分，`[u8; 4]` 和 `[u8; 8]` 是不同类型。切片 `&[u8]` 只携带一段连续内存的地址和长度，适合跨函数传递不定长数据。

### 2.3 结构体和枚举

结构体表达同时存在的字段，枚举表达互斥的变体。

```rust
#[derive(Debug, PartialEq, Eq)]
struct User {
    id: u64,
    name: String,
}

#[derive(Debug, PartialEq, Eq)]
enum State {
    Idle,
    Running { job_id: u64 },
    Failed(String),
}
```

枚举变体可以携带不同形状的数据。它比使用多个互相关联的布尔字段更安全，因为无效组合无法直接构造。

### 2.4 类型别名和新类型

类型别名只增加一个名字，不创建新的类型。

```rust
type UserId = u64;
```

新类型模式使用单字段 tuple struct 创建类型边界。

```rust
struct UserId(u64);
struct OrderId(u64);

fn load_user(id: UserId) {}

let user = UserId(7);
load_user(user);
// load_user(OrderId(7)); // 类型错误
```

对于金额、ID、文件描述符、单位数值等容易混淆的值，优先使用新类型。它会让错误在调用点暴露，而不是等到运行时发现。

## 3. 泛型和类型推导基础

### 3.1 泛型函数

泛型函数让同一套逻辑适用于多个类型。

```rust
fn first<T>(items: &[T]) -> Option<&T> {
    items.first()
}
```

编译器会根据调用点推导 `T`。如果需要多个约束，可以在函数签名中写 trait bound。trait 的完整设计放在下一篇文章。

```rust
fn max_value<T: Ord>(left: T, right: T) -> T {
    if left >= right { left } else { right }
}
```

### 3.2 `impl Trait` 和 `dyn Trait` 的位置

`impl Trait` 在返回位置表示“返回一个实现该 trait 的具体类型”，编译器仍然知道唯一的具体类型。

```rust
fn numbers() -> impl Iterator<Item = u32> {
    0..3
}
```

`dyn Trait` 是运行时动态分发的 trait object，通常放在指针或引用后面。

```rust
fn print_all(items: &[Box<dyn std::fmt::Display>]) {
    for item in items {
        println!("{item}");
    }
}
```

选择静态还是动态分发，会影响代码体积、可扩展性和运行时开销。不要因为“泛型更快”就默认所有接口都使用复杂泛型。

## 4. 模式匹配是数据解构工具

### 4.1 `match` 必须穷尽

`match` 要覆盖被匹配类型的所有可能情况。

```rust
fn describe(state: State) -> &'static str {
    match state {
        State::Idle => "idle",
        State::Running { .. } => "running",
        State::Failed(_) => "failed",
    }
}
```

编译器要求 `match` 穷尽，减少新增枚举变体后遗漏处理的风险。可以使用 `_` 兜底，但对公共状态枚举来说，显式列出变体通常更容易发现版本变化。

### 4.2 解构字段和绑定值

```rust
let state = State::Running { job_id: 42 };

match state {
    State::Running { job_id } if job_id > 0 => {
        println!("job {job_id}");
    }
    State::Running { .. } => println!("invalid job"),
    State::Idle => println!("idle"),
    State::Failed(message) => println!("failed: {message}"),
}
```

`if` 后面的表达式是 match guard。guard 不能改变穷尽检查的基本规则，所以仍然要为同一变体提供不满足 guard 的路径。

### 4.3 `if let`、`while let` 和 `let-else`

只有一个变体需要处理时，`if let` 更简洁。

```rust
if let Some(value) = Some(3) {
    println!("{value}");
}
```

循环消费某个变体时可以使用 `while let`。

```rust
let mut values = vec![Some(1), Some(2), None];
while let Some(Some(value)) = values.pop() {
    println!("{value}");
}
```

`let-else` 适合在函数前面验证输入，失败时提前返回。

```rust
fn parse_non_empty(text: Option<&str>) -> Result<&str, &'static str> {
    let Some(text) = text else {
        return Err("missing text");
    };

    if text.is_empty() {
        return Err("empty text");
    }

    Ok(text)
}
```

### 4.4 `matches!` 适合布尔判断

```rust
let state = State::Idle;
let is_idle = matches!(state, State::Idle);
```

`matches!` 适合测试、过滤和简单条件。需要提取字段时，应使用 `match` 或 `if let`。

## 5. Option 处理可能不存在的值

### 5.1 `Option<T>` 的语义

`Option<T>` 有两个变体。

```rust
enum Option<T> {
    None,
    Some(T),
}
```

它适合表示查找不到、字段缺省、缓存未命中和惰性初始化等情况。它不应该被当作异常机制。

```rust
fn find_user(id: u64) -> Option<User> {
    if id == 7 {
        Some(User { id, name: "Ada".into() })
    } else {
        None
    }
}
```

### 5.2 常用组合方法

| 方法 | 适合场景 |
|---|---|
| `is_some`、`is_none` | 只需要判断是否存在 |
| `map` | 存在时转换内部值 |
| `and_then` | 存在时继续调用返回 Option 的函数 |
| `unwrap_or` | 缺省值很便宜且明确 |
| `unwrap_or_else` | 缺省值需要计算 |
| `ok_or`、`ok_or_else` | 把缺失转换成 Result 错误 |
| `as_ref` | 借用内部值，避免移动 |
| `take` | 从可变 Option 中取走值并留下 None |

```rust
fn user_name(id: u64) -> Result<String, String> {
    find_user(id)
        .map(|user| user.name)
        .ok_or_else(|| format!("user {id} not found"))
}
```

## 6. Result 组织可恢复失败

### 6.1 Result 的结构

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` 是成功值，`E` 是错误值。错误类型应尽量携带调用者需要做决策的信息。

```rust
#[derive(Debug, PartialEq, Eq)]
enum ConfigError {
    MissingPort,
    InvalidPort(String),
    PortOutOfRange(u16),
}
```

### 6.2 `?` 运算符传播错误

`?` 会在 `Ok` 时取出值，在 `Err` 时从当前函数返回错误。它不会自动记录日志，也不会吞掉错误。

```rust
fn parse_port(text: Option<&str>) -> Result<u16, ConfigError> {
    let text = text.ok_or(ConfigError::MissingPort)?;
    let port = text
        .parse::<u16>()
        .map_err(|_| ConfigError::InvalidPort(text.to_string()))?;

    if port == 0 {
        return Err(ConfigError::PortOutOfRange(port));
    }

    Ok(port)
}
```

### 6.3 错误转换和 `From`

多个底层错误需要汇总到一个公共错误类型时，可以实现 `From`。

```rust
#[derive(Debug)]
enum AppError {
    Io(std::io::Error),
    InvalidConfig(String),
}

impl From<std::io::Error> for AppError {
    fn from(error: std::io::Error) -> Self {
        Self::Io(error)
    }
}

fn load_file(path: &str) -> Result<String, AppError> {
    let text = std::fs::read_to_string(path)?;
    Ok(text)
}
```

`?` 会使用 `From::from` 把底层错误转换成函数声明的错误类型。转换应保持信息，不要把所有错误都变成无差别的字符串。

### 6.4 自定义错误类型的选择

| 场景 | 推荐形式 |
|---|---|
| 很小的内部函数 | `Result<T, &'static str>` 或 `String` |
| 需要稳定分支和测试 | 自定义 `enum` |
| 多个底层错误 | `enum` + `From` |
| 库的公共 API | 带清晰语义和文档的错误类型 |
| 应用边界 | 带上下文的聚合错误 |
| 临时脚本 | `Box<dyn Error>` 可以接受 |

`anyhow`、`thiserror` 等 crate 能减少样板代码，但会引入依赖版本和 MSRV 约束。库作者通常需要保留可匹配的错误类型，应用顶层可以选择带上下文的动态错误。

## 7. panic、unwrap 和错误边界

### 7.1 `panic!` 的含义

`panic!` 表示当前路径无法继续。它适合以下情况：

- 违反了程序内部不变量。
- 测试明确需要中止。
- 初始化阶段无法恢复。
- 原型代码或一次性工具。

外部输入、网络、文件、用户配置和数据库失败通常应该返回 `Result`，而不是直接 panic。

### 7.2 `unwrap` 和 `expect`

`unwrap` 在 `Some` 或 `Ok` 时取值，失败时 panic。`expect` 允许写出不变量说明。

```rust
let value = "42".parse::<u32>().expect("constant must be valid");
```

`expect` 的消息应该解释为什么此处一定成功。不要把 `expect("should work")` 当成错误处理。

### 7.3 `main` 返回 Result

二进制程序的 `main` 可以返回 `Result`，让顶层保留错误路径。

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let port = parse_port(Some("8080"))?;
    println!("port={port}");
    Ok(())
}
```

顶层可以统一输出错误和设置退出码。库函数不应为了方便调用者而随意 panic。

## 8. 综合示例：解析配置并选择运行状态

下面的程序把新类型、枚举、`let-else`、`Result` 和 `?` 放在一起。它只使用标准库，可以直接保存为 `src/main.rs`。

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
struct Port(u16);

#[derive(Debug, PartialEq, Eq)]
enum ConfigError {
    MissingPort,
    InvalidPort(String),
    PortOutOfRange(u16),
}

#[derive(Debug, PartialEq, Eq)]
enum AppState {
    Ready { port: Port },
    DryRun,
}

fn parse_port(value: Option<&str>) -> Result<Port, ConfigError> {
    let Some(value) = value else {
        return Err(ConfigError::MissingPort);
    };

    let raw = value
        .parse::<u16>()
        .map_err(|_| ConfigError::InvalidPort(value.to_string()))?;

    if raw == 0 {
        return Err(ConfigError::PortOutOfRange(raw));
    }

    Ok(Port(raw))
}

fn build_state(port: Option<&str>, dry_run: bool) -> Result<AppState, ConfigError> {
    if dry_run {
        return Ok(AppState::DryRun);
    }

    Ok(AppState::Ready {
        port: parse_port(port)?,
    })
}

fn main() -> Result<(), ConfigError> {
    let state = build_state(Some("8080"), false)?;

    match state {
        AppState::Ready { port: Port(port) } => println!("listen on {port}"),
        AppState::DryRun => println!("dry run"),
    }

    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn parses_valid_port() {
        assert_eq!(parse_port(Some("8080")), Ok(Port(8080)));
    }

    #[test]
    fn rejects_missing_port() {
        assert_eq!(parse_port(None), Err(ConfigError::MissingPort));
    }
}
```

运行：

```bash
cargo new --bin type_demo
# 将上面的内容写入 type_demo/src/main.rs
cd type_demo
cargo fmt --check
cargo test
cargo run
```

预期输出包含：

```text
listen on 8080
```

## 9. 类型转换和边界检查

### 9.1 `as` 不是通用安全转换

`as` 可以执行数值转换、指针转换和部分类型转换，但可能截断或改变语义。

```rust
let large = 300u16;
let narrowed = large as u8;
assert_eq!(narrowed, 44);
```

需要保证范围时，使用 `TryFrom` 或 `try_into`。

```rust
use std::convert::TryFrom;

let value = u8::try_from(300u16);
assert!(value.is_err());
```

### 9.2 `From` 和 `Into`

`From<T> for U` 表示从 T 到 U 的无损、明确转换。实现 `From` 后会自动得到对应的 `Into`。

```rust
#[derive(Debug, PartialEq, Eq)]
struct UserId(u64);

impl From<u64> for UserId {
    fn from(value: u64) -> Self {
        Self(value)
    }
}

let id: UserId = 7u64.into();
assert_eq!(id, UserId(7));
```

### 9.3 引用转换和 Deref coercion

`&String` 可以在需要 `&str` 的地方使用，因为标准库为 `String` 实现了 `Deref<Target = str>`。

```rust
fn show(text: &str) {
    println!("{text}");
}

let owned = String::from("hello");
show(&owned);
```

这种隐式转换主要出现在引用位置。不要把它误解成所有权转移。

## 10. 版本、工具和兼容性

| 特性 | 引入或稳定情况 | 本文说明 |
|---|---|---|
| `Option`、`Result`、`match` | Rust 早期稳定特性 | 基础控制流和错误表达 |
| `?` 运算符 | Rust 2018 前后逐步稳定 | 需要函数返回兼容的 `Result` 或 `Option` |
| `matches!` | Rust 1.42 稳定 | 本文 MSRV 1.85 可用 |
| `let-else` | Rust 1.65 稳定 | Rust 2024 可用 |
| `TryFrom`、`TryInto` | Rust 1.34 稳定 | 适合可能失败的数值转换 |
| `never type` `!` | 逐步扩展中 | 具体推导场景仍应以当前编译器为准 |
| Rust 2024 edition | Rust 1.85 稳定 | 本文基线 |

Edition 不等于 MSRV。`edition = "2024"` 要求编译器至少支持 2024 edition，`rust-version` 还应根据项目实际使用的 API 单独设置。

## 11. 实验和验证清单

### 11.1 验证 match 穷尽检查

删掉 `State::Failed` 分支并运行 `cargo check`，编译器会报告非穷尽匹配。

### 11.2 验证新类型边界

尝试把 `OrderId(7)` 传给需要 `UserId` 的函数，观察类型错误。这个实验展示新类型如何消除“两个底层类型相同但语义不同”的错误。

### 11.3 验证 `as` 截断和 `TryFrom` 拒绝

分别运行 `300u16 as u8` 和 `u8::try_from(300u16)`，比较结果。

### 11.4 本文验证命令

```bash
rustc --version
cargo --version
rustup show active-toolchain
cargo new --bin type_demo
cd type_demo
cargo fmt --check
cargo test
cargo run
cargo clippy --all-targets --all-features -- -D warnings
```

本文已在 Rust 1.93.1、Cargo 1.93.1、Rust 2024 和 macOS arm64 环境验证标准库示例。未验证第三方错误库的具体版本、其他操作系统的诊断文本和 nightly 专属特性。

## 12. 工程选型建议

| 需求 | 默认选择 | 需要注意 |
|---|---|---|
| 可能不存在 | `Option<T>` | 不要用空字符串或特殊数字代替 |
| 可恢复失败 | `Result<T, E>` | 错误类型要保留决策信息 |
| 状态互斥 | `enum` | 优先让非法状态无法构造 |
| 语义 ID | 新类型 tuple struct | 需要额外实现转换和序列化 |
| 输入范围转换 | `TryFrom` | 不要用 `as` 掩盖截断 |
| 库错误 | 自定义 `enum` | 保持可匹配性和稳定文档 |
| 应用顶层错误 | 聚合错误或 `Box<dyn Error>` | 保留上下文和退出码 |
| 内部不变量 | `expect` 或 `panic!` | 消息要说明不变量 |

## 13. 常见问题与排错

### 13.1 为什么 `Option<T>` 不等于异常？

`None` 通常是业务上允许的缺省或查找不到。异常或失败路径更适合用 `Result<T, E>`，因为它能携带错误原因。

### 13.2 `match` 使用 `_` 一定更好吗？

不一定。`_` 适合确实不关心的分支。对长期维护的状态枚举，显式列出每个变体能让新增变体触发编译错误。

### 13.3 为什么 `?` 不能在任意函数中使用？

`?` 需要当前函数的返回类型能够接收被传播的 `Option` 或 `Result`。如果函数返回普通值，就必须先处理错误，或改变函数签名。

### 13.4 `unwrap` 什么时候可以接受？

常量、测试和已经证明不变量的内部路径可以使用 `expect`。外部输入、网络、文件和用户配置不应该直接 unwrap。

### 13.5 新类型会不会增加运行时开销？

大多数单字段新类型可以被优化成和底层值相同的表示。它主要增加编译期类型边界，具体布局和 FFI 场景仍需配合 `repr` 和文档验证。

### 13.6 `as` 和 `From` 的区别是什么？

`as` 是语法层面的转换，可能截断。`From` 表示实现者承诺的明确转换，`TryFrom` 表示可能失败的转换。工程代码应优先选择语义更清晰的 trait 转换。

## 14. 总结

Rust 类型系统和错误处理可以归纳为五条主线。

1. 标量、复合类型、结构体和枚举分别表达不同的数据形状。
2. 新类型和枚举可以把业务语义写进类型，减少非法状态。
3. `match`、`if let`、`let-else` 和 `matches!` 提供从完整分支到局部分支的模式匹配工具。
4. `Option` 表达可能不存在，`Result` 表达可恢复失败，`?` 负责保持错误路径的可读性。
5. `as`、`From` 和 `TryFrom` 有不同的安全语义，转换决策应显式写在接口中。

## 15. 参考依据和关联篇目

### 参考依据

- Rust Reference，类型、表达式、模式和错误处理相关章节
- Rust Book，枚举、模式匹配、泛型和错误处理章节
- `std::option::Option`
- `std::result::Result`
- `std::convert::{From, Into, TryFrom, TryInto}`
- Rust 2024 Edition Guide

### 关联篇目

- [Rust 编译模型、Cargo 程序结构与所有权基础](../01-编译模型与所有权/01-Rust%20编译模型、Cargo%20程序结构与所有权基础/)
- Rust trait、泛型、宏和编译期
- Rust 集合、迭代器和异步运行时
- Rust 并发、Send/Sync 与内存模型
