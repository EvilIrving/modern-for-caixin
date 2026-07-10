# Modern for Caixin · 财新阅读增强

**把财新读成一份安静的现代报刊：页面更清爽，长文更专注。**

[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-lightgrey.svg)](./LICENSE)
[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/develop/migrate)

---

![Modern for Caixin 重排后的财新首页](https://evilirving.github.io/chrome-modern-for-caixin-dist/assets/hero-home.png)

## 这是什么

Modern for Caixin 是一个浏览器扩展，面向每天在桌面端阅读财新（`*.caixin.com`）的读者。它收起门户噪音，保留新闻的层级和重点，把财新读成一份安静的现代报刊。

它不是通用阅读模式。首页和频道按头条、要闻、专栏等结构重排，文章页用窄阅读列和衬线正文重渲染，周刊保留封面与目录的杂志语境。原站仍在底下存活，登录、订阅、评论都可通过「查看原文」回到财新原页面完成。

| 平台 | 状态 |
|---|---|
| Chrome | ✅ |
| Edge | ✅ |
| Firefox | ✅ |
| Safari | 🚧 免费版计划中 |

## 功能

**首页 & 频道**：按重要度分区重排，头条、要闻、专栏一目了然，不再被广告和杂讯淹没。覆盖 23 个子域与栏目，同一种版面规则。

**文章阅读**：窄阅读列、宋体正文、稳定行距。正文页覆盖全站所有子域（china / economy / finance / international / opinion / weekly / en / mini / 数字说），同一套排版适配器。

**周刊 & 期刊**：《财新周刊》《比较》《中国改革》保留封面 → 目录的叙事，不是普通链接列表。

**样式隔离**：界面挂在 Shadow DOM 里，扩展样式与财新原站互不污染。中文阅读字体在本地提供，并保留系统字体回退。

## Free / Pro

核心阅读体验**永久免费**，单一确定的默认排版，零开关。

| 档 | 内容 |
|---|---|
| **Free**（永久免费） | 全站覆盖层重排、文章抽取重渲染、宋体报刊排版、去噪、镜像登录态 |
| **Pro**（¥30 一次性买断） | 字号缩放 · 字体切换（宋/楷/sans）· 暗色主题 · 阅读密度 · 文章 TOC · 导出（Markdown / 纯文本）· 阅读清单 · 历史足迹 · 高亮批注 · 键盘导航 · 频道自定义排序 |

Pro 通过离线签名授权码解锁，不需要服务器、不需要注册账号。

## 安心使用

- **你能看到什么内容，仍由你的财新账号和订阅权限决定。** 扩展只重排当前页面中已经呈现的内容，永远不解锁付费正文。
- 页面重排在浏览器本地完成。少数列表区块用匿名公开 JSON 补全，不携带 cookie，不取正文。
- 设置、阅读清单、历史足迹、高亮和 Pro 状态只保存在浏览器本地，不上传。

## 安装

### 商店版

目前提供 GitHub Releases 手动安装包；商店版发布后会在这里列出对应链接。

### 手动安装（GitHub Releases）

1. 在 [Releases](https://github.com/EvilIrving/chrome-modern-for-caixin-dist/releases) 下载对应平台的 zip。
2. 解压到本地目录（不要删除这个目录）。
3. 浏览器打开扩展管理页：
   - Chrome / Edge：`chrome://extensions` 或 `edge://extensions`
   - Firefox：`about:debugging#/runtime/this-firefox`
4. 开启「开发者模式」，点击「加载已解压的扩展程序」，选择解压目录。

## 链接

- [下载页（安装包 + 详细介绍）](https://evilirving.github.io/chrome-modern-for-caixin-dist/)
- [GitHub Releases](https://github.com/EvilIrving/chrome-modern-for-caixin-dist/releases)
- [隐私政策](https://evilirving.github.io/chrome-modern-for-caixin-dist/privacy.html)
- [问题反馈](https://github.com/EvilIrving/chrome-modern-for-caixin-dist/issues)

## 免责声明

本项目为**第三方、非官方**的个人项目，与财新传媒无关联，也未获得财新官方背书。扩展在浏览器本地重排页面；少数列表区块请求匿名公开 JSON 数据补全，不携带 cookie，不获取付费正文，不上传阅读内容。请在遵守财新网服务条款的前提下使用；版权内容归财新传媒所有。

## 许可证

专有软件（[Proprietary](./LICENSE)）· © 2026 EvilIrving · 保留所有权利
