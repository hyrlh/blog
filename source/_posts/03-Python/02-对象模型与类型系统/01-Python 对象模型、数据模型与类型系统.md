---
title: Python 对象模型、数据模型与类型系统
date: 2026-12-28 01:20:00
tags:
  - Python
  - CPython
  - 对象模型
  - 数据模型
  - 类型系统
  - 描述器
categories:
  - Python
comments: true
---
本文从 CPython 3.13.3 的可观察行为和 Python 数据模型出发，梳理对象、类型、类、实例、属性查找、描述器、继承、特殊方法、`__slots__`、抽象基类和静态类型检查之间的关系。重点是建立一套能解释框架行为的模型，而不是罗列魔术方法。

## 1. 文章定位

本文适合已经会写 Python 函数和模块，希望理解 ORM、Web 框架、装饰器、数据类、插件和类型检查行为的读者。解释器字节码、垃圾回收、asyncio 和 C API 会在其他文章继续深入。

## 2. 对象、类型和类

Python 中几乎所有值都是对象。一个对象至少具有：

- 身份 `id(obj)`。
- 类型 `type(obj)`。
- 值和可访问属性。

类本身也是对象，类的类型通常是 `type` 或其元类：

```python
class User:
    pass

u = User()
print(type(u) is User)
print(type(User) is type)
print(id(u))
```

关系可以表示为：

```text
u ──实例──> User ──实例──> type
```

`type(obj)` 决定默认属性查找、特殊方法和实例布局。改变对象的 `__class__` 只有在布局兼容并满足实现约束时才安全，不能当作普通类型转换。

## 3. 属性查找顺序

`obj.attr` 会进入 `type(obj).__getattribute__`。默认查找大致遵循：

1. 类型 MRO 中的数据描述器。
2. 实例 `__dict__`。
3. 类型 MRO 中的非数据描述器或普通类属性。
4. `__getattr__` 兜底。

描述器是否为数据描述器，取决于是否实现 `__set__` 或 `__delete__`。

```python
class Descriptor:
    def __get__(self, instance, owner):
        if instance is None:
            return self
        return 42

class User:
    value = Descriptor()

print(User.value)
print(User().value)
```

数据描述器可以压过实例同名属性。属性访问不是简单的字典查找，这是很多框架实现延迟加载、字段校验和绑定方法的基础。

## 4. 函数、绑定方法和描述器

函数对象实现描述器协议。访问 `obj.method` 时，函数描述器把实例作为第一个参数绑定：

```python
class Counter:
    def add(self, x):
        return x + 1

c = Counter()
print(Counter.add)
print(c.add)
print(c.add(2))
```

`Counter.add` 是函数对象，`c.add` 是 bound method，包含函数和实例。`staticmethod`、`classmethod` 是不同的描述器包装：

- `staticmethod` 不自动注入实例或类。
- `classmethod` 自动注入 `cls`。
- 普通方法自动注入 `self`。

## 5. `__getattribute__` 与 `__getattr__`

`__getattribute__` 拦截所有属性访问，容易递归：

```python
class Safe:
    def __getattribute__(self, name):
        if name == 'raw':
            return object.__getattribute__(self, name)
        return object.__getattribute__(self, name)
```

`__getattr__` 只在默认查找失败后调用，适合懒加载或兼容旧字段：

```python
class Settings:
    def __init__(self):
        self.values = {'timeout': 3}

    def __getattr__(self, name):
        try:
            return self.values[name]
        except KeyError:
            raise AttributeError(name) from None
```

如果需要保持 IDE、静态类型检查和调试器可理解，应优先使用明确属性和 `__getattr__` 的有限映射，避免把任意拼写都吞掉。

## 6. 实例字典、`__slots__` 和内存布局

普通用户类实例通常有 `__dict__`，可以动态增加属性：

```python
class Point:
    pass

p = Point()
p.x = 1
p.y = 2
print(p.__dict__)
```

`__slots__` 可以声明固定字段，减少实例字典开销并阻止未声明属性：

```python
class Point:
    __slots__ = ('x', 'y')
```

`__slots__` 的工程代价：

- 默认不再有 `__dict__`。
- 默认不支持弱引用，除非声明 `__weakref__`。
- 多继承时可能出现布局冲突。
- 序列化、调试和 monkey patch 更复杂。

只有在实例数量很大、字段稳定且内存收益可测量时，才建议使用 `__slots__`。它不是通用性能开关。

## 7. MRO、继承和 `super()`

Python 使用 C3 线性化计算方法解析顺序：

```python
class A:
    def run(self):
        return ['A']

class B(A):
    def run(self):
        return super().run() + ['B']

class C(A):
    def run(self):
        return super().run() + ['C']

class D(B, C):
    def run(self):
        return super().run() + ['D']

print(D.mro())
print(D().run())
```

`super()` 不是“调用父类”，而是从当前类在 MRO 中的位置继续查找。要让协作式多继承成立，每个实现都应调用 `super()`，并保持兼容的参数契约。

## 8. 特殊方法和运算符协议

特殊方法通常由解释器在类型上查找，而不是通过实例属性查找：

```python
class Number:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        return Number(self.value + other.value)

    def __repr__(self):
        return f'Number({self.value})'
```

`a + b` 会遵循 `__add__`、必要时 `__radd__` 和 `NotImplemented` 协议。实现二元运算时，遇到不支持的类型应返回 `NotImplemented`，让另一侧或解释器继续尝试，而不是随意抛出不准确的异常。

常见协议包括：

- 容器：`__len__`、`__getitem__`、`__iter__`。
- 上下文管理：`__enter__`、`__exit__`。
- 异步：`__aenter__`、`__aexit__`、`__aiter__`。
- 可调用对象：`__call__`。
- 比较和哈希：`__eq__`、`__lt__`、`__hash__`。

