---
title: Rust 编译模型、Cargo 程序结构与所有权基础
date: 2026-12-27 23:55:00
tags:
  - Rust
  - 编译模型
  - Cargo
  - 所有权
  - 借用
  - 生命周期
  - 错误处理
  - Rust 2024
categories:
  - Rust
comments: true
---
本文是 Rust “编译模型与 Cargo 程序结构”模块的基础母篇，同时把所有权、借用、生命周期和错误处理串成一条可以运行的主线。

Rust 的很多特性都围绕同一个目标展开。程序在编译期明确资源的所有者、引用的有效范围和错误的处理路径，让大量内存安全问题在运行前暴露出来。理解 Cargo 如何组织程序、rustc 如何编译 crate，以及所有权和借用如何约束代码，是继续学习 trait、异步、并发和 unsafe 的基础。

本文主要以 **Rust 2024 edition** 和稳定版工具链为基线。文章中的命令和示例已在下面的环境中验证：

| 项目 | 验证环境 |
|---|---|
| 操作系统 | macOS，Apple Silicon |
| Rust 工具链 | stable-aarch64-apple-darwin |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| Edition | 2024 |
| 验证日期 | 2026 年 12 月 27 日 |

**所属模块**：Rust 编译模型、Cargo、所有权与错误处理

**文章定位**：该模块的基础母篇

**前置知识**：了解变量、函数、条件判断和基本命令行操作

**本文覆盖**：crate、package、module、Cargo 目录约定、编译流程、所有权、移动、复制、借用、切片、生命周期、Option、Result、问号运算符和常见错误处理方式

**本文不展开**：trait 和泛型的完整规则、宏、异步运行时、并发内存模型、unsafe、FFI 和具体生态框架

**后续主题**：类型系统与模式匹配、trait 和泛型、集合与迭代器、并发与异步、unsafe 与 FFI

## 1. Rust 程序的整体结构

### 1.1 从 package 到可执行程序

Rust 项目通常从 Cargo package 开始。一个 package 可以包含一个库目标、多个二进制目标、示例目标、集成测试目标和基准测试目标。每个目标经过编译后会形成一个 crate，crate 是 Rust 编译和链接时的基本单位。

可以先用下面的关系理解这些名称：

~~~text
Cargo package
    │
    ├── library target  ──> library crate
    ├── binary target   ──> binary crate
    ├── example target  ──> example crate
    └── test target     ──> test crate

crate
    │
    └── module tree
            ├── modules
            ├── functions
            ├── structs/enums
            └── trait implementations
~~~

| 名称 | 作用 | 常见位置 |
|---|---|---|
| package | Cargo 管理的发布和构建单位 | Cargo.toml 所在目录 |
| target | package 中需要单独构建的目标 | src/main.rs、src/lib.rs 等 |
| crate | rustc 一次编译的代码单元 | 由 target 形成 |
| module | crate 内的命名空间和可见性边界 | mod 或模块文件 |
| workspace | 多个 package 共享配置和构建目录的集合 | 根目录 Cargo.toml |

一个只有可执行程序的最小 Rust 文件可以写成：

~~~rust
fn main() {
    println!("hello, Rust");
}
~~~

直接用 rustc 编译时，这个文件本身可以作为一个 binary crate 的输入：

~~~bash
rustc --edition=2024 main.rs
./main
~~~

实际工程一般由 Cargo 管理，因为 Cargo 还负责依赖解析、目标发现、增量编译、测试、文档、格式化和发布流程。

### 1.2 Rust 的编译单元是 crate

Rust Reference 把 crate 视为编译、链接、版本管理和分发的基本单位。一次 rustc 编译会处理一个 crate 的源代码，并生成一个可执行文件或库等输出产物。

crate 根通常是：

- binary crate 的 src/main.rs
- library crate 的 src/lib.rs
- src/bin/name.rs 中的额外二进制目标
- examples/name.rs 中的示例目标
- tests/name.rs 中的集成测试目标

源文件中的 mod 会继续加载模块文件，但这不改变一个 target 对应一个 crate 的基本理解。

### 1.3 编译期和运行期

Rust 把很多安全规则放在编译期检查。下面的代码不会生成一个带有悬垂引用的程序，而是在编译时被拒绝：

~~~rust
fn dangling_reference() -> &String {
    let value = String::from("temporary");
    &value
}
~~~

运行期仍然存在输入错误、资源不足、系统调用失败和逻辑错误，所以 Rust 并没有消除错误处理。它把一部分原本可能表现为未定义行为或随机崩溃的问题，转化成类型、借用或 Result 层面的显式约束。

## 2. Cargo package 的目录和清单

### 2.1 创建一个最小 package

~~~bash
cargo new ownership_demo
cd ownership_demo
cargo run
~~~

默认会得到：

~~~text
ownership_demo/
├── .gitignore
├── Cargo.toml
└── src/
    └── main.rs
~~~

cargo new 默认创建 binary package。需要创建 library package 时可以使用：

~~~bash
cargo new --lib ownership_core
~~~

### 2.2 Cargo.toml

Cargo.toml 是 package 的 manifest，使用 TOML 格式描述包信息、edition、最低 Rust 版本、依赖和构建配置：

~~~toml
[package]
name = "ownership_demo"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"

[dependencies]
~~~

常见字段的含义如下：

| 字段 | 含义 |
|---|---|
| name | package 名称，也是默认 binary 的名称 |
| version | package 版本，通常遵循 SemVer |
| edition | 语言 edition，例如 2024 |
| rust-version | 项目声明的最低支持 Rust 版本，也称 MSRV |
| [dependencies] | 运行时依赖 |
| [dev-dependencies] | 测试和示例依赖 |
| [build-dependencies] | build.rs 构建脚本依赖 |
| [features] | 条件编译和可选依赖开关 |
| [profile.dev] | 调试构建配置 |
| [profile.release] | 发布构建配置 |

