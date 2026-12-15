# ross

> A collection of C++ algorithm practice code and solution notes.

[![C++](https://img.shields.io/badge/C++-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![g++](https://img.shields.io/badge/Compiler-g++-00599C?style=flat-square)](https://gcc.gnu.org/)
[![Algorithms](https://img.shields.io/badge/Topic-Algorithms-FF6F00?style=flat-square)](https://github.com/Rson9/ross)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/Rson9/ross?style=flat-square&logo=github)](https://github.com/Rson9/ross/commits/master)
[![Stars](https://img.shields.io/github/stars/Rson9/ross?style=flat-square&logo=github)](https://github.com/Rson9/ross/stargazers)
[![Forks](https://img.shields.io/github/forks/Rson9/ross?style=flat-square&logo=github)](https://github.com/Rson9/ross/forks)

**English** | [简体中文](README.zh_CN.md)

## Overview

This repository stores standalone algorithm solutions and occasional write-ups. Each `.cpp` file is a submittable solution for one problem, and some problems include a Markdown explanation.

## Contents

| File | Description |
| --- | --- |
| `L.cpp` | Grid movement and winner determination |
| `疯狂星期四.cpp` | Check whether a string contains several keywords case-insensitively |
| `最大差值.cpp` | Construct numbers from digit counts and compute the maximum difference |
| `Markdown/疯狂星期四.md` | Problem statement, solution and analysis for "Crazy Thursday" |

## Tech Stack

- C++ (GNU extensions, uses `<bits/stdc++.h>`)
- g++

## Requirements

- A g++ compiler supporting C++17

## Quick Start

Compile and run any solution:

```bash
g++ -std=gnu++17 -O2 疯狂星期四.cpp -o 疯狂星期四
./疯狂星期四
```

The program reads test input from standard input and writes results to standard output.

## Project Structure

```text
L.cpp                  Grid problem solution
疯狂星期四.cpp          Keyword matching solution
最大差值.cpp            Digit construction problem solution
Markdown/              Problem statements and explanations
.cph/                  Competitive Companion local config
.vscode/               VS Code build/debug config
```

## Notes

> [!NOTE]
> This is an algorithm practice collection written in competitive-programming style, without bundled samples or automated tests.

## License

Licensed under the [MIT License](LICENSE).
