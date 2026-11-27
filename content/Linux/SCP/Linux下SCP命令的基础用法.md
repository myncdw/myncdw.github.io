---
title: "Linux下SCP命令的基础用法"
date: 2026-10-16
draft: false
description: |
  SCP（Secure Copy）用于在本地与远程 Linux 主机之间安全地复制文件和目录，通常通过 SSH 进行连接与认证。
tags:
  - Linux
  - SCP
---

# Why？

在 Linux 环境中，经常需要在不同机器之间传输配置文件、日志、脚本或其他文件。使用 SCP 无需额外部署文件传输服务，只要远程主机支持 SSH 即可。

# 基本语法

```
scp [选项] 源路径 目标路径
```

常见路径格式：

- 本地路径：`/home/user/file.txt`
- 远程路径：`user@192.168.1.100:/home/user/file.txt`

其中，`user` 是远程主机的用户名，`192.168.1.100` 是远程主机的 IP 地址。

# 从本地复制到远程主机

```
scp file.txt user@192.168.1.100:/home/user/
```

将当前目录下的 `file.txt` 上传到远程主机的 `/home/user/` 目录。

指定本地文件的完整路径也可以：

```
scp /home/user/file.txt user@192.168.1.100:/home/user/
```

# 从远程主机复制到本地

```
scp user@192.168.1.100:/home/user/file.txt ./
```

将远程主机上的 `file.txt` 下载到当前目录。

也可以指定本地目标路径：

```
scp user@192.168.1.100:/home/user/file.txt /home/user/Downloads/
```

# 复制整个目录

使用 `-r` 选项递归复制目录及其内容。

上传目录：

```
scp -r ./mydir user@192.168.1.100:/home/user/
```

下载目录：

```
scp -r user@192.168.1.100:/home/user/mydir ./
```

# 指定 SSH 端口

默认情况下，SCP 使用 SSH 的 22 端口。

如果远程主机使用其他端口，例如 `2222`，可以使用 `-P` 指定端口：

```
scp -P 2222 file.txt user@192.168.1.100:/home/user/
```

**注意：** 这里是大写字母 `P`，不是小写 `p`。

# 常用选项

| 选项          | 作用                           |
| ----------- | ---------------------------- |
| `-r`        | 递归复制目录及其内容                   |
| `-P PORT`   | 指定 SSH 服务端口（大写 `P`）          |
| `-i FILE`   | 指定 SSH 身份验证私钥文件              |
| `-p`        | 保留源文件的修改时间、访问时间和权限位          |
| `-v`        | 显示详细的连接及传输调试信息               |
| `-C`        | 启用压缩传输，减少网络传输的数据量            |
| `-q`        | 安静模式，减少进度及诊断信息输出             |
| `-J HOST`   | 通过指定的跳板机连接目标主机（ProxyJump）    |
| `-4`        | 强制使用 IPv4 连接                 |
| `-6`        | 强制使用 IPv6 连接                 |
| `-l LIMIT`  | 限制传输带宽，单位为 Kbit/s            |
| `-F FILE`   | 指定 SSH 客户端配置文件               |
| `-o OPTION` | 传递 SSH 客户端配置选项               |
| `-B`        | 批处理模式，禁止交互式输入密码或口令           |
| `-3`        | 通过本地计算机中转两台远程主机之间的文件传输       |
| `-O`        | 强制使用传统 SCP 协议，而不是默认的 SFTP 协议 |

指定私钥文件的示例：

```
scp -i ~/.ssh/id_ed25519 file.txt user@192.168.1.100:/home/user/
```

# 使用时的注意事项

- **身份认证：** 如果没有配置 SSH 密钥认证，通常需要输入远程主机的用户密码；使用密钥认证时，需要确保指定的私钥可用。
- **远程目录：** 目标目录通常需要事先存在，并且当前远程用户必须具有相应的写入权限。
- **路径中的空格：** 建议使用引号包裹路径，例如 `scp "my file.txt" user@192.168.1.100:/home/user/`。
- **协议兼容性：** OpenSSH 9.0 及之后版本的 SCP 默认使用 SFTP 协议进行传输。遇到只支持旧版 SCP 协议的服务器时，可以尝试 `-O` 选项。

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
