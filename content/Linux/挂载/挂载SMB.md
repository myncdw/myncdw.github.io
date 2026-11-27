---
title: "挂载SMB"
date: 2026-08-25
draft: false
description: |
  挂载SMB并设置开机自动挂载（群晖Nas / 路由器 / 其他NAS）
tags:
  - Linux
  - 挂载
---

# Why？

SMB（CIFS）兼容性最好，Windows / macOS / Linux 都能直接访问

主要用来挂载群晖NAS的共享文件夹，多用户、跨平台共享最方便

> 多文件时 NAS 会发邮件说超过每秒20次更改

# 前置条件

需要安装`cifs-utils`

```bash
sudo apt update
sudo apt install cifs-utils
```

## 创建凭据文件（推荐）

为了不在`/etc/fstab`里明文写密码，先创建凭据文件

```bash
sudo mkdir -p /etc/samba
sudo nano /etc/samba/credentials
```

写入以下内容

```
username=你的用户名
password=你的密码
domain=WORKGROUP
```

然后设置权限，只允许root读取

```bash
sudo chmod 600 /etc/samba/credentials
```

> 注意：domain 一般填 `WORKGROUP`，如果 NAS 有独立域则填对应域名

# NAS设置

控制面板 -> 文件服务 -> SMB/高级设置；启用SMB服务，协议最低`SMB2`（不要开SMB1，有安全风险）

控制面板 -> 共享文件夹

选择需要共享的文件夹，上方`编辑`，权限 -> Windows (SMB) 访问

| 项目      | 说明                                  |
| --------- | ------------------------------------- |
| 用户/组   | 授予访问权限的用户                    |
| 权限      | 可读写 / 只读                         |
| 启用回收站 | 删除文件先进回收站（可选）            |

# 挂载

修改`/etc/fstab`即可

```bash
sudo nano /etc/fstab
```

在末尾添加

```fstab
//<IP地址>/BT /mnt/BT cifs credentials=/etc/samba/credentials,iocharset=utf8,uid=1000,gid=1000,file_mode=0775,dir_mode=0775,_netdev,x-systemd.automount,nofail 0 0
```

> 注意：SMB 的共享路径写法是 `//服务器/共享名`，而不是 NFS 的 `服务器:/路径`

## 关于参数

SMB挂载还有很多可以指定的参数，以下是常见的：

| 参数类别     | 参数名              | 例子                              | 说明                               |
| ------------ | ------------------- | --------------------------------- | ---------------------------------- |
| **认证方式** | `username`          | `username=myncdw`                 | 用户名（建议用credentials文件）    |
|              | `password`          | `password=123456`                 | 密码（建议用credentials文件）      |
|              | `credentials`       | `credentials=/etc/samba/credentials` | 从文件读取凭据（更安全）        |
|              | `domain`            | `domain=WORKGROUP`                | 工作组/域                          |
|              | `sec`               | `sec=ntlmssp`、`sec=krb5`         | 安全认证方式（默认ntlmssp）        |
| **版本协议** | `vers`              | `vers=3.0`、`vers=2.0`            | SMB协议版本（3.0性能更好）         |
| **性能优化** | `rsize`             | `rsize=65536`                     | 读取缓冲大小（字节）               |
|              | `wsize`             | `wsize=65536`                     | 写入缓冲大小（字节）               |
|              | `cache`             | `cache=loose`、`cache=none`       | 缓存模式（loose性能最好）          |
|              | `noatime`           | `noatime`                         | 不更新访问时间                     |
| **用户权限** | `uid`               | `uid=1000`                        | 指定文件所有者UID                  |
|              | `gid`               | `gid=1000`                        | 指定文件所有者GID                  |
|              | `file_mode`         | `file_mode=0775`                  | 文件权限                           |
|              | `dir_mode`          | `dir_mode=0775`                   | 目录权限                           |
|              | `noperm`            | `noperm`                          | 跳过客户端权限检查（NAS端控制）    |
| **字符集**   | `iocharset`         | `iocharset=utf8`                  | 文件名字符集（中文文件名必需）     |
|              | `codepage`          | `codepage=cp936`                  | 服务器端字符集（旧设备用cp936）    |
| **其他**     | `noexec`            | `noexec`                          | 禁止执行可执行文件（安全）         |
|              | `nounix`            | `nounix`                          | 禁用UNIX扩展（兼容性）             |
|              | `nofail`            | `nofail`                          | 挂载失败不阻止系统启动             |
|              | `_netdev`           | `_netdev`                         | 网络就绪后再挂载                   |
|              | `x-systemd.automount` | `x-systemd.automount`           | 访问时才自动挂载（按需）           |
|              | `x-systemd.mount-timeout` | `x-systemd.mount-timeout=30s` | systemd挂载超时                    |

## 常用的组合例子

**高性能配置**（适合BT、视频等大文件）：

```
//<IP地址>/BT /mnt/BT cifs credentials=/etc/samba/credentials,vers=3.0,rsize=65536,wsize=65536,cache=loose,iocharset=utf8,uid=1000,gid=1000,file_mode=0775,dir_mode=0775,_netdev,x-systemd.automount,nofail 0 0
```

**稳定可靠配置**（适合数据库、系统文件）：

```
//<IP地址>/backup /mnt/backup cifs credentials=/etc/samba/credentials,vers=3.0,sec=ntlmssp,iocharset=utf8,noperm,_netdev,nofail 0 0
```

**只读安全配置**（适合共享给公共机器）：

```
//<IP地址>/public /mnt/public cifs guest,vers=2.0,ro,noexec,iocharset=utf8,_netdev,nofail 0 0
```

具体选择哪些参数取决于你的**使用场景**、**网络环境**和**性能需求**

## 需要注意的问题

- **中文乱码**：记得加 `iocharset=utf8`，老设备服务端可能是 `cp936`
- **权限不对**：用 `uid=1000,gid=1000,file_mode=0775,dir_mode=0775` 强制指定
- **开机卡住**：加 `nofail,_netdev` 避免NAS没开机时卡住系统启动
- **群晖默认隐藏共享**：群晖共享名后面加`$`的是隐藏共享，如 `//IP/backup$`
- **USB外接硬盘**：群晖的USB硬盘共享名一般是 `usbshare`、`usbshare1` 等

```fstab
//<IP地址>/usbshare /mnt/usbshare1 cifs credentials=/etc/samba/credentials,iocharset=utf8,uid=1000,gid=1000,file_mode=0775,dir_mode=0775,_netdev,x-systemd.automount,nofail 0 0
```

# 最后应用修改

```bash
sudo systemctl daemon-reload
sudo mount -a
```

如果是修改挂载点的话，需要在`sudo mount -a`之前取消挂载

```bash
sudo umount /mnt/BT
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
