---
title: "SSH密钥登录"
date: 2026-11-20
lastmod: 2026-12-08
draft: false
description: |
  创建密钥、上传密钥，最后密钥登录
tags:
  - Linux
  - SSH
---

# Why？

安全且方便

# 生成密钥

如果已有，则跳过这一步

| 参数 | 说明                            | 常用示例/备注                                                |
| :--- | :------------------------------ | :----------------------------------------------------------- |
| `-t` | 指定密钥类型                    | 新版默认 `ecdsa`(P-384)；也可用`ed25519`或`rsa`，`rsa`兼容性好 |
| `-b` | 指定密钥长度(位数)              | RSA常用` 4096`；ECDSA 可选256/384/521，新版默认384；Ed25519无需指定 |
| `-C` | 添加密钥注释，便于识别          | `-C "user@example.com"`                                      |
| `-f` | 指定密钥文件保存路径/文件名     | `-f ~/.ssh/id_ecdsa`                                         |
| `-N` | 设置私钥密码短语                | `-N ""` 表示无密码；`-N "passphrase"` 设置密码               |
| `-a` | 指定 KDF 轮数，增强密码破解难度 | `-a 100`；默认为 32(10.6起)                                  |
| `-q` | 静默模式，减少输出              | `ssh-keygen -q -t ed25519 -f ~/.ssh/id_scdsa -N ""`          |
| `-p` | 修改已有私钥的密码短语          | `ssh-keygen -p -f ~/.ssh/id_scdsa`                           |
| `-l` | 查看公钥指纹                    | `ssh-keygen -l -f ~/.ssh/id_scdsa.pub`                       |
| `-y` | 从私钥提取公钥并输出            | `ssh-keygen -y -f ~/.ssh/id_scdsa`                           |
| `-c` | 修改密钥注释                    | `ssh-keygen -c -C "new comment" -f ~/.ssh/id_scdsa`          |
| `-m` | 指定密钥保存格式，兼容旧系统    | `-m PEM`；一般新系统无需指定                                 |

> **注意：OpenSSH 已更换默认密钥类型**
>
> OpenSSH 上游已于`2026年12月`把`ssh-keygen`的默认密钥类型从`Ed25519`换成`ECDSA(NIST P-384)`
> 直接运行`ssh-keygen`会生成`384位的ECDSA密钥`，默认保存为 `~/.ssh/id_ecdsa`
> 该改动将随 10.6 之后的下一个版本发布；截至 10.6(包括目前各发行版的稳定版)，默认仍是Ed25519`~/.ssh/id_ed25519`
> 一般情况下，直接`ssh-keygen`使用默认的`ECDSA P-384`就足够了；如果偏好更短、更快的密钥，也可以显式指定`ssh-keygen -t ed25519`，如果需要在旧设备上登录，建议使用`ssh-keygen -t ed25519`

执行后会提示`Enter file in which to save the key`，直接enter就会保存到默认路径`~/.ssh`

然后会提示输入密码短语`Enter passphrase (empty for no passphrase)`，可以跳过

输入密码短语会增强安全性，但是在后续使用的时候需要输入密码

如果懒得按2次回车，可以`ssh-keygen -t ecdsa -f ~/.ssh/id_ecdsa -N ""`

如果你后悔自己没有设置过密码短语，或者想要修改，可以用`ssh-keygen -p -f ~/.ssh/id_ecdsa`

# 关于后量子(PQC)

*当前兼容性不高，建议及时关注*

SSH连接的机密性依赖密钥协商(KEX)

量子计算机一旦出现，现在被录下的流量就可能被"先存储、后解密"(store now, decrypt later)，所以 OpenSSH 已经默认使用后量子混合密钥协商：

- 自 9.0(2022)起默认 `sntrup761x25519-sha512`
- 自 10.0(2025)起默认 `mlkem768x25519-sha256`(RFC 10042，更快)
- 自 10.1 起，如果协商到非后量子 KEX，客户端会打印警告：

```text
WARNING: connection is not using a post-quantum key exchange algorithm.
This session may be vulnerable to "store now, decrypt later" attacks.
```

看到这个警告说明**服务端**太旧(低于 9.0，或 KEX 被手动限制)，升级服务端即可消除；实在无法升级，可以在 `~/.ssh/config` 里对特定主机关闭该警告：

```text
Match host old-server.example.com
    WarnWeakCrypto no-pq-kex
```

