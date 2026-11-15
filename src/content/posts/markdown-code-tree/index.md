---
title: "代码树"
published: 2026-10-02
description: "把左侧文件树导航与右侧代码高亮展示合二为一，适合演示多文件工程与组件封装结构。"
tags: ["Markdown", "代码树", "组件"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 14
draft: false
---

代码树是一个将「左侧文件树导航」与「右侧代码高亮展示」无缝结合的高级复合组件，非常适合展示多文件工程示例与组件封装结构。

## 容器语法

在 `code-tree` 容器内包裹多个带有 `title` 属性的代码块：

````markdown
::: code-tree{title="按钮组件封装" entry="Button.svelte" height="380px"}

```svelte title="Button.svelte"
<script lang="ts">
  export let variant: 'primary' | 'secondary' = 'primary';
</script>

<button class="btn btn-{variant}">
  <slot />
</button>
```

```ts title="types.ts"
export type ButtonVariant = 'primary' | 'secondary';
```

:::
````

**渲染效果**：

::: code-tree{title="按钮组件封装" entry="Button.svelte" height="380px"}

```svelte title="Button.svelte"
<script lang="ts">
  export let variant: 'primary' | 'secondary' = 'primary';
</script>

<button class="btn btn-{variant}">
  <slot />
</button>
```

```ts title="types.ts"
export type ButtonVariant = 'primary' | 'secondary';
```

:::

每个代码块的 `title` 就是它在左侧树中的文件名，`entry` 指定首次加载时默认激活的文件，`height` 控制整体高度。

## 用嵌套路径表达多层目录

代码块的 `title` 支持用 `/` 书写层级，左侧会自动生成对应的目录树：

````markdown
::: code-tree{title="配置叠加示例" entry="user-config.ts" height="420px"}

```ts title="src/user/user-config.ts"
import site from '../../config/site.yaml';
export default { site };
```

```yaml title="config/site.yaml"
site: https://example.com/
title: 我的博客
```

```ts title="src/config/siteConfig.ts"
export const siteConfig = {
  base: '/',
  trailingSlash: 'always',
};
```

:::
````

**渲染效果**：

::: code-tree{title="配置叠加示例" entry="src/user/user-config.ts" height="420px"}

```ts title="src/user/user-config.ts"
import site from '../../config/site.yaml';
export default { site };
```

```yaml title="config/site.yaml"
site: https://example.com/
title: 我的博客
```

```ts title="src/config/siteConfig.ts"
export const siteConfig = {
  base: '/',
  trailingSlash: 'always',
};
```

:::

## 本地目录直接导入语法

Shirone 支持直接通过文件路径导入本地工程目录生成代码树：

```markdown
@[code-tree title="站点基础配置" entry="siteConfig.ts"](/src/config)
```

**渲染效果**：

@[code-tree title="站点基础配置" entry="siteConfig.ts"](/src/config)

::: warning 路径基准
`@[code-tree]` 的路径以仓库根目录为基准，构建期会读取该目录下的真实文件。若目录不存在或为空，会回退为空的导航面板。发布到博客时，路径必须指向站点仓库中确实存在的目录。
:::

## 参数一览

| 参数 | 类型 | 是否必填 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | 可选 | 代码树顶栏标题 |
| `entry` | `string` | 可选 | 默认激活的文件名（或相对路径） |
| `height` | `string` | 可选 | 容器高度，如 `380px`、`60vh` |

## 交互特性

- **双栏联动**：点击左侧树状结构中的任意文件名，右侧代码区即时切换至对应的文件内容与语法高亮。
- **默认入口**：通过 `entry="filename"` 指定页面首次加载时默认激活展示的文件。
- **自适应滚动**：高度与滚动条经过无障碍与移动端优化，保持阅读舒适。
