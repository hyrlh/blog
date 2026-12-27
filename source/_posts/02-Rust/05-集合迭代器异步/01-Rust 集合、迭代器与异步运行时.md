---
title: Rust 集合、迭代器与异步运行时
date: 2026-12-28 00:30:00
tags:
  - Rust
  - 集合
  - 迭代器
  - 异步
  - Tokio
  - Rust 2024
categories:
  - Rust
comments: true
---
本文从数据结构、借用迭代和异步执行三个层次解释 Rust 的集合、Iterator、Future 与运行时。标准库集合部分可以直接在本地验证，Tokio 运行时部分会明确区分稳定语言机制、运行时 API 和未验证的第三方依赖。

## 0. 文章定位和验证基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85 |
| 验证平台 | macOS arm64，stable-aarch64-apple-darwin |
| 前置知识 | 所有权、借用、trait、泛型和 Result |
| 覆盖范围 | Vec、Map、Set、String、切片、Iterator、惰性计算、Future、Waker、Tokio 运行时和任务模型 |
| 不覆盖 | Tokio 内部调度器实现、完整 Stream 生态、异步网络框架性能基准 |

本文标准库示例不需要外部依赖。Tokio 示例使用 `tokio = "1"` 的概念接口，具体 crate 版本、feature 和 MSRV 需要在项目中锁定后再验证。

## 1. 集合选择先看所有权和访问模式

### 1.1 常用集合总表

| 类型 | 主要特征 | 常见场景 |
|---|---|---|
| `Vec<T>` | 连续内存、随机访问、尾部增删快 | 默认动态数组 |
| `VecDeque<T>` | 环形缓冲、两端操作 | 队列、滑动窗口 |
| `LinkedList<T>` | 节点分配、指针跳转 | 很少直接使用 |
| `HashMap<K, V>` | 哈希查找，平均 O(1) | key-value 索引 |
| `HashSet<T>` | 哈希集合 | 去重、成员判断 |
| `BTreeMap<K, V>` | 有序 key，范围查询 | 排序映射、范围遍历 |
| `BTreeSet<T>` | 有序集合 | 去重并保持排序 |
| `BinaryHeap<T>` | 优先队列 | 最大值或最小值调度 |
| `String` | UTF-8 拥有字符串 | 文本数据 |
| `&str` | UTF-8 借用切片 | 只读文本参数 |

默认优先使用 `Vec`。只有访问模式、排序要求或内存布局明确需要时才替换为其他结构。

### 1.2 容量和长度

`len` 表示当前元素数量，`capacity` 表示无需重新分配时可以容纳的数量。

```rust
let mut values = Vec::with_capacity(4);
values.push(1);
values.push(2);
assert_eq!(values.len(), 2);
assert!(values.capacity() >= 4);
```

如果能预估元素数量，使用 `with_capacity` 可以减少扩容。不要把 capacity 当作逻辑长度，也不要读取未初始化元素。

### 1.3 借用切片

```rust
fn sum(values: &[i32]) -> i32 {
    values.iter().sum()
}

let values = vec![1, 2, 3];
assert_eq!(sum(&values), 6);
```

使用 `&[T]` 可以同时接受数组、Vec 和其他连续存储的切片。函数通常不需要写成 `&Vec<T>`。

## 2. Vec、String 和所有权

### 2.1 Vec 的移动和借用

```rust
let values = vec![1, 2, 3];
let moved = values;
// values.push(4); // values 的所有权已经移动

let length = moved.len();
assert_eq!(length, 3);
```

只读访问使用 `&values`，可变修改使用 `&mut values`，需要转移每个元素时才使用 `into_iter()`。

### 2.2 String 是 UTF-8 字节集合

Rust 的 `String` 持有 UTF-8 字节，不能按整数索引“字符”。

```rust
let text = String::from("你好");
assert_eq!(text.len(), 6); // UTF-8 字节数
assert_eq!(text.chars().count(), 2); // Unicode scalar value 数量
```

`bytes()` 适合协议和 ASCII 处理，`chars()` 适合 Unicode scalar value，用户可见字符的分割还可能需要 grapheme 库。

## 3. Map、Set 和 Entry API

### 3.1 HashMap 基础

```rust
use std::collections::HashMap;

let mut counts = HashMap::new();
counts.insert("rust", 1);
counts.entry("rust").and_modify(|value| *value += 1).or_insert(1);
assert_eq!(counts["rust"], 2);
```

`entry` 可以在一次查找中处理存在和不存在两种情况，避免重复查询和竞态式逻辑。

