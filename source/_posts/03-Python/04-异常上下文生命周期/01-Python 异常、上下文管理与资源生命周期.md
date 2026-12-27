---
title: Python 异常、上下文管理与资源生命周期
date: 2026-12-28 00:05:00
tags:
  - Python
  - CPython
  - 异常处理
  - 上下文管理
  - 资源生命周期
  - ExceptionGroup
categories:
  - Python
comments: true
---
本文从 CPython 3.13.3 的异常传播和资源管理行为出发，说明 `try`、`raise`、异常链、`ExceptionGroup`、上下文管理器、`ExitStack`、异步上下文和对象生命周期如何组合。重点是把“错误如何传播”和“资源如何释放”放在同一条控制流里理解。

**文章定位**：Python 异常、上下文管理和资源生命周期母篇

**前置知识**：函数、生成器、协程和基本对象模型。

**覆盖范围**：异常层次、异常传播、`else/finally`、异常链、`except*`、同步/异步上下文管理器、`contextlib`、文件和锁等资源生命周期、引用计数与循环垃圾回收、取消和退出边界。

**暂不覆盖**：具体 Web 框架错误页、数据库事务框架、操作系统信号的完整工程策略。

**验证环境**：CPython 3.13.3，macOS arm64。

## 1. 错误和资源的统一模型

```text
进入资源作用域
    ↓
执行可能失败的操作
    ├── 正常路径 ──> else ──> finally/退出上下文
    └── 异常路径 ──> 匹配 except ──> raise/恢复
                         ↓
                  finally/上下文 __exit__
```

`finally` 和上下文管理器的退出方法是资源释放边界。它们不应被当作“记录日志的装饰”，因为返回值、异常吞掉和二次异常都可能改变调用者看到的结果。

## 2. 异常层次和传播

### 2.1 `BaseException` 与 `Exception`

常规业务异常应继承 `Exception`。`SystemExit`、`KeyboardInterrupt` 和 `GeneratorExit` 直接或间接属于 `BaseException`，通常不应该被宽泛的 `except Exception` 捕获。

```python
class ProtocolError(Exception):
    pass

try:
    raise ProtocolError("bad frame")
except Exception as exc:
    print(type(exc).__name__, exc)
```

不要默认写裸 `except:`。它会捕获用户中断和进程退出信号，可能阻止程序正常终止。

### 2.2 `try/except/else/finally`

```python
def parse_number(text):
    try:
        value = int(text)
    except ValueError as exc:
        raise ValueError(f"invalid number: {text!r}") from exc
    else:
        return value * 2
    finally:
        print("parse attempt finished")
```

- `try` 放可能抛异常的操作。
- `except` 只处理明确可以恢复的异常。
- `else` 只在没有异常时执行，避免把不应捕获的错误放进 `try`。
- `finally` 无论成功、失败、返回还是再次抛异常都会执行。

### 2.3 异常匹配顺序

异常按 `except` 从上到下匹配：

```python
try:
    raise FileNotFoundError("missing")
except FileNotFoundError:
    print("specific")
except OSError:
    print("general")
```

子类必须放在父类之前，否则后面的分支永远不会执行。多个无关异常可以写成元组，但应避免把不相关的恢复逻辑混在一起。

## 3. 重新抛出、异常链和语义边界

### 3.1 `raise` 保留当前异常

```python
try:
    open("missing.txt")
except OSError:
    log_error()
    raise
```

裸 `raise` 保留原 traceback。`raise exc` 也会重新抛出对象，但可能改变 traceback 展示位置。

### 3.2 `raise ... from ...`

```python
class ConfigError(Exception):
    pass

try:
    value = int("x")
except ValueError as exc:
    raise ConfigError("port must be an integer") from exc
```

异常链让上层异常表达业务语义，同时保留底层原因。不要为隐藏敏感信息而直接丢弃所有链路，可以使用 `from None` 控制展示，但日志中仍应保留安全的诊断上下文。

### 3.3 `finally` 中的返回值会覆盖异常

```python
def dangerous():
    try:
        raise RuntimeError("original")
    finally:
        return "hidden"

print(dangerous())
```

这个函数会吞掉原异常。`finally` 中不应随意 `return`、`break` 或 `continue`，尤其不要在资源清理代码中覆盖失败结果。

## 4. ExceptionGroup 与 `except*`

Python 3.11 引入异常组，用于一次报告多个并发任务或批量操作错误：

