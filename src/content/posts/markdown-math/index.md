---
title: "数学公式"
published: 2026-09-21
description: "基于 KaTeX 的行内公式与块级公式，构建期渲染为静态 HTML 与 MathML，配色自动跟随主题。"
tags: ["Markdown", "KaTeX", "数学"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 4
draft: false
---

Shirone 集成了 KaTeX 数学排版引擎，支持行内公式与独立块级公式的高性能服务端静态渲染。

## 行内公式

使用单个美元符号 `$` 包裹 TeX 公式：

```markdown
质能守恒方程为 $E = mc^2$。

欧拉恒等式为 $e^{i\pi} + 1 = 0$。
```

**渲染效果**：

质能守恒方程为 $E = mc^2$。

欧拉恒等式为 $e^{i\pi} + 1 = 0$。

行内公式可以和普通文字、`行内代码` 与**加粗文本**自由混排，基线对齐由 KaTeX 自动处理。

## 块级公式

使用双美元符号 `$$` 包裹独立公式块：

```markdown
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

**渲染效果**：

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$

矩阵与联立方程同样支持：

```markdown
$$
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
\begin{pmatrix}
x \\
y
\end{pmatrix}
=
\begin{pmatrix}
ax + by \\
cx + dy
\end{pmatrix}
$$
```

**渲染效果**：

$$
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
\begin{pmatrix}
x \\
y
\end{pmatrix}
=
\begin{pmatrix}
ax + by \\
cx + dy
\end{pmatrix}
$$

分式、求和与极限等常见结构也可以一并书写：

$$
\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}, \qquad
\lim_{x \to 0} \frac{\sin x}{x} = 1
$$

## 优势与特性

- **SSR 静态生成**：公式在构建阶段直接渲染为轻量 HTML 与 MathML 标记，无需在客户端动态加载庞大的 JavaScript 渲染引擎。
- **动态配色跟随**：公式符号与背景色自动适配当前主题的 HCT 调色板与暗色模式。
- **可访问性与可复制性**：输出包含 MathML 语义结构，屏幕阅读器可以朗读公式，复制出的文本也是原始 TeX。

::: tip 书写提示
块级公式的 `$$` 建议独占一行，并与上下段落之间保留空行；矩阵中换行使用 `\\`，列分隔使用 `&`。若公式中包含 `$` 字面量，请用反斜线转义为 `\$`。
:::

| 语法 | 效果 | 说明 |
| --- | --- | --- |
| `$...$` | 行内公式 | 跟随文字基线，适合符号与短表达式 |
| `$$...$$` | 块级公式 | 独立成行居中展示，适合推导过程 |
| `\begin{pmatrix}...\end{pmatrix}` | 矩阵 | 需要 `amsmath` 风格的 TeX 结构 |
