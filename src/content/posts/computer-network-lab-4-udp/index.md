---
title: "实验四：UDP"
published: 2025-05-06
updated: 2026-10-25
description: "在抓包记录中寻找一对 UDP 数据包，逐字段拆解 UDP 报头，理解端口、长度与协议号的取值。"
tags: ["计算机网络", "Wireshark", "UDP", "实验"]
category: 教程
series: "computer-network-labs"
seriesOrder: 4
draft: false
---

实验四关注 UDP 报头本身。先[启动捕获](/posts/computer-network-lab-1-getting-started/#启动捕获)，然后寻找**一对** UDP 包：一个由你的主机发出，另一个是对它的回复。

::: tip 挑选数据包的技巧
如果短时间内看不到成对的 UDP 包，可以先在过滤器内输入 `udp` 缩小范围，再挑选源/目标地址互为镜像的两条记录，例如一次 DNS 查询及其响应。
:::

## Wireshark Lab 4: UDP

::: note[问题 1]
从你的跟踪记录中选择一个 UDP 数据包，确定该数据包的 UDP 报头中有多少个字段，并列出这些字段的名称。

**提示**：根据实际抓到的包作答。
:::

::: note[问题 2]
通过查阅 Wireshark 中该数据包的分组详情所显示的信息，确定每个 UDP 报头字段的长度（以字节为单位）。

**提示**：逐项展开 `User Datagram Protocol` 下的字段查看。
:::

::: note[问题 3]
Length 字段的值是多少？

**提示**：查看 *User Datagram Protocol* 下的 *Length*。
:::

::: note[问题 4]
UDP 有效载荷中最多可以包含多少字节？

**提示**：使用搜索引擎查证。
:::

::: note[问题 5]
最大的可能源端口号是多少？

**提示**：使用搜索引擎查证。
:::

::: note[问题 6]
UDP 的协议号是多少？请用十六进制和十进制两种表示法给出答案。

**提示**：使用搜索引擎查询，或查看 `Internet Protocol Version 4` 下的 `Protocol: UDP` 字段。
:::

::: note[问题 7]
检查一对 UDP 数据包，其中你的主机发送第一个 UDP 数据包，第二个数据包是对第一个的回复。解释两者端口的关系。

**提示**：观察两个包的源端口与目标端口。
:::

接下来进入[实验五：IP](/posts/computer-network-lab-5-ip/)。