**仅在客户端本身已支持`WarnWeakCrypto`时使用**，如果客户端版本较旧，应先升级客户端，而不是直接写这个配置

---

这些混合算法同时结合了后量子算法与经典算法(如ML-KEM+x25519)，即使后量子部分将来被攻破，整体也不弱于原先的经典算法

签名(也就是本文的登录密钥)同样会被量子计算机威胁，但不存在"先存储、后解密"的紧迫性，只需在量子计算机真正可用前逐步淘汰经典密钥

OpenSSH的对应方案：

- 10.4(2026-07)实验性引入`ML-DSA 44 + Ed25519`混合签名
- 10.6(2026-10)起默认启用`ssh-mldsa44-ed25519`，可用`ssh-keygen -t mldsa44-ed25519`生成(10.4 实验期生成的旧密钥因算法名变更需重新生成)
- 开发版又加入了 `mldsa87-p384`(ML-DSA 87 + ECDSA P-384)，尚未默认启用

注意：

- 10.4 引入的是**预览格式**：`ssh-mldsa44-ed25519@openssh.com`(带`@openssh.com`后缀)

- 10.6 **弃用了预览格式**，只支持最终格式：`ssh-mldsa44-ed25519`(不带后缀)

目前日常使用`ECDSA/Ed25519`密钥登录完全没有问题；如果两端都是较新的OpenSSH，也可以直接生成`PQC`签名密钥

注意：`PQC`签名密钥较大(公钥/签名都更长)，且**旧版OpenSSH不兼容**这些类型，混用环境请先确认两端版本

## 确认本机支持情况

```bash
# 查看 OpenSSH 版本
ssh -V

# 查看 OpenSSL 版本
openssl version

# 查看OpenSSH支持的PQC密钥交换算法
ssh -Q kex | grep -Ei 'mlkem|sntrup'

# 查看OpenSSH支持的PQC签名算法
ssh -Q key-sig | grep -Ei 'mldsa|slh'
```

主要查看是否有如下内容：

| 输出                                 | 含义                         |
| ------------------------------------ | ---------------------------- |
| `mlkem768x25519-sha256`              | 支持`ML-KEM`混合密钥交换     |
| `sntrup761x25519-sha512@openssh.com` | 支持另一种后量子混合密钥交换 |
| `ssh-mldsa44-ed25519`                | 支持`ML-DSA/Ed25519`混合签名 |

**注意：密钥交换和数字签名是两回事，支持 ML-KEM 不代表支持 ML-DSA**

再检查`OpenSSL`

```bash
# 查看TLS 1.3支持的密钥交换组
openssl list -tls1_3 -tls-groups | grep -i mlkem

# 查看支持的KEM算法
openssl list -kem-algorithms | grep -i mlkem

# 检查OpenSSL的后量子签名
openssl list -signature-algorithms |
  grep -Ei 'ML-DSA|SLH-DSA|MLDSA|SLH'
```

重点关注`X25519MLKEM768`和`ML-KEM-768`，基本上只要有内容就行

## 确认服务器支持情况

```bash
# 查看 OpenSSH 版本
ssh -V

# 查看 OpenSSL 版本
openssl version

# 查看实际生效的密钥交换算法列表
sudo sshd -T | grep -i '^kexalgorithms'
```

主要靠是否包含`mlkem768x25519-sha256`

### 若使用Dropbear(例如OpenWrt)

```bash
# 系统信息
ubus call system board

# Dropbear版本
dropbear -V 2>&1

# 相关组件
apk list -I | grep -Ei 'dropbear|openssl|wolfssl|mbedtls|libustream|curl'
```

2025.87之后的版本加入了两种后量子混合密钥交换：

- `sntrup761x25519-sha512`
- `mlkem768x25519-sha256`

## 推荐实际确认

```bash
ssh -vv \
  -o ControlMaster=no \
  -o ControlPath=none \
  -o BatchMode=yes \
  -o KexAlgorithms=sntrup761x25519-sha512 \
  user@192.168.1.100 exit 2>&1 |
  grep -Ei 'kex: algorithm:|unable to negotiate|no matching|permission denied|authenticated to|connection to .* closed'
```

如果输出了`debug1: kex: algorithm: sntrup761x25519-sha512`，则证明可以使用

如果是`debug1: kex: algorithm: (no match)`，则不支持

## 生成PQC证书

### 可选的算法

