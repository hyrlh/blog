---
title: Python 包管理、虚拟环境与构建发布
date: 2026-12-28 00:35:00
tags:
  - Python
  - CPython
  - pip
  - uv
  - 虚拟环境
  - pyproject
  - 构建发布
categories:
  - Python
comments: true
---
本文从 Python 3.13.3 的项目实践出发，梳理虚拟环境、依赖声明、`pyproject.toml`、editable install、wheel、sdist、私有索引和发布流程。目标是让“本地能运行”逐步变成可复现、可审计、可安装、可升级的交付物。

**文章定位**：包管理、虚拟环境和构建发布母篇

**前置知识**：Python 模块和包结构，基本命令行操作。

**覆盖范围**：`venv`、pip、uv、`pyproject.toml`、PEP 517/518/621、依赖分组、锁定与约束、wheel/sdist、构建后端、editable install、命令行入口和发布检查。

**暂不覆盖**：某个云厂商的私有仓库、Poetry/PDM 的全部命令、复杂 monorepo 发布编排。

**验证环境**：CPython 3.13.3、macOS arm64、uv 0.9.17、pip 25.0.1、wheel 0.44.0。`pytest` 命令来自另一套 Python 3.12 环境，不能把它当作 CPython 3.13 的依赖。

## 1. 从源码目录到可安装发行物

```text
项目源码
  ├── pyproject.toml
  ├── src/package_name/
  └── tests/
      ↓
创建隔离环境
      ↓
解析直接依赖和间接依赖
      ↓
开发安装 editable install
      ↓
运行测试、类型检查和构建检查
      ↓
wheel / sdist
      ↓
发布到索引或内部制品库
      ↓
目标环境安装并验证
```

包管理解决的是依赖和交付边界，虚拟环境解决的是解释器和 site-packages 隔离，构建系统解决的是源码如何变成可安装文件。三者不能互相替代。

## 2. 虚拟环境

### 2.1 `venv` 的基本流程

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
python -m pip list
```

使用 `python -m pip` 可以确保 pip 对应当前 `python`。不要直接相信 shell 中的 `pip` 路径，尤其在同时安装系统 Python、Homebrew Python、conda 和 uv 时。

### 2.2 虚拟环境不是完整隔离

venv 隔离 site-packages 和脚本入口，但仍共享底层解释器、操作系统、CPU 架构和系统动态库。包含 C 扩展的依赖可能因为 Python 小版本、架构、编译器或系统库不同而不可用。

### 2.3 uv 管理环境和依赖

uv 可以创建虚拟环境并执行 pip 兼容安装：

```bash
uv venv --python 3.13
uv pip install -e .
uv pip compile pyproject.toml -o requirements.lock
uv run python -c "import package_name"
```

命令是否可用取决于 uv 版本和项目配置。团队应固定 uv 版本或在 CI 中记录实际版本，不能把一个人的全局工具状态当作项目契约。

## 3. `pyproject.toml` 的项目元数据

### 3.1 最小配置

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "demo-package"
version = "0.1.0"
description = "A small example package"
requires-python = ">=3.11"
dependencies = [
  "requests>=2.31,<3",
]

[project.scripts]
demo-cli = "demo_package.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

`[build-system]` 告诉前端如何创建隔离构建环境，`[project]` 描述发行元数据和运行依赖，`[project.scripts]` 生成命令行入口。`requires-python` 是安装器筛选版本的约束，不会替代运行时兼容测试。

### 3.2 `src` 布局

```text
project/
├── pyproject.toml
├── src/
│   └── demo_package/
│       ├── __init__.py
│       └── cli.py
└── tests/
```

`src` 布局避免测试时意外从当前目录导入未安装源码，更接近用户安装后的行为。开发阶段使用 editable install，让环境中的包指向源码目录。

### 3.3 依赖声明和约束

运行依赖放在 `[project.dependencies]`。开发工具、测试工具和文档工具可以使用项目约定的 optional dependency group 或单独的 requirements 文件。不要把一台机器上 `pip freeze` 的全部内容直接当作库的运行依赖。

版本约束应表达兼容范围：

```text
requests>=2.31,<3
```

精确锁定适合应用部署和可复现构建，宽范围约束适合库分发。库和应用的策略不同，不能使用同一份锁文件替代所有场景。

## 4. editable install 与普通安装

```bash
python -m pip install -e .
python -m pip uninstall demo-package
python -m pip install .
```

editable install 方便源码修改后立即生效，但它不一定模拟 wheel 中的文件列表、包数据和构建步骤。发布前必须从构建产物安装一次，不能只测试 editable install。

## 5. wheel、sdist 和构建前端

### 5.1 构建发行物

```bash
python -m build
```

常见输出：

```text
dist/
├── demo_package-0.1.0-py3-none-any.whl
└── demo_package-0.1.0.tar.gz
```

wheel 是面向安装的二进制/纯 Python 发行物，sdist 是源码发行物。含 C 扩展的 wheel 还会带平台、Python ABI 和架构标签。没有匹配 wheel 时，安装器可能回退到源码构建。

### 5.2 构建隔离

PEP 517 前端会根据 `[build-system]` 创建隔离环境，再调用后端构建 wheel 或 sdist。构建依赖和运行依赖是两组不同概念：编译扩展所需的 setuptools、Cython 或编译器不应隐式混进运行依赖。

### 5.3 检查 wheel

```bash
python -m pip install dist/demo_package-0.1.0-py3-none-any.whl
python -m pip show demo-package
unzip -l dist/demo_package-0.1.0-py3-none-any.whl
```

检查包名、版本、元数据、入口脚本、包数据和依赖记录。wheel 文件名和内部 `METADATA` 不一致时，发布流程应立即失败。

## 6. 锁文件、约束和可复现安装

### 6.1 三类版本信息

| 类型 | 作用 |
|---|---|
| `pyproject.toml` 直接依赖 | 声明项目对外的兼容范围 |
| lock 文件 | 记录一次可复现解析的完整版本和哈希 |
| constraints 文件 | 约束依赖版本，不声明项目依赖关系 |

应用部署通常需要锁定完整依赖。库发布通常声明兼容范围，并用 CI 矩阵测试多个版本组合。约束文件适合组织统一的安全修复或平台兼容版本。

### 6.2 不要忽略 Python 和平台标签

同一个包的可用发行物可能因 Python 版本、ABI、操作系统和架构不同而变化。锁定时应记录 Python 版本和平台，不能只保留包名与版本号。

## 7. 私有索引和发布安全

```bash
python -m pip install \
  --index-url https://packages.example/simple \
  --extra-index-url https://pypi.org/simple \
  demo-package
