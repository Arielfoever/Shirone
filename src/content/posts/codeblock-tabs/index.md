---
title: "代码选项组"
published: 2026-10-10
description: "把 pnpm、npm、yarn、bun 的命令并排放进同一张卡片，读者点一下就能切到自己惯用的工具。"
tags: ["Markdown", "代码块", "选项卡"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 20
draft: false
---

代码选项组（Tabs）用于在同一区域并排切换展示不同包管理器命令（pnpm / npm / yarn / bun）、多种编程语言实现或不同操作系统的配置步骤。

## 语法格式

使用 `::: tabs` 容器与 `@tab` 分割子标签页：

````markdown
::: tabs#codeblock-package-managers

@tab pnpm#pnpm

```bash
pnpm install
pnpm build
```

@tab npm#npm

```bash
npm install
npm run build
```

@tab Bun#bun

```bash
bun install
bun run build
```

:::
````

**渲染效果**：

::: tabs#codeblock-package-managers

@tab pnpm#pnpm

```bash
pnpm install
pnpm build
```

@tab npm#npm

```bash
npm install
npm run build
```

@tab Bun#bun

```bash
bun install
bun run build
```

:::

## 多语言实现对比

同一段逻辑用不同语言书写时，选项组比「贴三段代码 + 小标题」更省版面：

````markdown
::: tabs#fetch-json

@tab TypeScript#ts

```ts
const res = await fetch('/api/posts.json');
const posts = await res.json();
```

@tab Python#python

```python
import json, urllib.request
res = urllib.request.urlopen('/api/posts.json')
posts = json.load(res)
```

@tab Rust#rust

```rust
let res = reqwest::get("/api/posts.json").await?;
let posts: Vec<Post> = res.json().await?;
```

:::
````

**渲染效果**：

::: tabs#fetch-json

@tab TypeScript#ts

```ts
const res = await fetch('/api/posts.json');
const posts = await res.json();
```

@tab Python#python

```python
import json, urllib.request
res = urllib.request.urlopen('/api/posts.json')
posts = json.load(res)
```

@tab Rust#rust

```rust
let res = reqwest::get("/api/posts.json").await?;
let posts: Vec<Post> = res.json().await?;
```

:::

## 指定默认激活项

````markdown
::: tabs#shell-choice

@tab Bash#bash

```bash
pnpm content:sync
pnpm dev
```

@tab:active PowerShell#powershell

```powershell
$env:CONTENT_DIR = "<内容仓库的本地路径>"
pnpm content:sync
pnpm dev
```

:::
````

**渲染效果**：

::: tabs#shell-choice

@tab Bash#bash

```bash
pnpm content:sync
pnpm dev
```

@tab:active PowerShell#powershell

```powershell
$env:CONTENT_DIR = "<内容仓库的本地路径>"
pnpm content:sync
pnpm dev
```

:::

## 默认激活与跨块联动

- **指定激活项**：使用 `@tab:active` 显式设置默认选中的标签页。
- **全局同步联动**：在同一页面中，拥有相同 `#id` 的选项卡（例如全站的 `#pnpm` 与 `#npm`）在用户点击一次后会自动全局联动切换。
- **无障碍支持**：完全支持左右方向键键盘导航切换标签页。

::: tip 与 Markdown 选项卡的分工
选项组容器既可用于代码，也可用于普通文本与表格，写法与[代码选项组（Markdown 篇）](/posts/markdown-tabs/)完全一致，区别只在于内容组织方式。
:::

| 内容类型 | 推荐标识 |
| --- | --- |
| 包管理器命令 | `#pnpm` / `#npm` / `#yarn` / `#bun` |
| 语言实现 | `#ts` / `#python` / `#rust` |
| 部署平台 | `#vercel` / `#cloudflare` / `#netlify` |
| 操作系统 | `#windows` / `#macos` / `#linux` |
