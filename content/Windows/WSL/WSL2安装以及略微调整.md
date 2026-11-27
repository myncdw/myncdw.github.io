---
title: "WSL2安装以及略微调整"
date: 2026-08-25
draft: false
description: |
  包含一些常用的设置
  WSL已更新到3,本文内容可能已过时
tags:
  - Windows
  - WSL
---

# Why？

wsl是type1虚拟机，性能更好

且与宿主系统的集成做的非常好

# 安装

直接在PowerShell里`wsl`，会提示添加Windows功能。添加完毕后会要求重启

重启后

```powershell
# 列出可用
wsl --list --online

# 安装某个发行版
wsl --install <发行版名称>
```

*下文默认为Debian系，其余请根据实际修改*

改中文

```bash
sudo apt update

sudo apt install language-pack-zh-hans
sudo dpkg-reconfigure locales
```

# ssh连接

**这部分仅适用于另一台电脑想要连接本机wsl内的系统**

## 基础配置

首先改成mirrored网络，这一步建议在`WSL Settings`完成

然后安装`openssh-server`

```bash
sudo apt install openssh-server
```

## 密钥连接

修改配置`/etc/ssh/sshd_config`

```
# 修改端口。如果你的Windows上也有ssh的话猜需要修改
Port 2222

# 启用密钥认证
PubkeyAuthentication yes

# 禁用密码认证（前提是你已经上传了密钥）
PasswordAuthentication no

# 禁用交互式密码认证
KbdInteractiveAuthentication no
```

# 启动失败

如果`sudo ss -ltnp | grep -E ':(22|2222)\b'`没有输出

```bash
# 修改配置
sudo systemctl edit ssh.socket
```

填入

```yaml
[Socket]
ListenStream=
ListenStream=2222
```

重新加载

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

如果还是连不上，尝试跳板机

```
Host <Windows>
    HostName IP
    User <Windows用户>
    Port 22

Host wsl
    HostName 127.0.0.1
    User <wsl用户>
    Port 2222
    ProxyCommand ssh hp "wsl.exe -d <名称> --exec bash -lc 'nc %h %p'"
```

# 快照/备份

**这不是真正的快照**

1. 创建快照（导出系统）

先关闭 WSL 实例，然后导出 `.tar` 备份文件：

```PowerShell
wsl --shutdown
wsl --export Ubuntu C:\Programs\Projects\WSL\ubuntu.tar
```

2. 回滚恢复（导入系统）

当系统崩溃或需要还原时，先注销旧实例，再重新导入备份：

```PowerShell
wsl --unregister Ubuntu
wsl --import Ubuntu C:\Programs\Projects\WSL\Ubuntu C:\Programs\Projects\WSL\ubuntu.tar
```

> **注意：** 导入后默认会以 `root` 用户登录。如需恢复原用户名，可执行：  
>
> ```
> wsl -d ubuntu -u myncdw-hp
> ```

# 挪到其他位置

```PowerShell
# 先关闭
wsl --shutdown

# 挪
wsl --manage <发行版名称> --move <目标文件夹路径>
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
