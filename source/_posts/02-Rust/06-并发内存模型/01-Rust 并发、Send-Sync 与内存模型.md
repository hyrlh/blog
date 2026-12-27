---
title: Rust 并发、Send-Sync 与内存模型
date: 2026-12-28 00:40:00
tags:
  - Rust
  - 并发
  - Send
  - Sync
  - 内存模型
  - Rust 2024
categories:
  - Rust
comments: true
---
本文从线程、消息传递、共享状态和原子操作四条路径解释 Rust 并发模型，重点说明 `Send`、`Sync`、`Arc`、锁、原子内存序和安全代码为什么能够避免数据竞争，以及仍然可能出现哪些逻辑问题。

## 0. 文章定位和验证基线

| 项目 | 基线 |
|---|---|
| Edition | Rust 2024 |
| rustc | 1.93.1 |
| Cargo | 1.93.1 |
| MSRV | 1.85 |
| 验证平台 | macOS arm64，stable-aarch64-apple-darwin |
| 前置知识 | 所有权、借用、trait、集合和 Future 基础 |
| 覆盖范围 | thread、scope、channel、Arc、Mutex、RwLock、Condvar、Send/Sync、原子内存序和并发排错 |
| 不覆盖 | Tokio 任务调度、lock-free 算法、操作系统调度器和硬件一致性细节 |

本文标准库并发示例可以直接运行。第三方并发库和异步 runtime 只用于比较，未纳入本机依赖验证。

## 1. Rust 并发的安全目标

并发问题通常分为三类：

1. **数据竞争**。多个线程并发访问同一内存，至少一个访问是写入，且没有同步。
2. **竞态逻辑**。操作顺序影响结果，即使每次内存访问都安全。
3. **调度问题**。死锁、活锁、饥饿、优先级反转或任务泄漏。

Rust 的安全代码保证不会出现数据竞争意义上的未定义行为，但不能保证业务逻辑没有死锁或顺序错误。

## 2. 线程和所有权转移

### 2.1 `thread::spawn` 要求 `'static`

```rust
use std::thread;

let message = String::from("hello");
let handle = thread::spawn(move || {
    println!("{message}");
});
handle.join().unwrap();
```

`move` 把闭包需要的值移动到新线程。`thread::spawn` 要求闭包和返回值满足 `'static`，因为线程可能比当前栈帧存活更久。

### 2.2 `thread::scope` 借用局部变量

```rust
use std::thread;

let mut values = vec![1, 2, 3];
thread::scope(|scope| {
    scope.spawn(|| println!("first={}", values[0]));
});
```

scoped thread 在 scope 结束前必须完成，因此可以借用外部栈变量。它适合短生命周期并行任务，不适合需要脱离当前调用长期运行的 worker。

### 2.3 `JoinHandle` 和 panic

`join` 返回 `Result<T, Box<dyn Any + Send>>`。线程 panic 不会自动 panic 当前线程，调用者需要决定记录、重试还是终止。

## 3. 消息传递优先于共享状态

### 3.1 标准 mpsc channel

```rust
use std::sync::mpsc;
use std::thread;

let (sender, receiver) = mpsc::channel();
let worker = thread::spawn(move || {
    sender.send(42).unwrap();
});

assert_eq!(receiver.recv().unwrap(), 42);
worker.join().unwrap();
```

channel 把所有权从发送者转给接收者，减少共享锁。发送端被 drop 后，接收端会看到关闭状态。

### 3.2 有界队列和背压

标准库 `sync_channel` 可以设置容量。

```rust
use std::sync::mpsc::sync_channel;

let (sender, receiver) = sync_channel(1);
sender.send(1).unwrap();
assert_eq!(receiver.recv().unwrap(), 1);
```

有界 channel 会让生产者在队列满时等待。生产系统需要明确容量、超时、丢弃和关闭策略。

### 3.3 channel 不是事务

发送成功只说明消息进入队列，不说明接收者已经处理。需要确认语义时，应设计响应 channel、序列号或显式 ack。

