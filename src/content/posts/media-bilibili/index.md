---
title: "Bilibili 视频"
published: 2026-10-12
description: "零额外负担的 B 站视频嵌入指令，Facade 占位搭配视口临近预加载，首屏不产生第三方请求。"
tags: ["Markdown", "资源嵌入", "Bilibili"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 24
draft: false
---

Shirone 提供了零额外负担的 Bilibili 视频嵌入指令，支持 Facade 占位模式与视口临近预加载机制。

## 语法格式

使用 `::bilibili` 行级指令并配置参数：

```markdown
::bilibili{bvid="BV1fK4y1s7Qf" title="演示视频" p=1 preload="auto"}
```

**渲染效果**：

::bilibili{bvid="BV1fK4y1s7Qf" title="演示视频" p=1 preload="auto"}

点击封面才会真正加载 B 站播放器，在此之前页面上只存在一张海报图与播放按钮。

## 属性参数列表

| 属性名 | 类型 | 是否必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `bvid` | `string` | 必填 | 无 | Bilibili 视频的 BV 号（如 `BV1fK4y1s7Qf`） |
| `title` | `string` | 必填 | 无 | 视频标题，用于可访问性描述与海报标注 |
| `p` | `number` | 可选 | `1` | 分 P 编号 |
| `preload` | `string` | 可选 | `"none"` | 预加载策略：`"none"`（默认纯占位）或 `"auto"`（视口临近预加载） |

## 预加载策略（preload）

- **`preload="none"`（默认）**：
  首屏严格保持 0 请求。只渲染封面海报与播放按钮，读者手动点击后才加载播放器。
- **`preload="auto"`（视口预加载）**：
  当视频卡片滚动进入读者视口前夕，利用交叉观察器提前初始化播放器容器与元数据，使点击播放更加即时流畅。

```markdown
::bilibili{bvid="BV1fK4y1s7Qf" title="默认占位模式"}
```

**渲染效果（默认 `none`）**：

::bilibili{bvid="BV1fK4y1s7Qf" title="默认占位模式"}

## 指定分 P

一个多 P 视频可以只嵌入其中一集：

```markdown
::bilibili{bvid="BV1fK4y1s7Qf" title="第二集" p=2}
```

## 响应式排版

外层容器统一锁定 16:9 标准比例，在桌面端与移动端均自适应缩放，绝不撑破文章排版。

::: tip 该用哪种 preload
教程类文章的读者点击播放的概率高，用 `preload="auto"` 能明显减少等待；只是「参考资料」性质的视频，保持默认 `none` 可以避免为一篇没人点击的文章付出网络成本。
:::

| 场景 | 建议 |
| --- | --- |
| 正文核心演示视频 | `preload="auto"` |
| 文末延伸观看 | 省略 `preload`（默认 `none`） |
| 多 P 系列 | 按需指定 `p` |
