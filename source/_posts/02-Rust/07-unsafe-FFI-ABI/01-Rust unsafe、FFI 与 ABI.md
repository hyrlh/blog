---
title: Rust unsafe、FFI 与 ABI
date: 2026-12-28 00:50:00
tags:
  - Rust
  - unsafe
  - FFI
  - ABI
  - no_std
  - Rust 2024
categories:
  - Rust
comments: true
---
本文解释 Rust 的 `unsafe` 边界、原始指针、未初始化内存、C ABI、跨语言所有权和库产物。重点不是鼓励绕过借用检查，而是建立一套可审查、可测试、可回滚的 unsafe 和 FFI 工程方法。

## 0. 文章定位和验证基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85 |
| 验证平台 | macOS arm64，Apple Clang 21，stable-aarch64-apple-darwin |
| 前置知识 | 所有权、生命周期、trait、并发和 Cargo 构建 |
| 覆盖范围 | unsafe block、裸指针、MaybeUninit、repr、extern C、C 字符串、库类型和 ABI |
| 不覆盖 | 具体操作系统内核 ABI、完整 bindgen/cbindgen 工作流和嵌入式 HAL |

标准库 unsafe 示例和一个 C/Rust 链接示例会在本机验证。跨平台 ABI、第三方绑定生成器和目标平台链接器差异属于未验证范围。

## 1. unsafe 的真实含义

`unsafe` 不会关闭所有 Rust 检查。它只允许执行一组编译器无法自动证明安全的操作，同时仍然保留类型检查、借用检查和大部分静态检查。

典型 unsafe 操作包括：

- 解引用裸指针
- 调用 unsafe 函数
- 访问 union 字段
- 修改可变静态变量
- 使用 `extern` FFI
- 实现 unsafe trait
- 通过 `unsafe` 属性声明符号或布局契约

```rust
let value = 42u32;
let pointer = &value as *const u32;
let copied = unsafe { *pointer };
assert_eq!(copied, 42);
```

unsafe block 的存在应当对应一个可说明的安全前提。不要使用“这里应该没问题”作为安全论证。

## 2. 裸指针和有效性前提

### 2.1 裸指针不提供所有权

`*const T` 和 `*mut T` 只表示地址，不表示对象仍然存在、可读、可写或满足对齐。

```rust
let mut value = 10u32;
let pointer = &mut value as *mut u32;

unsafe {
    *pointer += 1;
}
assert_eq!(value, 11);
```

安全前提包括：

- 指针非空
- 指向有效对象
- 满足对齐
- 访问权限正确
- 生命周期仍然覆盖访问
- 不违反别名和可变访问规则

### 2.2 `null` 和 `NonNull`

需要表达“可能为空”的 C 指针时，使用 `*mut T` 或 `Option<NonNull<T>>`。`NonNull<T>` 表达非空指针，但不自动保证对象有效。

```rust
use std::ptr::NonNull;

let mut value = 1u32;
let pointer = NonNull::new(&mut value as *mut u32).unwrap();
unsafe {
    *pointer.as_ptr() += 1;
}
```

`NonNull` 适合数据结构内部表示，仍需要在 API 文档中说明所有权和有效性。

### 2.3 裸指针算术和 provenance

指针偏移只能在合法分配和对象边界内进行。不要把整数随意转换成地址，也不要假设两个独立对象可以通过地址比较建立所有权关系。现代 Rust 对 pointer provenance 的规则仍在发展，底层代码应尽量保留来源明确的指针。

## 3. 不要用 `mem::transmute` 代替设计

`transmute` 按位重解释两个同样大小的类型，安全前提非常严格。

多数场景应优先使用：

- `From`、`TryFrom`
- `to_ne_bytes`、`from_ne_bytes`
- `ptr::cast`
- `slice::from_raw_parts`
- `MaybeUninit`
- `repr(transparent)` 新类型

只有在布局、有效位模式和生命周期都能证明时，才考虑 `transmute`。公共库应把这种操作隔离到极小的内部模块，并配套测试。

## 4. MaybeUninit 管理未初始化内存

### 4.1 部分初始化数组

