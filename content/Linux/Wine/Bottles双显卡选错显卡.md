---
title: "Bottles双显卡选错显卡"
date: 2026-09-09
draft: false
description: |
  本方法仅适用于 Mesa Vulkan 驱动（AMD / Intel 显卡），NVIDIA 专有驱动请参考 prime-run 或 __NV_PRIME_RENDER_OFFLOAD 相关设置
tags:
---

# Why？

当启用核显并拥有一个独显的时候，有概率会选错显卡

导致显卡都快累死了，独显还没工作

# 确认显卡

首先在终端里执行

```bash
MESA_VK_DEVICE_SELECT=list vulkaninfo
```

输出应类似：

```bash
WARNING: radv is not a conformant Vulkan implementation, testing use only.
selectable devices:
  GPU 0: 1002:7550 "AMD Radeon Graphics (RADV GFX1201)" discrete GPU 0000:03:00.0
  GPU 1: 1002:13c0 "AMD Radeon Graphics (RADV RAPHAEL_MENDOCINO)" integrated GPU 0000:75:00.0
  GPU 2: 10005:0 "llvmpipe (LLVM 19.1.7, 256 bits)" CPU 0000:00:00.0
```

如果不确定具体是哪个，还可以用

```bash
lspci -nn | grep -E 'VGA|Display|3D'
```

输出应类似：

```bash
03:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 48 [RX 9070/9070 XT] [1002:7550] (rev c0)
75:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Granite Ridge [Radeon Graphics] [1002:13c0] (rev c9)
```

比如说我这里的独显是`9070 XT`，那么对应的PCI就是`1002:7550`

# 在bottle中调整环境变量

- 打开Bottles
- 点击上方`Bottles`
- 找到需要更改的bottle，点进去
- 找到`选项`，点击`设置`
- 划到页面底部，倒数第二个`环境变量`
- 填写`MESA_VK_DEVICE_SELECT=<显卡的PCI>!`，例如`MESA_VK_DEVICE_SELECT=1002:7550!`

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