## 4. Arc、Mutex 和共享状态

### 4.1 `Arc` 只解决共享所有权

`Arc<T>` 提供线程安全的引用计数，但不会自动让 `T` 可变或同步。

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0u32));
let mut handles = Vec::new();

for _ in 0..4 {
    let counter = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        let mut value = counter.lock().unwrap();
        *value += 1;
    }));
}

for handle in handles {
    handle.join().unwrap();
}
assert_eq!(*counter.lock().unwrap(), 4);
```

### 4.2 Mutex guard 的作用域

锁 guard 离开作用域时释放锁。需要尽早释放时，使用显式代码块，而不是让 guard 活到整个函数结束。

```rust
{
    let mut state = shared.lock().unwrap();
    state.update();
}
// 这里已经释放锁
```

### 4.3 Poisoning

如果持锁线程 panic，标准库 Mutex 默认会标记 poisoned。调用者可以选择传播错误、检查内部值或恢复状态。

```rust
match shared.lock() {
    Ok(guard) => println!("{}", *guard),
    Err(poisoned) => {
        let guard = poisoned.into_inner();
        println!("recover={}", *guard);
    }
}
```

恢复前必须确认不变量是否仍然成立。

### 4.4 RwLock

`RwLock` 允许多个读者或一个写者。读多写少时可能有效，但写者饥饿和升级锁问题需要查看平台实现和访问模式。不要在持有读锁时尝试获取写锁。

## 5. Send 和 Sync

### 5.1 定义

可以先用下面的关系理解两个 auto trait：

- `T: Send` 表示 `T` 的值可以移动到另一个线程。
- `T: Sync` 表示 `&T` 可以安全地在线程之间共享。等价地，`T: Sync` 大致意味着 `&T: Send`。

`Arc<T>` 要求 `T: Send + Sync` 才能在多线程之间安全共享。`Rc<T>`、`RefCell<T>` 等单线程类型不会自动满足这些约束。

### 5.2 编译器拒绝错误共享

```rust,compile_fail
use std::rc::Rc;
use std::thread;

let value = Rc::new(1);
thread::spawn(move || println!("{value}"));
```

`Rc` 不是线程安全引用计数，编译器会拒绝把它移动到线程。

### 5.3 不要轻易手写 unsafe impl

为类型手写 `unsafe impl Send` 或 `unsafe impl Sync` 是对内部不变量的承诺。只有在能够证明所有字段、别名、析构和并发访问都满足规则时才应这样做。

## 6. 原子类型和内存序

### 6.1 原子计数

```rust
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;

let count = Arc::new(AtomicUsize::new(0));
let mut handles = Vec::new();

for _ in 0..4 {
    let count = Arc::clone(&count);
    handles.push(thread::spawn(move || {
        count.fetch_add(1, Ordering::Relaxed);
    }));
}

for handle in handles {
    handle.join().unwrap();
}
assert_eq!(count.load(Ordering::Relaxed), 4);
```

### 6.2 常见内存序

| 内存序 | 作用直觉 | 常见场景 |
|---|---|---|
| `Relaxed` | 只保证该原子变量自身的原子性 | 统计计数、唯一编号 |
| `Acquire` | 读操作阻止后续操作越过它 | 读取发布的状态 |
| `Release` | 写操作阻止前面操作越过它 | 发布数据和 ready 标记 |
| `AcqRel` | 同时具备 acquire 和 release | 读改写操作 |
| `SeqCst` | 更强的全局顺序约束 | 需要简单推理的少量标志 |

内存序不是性能开关。选错顺序会产生难复现的错误，选型应从“需要建立哪条 happens-before 关系”开始。

### 6.3 OnceLock 和 LazyLock

单次初始化可以使用标准库的 `OnceLock`。

```rust
use std::sync::OnceLock;

