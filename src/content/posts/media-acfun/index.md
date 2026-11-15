---
title: "AcFun 视频"
published: 2026-10-14
description: "用 ::acfun 指令嵌入 AcFun 稿件，16:9 响应式容器，支持视口临近预加载。"
tags: ["Markdown", "资源嵌入", "AcFun"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 127
draft: false
---

Shirone 支持嵌入 AcFun 弹幕视频网的视频内容，支持预加载与响应式排版。

## 语法格式

使用 `::acfun` 指令并配置参数：

```markdown
::acfun{acid="ac48649632" title="AcFun 视频内容" preload="auto"}
```

**渲染效果**：

::acfun{acid="ac48649632" title="AcFun 视频内容" preload="auto"}

## 属性参数列表

| 属性名 | 类型 | 是否必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `acid` | `string` | 必填 | 无 | AcFun 视频稿件的 AC 号 |
| `title` | `string` | 必填 | 无 | 视频标题说明 |
| `preload` | `string` | 可选 | `"none"` | 预加载策略：`"none"`（默认）或 `"auto"`（视口临近预加载） |

AC 号取自稿件链接 `https://www.acfun.cn/v/ac48649632`，写法上需要保留 `ac` 前缀。

## 默认占位模式

```markdown
::acfun{acid="ac48649632" title="默认占位模式"}
```

**渲染效果**：

::acfun{acid="ac48649632" title="默认占位模式"}

## 渲染特性

- 采用 16:9 响应式比例，自适应缩放。
- 支持通过 `preload="auto"` 在读者视口滚动临近时提前初始化播放器。

## 三个视频平台指令对照

| 平台 | 指令 | 必填参数 | 参数形态 |
| --- | --- | --- | --- |
| Bilibili | `::bilibili` | `bvid` | `BV` 开头的 BV 号 |
| YouTube | `::youtube` | `id` | 11 位视频 ID |
| AcFun | `::acfun` | `acid` | `ac` 开头的 AC 号 |

::: tip 统一写法
三条指令的参数名不同，但都遵循「一个必填标识 + 一个标题 + 可选 preload」的结构。写文章时把平台标识和 `title` 一起写完，剩下的交给默认值即可。
:::