edition 影响语法和名称解析规则。它不会把依赖 crate 强制转换到同一个 edition，不同 edition 的 crate 可以通过稳定的 crate 接口一起构建。

### 2.3 默认目标和目录约定

Cargo 会根据目录约定自动发现大多数 target：

~~~text
project/
├── Cargo.toml
├── Cargo.lock
├── src/
│   ├── main.rs              # 默认 binary target
│   ├── lib.rs               # 默认 library target
│   └── bin/
│       ├── worker.rs        # 额外 binary target
│       └── inspect.rs
├── examples/
│   └── parse_config.rs      # example target
├── tests/
│   └── config_api.rs        # integration test target
├── benches/
│   └── parse_bench.rs       # benchmark target
└── build.rs                 # 可选的构建脚本
~~~

一个 package 最多有一个默认 library target，但可以有多个 binary、example、integration test 和 benchmark target。目标名称通常来自文件名。

### 2.4 src/main.rs 和 src/lib.rs

src/main.rs 是默认 binary crate 的根。src/lib.rs 是默认 library crate 的根。一个 package 同时包含二者时，默认 binary 可以使用同 package 的 library crate：

~~~text
app/
├── Cargo.toml
└── src/
    ├── lib.rs
    └── main.rs
~~~

src/lib.rs：

~~~rust
pub fn greeting(name: &str) -> String {
    format!("hello, {name}")
}
~~~

src/main.rs：

~~~rust
fn main() {
    let message = app::greeting("Rust");
    println!("{message}");
}
~~~

这里的 app 是 package 名称转换后的 crate 名。package 名称中如果有连字符，代码路径中通常使用下划线形式。

### 2.5 Cargo.lock 和 target

Cargo.lock 记录依赖解析后的具体版本、来源和校验信息。它让同一项目在不同机器上更容易得到一致的依赖图。

通常可以采用下面的策略：

- 应用程序和可执行工具一般把 Cargo.lock 提交到版本控制。
- 可发布的 library package 可以根据团队策略决定是否提交。
- workspace 通常在根目录维护一个锁文件。
- target/ 是构建产物目录，通常不提交到版本控制。

target/debug 保存调试构建结果，target/release 保存优化后的发布构建结果。

## 3. 模块、路径和可见性

### 3.1 模块树

Rust 源文件通过模块树组织代码。模块主要解决三件事：

1. 给名字提供层级路径。
2. 控制哪些项目可以被外部访问。
3. 让大型 crate 能够拆分为多个文件。

下面的目录对应一个简单模块树：

~~~text
src/
├── main.rs
├── math.rs
└── text/
    ├── mod.rs
    └── normalize.rs
~~~

src/main.rs：

~~~rust
mod math;
mod text;

fn main() {
    let sum = math::add(2, 3);
    let normalized = text::normalize::trimmed("  Rust  ");
    println!("{sum}, {normalized}");
}
~~~

src/math.rs：

~~~rust
pub fn add(left: i32, right: i32) -> i32 {
    left + right
}
~~~

src/text/mod.rs：

~~~rust
pub mod normalize;
~~~

src/text/normalize.rs：

~~~rust
pub fn trimmed(input: &str) -> &str {
    input.trim()
}
~~~

现代项目也可以使用 src/text.rs 配合 src/text/normalize.rs。关键点是模块声明位置决定模块文件如何被加载，文件目录本身不会自动把所有 .rs 文件注册进 crate。

### 3.2 mod、use 和 pub

这三个关键字承担不同职责：

| 关键字 | 作用 |
|---|---|
| mod | 声明模块并把它放入模块树 |
| use | 把路径绑定到当前作用域的名字 |
| pub | 扩大项目的可见范围 |

~~~rust
mod storage {
    pub fn load() -> String {
        String::from("data")
    }
}

use storage::load;

fn main() {
    println!("{}", load());
}
~~~

如果没有 pub，storage::load 只能在允许访问该模块的范围内使用。常见的可见性写法包括：

~~~rust
pub fn public_api() {}
pub(crate) fn crate_api() {}
pub(super) fn parent_api() {}
fn private_api() {}
~~~

### 3.3 常见路径前缀

~~~rust
crate::config::load()   // 当前 crate 的根
self::helper()          // 当前模块
super::shared()         // 父模块
std::fmt::Display       // 外部 crate 或标准库路径
~~~

use 只改变当前作用域中的名字，不会改变被导入项目的可见性。公开 API 中如果需要重新导出某个类型，可以使用：

~~~rust
pub use internal::Config;
~~~

### 3.4 package、crate 和 module 的边界

初学时容易把 package 和 crate 当成同一个概念。可以用下面的关系区分：

- package 是 Cargo 管理的项目边界，一个 package 可以有多个 target。
- target 是 Cargo 根据配置得到的构建目标。
- crate 是 rustc 编译的单元，通常一个 target 生成一个 crate。
- module 是 crate 内部的代码组织和可见性边界。

依赖关系通常从 package 指向 package，但编译器实际处理的是依赖 package 中的 crate。

## 4. rustc、Cargo 和构建流程

### 4.1 直接调用 rustc

单文件程序可以直接编译：

~~~bash
rustc --edition=2024 src/main.rs -o app
./app
~~~

直接调用 rustc 适合学习编译器行为、编译一个小实验或在没有 Cargo 的极简环境中构建程序。它不会替你管理依赖版本、模块化 target、测试目标和增量构建。

