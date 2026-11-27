---
title: "挂载SFTP"
date: 2026-08-25
draft: false
description: |
  挂载SFTP并设置开机自动挂载（群晖Nas / 路由器 / 其他SSH服务器）
tags:
  - Linux
  - 挂载
---

# Why？

SFTP 基于 SSH，**加密传输**，公网使用安全

和 FTP 相比没有明文暴露密码的问题，兼容性也很好（Linux 自带 sshfs）

> 注意：SFTP 也是通过 FUSE 挂载，性能不如 NFS/SMB
>
> 多文件时 NAS 会发邮件说超过每秒20次更改

# 前置条件

需要安装`sshfs`

```bash
sudo apt update
sudo apt install sshfs fuse
```

> 注意：内核原生不支持 SFTP 文件系统，只能通过 FUSE 挂载

## 配置fuse权限

当前用户需要能使用FUSE，把用户加入`fuse`组

```bash
sudo usermod -a -G fuse $USER
```

需要重新登录一次才生效

## 配置SSH免密（推荐）

为了不用每次输入密码，先配置SSH密钥

```bash
ssh-keygen -t ed25519
ssh-copy-id -p 端口 用户名@地址
```

测试免密登录

```bash
ssh -p 端口 用户名@IP地址
```

不需要密码能登录就说明配置成功

# NAS设置

控制面板 -> 终端机和SNMP -> 启用SSH功能

控制面板 -> 文件服务 -> FTP -> 勾选启用SFTP（群晖的SFTP走SSH端口）

| 项目        | 说明                                    |
| ----------- | --------------------------------------- |
| 启用SSH     | 控制面板 -> 终端机 -> 启用SSH功能        |
| 端口        | SSH默认22，SFTP共用同一个端口            |
| 启用SFTP    | 文件服务 -> FTP -> 勾选启用SFTP          |
| 权限        | 共享文件夹 -> 权限 -> SSH 给用户读写权限  |

# 挂载

## 临时挂载

先创建挂载点

```bash
sudo mkdir -p /mnt/sftp
```

手动挂载（把`用户`、`IP`替换成实际的）

```bash
sudo sshfs 用户名@IP地址:/volume1/BT /mnt/sftp
```

> 群晖SFTP默认路径是共享文件夹根目录，`/volume1/BT` 对应FTP/SFTP里的`/BT`

卸载

```bash
sudo umount /mnt/sftp
```

## 开机自动挂载

修改`/etc/fstab`即可

```bash
sudo nano /etc/fstab
```

在末尾添加

```fstab
用户名@IP地址:/volume1/BT /mnt/sftp fuse.sshfs rw,uid=1000,gid=1000,_netdev,x-systemd.automount,nofail,IdentityFile=/home/用户名/.ssh/id_ed25519 0 0
```

> 注意：sshfs 的 fstab 写法是 `用户@服务器:远程路径 /挂载点 fuse.sshfs 参数`，和 NFS 的格式不同
>
> 建议把SSH密钥路径 `IdentityFile` 写进 fstab，避免开机挂载时无法输入密码

# 关于参数

sshfs挂载可以指定很多参数，以下是常见的：

| 参数类别     | 参数名                | 例子                              | 说明                               |
| ------------ | --------------------- | --------------------------------- | ---------------------------------- |
| **认证方式** | `IdentityFile`        | `IdentityFile=~/.ssh/id_ed25519`  | 指定SSH私钥文件                    |
|              | `password_stdin`      | `password_stdin`                  | 从标准输入读密码（不推荐）         |
|              | `ServerAliveInterval` | `ServerAliveInterval=15`          | 心跳间隔（秒），防止连接断开       |
|              | `Port`                | `Port=2222`                       | SSH端口（非默认22时用）            |
| **性能优化** | `cache=yes`           | `cache=yes`                       | 开启内核缓存（性能更好）           |
|              | `compression`         | `compression=yes`                 | 启用压缩（慢网络下有效）           |
|              | `large_read`          | `large_read`                      | 大块读取（默认开启）               |
|              | `max_conns`           | `max_conns=8`                     | 并行连接数（提高多文件性能）       |
|              | `reconnect`           | `reconnect`                       | 断线自动重连                       |
| **用户权限** | `uid`                 | `uid=1000`                        | 指定文件所有者UID                  |
|              | `gid`                 | `gid=1000`                        | 指定文件所有者GID                  |
|              | `allow_other`         | `allow_other`                     | 允许其他用户访问挂载点（需/etc/fuse.conf配置） |
| **其他**     | `ro`                  | `ro`                              | 只读挂载                           |
|              | `rw`                  | `rw`                              | 可读写挂载                         |
|              | `nofail`              | `nofail`                          | 挂载失败不阻止系统启动             |
|              | `_netdev`             | `_netdev`                         | 网络就绪后再挂载                   |
|              | `x-systemd.automount` | `x-systemd.automount`             | 访问时才自动挂载（按需）           |
|              | `x-systemd.mount-timeout` | `x-systemd.mount-timeout=30s`  | systemd挂载超时                    |

> 注意：如果`allow_other`不生效，需要在`/etc/fuse.conf`中取消`user_allow_other`的注释

## 常用的组合例子

**高性能配置**（适合BT、视频等大文件）：

```
rw,uid=1000,gid=1000,reconnect,ServerAliveInterval=15,cache=yes,max_conns=8,_netdev,x-systemd.automount,nofail,IdentityFile=/home/用户名/.ssh/id_ed25519
```

**稳定可靠配置**（适合数据库、系统文件）：

```
rw,uid=1000,gid=1000,reconnect,ServerAliveInterval=15,_netdev,nofail,IdentityFile=/home/用户名/.ssh/id_ed25519
```

**只读安全配置**（适合只查看）：

```
ro,uid=1000,gid=1000,reconnect,allow_other,_netdev,nofail,IdentityFile=/home/用户名/.ssh/id_ed25519
```

具体选择哪些参数取决于你的**使用场景**、**网络环境**和**性能需求**

## 需要注意的问题

- **只能FUSE挂载**：SFTP 不是内核文件系统，性能比 NFS/SMB 差，小文件多时尤其明显
- **多文件警告**：SFTP多文件操作时，群晖会发邮件说超过每秒20次更改（NFS没这问题）
- **SSH端口非默认**：如果SSH端口不是22，记得在 fstab 里加 `Port=2222`
- **改SSH端口后**：`ssh-copy-id` 也要加 `-p 端口` 参数
- **群晖SSH端口**：默认22，可以在控制面板 -> 终端机 里修改

# 最后应用修改

```bash
sudo systemctl daemon-reload
sudo mount -a
```

如果是修改挂载点的话，需要在`sudo mount -a`之前取消挂载

```bash
sudo umount /mnt/sftp
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
