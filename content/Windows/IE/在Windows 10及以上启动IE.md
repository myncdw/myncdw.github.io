---
title: "在Windows 10及以上启动IE"
date: 2026-09-21
draft: false
description: |
  通过2个方法绕过限制，直接打开自带的IE
tags:
  - Windows
  - IE
---

# Why？

那谁知道都2026-09-21了，还有只能用IE的网站啊

# 通过快捷方式

*新版本似乎无法使用了*

在桌面（或者任何你想的地方）右键，`新建`->`快捷方式`

在`请键入对象的位置`这里填入：

```cmd
"C:\Program Files\Internet Explorer\iexplore.exe" -Embedding
```

# 通过VBS

*实测在`Windows 11 Pro 26H2 26300.9974`依旧可用，后续是否可用不会及时更新，请自行尝试*

在桌面（或者任何你想的地方）右键，创建一个空的文本文件

然后重命名为`IE.vbs`，名字随意，后缀名必须是`.vbs`

编辑这个文件：

```vbscript
Set ie = CreateObject("InternetExplorer.Application")
ie.Visible = True
ie.Navigate "about:blank"
```

双击执行即可

~~屎山，很神奇吧？~~

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