```rust
use std::mem::MaybeUninit;

let mut values: [MaybeUninit<u32>; 4] = [const { MaybeUninit::uninit() }; 4];
for (index, value) in values.iter_mut().enumerate() {
    value.write(index as u32);
}

let values = unsafe { std::mem::transmute::<_, [u32; 4]>(values) };
assert_eq!(values, [0, 1, 2, 3]);
```

上面的转换只有在每个元素都已经初始化且数组布局适配时才安全。更复杂的初始化应使用库中已有的安全抽象，避免手写 drop guard。

### 4.2 初始化失败时的清理

如果初始化中途失败，已经写入的元素必须被正确 drop。生产代码应使用 `MaybeUninit` 的安全辅助方法、初始化计数和 guard，不能简单地把内存转换成完整数组。

## 5. 表示和布局

### 5.1 `repr(Rust)` 不承诺 C 布局

默认 `repr(Rust)` 只保证 Rust 编译器需要的布局约束，不适合跨语言或持久化格式。

```rust
#[repr(C)]
#[derive(Debug, Copy, Clone)]
struct Point {
    x: i32,
    y: i32,
}
```

`repr(C)` 适合与 C struct、网络协议和固定 ABI 交互，但还要确认字段类型、填充、对齐、字节序和所有权。

### 5.2 `repr(transparent)`

单字段透明包装可以保持底层 ABI 表示。

```rust
#[repr(transparent)]
struct UserId(u64);
```

它适合为外部句柄增加类型安全。透明表示不等于类型可以安全地在任意语言间传递，仍要检查调用约定和有效值范围。

### 5.3 枚举布局

Rust enum 默认布局不适合直接映射 C enum。FFI 时可以使用 `#[repr(C)]` 或显式整数表示，并处理未知值。

## 6. C ABI 和 unsafe extern

### 6.1 C 函数声明

Rust 2024 推荐把外部声明放在 `unsafe extern` block 中。

```rust
unsafe extern "C" {
    fn c_add(left: i32, right: i32) -> i32;
}

fn add_from_c(left: i32, right: i32) -> i32 {
    unsafe { c_add(left, right) }
}
```

`unsafe extern` 表示声明者承诺外部符号和签名正确。真正调用时仍然需要 unsafe block。

### 6.2 调用约定

常见 ABI 包括：

- `extern "C"`
- `extern "system"`
- Rust 默认 ABI，不能作为稳定跨语言 ABI

不要把 Rust 默认函数直接暴露给 C。跨语言入口应明确 `extern "C"`，并定义稳定的参数和错误约定。

### 6.3 C 字符串

C 字符串以 NUL 结尾，不能直接当作 Rust `&str`。

```rust
use std::ffi::{CStr, CString};
use std::os::raw::c_char;

fn to_c_string(text: &str) -> CString {
    CString::new(text).expect("text must not contain NUL")
}

unsafe fn from_c_string(pointer: *const c_char) -> Option<String> {
    if pointer.is_null() {
        return None;
    }
    unsafe { CStr::from_ptr(pointer) }.to_str().ok().map(str::to_owned)
}
```

转换时要明确谁分配、谁释放、编码是否为 UTF-8，以及字符串是否允许内部 NUL。

## 7. 跨语言所有权和错误边界

### 7.1 谁分配谁释放

最安全的 FFI API 通常提供成对函数：

```text
rust_create() -> handle
rust_destroy(handle)
```

不要让 C 调用者用自己的 `free` 释放 Rust 的 `Box`，也不要让 Rust 直接释放 C runtime 分配的内存。

### 7.2 句柄设计

可以把 `Box<T>` 转成不透明指针，并提供显式释放函数。所有函数都必须检查空指针、重复释放和错误句柄。

```rust
#[repr(C)]
pub struct Context {
    value: u32,
}

#[unsafe(no_mangle)]
pub extern "C" fn context_new(value: u32) -> *mut Context {
    Box::into_raw(Box::new(Context { value }))
}

#[unsafe(no_mangle)]
pub unsafe extern "C" fn context_free(pointer: *mut Context) {
    if !pointer.is_null() {
        unsafe { drop(Box::from_raw(pointer)); }
    }
}
```

`context_free` 的安全契约是：指针必须来自 `context_new`，只能释放一次，并且没有其他线程继续使用它。Rust 2024 中 `unsafe` 函数内部仍应把具体 unsafe 操作包在显式 unsafe block 中。

