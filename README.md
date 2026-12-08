# myncdw-blog

个人技术博客，使用 Hugo 和 PaperMod 构建。

网站地址：[https://blog.myncdw.top](https://blog.myncdw.top)

## 技术栈

| 项目 | 说明 | 许可证 |
|---|---|---|
| [Hugo](https://gohugo.io/) | 静态站点生成器 | Apache-2.0 |
| [PaperMod](https://github.com/adityatelange/hugo-PaperMod) | Hugo 主题 | MIT |
| [Maple Mono](https://github.com/subframe7536/maple-font) | 等宽字体 | OFL-1.1 |
| [Mermaid](https://mermaid.js.org/) | Mermaid 图标渲染 | MIT |

## 项目结构

```text
.
├── .github/
│   └── workflows/      # GitHub Actions 自动部署
├── assets/
│   └── css/            # 自定义样式表
├── content/            # 博客文章与页面
├── layouts/            # 自定义 Hugo 模板
├── static/             # 静态文件与资源
├── themes/
│   └── PaperMod/       # PaperMod 主题（Git 子模块）
├── hugo.yaml           # Hugo 配置文件
├── .gitmodules
├── LICENSE
└── README.md
```

## 本地开发

克隆仓库（需连同子模块一起拉取）：

```bash
git clone --recurse-submodules git@github.com:myncdw/myncdw.github.io.git
cd myncdw.github.io
```

启动本地开发服务器：

```bash
hugo server
```

默认情况下，Hugo 会在 `http://localhost:1313/` 提供站点预览。

## 部署

本仓库使用 GitHub Actions 与 GitHub Pages 进行部署。

向 `main` 分支推送变更时，会自动触发构建与部署工作流。

## 许可证

本仓库本身（源代码与配置）采用 [MIT License](LICENSE)。

`content/` 目录下的原创博客内容默认采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可证，另有说明的除外。

第三方软件、字体及其他资源保留其各自的许可证。

详情见 [LICENSE](LICENSE)。