---
title: "音频朗读条"
published: 2026-10-16
description: "用 :audio-reader 在行内插入发音按钮，点击播放音频片段并伴有声波跳动反馈。"
tags: ["Markdown", "资源嵌入", "音频"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 26
draft: false
---

音频朗读条（Audio Reader）允许在正文中为特定词句或短语插入行内发音、有声朗读或音频试听按钮。

## 语法格式

使用 `:audio-reader` 文本指令并传入音频文件地址 `src`：

```markdown
日语中「ありがとう」的读音为 :audio-reader[发音示范]{src="/assets/audio/arigatou.mp3"}。
```

**渲染效果**（本站示例音频位于 `public/assets/music/url/`）：

日语中「ありがとう」的读音为 :audio-reader[发音示范]{src="/assets/music/url/cl.mp3"}。

点击徽章即可播放对应片段。

## 放在句子中间

`audio-reader` 是纯行内语法，可以与文字、高亮、行内代码自由混排：

```markdown
这个词在英式英语中读作 :audio-reader[英音]{src="/assets/audio/en-uk.mp3"}，
在美式英语中读作 :audio-reader[美音]{src="/assets/audio/en-us.mp3"}。
```

## 与其它音频方案的取舍

| 方案 | 语法 | 适用场景 |
| --- | --- | --- |
| 行内朗读条 | `:audio-reader[文字]{src="..."}` | 单词发音、短句示范 |
| HTML5 音频 | `<audio controls src="...">` | 独立成段的完整音频 |
| ArtPlayer | `::artplayer{...}` | 需要播放控制的音频流 |

- **短发音**用 `:audio-reader`，读者不需要离开阅读动线。
- **整段音频**（播客、音乐）建议用[艺术播放器](/posts/media-artplayer/)或原生 `<audio>` 标签单独成段。

## 交互效果

- 正文中呈现为精巧的发音波形微徽章。
- 点击后播放对应音频片段，并带有声波跳动视觉反馈。
- 采用原生 Web Audio API 与 HTML5 Audio，轻量流畅。

::: tip 音频资源建议
朗读类音频通常只有几十到几百 KB，适合与文章一起放在 `public/` 目录中。若音频文件较大，请确认 `preload` 行为不会在页面加载时抢占带宽——`audio-reader` 只在点击后才请求音频。
:::