### 3.2 借用 key 和生命周期

```rust
use std::collections::HashMap;

let mut map: HashMap<String, usize> = HashMap::new();
let key = String::from("name");
map.insert(key.clone(), 1);
assert_eq!(map.get(&key), Some(&1));
```

如果 map 保存借用 key，key 的生命周期必须覆盖 map。跨线程或跨任务保存时，通常使用拥有的 `String`、`Arc<str>` 或稳定的 ID。

### 3.3 BTreeMap 的有序遍历

```rust
use std::collections::BTreeMap;

let mut values = BTreeMap::new();
values.insert(3, "c");
values.insert(1, "a");
let keys: Vec<_> = values.keys().copied().collect();
assert_eq!(keys, vec![1, 3]);
```

需要范围查询和稳定排序时，BTreeMap 通常比 HashMap 更合适。

## 4. Iterator 是惰性数据流

### 4.1 `iter`、`iter_mut` 和 `into_iter`

| 方法 | 元素类型 | 所有权 |
|---|---|---|
| `iter()` | `&T` | 借用 |
| `iter_mut()` | `&mut T` | 可变借用 |
| `into_iter()` | `T` | 消费集合 |

```rust
let mut values = vec![1, 2, 3];

for value in values.iter_mut() {
    *value *= 2;
}

let doubled: Vec<_> = values.into_iter().map(|value| value + 1).collect();
assert_eq!(doubled, vec![3, 5, 7]);
```

`into_iter` 在不同容器和 edition 语境中有历史差异。对表达意图最清晰的写法是显式调用 `iter`、`iter_mut` 或 `into_iter`。

### 4.2 适配器是惰性的

```rust
let result: Vec<_> = (0..10)
    .filter(|value| value % 2 == 0)
    .map(|value| value * value)
    .take(3)
    .collect();

assert_eq!(result, vec![0, 4, 16]);
```

`filter`、`map`、`take` 只构造新的 iterator。遇到 `collect`、`sum`、`count`、`for_each` 等消费方法时，计算才真正发生。

### 4.3 `collect` 的目标类型

```rust
let values: Vec<u32> = (0..4).collect();
let set: std::collections::HashSet<u32> = values.iter().copied().collect();
```

当目标类型不明确时，使用 turbofish 或变量类型帮助编译器推导。

```rust
let values = (0..4).collect::<Vec<u32>>();
```

### 4.4 Result 和 Option 的迭代

`Iterator` 可以和 `Result`、`Option` 组合。

```rust
fn parse_all(values: &[&str]) -> Result<Vec<u32>, std::num::ParseIntError> {
    values.iter().map(|value| value.parse::<u32>()).collect()
}

assert_eq!(parse_all(&["1", "2"]).unwrap(), vec![1, 2]);
```

`collect` 会在第一个 `Err` 出现时返回错误。需要收集所有错误时，应显式设计错误聚合逻辑。

## 5. 自定义 Iterator

实现 `Iterator` 只需要提供 `next`。其他很多适配器会自动复用它。

```rust
struct Counter {
    current: u32,
    end: u32,
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.current >= self.end {
            None
        } else {
            let value = self.current;
            self.current += 1;
            Some(value)
        }
    }
}

let values: Vec<_> = Counter { current: 0, end: 3 }.collect();
assert_eq!(values, vec![0, 1, 2]);
```

需要双向遍历、精确长度或并行优化时，可以额外实现 `DoubleEndedIterator`、`ExactSizeIterator` 和相关 marker trait，但必须保持契约正确。

## 6. Future 是未完成的计算

### 6.1 async 函数返回 Future

```rust
async fn answer() -> u32 {
    42
}
```

调用 `answer()` 不会立即执行函数体，而是得到一个实现 `Future<Output = u32>` 的值。Future 只有被 executor poll 时才会推进。

### 6.2 await 只在 async 上下文中使用

```rust
async fn compute() -> u32 {
    let first = answer().await;
    first + 1
}
```

`await` 允许当前任务在 Future 未完成时让出执行权。它不等于创建新线程，也不保证并行。

### 6.3 Future、Pin 和 Waker

`Future::poll` 接收 `Pin<&mut Self>` 和 `Context`。Future 返回：

- `Poll::Ready(value)`，计算完成
- `Poll::Pending`，尚未完成，并应通过 Waker 通知 executor 之后再次 poll

大多数业务代码不需要手写 `poll`。理解这层机制有助于分析阻塞、丢失唤醒和自定义异步原语。

