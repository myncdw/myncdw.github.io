---
title: "tar 命令使用教程"
date: 2026-08-27
draft: false
description: |
  tar 是 Linux 下最常用的归档工具，用于将多个文件/目录打包成单个文件（.tar），并可结合压缩算法（gzip、xz 等）生成压缩包。本教程聚焦日常高频操作，不涉及复杂权限或增量备份等进阶场景。
tags:
  - Linux
  - tar
---

# Why？

- 打包备份：将项目目录、配置文件等打包成单一文件，便于传输或存储。
- 压缩节省空间：配合 `-z`（gzip）、`-j`（bzip2）、`-J`（xz）等选项，显著减少文件体积。
- 解压他人发来的 `.tar.gz`、`.tar.xz` 等格式，几乎每个 Linux 用户都会遇到。

# 基础语法

```bash
tar [选项] [归档文件名] [要操作的文件或目录]
```

常用选项速查：

| 选项 | 含义 |
|------|------|
| `-c` | 创建归档（打包） |
| `-x` | 解归档（解包） |
| `-t` | 查看归档内容列表 |
| `-f` | 指定归档文件名（**必须紧跟文件名**） |
| `-v` | 显示过程详细信息（verbose） |
| `-z` | 通过 gzip 压缩/解压（后缀 `.tar.gz` 或 `.tgz`） |
| `-J` | 通过 xz 压缩/解压（后缀 `.tar.xz`） |
| `-j` | 通过 bzip2 压缩/解压（后缀 `.tar.bz2`） |

> ⚠️ 注意：`-f` 后必须立即跟文件名，例如 `-f archive.tar`，不能写成 `-f archive.tar -c`。

# 常用操作示例

## 1. 打包（不压缩）

```bash
tar -cf mybackup.tar /home/user/docs/
```

将 `docs` 目录打包为 `mybackup.tar`（不压缩）。添加 `-v` 查看打包过程：

```bash
tar -cvf mybackup.tar ./docs
```

## 2. 打包并压缩（gzip）

```bash
tar -czf mybackup.tar.gz ./docs
```

生成 `.tar.gz` 文件，这是最常用的压缩格式。

## 3. 打包并压缩（xz，体积更小）

```bash
tar -cJf mybackup.tar.xz ./docs
```

xz 压缩率更高，但耗时稍长。

## 4. 解压 `.tar.gz`

```bash
tar -xzf mybackup.tar.gz
```

默认解压到当前目录。若想指定目录，使用 `-C`：

```bash
tar -xzf mybackup.tar.gz -C /target/path/
```

## 5. 解压 `.tar.xz`

```bash
tar -xJf mybackup.tar.xz
```

## 6. 解压 `.tar.bz2`

```bash
tar -xjf mybackup.tar.bz2
```

## 7. 查看压缩包内容（不解压）

```bash
tar -tf mybackup.tar.gz
```

只列出文件列表，不实际解压。

## 8. 解压单个文件或指定文件

```bash
tar -xzf mybackup.tar.gz --wildcards "*.txt"
```

只解压所有 `.txt` 文件。也可以指定具体路径：

```bash
tar -xzf mybackup.tar.gz docs/readme.md
```

## 9. 排除某些文件

打包时排除特定目录或文件（例如排除 `node_modules`）：

```bash
tar -czf project.tar.gz ./project --exclude=node_modules --exclude='*.log'
```

# 常见错误及提醒

- **忘记 `-f` 或顺序错误**：`tar -cf archive.tar` 是正确写法，`tar -f archive.tar -c` 会报错，因为 `-f` 后必须立即跟文件名。
- **解压时覆盖文件**：tar 默认直接覆盖同名文件，无警告，请谨慎操作或先 `-t` 查看内容。
- **绝对路径 vs 相对路径**：打包时使用相对路径更安全，解压后会保持相对结构；若使用绝对路径，解压时会直接写入绝对路径（可能有风险），建议尽量用相对路径。

# 进阶小技巧

- **保留权限和属性**：tar 默认保留文件权限、所有者、时间戳，无需额外选项。
- **管道配合**：例如通过 SSH 远程传输并解压，无需中间文件：  
  ```bash
  ssh user@remote "tar -czf - /data" | tar -xzf -
  ```
- **查看解压进度**：没有原生进度条，可配合 `pv` 命令：  
  ```bash
  tar -czf - ./bigdir | pv | dd of=backup.tar.gz
  ```

<!-- CC-LICENSE-BEGIN -->

---
[![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-000000?style=flat-square&labelColor=000000)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)

<!-- CC-LICENSE-END -->
