---
title: "挂载FTP"
date: 2026-08-25
draft: false
description: |
  挂载FTP并设置开机自动挂载（群晖Nas / 路由器 / 其他FTP服务器）
tags:
  - Linux
  - 挂载
---

# Why？

FTP 简单通用，任何设备/软件都支持

适合在不需要本地缓存、临时访问的场景下使用（比如路由器FTP、老设备共享）

> 注意：FTP 是明文传输，密码会明文暴露，**仅建议在内网使用**，公网请用 SFTP/FTPS
>
> 多文件时 NAS 会发邮件说超过每秒20次更改

# 前置条件

需要安装`curlftpfs`（基于FUSE，把远程FTP挂载成本地目录）

```bash
sudo apt update
sudo apt install curlftpfs fuse
```

> 注意：内核原生不支持 FTP 文件系统，只能通过 FUSE 挂载，性能不如 NFS/SMB

## 创建凭据文件（推荐）

为了避免在命令里明文写密码，可以创建凭据文件

```bash
sudo mkdir -p /etc/curlftpfs
sudo nano /etc/curlftpfs/credentials
```

写入以下内容

```
user=你的用户名
pass=你的密码
```

然后设置权限，只允许root读取

```bash
sudo chmod 600 /etc/curlftpfs/credentials
```

## 配置fuse权限

当前用户需要能使用FUSE，把用户加入`fuse`组

```bash
sudo usermod -a -G fuse $USER
```

需要重新登录一次才生效

# NAS设置

控制面板 -> 文件服务 -> FTP；启用FTP服务

| 项目        | 说明                                   |
| ----------- | -------------------------------------- |
| 启用FTP     | 勾选，启用FTP（可同时启用SFTP）        |
| 端口        | 默认21，可以修改                      |
| 匿名访问    | 一般关闭，只有授权用户能访问           |
| TLS/SSL     | 可选，启用后更安全（FTPS）             |

控制面板 -> 共享文件夹 -> 权限 -> FTP，给用户分配对应文件夹的读写权限

# 挂载

## 临时挂载

先创建挂载点

```bash
sudo mkdir -p /mnt/ftp
```

手动挂载（把`IP`、`用户`、`密码`替换成实际的）

```bash
sudo curlftpfs -o user=用户名:密码 IP地址 /mnt/ftp
```

卸载

```bash
sudo umount /mnt/ftp
```

## 开机自动挂载

修改`/etc/fstab`即可

```bash
sudo nano /etc/fstab
```

在末尾添加

```fstab
IP地址 /mnt/ftp fuse.curlftpfs rw,user=用户名:密码,uid=1000,gid=1000,allow_other,_netdev,x-systemd.automount,nofail 0 0
```

> 注意：curlftpfs 的 fstab 写法是 `服务器 /挂载点 fuse.curlftpfs 参数`，不指定文件系统类型为`ftp`

## 使用凭据文件挂载

如果不想把密码写进 fstab，可以配合脚本读取凭据，或者直接写进fstab但给fstab加权限：

```bash
sudo chmod 600 /etc/fstab
```

# 关于参数

curlftpfs挂载可以指定很多参数，以下是常见的：

| 参数类别     | 参数名              | 例子                              | 说明                               |
| ------------ | ------------------- | --------------------------------- | ---------------------------------- |
| **认证方式** | `user`              | `user=用户名:密码`                | 用户名和密码，用`:`分隔            |
|              | `password`          | `password=密码`                   | 只指定密码（配合`user`）           |
|              | `anonymous`         | `anonymous`                       | 匿名登录                           |
| **连接模式** | `ssl`               | `ssl`                             | 启用TLS/SSL加密（FTPS）            |
|              | `ssl_verify`        | `ssl_verify`                      | 验证服务器证书（配合`ssl`）        |
| **性能优化** | `max_conns`         | `max_conns=8`                     | 并行连接数（提高多文件性能）       |
|              | `pbsz`              | `pbsz=4096`                       | 设置传输缓冲区大小                 |
| **用户权限** | `uid`               | `uid=1000`                        | 指定文件所有者UID                  |
|              | `gid`               | `gid=1000`                        | 指定文件所有者GID                  |
|              | `allow_other`       | `allow_other`                     | 允许其他用户访问挂载点（需/etc/fuse.conf配置） |
| **其他**     | `ro`                | `ro`                              | 只读挂载                           |
|              | `rw`                | `rw`                              | 可读写挂载                         |
|              | `nofail`            | `nofail`                          | 挂载失败不阻止系统启动             |
|              | `_netdev`           | `_netdev`                         | 网络就绪后再挂载                   |
|              | `x-systemd.automount` | `x-systemd.automount`           | 访问时才自动挂载（按需）           |

> 注意：如果`allow_other`不生效，需要在`/etc/fuse.conf`中取消`user_allow_other`的注释

## 常用的组合例子

**内网使用配置**（普通FTP，适合局域网）：

```
rw,user=用户名:密码,uid=1000,gid=1000,max_conns=8,_netdev,x-systemd.automount,nofail
```

**安全加密配置**（FTPS，适合需要加密的场景）：

```
rw,user=用户名:密码,ssl,ssl_verify,uid=1000,gid=1000,_netdev,nofail
```

**只读公共配置**（匿名只读，适合公开分享）：

```
ro,anonymous,allow_other,_netdev,nofail
```

具体选择哪些参数取决于你的**使用场景**、**网络环境**和**性能需求**

## 需要注意的问题

- **只能FUSE挂载**：FTP不是内核文件系统，性能比NFS/SMB差，小文件多时尤其明显
- **中文乱码**：FTP服务器端字符集不同时，文件名可能乱码
- **被动模式**：NAS在防火墙/路由器后面时，需要开启FTP被动模式（PASV）
- **群晖默认路径**：群晖FTP默认是共享文件夹根目录，`/volume1/BT`对应FTP的`/BT`

# 最后应用修改

```bash
sudo systemctl daemon-reload
sudo mount -a
```

如果是修改挂载点的话，需要在`sudo mount -a`之前取消挂载

```bash
sudo umount /mnt/ftp
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
