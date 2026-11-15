---
title: "ArtPlayer 播放器"
published: 2026-10-15
description: "播放自托管视频或第三方直链，支持 MP4 / WebM / HLS，带倍速、画中画与全屏控制。"
tags: ["Markdown", "资源嵌入", "播放器"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 25
draft: false
---

ArtPlayer 播放器组件用于播放自托管的本地视频文件或第三方直链媒体资源（支持 MP4、WebM 与 HLS 流媒体）。

## 语法格式

使用 `::artplayer` 指令并配置参数：

```markdown
::artplayer{src="/videos/demo.mp4" title="本地示例视频" poster="/assets/poster.webp" preload="auto"}
```

**渲染效果**（下例使用公开的 CC0 测试视频）：

::artplayer{src="https://mdn.github.io/shared-assets/videos/flower.mp4" title="ArtPlayer 演示视频" poster="/assets/projects/shirone.webp" preload="auto"}

## 属性参数列表

| 属性名 | 类型 | 是否必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `src` | `string` | 必填 | 无 | 视频直链地址或相对 `/public` 的本地路径 |
| `title` | `string` | 必填 | 无 | 视频标题 |
| `poster` | `string` | 可选 | 无 | 未播放时的封面海报图片路径 |
| `preload` | `string` | 可选 | `"none"` | 预加载策略：`"none"`（默认）或 `"auto"`（视口临近预加载） |

## 播放自托管视频

把视频文件放进内容仓库的 `public/videos/` 目录，再用绝对路径引用：

```markdown
::artplayer{src="/videos/demo.mp4" title="本地示例视频" poster="/assets/poster.webp"}
```

::: file-tree{title="推荐的目录结构"}
- public/
  - videos/
    - demo.mp4
  - assets/
    - poster.webp
:::

| 路径写法 | 指向 |
| --- | --- |
| `/videos/demo.mp4` | 内容仓库 `public/videos/demo.mp4` |
| `https://example.com/stream.m3u8` | 外部 HLS 流 |

::: warning 大文件与构建
`public/` 下的文件会原样拷贝进构建产物，建议只放体积可控的短片，并在发布前确认仓库不会因此膨胀。长视频更适合放在对象存储或 CDN 上，用直链嵌入。
:::

## 核心能力

- **现代播放器体验**：提供精美的播放控制栏、音量调节、倍速播放、全屏与画中画模式。
- **动态按需加载**：只有在文章中使用了 ArtPlayer 时才会异步引入播放器依赖包。
- **HLS 支持**：直接传入 `.m3u8` 地址即可播放流媒体，无需额外配置。

## 与视频平台嵌入的分工

| 需求 | 推荐指令 |
| --- | --- |
| 自托管 MP4 / WebM | `::artplayer` |
| HLS 直播或点播流 | `::artplayer` |
| B 站 / YouTube / A 站稿件 | 对应的平台指令 |

平台指令负责 Facade 占位与第三方脚本的延迟加载；当你手上有视频文件本身时，ArtPlayer 是更直接的选择。