```python
try:
    raise ExceptionGroup(
        "batch failed",
        [ValueError("bad value"), OSError("unavailable")],
    )
except* ValueError as group:
    print("value errors", len(group.exceptions))
except* OSError as group:
    print("os errors", len(group.exceptions))
```

`except*` 会从异常组中提取匹配部分，未匹配部分继续传播。它不能和普通 `except` 在同一个 `try` 中任意混用。异步 TaskGroup 失败时可能产生 ExceptionGroup，因此上层必须设计聚合错误的日志和重试策略。

## 5. 上下文管理器

### 5.1 `with` 的协议

```python
class Managed:
    def __enter__(self):
        print("acquire")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("release", exc_type)
        return False

with Managed() as resource:
    print("use", resource)
```

`with expr as target` 大致对应：

```python
manager = expr
value = manager.__enter__()
try:
    target = value
    body()
except BaseException as exc:
    suppress = manager.__exit__(type(exc), exc, exc.__traceback__)
    if not suppress:
        raise
else:
    manager.__exit__(None, None, None)
```

`__exit__` 返回真值会吞掉异常。只有明确完成恢复时才应返回 `True`。

### 5.2 `contextlib.contextmanager`

```python
from contextlib import contextmanager

@contextmanager
def transaction():
    print("begin")
    try:
        yield
    except Exception:
        print("rollback")
        raise
    else:
        print("commit")

with transaction():
    print("work")
```

装饰器把生成器的 `yield` 前后转换成 `__enter__` 和 `__exit__`。生成器必须只产生一次值。资源获取失败时不要执行 `yield`，并确保清理放在 `finally` 或对应异常路径。

### 5.3 `ExitStack` 动态管理多个资源

```python
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(path, encoding="utf-8")) for path in paths]
    # 后进先出地关闭所有成功进入的资源
```

`ExitStack` 适合资源数量动态、部分获取可能失败或需要把已有清理回调纳入同一作用域的场景。它把清理注册顺序和清理执行顺序分开管理。

## 6. 异步上下文管理

### 6.1 `async with`

```python
class AsyncResource:
    async def __aenter__(self):
        print("async acquire")
        return self

    async def __aexit__(self, exc_type, exc, tb):
        print("async release")
        return False

async def main():
    async with AsyncResource():
        await asyncio.sleep(0)
```

异步上下文协议是 `__aenter__` 和 `__aexit__`。资源获取、释放本身可以等待 I/O。取消发生时，`__aexit__` 仍是清理边界，应避免吞掉 `CancelledError`。

### 6.2 `AsyncExitStack`

```python
from contextlib import AsyncExitStack, asynccontextmanager

@asynccontextmanager
async def open_async_resource():
    yield "resource"

async def main():
    async with AsyncExitStack() as stack:
        resource = await stack.enter_async_context(open_async_resource())
        print(resource)
```

同步和异步资源混合时，可用 `enter_context` 和 `enter_async_context` 统一注册。框架生命周期、批量连接和动态订阅都适合使用它。

## 7. 对象生命周期和资源释放

### 7.1 引用计数不是资源协议

CPython 使用引用计数作为主要回收机制，引用数降为零时通常立即释放对象。但这属于 CPython 实现行为，不是 Python 语言保证。其他解释器或循环引用场景可能延迟析构。

```python
class Tracer:
    def __del__(self):
        print("finalized")

item = Tracer()
del item
```

文件、锁、socket 和事务不能只依赖 `__del__`。使用 `with`、显式 `close` 或框架生命周期管理。

### 7.2 循环引用与垃圾回收

```python
import gc

class Node:
    pass

first = Node()
second = Node()
first.other = second
second.other = first
del first, second
print(gc.collect())
```

循环引用不能仅靠引用计数清理，循环垃圾收集器会周期性检测。`__del__`、全局缓存和回调环可能让对象更难回收。对长生命周期服务，应观察对象增长和缓存淘汰。

### 7.3 `weakref` 避免缓存拥有对象

```python
import weakref

class Cacheable:
    pass

obj = Cacheable()
cache = weakref.WeakValueDictionary()
cache["item"] = obj
print(cache["item"] is obj)
del obj
print("item" in cache)
```

弱引用不会延长目标对象生命周期。它适合观察性缓存和反向索引，不适合需要保证对象一直存在的业务状态。

### 7.4 `atexit` 不是异常安全替代品