### 4.2 Cargo 常用命令

| 命令 | 用途 |
|---|---|
| cargo new name | 创建 binary package |
| cargo new --lib name | 创建 library package |
| cargo check | 快速检查代码，不生成最终可执行文件 |
| cargo build | 构建调试版本 |
| cargo build --release | 构建优化后的发布版本 |
| cargo run | 构建并运行默认 binary |
| cargo run --bin worker | 构建并运行指定 binary |
| cargo test | 编译并运行单元测试、集成测试和文档测试 |
| cargo fmt | 按 rustfmt 规则格式化 |
| cargo fmt --check | 检查格式但不修改文件 |
| cargo clippy | 运行 Clippy 静态检查 |
| cargo doc --open | 生成并打开 API 文档 |
| cargo tree | 查看依赖树 |
| cargo metadata | 输出机器可读的 package 和 target 元数据 |
| cargo clean | 删除构建产物 |

日常开发通常先运行：

~~~bash
cargo fmt --check
cargo check
cargo test
cargo clippy --all-targets --all-features -- -D warnings
~~~

### 4.3 检查、构建和运行的区别

cargo check 重点是尽快完成解析、类型检查和借用检查。它通常比完整链接快，适合频繁修改代码时使用。

cargo build 会生成目标文件并完成链接。cargo run 在构建成功后再启动程序。

~~~text
cargo check
    └── 解析、类型检查、借用检查

cargo build
    └── check + 代码生成 + 链接

cargo run
    └── build + 启动生成的 binary
~~~

### 4.4 测试目标和文档测试

Rust 测试通常写在源码中的 #[cfg(test)] 模块：

~~~rust
pub fn add(left: u32, right: u32) -> u32 {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_two_numbers() {
        assert_eq!(add(2, 3), 5);
    }
}
~~~

也可以在 tests/ 目录中写集成测试。集成测试通过 library crate 的公开 API 访问代码，因此能更早暴露模块可见性设计问题。

Rust 文档中的代码块还可以参与文档测试。公共 API 的示例适合写成可编译的文档代码，防止示例长期漂移。

### 4.5 依赖、特性和构建脚本

Cargo 解析依赖时会读取 manifest、锁文件和目标平台条件。常见依赖声明如下：

~~~toml
[dependencies]
serde = { version = "1", optional = true }

[features]
default = ["json"]
json = ["dep:serde"]
~~~

如果项目需要在编译前生成代码、探测系统库或传递链接参数，可以添加 build.rs。构建脚本属于构建过程的一部分，应该明确记录输入、输出和平台差异。

本文不展开具体生态 crate，但建议把第三方依赖的版本、MSRV、feature 和许可证作为工程资料的一部分维护。

## 5. 所有权模型

### 5.1 所有权解决什么问题

Rust 需要在不依赖垃圾回收器的前提下管理堆内存。所有权模型给每个值分配一个明确的拥有者，并规定值何时被移动、销毁或借用。

可以先记住三条规则：

1. 每个值都有一个所有者。
2. 同一时间只能有一个所有者。
3. 所有者离开作用域时，值会被丢弃。

下面的代码在 main 结束时丢弃 message：

~~~rust
fn main() {
    let message = String::from("hello");
    println!("{message}");
}
~~~

String 的内容通常存放在堆上，变量本身保存指向堆数据的指针、长度和容量等信息。这里的栈和堆是帮助理解所有权的常见模型，具体布局和优化仍由编译器与目标平台决定。

### 5.2 移动语义

给拥有堆数据的变量赋值时，Rust 通常会移动所有权，而不会自动复制堆内容：

~~~rust
fn main() {
    let first = String::from("hello");
    let second = first;

    println!("{first}");
    println!("{second}");
}
~~~

first 被移动给 second 后，继续使用 first 会触发类似 E0382 的编译错误。这样可以避免两个变量在作用域结束时重复释放同一块堆数据。

函数传参也可能发生移动：

~~~rust
fn consume(value: String) {
    println!("{value}");
}

fn main() {
    let text = String::from("owned");
    consume(text);
    println!("{text}");
}
~~~

如果调用者仍然需要使用这个值，可以传借用，或者显式克隆：

~~~rust
fn consume(value: String) {
    println!("{value}");
}

fn main() {
    let text = String::from("owned");
    consume(text.clone());
    println!("{text}");
}
~~~

clone() 可能复制大量数据，应该把它当作明确的成本，而不是默认修复所有借用错误的工具。

### 5.3 Copy、Clone 和 Drop

Copy 表示按值复制可以直接复制位表示。整数、布尔值和字符等类型通常实现了 Copy：

~~~rust
fn main() {
    let a = 10_u32;
    let b = a;
    println!("{a} {b}");
}
~~~

Clone 是显式复制操作。一个类型可以实现 Clone，但不一定实现 Copy。String 可以 clone()，但不能隐式复制。

Drop 表示值离开作用域时执行清理逻辑。绝大多数类型的析构由编译器根据字段递归完成，只有在需要自定义资源清理时才实现 Drop。

