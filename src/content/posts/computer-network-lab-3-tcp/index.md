---
title: "实验三：TCP"
published: 2025-05-06
updated: 2026-10-25
description: "抓取一次从本机到远程服务器的批量文件上传，分析 TCP 连接的建立、序列号与确认、接收窗口、重传与吞吐量，并用时间序列图观察拥塞控制。"
tags: ["计算机网络", "Wireshark", "TCP", "实验"]
category: 教程
series: "computer-network-labs"
seriesOrder: 3
draft: false
---

实验三通过一次完整的文件上传，观察 TCP 连接从三次握手到数据传输的全过程。

## 捕获从本机到远程服务器的批量 TCP 传输

1. 启动浏览器，访问 <http://gaia.cs.umass.edu/wireshark-labs/alice.txt>，获取《爱丽丝梦游仙境》的 ASCII 副本，并保存到电脑上的某个位置。
2. 访问 <http://gaia.cs.umass.edu/wireshark-labs/TCP-wireshark-file1.html>。
3. 使用表单中的 `浏览...` 按钮选中 `alice.txt`，但先不要点击 `Upload alice.txt file`。
4. [启动捕获](/posts/computer-network-lab-1-getting-started/#启动捕获)。
5. 回到浏览器，点击 `Upload alice.txt file` 按钮上传文件。上传完成后，浏览器窗口会显示一条简短的祝贺消息。
6. 停止 Wireshark 捕获，此时窗口应与下图类似。

![Lab3 祝贺消息](./lab3-cong.png)

![Lab3 Wireshark 捕获结果](./lab3-1-wireshark.png)

## 初看捕获记录

::: note[问题 1]
将文件传输到 gaia.cs.umass.edu 的客户端计算机（源）使用的 IP 地址和 TCP 端口号是什么？

**提示**：查看 POST 请求的 `Internet Protocol Version 4` 的源 IP 地址和 `Transmission Control Protocol` 的源端口。
:::

::: note[问题 2]
gaia.cs.umass.edu 的 IP 地址是多少？它通过哪个端口号接收和发送 TCP 数据段？

**提示**：查看 POST 请求的 `Internet Protocol Version 4` 的目标 IP 地址和 `Transmission Control Protocol` 的目标端口。
:::

::: note[问题 3]
你的客户端计算机（源）将文件传输到 <gaia.cs.umass.edu> 时使用的 IP 地址和 TCP 端口号是什么？

**提示**：同本节第一个问题。
:::

## TCP 基础

::: note[问题 1]
客户端计算机与 gaia.cs.umass.edu 之间用于发起 TCP 连接的 SYN 段的序列号是多少？该段中哪些内容标识它为 SYN 段？

**提示**：查看 SYN 的 *Sequence Number* 和 *Flags*。
:::

::: note[问题 2]
gaia.cs.umass.edu 发送至客户端计算机以响应 SYN 的 SYNACK 段，其序列号是多少？SYNACK 段中确认字段的值是多少？gaia.cs.umass.edu 是如何确定该值的？该段中哪些内容标识它为 SYNACK 段？

**提示**：查看 SYNACK 的 `Internet Protocol Version 4` 与 *Sequence Number*，以及 *Flags*。
:::

::: note[问题 3]
包含 HTTP POST 命令的 TCP 段的序列号是多少？

**提示**：先查看 POST 命令位于整个 *Reassembled TCP* 中的位置，再找到该位置对应的 *Reassembled TCP Segments* 负载段所属的 Frame，最后查看该 Frame 的 *Sequence Number*。
:::

::: note[问题 4]
假设包含 HTTP POST 的 TCP 段是 TCP 连接中的第一个段，该连接中前六个段的序列号分别是多少？每个段的发送时间是什么？每个段的 ACK 是何时收到的？考虑到每个 TCP 段的发送时间与收到其确认的时间之间的差异，这六个段的 RTT 值是多少？收到每个 ACK 后，EstimatedRTT 值是多少（参见教材第 3.5.3 节）？假设 EstimatedRTT 的初值等于第一个段的测量 RTT，然后用教材中的 EstimatedRTT 公式计算所有后续段。

**提示**：查看前六个 Frame 的 *Sequence Number*。
:::

::: note[问题 5]
前六个 TCP 段各自的长度是多少？

**提示**：查看前六个 Frame 的 *Len*。
:::

::: note[问题 6]
在整个跟踪过程中，接收端通告的最小可用缓冲区空间是多少？接收端缓冲区空间不足是否会限制发送端的传输速度？

**提示**：查看 Frame 的 *Window* 字段。
:::

::: note[问题 7]
跟踪文件中是否有重传的段？为了回答这个问题，你检查了跟踪过程中的哪些内容？

**提示**：查看 Frame 是否被标记为 *TCP Retransmission*。这类包一般会被标记为黑色。

![Wireshark 标记的 TCP 重传](./skill-retran.png "Wireshark 标记的 TCP 重传")
:::

::: note[问题 8]
TCP 连接的吞吐量（单位时间传输的字节数）是多少？解释你是如何计算这个值的。

**提示**：使用公式 $\overline{throughput}=\frac{3W}{4\,\mathrm{RTT}}$ 计算。
:::

## 实战中的 TCP 拥塞控制

打开 `统计 › TCP 流图形 › 时间序列 (Stevens)`，然后回答下面的问题。

::: note[问题 1]
使用时间序列图（Stevens）查看从客户端发送到 gaia.cs.umass.edu 的数据包的序列号与时间的关系图。你能确定 TCP 的慢启动阶段在哪里开始和结束、拥塞避免机制在什么时候接管吗？请评论测量数据与教材中研究的理想 TCP 行为有何不同。

**提示**：可以和课程提供的参考序列作对比。
:::

::: note[问题 2]
针对你在将文件从计算机传输到 gaia.cs.umass.edu 时收集到的跟踪信息，分别回答上述两个问题。

**提示**：根据实际抓包结果作答。
:::

接下来进入[实验四：UDP](/posts/computer-network-lab-4-udp/)。
