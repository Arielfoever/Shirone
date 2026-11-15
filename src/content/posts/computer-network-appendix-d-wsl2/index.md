---
title: "附录 D：配置 WSL2"
published: 2025-05-06
updated: 2026-10-25
description: "为实验五准备 Linux 环境：在 Windows 上安装 Arch Linux 版 WSL2，更换镜像源并安装 tcpdump、traceroute 等抓包工具。"
tags: ["计算机网络", "WSL2", "Linux", "工具"]
category: 教程
series: "computer-network-labs"
seriesOrder: 93
draft: false
---

[实验五：IP](/posts/computer-network-lab-5-ip/)需要在 Linux 环境中使用 `tcpdump` 与 `traceroute`。本附录介绍如何在 Windows 上装好一套轻量的 Arch Linux WSL2 环境。

## 安装 WSL2

在以管理员模式运行的 PowerShell 中执行：

```powershell
wsl --install -d archlinux
```

即可安装基于 WSL2 的 Arch Linux 发行版。参见[如何使用 WSL 在 Windows 上安装 Linux](https://learn.microsoft.com/zh-cn/windows/wsl/install)。

如果难以直接安装，可以先从[校园网联合镜像站](https://mirrors.cernet.edu.cn/archlinux/wsl/latest/archlinux.wsl)或[北京外国语大学开源软件镜像站](https://mirrors.bfsu.edu.cn/archlinux/wsl/latest/archlinux.wsl)下载镜像，然后在管理员模式的 PowerShell 中执行：

```powershell
wsl --install --from-file archlinux.wsl
```

参见[在 WSL 上安装 Arch Linux](https://wiki.archlinux.org/title/Install_Arch_Linux_on_WSL)。

在文件资源管理器中或桌面上按住 `Shift` 单击右键，选择 `在此处打开 Linux Shell` 即可运行 WSL2。

## 更换镜像源

在 WSL2 中运行下面的命令更换软件源：

```bash
echo 'Server = https://mirrors.cernet.edu.cn/archlinux/$repo/os/$arch' | sudo tee /etc/pacman.d/mirrorlist
```

然后更新软件包缓存：

```bash
sudo pacman -Syyu
```

参见 [Arch Linux 软件仓库镜像使用帮助](https://help.mirrors.cernet.edu.cn/archlinux/)。

## 安装软件包

在 WSL2 中运行：

```bash
pacman -Syy net-tools tcpdump traceroute
```

即可安装实验所需的软件包。

配置完成后，回到[实验五：IP](/posts/computer-network-lab-5-ip/)继续操作。
