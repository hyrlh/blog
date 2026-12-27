---
title: Python 标准库、并发与进程模型
date: 2026-12-28 00:20:00
tags:
  - Python
  - CPython
  - 标准库
  - threading
  - asyncio
  - multiprocessing
  - 并发
  - 进程
categories:
  - Python
comments: true
---
本文从 Python 3.13.3 标准库出发，梳理文件与路径、数据交换、日志、线程、异步、进程、任务池和子进程之间的选择边界。目标是先判断工作负载，再选择执行模型，不把“并发”简单等同于“开更多线程”。

**文章定位**：标准库、并发和进程模型母篇

**前置知识**：Python 函数、异常、上下文管理和异步基础。

**覆盖范围**：`pathlib`、`json`、`logging`、`threading`、`queue`、`concurrent.futures`、`asyncio`、`multiprocessing`、`subprocess`、锁和进程启动边界。

**暂不覆盖**：第三方任务队列、Web 框架、分布式调度、完整性能剖析和操作系统级容器编排。

**验证环境**：CPython 3.13.3，macOS arm64，普通 GIL 构建。示例使用标准库。

## 1. 先按工作负载选模型

```text
等待网络/定时器很多
    └── asyncio

阻塞 I/O，调用方是同步代码
    └── ThreadPoolExecutor / threading

CPU 密集型 Python 代码
    └── ProcessPoolExecutor / multiprocessing

需要启动外部程序
    └── subprocess

简单顺序脚本、低并发
    └── 直接调用标准库
```

这不是绝对规则。C 扩展可能释放 GIL，线程也可能适合部分 CPU 工作。真正的选择依据是阻塞位置、共享状态、序列化成本、启动成本、取消方式和部署平台。

## 2. 常用标准库基础设施

### 2.1 `pathlib` 代替字符串拼路径

```python
from pathlib import Path

root = Path("data")
input_file = root / "input.txt"
print(input_file)
print(input_file.suffix)
```

`Path` 表达路径操作，不自动保证文件存在。读取、写入和创建目录仍会抛 `OSError`，应在边界处处理权限、竞态和编码。

### 2.2 `json` 是数据格式，不是类型保真序列化

```python
import json

payload = {"name": "demo", "items": [1, 2, 3]}
text = json.dumps(payload, ensure_ascii=False)
restored = json.loads(text)
print(restored)
```

JSON 不直接保留 tuple、set、bytes、日期和任意对象。公共接口应明确 schema、编码、大小上限和错误处理，不能把 `pickle` 当作不可信输入的替代品。

### 2.3 `logging` 负责诊断上下文

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("worker")
logger.info("started", extra={"job_id": "a1"})
```

库代码不应随意配置全局 handler。通常只创建 logger，由应用决定 handler、格式和级别。异常记录使用 `logger.exception` 保留 traceback。

## 3. 线程模型

### 3.1 `threading` 共享地址空间

线程共享进程内对象，因此传递对象便宜，但共享可变状态需要同步：

```python
from threading import Lock, Thread

counter = 0
lock = Lock()

def increment():
    global counter
    for _ in range(1000):
        with lock:
            counter += 1

threads = [Thread(target=increment) for _ in range(4)]
for thread in threads:
    thread.start()
for thread in threads:
    thread.join()
print(counter)
```

`counter += 1` 不是业务意义上的原子事务。锁的作用范围应覆盖不变量，而不是只包住某一条语句。

### 3.2 `queue.Queue` 传递工作项

```python
from queue import Queue
from threading import Thread

jobs = Queue()

def worker():
    while True:
        item = jobs.get()
        try:
            if item is None:
                return
            print(item * 2)
        finally:
            jobs.task_done()

thread = Thread(target=worker)
thread.start()
for value in range(3):
    jobs.put(value)
jobs.put(None)
jobs.join()
thread.join()
```

队列同时提供阻塞、背压和任务完成计数。生产者和消费者都应设计结束信号，不能只依靠线程自然退出。

### 3.3 GIL 和 free-threaded 构建

普通 CPython 构建有 GIL，它限制同一进程中 Python 字节码的并行执行，但 I/O 等待和释放 GIL 的 C 扩展仍可以并发。Python 3.13 提供实验性的 free-threaded 构建选项，但它不是当前普通 CPython 的默认行为，也不自动让未同步代码安全。

代码应依赖明确的同步协议，而不是依赖 GIL 让竞争“看起来没出错”。

## 4. `concurrent.futures` 任务池

### 4.1 线程池

```python
from concurrent.futures import ThreadPoolExecutor


