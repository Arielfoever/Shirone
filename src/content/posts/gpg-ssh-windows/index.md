---
title: "Windows 11 下配置 gpg-agent 作为 SSH Agent"
published: 2026-10-11
description: "使用 GPG 作为 SSH 认证的方案"
tags: ["SSH", "GPG"]
category: Guides
draft: false
---

> 从照抄教程到 `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... (none)`，一共花了两个小时。问题不在教程，也不在我——在于一个 40 位十六进制字符串抄错了行。

## 目标

按照 [Hailin's Diary 的教程](https://lanhl.com/2025-gpg-agent-ssh-authentication.html)，把 GPG 密钥的 Authentication 子密钥（`[A]`）通过 gpg-agent 提供给 SSH 使用，实现：

- 所有 SSH 客户端（系统 OpenSSH、Tabby、MobaXterm、Git）统一走 gpg-agent
- 私钥由 GPG 管理，连接时弹 Pinentry 输入 passphrase，之后凭 agent 缓存免输

## 需求

- 一把 GPG 密钥对，需要有一个 **认证**（Authentication）带有能力

## 环境

- Windows 11，GnuPG 2.5.24（装在 `D:\GnuPG`）
- 一把 2021 年生成的 RSA4096 主密钥 + 多个子密钥（含 ed25519 认证子密钥）
- Windows OpenSSH 客户端

## 标准配置流程（教程部分）

### 1. 启用 gpg-agent 的 SSH 支持

`%APPDATA%\gnupg\gpg-agent.conf`：

```text
enable-ssh-support
enable-win32-openssh-support
```

后者让 gpg-agent 监听 Windows OpenSSH 使用的 Named Pipe，而不是 Unix Domain Socket。

### 2. 设置环境变量

```powershell
# 注意是 Named Pipe，不是 gpgconf --list-dirs agent-ssh-socket 返回的路径
[Environment]::SetEnvironmentVariable("SSH_AUTH_SOCK", "\\.\pipe\openssh-ssh-agent", "User")
```

### 3. 把认证子密钥的 keygrip 写进 sshcontrol

```powershell
gpg -K --with-keygrip          # 找到 [A] 子密钥
notepad "$env:APPDATA\gnupg\sshcontrol"
```

### 4. 重启并验证

```powershell
gpgconf --kill gpg-agent
gpg-connect-agent /bye
ssh-add -L                     # 应输出 ssh-ed25519 AAAA...
```

看起来只要四步。然后我得到了第一杯咖啡时间的开始。

---

## 踩坑一：`The agent has no identities`

`ssh-add -L` 能连上 agent，但列表是空的。

**原因**：`sshcontrol` 还是安装时的默认模板，里面只有注释，没有任何 keygrip。

**排查手法**：直接读文件内容确认。这类"agent 行为异常"问题，第一步永远是确认输入文件的真实内容，而不是假设自己配置过。

## 踩坑二：`error fetching identities: agent refused operation`

补上 keygrip 之后，错误变了。这次 agent 拒绝执行操作，说明它收到了请求但处理不了。

**排查手法：开 debug 日志**。在 `gpg-agent.conf` 里加：

```text
log-file %APPDATA%\gnupg\gpg-agent.log
debug 1024
```

`1024` 是 SSH 协议的调试类别。然后 `gpgconf --kill gpg-agent` 重启，再执行 `ssh-add -L`，日志里出现了关键一行：

```text
ssh request identities failed: Line too long <GPG Agent>
```

`Line too long` —— agent 解析 sshcontrol 时某一行超过了行长度限制。

**排查手法：看字节，不看渲染**。用 `Format-Hex` 看文件十六进制，发现文件末尾有两行 keygrip，第二行是：

```text
!63FE25CF6BE1F409E25E63F2D9E17E6F3E0DEA6D
```

两个问题叠加：

1. **`!` 前缀**在 sshcontrol 语法里是"禁用此 key"
2. **文件末尾没有换行符**（EOF 直接截断在最后一个字符）

后来搜到一篇同病相怜的博文，作者也是同样的 `Line too long`，原因同样是 sshcontrol 里混入了杂散字符。**教训：sshcontrol 必须是干净的纯文本，keygrip 行必须以换行符结尾。**

## 踩坑三：修复后还是 `no identities`

删掉错误行、补好换行符后，`Line too long` 消失了，日志显示 `request_identities` 正常结束——但返回的仍然是空列表。

这意味着 agent 成功解析了 sshcontrol，却在构建密钥列表时**静默跳过**了这个 key。此时 `gpg-connect-agent "keyinfo --ssh-list" /bye` 能看到 key 被列出，但 `ssh-add -L` 拿不到。

**排查手法：绕过 SSH 协议，直接查 agent 内部状态**。`keyinfo --ssh-list` 列出的是 sshcontrol 里的条目，不代表对应的私钥可用。

下一步检查私钥目录：

```powershell
Get-ChildItem "$env:APPDATA\gnupg\private-keys-v1.d"
```

里面只有 3 个 `.key` 文件，**没有** sshcontrol 里写的那个 keygrip 对应的文件。

到这里我一度以为私钥不在本机——但 `gpg -K` 明明显示 `ssb ed25519 [A]`（没有 `#` 号，`#` 才表示私钥缺失）。

## 真相：指纹 ≠ Keygrip

让 `gpg -K --with-keygrip` 输出完整信息后，真相大白：

```text
ssb   ed25519 2021-05-22 [A]
      BC48CE5A121FEEC0CB967D3313158EEB7B25AAEA
      Keygrip = B9CD8C3C12089F2E440374ECE0CAC2FF680F348A
```

- `BC48CE5A...` —— 子密钥的**指纹（fingerprint）**，在 `--with-keygrip` 输出中紧跟在密钥行下面
- `B9CD8C3C...` —— 真正的 **Keygrip**

两者都是 40 位十六进制，长得一模一样，而我之前抄的是指纹那一行。`B9CD8C3C....key` 一直安安静静躺在 `private-keys-v1.d` 里——私钥从未离开过这台机器。

整件事的完整链条：

1. sshcontrol 里写的是**指纹**而非 keygrip → agent 找不到私钥
2. 文件里混入带 `!` 的禁用行 + **末尾缺换行符** → 触发 `Line too long`
3. 修掉格式问题后，错误的 keygrip 导致 key 被静默跳过 → `no identities`
4. 换成真正的 keygrip → 成功

## 最终配置

`%APPDATA%\gnupg\sshcontrol`（整文件就一行，注意换行结尾）：

```text
B9CD8C3C12089F2E440374ECE0CAC2FF680F348A
```

```powershell
gpgconf --kill gpg-agent
gpg-connect-agent /bye
ssh-add -L
# ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIECLIlTqktMnrpa9RM9KDyOoV4FYYVztKj1a6vG8TwBi (none)
```

部署公钥到服务器：

```powershell
ssh-add -L | ssh user@host "cat >> ~/.ssh/authorized_keys"
```

GitHub 测试（`-T` 避免 PTY 报错）：

```powershell
ssh -T git@github.com
# Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

首次连接弹 Pinentry 输入 passphrase，之后凭 agent 缓存（`default-cache-ttl-ssh 28800`，8 小时）免输。

## 排错工具箱（收藏备用）

| 症状 | 检查命令 | 说明 |
|------|----------|------|
| agent 无响应/行为异常 | `Get-Content %APPDATA%\gnupg\gpg-agent.log -Tail 30` | 先开 `debug 1024` + `log-file` |
| 不知道 agent 看到哪些 key | `gpg-connect-agent "keyinfo --ssh-list" /bye` | 列出 sshcontrol 中的条目 |
| 不知道谁占着 pipe | `Get-ChildItem \\.\pipe\ \| ? Name -match 'gpg\|openssh\|pageant'` | 杀光 gpg-agent 后 pipe 还在 = 第三方软件占用 |
| Windows 自带 agent 抢 pipe | `Get-Service ssh-agent` | 应 Stopped + Disabled |
| 私钥到底在不在 | `Get-ChildItem %APPDATA%\gnupg\private-keys-v1.d` | keygrip 对应的 `.key` 文件必须存在 |
| 文件内容有鬼 | `Format-Hex sshcontrol` | 看不可见字符、BOM、换行符 |

## 经验总结

1. **指纹（fingerprint）和 keygrip 是两个东西**。`gpg --with-keygrip` 输出里每个密钥有三行：密钥行、指纹行、`Keygrip = ` 行。sshcontrol、PGP 命令的 keygrip 参数都要用最后一行。
2. **sshcontrol 是脆弱的**：纯 ASCII、keygrip 独占一行、必须以换行符结尾、不要混入禁用行。推荐用 `Set-Content -Encoding Ascii` 生成，而不是手动编辑。
3. **gpg-agent 的很多错误是静默的**：key 加载失败只会跳过，不报错。`keyinfo` 和日志文件是唯一的窗口。
4. **`!` 前缀是禁用语法**，不是注释。注释用 `#`。
5. **Windows 下 SSH_AUTH_SOCK 必须是 `\\.\pipe\openssh-ssh-agent`**，并确保 Windows 的 `ssh-agent` 服务被禁用，否则两个 agent 抢同一个 pipe。
6. **Pinentry 弹窗失败/私钥操作卡住时**，检查 gpg-agent 是不是以管理员身份运行的（会以你的用户身份找不到钥匙串）。

最后：你的 `sec#` 表示主密钥私钥不在线（这是好实践），但请确保它在某个安全的地方有备份——2027-05-22 到期时，没有主密钥私钥就再也无法更新密钥了。
