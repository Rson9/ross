# ross

> C++ 算法题练习与题解记录。

[![C++](https://img.shields.io/badge/C++-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![g++](https://img.shields.io/badge/Compiler-g++-00599C?style=flat-square)](https://gcc.gnu.org/)
[![Algorithms](https://img.shields.io/badge/Topic-Algorithms-FF6F00?style=flat-square)](https://github.com/Rson9/ross)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/ross?style=flat-square&logo=github)](https://github.com/Rson9/ross/commits/master)
[![Stars](https://img.shields.io/github/stars/Rson9/ross?style=flat-square&logo=github)](https://github.com/Rson9/ross/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/ross?style=flat-square&logo=github)](https://github.com/Rson9/ross/forks)

**简体中文** | [English](README.md)

## 概述

仓库用于存放零散的算法题代码和题解分析，每个 `.cpp` 文件是一道独立题目的可提交实现，部分题目附带 Markdown 题解。

## 内容

| 文件 | 说明 |
| --- | --- |
| `L.cpp` | 棋盘移动与胜负判断 |
| `疯狂星期四.cpp` | 判断字符串是否同时包含多个关键词（忽略大小写） |
| `最大差值.cpp` | 根据数字出现次数构造数字并计算最大差值 |
| `Markdown/疯狂星期四.md` | 「疯狂星期四」题目描述、题解与思路分析 |

## 技术栈

- C++（GNU 扩展，使用 `<bits/stdc++.h>`）
- g++

## 环境要求

- 支持 C++17 的 g++ 编译器

## 快速开始

编译并运行任意题目：

```bash
g++ -std=gnu++17 -O2 疯狂星期四.cpp -o 疯狂星期四
./疯狂星期四
```

程序从标准输入读取测试数据，按题目要求输出结果。

## 项目结构

```text
L.cpp                  棋盘类题目实现
疯狂星期四.cpp          关键词匹配题目实现
最大差值.cpp            数字构造题目实现
Markdown/              题目描述与题解
.cph/                  Competitive Companion 本地配置
.vscode/               VS Code 编译调试配置
```

## 说明

> [!NOTE]
> 本项目为算法练习合集，代码以竞赛提交风格编写，未包含统一输入样例和自动化测试。

## 许可证

本项目基于 [MIT License](LICENSE) 开源。
