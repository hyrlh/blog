---
title: Python C 扩展、Cython、CPython API 与性能
date: 2026-12-28 00:45:00
tags:
  - Python
  - CPython
  - C扩展
  - Cython
  - C API
  - 性能
  - GIL
categories:
  - Python
comments: true
---
本文讨论 Python 代码进入 C/C++ 边界后的对象、引用、ABI、GIL 和性能问题。重点不是鼓励“为了快就写 C”，而是建立从测量到优化、从 Python API 到扩展模块的决策路径。

**文章定位**：C 扩展、Cython、CPython API 和性能母篇

**前置知识**：Python 对象模型、包构建、C 基础和指针概念。

**覆盖范围**：CPython C API、模块初始化、引用计数、异常设置、GIL、limited API/abi3、Cython、ctypes/cffi 区别、profiling 和扩展性能边界。

**暂不覆盖**：完整 NumPy C API、PyTorch 自定义算子、Stable ABI 的所有细节和特定编译器优化。

**验证环境**：CPython 3.13.3，macOS arm64，Clang 16 系列工具链，`python3-config` 可用。Cython 和 mypy 当前环境未安装。

## 1. 优化路径先于语言选择

```text
确认问题可复现
    ↓
测量：timeit / cProfile / tracemalloc / 系统 profiler
    ↓
优化 Python 算法、数据结构、批处理和 I/O
    ↓
确认热点仍占主要成本
    ↓
选择：释放 GIL 的库 / Cython / C API / ctypes / cffi / 外部进程
    ↓
构建 wheel、测试 ABI、验证生命周期和异常路径
```

C 扩展会增加编译器、ABI、内存、引用计数、调试和发布成本。没有 profiling 证据时，直接移植代码通常会把问题从“慢”变成“难维护且仍然慢”。

## 2. CPython 对象和引用计数

### 2.1 `PyObject*` 是对象指针

CPython C API 使用 `PyObject*` 表示 Python 对象。具体类型通常通过宏或函数转换：

```c
PyObject* value = PyLong_FromLong(42);
if (value == NULL) {
    return NULL;
}

long number = PyLong_AsLong(value);
Py_DECREF(value);
```

创建新对象通常得到一个新的强引用。使用完毕必须 `Py_DECREF`。借用引用不能随意 `DECREF`，跨越可能执行 Python 代码的调用时还要确认对象生命周期。

### 2.2 异常是返回值之外的状态

许多 C API 在失败时返回 `NULL`、`-1` 或特殊值，并设置 Python 异常：

```c
PyObject* result = PyObject_CallNoArgs(callable);
if (result == NULL) {
    return NULL;  /* 把已设置的异常传回 Python */
}
```

成功返回 `NULL` 也可能是合法的特殊情况，必须以对应 API 文档为准。扩展不能只检查 C 返回值而忘记 `PyErr_Occurred()`。

## 3. 最小 C 扩展模块

### 3.1 C 源码

```c
#define PY_SSIZE_T_CLEAN
#include <Python.h>

static PyObject* add(PyObject* self, PyObject* args) {
    long left;
    long right;
    if (!PyArg_ParseTuple(args, "ll", &left, &right)) {
        return NULL;
    }
    return PyLong_FromLong(left + right);
}

static PyMethodDef methods[] = {
    {"add", add, METH_VARARGS, "Add two integers."},
    {NULL, NULL, 0, NULL},
};

static struct PyModuleDef module = {
    PyModuleDef_HEAD_INIT,
    "fastmath",
    "A minimal CPython extension.",
    -1,
    methods,
};

PyMODINIT_FUNC PyInit_fastmath(void) {
    return PyModule_Create(&module);
}
```

### 3.2 直接编译

```bash
suffix=$(python3-config --extension-suffix)
clang -shared -fPIC \
  $(python3-config --includes) \
  -undefined dynamic_lookup \
  fastmath.c \
  -o "fastmath${suffix}"
python3 -c "import fastmath; print(fastmath.add(2, 3))"
```

实际项目不应长期依赖手写命令，应把扩展放进 `pyproject.toml` 的构建后端，由 wheel 构建流程处理编译器、平台标签和安装路径。

## 4. 模块初始化和 ABI

### 4.1 `PyMODINIT_FUNC`

模块名 `fastmath` 必须和初始化函数 `PyInit_fastmath` 匹配。文件名中的扩展后缀由 `python3-config --extension-suffix` 或构建后端决定。名字不匹配时，Python 可能报找不到初始化函数。

### 4.2 Limited API 和 `abi3`

CPython 扩展可以选择直接使用当前版本的完整 API，或者使用 Limited API/Stable ABI 的子集。后者有机会让同一 wheel 跨越多个 Python 3.x 版本，代价是可用 API 受限，且第三方依赖未必遵循同一 ABI。

“使用 `abi3`”不是自动跨平台。操作系统、架构、编译器运行库和外部动态库仍然要匹配。

### 4.3 引用 CPython 内部结构

直接访问未公开结构字段会绑定到 CPython 私有布局，升级小版本也可能失败。优先使用公开 API、Limited API 或成熟绑定工具，除非项目明确接受版本耦合。

## 5. GIL、线程和扩展代码

### 5.1 默认不要在持有 GIL 时做长计算

扩展入口通常在持有 GIL 的线程中执行。如果 C 代码执行很长的纯计算，可以在不访问 Python 对象时释放 GIL：

```c
Py_BEGIN_ALLOW_THREADS
long result = expensive_native_work(input);
Py_END_ALLOW_THREADS
```

释放期间不能读写 Python 对象，不能调用普通 Python C API，也不能假设异常状态仍可直接操作。重新获得 GIL 后再创建 Python 对象和设置异常。

