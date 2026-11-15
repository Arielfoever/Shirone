---
title: "图片画廊与排版"
published: 2026-10-04
description: "多列图片网格、Lightbox 放大预览与单图宽度控制，让配图排版不再是难题。"
tags: ["Markdown", "图片", "排版"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 15
draft: false
---

Shirone 提供了强大的多列图片画廊网格与单图尺寸排版控制能力，支持 Lightbox 放大预览与 WebP 自动压缩。

## 图片网格画廊（grid）

使用 `::: grid` 容器将多张图片自动编排为响应式多列画廊：

```markdown
::: grid{columns="3" aspect="16/9" fit="cover"}
![春日摄影](./spring.webp "樱花盛开")
![夏日海滩](./summer.webp "晴空与浪花")
![秋日落叶](./autumn.webp "枫叶大道")
:::
```

**渲染效果**：

::: grid{columns="3" aspect="16/9" fit="cover"}
![春日摄影](./spring.webp "樱花盛开")
![夏日海滩](./summer.webp "晴空与浪花")
![秋日落叶](./autumn.webp "枫叶大道")
:::

点击任意一张图片即可进入 Lightbox 放大预览。

### 属性参数

- `columns`：列数，支持 `2`、`3`、`4`（移动端自动响应退化为单列或双列）。
- `aspect`：固定比例，如 `16/9`、`4/3`、`1/1`。
- `fit`：图片适应方式，`cover`（填充裁剪）或 `contain`（完整包含）。

**两列 + 完整包含的效果**：

```markdown
::: grid{columns="2" aspect="4/3" fit="contain"}
![春日摄影](./spring.webp "樱花盛开")
![夏日海滩](./summer.webp "晴空与浪花")
:::
```

::: grid{columns="2" aspect="4/3" fit="contain"}
![春日摄影](./spring.webp "樱花盛开")
![夏日海滩](./summer.webp "晴空与浪花")
:::

`cover` 会裁掉超出比例的部分以保持整齐，`contain` 则完整保留画面但可能在容器内留白。风景照适合 `cover`，截图与图表适合 `contain`。

## 单图尺寸与标题控制

在普通 Markdown 图片语法的 alt 文本中直接标注宽度：

```markdown
![架构图 w-60%](./spring.webp "系统数据流转架构图")

![图标 w-120px](./summer.webp "高清徽标")
```

**渲染效果**：

![风景 w-60%](./spring.webp "缩放到父容器宽度的 60% 并居中")

- `w-60%`：将图片宽度限制为父容器的 60% 并水平居中。
- 引号中的内容自动渲染为图片下方的图题说明。

**像素宽度效果**：

![风景 w-240px](./autumn.webp "固定 240px 宽度的缩略图")

## 参数对照

| 写法 | 作用 | 适用场景 |
| --- | --- | --- |
| `w-60%` | 按父容器百分比缩放 | 正文中的大图 |
| `w-240px` | 固定像素宽度 | 图标、徽标、小截图 |
| `::: grid{columns="3"}` | 三列网格 | 同主题组图 |
| `::: grid{aspect="1/1" fit="cover"}` | 方形裁切 | 头像墙、封面墙 |

::: tip 图片存放建议
把配图与 `index.md` 放在同一个文章文件夹中，用 `./file.webp` 这类相对路径引用。这样文章迁移或归档时资源会一起被带走，也不会因为图床失效而产生死图。
:::
