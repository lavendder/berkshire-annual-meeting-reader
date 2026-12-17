# 伯克希尔·哈撒韦年度股东大会阅读页

**在线阅读：** [伯克希尔·哈撒韦年度股东大会阅读页](https://lavendder.github.io/berkshire-annual-meeting-reader/)

这是年度股东大会阅读项目的首版。当前页面覆盖 1998 年大会：上午场 56 节、下午场 58 节。中央栏呈现中文问题拆解，右侧逐段展示英文实录及中文翻译；导航支持按场次和问题切换。

## 文件

- `index.html`：静态阅读页面。
- `annual_meeting/1998_Annual_Meeting.md`：完整英文原始实录，附逐段中文译文；可从页面下载。
- `annual_meeting/1998_股东大会精译与拆解.md`：1998 年中文拆解，可从页面下载。
- `annual_meeting/` 下的其他资料：保留在本地项目中，尚未纳入首版公开仓库，后续逐年核对后再发布。

新增的中文译文按原文段落补入，英文原文保持原样。译文属于初稿，后续会结合逐题核对继续修订。

## 本地预览

在项目根目录运行：

```sh
python3 -m http.server 4173
```

然后打开 `http://127.0.0.1:4173`。

## GitHub Pages

`.github/workflows/pages.yml` 会在 `main` 分支更新后发布根目录静态页面；GitHub Pages 的部署来源设为 GitHub Actions。

本地完整资料库通过 `.gitignore` 保留；首版只提交 1998 年原始实录和拆解文档。后续年份经核对后再逐项加入公开版本。