static CONFIG: OnceLock<String> = OnceLock::new();
let value = CONFIG.get_or_init(|| "ready".to_string());
assert_eq!(value, "ready");
```

它通常比手写 `static mut`、原子指针和初始化标志更安全。

## 7. Condvar 和状态等待

`Condvar` 适合“等待某个由锁保护的状态改变”。等待时必须在循环中重新检查条件，不能假设一次唤醒就代表条件成立。

```rust
use std::sync::{Arc, Condvar, Mutex};
use std::thread;

let pair = Arc::new((Mutex::new(false), Condvar::new()));
let worker_pair = Arc::clone(&pair);
let worker = thread::spawn(move || {
    let (lock, signal) = &*worker_pair;
    *lock.lock().unwrap() = true;
    signal.notify_one();
});

let (lock, signal) = &*pair;
let mut ready = lock.lock().unwrap();
while !*ready {
    ready = signal.wait(ready).unwrap();
}
worker.join().unwrap();
```

不要在持锁状态下执行长时间 I/O 或调用未知回调。否则其他线程无法改变等待条件。

## 8. 死锁、活锁和锁顺序

### 8.1 死锁常见条件

- 多个线程以不同顺序获取多把锁。
- 持有锁时等待另一个线程，而另一个线程需要同一把锁。
- 锁 guard 跨越 channel receive、I/O 或 callback。

最可靠的工程策略是建立全局锁顺序，并缩短 guard 作用域。

### 8.2 避免锁升级

不要持有 `RwLock` 读锁时直接获取写锁。先释放读锁，再重新获取写锁，并重新验证状态。

### 8.3 共享状态和消息传递的混合

实际服务常用“锁保护索引 + channel 传递工作”的混合模型。锁只保护短状态更新，耗时工作在锁外执行。

## 9. 综合示例：共享计数和完成通知

```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0u32));
    let (done_tx, done_rx) = mpsc::channel();
    let mut handles = Vec::new();

    for worker_id in 0..4 {
        let counter = Arc::clone(&counter);
        let done_tx = done_tx.clone();
        handles.push(thread::spawn(move || {
            {
                let mut value = counter.lock().unwrap();
                *value += 1;
            }
            done_tx.send(worker_id).unwrap();
        }));
    }
    drop(done_tx);

    let mut finished = Vec::new();
    for worker_id in done_rx {
        finished.push(worker_id);
    }

    for handle in handles {
        handle.join().unwrap();
    }

    finished.sort_unstable();
    println!("workers={finished:?}, count={}", *counter.lock().unwrap());
}
```

这个示例同时展示了：

- `Arc` 共享所有权
- `Mutex` 保护短状态更新
- channel 传递完成事件
- `drop(sender)` 关闭接收循环
- `join` 回收线程

## 10. 版本、平台和实现差异

| 能力 | 稳定情况 | 本文说明 |
|---|---|---|
| `thread::spawn`、channel、Mutex | 标准库稳定 | Rust 2024 基线 |
| `thread::scope` | Rust 1.63 稳定 | MSRV 1.85 可用 |
| `Send`、`Sync` | 语言和标准库核心 trait | 由类型组成自动推导 |
| 原子类型和 Ordering | 标准库稳定 | 具体硬件支持依目标平台 |
| `OnceLock` | Rust 1.70 稳定 | 用于单次初始化 |
| `LazyLock` | Rust 1.80 稳定 | 延迟初始化辅助 |
| Mutex poisoning | 标准库实现行为 | 恢复策略由应用决定 |
| 线程调度 | 操作系统相关 | 不能依赖执行顺序 |

Rust 的内存模型保证安全代码中的数据竞争不会变成未定义行为，但调度、公平性和性能仍受操作系统、CPU 和目标平台影响。

## 11. 实验和验证清单

### 11.1 验证 Send 约束

把 `Arc<Mutex<T>>` 改成 `Rc<RefCell<T>>`，观察 `thread::spawn` 的编译错误。

### 11.2 验证 channel 关闭

删除所有 sender 的 clone，观察 receiver 如何结束。保留一个 sender 时，receiver 会继续等待。

### 11.3 验证锁作用域

把耗时循环放在 Mutex guard 作用域内，再移动到锁外，比较其他线程的等待时间。

### 11.4 验证原子内存序

先用 `Relaxed` 做独立计数。需要用一个标志发布非原子数据时，再设计 Acquire/Release 关系，不要从计数示例直接类推。

### 11.5 本文验证命令

```bash
rustc --version
cargo --version
cargo new --bin concurrency_demo
cd concurrency_demo
cargo fmt --check
cargo test
cargo run
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
```

线程、channel、Mutex、Send/Sync 和原子示例已在 Rust 1.93.1、Cargo 1.93.1、macOS arm64 验证。未验证第三方 lock-free crate、Tokio 调度、公平性基准和其他操作系统的线程调度差异。

## 12. 工程选型

| 需求 | 默认方案 | 需要注意 |
|---|---|---|
| 独立 worker | `thread::spawn` | 需要 join 和错误处理 |
| 短生命周期借用并行 | `thread::scope` | scope 结束前任务必须完成 |
| 线程间传递所有权 | channel | 设计容量、关闭和 ack |
| 共享可变状态 | `Arc<Mutex<T>>` | 缩短锁作用域 |
| 读多写少 | `Arc<RwLock<T>>` | 避免锁升级和写者饥饿 |
| 简单计数或标志 | 原子类型 | 选择正确 Ordering |
| 单次全局初始化 | `OnceLock`/`LazyLock` | 避免 static mut |
| 高性能无锁结构 | 专用 crate | 需要单独验证内存模型和性能 |

## 13. 常见问题与排错

### 13.1 Rust 安全并发会不会死锁？

会。死锁通常不是数据竞争，而是锁顺序或等待设计错误。编译器不能自动证明所有业务锁图无环。

### 13.2 `Arc` 能不能替代 Mutex？

不能。Arc 只解决多个所有者，内部可变性仍需要 Mutex、RwLock、原子或其他同步手段。

### 13.3 为什么 Mutex guard 不应该跨越 await？

异步任务持有同步锁后挂起，会阻塞其他任务或 executor worker。异步代码应使用与 runtime 兼容的异步锁，并缩短 guard 生命周期。

### 13.4 Relaxed 原子是不是不安全？

Relaxed 保证单个原子读写不撕裂，但不建立其他内存访问的顺序关系。独立计数可以使用，发布复杂状态通常不够。

### 13.5 Send 和 Sync 是手写的吗？

大多数类型由字段自动推导。手写 unsafe impl 是对编译器约束的绕过，必须有严格不变量和测试依据。

### 13.6 channel 一定比锁更好吗？

不一定。消息传递适合所有权转移和事件流，共享状态适合需要一致快照的短操作。选择应看数据流和生命周期。

## 14. 总结

1. `thread::spawn`、scope、channel 和锁提供不同并发结构，优先选择能表达所有权流向的方案。
2. `Send` 和 `Sync` 是 Rust 跨线程安全边界的核心 auto trait。
3. `Arc` 只提供共享所有权，Mutex、RwLock 和原子类型负责同步。
4. 原子内存序应从 happens-before 关系推导，而不是只看性能。
5. 安全代码仍然可能死锁、阻塞和逻辑竞态，工程上必须设计锁顺序、背压和关闭流程。

## 15. 参考依据和关联篇目

### 参考依据

- Rust Book，并发章节
- Rust Reference，Send、Sync、内存模型和线程相关内容
- `std::thread`、`std::sync`、`std::sync::atomic`
- Rust 2024 Edition Guide

### 关联篇目

- [Rust 集合、迭代器与异步运行时](../05-集合迭代器异步/01-Rust%20集合、迭代器与异步运行时/)
- Rust trait、泛型、宏与编译期
- Rust unsafe、FFI 与 ABI
- Rust 工具链、测试、性能和发布
