---
title: AOM AV1 编译、跨平台、测试、调试与版本演进
date: 2026-12-28 05:00:00
tags:
  - AOM AV1
  - CMake
  - 测试
  - 调试
  - 版本演进
categories:
  - AOM-AV1
comments: true
---
本文梳理 libaom CMake 构建、ABI、CPU targets、单元测试、aomenc、码流工具和 release 记录。

## 1. 构建

记录 libaom release/commit、CMake、编译器、SIMD targets、high bit depth、shared/static 和 sanitizer。

## 2. 测试

覆盖 API lifecycle、encode/decode roundtrip、OBU parser、keyframe、high bit depth、错误恢复和性能基准。

## 3. 版本演进

工作草案、实验 API、control ID 和 ABI 变化要与 release 分开记录。当前文章基于 `libaom-3.15.1` 发布源码包，本地导入提交 `05614d87288d534e54d0f1fc918d3d6e094d6411`。
