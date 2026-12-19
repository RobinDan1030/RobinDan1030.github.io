# Colophon 站点骨架

这是 [Colophon](https://github.com/GakkiLov3/colophon) 用来生成新站的**骨架仓库**（GitHub template repository），不是某个个人的内容站。

- 在 Colophon 工作台登录建站，或通过 MCP `create_site(confirm: true)` 时，Colophon 会从这个骨架生成你的新仓库，再写入所选主题的文件、`.site.json`、starter 内容与受管 `AGENTS.md`。
- 骨架只保留所有主题共用的部署基础：`.github/workflows/deploy.yml` 读取 `.site.json#build` 安装依赖、构建 Astro 并部署到 GitHub Pages；`scripts/colophon-base.mjs` 在需要时把根绝对路径补上 `BASE_PATH`。
- 请不要直接把个人内容写在这个仓库；你的站点应在 Colophon 生成的独立仓库里，内容与仓库都归你。
- 相关：[应用](https://colophonapp.pages.dev) · [主题仓库](https://github.com/GakkiLov3/colophon-themes) · [主题模板](https://github.com/GakkiLov3/colophon-theme-template) · [Releases](https://github.com/GakkiLov3/colophon/releases)

## 许可

MIT（见 `LICENSE`）。
