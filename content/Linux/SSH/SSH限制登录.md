---
title: "SSH限制登录"
date: 2026-12-08
draft: false
description: |
  如何通过用户名和来源IP限制SSH登录
tags:
  - Linux
  - SSH
---

# Why？

增强安全性

# 限制来源IP和用户名

在服务器上创建文件

```bash
sudo nano /etc/ssh/sshd_config.d/10-allowlist.conf
```

## 白名单

```
# 只允许指定用户登录（不限制来源 IP）
AllowUsers user1

# 只允许指定用户从指定 IP 登录
AllowUsers user1@192.168.1.100

# 只允许任意用户从指定 IP 登录
AllowUsers *@192.168.1.100

# 允许同一用户从两个网段登录
AllowUsers user1@192.168.1.0/24 user1@192.168.2.0/24
```

拒绝除了`user1@192.168.1.100`以外的所有登录请求，使用`AllowUsers user1@192.168.1.100`即可

`AllowUsers`是允许名单，未匹配的登录请求默认全部拒绝，因此不需要额外添加`DenyUsers *`

而且黑名单规则优先级高于白名单，混用反而容易造成配置冲突

AllowUsers myncdw@192.168.31.162

## 黑名单

```
# 禁止指定用户登录
DenyUsers user1 user2

# 禁止指定用户从指定 IP 登录
DenyUsers user1@192.168.1.100

# 禁止所有用户从指定 IP 登录
DenyUsers *@192.168.1.100

# 禁止所有用户从指定网段登录
DenyUsers *@192.168.1.0/24
```

---

```bash
sudo sshd -t
sudo systemctl reload ssh
```

# Windows服务器

如果是Windows服务器，则编辑`C:\ProgramData\ssh\sshd_config`，需要管理员权限

写法基础完全一样

区别是Windows的域账户

```
# 本地用户
AllowUsers localuser@192.168.1.100

# Active Directory 域账户
AllowUsers contoso\admin@192.168.1.100
DenyUsers contoso\admin@192.168.1.100
```

Windows OpenSSH要求账户名称采用小写形式，域账户使用`domain_short_name\user_name`格式

---

应用配置

```powershell
sshd -t
Restart-Service sshd
```

## 使用Dropbear而非OpenSSH的发行版

推荐使用防火墙

# 注意事项

- `DenyUsers`的优先级高于`AllowUsers`，只要被黑名单禁止，就无法登录
- `DenyGroups`同样优先于`AllowGroups`
- `DenyUsers`和`DenyGroups`限制的是SSH登录权限，并不阻止客户端连接SSH端口。如果需要直接阻断来源IP，仍然需要配置防火墙

优先级是：

```
DenyUsers
    ↓
AllowUsers
    ↓
DenyGroups
    ↓
AllowGroups
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
