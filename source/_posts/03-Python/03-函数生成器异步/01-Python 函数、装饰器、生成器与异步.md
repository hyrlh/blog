---
title: Python 函数、装饰器、生成器与异步
date: 2026-12-27 23:55:00
tags:
  - Python
  - CPython
  - 函数
  - 装饰器
  - 生成器
  - asyncio
  - 异步
categories:
  - Python
comments: true
---
本文从 CPython 3.13.3 的可观察行为出发，串起 Python 函数、闭包、装饰器、生成器、协程和异步生成器。重点不是罗列语法，而是解释这些对象如何被创建、调用、暂停、恢复以及组合。

**知识域**：Python

**文章定位**：函数、装饰器、生成器和异步母篇

**前置知识**：Python 模块、对象、异常和基本类型。模块导入和对象模型见本系列前两篇。

**覆盖范围**：函数对象、参数绑定、闭包、装饰器、生成器协议、`yield from`、原生协程、事件循环、任务、取消、异步生成器和常见工程边界。

**暂不覆盖**：asyncio 网络协议实现、Web 框架、线程池和进程池的完整调优，分别放在标准库并发和领域专题中。

**验证环境**：CPython 3.13.3，macOS arm64。示例优先使用标准库。

## 1. 一张关系图

```text
函数对象
  ├── 参数绑定与返回值
  ├── 闭包 ──> 装饰器
  └── 生成器函数
          └── generator 对象
                  ├── next()
                  ├── send()
                  ├── throw()
                  └── close()

async def 函数
  └── coroutine 对象
          └── asyncio.Task
                  └── event loop 调度

async def + yield
  └── async_generator 对象
          └── async for / anext()
```

函数、生成器和协程都是对象，但它们的调用结果不同：普通函数通常直接执行到返回，生成器函数返回 generator，`async def` 函数返回 coroutine。只有把 coroutine 交给事件循环或任务，它才会真正运行。

## 2. 函数对象与参数绑定

### 2.1 函数是一等对象

函数可以赋值、传参、放入容器并动态增加属性：

```python
def add(a, b):
    return a + b

operation = add
operations = {"add": add}
add.description = "整数加法"

print(operation(2, 3))
print(operations["add"](4, 5))
print(add.__name__, add.description)
```

函数对象保存代码对象、全局命名空间、默认参数、闭包单元和注解等信息。调用时，CPython 创建新的调用帧，把实参绑定到局部名称。

### 2.2 位置参数、关键字参数和仅限关键字参数

```python
def request(method, url, /, timeout=5, *, headers=None, retry=0):
    return method, url, timeout, headers, retry

print(request("GET", "/health"))
print(request("GET", "/health", retry=2))
```

`/` 左侧参数只能按位置传递。`*` 右侧参数只能按关键字传递。公共 API 使用这两类边界可以避免参数名称变成不必要的兼容承诺。

### 2.3 默认参数只求值一次

```python
def append_item(item, bucket=[]):
    bucket.append(item)
    return bucket

print(append_item("a"))
print(append_item("b"))
```

输出会复用同一个列表。需要每次创建新对象时使用 `None` 或哨兵：

```python
def append_item(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

默认参数表达式在 `def` 执行时求值，而不是每次调用时求值。这个规则也适用于默认参数中的可变配置对象。

### 2.4 参数传递是对象引用的传递

Python 不复制调用者的对象，也没有 C++ 意义上的按引用参数。函数接收的是对象引用的一个新绑定：

```python
def mutate(values):
    values.append(3)

def rebind(values):
    values = [99]

items = [1, 2]
mutate(items)
rebind(items)
print(items)  # [1, 2, 3]
```

可变对象的内部状态可以被修改，局部重新绑定不会改变调用者变量指向的对象。

## 3. 闭包与装饰器

### 3.1 闭包捕获外层变量

```python
def make_multiplier(factor):
    def multiply(value):
        return value * factor
    return multiply

