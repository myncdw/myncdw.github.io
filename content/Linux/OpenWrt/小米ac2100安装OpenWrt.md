---
title: "小米ac2100安装OpenWrt"
date: 2026-10-16
draft: false
description: |
  此文档在2026-05-20时，100%可用，当时使用的是Windows
  需要注意的是，红米的ac2100不适用此文档
tags:
  - Linux
  - OpenWrt
---

# Why？

本来是为了给Xbox主机加速用的

# 准备工作

电脑**必须**支持有线网 + 无线网同时连接

以下内容需要先把路由器LAN连接到电脑上，然后查看路由器的IP（一般是192.168.31.1）

1. [访问官网的下载页面](https://firmware-selector.openwrt.org)，搜索`Xiaomi Mi Router AC2100`，并选择最新版
2. 下载`KERNEL1`和`ROOTFS0`，改名为`kernel1.bin`和`rootfs0.bin`
3. 将[此仓库](https://github.com/openwrt-xiaomi/xmir-patcher)clone到本地
4. 运行`xmir-patcher\run.bat`，Linux则是`run.sh`
   1. 按`1`，将IP地址更改为实际的IP地址
   2. 按`2`，输入web管理密码（后台密码）
   3. 如果没有自动开启ssh，则按`6`，通常此时可以按`0`退出；ssh账号密码都是root
5. Windows下建议下载[WinSCP](https://winscp.net/eng/download.php)，Linux下选择很多，或者直接在终端里传输
6. 打开终端，输入`ssh root@192.168.31.1`，打开WinSCP，协议`SCP`，端口不变
7. 将文件传输到`/tmp/kernel1.bin`和`/tmp/rootfs0.bin`

# 备份数据

**一定要备份**

用`cat /proc/mtd`确认分区，然后将`Bootloader`、`Factory`、`rootfs0`的实际分区替换下方的默认值

```bash
# 1. 备份 Bootloader（引导分区，通常为 mtd1）
dd if=/dev/mtd1 of=/tmp/sysbak/Bootloader.bin

# 2. 备份 Factory（工厂分区，包含极其重要的独一无二的 MAC 地址和无线校准/EEPROM 数据，通常为 mtd4）
dd if=/dev/mtd4 of=/tmp/sysbak/Factory.bin

# 3. 备份 rootfs0（原厂系统的根文件系统，通常为 mtd10）
dd if=/dev/mtd10 of=/tmp/sysbak/rootfs0.bin
```

然后将这些文件传到电脑上，文件都在`/tmp/sysbak`下

传输完毕后，删除这些文件（否则可能会导致空间不足无法写入）

# 开始刷入

**⚠️⚠️⚠️含有高危重要内容，除非你知道自己在做什么，否则不要修改⚠️⚠️⚠️**

**⚠️⚠️⚠️务必确认你下载的文件是正确的⚠️⚠️⚠️**

**⚠️⚠️⚠️在阅读这部分内容前，必须保证你已经备份了数据⚠️⚠️⚠️**

```bash
nvram set uart_en=1&&nvram set bootdelay=5&&nvram set flag_try_sys1_failed=1&&nvram commit
mtd write /tmp/kernel1.bin kernel1
mtd -r write /tmp/rootfs0.bin rootfs0
```

## 第一行详解

*修改NVRAM引导参数*

`nvram`是很多Broadcom路由器/华硕/梅林类固件用来保存配置和引导变量的工具

这些变量保存在flash的NVRAM分区里，bootloader和固件都可能读取

1. `nvram set uart_en=1`：开启UART串口

   让bootloader或固件打开串口输出，方便接TTL串口线看启动日志、进控制台、救砖，防止刷坏后无法调试

2. `nvram set bootdelay=5`：设置bootloader启动等待时间为5秒

   开机后bootloader会等5秒再自动启动系统，这 5 秒内可以通过串口、按键或网络中断启动，进入 CFE/Uboot/恢复模式

3. `nvram set flag_try_sys1_failed=1`：这是双系统/双分区启动相关的标志

   很多设备有系统1、系统2两套固件分区。bootloader会尝试启动其中一套，失败后设置标志，下次可能切换另一套或进入恢复模式
   这里手动设为1，相当于告诉bootloader`系统1上次尝试启动失败`
   具体会导致下次从系统1、系统2还是恢复模式启动，取决于设备bootloader逻辑
   这个变量不能乱设，设错可能导致设备反复切换系统或进不了正常固件

4. `nvram commit`：把上面设置的NVRAM变量真正写入flash保存

   如果不执行`nvram commit`，这些设置只临时存在内存里，重启就丢

## 第二行详解

*写入内核分区*

`mtd`是Linux下操作MTD flash分区的工具

1. `/tmp/kernel1.bin`：要写入的镜像文件，前文中已传输完毕

2. `kernel1`：这是分区名，而不是文件名

   这表示，把`kernel1.bin`写入名为`kernel1`的flash分区

## 第三行详解

*写入根文件系统并重启*

1. `mtd -r write ...`：写入，`-r`表示写入完成后立刻重启
2. `/tmp/rootfs0.bin`：这是将要写入根文件系统的镜像
3. `rootfs0`：这是目标MTD分区名

## 整体执行效果

如果一切匹配，执行完后：

1. NVRAM中保存了`uart_en=1`、`bootdelay=5`、`flag_try_sys1_failed=1`
2. `kernel1`分区被替换成`/tmp/kernel1.bin`
3. `rootfs0`分区被替换成`/tmp/rootfs0.bin`
4. 设备重启，尝试从新的内核和根文件系统启动

# 救砖与故障处理

如果刷机过程中出现错误、路由器无法正常启动或管理页面无法访问，请按以下顺序排查。

重要：不要在固件写入过程中断电。不要反复执行刷写命令，也不要随意擦除或覆盖Bootloader、Factory等分区

## 方案一：确认是否只是启动较慢

刷机完成后，路由器可能需要数分钟才能启动。先等待5～10分钟，观察指示灯是否发生变化

如果路由器能够启动，但无法访问管理页面：

1. 使用网线直接连接电脑与路由器的LAN口
2. 确认电脑网卡的IP配置正确，必要时手动设置与路由器同网段的地址
3. 尝试访问对应固件的默认管理地址，并检查路由器是否能够通过DHCP分配IP地址
4. 如果可以连接SSH，优先查看启动日志和分区信息，再决定是否需要重新刷写

如果刷写命令报告错误，应区分是镜像文件不存在、目标分区名称错误，还是已经开始写入后发生错误。

如果无法确认分区是否已被部分写入，不要直接重启后重复刷写，转入下面的恢复流程更稳妥

## 方案二：使用小米官方修复工具恢复原厂固件

适用情况：路由器无法正常启动，但仍可以进入官方恢复模式

小米官方修复工具支持包括小米路由器AC2100、Redmi路由器AC2100在内的部分机型

恢复后通常会回到原厂系统，现有配置可能丢失

操作步骤：

1. 在[小米路由器下载页面](https://www.miwifi.com/miwifi_download.html)获取官方修复工具和与路由器型号匹配的原厂固件

   官方同时提供了[使用教程](https://www.xiaomi.cn/post/19134127)，推荐以官方为主

2. 在`Windows电脑`上运行修复工具，用网线连接电脑与路由器的LAN口

3. 在修复工具中选择连接路由器的网卡，并选择本地固件文件

4. 断开路由器电源，按住路由器的`Reset键`，再接通电源

5. 持续按住`Reset键`，直到指示灯呈橙色闪烁后松开

6. 等待修复完成。按照工具提示及指示灯状态判断结果；**刷写期间不要断电！**

7. 修复成功后，按提示重启路由器，并重新配置网络

如果指示灯显示修复失败，先检查固件是否匹配、网卡是否选对，以及恢复模式是否成功进入，不要连续尝试写入不匹配的固件

## 方案三：通过UART串口和TFTP恢复

适用情况：官方修复工具无法恢复，但Bootloader仍然完整且可以正常运行

这种方法需要USB-TTL串口适配器、网线和TFTP服务端，操作难度较高

基本流程如下：

1. 使用适用于该路由器的3.3VTTL串口适配器连接设备，读取启动日志
2. 在启动过程中尝试进入U-Boot控制台或恢复菜单
3. 如果Bootloader支持TFTP启动，将与机型匹配的OpenWrt`initramfs`镜像通过TFTP加载到内存
4. 如果临时系统能够成功启动，再通过该系统的管理界面或受支持的刷写方式安装匹配的正式固件
5. 重启路由器并验证系统是否正常启动

具体的串口接口位置、TFTP地址、Bootloader菜单和镜像格式因型号及Bootloader版本而异，不能直接套用其他路由器的参数，可参考[OpenWrt官方设备页面：RedmiRouterAC2100](https://openwrt.org/toh/xiaomi/xiaomi_redmi_router_ac2100?utm_source=chatgpt.com)

串口接线注意事项：

1. 连接前确认引脚定义：通常只连接GND、TX、RX，TX与RX交叉连接
2. 不要将串口适配器的VCC接到路由器供电引脚，以免损坏设备

## 方案四：使用外部编程器恢复闪存

适用情况：官方恢复和UART/TFTP均不可用；例如Bootloader已损坏，或设备完全无法进入恢复流程

这种方法通常需要拆机，并使用与闪存芯片兼容的编程器直接读写Flash

1. 先读取并保存当前完整闪存内容，尽可能保留故障现场
2. 确认闪存芯片型号、容量、分区布局及路由器硬件版本
3. 使用该设备对应的正确固件或备份恢复必要的分区
4. 写入后进行校验，再重新上电测试

Factory、Bdata、EEPROM或其他包含MAC地址、无线校准数据的分区必须特别保护，不要使用其他路由器的备份覆盖这些数据

Bootloader也不能随意写入来源不明的镜像，否则可能导致设备彻底无法启动

如果没有相关硬件和操作经验，建议交由具备闪存编程经验的维修人员处理

## 恢复时的注意事项

- 优先级：等待启动完成→官方修复工具→UART/TFTP→外部编程器
- 原厂固件、OpenWrt固件以及不同硬件版本的镜像不能随意混用
- 此前备份的`Bootloader.bin`、`Factory.bin`和`rootfs0.bin`应保存在电脑上**不要因为刷机失败就立即把这些文件全部写回闪存**
- `Factory.bin`等设备唯一数据应妥善保管，只有确认目标分区、数据来源和写入方式均正确时，才考虑恢复对应分区
- 如果路由器已经无法进入任何恢复模式，不要反复尝试盲目刷写，应先通过串口日志或闪存读取确认故障范围

~~其实你也可以再买一个，因为这个确实不贵~~

# 登录后台完成安装

首先要登录`192.168.1.1`（此时IP更改了）

如果需要账号和密码的话，都是`root`，与上文一致

根据提示更改密码，接下来参考下方的内容即可

# 设置中文

首先用ssh登录到路由器里

```bash
apk update
apk add luci-i18n-base-zh-cn
```

OpenWrt新版的包管理器已经换成了apk，在登录后会用表格展示opkg和apk的用法转换

# 设置防火墙以允许来自wan的连接访问后台

[访问这里](https://192.168.1.1/cgi-bin/luci/admin/network/firewall/rules)

点击左下角的`添加`

| 项目                | 内容                        |
| ------------------- | --------------------------- |
| 名称                | allow-wan-admin（或者其他） |
| 协议                | TCP UDP（或者任意）         |
| Source zone         | wan(wan,wan6)               |
| Source address      | 根据实际选择，白名单机制    |
| 源端口              | 留空（默认任意）            |
| 目标区域            | 设备(输入)                  |
| Destination address | 留空（默认即是留空）        |
| 目标端口            | 留空（默认任意）            |
| 操作                | accept                      |

保存，然后保存并应用

## Why？

当你的网络环境类似这样的时候，可以更方便管理后台

```bash
光猫
└── 主路由器
    ├── A
    ├── B
    ├── ......
    ├── 你的电脑
    └── OpenWrt
    	├── Xbox主机
    	└── ......
```

假设在主路由这里，OpenWrt的IP地址是`192.168.2.100`，那么以后就可以直接访问这个地址，而不是先连接到OpenWrt下，再连接

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
