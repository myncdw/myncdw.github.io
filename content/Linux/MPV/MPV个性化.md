---
title: "MPV个性化"
date: 2026-08-25
draft: false
description: |
  安装进度条预览和uosc插件，并简单调整设置
tags:
  - Linux
  - MPV
---

# Why？

默认的页面比较单调

# 插件

这里提供2个插件来优化使用体验

## 进度条预览

安装

```bash
cd ~/.config/mpv/scripts

wget https://raw.githubusercontent.com/po5/thumbfast/master/thumbfast.lua
```

配置

```bash
mkdir -p ~/.config/mpv/script-opts

wget https://raw.githubusercontent.com/po5/thumbfast/master/thumbfast.conf \
-O ~/.config/mpv/script-opts/thumbfast.conf
```

## 安装uosc

```bash
cd ~/.config/mpv/scripts

wget https://github.com/tomasklaen/uosc/releases/latest/download/uosc.zip

unzip uosc.zip

rm uosc.zip
```

最终目录结构应该是这样的

```bash
.
├── thumbfast.lua
└── uosc
    ├── bin
    ├── char-conv
    ├── elements
    ├── intl
    ├── lib
    └── main.lua
```

# 快捷键

修改`~/.config/mpv/input.conf`，若无则创建一个

这部分比较复杂，建议查看[官方文档](https://mpv.io/manual/stable/)或询问一个靠谱的AI

这里提供我的配置以供参考

```ini
# 播放控制
SPACE cycle pause          # 暂停 / 播放
, frame-back-step          # 上一帧
. frame-step               # 下一帧

# 进度条跳转
RIGHT seek 5               # 快进 5 秒
LEFT seek -5               # 快退 5 秒

# 音量控制
UP add volume 5            # 音量 +5
DOWN add volume -5         # 音量 -5
M cycle mute               # 静音切换

# 界面与显示
F cycle fullscreen         # 切换全屏
ESC set fullscreen no      # 退出全屏

# 剧集切换
[ playlist-prev            # 上一集
] playlist-next            # 下一集
```

# 设置

修改`~/.config/mpv/mpv.conf`，若无则创建一个

这部分比较复杂，建议查看[官方文档](https://mpv.io/manual/stable/)或询问一个靠谱的AI

这里提供我的配置以供参考

```ini
# 限制最大窗口尺寸
# 当视频分辨率大于屏幕 80% 时，自动缩放到屏幕的 80% 范围内，同时保持视频宽高比
autofit-larger=80%x80%

# 限制最小窗口尺寸
# 避免小分辨率视频打开时窗口过于微小
autofit-smaller=30%x30%

# 启用现代 OSC
osc=yes
```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
