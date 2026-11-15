---
title: "附录 B：Firefox 使用技巧"
published: 2025-05-06
updated: 2026-10-25
description: "打开 Firefox 开发者工具查看应用层数据，以及在 HTTP 缓存实验中必不可少的清除缓存与禁用缓存操作。"
tags: ["计算机网络", "Firefox", "工具"]
category: 教程
series: "computer-network-labs"
seriesOrder: 91
draft: false
---

实验一推荐使用 Firefox：它的开发者工具提供了完整的中文界面，可以直观地查看应用层数据，并与 Wireshark 抓到的内容对照。

## 打开开发者工具

按 `F12`，或点击右上角的三条横线，选择 `更多工具 › Web 开发者工具`。

## 清除缓存

点击地址栏左侧的锁形图标，选择 `清除 Cookie 和网站数据`，确认移除即可。

## 禁用缓存

在开发者工具中选择 `网络` 标签，勾选右上角的 `禁用缓存` 复选框。

下一篇：[附录 C：抓取 HTTPS 包](/posts/computer-network-appendix-c-https/)。
