---
title: "TTML支持"
date: 2026-10-02
draft: false
description: |
  让mpv读取TTML文件，并把原文和翻译以双行字幕的形式显示出来
  本质上是临时转换为ass文件
tags:
  - Linux
  - MPV
---

# Why？

在播放音频文件的时候，MPV不会同时显示LRC中时间戳相同的2行，且不支持TTML格式

主要是我这里刚好有TTML（Navidrome + Feishin用）

# 获取并安装脚本

[在这里下载](https://github.com/myncdw/mpv-ttml)，只需要`ttml-dual.lua`即可

## 全局安装（推荐）

```bash
mkdir -p ~/.config/mpv/scripts
cp ttml-dual.lua ~/.config/mpv/scripts/
```

亦可用于Windows：

1. `Win` + `R`打开运行，输入`%APPDATA%\mpv\scripts\`

   请根据实际修改路径，例如`%APPDATA%\mpv.net\scripts\`

2. 将脚本粘贴到目录中

## 临时使用

```bash
mpv --script=/path/to/ttml-dual.lua song.flac
```

# 使用

1. 把 TTML 歌词与音频放在同一目录，且**主文件名相同**：

   ```text
   music/
   ├── song.flac
   └── song.ttml
   ```

2. 正常播放音频即可，无需任何额外操作。

也可以把 TTML 改名成与音频一致的其他扩展名文件（如 `song.m4a` + `song.TTML`），脚本只关心去掉扩展名后的主名。

# 配置

显示参数在脚本顶部的 `显示设置` 区域，按需修改：

| 变量                 | 默认值 | 说明                                                         |
| -------------------- | ------ | ------------------------------------------------------------ |
| `FONT_NAME`          |        | 字体名，需系统已安装；默认为空，使用系统默认字体             |
| `FONT_SIZE`          | `42`   | 原文字号                                                     |
| `TRANSLATION_SIZE`   | `34`   | 译文字号                                                     |
| `MARGIN_BOTTOM`      | `70`   | 原文距画面底部的距离                                         |
| `TRANSLATION_OFFSET` | `44`   | 写入译文样式的 `MarginV` 偏移。**实际显示不受影响**：译文与原文在同一个 `Dialogue` 行内用 `\N` 分行，整行共享一个锚点，译文由 `\N` 排在原文正下方（见「已知限制」） |
| `OUTLINE`            | `2`    | 描边宽度                                                     |
| `SHADOW`             | `0`    | 阴影大小                                                     |

> 坐标系固定为 `PlayResX: 1920 / PlayResY: 1080`，以上像素值会随窗口/全屏等比缩放，不必为不同分辨率单独调整。

样式定义在生成的 ASS 里：

- `Default`：原文，白色（`&H00FFFFFF`），底部居中。
- `Translation`：译文，浅灰（`&H00D0D0D0`），由 `\N` 排在原文下一行，字号更小。

修改字体后如果字形不对，多半是字体名写错（用 `fc-list | grep -i 字体名` 核对，ASS 里用的是字体族名）。

# 支持的 TTML 结构

核心是 `<p>` 行 + `<translation><text>` 映射：

```xml
<tt xml:lang="ja" itunes:timing="Line">
  <head>
    <iTunesMetadata>
      <translations>
        <translation xml:lang="Zh">
          <text for="L1">译文</text>
        </translation>
      </translations>
    </iTunesMetadata>
  </head>
  <body>
    <div>
      <p begin="00:00:30.720" end="00:00:36.730" itunes:key="L1">
        原文
      </p>
    </div>
  </body>
</tt>
```

解析要点：

- 歌词行：`<p>` 的 `begin` / `end`，以及 `itunes:key`（也兼容普通 `key`）。
- 译文：`<text for="L1">…</text>`，按 `key` 与歌词行配对。
- 译文块语言：优先 `xml:lang="zh"` / `zh-Hans` / `zh-Hant` 等 `zh*`。
- 时间格式：`HH:MM:SS` 或 `HH:MM:SS.fff`（小数秒）。
- 行会按 `begin` 排序；`end` 缺失、`end <= begin` 或文本为空的行会被跳过。

# 工作原理

```mermaid
flowchart TD
    A[file-loaded 事件] --> B[清理上一次的临时字幕]
    B --> C{是本地文件?}
    C -- 否 --> Z[跳过]
    C -- 是 --> D[查找同名 .ttml / .TTML]
    D -- 未找到 --> Z
    D -- 找到 --> E[读取并解析 TTML]
    E --> F[生成 ASS 文本]
    F --> G[写入系统临时目录 xxx.ass]
    G --> H[sub-add select 挂载字幕]
    H --> I[记录 sid 供下次清理]
    I --> J[shutdown 时 sub-remove + 删除临时文件]
```

`未找到翻译`、`无有效歌词`、`无法读取` 等情况只写日志，不影响音频播放。

# 故障排查

| 现象                         | 排查方向                                                     |
| ---------------------------- | ------------------------------------------------------------ |
| 完全没有字幕                 | 确认 TTML 与音频主名一致、目录正确；用 `mpv --msg-level=all=info` 看脚本日志 |
| 日志提示「没有找到有效歌词」 | TTML 结构不是 `<p>` + `begin/end` 形式，或时间为 `hh:mm:ss:ff` 等不支持格式 |
| 有原文但没有译文             | 检查 `<translation>` 的 `xml:lang`、`<text for>` 的 key 是否与 `itunes:key` 完全一致 |
| 字体不对 / 显示方块          | `FONT_NAME` 未被系统识别，换成已安装的字体                   |
| 切歌后旧字幕还在             | 上次 `sub-remove` 失败（极少见）；重启 mpv 即可，临时文件会在系统清理时删除 |
| 网络串流不生效               | 脚本刻意只处理本地文件路径                                   |

# 已知限制

- 仅支持 `itunes:timing="Line"` 这类**整行时间轴**，不支持逐字/逐词（word-level）时间。
- 时间解析只接受 `HH:MM:SS[.fff]`，未处理 TTML 的 `offset`、`dur` 继承以及帧时间码。
- 仅处理 `<p>` 的文本内容，`<span>` 上的样式（颜色、着重号等）不会保留。
- 依赖文件同名约定，不支持通过参数指定任意 TTML 路径。
- `TRANSLATION_OFFSET` 只改样式里的 `MarginV`，但原文与译文在同一个 `Dialogue` 行内，该值对渲染没有效果；真正生效的是原文行 `MarginV`（`MARGIN_BOTTOM`）、字号（`FONT_SIZE` / `TRANSLATION_SIZE`）与行内 `\N`。
- 挂载后会在 `track-list` 中留下一条外部字幕轨；异常退出（崩溃、强杀）时临时 ASS 可能残留，属正常现象。

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
