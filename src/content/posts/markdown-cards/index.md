---
title: "卡片与字段组"
published: 2026-09-29
description: "GitHub 仓库卡片、API 字段参数卡片组与折叠卡片组，让结构化信息拥有对应的视觉结构。"
tags: ["Markdown", "卡片", "组件"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 11
draft: false
---

Shirone 提供了丰富的卡片系统，包括 GitHub 仓库卡片、API 字段参数卡片组以及折叠卡片组。

## GitHub 仓库卡片

使用 `::github` 指令自动拉取并展示 GitHub 仓库信息（含名称、简介、Star 数与主语言）：

```markdown
::github{repo="LyraVoid/Shirone"}

::github{repo="LyraVoid/Shirone-Docs"}
```

**渲染效果**：

::github{repo="LyraVoid/Shirone"}

::github{repo="LyraVoid/Shirone-Docs"}

仓库信息在构建期获取并缓存，页面本身不会在浏览器里请求 GitHub API。

## API 字段参数卡片组

在编写技术文档、API 说明或配置项手册时，使用 `field-group` 与 `field` 容器生成结构化的参数卡片：

```markdown
:::: field-group

::: field title
@type string
@required

网站正式标题，显示在顶栏和浏览器标签页。
:::

::: field subtitle
@type string
@optional

网站副标题，用于元数据与首页辅助展示。
:::

::: field themeColor
@type number
@optional
@default 315

主题色相值，决定全站的动态配色基准。
:::

::::
```

**渲染效果**：

:::: field-group

::: field title
@type string
@required

网站正式标题，显示在顶栏和浏览器标签页。
:::

::: field subtitle
@type string
@optional

网站副标题，用于元数据与首页辅助展示。
:::

::: field themeColor
@type number
@optional
@default 315

主题色相值，决定全站的动态配色基准。
:::

::::

字段名写在 `::: field` 之后，首段以 `@` 开头的行用于声明类型与约束：

| 标记 | 含义 |
| --- | --- |
| `@type <类型>` | 参数数据类型 |
| `@required` | 必填项 |
| `@optional` | 可选项 |
| `@default <值>` | 默认值 |

## 折叠面板卡片

```markdown
::: collapse accordion
- :+ 默认展开的项目

  这里是第一个卡片的内容正文。

- 默认折叠的项目

  这里是第二个卡片的内容正文。
:::
```

**渲染效果**：

::: collapse accordion
- :+ 默认展开的项目

  这里是第一个卡片的内容正文。

- 默认折叠的项目

  这里是第二个卡片的内容正文。
:::

`:+` 前缀标记该项默认展开，未标注的项默认折叠。

::: tip 自包含的单卡
不写 `accordion` 时，`collapse` 容器渲染为独立的折叠卡片：
:::

```markdown
::: collapse
- 独立的折叠标题

  折叠正文内容。
:::
```

**渲染效果**：

::: collapse
- 独立的折叠标题

  折叠正文内容。
:::

## 选型对照

| 信息形态 | 推荐组件 |
| --- | --- |
| 一个开源仓库的概览 | `::github` 卡片 |
| 一组配置项的逐条说明 | `field-group` |
| 需要读者主动展开的长内容 | `collapse` |
