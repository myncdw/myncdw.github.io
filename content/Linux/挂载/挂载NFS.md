---
title: "挂载NFS"
date: 2026-08-25
draft: false
description: |
  挂载NFS并设置开机自动挂载（群晖Nas）
tags:
  - Linux
  - 挂载
---

# Why？

主要是因为SFTP和SMB多文件的时候Nas会发邮件说超过了每秒20次更改

再加上NFS性能好

# 前置条件

需要安装`nfs-common`

```bash
sudo apt update
sudo apt install nfs-common
```

# NAS设置

控制面板 -> 文件服务 -> NFS；启用，最大4.1

控制面板 -> 共享文件夹

选择需要共享的文件夹，上方`编辑`，NFS权限

| 项目      | IP             | 权限        | Squash   | 安全性 | 启用异步 | 允许非特权     | 允许已装载子文件夹 |
| --------- | -------------- | ----------- | -------- | ------ | -------- | -------------- | ------------------ |
| 备注/名字 | 从哪台电脑访问 | 只读/可读写 | 映射用户 | sys    | ✅        | 大于1024的端口 | 一般不需要         |


# 挂载

修改`/etc/fstab`即可

```bash
sudo nano /etc/fstab
```

在末尾添加

```fstab
<IP地址>:/volume1/BT /mnt/BT nfs rw,hard,noatime,nconnect=8,_netdev,x-systemd.automount,nofail 0 0
```

## 关于参数

NFS挂载还有很多可以指定的参数，以下是常见的：

| 参数类别     | 参数名                    | 例子                           | 说明                               |
| ------------ | ------------------------- | ------------------------------ | ---------------------------------- |
| **连接模式** | `proto`                   | `proto=tcp`、`proto=udp`       | 指定传输协议（TCP更可靠，UDP更快） |
|              | `vers`                    | `vers=3`、`vers=4`、`vers=4.1` | NFS版本（4.x更新，性能更好）       |
| **性能优化** | `rsize`                   | `rsize=8192`                   | 读取块大小（字节）                 |
|              | `wsize`                   | `wsize=8192`                   | 写入块大小（字节）                 |
|              | `actimeo`                 | `actimeo=60`                   | 属性缓存时间（秒）                 |
|              | `noac`                    | `noac`                         | 禁用所有缓存                       |
| **故障恢复** | `soft`                    | `soft`                         | 网络故障时快速失败（默认）         |
|              | `hard`                    | `hard`                         | 网络故障时无限重试                 |
|              | `timeo`                   | `timeo=30`                     | 超时时间（十分之一秒，30=3秒）     |
|              | `retrans`                 | `retrans=3`                    | 重试次数                           |
|              | `retry`                   | `retry=5`                      | 挂载重试次数                       |
| **用户权限** | `uid`                     | `uid=1000`                     | 指定文件所有者UID                  |
|              | `gid`                     | `gid=1000`                     | 指定文件所有者GID                  |
|              | `sec`                     | `sec=sys`、`sec=krb5`          | 安全认证方式                       |
| **同步**     | `sync`                    | `sync`                         | 同步写入（安全但慢）               |
|              | `async`                   | `async`                        | 异步写入（快但不安全）             |
| **锁定**     | `nolock`                  | `nolock`                       | 禁用文件锁                         |
|              | `lock`                    | `lock`                         | 启用文件锁                         |
| **其他**     | `bg`                      | `bg`                           | 后台挂载失败时重试                 |
|              | `fg`                      | `fg`                           | 前台挂载（默认，失败则阻塞）       |
|              | `nofail`                  | `nofail`                       | 挂载失败不阻止系统启动             |
|              | `x-systemd.mount-timeout` | `x-systemd.mount-timeout=30s`  | systemd挂载超时                    |
|              | `noatime`                 | `noatime`                      | 不更新访问时间                     |
|              | `nodiratime`              | `nodiratime`                   | 不更新目录访问时间                 |

## 常用的组合例子

**高性能配置**（适合BT、视频等大文件）：

```
rw,hard,noatime,nconnect=8,rsize=131072,wsize=131072,proto=tcp,vers=4.1
```

**稳定可靠配置**（适合数据库、系统文件）：
```
rw,hard,timeo=30,retrans=3,sync,sec=krb5
```

**低网络延迟环保**（适合不稳定网络）：
```
rw,soft,timeo=10,retrans=2,bg,nofail
```

具体选择哪些参数取决于你的**使用场景**、**网络环境**和**性能需求**

## 需要注意USB的问题

USB外接的硬盘**不在volume1下**，路径要改成`/volumeUSB1/usbshare`

```fstab
<IP地址>:/volumeUSB1/usbshare /mnt/usbshare1 nfs rw,hard,noatime,nconnect=8,_netdev,x-systemd.automount,nofail 0 0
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