~~~rust
struct LogOnDrop(&'static str);

impl Drop for LogOnDrop {
    fn drop(&mut self) {
        println!("drop {}", self.0);
    }
}

fn main() {
    let _value = LogOnDrop("resource");
    println!("before scope end");
}
~~~

Rust 的这种资源管理方式常被称为 RAII。文件、锁、内存缓冲区和临时目录都可以通过值的生命周期绑定清理动作。

### 5.4 返回值转移所有权

函数返回拥有的值时，所有权可以转移给调用者：

~~~rust
fn make_message() -> String {
    String::from("created in function")
}

fn main() {
    let message = make_message();
    println!("{message}");
}
~~~

Rust 不需要为了避免悬垂引用而强迫调用者手动释放内存。只要返回的是拥有值，编译器会跟踪新的所有者。

### 5.5 部分移动和字段所有权

结构体的字段也可以单独移动：

~~~rust
struct User {
    name: String,
    score: u32,
}

fn main() {
    let user = User {
        name: String::from("Ada"),
        score: 100,
    };

    let name = user.name;
    println!("{name}");
    println!("{}", user.name);
}
~~~

字段 name 被移出后，不能再使用整个 user 或该字段。仍然可以访问没有被移动的 score，但结构体的整体可用性需要根据具体操作判断。


## 6. 借用和引用

### 6.1 不转移所有权地使用值

引用让函数使用调用者的数据，同时不取得所有权：

~~~rust
fn calculate_length(text: &String) -> usize {
    text.len()
}

fn main() {
    let message = String::from("hello");
    let length = calculate_length(&message);

    println!("{message} has {length} bytes");
}
~~~

&message 创建共享引用，函数参数 &String 只借用数据。函数返回后，message 仍然属于调用者。

对于只读取字符串的函数，更通用的参数通常是 &str：

~~~rust
fn byte_length(text: &str) -> usize {
    text.len()
}

fn main() {
    let owned = String::from("hello");
    let literal = "world";

    println!("{}", byte_length(&owned));
    println!("{}", byte_length(literal));
}
~~~

String 拥有可增长的 UTF-8 字节缓冲区，&str 是对一段 UTF-8 字节序列的借用视图。&String 可以自动解引用为 &str，但 API 设计通常优先接受 &str。

### 6.2 共享借用和可变借用

Rust 遵循一个核心约束：

> 在同一作用域和同一数据上，可以有多个共享引用，或者一个可变引用，但不能同时存在可变访问和其他访问。

~~~rust
fn main() {
    let mut message = String::from("hello");

    let first = &message;
    let second = &message;
    println!("{first}, {second}");

    let writable = &mut message;
    writable.push_str(", Rust");
    println!("{writable}");
}
~~~

这里共享引用的最后一次使用发生在 println! 中，所以后面的可变借用可以成立。借用检查器采用非词法生命周期规则，会根据最后一次使用缩短部分借用范围。

下面的代码无法同时保留共享引用和可变引用：

~~~rust
fn main() {
    let mut message = String::from("hello");
    let view = &message;
    message.push_str(" world");
    println!("{view}");
}
~~~

可变借用要求独占访问：

~~~rust
fn append_suffix(text: &mut String) {
    text.push_str("!");
}

fn main() {
    let mut message = String::from("hello");
    append_suffix(&mut message);
    println!("{message}");
}
~~~

### 6.3 可变引用的再借用

把 &mut T 传给函数时，通常会产生一个更短的再借用：

~~~rust
fn add_prefix(text: &mut String) {
    text.insert_str(0, "[start] ");
}

fn add_suffix(text: &mut String) {
    text.push_str(" [end]");
}

fn main() {
    let mut message = String::from("hello");
    add_prefix(&mut message);
    add_suffix(&mut message);
    println!("{message}");
}
~~~

再借用的范围通常只覆盖一次函数调用，因此原来的可变引用可以继续使用。理解再借用有助于分析循环、迭代器和多个辅助函数协作时的借用错误。

### 6.4 切片

切片是连续数据的一段借用视图。常见的切片类型包括：

- &str，字符串切片
- &[T]，共享数组或向量切片
- &mut [T]，可变数组或向量切片

~~~rust
fn sum(values: &[i32]) -> i32 {
    values.iter().sum()
}

fn main() {
    let array = [1, 2, 3, 4];
    let vector = vec![5, 6, 7];

    println!("{}", sum(&array));
    println!("{}", sum(&vector));
    println!("{}", sum(&vector[1..]));
}
~~~

切片不拥有底层数据，因此它的生命周期不能超过数据所有者。切片接口通常比同时提供 &Vec<T> 和 &[T] 更通用。

### 6.5 引用不能延长所有者的生命周期

引用只记录访问关系，不会让被引用值活得更久：

~~~rust
fn invalid() -> &str {
    let local = String::from("local");
    &local
}
~~~

如果数据需要离开当前函数，通常有三种方向：

1. 返回拥有的 String 或 Vec<T>。
2. 让调用者提供一个足够长寿命的输入并返回它的切片。
3. 使用拥有数据的容器，例如 Box<T> 或 Arc<T>，再设计清晰的共享策略。

## 7. 生命周期

### 7.1 生命周期是引用有效性的关系

每个引用都有一个生命周期。生命周期描述引用能够合法使用的区域，通常由编译器推导，不需要写在每个引用旁边。

生命周期参数不是运行时对象，也不是让值活得更久的命令。它们是类型系统中的关系约束，用来表达多个引用之间的有效范围关系。

### 7.2 需要显式标注的函数

下面的函数接收两个字符串切片，并返回其中较长的一个：

~~~rust
fn longest<'a>(left: &'a str, right: &'a str) -> &'a str {
    if left.len() >= right.len() {
        left
    } else {
        right
    }
}

fn main() {
    let first = String::from("short");
    let second = String::from("a longer string");
    let result = longest(&first, &second);
    println!("{result}");
}
~~~

'a 没有指定一个固定时长。它表达的是返回引用的有效范围不能超过两个输入引用共同满足的范围。

下面这种写法会失败，因为返回值可能引用已经离开作用域的局部变量：

~~~rust
fn choose<'a>(input: &'a str) -> &'a str {
    let fallback = String::from("fallback");
    if input.is_empty() {
        &fallback
    } else {
        input
    }
}
~~~

