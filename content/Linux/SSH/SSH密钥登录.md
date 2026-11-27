---
title: "SSH密钥登录"
date: 2026-11-20
draft: false
description: |
  如何通过密钥登录
tags:
  - Linux
  - SSH
---

# Why？

安全且方便

# 生成密钥

如果已有，则跳过这一步

| 参数 | 说明                            | 常用示例/备注                                         |
| :--- | :------------------------------ | :---------------------------------------------------- |
| `-t` | 指定密钥类型                    | `-t ed25519`（推荐）；兼容旧系统可用 `-t rsa`         |
| `-b` | 指定密钥长度（位数）            | RSA 常用 `-b 4096`；Ed25519 固定长度，无需指定        |
| `-C` | 添加密钥注释，便于识别          | `-C "user@example.com"`                               |
| `-f` | 指定密钥文件保存路径/文件名     | `-f ~/.ssh/id_ed25519`                                |
| `-N` | 设置私钥密码短语                | `-N ""` 表示无密码；`-N "passphrase"` 设置密码        |
| `-a` | 指定 KDF 轮数，增强密码破解难度 | `-a 100`；默认通常为 16                               |
| `-q` | 静默模式，减少输出              | `ssh-keygen -q -t ed25519 -f ~/.ssh/id_ed25519 -N ""` |
| `-p` | 修改已有私钥的密码短语          | `ssh-keygen -p -f ~/.ssh/id_ed25519`                  |
| `-l` | 查看公钥指纹                    | `ssh-keygen -l -f ~/.ssh/id_ed25519.pub`              |
| `-y` | 从私钥提取公钥并输出            | `ssh-keygen -y -f ~/.ssh/id_ed25519`                  |
| `-c` | 修改密钥注释                    | `ssh-keygen -c -C "new comment" -f ~/.ssh/id_ed25519` |
| `-m` | 指定密钥保存格式，兼容旧系统    | `-m PEM`；一般新系统无需指定                          |

一般情况下，用`ssh-keygen -t ed225519`就足够了

执行后会提示`Enter file in which to save the key`，直接enter就会保存到默认路径`~/.ssh`

然后会提示输入密码短语`Enter passphrase (empty for no passphrase)`，可以跳过

输入密码短语会增强安全性，但是在后续使用的时候需要输入密码

如果懒得按2次回车，可以`ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N ""`

如果你后悔自己没有设置过密码短语，或者想要修改，可以用`ssh-keygen -p -f ~/.ssh/id_ed25519`

# 确认目录权限

通常情况下是不需要的，ssh-keygen会自己调整目录、文件权限。不过你可以手动调整为更严格的限制

**注意：过于开放的权限不仅危险，且会被拒绝**

这是一个更严格的示例

```bash
drwx------  2 myncdw myncdw 4096 11月18日 18:39 .
drwx------ 33 myncdw myncdw 4096 11月20日 10:38 ..
-rw-------  1 myncdw myncdw  511 11月18日 18:08 config
-rw-------  1 myncdw myncdw  464 11月20日 10:36 id_ed25519
-rw-r--r--  1 myncdw myncdw  101  8月23日 17:25 id_ed25519.pub
-rw-------  1 myncdw myncdw 5396 11月18日 18:37 known_hosts
```

`id_ed25519.pub`可以不用`600`，因为公钥本就是要分发的，除非不想被其他用户看到

# 上传公钥

## ssh-copy-id

推荐使用`ssh-copy-id user@server_ip`

如果你的公钥不在默认位置，则使用`ssh-copy-id -i PATH/id_ed25519.pub user@server_ip`

如果目标不是`22`端口，可以使用`-p PORT`指定端口

## 备用

如果没有`ssh-copy-id`，可以使用`cat`或`type`(Windows PowerShell)

```bash
cat ~/.ssh/id_ed25519.pub | ssh -p PORT user@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Windows(PowerShell)

```powershell
type "$HOME\.ssh\id_ed25519.pub" | ssh -p PORT user@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**⚠️注意，手动上传时需要确保目录权限正确。错误的权限设置会被拒绝⚠️**

首先登录到远程主机，并检查权限设置

- `~/.ssh`的权限建议设置为`700`
- `~/.ssh/authorized_keys`的权限应为`600`

# 开启密钥登录并关闭密码登录

一般都会自动开启，不过建议在配置文件里手动确认

首先可以通过`ssh -o PreferredAuthentications=none user@server_ip`的方式来查看接收什么登录

**确保当前已经登录了目标主机**

编辑配置文件

```bash
sudo nano /etc/ssh/sshd_config
```

找到`PubkeyAuthentication`，设置为`yes`

确认无误后，重启ssh服务

```bash
sudo systemctl restart sshd
```

**⚠️新开一个terminal，尝试密钥登录⚠️**

```bash
ssh -o PreferredAuthentications=publickey user@server_ip
```

**确认能正常登录后，再关闭密码登录：**

编辑配置文件

```bash
sudo nano /etc/ssh/sshd_config
```

找到`PasswordAuthentication`，设置为`no`

确认无误后，重启ssh服务

```bash
sudo systemctl restart sshd
```

# 设置别名

可以给`user@server_ip`设置一个别名，更方便使用

编辑`~/.ssh/config`

比如说，目标主机是`user123@192.168.1.100`，ssh端口是`12345`，是一台nas

那么对应的配置则是：

```text
Host nas
    HostName 192.168.1.100
    User user123
    Port 12345
```

`Host nas`中的`nas`就是别名，可以随意修改

后续使用`ssh nas`就可以连接了

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
