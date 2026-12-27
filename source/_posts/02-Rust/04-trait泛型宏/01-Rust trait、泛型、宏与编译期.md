---
title: Rust trait、泛型、宏与编译期
date: 2026-12-28 00:20:00
tags:
  - Rust
  - trait
  - 泛型
  - 宏
  - 编译期
  - Rust 2024
categories:
  - Rust
comments: true
---
本文讨论 Rust 如何通过 trait、泛型、宏和编译期求值组织可复用代码。重点放在静态分发与动态分发、trait bound、关联类型、泛型实现、宏展开、`const` 计算和 API 设计边界。

## 0. 文章定位和验证基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85 |
| 验证平台 | macOS arm64，stable-aarch64-apple-darwin |
| 前置知识 | 所有权、借用、枚举、错误处理和基础模块 |
| 覆盖范围 | trait、泛型、where、关联类型、静态/动态分发、相干性、宏、const 泛型和编译期函数 |
| 不覆盖 | proc-macro 内部实现、完整异步 trait 生态和 unsafe 元编程 |

本文的标准库代码使用 `rustc` 和 Cargo 直接验证。过程宏和第三方宏库会标注为扩展内容，未把网络下载结果作为验证依据。

## 1. trait 是能力边界，不是继承层次

trait 描述一组行为要求。类型实现 trait 后，泛型函数可以依赖这个行为，而不必依赖具体类型。

```rust
trait Summary {
    fn summary(&self) -> String;
}

struct Article {
    title: String,
}

impl Summary for Article {
    fn summary(&self) -> String {
        format!("article: {}", self.title)
    }
}
```

Rust 没有传统面向对象语言中的类继承。trait 可以作为共享行为、泛型约束、动态接口和扩展方法的基础。

## 2. 泛型和 trait bound

### 2.1 泛型函数

```rust
fn print_summary<T: Summary>(value: &T) {
    println!("{}", value.summary());
}
```

`T: Summary` 表示调用点的具体类型必须实现 `Summary`。编译器通常会对每个具体类型生成专用版本，这称为单态化或 monomorphization。

### 2.2 多个约束和 where 子句

短约束适合简单函数。复杂约束使用 `where` 更清楚。

```rust
use std::fmt::Display;

fn show<T>(value: T)
where
    T: Display + Clone,
{
    println!("{}", value.clone());
}
```

`where` 还能约束关联类型、生命周期和多个泛型参数之间的关系。

```rust
fn same_length<A, B>(left: &[A], right: &[B]) -> bool
where
    A: Clone,
    B: Clone,
{
    left.len() == right.len()
}
```

### 2.3 参数位置的 `impl Trait`

```rust
fn log_all(items: impl IntoIterator<Item = String>) {
    for item in items {
        println!("{item}");
    }
}
```

参数位置的 `impl Trait` 是匿名泛型参数的简写。它不能让调用者在一个参数位置传入多种不同的具体类型，除非这些值被装进同一个 trait object 或容器。

## 3. 关联类型和泛型参数的差别

trait 可以把类型放在关联类型中。

```rust
trait Container {
    type Item;

    fn get(&self, index: usize) -> Option<&Self::Item>;
}
```

关联类型通常表达“一个实现对应一种主要输出类型”。如果同一个实现需要同时支持多个目标类型，trait 泛型参数可能更合适。

```rust
trait Convert<T> {
    type Output;

    fn convert(&self, value: T) -> Self::Output;
}
```

选择原则：

| 设计 | 更适合 |
|---|---|
| 关联类型 | 每个实现只有一个自然输出类型 |
| trait 泛型参数 | 同一个实现需要对多个输入类型提供不同实现 |
| 泛型结构体参数 | 数据结构的存储类型由调用者决定 |
| trait object | 运行时需要存储不同具体类型 |

## 4. 默认方法和扩展 trait

trait 可以提供默认实现。

```rust
trait Summary {
    fn title(&self) -> &str;

    fn summary(&self) -> String {
        format!("title: {}", self.title())
    }
}
```

扩展 trait 可以给已有类型增加方法，但需要让 trait 进入作用域。

```rust
trait DoubleValue {
    fn double_value(self) -> Self;
}

impl DoubleValue for u32 {
    fn double_value(self) -> Self {
        self * 2
    }
}

use crate::DoubleValue;
let value = 4u32.double_value();
```

库中使用扩展 trait 时，应给 trait 起明确名称，避免方法冲突和导入不清晰。

