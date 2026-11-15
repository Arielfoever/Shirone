---
title: "实验五：IP"
published: 2025-05-06
updated: 2026-10-25
description: "在 WSL2 中用 tcpdump 抓取 traceroute 过程，分析 IP 报头字段的变化规律，并通过加大包长观察 IP 分片。"
tags: ["计算机网络", "Wireshark", "IP", "实验"]
category: 教程
series: "computer-network-labs"
seriesOrder: 5
draft: false
---

实验五研究 IP 协议本身。与前面几个实验不同，这里不在 Windows 上直接抓包，而是在 Linux 环境中使用 `tcpdump` 捕获，再把结果放进 Wireshark 分析。

::: note 说明
本实验没有使用 [pingplotter](http://www.pingplotter.com)，而是转而在 Linux 环境中使用 `tcpdump`，并将结果放入 Wireshark 分析。
:::

在 Windows 10 上安装适用于 Linux 的 Windows 子系统（WSL2）的方法见 [附录 D：配置 WSL2](/posts/computer-network-appendix-d-wsl2/)。

## 抓取跃点跟踪过程

1. 运行两个 WSL2 窗口。
2. 在第一个 WSL2 窗口中运行 `tcpdump -i eth0 -w 1.pcap`，应输出 `tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes`。
3. 在第二个 WSL2 窗口中运行 `traceroute -i eth0 -I -4 -m 45 -N 1 -q 1 gaia.cs.umass.edu`。结果应如下所示；如果无法获得任何结果，或所有请求均超时，考虑更换网络环境（例如改用移动数据）。
4. 在第一个 WSL2 窗口中按下 `Shift + C` 停止数据包捕获。

```text title="跃点跟踪结果"
[root@Ariel-PC Desktop]# traceroute -i eth0 -I -4 -m 45 -N 1 -q 1 gaia.cs.umass.edu
traceroute to gaia.cs.umass.edu (128.119.245.12), 45 hops max, 60 byte packets
 1  Ariel-PC.local (192.168.176.1)  0.223 ms
 2  localhost (192.168.5.223)  3.744 ms
 3  *
 4  localhost (192.168.76.1)  21.504 ms
 5  *
 6  localhost (192.168.59.145)  52.659 ms
 7  *
 8  *
 9  *
10  219.158.24.134 (219.158.24.134)  99.608 ms
11  219.158.97.206 (219.158.97.206)  208.132 ms
12  219.158.35.30 (219.158.35.30)  275.607 ms
13  ae12.cr1-bos1.ip4.gtt.net (89.149.130.29)  274.197 ms
14  ip4.gtt.net (65.175.24.206)  259.245 ms
15  69.16.1.0 (69.16.1.0)  344.535 ms
16  core2-rt-et-8-3-0.gw.umass.edu (192.80.83.113)  284.723 ms
17  n1-rt-1-1-et-10-0-0.gw.umass.edu (128.119.0.120)  246.702 ms
18  n1-fnt-fw-1-1-1-31-vl1092.gw.umass.edu (128.119.77.233)  340.303 ms
19  *
20  core1-rt-et-7-2-1.gw.umass.edu (128.119.0.217)  435.014 ms
21  n5-rt-1-1-xe-2-1-0.gw.umass.edu (128.119.3.33)  276.182 ms
22  cics-rt-xe-0-0-0.gw.umass.edu (128.119.3.32)  293.132 ms
23  *
24  gaia.cs.umass.edu (128.119.245.12)  480.568 ms
```

完成抓包后，把 `1.pcap` 导出到 Windows 侧并用 Wireshark 打开，然后回答下面的问题。

::: tip 在 WSL2 与 Windows 之间共享文件
在文件资源管理器地址栏输入 `\\wsl$` 即可访问 WSL2 的文件系统，也可以直接把抓包文件复制到 `/mnt/c/Users/<你的用户名>/Desktop`。
:::

## 查看捕获记录

::: note[问题 1]
你的计算机的 IP 地址是多少？

**提示**：查看源 IP 地址。
:::

::: note[问题 2]
IP 数据报头中，上层协议字段的值是什么？

**提示**：查看 `Internet Protocol Version 4` 下的 `Protocol: ICMP` 字段。
:::

::: note[问题 3]
IP 报头有多少字节？IP 数据报的有效载荷有多少字节？解释如何确定有效载荷的字节数。

**提示**：查看 `Internet Protocol Version 4` 下的 *Header Length* 字段。
:::

::: note[问题 4]
这个 IP 数据报被分片了吗？解释你是如何判断的。

**提示**：查看 ICMP 包 `Internet Protocol Version 4` 下的 *IPv4 Fragments* 字段。如果存在分片，你应该能看到形如 `Fragmented IP protocol (proto=ICMP 1, off=0, ID=2a0b) [Reassembled in]` 的提示。
:::

接下来，按源地址排序，选择你的计算机发送的第一个 ICMP 回显请求消息，然后在分组详情窗口中展开 `Internet Protocol Version 4` 部分。

::: note[问题 5]
在你的计算机发送的这一系列 ICMP 消息中，IP 数据报里的哪些字段总会随数据报变化？

**提示**：逐个对比每个包。
:::

::: note[问题 6]
哪些字段保持不变？哪些字段必须保持不变？哪些字段必须变化？为什么？

**提示**：逐个对比每个包。
:::

::: note[问题 7]
描述你在 IP 数据报的标识（Identification）字段中看到的值的变化规律。

**提示**：观察连续几个包的 Identification 值。
:::

接下来找到第一跳路由器发送到你的计算机的一系列 ICMP 答复。

::: note[问题 8]
*Identification* 字段和 *TTL* 字段的值分别是多少？

**提示**：根据实际抓包结果作答。
:::

::: note[问题 9]
哪些字段保持不变？哪些字段必须保持不变？哪些字段必须变化？为什么？

**提示**：逐个对比每个包。
:::

## 分片

::: note 说明
如果抓到的包没有被分片，重新运行前面的步骤，但在 `traceroute` 命令末尾追加一个数字参数指定探测包的大小，取值应大于 [最大传输单元](https://zh.wikipedia.org/wiki/最大传输单元)（一般为 1500），推荐 2000。
:::

单击时间列，按时间对数据包列表排序，然后回答下面的问题。

::: note[问题 1]
找到把探测包大小改为 2000 后，计算机发送的第一个 ICMP Echo 请求消息。该消息是否被拆分成多个 IP 数据报？

**提示**：如果未分片，重试上述步骤。
:::

::: note[问题 2]
打印出分片后 IP 数据报的第一个片段。IP 报头中的哪些信息表明该数据报已被分片？IP 报头中的哪些信息表明这是第一个片段还是后续片段？这个 IP 数据报有多长？

**提示**：查看 ICMP 包 `Internet Protocol Version 4` 下的 *IPv4 Fragments* 字段。如果有分片，你应该能看到形如 `Fragmented IP protocol (proto=ICMP 1, off=0, ID=2a0b) [Reassembled in]` 的提示。
:::

::: note[问题 3]
打印出分片 IP 数据报的第二个碎片。IP 报头中的哪些信息表明这不是第一个碎片？还有其他碎片吗？你怎么判断？

**提示**：查看 ICMP 包 `Internet Protocol Version 4` 下的 *[Stream index]* 字段。
:::

::: note[问题 4]
第一个和第二个片段之间，IP 报头中的哪些字段发生了变化？

**提示**：逐个对比这两个包。
:::

::: note[问题 5]
原始数据报被分成了多少个分片？

**提示**：查看 ICMP 包 `Internet Protocol Version 4` 下的 *IPv4 Fragments* 字段。
:::

::: note[问题 6]
在分片过程中，IP 报头中的哪些字段发生了变化？

**提示**：对比各个碎片的报头。
:::

到这里，五个实验已经全部完成。抓包过程中用到的快捷操作，可以回头查阅 [附录 A：Wireshark 使用技巧](/posts/computer-network-appendix-a-wireshark-tips/)。