def fetch(value):
    return value * 2

with ThreadPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(fetch, range(5)))
print(results)
```

线程池适合阻塞 I/O 和调用会释放 GIL 的库。`map` 会按输入顺序返回结果，`submit` + `as_completed` 可以按完成顺序处理。

### 4.2 进程池

```python
from concurrent.futures import ProcessPoolExecutor


def square(value):
    return value * value

if __name__ == "__main__":
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(square, range(5))))
```

任务函数和参数需要可 pickle。必须使用 `if __name__ == "__main__"` 保护创建进程池的代码，尤其在 macOS 和 Windows 的 spawn 模式下。

### 4.3 Future 的异常和取消

```python
from concurrent.futures import ThreadPoolExecutor


def fail():
    raise ValueError("bad")

with ThreadPoolExecutor() as pool:
    future = pool.submit(fail)
    try:
        future.result()
    except ValueError as exc:
        print(exc)
```

异常存储在 Future 中，只有调用 `result()` 或迭代结果时才会重新抛出。取消只对尚未开始的任务可靠，不能强制终止正在运行的 Python 函数。

## 5. `asyncio` 与同步标准库的边界

### 5.1 事件循环是协作式调度

```python
import asyncio

async def io_task(name):
    await asyncio.sleep(0.01)
    return name

async def main():
    results = await asyncio.gather(io_task("a"), io_task("b"))
    print(results)

asyncio.run(main())
```

事件循环只在 `await` 处切换任务。同步文件 I/O、阻塞 socket、CPU 循环或同步 DNS 解析放进协程会阻塞所有任务。

### 5.2 把阻塞函数放入线程

```python
import asyncio


def blocking_read():
    return open("data.txt", encoding="utf-8").read()

async def main():
    text = await asyncio.to_thread(blocking_read)
    print(len(text))

asyncio.run(main())
```

`to_thread` 适合少量阻塞调用。大量任务应使用有边界的 executor 和队列，避免无限创建线程。

### 5.3 `TaskGroup` 管理一组任务

`TaskGroup` 将任务创建、等待和失败传播绑定在同一上下文。与散落的后台 Task 相比，它更容易保证任务最终被等待或取消。

## 6. 多进程和启动方式

### 6.1 进程隔离与序列化

进程拥有独立地址空间，任务和结果通常需要 pickle 序列化。优点是 CPU 密集型 Python 代码可以利用多个核心，代价是启动、复制和通信成本。

```python
import multiprocessing as mp


def identify():
    return mp.current_process().name

if __name__ == "__main__":
    context = mp.get_context("spawn")
    with context.Pool(2) as pool:
        print(pool.map(lambda _: identify(), range(2)))
```

上例中的 lambda 不能被 spawn 模式 pickle，是一个故意展示的错误边界。应使用模块顶层的命名函数：

```python
def identify_ignored(value):
    return identify()
```

### 6.2 `spawn`、`fork` 和 `forkserver`

不同平台和上下文的默认启动方式不同。macOS/Windows 常见 spawn，Linux 可能默认 fork。fork 会复制父进程状态，线程、锁、事件循环和第三方库句柄在 fork 后可能处于不安全状态。跨平台库应显式选择并测试上下文。

### 6.3 进程间通信

`multiprocessing.Queue`、`Pipe`、共享内存和 Manager 各有成本。大块视频帧不应默认通过 Manager 逐对象传递，应评估共享内存、文件映射或专用 IPC。

## 7. `subprocess` 启动外部程序

### 7.1 推荐 `run` 的参数列表

```python
import subprocess

result = subprocess.run(
    ["python3", "-c", "print(2 + 3)"],
    check=True,
    capture_output=True,
    text=True,
)
print(result.stdout.strip())
```

参数列表避免 shell 重新解析。`check=True` 将非零退出码转换为 `CalledProcessError`。`capture_output` 适合短输出，长输出应使用文件或流式读取。

### 7.2 `shell=True` 的边界

外部输入拼接进 shell 命令可能造成命令注入。只有确实需要 shell 特性时才使用 `shell=True`，并明确输入转义和信任边界。

### 7.3 超时和终止

```python
try:
    subprocess.run(["python3", "-c", "import time; time.sleep(10)"], timeout=0.1)