## 5. blanket implementation 和相干性

### 5.1 Blanket implementation

可以为所有满足条件的类型实现 trait。

```rust
use std::fmt::Display;

trait ToLog {
    fn to_log(&self) -> String;
}

impl<T: Display> ToLog for T {
    fn to_log(&self) -> String {
        format!("value={self}")
    }
}
```

这种实现很强大，但也可能扩大公共 API 的方法集合，导致后续实现冲突。

### 5.2 Orphan rule

为了保持全局一致性，Rust 不允许任意 crate 为两个外部类型实现外部 trait。实现必须满足以下至少一个条件：

- trait 定义在当前 crate
- 被实现的类型定义在当前 crate

需要为外部类型增加外部 trait 时，可以使用 newtype 包一层。

```rust
struct ExternalId(String);

impl std::fmt::Display for ExternalId {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.0)
    }
}
```

### 5.3 相干性是 API 设计约束

公共库应谨慎提供过宽的 blanket implementation。它可能阻止下游 crate 为某个具体类型提供更特殊的实现，也可能在新增依赖后引入冲突。

## 6. 静态分发和动态分发

### 6.1 静态分发

泛型和 `impl Trait` 通常使用静态分发。编译器知道具体类型，可以内联和优化。

```rust
fn render<T: Summary>(value: &T) -> String {
    value.summary()
}
```

代价是每个具体类型可能生成一份代码，复杂泛型会增加编译时间和二进制体积。

### 6.2 动态分发

`dyn Trait` 使用 vtable 在运行时选择方法。

```rust
fn render_dyn(value: &dyn Summary) -> String {
    value.summary()
}

let values: Vec<Box<dyn Summary>> = vec![
    Box::new(Article { title: "one".into() }),
];
```

trait object 需要满足对象安全约束。返回 `Self`、带未约束泛型方法或部分关联项会影响是否能作为 `dyn Trait`。

### 6.3 选择表

| 需求 | 推荐 |
|---|---|
| 热路径、已知类型、希望编译器优化 | 泛型或 `impl Trait` |
| 运行时存放不同实现 | `Box<dyn Trait>`、`Arc<dyn Trait>` |
| 公共库希望调用者选择具体类型 | 泛型参数 |
| 插件、动态注册、对象集合 | trait object |
| 不确定对象安全性 | 先设计最小 trait，再编译验证 |

## 7. derive 和声明式宏

### 7.1 derive 宏

标准库提供的 `#[derive]` 会为类型生成常见实现。

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
struct Point {
    x: i32,
    y: i32,
}
```

derive 适合结构稳定、字段语义直接的 trait。需要自定义序列化、错误显示或访问器时，再考虑过程宏或手写实现。

### 7.2 `macro_rules!`

声明式宏根据 token pattern 展开代码。

```rust
macro_rules! make_vec {
    ($($value:expr),* $(,)?) => {{
        let mut values = Vec::new();
        $(values.push($value);)*
        values
    }};
}

let values = make_vec![1, 2, 3];
assert_eq!(values, vec![1, 2, 3]);
```

宏与函数的差别包括：

- 宏在解析和类型检查前展开。
- 宏可以接受可变数量的 token。
- 宏可以生成声明、实现或重复代码。
- 宏诊断通常比普通函数更难阅读。

如果函数、泛型或 trait 能解决问题，优先使用它们。宏更适合语法重复、声明式 DSL 和编译期生成。

### 7.3 卫生性和 `$crate`

`macro_rules!` 具有宏卫生性，可以减少局部变量名称冲突。导出宏时，使用 `$crate` 引用宏所在 crate 的路径，避免下游 crate 改变名称后展开失败。

## 8. 过程宏和编译期代码生成

过程宏接收 token stream，返回新的 token stream。常见类型包括：

| 类型 | 作用 |
|---|---|
| derive macro | 为结构体或枚举生成 trait 实现 |
| attribute macro | 修改带属性的 item |
| function-like macro | 使用函数调用形式生成代码 |

过程宏通常放在独立的 `proc-macro` crate 中，因为它们在编译主 crate 时作为编译器插件运行。

最小目录：

```text
workspace/
├── app/
└── app-derive/
    ├── Cargo.toml
    └── src/lib.rs
