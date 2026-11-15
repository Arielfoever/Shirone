---
title: "实验二：HTTP"
published: 2025-05-06
updated: 2026-10-25
description: "通过四个渐进式抓包任务，观察 HTTP 的 GET/响应交互、条件请求、长文档的 TCP 重组，以及内嵌对象的并行下载。"
tags: ["计算机网络", "Wireshark", "HTTP", "实验"]
category: 教程
series: "computer-network-labs"
seriesOrder: 2
draft: false
---

实验二围绕 HTTP 展开，分四个任务逐步深入：先看最基本的请求/响应交互，再看条件 GET 的缓存协商，然后观察长文档如何被拆进多个 TCP 段，最后分析带内嵌对象的页面。

开始之前请先熟悉[实验一：Wireshark 入门](/posts/computer-network-lab-1-getting-started/)。

## 基本的 HTTP GET/响应交互

1. 启动浏览器。
2. [启动捕获](/posts/computer-network-lab-1-getting-started/#启动捕获)。
3. 在过滤器内输入 `http`。
4. 耐心等待一分钟。
5. 访问 <http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html>。
6. 停止捕获。

完成上述步骤后，回答下面的问题。

::: note[问题 1]
你的浏览器运行的是 HTTP 1.0 还是 1.1？服务器运行的 HTTP 版本是什么？

**提示**：查看请求中的 *Request Version* 字段和响应中的 *Request Version* 字段。
:::

::: note[问题 2]
你的浏览器指示服务器可以接受哪些语言（如果有）？

**提示**：查看请求头中的 *Accept-Language* 字段 [+Accept-Language]。
:::

[+Accept-Language]:
    参见 [Accept-Language - HTTP | MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Accept-Language)。

::: note[问题 3]
计算机和服务器的 IP 地址是？

**提示**：查看 *Source* 和 *Destination* 中指示的 IP 地址，并用 `ipconfig` 查看本机设置的 IP 地址。
:::

::: note[问题 4]
服务器返回到你浏览器的状态码 [+HTTP响应状态码] 是什么？

**提示**：查看响应。
:::

[+HTTP响应状态码]:
    参见 [HTTP 响应状态码 - HTTP | MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Status)。


::: note[问题 5]
你正在检索的 HTML 文件在服务器上的最后修改时间是什么时候？

**提示**：查看响应头中的 *Last-Modified* 字段 [+Last-Modified]。
:::

[+Last-Modified]:
    参见 [Last-Modified - HTTP | MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/Last-Modified)。

::: note[问题 6]
返回到你浏览器的内容字节数是多少？

**提示**：查看 *File Data*。
:::

::: note[问题 7]
通过检查分组字节流中的原始数据，你是否发现数据中存在任何未在分组详情窗口中显示的标头？

**提示**：鼠标单击分组字节流即可跳转到对应的分组详情。
:::

## 条件 GET/响应交互

1. 启动浏览器，并清理缓存。清除缓存的方法见[清除缓存](/posts/computer-network-appendix-b-firefox-tips/#清除缓存)，禁用缓存的方法见[禁用缓存](/posts/computer-network-appendix-b-firefox-tips/#禁用缓存)。
2. [启动捕获](/posts/computer-network-lab-1-getting-started/#启动捕获)。
3. 访问 <http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file2.html>。
4. 点击刷新按钮。
5. 停止捕获。
6. 在过滤器内输入 `http`。

完成上述步骤后，回答下面的问题。

::: note[问题 1]
检查从浏览器向服务器发送的第一个 HTTP GET 请求的内容。你在 HTTP GET 中看到 *If-Modified-Since* [+If-Modified-Since]行了吗？

**提示**：查看请求头。
:::

[+If-Modified-Since]:
    参见 [If-Modified-Since - HTTP | MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/If-Modified-Since)。

::: note[问题 2]
检查服务器响应的内容。服务器是否明确返回了文件的内容？你怎么知道的？

**提示**：查看响应码 [+HTTP响应状态码]、响应体（和大小）。
:::

::: note[问题 3]
检查从浏览器向服务器发送的第二个 HTTP GET 请求的内容。你在 HTTP GET 中看到 *If-Modified-Since* [+If-Modified-Since]行了吗？如果是，那么该标头后面是什么信息？

**提示**：查看请求头。
:::



::: note[问题 4]
服务器响应第二个 HTTP GET 时返回的 HTTP 状态码和短语是什么？服务器是否明确返回了文件的内容[+If-None-Match]？

**提示**：查看响应头。
:::

[+If-None-Match]:
    参见 [If-None-Match - HTTP | MDN](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Reference/Headers/If-None-Match)。

## 检索长文档

1. 启动浏览器，并清理缓存。清除缓存的方法见[清除缓存](/posts/computer-network-appendix-b-firefox-tips/#清除缓存)，禁用缓存的方法见[禁用缓存](/posts/computer-network-appendix-b-firefox-tips/#禁用缓存)。
2. [启动捕获](/posts/computer-network-lab-1-getting-started/#启动捕获)。
3. 访问 <http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file3.html>。
4. 停止捕获。

完成上述步骤后，回答下面的问题。

::: note[问题 1]
你的浏览器发送了多少条 HTTP GET 请求消息？跟踪记录中哪个数据包编号包含 "Bill of Rights" 的 GET 消息？

**提示**：数一数。
:::

::: note[问题 2]
跟踪记录中哪个数据包编号包含与 HTTP GET 请求响应相关的状态码和短语？

**提示**：查看 *Response in frame* 的结果。
:::

::: note[问题 3]
响应中的状态码和短语是什么？

**提示**：查看响应码 [+HTTP响应状态码] 和其后的短语。
:::

::: info[定义：重组]
当上层传输本身完整的大块数据时，底层协议可能无法处理该大小的块，或者像 TCP 一样基于字节流。网络协议必须自行处理块边界，并在需要时将数据分散到多个数据包中，接收端也需要重新确定块边界。

上述机制被 Wireshark 称为重组 —— 即使协议对它有别的命名，如取消分段、碎片整理。
:::

::: note[问题 4]
需要多少个包含数据的 TCP 段来传输单个 HTTP 响应中 "Bill of Rights" 的文本？

**提示**：查看该 HTTP 响应对应的重组[+PacketReassembly] TCP 段的数目 *Reassembled TCP Segments*。
:::

[+PacketReassembly]:
    参见 [Packet Reassembly](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvReassemblySection.html)。

## 带内嵌对象的 HTML 文档

1. 启动浏览器，并清理缓存。清除缓存的方法见 [清除缓存](/posts/computer-network-appendix-b-firefox-tips/#清除缓存)，禁用缓存的方法见[禁用缓存](/posts/computer-network-appendix-b-firefox-tips/#禁用缓存)。
2. [启动捕获](/posts/computer-network-lab-1-getting-started/#启动捕获)。
3. 访问 <http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file4.html>。
4. 停止捕获。

::: warning 注意
第二张图片会被重定向至 HTTPS 连接而不是 HTTP 连接。如欲深入探究，参见 [附录 C：抓取 HTTPS 包](/posts/computer-network-appendix-c-https/)。
:::

完成上述步骤后，回答下面的问题。

::: note[问题 1]
你的浏览器发送了多少个 HTTP GET 请求消息？这些 GET 请求发送到了哪些互联网地址？

**提示**：查看 GET 请求的 *Full request URI*。
:::

::: note[问题 2]
你能分辨出浏览器是串行下载这两张图片，还是从两个网站并行下载的吗？解释一下。

**提示**：计算两者的时间差异；也可以查看 Firefox 开发者工具中的时序图。
:::

接下来进入[实验三：TCP](/posts/computer-network-lab-3-tcp/)。