## 7. 最小无依赖 executor

为了在没有第三方 crate 的环境中验证 Future 的基本机制，下面实现一个只适合立即完成 Future 的简单 `block_on`。

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll, RawWaker, RawWakerVTable, Waker};

fn noop_raw_waker() -> RawWaker {
    fn clone(_: *const ()) -> RawWaker { noop_raw_waker() }
    fn wake(_: *const ()) {}
    fn wake_by_ref(_: *const ()) {}
    fn drop(_: *const ()) {}

    RawWaker::new(
        std::ptr::null(),
        &RawWakerVTable::new(clone, wake, wake_by_ref, drop),
    )
}

fn block_on<F: Future>(mut future: F) -> F::Output {
    let waker = unsafe { Waker::from_raw(noop_raw_waker()) };
    let mut context = Context::from_waker(&waker);
    let mut future = unsafe { Pin::new_unchecked(&mut future) };

    loop {
        match future.as_mut().poll(&mut context) {
            Poll::Ready(value) => return value,
            Poll::Pending => std::thread::yield_now(),
        }
    }
}

async fn answer() -> u32 {
    42
}

fn main() {
    let value = block_on(answer());
    println!("{value}");
}
```

这个 executor 不能驱动真正的 I/O Future，因为它没有注册事件源，也没有在 `wake` 时重新调度任务。它只用于观察语言层的 Future poll 模型。

## 8. Tokio 运行时的职责

Tokio 是异步 runtime，不是 Rust 语言本身。它通常提供：

- 多线程或当前线程 runtime
- task 调度和 `spawn`
- 定时器
- TCP、UDP、文件和信号等异步 I/O
- channel、同步原语和取消组合

最小示例的结构如下：

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let task = tokio::spawn(async {
        tokio::time::sleep(std::time::Duration::from_millis(10)).await;
        42
    });

    println!("{}", task.await?);
    Ok(())
}
```

对应的 `Cargo.toml` 可以写成：

```toml
[dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread", "time"] }
```

第三方 crate 的具体版本、feature 和 MSRV 应锁入项目的 `Cargo.lock`，不能把 `version = "1"` 直接当作文章验证版本。

## 9. 异步任务、取消和背压

### 9.1 `spawn` 和 `join`

`spawn` 返回任务句柄。任务可能比创建者存活更久，也可能因 runtime 关闭而被取消。

```rust
let handle = tokio::spawn(async { 7u32 });
let value = handle.await?;
```

任务句柄的错误应区分任务 panic、取消和业务返回错误。

### 9.2 select 和取消

异步系统通常需要同时等待多个事件，例如请求、超时和关闭信号。Tokio 的 `select!` 可以表达这个结构，但每个分支的取消安全性要查对应 API 文档。

```rust
// 仅示意，需 Tokio 依赖
loop {
    tokio::select! {
        message = receiver.recv() => { /* 处理消息 */ }
        _ = tokio::time::sleep(timeout) => { /* 超时 */ }
        _ = shutdown.recv() => { break; }
    }
}
```

### 9.3 背压

无界 channel 和无限制 task 会把流量问题转化为内存问题。生产代码要明确：

- channel 容量
- 丢弃策略
- 超时
- 最大并发任务数
- 关闭时的 drain 行为

## 10. 集合和异步组合示例

```rust
use std::collections::HashMap;

fn summarize(values: &[&str]) -> Result<HashMap<String, usize>, std::num::ParseIntError> {
    values
        .iter()
        .map(|text| text.parse::<u32>().map(|value| (text.to_string(), value as usize)))
        .collect()
}

fn main() -> Result<(), std::num::ParseIntError> {
    let map = summarize(&["10", "20"])?;
    let total: usize = map.values().copied().sum();
    println!("total={total}");
    Ok(())
}
```

这个示例没有异步依赖，先验证集合、Iterator 和 Result 的组合，再把同一段逻辑放入 Tokio task。分层验证比一开始引入网络和 runtime 更容易定位问题。

## 11. 版本、平台和依赖差异

| 能力 | 稳定情况 | 本文说明 |
|---|---|---|
| `Vec`、Map、Set、Iterator | 标准库稳定能力 | 以 Rust 2024 为基线 |
| `async`/`await` | Rust 1.39 稳定 | 语言只提供 Future 机制，不提供 runtime |
| `std::future::Future` | 标准库稳定 | 需要 executor 驱动 |
| Tokio 1.x | 外部生态 runtime | 版本、feature 和 MSRV 由项目锁定 |
| `into_iter` 语义 | Edition 和容器类型有历史差异 | 推荐显式写出意图 |
| `HashMap` 哈希策略 | 实现和随机种子相关 | 不要依赖遍历顺序 |
| WASM/嵌入式 async runtime | 生态实现差异 | 见后续生态专题 |