`atexit` 只适合进程正常退出时的轻量收尾。被 `os._exit`、崩溃、强制终止或宿主进程杀死时，它可能不执行。关键资源应在局部上下文中释放。

## 8. 异常、取消和资源组合

### 8.1 取消应继续传播

```python
async def operation():
    try:
        await do_io()
    except asyncio.CancelledError:
        await close_io()
        raise
```

捕获取消只为了清理，清理完成后重新抛出。把取消转换成普通成功结果会破坏 TaskGroup、超时和上层关闭流程。

### 8.2 超时是取消的一种表现

```python
import asyncio

async def operation():
    await asyncio.sleep(0)

async def main():
    async with asyncio.timeout(1):
        await operation()
```

超时上下文通常通过取消内部任务，再把结果转换为 `TimeoutError`。资源管理器必须能承受取消发生在获取中、使用中和释放中的不同阶段。

### 8.3 资源获取和业务逻辑分离

```python
with open(path, encoding="utf-8") as stream:
    data = stream.read()

# 离开 with 后只处理 data，不再依赖已关闭的 stream
```

短作用域可以减少异常路径数量。资源句柄不应泄漏到长期对象，除非长期对象明确实现同样的关闭协议。

## 9. 版本与实现差异

| 特性 | 版本 | 边界 |
|---|---|---|
| `with` 与上下文协议 | Python 2.6/3.0 | 语言基础机制 |
| `contextlib.ExitStack` | Python 3.3 | 动态同步资源 |
| `async with` | Python 3.5 | 异步上下文协议 |
| `AsyncExitStack` | Python 3.7 | 动态异步资源 |
| `ExceptionGroup` / `except*` | Python 3.11 | 并发错误聚合 |
| `asyncio.timeout` | Python 3.11 | 结构化超时 |
| CPython 引用计数行为 | 实现相关 | 不能当作跨解释器保证 |

本文在 CPython 3.13.3 普通构建上验证。PyPy、free-threaded CPython、嵌入式解释器和异步框架可能改变析构时机、调度时序和异常日志形态。

## 10. 综合实验

```python
import asyncio
from contextlib import asynccontextmanager


@asynccontextmanager
async def resource(name):
    print("open", name)
    try:
        yield name
    except asyncio.CancelledError:
        print("cancel", name)
        raise
    finally:
        print("close", name)


async def main():
    async with resource("demo") as name:
        print("use", name)
        try:
            raise ValueError("bad input")
        except ValueError as exc:
            raise RuntimeError("operation failed") from exc


try:
    asyncio.run(main())
except RuntimeError as exc:
    print(type(exc.__cause__).__name__, exc)
```

预期现象是先输出 `open`，异常链被保留，离开上下文时输出 `close`。验证命令：

```bash
python3 /tmp/python_exception_context.py
python3 -m compileall -q /tmp/python_exception_context.py
```

## 11. FAQ 与工程建议

### 11.1 什么时候捕获异常？

只在当前层能够处理、转换、补充上下文或决定重试时捕获。无法处理时使用裸 `raise` 或异常链向上传递。

### 11.2 `finally` 和 `with` 选哪个？

一次性资源且逻辑简单时，`with` 更能表达协议。需要多个动态资源或异步资源时使用 `ExitStack`。`finally` 适合局部清理和不便抽象成上下文管理器的状态恢复。

### 11.3 可以用 `__del__` 关闭文件吗？

不应依赖。析构时机受实现、循环引用和进程退出方式影响。文件、锁、事务和连接使用显式上下文。

### 11.4 异常日志应该在哪里记录？

靠近能提供上下文的位置记录一次，并向上保留异常链。每层重复打印完整 traceback 会造成噪声和重复告警。

## 12. 总结与参考

- 异常传播、上下文退出和资源释放是一条控制流，必须一起设计。
- `raise from` 保留底层原因，`ExceptionGroup` 表达并发或批量失败集合。
- `with`/`async with` 是资源所有权的显式边界，`ExitStack` 处理动态资源集合。
- CPython 的引用计数可以解释常见即时析构，但不能替代资源协议。
- 取消和超时必须经过清理路径后继续传播，不能被悄悄吞掉。

参考：

- [Python 异常](https://docs.python.org/3/tutorial/errors.html)
- [异常层次](https://docs.python.org/3/library/exceptions.html)
- [contextlib](https://docs.python.org/3/library/contextlib.html)
- [垃圾回收](https://docs.python.org/3/library/gc.html)
- [weakref](https://docs.python.org/3/library/weakref.html)