## 9. `__eq__`、`__hash__` 与可变性

如果对象实现相等比较但不提供稳定哈希，Python 通常会把它变成不可哈希对象。可哈希对象放入 set 或作为 dict key 后，其参与比较的字段必须保持稳定。

```python
class Key:
    def __init__(self, value):
        self.value = value

    def __eq__(self, other):
        return isinstance(other, Key) and self.value == other.value

    def __hash__(self):
        return hash(self.value)
```

如果 `value` 后续改变，dict 可能再也找不到该 key。工程上应使用不可变字段作为 key，或把可变对象和索引结构分离。

## 10. 抽象基类和协议

`abc.ABC` 用显式继承和 `@abstractmethod` 表达运行时接口约束：

```python
from abc import ABC, abstractmethod

class Encoder(ABC):
    @abstractmethod
    def encode(self, frame: bytes) -> bytes:
        pass
```

`typing.Protocol` 更偏向结构化类型检查：

```python
from typing import Protocol

class SupportsEncode(Protocol):
    def encode(self, frame: bytes) -> bytes: ...
```

二者边界：

- ABC 可在运行时阻止抽象类实例化，并能提供共享实现。
- Protocol 主要服务静态类型检查，运行时是否可检查取决于 `@runtime_checkable`。
- 第三方插件系统通常更适合 Protocol + 显式能力探测。

## 11. 泛型、类型注解与运行时

Python 的类型注解默认不负责运行时校验：

```python
def scale(value: int, factor: float) -> float:
    return value * factor
```

注解可以被 `typing.get_type_hints` 读取，也可以被 mypy、pyright 或 IDE 使用。运行时库若要校验，应明确在边界层执行，不要假设解释器自动拒绝错误类型。

Python 3.9 以后内置集合支持参数化语法，Python 3.12/3.13 继续改善泛型和类型参数语法，但第三方工具对新语法的支持仍需记录版本矩阵。

## 12. dataclass、property 和字段语义

`dataclasses.dataclass` 生成 `__init__`、`__repr__`、比较方法等，但字段默认值、`default_factory`、冻结和 slots 都会改变对象行为：

```python
from dataclasses import dataclass, field

@dataclass(slots=True)
class Packet:
    payload: bytes
    tags: list[str] = field(default_factory=list)
```

`property` 是数据描述器，可把方法暴露成属性：

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius
```

property 的 setter、缓存和异常行为属于 API 契约，不能只把它看作语法糖。

## 13. 元类和类创建过程

类语句大致经历：

```text
解析 class body
  ↓
选择 metaclass
  ↓
metaclass.__prepare__
  ↓
执行 class body
  ↓
metaclass.__new__
  ↓
metaclass.__init__
```

元类可以注册字段、修改类命名空间或生成方法，但会影响继承、调试、序列化和工具支持。大型项目应优先使用装饰器、`__init_subclass__` 或显式注册表，只有在确实需要控制类创建时再引入元类。

## 14. 运行时实验

### 14.1 描述器覆盖实例字段

```python
class Data:
    def __get__(self, instance, owner):
        return 'descriptor'
    def __set__(self, instance, value):
        instance.__dict__['_value'] = value

class Demo:
    value = Data()

d = Demo()
d.__dict__['value'] = 'instance'
print(d.value)  # descriptor
```

### 14.2 观察 MRO

```python
print(D.mro())
print(D.__mro__)
```

### 14.3 观察对象布局

```python
import sys
print(sys.getsizeof(Point()))
```

`sys.getsizeof` 只统计对象自身和部分直接布局，不包含引用对象的完整递归大小。内存比较应使用统一数据集和工具，不要只看单个实例。

## 15. 常见问题

### 为什么给实例设置 `__len__` 没有效果？

特殊方法通常从类型上查找。应在类中定义 `__len__`，而不是只给一个实例动态添加同名属性。

### 为什么 `__getattr__` 没有被调用？

只有默认属性查找失败时才会调用。若 `__getattribute__` 已返回值、描述器已处理或属性存在于实例字典中，`__getattr__` 不会介入。

### `__slots__` 一定更快吗？

不一定。它可能降低内存占用，但会增加继承、序列化和扩展难度。需要基准测试验证。

### 为什么自定义 `__eq__` 后对象不能放入 set？

可变对象的相等和哈希关系不稳定。显式提供稳定 `__hash__`，或把对象设计成不可变 key。

## 16. 版本与验证范围

本文以 CPython 3.13.3 为验证基线，覆盖稳定的数据模型协议。Python 实现、类型检查器和框架可能在以下方面存在差异：

- 字节码和对象布局。
- `__slots__` 的内存收益。
- 泛型语法和类型检查器支持。
- 子解释器、free-threaded build 和 C 扩展行为。

已验证描述器、MRO、`super()`、dataclass slots、`__eq__`/`__hash__` 和 Protocol 示例。未在本文验证 PyPy、MicroPython 或 free-threaded CPython 的性能差异。

## 17. 总结

1. Python 属性访问由描述器、实例字典、MRO 和 `__getattr__` 共同决定。
2. 函数、property、classmethod 和字段工具都建立在描述器协议上。
3. `super()` 遵循 MRO 继续查找，协作式多继承必须保持一致的 `super()` 契约。
4. 特殊方法在类型上查找，不能只向单个实例动态添加。
5. `__slots__`、dataclass、ABC 和 Protocol 都是对象模型上的工程选择，必须结合内存、工具和兼容性评估。
6. 类型注解主要服务静态分析，运行时校验需要显式边界。