修复方式是返回拥有的 String，或者让 fallback 由调用者传入：

~~~rust
fn choose(input: &str, fallback: &str) -> &str {
    if input.is_empty() {
        fallback
    } else {
        input
    }
}
~~~

### 7.3 生命周期省略规则

许多常见函数不需要手写生命周期，因为编译器可以根据省略规则推导关系：

~~~rust
fn first_word(text: &str) -> &str {
    text.split_whitespace().next().unwrap_or("")
}
~~~

这个签名可以理解成，返回值的生命周期和唯一输入引用相关。

需要同时关联多个输入引用时，常常要显式写出参数之间的关系：

~~~rust
fn select<'a>(left: &'a str, right: &'a str, use_left: bool) -> &'a str {
    if use_left { left } else { right }
}
~~~

生命周期省略可以减少常见函数的噪声，但不会放宽借用规则。编译器无法安全推断时，显式标注只是表达约束，不能掩盖不合法的返回路径。

### 7.4 结构体中的引用

包含引用的结构体需要声明生命周期参数：

~~~rust
struct Announcement<'a> {
    text: &'a str,
}

fn main() {
    let source = String::from("Rust ownership");
    let announcement = Announcement { text: &source };
    println!("{}", announcement.text);
}
~~~

Announcement<'a> 不能比 source 活得更久。工程上如果不需要借用关系，直接让结构体拥有 String 往往更容易存储和传递。

### 7.5 'static 的含义

'static 表示引用在整个程序运行期间都有效。字符串字面量通常具有 'static 生命周期：

~~~rust
let message: &'static str = "compiled into the binary";
~~~

'static 也可以作为类型约束出现，但这不等于值一定被放在全局内存中。拥有类型中的数据只要不包含短生命周期借用，也可能满足某些 'static 约束。不要为了绕过借用错误而随意添加 'static，应该先确认数据真正需要的生命周期。

## 8. 所有权 API 的设计选择

### 8.1 参数应该传值还是传引用

可以按数据的使用意图选择参数形式：

| 参数形式 | 表达的意图 | 常见场景 |
|---|---|---|
| T | 函数接管或消耗所有权 | 保存到结构体、进入线程、消费迭代器 |
| &T | 只读借用 | 查询、格式化、计算 |
| &mut T | 修改调用者的数据 | 原地更新、填充缓冲区 |
| &str | 只读字符串视图 | 同时接受 String 和字符串字面量 |
| &[T] | 只读序列视图 | 同时接受数组、切片和 Vec<T> |
| Option<T> | 值可能不存在 | 可选配置、查找结果 |
| Result<T, E> | 操作可能失败 | 文件、网络、解析、外部系统 |

如果函数需要保存数据，传入 T 通常更清楚。如果函数只在调用期间读取数据，优先考虑借用。不要为了避免移动而无条件使用 clone()。

### 8.2 返回借用还是返回拥有值

返回借用可以减少复制，但调用者必须保证输入在返回值使用期间仍然有效：

~~~rust
fn trim_prefix<'a>(text: &'a str, prefix: &str) -> &'a str {
    text.strip_prefix(prefix).unwrap_or(text)
}
~~~

如果函数需要构造新内容，返回拥有的 String 更直接：

~~~rust
fn with_suffix(text: &str) -> String {
    format!("{text}.log")
}
~~~

可以把是否拥有结果作为 API 的核心语义写进函数签名，而不是依赖文档中的约定。

### 8.3 常见拥有和共享容器

| 类型 | 所有权模型 | 适用场景 |
|---|---|---|
| Box<T> | 单一所有者，数据在堆上 | 递归类型、明确的堆分配、动态大小类型 |
| Rc<T> | 单线程引用计数共享 | 单线程图结构、共享只读数据 |
| Arc<T> | 原子引用计数共享 | 多线程共享所有权 |
| Cell<T> | 单线程内部可变性 | 小型 Copy 值的内部更新 |
| RefCell<T> | 单线程运行时借用检查 | 编译期无法表达但可运行期验证的借用关系 |
| Mutex<T> | 互斥保护可变数据 | 多线程共享并发访问 |
| Cow<'a, T> | 借用优先，必要时拥有 | 可能不修改输入的转换流程 |

Rc 和 RefCell 不能直接替代线程安全设计。跨线程共享通常需要 Arc，可变访问还需要 Mutex 或其他同步原语。它们的完整并发语义会在并发专题中展开。

### 8.4 String、&str 和 UTF-8

Rust 的 String 和 str 保存 UTF-8 字节序列。len() 返回字节数，不是 Unicode 字符数：

~~~rust
fn main() {
    let text = "你好";
    println!("bytes = {}", text.len());
    println!("chars = {}", text.chars().count());
}
~~~

不能用整数索引直接访问 String 的第几个字符，因为一个 Unicode 标量值可能占多个 UTF-8 字节。可以使用 chars()、char_indices() 或明确的字节切片范围。

## 9. 错误处理基础

### 9.1 Option<T> 表示可能不存在

Rust 不用空指针表示没有值。Option<T> 把存在和不存在放进类型：

~~~rust
fn find_user(id: u64) -> Option<&'static str> {
    match id {
        1 => Some("Ada"),
        _ => None,
    }
}

fn main() {
    match find_user(1) {
        Some(name) => println!("user = {name}"),
        None => println!("user not found"),
    }
}
~~~

Option<T> 的常见方法包括 map、and_then、unwrap_or、ok_or 和 is_some。对于必须处理的分支，优先使用 match、if let 或 let else，不要用 unwrap() 掩盖业务逻辑。

### 9.2 Result<T, E> 表示可恢复失败