### 7.3 panic 不能跨 ABI 边界

不要让 Rust panic 穿过 C ABI。入口函数应捕获或避免 panic，并返回错误码、状态结构或空句柄。反向调用 C callback 时，也要明确 C 是否可能长跳转或抛出异常。

## 8. 导出符号和库产物

### 8.1 `no_mangle` 是 unsafe 属性

Rust 2024 要求把改变符号名的属性写成 unsafe attribute。

```rust
#[unsafe(no_mangle)]
pub extern "C" fn version() -> u32 {
    1
}
```

这表示作者承诺符号名不会和其他符号冲突，ABI 和导出规则也已经设计好。

### 8.2 Cargo crate-type

```toml
[lib]
crate-type = ["cdylib", "staticlib", "rlib"]
```

| 类型 | 用途 |
|---|---|
| `rlib` | Rust crate 之间链接 |
| `staticlib` | 生成静态库供 C/C++ 等链接 |
| `cdylib` | 生成 C ABI 动态库 |
| `dylib` | Rust 动态库，通常要求 Rust 生态一致 |
| `lib` | 由 Cargo 根据平台选择默认库类型 |

跨语言发布通常选择 `staticlib` 或 `cdylib`，同时发布头文件、错误码、内存释放函数和版本兼容说明。

## 9. FFI 验证示例

C 文件：

```c
// add.c
int c_add(int left, int right) {
    return left + right;
}
```

Rust 文件：

```rust
unsafe extern "C" {
    fn c_add(left: i32, right: i32) -> i32;
}

fn main() {
    let value = unsafe { c_add(2, 3) };
    println!("{value}");
}
```

验证命令：

```bash
clang -c add.c -o add.o
ar rcs libadd.a add.o
rustc --edition=2024 ffi_main.rs -L . -l static=add -o ffi_demo
./ffi_demo
```

预期输出：

```text
5
```

这个实验只验证当前 macOS 进程中的 C ABI 调用，不代表其他平台、编译器、链接器和结构体布局都相同。

## 10. no_std 和嵌入式边界

`#![no_std]` 只移除标准库，不会自动提供分配器、线程、文件系统或 panic 处理。

```rust
#![no_std]

pub fn add(left: u32, right: u32) -> u32 {
    left + right
}
```

使用 `alloc` 需要目标平台提供 allocator。嵌入式项目还要处理：

- `#[panic_handler]`
- linker script
- 中断向量
- volatile MMIO
- 设备寄存器的并发访问
- 目标架构的 ABI

这些内容通常由 HAL、运行时和板级支持包协作完成，不能只靠 `unsafe` block 解决。

## 11. 版本和平台差异

| 能力 | 稳定情况 | 本文说明 |
|---|---|---|
| unsafe block、裸指针 | Rust 核心能力 | 安全契约必须由作者维护 |
| `repr(C)`、`repr(transparent)` | 稳定 | 仍需验证字段和平台布局 |
| `MaybeUninit` | 标准库稳定 | 部分初始化清理必须正确 |
| `extern "C"` | 稳定 | 调用约定和签名必须一致 |
| Rust 2024 unsafe extern | 新 edition 语法要求更明确 | 以 rustc 1.93.1 验证 |
| unsafe attributes | Rust 2024 强调显式安全属性 | `#[unsafe(no_mangle)]` |
| `static mut` | 风险高 | 优先使用 OnceLock、Mutex 或原子 |
| `panic=abort` | Cargo profile 配置 | 不能替代 ABI 错误设计 |

### MSRV 说明

Rust 2024 的最低工具链是 1.85。本文使用 1.93.1 验证 `unsafe extern` 和 unsafe attribute 语法。项目如果需要更低 MSRV，应单独检查 edition、属性语法和标准库 API。

## 12. 实验和验证清单

### 12.1 验证原始指针边界

把指针指向局部变量并在变量仍然存活时访问。不要把指针保存到变量作用域之外，这类错误可能编译通过但运行未定义。

### 12.2 验证 C ABI

按第 9 节编译 C object 和 Rust 主程序，检查输出。修改 C 函数签名后重新编译，观察链接或类型错误。

### 12.3 验证 `repr(C)`

在 C 和 Rust 两边定义相同字段，打印 `sizeof` 和字段值。更换字段顺序或类型后检查差异。