```

过程宏的完整实现依赖 `proc_macro`、`syn` 和 `quote` 等工具。本文只验证标准声明式宏，不把过程宏 crate 的下载、编译和版本兼容作为本机验证结果。

## 9. const、const fn 和编译期计算

### 9.1 `const` 和 `static`

`const` 是内联常量，每次使用可以被替换。`static` 有固定地址和静态存储期。

```rust
const MAX_RETRIES: usize = 3;
static APP_NAME: &str = "demo";
```

需要全局可变状态时，应优先考虑 `OnceLock`、锁或原子类型，而不是 `static mut`。

### 9.2 `const fn`

`const fn` 可以在允许的上下文中编译期求值。

```rust
const fn square(value: usize) -> usize {
    value * value
}

const SIZE: usize = square(4);
assert_eq!(SIZE, 16);
```

不是所有运行时 API 都能写成 `const fn`。编译期函数受到可用操作、借用规则和版本支持限制。

### 9.3 const 泛型

const 泛型可以把数组长度等常量参数写进类型。

```rust
struct Matrix<T, const N: usize> {
    values: [[T; N]; N],
}

impl<T: Copy, const N: usize> Matrix<T, N> {
    fn first(&self) -> T {
        self.values[0][0]
    }
}
```

它适合固定尺寸缓冲区、协议字段和嵌入式内存布局。复杂 const expression 的稳定范围应以当前 rustc 诊断为准。

## 10. 编译期条件和能力检测

### 10.1 `cfg` 和 features

Cargo feature 可以选择性编译代码。

```rust
#[cfg(feature = "tracing")]
fn init_logging() {
    println!("tracing enabled");
}

#[cfg(not(feature = "tracing"))]
fn init_logging() {
    println!("tracing disabled");
}
```

库的 feature 应尽量正交，避免 feature 组合导致大量隐式行为。公共 feature 名称一旦发布，后续删除会影响下游构建。

### 10.2 `cfg!(...)` 和 `#[cfg(...)]`

`cfg!` 生成一个布尔值，但两个分支都必须通过语法和类型检查。`#[cfg]` 会在编译前移除不适用分支。

```rust
#[cfg(target_os = "macos")]
fn platform_name() -> &'static str { "macOS" }

#[cfg(not(target_os = "macos"))]
fn platform_name() -> &'static str { "other" }
```

## 11. 综合示例：trait、泛型和宏

```rust
use std::fmt::Display;

trait Summary {
    fn summary(&self) -> String;
}

#[derive(Debug, Clone)]
struct Article {
    title: String,
}

impl Summary for Article {
    fn summary(&self) -> String {
        format!("article: {}", self.title)
    }
}

impl<T: Display> Summary for Vec<T> {
    fn summary(&self) -> String {
        self.iter().map(ToString::to_string).collect::<Vec<_>>().join(",")
    }
}

fn print_summary<T: Summary>(value: &T) {
    println!("{}", value.summary());
}

macro_rules! make_pair {
    ($left:expr, $right:expr) => (($left, $right));
}

const fn triple(value: usize) -> usize {
    value * 3
}

fn main() {
    let article = Article { title: "traits".into() };
    let numbers = vec![1, 2, 3];
    let pair = make_pair!(article.clone(), numbers.clone());

    print_summary(&article);
    print_summary(&numbers);
    println!("pair title={}", pair.0.title);
    println!("const={}", triple(4));
}
```

运行：

```bash
cargo new --bin trait_demo
# 将代码写入 trait_demo/src/main.rs
cd trait_demo
cargo fmt --check
cargo test
cargo run
cargo clippy --all-targets --all-features -- -D warnings
```

## 12. 版本和兼容性

| 能力 | 稳定情况 | 本文基线 |
|---|---|---|
| trait、泛型和 associated type | Rust 早期稳定 | Rust 2024 |
| `impl Trait` | Rust 1.26 起逐步稳定 | 参数和返回位置均需按场景检查 |
| `dyn Trait` | Rust 2018 以后推荐写法 | 仍受 object safety 约束 |
| `macro_rules!` | Rust 早期稳定 | 可用于声明式生成 |
| `const fn` | 持续扩展 | 不同 API 的 const 能力不同 |
| const generics | Rust 1.51 起逐步稳定 | 简单常量参数可用 |
| `let-else`、`matches!` | 已在 MSRV 1.85 之前稳定 | 可作为宏和模式基础 |
| Rust 2024 edition | Rust 1.85 稳定 | 本文基线 |

