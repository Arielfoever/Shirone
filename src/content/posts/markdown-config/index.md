---
title: "Markdown 文章头"
published: 2026-10-25
description: "使用头部 frontmatter 设置内容"
tags: ["Markdown", "frontmatter"]
category: Guides
series: "markdown-syntax-guide"
seriesOrder: 21
draft: false
---

文章头用于在 Markdown 文件内设置不同的属性。

```yaml
seriesOrder: 3          # 可选，系列内顺序；缺省按发布日期
pinned: false           # 置顶
draft: false            # 草稿(不发布)
comment: true           # 文章级评论开关(默认 true,继承全局)
license:                # 可选，覆写全站版权声明；省略字段回退全站
  enable: true
  name: CC BY 4.0
  url: https://creativecommons.org/licenses/by/4.0/
  author:               # 作者：字符串或 { name, url }
    name: 某某
    url: https://example.com/author
  source: https://original.example.com/post  # 转载原文链接；留空=原创
lang: ""                # 覆盖站点默认语言的渲染语言
# 加密文章
encrypted: false
password: ""            # 字符串或数字
```