| `-t` 参数值       | PQC 算法  | 经典算法    | NIST 安全类别 | 说明                                               |
| ----------------- | --------- | ----------- | ------------- | -------------------------------------------------- |
| `mldsa44-ed25519` | ML-DSA-44 | Ed25519     | 2             | 较轻量的混合签名，OpenSSH 10.6已默认启用           |
| `mldsa87-p384`    | ML-DSA-87 | ECDSA P-384 | 5             | 更高安全等级，2026-12-05合入上游源码，尚未默认启用 |

这里的安全类别是**ML-DSA后量子部分的NIST安全类别**，不是简单的密钥位数

NIST类别`2`对应`SHA-256`碰撞搜索级别，类别`5`对应`AES-256`密钥搜索级别

### ML-DSA 参数集及尺寸

| 参数集    | NIST 安全类别 | 公钥大小 | 私钥大小 | 签名大小 |
| --------- | ------------- | -------- | -------- | -------- |
| ML-DSA-44 | 2             | 1312 B   | 2560 B   | 2420 B   |
| ML-DSA-65 | 3             | 1952 B   | 4032 B   | 3309 B   |
| ML-DSA-87 | 5             | 2592 B   | 4896 B   | 4627 B   |

以上是ML-DSA算法本身的尺寸，不是组合了Ed25519或P-384之后的完整SSH密钥文件尺寸

### PQC 参数表

| 参数 | 可选内容                    | 简易说明                                  |
| ---- | --------------------------- | ----------------------------------------- |
| `-t` | `mldsa44-ed25519`           | `ML-DSA-44`+`Ed25519`，NIST类别2          |
| `-t` | `mldsa87-p384`              | `ML-DSA-87`+`ECDSA P-384`，NIST类别5      |
| `-f` | `~/.ssh/id_mldsa44_ed25519` | 指定私钥保存路径                          |
| `-C` | `"PQC SSH Key"`             | 设置密钥注释                              |
| `-N` | `""` 或 `"passphrase"`      | 设置私钥密码短语                          |
| `-a` | `32`、`64`、`100` 等正整数  | 私钥保护使用的 KDF 轮数，越高破解成本越高 |
| `-q` | `-q`                        | 静默模式                                  |
| `-b` | 不适用                      | PQC参数集固定，不需要设置密钥位数         |

### 示例

类别2：

```bash
ssh-keygen -t mldsa44-ed25519 \
  -f ~/.ssh/id_mldsa44_ed25519 \
  -C "PQC ML-DSA-44 + Ed25519" \
  -a 64
```

类别5：

```bash
ssh-keygen -t mldsa87-p384 \
  -f ~/.ssh/id_mldsa87_p384 \
  -C "PQC ML-DSA-87 + P-384" \
  -a 64
```

第二条命令需要包含`2026-12-05`新功能的上游版本，而且相关SSH签名算法尚未默认启用

# 确认目录权限

通常情况下是不需要的，ssh-keygen会自己调整目录、文件权限。不过你可以手动调整为更严格的限制

**注意：过于开放的权限不仅危险，且会被拒绝**

这是一个更严格的示例

```bash
drwx------  2 myncdw myncdw 4096 11月18日 18:39 .
drwx------ 33 myncdw myncdw 4096 11月20日 10:38 ..
-rw-------  1 myncdw myncdw  511 11月18日 18:08 config
-rw-------  1 myncdw myncdw  464 11月20日 10:36 id_ecdsa
-rw-r--r--  1 myncdw myncdw  101  8月23日 17:25 id_ecdsa.pub
-rw-------  1 myncdw myncdw 5396 11月18日 18:37 known_hosts
```

`id_ecdsa.pub`可以不用`600`，因为公钥本就是要分发的，除非不想被其他用户看到

# 上传公钥

## ssh-copy-id

推荐使用`ssh-copy-id user@server_ip`

如果你的公钥不在默认位置，则使用`ssh-copy-id -i PATH/id_ecdsa.pub user@server_ip`

如果目标不是`22`端口，可以使用`-p PORT`指定端口

## 备用

如果没有`ssh-copy-id`，可以使用`cat`或`type`(Windows PowerShell)

```bash
cat ~/.ssh/id_ecdsa.pub | ssh -p PORT user@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Windows(PowerShell)

```powershell
type "$HOME\.ssh\id_ecdsa.pub" | ssh -p PORT user@server_ip "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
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