Nightly 的泛型常量表达式、实验性 trait solver 和部分宏诊断不属于本文稳定基线。

## 13. 实验和验证清单

### 13.1 比较静态和动态分发

为 `Summary` 添加多个实现，分别使用 `fn print_summary<T: Summary>` 和 `fn print_dyn(&dyn Summary)`，观察接口和调用位置的差异。

### 13.2 触发 orphan rule

尝试为两个外部类型实现外部 trait，记录编译器错误。再添加一个本地 newtype，比较结果。

### 13.3 查看宏展开

使用 `cargo expand` 可以查看过程宏和 derive 展开结果。`cargo-expand` 是额外工具，本文没有把它作为默认安装环境。

### 13.4 验证 const 泛型

创建不同长度的 `Matrix<T, N>`，观察 `Matrix<i32, 2>` 和 `Matrix<i32, 3>` 不能混用。

### 13.5 本文验证命令

```bash
rustc --version
cargo --version
cargo new --bin trait_demo
cd trait_demo
cargo fmt --check
cargo test
cargo run
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
```

标准库示例已在 Rust 1.93.1、Cargo 1.93.1、Rust 2024、macOS arm64 环境验证。未验证过程宏第三方 crate、nightly trait solver、cargo-expand 输出以及跨平台宏诊断差异。

## 14. 工程选型

| 需求 | 默认方案 | 风险或边界 |
|---|---|---|
| 复用行为 | trait + 泛型 | 可能增加编译时间和代码体积 |
| 运行时多态 | `dyn Trait` | object safety、vtable 和生命周期 |
| 固定尺寸数据 | const generic | 复杂 const expression 的稳定范围有限 |
| 重复语法 | `macro_rules!` | 诊断和可读性成本 |
| 自动派生 | `#[derive]` | 生成规则要写进文档 |
| 公共转换 | `From`/`TryFrom` | 需要保持语义稳定 |
| 条件功能 | Cargo feature + `cfg` | feature 组合可能爆炸 |
| 编译期计算 | `const fn` | 受可用操作和版本约束 |

## 15. 常见问题与排错

### 15.1 泛型一定比 trait object 快吗？

泛型通常允许静态分发和内联，但会增加单态化代码。trait object 可能减少代码重复，代价是间接调用。应以接口需求和测量结果决定。

### 15.2 为什么两个 trait 都有同名方法时调用会冲突？

可以使用完全限定语法选择实现：

```rust
TraitA::method(&value);
TraitB::method(&value);
```

### 15.3 为什么 blanket implementation 会限制下游扩展？

它可能已经覆盖了某个类型，使下游无法再提供更具体的实现。公共库应把 blanket implementation 视为 API 承诺。

### 15.4 `impl Trait` 和 `dyn Trait` 怎么选？

调用者知道具体类型并希望静态分发时用 `impl Trait`。需要在集合中存放不同具体类型或运行时替换实现时用 `dyn Trait`。

### 15.5 宏能替代所有泛型代码吗？

不能。宏擅长语法生成，泛型和 trait 擅长类型约束和行为复用。优先使用能提供更好类型检查和诊断的机制。

### 15.6 过程宏为什么通常要独立 crate？

过程宏在编译主 crate 时作为编译器插件运行，Cargo 要求 proc-macro crate 使用独立的编译目标和依赖边界。

## 16. 总结

1. trait 表达能力边界，泛型负责静态复用，`dyn Trait` 负责运行时多态。
2. 关联类型表达每个实现的自然输出类型，泛型参数适合同一实现支持多种输入。
3. 相干性和 orphan rule 是公共 trait API 的长期约束。
4. `macro_rules!`、derive 和过程宏分别解决声明式生成、自动实现和复杂 token 变换。
5. `const fn`、const generics 和 `cfg` 把一部分选择前移到编译期。

## 17. 参考依据和关联篇目

### 参考依据

- Rust Reference，traits、generics、macros、const evaluation 和 conditional compilation
- Rust Book，泛型、trait、生命周期和宏章节
- Rust Edition Guide，Rust 2024
- `std::marker`、`std::ops` 和 `std::convert`

### 关联篇目

- [Rust 类型系统、模式匹配与错误处理](../03-类型系统与错误处理/01-Rust%20类型系统、模式匹配与错误处理/)
- Rust 集合、迭代器和异步运行时
- Rust 并发、Send/Sync 与内存模型
- Rust unsafe、FFI 与 ABI