```

私有索引、凭据和 token 不应写入仓库文件或日志。依赖混淆、同名包劫持、未验证 wheel 和任意构建脚本都是供应链风险。CI 应使用最小权限凭据、可信索引、哈希校验和发布前扫描。

## 8. 版本、平台和工具差异

| 主题 | 版本/工具 | 边界 |
|---|---|---|
| `venv` | Python 3.3+ | 依赖底层解释器和系统环境 |
| `pyproject.toml` | PEP 518/621 | 元数据和构建后端配置 |
| pip build isolation | pip/PEP 517 | 后端版本影响构建结果 |
| uv | 本文验证 0.9.17 | 版本和命令行为应固定 |
| pip | 本文验证 25.0.1 | 使用 `python -m pip` 绑定解释器 |
| wheel | 本文环境 0.44.0 | 平台标签和 ABI 影响安装 |
| C 扩展 wheel | 依赖 Python/ABI/OS/架构 | 不能只按包版本判断兼容 |

本文未验证 Poetry、PDM、conda、Windows 和 Linux 构建。它们的环境解析、锁文件和二进制兼容策略需要单独测试。

## 9. 可运行的最小项目实验

```bash
mkdir -p /tmp/python-package-demo/src/demo_package
cat > /tmp/python-package-demo/pyproject.toml <<'TOML'
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "demo-package"
version = "0.1.0"
requires-python = ">=3.11"

[tool.setuptools.packages.find]
where = ["src"]
TOML
cat > /tmp/python-package-demo/src/demo_package/__init__.py <<'PY'
VALUE = 42
PY
python3 -m venv /tmp/python-package-demo/.venv
/tmp/python-package-demo/.venv/bin/python -m pip install -e /tmp/python-package-demo
/tmp/python-package-demo/.venv/bin/python -c "import demo_package; print(demo_package.VALUE)"
```

本机验证重点是虚拟环境、editable install 和导入路径。完整 wheel 构建还依赖当前环境是否安装构建前端和后端。

## 10. 工程选型与 FAQ

### 10.1 `pip freeze` 能代替 lock 文件吗？

只能记录当前环境结果，缺少依赖来源、平台标签和解析意图。应用可以把它作为诊断材料，正式交付应使用项目约定的 lock/constraints 方案。

### 10.2 库要不要锁死所有依赖？

通常不把所有传递依赖锁死在库的发布元数据中，而是声明兼容范围并通过 CI 测试。应用部署可以锁死完整解析结果。

### 10.3 为什么本地能 import，wheel 安装后失败？

常见原因是 editable install 掩盖了包文件缺失、包数据未声明、相对路径依赖、构建后端差异或 C 扩展标签不匹配。应从 wheel 安装环境重新验证。

### 10.4 虚拟环境需要提交到 Git 吗？

不需要。提交创建环境所需的元数据、锁文件和工具版本，环境目录应加入 `.gitignore`。

## 11. 总结与参考

- 虚拟环境隔离解释器的 site-packages，不能替代平台和 ABI 兼容测试。
- `pyproject.toml` 同时承担项目元数据和构建入口配置，但运行依赖、构建依赖和开发依赖仍要分层。
- editable install 适合开发，wheel/sdist 安装才是发布验证边界。
- 锁文件适合应用可复现部署，库应使用兼容范围和测试矩阵。
- 包管理流程必须把私有索引、凭据、构建脚本和二进制供应链纳入安全边界。

参考：

- [Python Packaging User Guide](https://packaging.python.org/)
- [pyproject.toml specification](https://packaging.python.org/en/latest/specifications/pyproject-toml/)
- [venv](https://docs.python.org/3/library/venv.html)
- [pip](https://pip.pypa.io/)
- [uv](https://docs.astral.sh/uv/)