except subprocess.TimeoutExpired:
    print("timed out")
```

超时处理还要考虑子进程的子孙进程、标准输入输出管道和平台信号语义。生产代码需要进程组和清理策略。

## 8. 并发中的共享状态和关闭顺序

并发系统最容易出错的地方是退出路径：

1. 停止接受新任务。
2. 向队列或任务组发送结束信号。
3. 等待已提交工作完成或取消。
4. 关闭线程、进程、文件和日志 handler。
5. 最后退出事件循环或主进程。

不要在持有锁时调用可能阻塞的回调。不要让 worker 线程永远等待一个已经退出的生产者。对外暴露 `close`、`shutdown` 或上下文管理器，使生命周期可组合。

## 9. 版本与平台差异

| 特性 | 版本/平台 | 注意事项 |
|---|---|---|
| `concurrent.futures` | Python 3.2 | 统一线程池/进程池接口 |
| `asyncio.run` | Python 3.7 | 顶层事件循环管理 |
| `asyncio.to_thread` | Python 3.9 | 将同步函数放入线程 |
| `TaskGroup` | Python 3.11 | 结构化并发 |
| `asyncio.timeout` | Python 3.11 | 结构化超时 |
| free-threaded CPython | Python 3.13 | 条件构建，不能默认假设 |
| macOS/Windows spawn | 平台常见 | 需要 main guard 和可 pickle 入口 |
| Linux fork | 平台常见默认 | fork 后的线程/锁/句柄需谨慎 |

本文在 macOS arm64 CPython 3.13.3 普通构建验证。线程调度、进程启动、文件描述符和信号行为可能因平台不同而变化。

## 10. 综合实验

```python
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path
import subprocess


def compute(value):
    return value * value


def main():
    path = Path("/tmp/python_stdlib_demo.txt")
    path.write_text("demo", encoding="utf-8")

    with ThreadPoolExecutor(max_workers=2) as pool:
        values = list(pool.map(compute, range(4)))

    result = subprocess.run(
        ["python3", "-c", "print('child')"],
        check=True,
        capture_output=True,
        text=True,
    )
    print(values, result.stdout.strip(), path.read_text(encoding="utf-8"))


if __name__ == "__main__":
    main()
```

验证命令：

```bash
python3 /tmp/python_stdlib_concurrency.py
python3 -m compileall -q /tmp/python_stdlib_concurrency.py
```

## 11. 工程选型和 FAQ

### 11.1 线程还是进程？

阻塞 I/O 优先考虑线程或异步，CPU 密集型 Python 代码优先考虑进程。若核心工作在释放 GIL 的 C 扩展中，线程可能已经足够。

### 11.2 asyncio 可以和线程、进程混用吗？

可以，但要定义边界。事件循环负责协程，线程/进程池负责阻塞或 CPU 工作。结果通过 await、Future 或队列返回，不要从 worker 线程直接操作非线程安全的 event loop 状态。

### 11.3 为什么进程池函数必须放在模块顶层？

spawn 需要导入模块并 pickle 函数。局部函数、lambda 和闭包通常不能作为稳定的进程入口。

### 11.4 GIL 消失后是否不需要锁？

不应这样假设。free-threaded 构建只是改变执行限制，业务不变量、容器复合操作和第三方扩展仍需要明确同步。

## 12. 总结与参考

- 标准库选择应从等待模型、共享状态、序列化和关闭路径出发。
- 线程共享地址空间，进程隔离地址空间，异步依靠协作式事件循环。
- `concurrent.futures` 统一了池化任务接口，但 Future 异常和取消必须显式处理。
- `subprocess` 需要严格区分参数列表、shell 解析、超时和进程组清理。
- 跨平台多进程代码必须考虑 spawn、fork、pickle 和 main guard。

参考：

- [Python 标准库](https://docs.python.org/3/library/)
- [threading](https://docs.python.org/3/library/threading.html)
- [concurrent.futures](https://docs.python.org/3/library/concurrent.futures.html)
- [asyncio](https://docs.python.org/3/library/asyncio.html)
- [multiprocessing](https://docs.python.org/3/library/multiprocessing.html)
- [subprocess](https://docs.python.org/3/library/subprocess.html)