Result<T, E> 有两个分支：

~~~rust
pub enum Result<T, E> {
    Ok(T),
    Err(E),
}
~~~

一个解析函数可以把输入错误返回给调用者：

~~~rust
fn parse_limit(input: &str) -> Result<u32, std::num::ParseIntError> {
    input.parse::<u32>()
}

fn main() {
    match parse_limit("42") {
        Ok(limit) => println!("limit = {limit}"),
        Err(error) => eprintln!("invalid limit: {error}"),
    }
}
~~~

Result 让错误成为函数签名的一部分。调用者可以记录错误、重试、转换错误类型，或者在边界层决定终止程序。

### 9.3 问号运算符传播错误

问号运算符会在 Ok 或 Some 时取出内部值，在 Err 或 None 时提前返回。下面的函数逐步读取文件并解析整数：

~~~rust
use std::fs;

fn read_limit(path: &str) -> Result<u32, Box<dyn std::error::Error>> {
    let text = fs::read_to_string(path)?;
    let limit: u32 = text.trim().parse::<u32>()?;
    Ok(limit)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let limit = read_limit("limit.txt")?;
    println!("limit = {limit}");
    Ok(())
}
~~~

问号运算符不是捕获异常，也不会自动打印错误。它要求当前函数的返回类型能够承接被传播的错误。

### 9.4 自定义错误类型

当一个模块有多个失败原因时，可以定义枚举错误：

~~~rust
use std::{fmt, num::ParseIntError};

#[derive(Debug)]
enum ConfigError {
    MissingName,
    MissingLimit,
    InvalidLimit(ParseIntError),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::MissingName => write!(formatter, "missing name"),
            Self::MissingLimit => write!(formatter, "missing limit"),
            Self::InvalidLimit(error) => write!(formatter, "invalid limit: {error}"),
        }
    }
}

impl std::error::Error for ConfigError {}
~~~

在大型项目中，可以使用 thiserror 为库错误生成样板代码，使用 anyhow 在应用边界聚合带上下文的错误。它们是生态工具，不能替代对错误边界和恢复策略的设计。

### 9.5 panic!、unwrap() 和 expect()

panic! 表示当前路径无法继续。它适合处理违反程序不变量、测试失败或无法恢复的初始化错误，不适合代替普通输入校验。

~~~rust
fn require_positive(value: i32) -> i32 {
    assert!(value > 0, "value must be positive");
    value
}
~~~

unwrap() 在 Ok 或 Some 时取出值，遇到错误会 panic。expect("message") 还能提供上下文。生产代码中应先判断这个失败是否真的不可能，再决定是否使用它们。

### 9.6 main 返回 Result

命令行程序可以让 main 返回 Result：

~~~rust
use std::error::Error;

fn run() -> Result<(), Box<dyn Error>> {
    println!("run application");
    Ok(())
}

fn main() -> Result<(), Box<dyn Error>> {
    run()
}
~~~

如果返回 Err，运行时会通过 Termination 机制报告失败。应用可以在 main 中统一添加日志、退出码或错误上下文。


## 10. 综合示例：借用输入并传播配置错误

这一节把 Cargo 模块、借用、生命周期和 Result 放在同一个小项目中。项目不依赖第三方 crate，便于直接复制运行。

### 10.1 创建项目

~~~bash
cargo new config_demo
cd config_demo
~~~

项目结构：

~~~text
config_demo/
├── Cargo.toml
└── src/
    ├── config.rs
    └── main.rs
~~~

### 10.2 src/config.rs

~~~rust
use std::{fmt, num::ParseIntError};

#[derive(Debug)]
pub enum ConfigError {
    MissingName,
    MissingLimit,
    InvalidLimit(ParseIntError),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::MissingName => write!(formatter, "missing name"),
            Self::MissingLimit => write!(formatter, "missing limit"),
            Self::InvalidLimit(error) => write!(formatter, "invalid limit: {error}"),
        }
    }
}

impl std::error::Error for ConfigError {}

#[derive(Debug, PartialEq, Eq)]
pub struct Config<'a> {
    pub name: &'a str,
    pub limit: u32,
}

pub fn parse_config(input: &str) -> Result<Config<'_>, ConfigError> {
    let mut name = None;
    let mut limit = None;

    for line in input.lines() {
        let Some((key, value)) = line.split_once('=') else {
            continue;
        };

        match key.trim() {
            "name" => name = Some(value.trim()),
            "limit" => {
                limit = Some(
                    value
                        .trim()
                        .parse::<u32>()
                        .map_err(ConfigError::InvalidLimit)?,
                );
            }
            _ => {}
        }
    }

    let name = name.ok_or(ConfigError::MissingName)?;
    let limit = limit.ok_or(ConfigError::MissingLimit)?;
    Ok(Config { name, limit })
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn parses_valid_config() {
        let input = "name=compiler\nlimit=3\n";
        let config = parse_config(input).expect("valid config");
        assert_eq!(
            config,
            Config {
                name: "compiler",
                limit: 3,
            }
        );
    }

    #[test]
    fn rejects_missing_name() {
        let error = parse_config("limit=3\n").expect_err("name is required");
        assert!(matches!(error, ConfigError::MissingName));
    }
}
~~~

Config<'a> 借用输入字符串中的 name，所以解析函数不需要复制名字。返回值中的生命周期由 input 推导，调用者必须保证输入在 Config 使用期间仍然有效。

### 10.3 src/main.rs

~~~rust
mod config;

use std::error::Error;

fn main() -> Result<(), Box<dyn Error>> {
    let input = "name=compiler\nlimit=3\n";
    let config = config::parse_config(input)?;

    println!("name = {}", config.name);
    println!("limit = {}", config.limit);
    Ok(())
}
~~~

