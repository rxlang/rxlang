<div align="center">

<img src="assets/logo.png" alt="rxlang logo" width="180" />

# rxlang

**一门 Python 风格、可编译、带 JIT 的脚本语言，及其周边生态。**

[![build](https://github.com/rxlang/x-lang/actions/workflows/build.yml/badge.svg)](https://github.com/rxlang/x-lang/actions/workflows/build.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/rxlang/x-lang/blob/master/LICENSE)
[![platform](https://img.shields.io/badge/platform-linux%20%7C%20aarch64%20%7C%20armv7%20%7C%20i686%20%7C%20bionic-lightgrey.svg)](https://github.com/rxlang/x-lang/releases/tag/latest)
[![release](https://img.shields.io/badge/release-latest-orange.svg)](https://github.com/rxlang/x-lang/releases/tag/latest)

[**官网**](https://rxlang.github.io) · [文档](https://rxlang.github.io/docs/) · [常见问题](https://rxlang.github.io/fqa/) · [核心仓库](https://github.com/rxlang/x-lang) · [v1.0.0](https://github.com/rxlang/x-lang/releases/tag/v1.0.0) · [Gitee 镜像](https://gitee.com/gitrtcn/x-lang)

</div>

---

## 关于

**rxlang** 是 [x-lang](https://github.com/rxlang/x-lang) 语言的官方组织。x-lang 是一门 Python 风格、图灵完备的动态脚本语言；`xen` 是它的统一实现与命令行工具——一个用 **C++17** 写成、单文件可执行的编译器 + 虚拟机 + JIT 运行时。

| | |
| --- | --- |
| **语言风格** | Python 风格缩进语法，类型注解、泛型、`interface` / `enum` / `class` |
| **执行引擎** | 栈式 VM + 基于 SLJIT 的热点函数 JIT（x86-64 / x86-32 / arm64 / arm32） |
| **标准库** | 30 个内置模块，含内嵌 SQLite 的 `sql` 与类 Windows 注册表 `registry` |
| **工程化** | 包管理（`init` / `pack` / `install` / `build`）、`.xe` 包、单文件可执行 |
| **依赖** | 仅 header-only 单文件库，产物为单个二进制，无需运行时环境 |

## 核心项目

| 仓库 | 说明 |
| --- | --- |
| **[rxlang/x-lang](https://github.com/rxlang/x-lang)** | 语言实现：编译器、VM、JIT、标准库、CLI 与文档（本组织主项目） |
| **[rxlang/x-lang-syntax](https://github.com/rxlang/x-lang-syntax)** | 语法高亮：TextMate（VS Code / Sublime）+ MT 管理器（Android） |
| **[官网](https://rxlang.github.io)** | 项目主页：特性、快速开始、六平台下载与生态入口 |
| **[Gitee 镜像](https://gitee.com/gitrtcn/x-lang)** | 国内代码镜像与 release 附件，安装 / 自更新自动优先走此源 |

## 快速开始

```bash
# 一键安装（多源自动回退 + SHA256 校验）
curl -fsSL https://raw.githubusercontent.com/rxlang/x-lang/master/x.install.sh | sh

# 国内镜像（无需代理）
curl -fsSL https://gitee.com/gitrtcn/x-lang/raw/master/x.install.sh | sh
```

```python
# hello.x
def fib(n):
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(10))   # 55
```

```bash
xen run hello.x              # 解释执行（含 JIT）
xen build hello.x -o hello   # 打包为独立可执行
./hello                      # 直接运行，无需 xen
```

## 特性一览

- **语法**：缩进块、`match/case` 模式匹配、推导式、生成器表达式、`lambda`、闭包、装饰器、上下文管理、`del`。
- **异常**：`try/except/else/finally`、内建异常层次、可捕获回溯——帧间传播走状态位，热路径与 CPython 同量级。
- **类型**：类型注解与泛型、联合 / 可选类型、`as` / `satisfies` / `instanceof` / `typeof`、运算符重载。
- **并发**：`async/await`、`go` goroutine、`chan`、`select`、`defer`、`Lock()`。
- **工具链**：`xen run/ast/build/init/pack/install/update/cmd`，支持 C/C++ 动态扩展与 `.xe` 包。

完整清单见 [特性总览](https://github.com/rxlang/x-lang/blob/master/docs/FEATURES.md)。

## 文档

- [在线文档](https://rxlang.github.io/docs/) — 官网文档浏览器：目录树 + 搜索 + 代码高亮，27 篇文档
- [常见问题](https://rxlang.github.io/fqa/) — 安装 / 语言 / 包机制 / 性能 / 贡献等 18 条问答
- [语言参考](https://rxlang.github.io/docs/#api/LANGUAGE) · [标准库](https://rxlang.github.io/docs/#api/STDLIB) · [CLI](https://rxlang.github.io/docs/#api/CLI)
- [架构](https://rxlang.github.io/docs/#ARCHITECTURE) · [性能记录](https://rxlang.github.io/docs/#PERF)
- 文档源文件见 [x-lang/docs](https://github.com/rxlang/x-lang/tree/master/docs)

## 参与贡献

欢迎 issue、PR 与讨论。开发流程、构建测试与代码规范见 [贡献指南](https://github.com/rxlang/x-lang/blob/master/docs/CONTRIBUTING.md)。

## 许可证

本项目采用 [MIT License](https://github.com/rxlang/x-lang/blob/master/LICENSE)。
