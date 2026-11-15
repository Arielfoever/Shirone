---
title: "代码选项组"
published: 2026-10-03
description: "用 tabs 容器把多语言实现、多包管理器命令并排切换展示，支持默认激活项与全局同步联动。"
tags: ["Markdown", "选项卡", "代码块"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 116
draft: false
---

代码选项组（Tabs / Code Group）用于在同一卡片中并排切换展示多种编程语言、包管理器命令或不同环境的操作指南。

## 语法格式

使用 `::: tabs` 容器与 `@tab` 分割子选项卡：

````markdown
::: tabs#markdown-tabs-demo

@tab pnpm#pnpm

```bash
pnpm install
pnpm dev
```

@tab npm#npm

```bash
npm install
npm run dev
```

@tab Bun#bun

```bash
bun install
bun dev
```

:::
````

**渲染效果**：

::: tabs#markdown-tabs-demo

@tab pnpm#pnpm

```bash
pnpm install
pnpm dev
```

@tab npm#npm

```bash
npm install
npm run dev
```

@tab Bun#bun

```bash
bun install
bun dev
```

:::

`@tab 标签文字#同步标识` 是完整写法：井号前是显示文案，井号后是全站同步用的标识。

## 标签内容不限于代码

每个 `@tab` 内部都是完整的 Markdown 上下文，表格、列表、提示容器都可以放入：

````markdown
::: tabs#deploy-target

@tab Vercel#vercel

在 Vercel 中导入内容仓库，构建命令填写 `pnpm build`。

| 配置项 | 值 |
| --- | --- |
| 输出目录 | `dist` |
| Node 版本 | 22 |

@tab Cloudflare Pages#cloudflare

在 Cloudflare Pages 中连接同一仓库。

| 配置项 | 值 |
| --- | --- |
| 构建命令 | `pnpm build` |
| 输出目录 | `dist` |

:::
````

**渲染效果**：

::: tabs#deploy-target

@tab Vercel#vercel

在 Vercel 中导入内容仓库，构建命令填写 `pnpm build`。

| 配置项 | 值 |
| --- | --- |
| 输出目录 | `dist` |
| Node 版本 | 22 |

@tab Cloudflare Pages#cloudflare

在 Cloudflare Pages 中连接同一仓库。

| 配置项 | 值 |
| --- | --- |
| 构建命令 | `pnpm build` |
| 输出目录 | `dist` |

:::

## 指定默认激活项

使用 `@tab:active` 显式标记初次加载时选中的选项卡：

````markdown
::: tabs#runtime-choice

@tab Node.js#node

Node.js 运行时。

@tab:active Bun#bun

Bun 运行时（默认选中）。

:::
````

**渲染效果**：

::: tabs#runtime-choice

@tab Node.js#node

Node.js 运行时。

@tab:active Bun#bun

Bun 运行时（默认选中）。

:::

## 核心特性

- **默认激活**：使用 `@tab:active` 显式标记初次加载默认选中的选项卡。
- **全局同步**：全站相同 `#id` 的选项卡（如 `#pnpm`）点击切换时会自动保持联动同步。
- **键盘导航**：完全支持左右方向键切换焦点。

::: tip 全局同步的用法
同一篇文章里放两组 `#package-managers` 选项卡，读者只要在其中一组里选择了 `pnpm`，另一组也会同步切到 `pnpm`。这在「安装依赖」与「执行构建」分成两个代码块时尤其顺手。
:::

| 需求 | 推荐写法 |
| --- | --- |
| 切换命令或代码 | `::: tabs` + `@tab` |
| 折叠而不切换 | [代码折叠](/posts/codeblock-collapse/) `collapse={4-8}` |
| 强调差异 | [差异标记](/posts/codeblock-diff/) `ins` / `del` |