这里的程序流程是：

1. main 创建拥有输入内容的字符串字面量。
2. parse_config 借用输入，并返回一个包含借用字段的 Config。
3. 问号运算符在配置解析失败时把 ConfigError 转换到 Box<dyn Error> 并结束当前函数。
4. Config 在输入仍然有效时被打印。

### 10.4 运行和测试

~~~bash
cargo fmt
cargo check
cargo test
cargo run
cargo clippy --all-targets --all-features -- -D warnings
~~~

预期运行结果：

~~~text
name = compiler
limit = 3
~~~

预期测试结果包含两个通过的测试。Clippy 在当前无依赖项目中也应通过。

### 10.5 改成错误输入

把 main 中的输入改成下面的内容：

~~~rust
let input = "name=compiler\nlimit=not-a-number\n";
~~~

运行程序时，parse_config 会返回 ConfigError::InvalidLimit，问号运算符将错误传回 main，程序以失败状态结束。错误路径没有使用 panic!，调用者可以在 main 中决定如何显示错误和设置退出码。

## 11. 可运行实验和验证清单

### 11.1 实验一，观察移动错误

在临时项目的 src/main.rs 中写入：

~~~rust
fn main() {
    let first = String::from("move");
    let second = first;
    println!("{first}");
    println!("{second}");
}
~~~

运行：

~~~bash
cargo check
~~~

编译器会报告 first 已被移动。把最后两行改为只打印 second，代码就可以通过。

### 11.2 实验二，观察借用冲突

~~~rust
fn main() {
    let mut text = String::from("hello");
    let view = &text;
    text.push_str(" world");
    println!("{view}");
}
~~~

这里 view 在可变操作之后仍然被使用，因此共享借用和可变借用冲突。可以把 println! 提前，或者让修改发生在创建 view 之前。

### 11.3 实验三，观察生命周期关系

~~~rust
fn longest<'a>(left: &'a str, right: &'a str) -> &'a str {
    if left.len() >= right.len() { left } else { right }
}
~~~

把两个字符串放在不同的嵌套作用域中，尝试让结果活得比某个输入更久。借用检查器会要求结果的使用范围不超过它可能引用的输入。

### 11.4 实验四，验证 Cargo target

在项目中分别创建下面的文件：

~~~text
src/main.rs
src/bin/inspect.rs
examples/parse.rs
tests/api.rs
~~~

运行：

~~~bash
cargo run
cargo run --bin inspect
cargo run --example parse
cargo test
cargo metadata --no-deps --format-version 1
~~~

通过这些命令可以观察同一个 package 中不同 target 的发现和构建方式。

### 11.5 本文验证命令

本文写作完成后在仓库环境中执行了以下检查：

~~~bash
rustc --version
cargo --version
cargo new --bin /tmp/rust-ownership-check
cargo fmt --check
cargo check
cargo test
cargo clippy --all-targets --all-features -- -D warnings
npm exec --no -- hexo generate
~~~

Rust 示例使用稳定版 rustc 1.93.1 和 Cargo 1.93.1 验证。Hexo 生成检查用于确认文章 front matter、目录和 Markdown 内容不会破坏站点构建。

## 12. Rust 版本、Edition 和工具差异

### 12.1 Edition 不是编译器版本

Rust edition 是语言语法和名称解析规则的兼容分组。当前常见 edition 包括：

- Rust 2015
- Rust 2018
- Rust 2021
- Rust 2024

一个 crate 在 Cargo.toml 中声明自己的 edition。升级 rustc 不会自动把项目切换到新的 edition，项目可以使用 cargo fix --edition 辅助迁移。

不同 edition 的 crate 可以互相依赖。edition 主要影响 crate 自身的解析和部分语言规则，并不等同于 ABI 版本或运行时版本。

### 12.2 MSRV 和依赖兼容

rust-version 可以声明项目支持的最低 Rust 版本。选择第三方 crate 时，需要确认：

- 依赖要求的最低 Rust 版本是否高于项目 MSRV。
- 依赖使用了哪些 edition 和 feature。
- 目标平台是否提供所需系统库。
- lockfile 是否需要更新。

如果项目对下游用户提供 library，MSRV 应当成为公开兼容策略的一部分，并通过 CI 验证。

### 12.3 stable、beta 和 nightly

稳定版适合生产项目和长期文档。beta 用于提前验证下一版本变化。nightly 提供实验性语言特性，但 nightly 行为和接口可能变化。

使用 nightly 特性时，需要在文章、项目和 CI 中明确标记版本与 feature，不能把实验 API 写成稳定接口。

### 12.4 目标平台和交叉编译

Rust 编译目标由 target triple 描述，例如：

~~~text
aarch64-apple-darwin
x86_64-unknown-linux-gnu
x86_64-pc-windows-msvc
~~~

可以用 rustup target add 安装目标标准库，再通过 Cargo 指定目标：

~~~bash
rustup target add aarch64-unknown-linux-gnu
cargo build --target aarch64-unknown-linux-gnu
~~~

交叉编译还可能需要目标平台的链接器、系统库和 C 依赖。仅安装 Rust 标准库不代表完整工具链已经准备好。

## 13. 常见问题与排错

### 13.1 package 和 crate 有什么区别？

package 是 Cargo 管理的项目边界，一个 package 可以有多个 target。crate 是 rustc 编译的单元，通常一个 target 生成一个 crate。

### 13.2 为什么 String 赋值后原变量不能继续使用？

因为赋值默认移动所有权，Rust 不会自动复制堆缓冲区。需要继续使用原变量时，可以传引用、返回所有权，或者在确实需要独立副本时调用 clone()。

