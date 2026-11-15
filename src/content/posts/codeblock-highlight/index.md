---
title: "语法高亮与行号"
published: 2026-10-06
description: "基于 Expressive Code 的服务端语法高亮，支持按需显示行号，明暗配色自动适配主题。"
tags: ["Markdown", "代码块", "Expressive Code"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 17
draft: false
---

Shirone 深度集成了 Expressive Code 引擎，提供基于 Shiki 的专业级静态语法着色与行号管理。

## 基础语法高亮

在代码块三个反引号后指定编程语言标识符：

````markdown
```typescript
interface UserProfile {
  name: string;
  avatar: string;
  themeColor: number;
}
```
````

**渲染效果**：

```typescript
interface UserProfile {
  name: string;
  avatar: string;
  themeColor: number;
}
```

语言标识符决定着色规则，常见取值包括 `ts`、`js`、`astro`、`svelte`、`bash`、`yaml`、`json`、`markdown`、`diff`。不写标识符时按纯文本渲染。

## 显示行号（showLineNumbers）

通过在元数据中添加 `showLineNumbers` 属性强制开启行号显示：

````markdown
```rust showLineNumbers
fn main() {
    println!("Hello, Shirone!");
}
```
````

**渲染效果**：

```rust showLineNumbers
fn main() {
    println!("Hello, Shirone!");
}
```

行号标记在服务端生成，复制代码时不会把行号带进剪贴板。

## 与其它元数据组合

代码围栏首行的元数据可以叠加书写，顺序不影响结果：

````markdown
```typescript title="src/config.ts" showLineNumbers {2,5} collapse={7-9}
export const config = {
  themeColor: 315,
  analytics: false,
  comments: true,
  trailingSlash: 'always',

  // 以下是自动生成的默认区块
  base: '/',
  output: 'static',
  prefetch: true,
};
```
````

**渲染效果**：

```typescript title="src/config.ts" showLineNumbers {2,5} collapse={7-9}
export const config = {
  themeColor: 315,
  analytics: false,
  comments: true,
  trailingSlash: 'always',

  // 以下是自动生成的默认区块
  base: '/',
  output: 'static',
  prefetch: true,
};
```

| 元数据 | 作用 | 详见 |
| --- | --- | --- |
| `title="..."` | 代码块顶栏文件名 | [标题与文件名](/posts/codeblock-titles/) |
| `showLineNumbers` | 显示行号 | 本文 |
| `{2,5}` | 高亮指定行 | [高亮与差异标记](/posts/codeblock-diff/) |
| `collapse={7-9}` | 折叠行范围 | [代码折叠与复制](/posts/codeblock-collapse/) |

## 特性与优势

- **零客户端运行时**：所有语法高亮与行号标记在服务端完成静态预渲染，不会发生客户端样式闪烁。
- **自适应明暗配色**：代码块根据当前站点的 M3E 配色调色板与暗色模式自动调整语法前景色与背景对比度。

::: tip 语言标识符写错会怎样
未知的语言标识符不会导致构建失败，只是退化为无着色的纯文本。若发现代码块颜色异常，先检查标识符拼写。
:::