### 12.4 验证 no_std

使用 `rustc --crate-type lib` 编译最小 no_std 库。目标平台、panic handler 和链接完整性需要单独的交叉编译项目。

### 12.5 本文验证命令

```bash
rustc --version
cargo --version
rustc --edition=2024 unsafe_pointer.rs
clang -c add.c -o add.o
ar rcs libadd.a add.o
rustc --edition=2024 ffi_main.rs -L . -l static=add -o ffi_demo
./ffi_demo
rustc --edition=2024 --crate-type lib nostd.rs
cargo clippy --all-targets --all-features -- -D warnings
```

裸指针、C ABI 链接和 no_std 最小库已在 Rust 1.93.1、Apple Clang 21、macOS arm64 验证。未验证 Windows ABI、Linux/glibc、跨架构结构体布局、bindgen/cbindgen、WASM FFI 和具体嵌入式 HAL。

## 13. 工程选型

| 需求 | 默认方案 | 风险控制 |
|---|---|---|
| C 兼容数据结构 | `#[repr(C)]` | 固定字段类型、对齐和版本 |
| 透明句柄 | `#[repr(transparent)]` 新类型 | 明确有效值和释放函数 |
| 外部字符串 | `CString`/`CStr` | NUL、编码和所有权 |
| 未初始化缓冲区 | `MaybeUninit` | 初始化计数和 drop guard |
| 跨语言错误 | 错误码或状态结构 | 不让 panic 穿 ABI |
| Rust 动态库 | `cdylib` | 符号、版本和运行库 |
| C 静态链接 | `staticlib` | 链接器、目标平台和 allocator |
| 底层设备访问 | 小范围 unsafe 模块 | 安全注释、测试和硬件文档 |

## 14. 常见问题与排错

### 14.1 unsafe 会让 Rust 没有安全保证吗？

unsafe 只表示局部代码需要人工证明。它不会自动取消其他代码的类型检查，但如果安全契约错误，整个程序仍可能出现未定义行为。

### 14.2 `repr(C)` 能保证所有平台字节完全相同吗？

不能。它定义 C 兼容布局规则，但字段大小、对齐、字节序和 ABI 仍与目标平台有关。

### 14.3 为什么不能直接把 Rust String 传给 C？

String 的布局和所有权属于 Rust。C 需要 NUL 结尾指针、长度和明确释放规则，应使用 CStr/CString 或自定义 FFI 结构。

### 14.4 `extern "C"` 能阻止 panic 吗？

不能。它只定义调用约定。入口函数仍需避免或捕获 panic，不能让 panic 跨越 C ABI。

### 14.5 为什么 no_std 还需要 linker 和 panic handler？

移除标准库后，程序仍需要启动、内存布局、panic 行为和目标平台运行时。这些职责由平台运行时、链接脚本或嵌入式框架提供。

### 14.6 `unsafe fn` 内部是不是所有操作都不用 unsafe block？

Rust 2024 鼓励并通过 lint 约束在 unsafe fn 内部仍使用显式 unsafe block，让每个危险操作都可定位和审查。

## 15. 总结

1. unsafe 是人工维护的安全契约，不是关闭编译器的开关。
2. 裸指针只表示地址，非空、有效、对齐、生命周期和别名规则都需要独立证明。
3. `repr(C)`、extern C、CString 和显式释放函数共同构成可维护的 FFI 边界。
4. `MaybeUninit` 和句柄 API 能表达底层资源，但初始化、析构、panic 和错误码必须完整设计。
5. no_std、WASM 和嵌入式环境需要额外运行时、链接器和平台约束，不能把宿主机验证直接外推。

## 16. 参考依据和关联篇目

### 参考依据

- Rust Reference，unsafe、type layout、ABI 和 attributes
- Rustonomicon，unsafe Rust 和 FFI 章节
- `std::ptr`、`std::mem::MaybeUninit`、`std::ffi`
- Cargo Profiles 和 crate types 文档
- Rust 2024 Edition Guide

### 关联篇目

- [Rust 并发、Send/Sync 与内存模型](../06-并发内存模型/01-Rust%20并发、Send-Sync%20与内存模型/)
- Rust 工具链、测试、性能和发布
- Rust Tokio、网络、WebAssembly 与嵌入式专题