## 12. 实验和验证清单

### 12.1 观察迭代器惰性

构造 `map` 后不调用消费方法，观察闭包不会执行。再添加 `collect` 或 `for_each`，比较输出。

### 12.2 比较三种迭代方式

分别使用 `iter`、`iter_mut` 和 `into_iter`，记录变量能否继续使用以及元素是否被移动。

### 12.3 运行无依赖 executor

将第 7 节代码保存为 `src/main.rs`，使用 `cargo run` 验证 Future 的最小 poll 过程。

### 12.4 验证 Tokio task

在网络可用且依赖锁定后，创建 Tokio 项目，运行 `cargo check`、`cargo test` 和 `cargo run`。本文没有把当前环境的 Tokio 下载作为已完成验证。

### 12.5 本文验证命令

```bash
rustc --version
cargo --version
cargo new --bin collections_demo
cd collections_demo
cargo fmt --check
cargo test
cargo run
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
```

标准库集合、Iterator、Future 和无依赖 executor 示例已在 Rust 1.93.1、Cargo 1.93.1、macOS arm64 验证。未验证 Tokio、网络框架、Stream 生态和其他目标平台的调度行为。

## 13. 工程选型

| 需求 | 默认选择 | 边界 |
|---|---|---|
| 动态连续数组 | `Vec<T>` | 中间插入成本高 |
| 队列 | `VecDeque<T>` | 明确两端访问 |
| 有序范围查询 | `BTreeMap` | 常数开销和内存布局不同 |
| 只读参数 | `&[T]`、`&str` | 受借用生命周期约束 |
| 延迟数据处理 | Iterator | 避免无意义中间集合 |
| 异步 I/O | Tokio 或其他 runtime | 需要锁版本、feature 和 MSRV |
| 短任务并发 | runtime task | 明确取消和背压 |
| CPU 密集计算 | 线程池或专用 worker | 不要阻塞异步 executor |

## 14. 常见问题与排错

### 14.1 为什么 `Vec` 不是所有场景的默认答案？

`Vec` 是最常用的默认结构，但队列、排序映射、去重集合和优先队列有不同访问模式。先写清楚操作，再选择集合。

### 14.2 为什么 `collect` 有时推导失败？

迭代器只提供元素类型，目标集合可能有多个实现。给变量加类型或使用 turbofish 指定目标集合。

### 14.3 `async fn` 调用后为什么没有执行？

调用返回 Future。必须在 executor 中 await 或 poll，语言本身不会自动调度。

### 14.4 `spawn` 会创建线程吗？

通常不会一任务一线程。runtime 会把任务调度到线程池或当前线程。具体并行性取决于 runtime 配置和任务是否阻塞。

### 14.5 为什么异步代码仍然会卡住？

在 async task 中调用阻塞文件、同步网络或长时间 CPU 计算，会占住 executor worker。应使用异步 API、专用阻塞线程或 `spawn_blocking`。

### 14.6 无界 channel 有什么风险？

生产者速度超过消费者时，队列会无限增长。优先使用有界 channel，并设计超时、丢弃或降级策略。

## 15. 总结

1. `Vec`、Map、Set、String 和切片分别表达不同的存储和访问语义。
2. Iterator 是惰性、可组合的数据流，`collect` 等消费操作决定何时真正执行。
3. `async`/`await` 只定义 Future 机制，任务调度、I/O 和定时器由 runtime 提供。
4. Tokio 负责 runtime、任务、异步 I/O 和同步原语，依赖版本和 feature 必须锁定。
5. 异步系统除了“能运行”，还必须设计取消、超时、背压和阻塞边界。

## 16. 参考依据和关联篇目

### 参考依据

- Rust standard library collections、Iterator 和 Future 文档
- Rust Book，迭代器和异步基础章节
- Tokio 官方 API 文档和 runtime 设计说明
- Rust 2024 Edition Guide

### 关联篇目

- [Rust trait、泛型、宏与编译期](../04-trait泛型宏/01-Rust%20trait、泛型、宏与编译期/)
- Rust 并发、Send/Sync 与内存模型
- Rust 工具链、测试、性能和发布
- Rust Tokio、网络、WebAssembly 与嵌入式专题