### 13.3 &T 会不会让对象永远存在？

不会。引用不拥有对象，也不会延长对象生命周期。借用检查器要求引用的使用范围不超过所有者的有效范围。

### 13.4 为什么 API 通常使用 &str 而不是 &String？

&str 是字符串切片视图，可以同时接受 String 的借用和字符串字面量，接口耦合更低。只有确实需要 String 特有能力时，才把参数写成 &String。

### 13.5 mut 应该写在哪里？

let mut value 表示绑定可以改变。&mut value 表示创建可变借用。函数参数 &mut T 表示函数可以通过该引用修改调用者的数据。

### 13.6 Result 和 panic! 怎么选择？

调用者可能处理的失败应该通过 Result 返回。违反程序不变量、测试失败或无法恢复的内部状态可以使用 panic!。不要用 unwrap() 替代输入校验和外部系统错误处理。

### 13.7 问号运算符会自动记录日志吗？

不会。问号运算符只负责成功值提取或错误提前返回。日志、上下文、用户提示和退出码需要由边界层决定。

### 13.8 借用检查器报 E0499 或 E0502 怎么办？

E0499 通常表示同一时间存在多个可变借用，E0502 通常表示共享借用和可变借用重叠。先把长函数拆成更小作用域，再检查引用的最后一次使用位置，必要时改用切片、拥有值或重新设计 API。

### 13.9 为什么不能直接索引字符串？

Rust 的 String 是 UTF-8 字节序列，一个字符可能占多个字节。直接整数索引无法保证落在合法字符边界上。使用 chars()、char_indices() 或明确的字节范围可以表达真正的访问意图。

### 13.10 Rc<RefCell<T>> 能代替 Arc<Mutex<T>> 吗？

不能直接替代。Rc 和 RefCell 是单线程设计，Arc 和 Mutex 用于跨线程共享和同步。选择类型时要先明确线程边界和所有权关系。

## 14. 工程选型建议

可以先用下面的默认决策表：

| 问题 | 默认选择 | 需要重新评估的情况 |
|---|---|---|
| 只读传参 | &T、&str、&[T] | 函数需要保存数据或取得所有权 |
| 修改调用者数据 | &mut T | 修改后不应暴露共享状态 |
| 返回计算结果 | T 或 String | 结果很大且明确来自输入时可返回借用 |
| 可选值 | Option<T> | 需要区分多个缺失原因时使用专门枚举 |
| 可恢复失败 | Result<T, E> | 违反内部不变量时才考虑 panic |
| 单线程共享 | Rc<T> | 需要可变性时配合 RefCell<T>，并控制循环引用 |
| 多线程共享 | Arc<T> | 需要可变性时配合 Mutex<T> 或其他同步原语 |
| 解析配置 | 自定义错误枚举 | 应用边界可用 anyhow 聚合上下文 |
| 库错误 | 具体错误类型 | 多层应用边界可转成统一报告类型 |
| 低层资源 | 拥有资源的结构体并实现 Drop | FFI 资源需要额外保证释放顺序和线程约束 |

工程中最重要的判断不是怎样让编译器不报错，而是确认每个函数的所有权、借用和错误边界是否表达了真实业务关系。clone()、'static、unwrap() 和 Arc<Mutex<_>> 都是有用工具，但不应作为绕过设计问题的默认手段。

## 15. 总结

Rust 的基础主线可以记成下面几组关系：

1. Cargo package 管理项目，target 形成 crate，crate 通过 module tree 组织代码。
2. rustc 编译 crate，Cargo 负责依赖、目标、构建、测试、文档和工作流。
3. 所有权决定谁负责一个值，移动把所有权转给新变量，Copy 和 Clone 表达不同的复制语义。
4. 借用让代码临时访问数据，&T 支持共享读取，&mut T 要求独占修改。
5. 生命周期描述引用有效性的关系，显式标注不会延长对象寿命。
6. String 和 Vec<T> 适合拥有数据，&str 和 &[T] 适合表达借用视图。
7. Option<T> 表示可能不存在，Result<T, E> 表示可能失败，问号运算符负责把错误沿调用链传播。
8. 版本、edition、MSRV、目标平台和 Cargo.lock 共同决定工程的可复现性。

当程序的 API 把所有权、借用和错误路径写进类型之后，很多资源管理规则就可以由编译器持续检查。后续学习 trait、泛型、并发和异步时，仍然可以沿着同一条主线追问数据由谁拥有、在哪里被借用、何时释放以及失败如何传播。

## 16. 参考依据

本文主要依据以下官方资料：

- [The Rust Reference：Crates and source files](https://doc.rust-lang.org/reference/crates-and-source-files.html)
- [The Rust Reference：Modules](https://doc.rust-lang.org/reference/items/modules.html)
- [The Rust Reference：Linkage](https://doc.rust-lang.org/reference/linkage.html)
- [The Cargo Book：Package Layout](https://doc.rust-lang.org/cargo/guide/project-layout.html)
- [The Cargo Book：Cargo Targets](https://doc.rust-lang.org/cargo/reference/cargo-targets.html)
- [The Cargo Book：Manifest Format](https://doc.rust-lang.org/cargo/reference/manifest.html)
- [The Rust Programming Language：References and Borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html)
- [The Rust Programming Language：Validating References with Lifetimes](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html)
- [The Rust Programming Language：Editions](https://doc.rust-lang.org/book/appendix-05-editions.html)

Rust 版本、Cargo 行为和第三方 crate 支持会随工具链演进。涉及 MSRV、edition、feature 或实验性 API 时，应以项目实际工具链和官方文档为准。