times_three = make_multiplier(3)
print(times_three(4))
print(times_three.__closure__[0].cell_contents)
```

内部函数引用外层局部变量时，CPython 会把变量放入 cell，函数通过 `__closure__` 访问它。闭包延长了被捕获对象的生命周期。

### 3.2 `nonlocal` 修改闭包状态

```python
def counter(start=0):
    value = start

    def next_value():
        nonlocal value
        value += 1
        return value

    return next_value

next_id = counter(100)
print(next_id(), next_id())
```

`nonlocal` 修改最近的外层函数作用域。它和 `global` 的目标不同，公共库应谨慎使用共享闭包状态，避免并发环境下出现隐式竞态。

### 3.3 装饰器是可调用对象变换

装饰器语法：

```python
@decorator
def func(*args, **kwargs):
    ...
```

等价于：

```python
def func(*args, **kwargs):
    ...
func = decorator(func)
```

最小计时装饰器：

```python
from functools import wraps
from time import perf_counter


def measure(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = perf_counter() - start
            print(f"{func.__name__}: {elapsed:.6f}s")
    return wrapper

@measure
def work(value):
    return sum(range(value))

print(work(1000))
print(work.__name__)  # wraps 保留原函数元数据
```

`functools.wraps` 会复制 `__name__`、`__qualname__`、`__doc__` 和 `__wrapped__` 等元数据。缺少它会影响调试器、文档工具、测试框架和进一步的装饰器组合。

### 3.4 带参数的装饰器

```python
from functools import wraps


def repeat(times):
    def decorate(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorate

@repeat(2)
def ping():
    print("ping")
```

这里有三层调用：先执行 `repeat(2)` 得到装饰器，再把 `ping` 传给 `decorate`，最后用 `wrapper` 替换原函数。

## 4. 生成器协议

### 4.1 `yield` 让函数变成生成器函数

```python
def numbers(limit):
    for value in range(limit):
        yield value

generator = numbers(3)
print(type(generator).__name__)
print(next(generator))
print(next(generator))
print(list(generator))
```

调用 `numbers(3)` 不会执行循环，而是返回 generator。每次 `next()` 执行到下一个 `yield` 并暂停。再次恢复时，局部变量和指令位置都会保留。

### 4.2 `for` 如何消费生成器

`for` 通过 `iter()` 和 `next()` 消费对象，遇到 `StopIteration` 结束：

```python
for value in numbers(3):
    print(value)
```

生成器适合表达惰性数据流。它不会一次性创建全部结果，但只能自然地向前消费，是否可重复取决于是否重新创建生成器。

### 4.3 `send`、`throw` 和 `close`

生成器不仅能向外产出值，也能接收值：

```python
def running_total():
    total = 0
    while True:
        incoming = yield total
        if incoming is None:
            return
        total += incoming

stream = running_total()
print(next(stream))       # 启动到第一个 yield
print(stream.send(5))     # 5
print(stream.send(7))     # 12
stream.close()
```

`send(value)` 把值作为当前 `yield` 表达式的结果恢复生成器。第一次恢复必须使用 `next()` 或 `send(None)`。`throw(exc)` 会在暂停点抛出异常，`close()` 会抛出 `GeneratorExit`，生成器应在 `finally` 中释放资源。

### 4.4 `yield from` 委托子生成器

```python
def child():
    yield "a"
    return 42

def parent():
    result = yield from child()
    yield f"child returned {result}"

print(list(parent()))
```

`yield from` 会转发迭代、`send`、`throw` 和关闭操作，并把子生成器的 `return` 值作为表达式结果。它比手写 `for item in child(): yield item` 保留更多生成器协议语义。

### 4.5 生成器中的资源释放

```python
def read_lines(path):
    with open(path, encoding="utf-8") as stream:
        for line in stream:
            yield line.rstrip("\n")
```

消费者提前停止后，生成器对象可能仍然存活。需要及时关闭时应使用 `contextlib.closing` 或显式调用 `close()`，不要把文件句柄生命周期寄托在垃圾回收时机上。

## 5. 原生协程与事件循环

### 5.1 `async def` 调用不会立即执行

```python
import asyncio

async def compute():
    return 42

coroutine = compute()
print(type(coroutine).__name__)
print(asyncio.run(compute()))
coroutine.close()
```

调用 `compute()` 只创建 coroutine。没有 `await`、`asyncio.run` 或任务调度时，协程体不会执行。未等待的 coroutine 会在回收时触发 `RuntimeWarning`。

### 5.2 `await` 是协作式挂起点

```python
import asyncio

async def job(name, delay):
    await asyncio.sleep(delay)
    return name

async def main():
    first = asyncio.create_task(job("first", 0.02))
    second = asyncio.create_task(job("second", 0.01))
    print(await asyncio.gather(first, second))

asyncio.run(main())
```

事件循环在 `await` 处接管控制权，运行其他就绪任务。普通 Python 代码不会被抢占，CPU 密集型循环如果没有主动让出控制权，会阻塞整个事件循环。

### 5.3 Task 是协程的调度包装

`asyncio.create_task(coro)` 把 coroutine 放入当前运行的 event loop，返回 Task。Task 记录结果、异常和取消状态。创建 Task 后必须保存或等待它，不能让异常静默丢失。

```python
async def fail():
    raise ValueError("broken")

async def main():
    task = asyncio.create_task(fail())
    try:
        await task
    except ValueError as exc:
        print(exc)

asyncio.run(main())
```

### 5.4 取消是协程收到 `CancelledError`

```python
import asyncio

async def worker():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("cleanup")
        raise

async def main():
    task = asyncio.create_task(worker())
    await asyncio.sleep(0)
    task.cancel()
    try:
        await task
    except asyncio.CancelledError:
        print("cancelled")

asyncio.run(main())
```

取消不是强制终止线程。它在下一个可取消的 await 点注入异常。捕获后通常应清理并继续抛出，否则调用者会误以为任务正常完成。

### 5.5 `TaskGroup` 管理任务生命周期

Python 3.11 引入 `asyncio.TaskGroup`，它把一组任务的创建、等待和异常传播绑定到一个上下文：

```python
import asyncio

async def fetch(name):
    await asyncio.sleep(0.01)
    return name

async def main():
    async with asyncio.TaskGroup() as group:
        a = group.create_task(fetch("a"))
        b = group.create_task(fetch("b"))
    print(a.result(), b.result())

asyncio.run(main())
```

一个任务失败时，TaskGroup 会取消同组的其他任务，并在上下文退出时聚合异常。这比散落的 `create_task` 更容易形成结构化并发边界。

## 6. 异步生成器和异步迭代

### 6.1 `async for`

```python
import asyncio

async def ticker(count):
    for value in range(count):
        await asyncio.sleep(0)
        yield value

async def main():
    async for value in ticker(3):
        print(value)

asyncio.run(main())
```

异步生成器同时具备异步等待和惰性产出的能力。`async for` 会调用 `__aiter__` 和 `__anext__`，以 `StopAsyncIteration` 结束。

### 6.2 异步生成器的关闭

异步生成器可能持有网络连接、文件或数据库游标。Python 提供 `aclose()`，`async with` 或框架生命周期应确保它被调用。不要把异步资源释放寄托在 event loop 结束时的垃圾回收。

## 7. 函数、生成器和异步的组合边界

### 7.1 装饰 async 函数时保持异步语义

普通装饰器包裹 async 函数时，wrapper 也应是 `async def`：

```python
from functools import wraps


def log_call(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        print(f"calling {func.__name__}")
        return await func(*args, **kwargs)
    return wrapper
```

如果 wrapper 是普通 `def` 并直接返回 coroutine，调用者可能仍能等待结果，但异常、签名和工具识别会变差。需要根据目标 API 明确装饰器返回的是普通函数、生成器函数还是协程函数。

### 7.2 不要把阻塞调用放进事件循环

```python
async def bad():
    time.sleep(1)  # 阻塞整个事件循环
```

对于阻塞 I/O 或 CPU 密集代码，使用 `asyncio.to_thread`、线程池或进程池，具体选择见标准库并发文章。

### 7.3 生成器不是异步任务

生成器的 `yield` 只把控制权交回当前调用者。它不会自动并发，也不会等待 I/O。协程的 `await` 需要事件循环推进。把同步生成器包装成 async generator 时，要明确阻塞点和背压策略。

## 8. 版本与实现差异

| 特性 | 版本 | 说明 |
|---|---|---|
| 关键字参数、闭包、生成器 | Python 2.x/3.x | 基础语言机制 |
| `yield from` | Python 3.3 | 委托子生成器 |
| `async` / `await` | Python 3.5 | 原生协程语法 |
| `asyncio.run` | Python 3.7 | 管理顶层事件循环 |
| `asyncio.TaskGroup` | Python 3.11 | 结构化任务组 |
| `ExceptionGroup` 与 `except*` | Python 3.11 | 异步错误聚合，详见下一篇 |
| 3.13 free-threaded 构建 | Python 3.13 | 实验性/条件支持，不能假设普通 CPython 默认启用 |

本文在 CPython 3.13.3 普通 GIL 构建上验证。不同事件循环实现、框架调度器和 free-threaded 构建可能改变性能与线程交互，不能把单机时序直接当作并发保证。

## 9. 综合实验

下面的程序同时展示装饰器、生成器、TaskGroup 和异步生成器：

```python
import asyncio
from functools import wraps


def traced(func):
    @wraps(func)
    async def wrapper(*args, **kwargs):
        print(f"start {func.__name__}")
        result = await func(*args, **kwargs)
        print(f"end {func.__name__}")
        return result
    return wrapper


def squares(count):
    for value in range(count):
        yield value * value


async def stream(count):
    for value in squares(count):
        await asyncio.sleep(0)
        yield value


@traced
async def collect(count):
    result = []
    async for value in stream(count):
        result.append(value)
    return result


async def main():
    async with asyncio.TaskGroup() as group:
        task = group.create_task(collect(4))
    print(task.result())


asyncio.run(main())
```

验证命令：

```bash
python3 --version
python3 /tmp/python_functions_async.py
python3 -m compileall -q /tmp/python_functions_async.py
```

## 10. 工程选型和 FAQ

### 10.1 什么时候用生成器？

数据量大、需要惰性处理、只需顺序消费或希望形成 pipeline 时使用。需要随机访问、重复遍历或跨线程共享时，先评估是否应物化为列表或专用队列。

### 10.2 什么时候用 async？

任务主要等待网络、定时器或异步 I/O，且调用链可以保持异步时使用。CPU 密集任务不会因为写成 `async def` 自动变快。

### 10.3 装饰器会不会改变函数签名？

会。`wraps` 主要保留元数据，不一定恢复所有运行时签名。需要工具正确识别时，可以使用 `inspect.signature`、`__wrapped__` 或显式维护签名。

### 10.4 `create_task` 后可以不保存返回值吗？

不建议。保存任务可以观察异常、取消任务和等待结束。生命周期不清晰的后台 Task 很容易泄漏或在事件循环关闭时被销毁。

### 10.5 `yield` 和 `await` 的区别是什么？

`yield` 是迭代器/生成器协议的产出和暂停。`await` 是可等待对象协议的挂起和恢复，通常由事件循环调度。两者都能暂停函数，但消费者和调度模型不同。

## 11. 总结与参考

- 普通函数调用通常直接执行，生成器函数调用返回 generator，`async def` 调用返回 coroutine。
- 闭包通过 cell 保存外层变量，装饰器本质是可调用对象变换。
- 生成器协议由 `next`、`send`、`throw`、`close` 组成，`yield from` 可以完整委托子生成器。
- coroutine 只有交给事件循环或 Task 才会执行，取消应清理后继续传播 `CancelledError`。
- `TaskGroup` 和异步生成器帮助建立结构化生命周期，但不能消除阻塞调用和资源管理责任。

参考：

- [Python 函数定义](https://docs.python.org/3/reference/compound_stmts.html#function-definitions)
- [生成器](https://docs.python.org/3/reference/expressions.html#yield-expressions)
- [asyncio](https://docs.python.org/3/library/asyncio.html)
- [contextlib 与装饰器工具](https://docs.python.org/3/library/contextlib.html)
