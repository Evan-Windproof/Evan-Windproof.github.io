---
title: 'WabAEL——一个Linux纯文本浏览器'
description: 'WabAEL 1.0.0介绍、下载安装及使用方式'
date: 2026-12-14
updated: 2026-12-14
tags: [技术, 开源, 项目, Linux, 浏览器]
category: 项目介绍
slug: wabael
draft: false
language: zh-CN
---

## 介绍

名称：WabAEL

类型：纯文本终端浏览器

主要平台：Linux

开发语言：C（C17）

开源协议：GPL-3.0

是否使用AI开发：是，前期主要使用Codex开发，Phase 8的版本管理、文档和发行准备则由我自己在Arch Linux上操作完成，AI辅助指导。

目前版本：1.0.0

WabAEL这个名字是由Wab和AEL组成的，Wab来自Web，AEL则是我另一个浏览器项目[Aelthoren](https://github.com/Evan-Windproof/Aelthoren)的前三个字母。不过这两个项目是独立的，WabAEL并不使用Gecko或者Chromium内核。

**WabAEL — The Web, in its purest form.**

## 为什么做这个项目？

我现在主要使用Arch Linux，也越来越喜欢直接在终端里完成一些事情。我想如果只是阅读技术文档、查看网页上的文字或者下载文件，是否有必要每次都打开一个图形浏览器？

于是就有了WabAEL。当然纯文本浏览器并不是什么新鲜东西，Lynx和w3m早就存在了。这个项目更多的是我自己的一次尝试，并不是要取代它们。

## 下载安装

[GitHub Release](https://github.com/Evan-Windproof/WabAEL/releases/tag/v1.0.0)中提供了源码压缩包、Arch Linux x86_64预编译程序及SHA-256校验文件。

如果使用其他Linux发行版，我建议先从源码编译。不同发行版的动态链接库版本不一定相同，Arch上编译的程序并不一定能在Ubuntu上直接运行。

### 安装依赖

Arch Linux：

```bash
sudo pacman -S --needed base-devel git pkgconf curl libxml2 ncurses ca-certificates
```

Debian / Ubuntu：

```bash
sudo apt install build-essential git pkg-config libcurl4-openssl-dev libxml2-dev libncurses-dev ca-certificates
```

目前Arch Linux已经经过我的实机测试，Debian 13也有此前的CI测试记录。Ubuntu及其他发行版的进一步兼容性测试还在进行中。

### 编译及安装

```bash
git clone --branch v1.0.0 https://github.com/Evan-Windproof/WabAEL.git
cd WabAEL
make && sudo make install
```

如果不想安装到系统中，编译后直接执行 `./build/wabael` 就可以了。

也可以仅安装到当前用户目录：

```bash
make PREFIX="$HOME/.local" install
```

这种方式需要确保 `~/.local/bin` 已加入PATH。

AUR发布暂时搁置，因为AUR目前暂停了新账户注册。

## 使用方式

安装完成后，在终端输入：

```bash
wabael
```

也可以在启动时直接指定网址或者搜索内容：

```bash
wabael https://example.com
wabael --search "Arch Linux"
```

默认搜索引擎是DuckDuckGo Lite，并不是WabAEL自己开发的搜索引擎。

### 浏览网页

按Ctrl+L进入地址栏，Ctrl+U清空原来的内容，输入网址或者搜索词后按Enter即可。网页中的链接带有数字编号，除了使用Tab选中链接之外，也可以直接输入编号再按Enter。

常用快捷键：

| 快捷键 | 功能 |
| --- | --- |
| Ctrl+L | 地址栏 |
| Tab / Shift+Tab | 选择链接或表单控件 |
| Enter | 打开链接或操作控件 |
| j / k | 向下 / 向上滚动 |
| [ / ] | 后退 / 前进 |
| r | 刷新 |
| t / x | 新建 / 关闭标签页 |
| } / { | 下一个 / 上一个标签页 |
| / | 网页内搜索 |
| n / N | 下一个 / 上一个匹配项 |
| Ctrl+D | 添加书签 |
| B | 书签 |
| Y | 历史记录 |
| S | 设置 |
| W | 下载选中的链接 |
| M | 下载管理 |
| i | 网页响应信息 |
| q | 退出 |

注意快捷键是区分大小写的。

### 网页交互及下载

WabAEL并不是只能阅读文字，也支持原生HTML表单。使用Tab选中输入框后按Enter编辑，使用Space选择复选框或单选框，最后选中提交按钮并确认。

我曾用[httpbin的表单测试页面](https://httpbin.org/forms/post)测试输入及控件渲染，也实际下载了一个约155 MiB的Linux内核源码压缩包。下载时可以按M查看下载进度及保存路径。

不过依赖JavaScript的按钮以及部分HTML控件并不支持，目前表单排版也还有一些小问题。

### 其他使用方式

如果只是想在终端输出一个网页的文字，可以使用：

```bash
wabael --dump https://example.com
wabael --dump https://example.com | less
```

隐私模式及禁用Cookie：

```bash
wabael --private --no-cookies
```

隐私模式会减少本地浏览数据的保存，但不代表匿名上网，下载的文件仍然会保留。

如果想了解更详细的参数，可以直接查看Linux手册：

```bash
wabael --help
man wabael
```

卸载时，在原来的源码目录执行 `sudo make uninstall`。用户级安装则执行 `make PREFIX="$HOME/.local" uninstall`，个人配置及浏览数据不会被删除。

## 性能

Phase 7在Debian 13.7 x86-64测试环境中的部分数据：

| 项目 | 结果 |
| --- | --- |
| 可执行文件大小 | 203496 bytes（约199 KiB） |
| 主页RSS | 7288 KiB |
| 单页面RSS | 8028 KiB |
| 16个标签页RSS | 8192 KiB |
| 启动至主页（中位数） | 13.603 ms |

这并不是所有网页的固定内存占用，也不包括所有运行依赖的安装体积。数据来自0.7.0-dev，并非重新测量的1.0.0。[完整测试记录](https://github.com/Evan-Windproof/WabAEL/blob/v1.0.0/docs/BENCHMARKS.md)。

## 杂谈

WabAEL并不支持JavaScript，也没有完整的CSS渲染，更不可能完整兼容目前所有的网站。独立第三方安全审计和覆盖率引导式模糊测试尚未完成，因此暂时不建议用它进行敏感账户操作。

这个项目在我这里更多的也只是一个兴趣项目。即使最后只有我自己使用，我觉得也足够了。1.0.0之后会转入低频维护，不再按Phase不断增加功能。

## 链接

GitHub：<https://github.com/Evan-Windproof/WabAEL>

下载：<https://github.com/Evan-Windproof/WabAEL/releases/tag/v1.0.0>