### 5.2 free-threaded 构建的额外边界

Python 3.13 有条件支持 free-threaded CPython。扩展如果依赖全局静态状态、借用引用生命周期或隐式 GIL 保护，需要单独检查线程安全。一个在普通构建上“安全”的 C 扩展不一定兼容 free-threaded 解释器。

## 6. Cython、ctypes 和 cffi

| 方案 | 适合场景 | 主要边界 |
|---|---|---|
| C API | 完整控制对象、异常、线程和 ABI | 开发和维护成本高 |
| Cython | 逐步给 Python 代码加静态类型、调用 C 库 | 需要 Cython 构建链和生成代码审查 |
| ctypes | 调用已有 C ABI 动态库，少量胶水 | 类型声明和崩溃风险由调用者承担 |
| cffi | 声明或解析 C ABI，适合外部库封装 | 仍需处理 ABI、生命周期和平台库 |
| 外部进程 | 隔离崩溃、复用 CLI 工具 | IPC 和启动成本，错误模型不同 |

Cython 适合已有 Python 算法逐步静态化，不代表所有 Python 语法都能获得 C 级性能。对象操作、动态分派和 Python 回调仍然有成本。

## 7. 性能测量工具

### 7.1 `timeit` 测量微基准

```python
from timeit import timeit

seconds = timeit("sum(range(1000))", number=10_000)
print(seconds)
```

微基准应固定输入、预热策略和重复次数。不要用一次 wall-clock 结果推导整个服务性能。

### 7.2 `cProfile` 看函数级热点

```bash
python3 -m cProfile -s cumulative app.py
```

它适合发现 Python 函数层面的累计耗时。C 扩展内部热点需要系统 profiler 或扩展侧计时。

### 7.3 `tracemalloc` 看 Python 分配

```python
import tracemalloc

tracemalloc.start()
objects = [bytes(1024) for _ in range(100)]
current, peak = tracemalloc.get_traced_memory()
print(current, peak)
tracemalloc.stop()
```

`tracemalloc` 主要观察 Python 分配，不能完整覆盖 C malloc、GPU 内存或外部库缓存。

## 8. 性能优化的常见误区

- 先把 Python 循环翻译成 C，忽略了算法和数据结构问题。
- 用 C 扩展减少计算，却在每个元素上频繁创建/解析 Python 对象。
- 释放 GIL 后仍访问 Python 对象。
- 只测单机吞吐，不测启动、内存峰值、异常和取消路径。
- 只构建本机扩展，不验证 wheel 标签、Python ABI 和目标平台。
- 用 `ctypes` 调用错误签名，导致静默内存破坏。

## 9. 版本、平台与构建差异

| 主题 | 本文基线 | 边界 |
|---|---|---|
| CPython | 3.13.3 | C API 与私有布局按小版本核对 |
| Python headers | `python3-config` 提供 | 解释器和头文件必须匹配 |
| Clang | 本机 Apple/Clang 16 系列 | 目标平台编译器选项不同 |
| Limited API | 条件使用 | 可用 API 子集受限 |
| `abi3` wheel | 条件支持 | 不等于跨 OS/架构 |
| Cython | 本机未安装 | 未执行 Cython 构建验证 |
| free-threaded | 3.13 条件构建 | 未在本机验证 |

## 10. 综合实验

在一个临时目录创建 `fastmath.c` 后执行：

```bash
suffix=$(python3-config --extension-suffix)
clang -shared -fPIC \
  $(python3-config --includes) \
  -undefined dynamic_lookup \
  fastmath.c \
  -o "fastmath${suffix}"
PYTHONPATH=. python3 -c "import fastmath; assert fastmath.add(20, 22) == 42"
```

同时运行：

```bash
python3 -m cProfile -s cumulative -c 'sum(i * i for i in range(10000))'
```

本机验证覆盖最小 C 扩展导出、Python 导入、返回值转换和标准 profiler。未覆盖 Cython、abi3 wheel、Windows/Linux 构建和 sanitizer。

## 11. 工程选型与 FAQ

### 11.1 什么时候值得写 C 扩展？

热点已经被 profiling 证实、算法无法通过 Python 级优化解决、调用边界可以批量化，并且团队能够维护跨平台构建和 ABI 时再考虑。

### 11.2 Cython 比 C API 安全吗？

它减少了部分手写引用计数和模块初始化代码，但生成的 C 仍然受内存、异常、ABI 和编译器边界影响。必须像审查 C 代码一样验证发布产物。

### 11.3 扩展函数异常如何返回？

设置 Python 异常后返回 `NULL`，整数返回型 API 按文档使用错误值并检查异常。不能返回一个普通的错误码后期待 Python 自动知道异常原因。

### 11.4 为什么释放 GIL 后崩溃？

常见原因是访问 Python 对象、借用引用失效、共享静态状态没有同步，或者第三方库本身不是线程安全的。

## 12. 总结与参考

- C 扩展的核心是对象所有权、引用计数、异常状态、GIL 和 ABI。
- 性能优化必须先测量，优先解决算法、数据结构、批处理和 I/O 边界。
- C API、Cython、ctypes、cffi 和外部进程适合不同的控制力与隔离需求。
- wheel、Python ABI、平台架构和编译器是扩展发布的一体化问题。

参考：

- [Python/C API Reference Manual](https://docs.python.org/3/c-api/)
- [Extending and Embedding Python](https://docs.python.org/3/extending/)
- [Stable ABI](https://docs.python.org/3/c-api/stable.html)
- [Cython Documentation](https://cython.readthedocs.io/)
- [cProfile](https://docs.python.org/3/library/profile.html)
