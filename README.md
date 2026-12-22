# Phychi 的博客

使用 Hugo（extended）和 PaperMod 主题构建的静态博客，通过 GitHub Pages 发布。

- 线上站点：<https://phychi.github.io/>
- 源码仓库：<https://github.com/phychi/phychi.github.io>
- 当前 Hugo 版本：`0.172.4`（本机与 GitHub Actions 保持一致）

## 本地环境

本机通过 winget 安装 Hugo 扩展版，命令 `hugo` 已在 PATH 中，直接使用即可：

```powershell
hugo version
```

输出中应包含 `extended`。如果换了电脑或命令找不到：

```powershell
winget install --id Hugo.Hugo.Extended --exact
```

> 旧笔记里的 `D:\CodexTools\hugo-0.169.0\hugo.exe` 是早期手动放的旧副本，已弃用，不要再使用。

首次获取仓库要带 `--recursive`，因为 PaperMod 主题是 git 子模块：

```powershell
git clone --recursive https://github.com/phychi/phychi.github.io.git
cd phychi.github.io
```

已有仓库若 `themes/PaperMod` 是空的，执行：

```powershell
git submodule update --init --recursive
```

## 本地预览

在博客根目录打开 PowerShell：

```powershell
hugo server -D
```

浏览器访问 `http://localhost:1313/`。`-D` 会连同草稿一起显示，修改文件后页面自动刷新，按 `Ctrl+C` 停止。

## 新建文章

在博客根目录运行：

```powershell
hugo new content --kind posts "posts/文章名称/index.md"
```

生成的 `content/posts/文章名称/index.md` 默认 `draft: true`，写完把 `draft` 改成 `false` 才会正式发布。默认字段来自 `archetypes/posts.md`，可以在那里预设分类、标签等；目前预设了 `comments: true` 和一组空的 `cover` 字段（见下面的"文章封面"）。

文章图片放在 `index.md` 同一目录，通过相对路径引用：

```markdown
![图片说明](图片.webp)
```

## 常改文件

| 想改什么 | 改哪里 |
| --- | --- |
| 站点标题、简介、首页问候语、导航菜单、社交链接 | `hugo.yml` |
| 配色、字体、卡片样式 | `assets/css/extended/custom.css` |
| 首页布局（问候区 + 文章列表） | `layouts/home.html` |
| 公式的加载规则 | `layouts/_partials/extend_head.html` |
| 评论 | `layouts/_partials/comments.html` 和 `hugo.yml` 的 `params.comments` |
| 文章底部的分享区（只有"复制链接"和系统分享） | `layouts/_partials/share_icons.html` |
| 关于页内容 | `content/about/_index.md` |
| 示例文章（可删除或改写） | `content/posts/first-post/index.md` |
| 新文章的默认字段 | `archetypes/posts.md` |
| 部署流程与 Hugo 版本 | `.github/workflows/hugo.yml` |

## 定制

下面这些文件都在仓库根目录，同名时优先于主题里的文件。**不要直接改 `themes/PaperMod/`**：它是 git 子模块，改动提交不到站点仓库，更新主题时也会丢。

### 样式

`assets/css/extended/custom.css` 会被主题自动加载。第 1 节是变量，改 `--accent`（强调色）、`--page-bg`（列表页背景）、`--main-width`（正文宽度）就能换整体观感；深色模式在 `:root[data-theme="dark"]` 里另设一套。

### 首页

`layouts/home.html` 只接管首页，分类、标签等列表页仍用主题的模板。问候文案来自 `hugo.yml` 的 `homeInfoParams`；想加头像，把图片放进 `static/`，然后取消 `ImageUrl` 那行的注释并改成路径。

### 文章封面

把图片放在文章目录里（和 `index.md` 一起），front matter 写：

```yaml
cover:
  image: cover.webp      # 同目录下的文件名
  alt: "图片说明"
  caption: ""            # 文章页头图下方的小字，可留空
  hiddenInList: false    # true 则列表页不显示
  hiddenInSingle: false  # true 则文章页不显示
```

列表页会在卡片右侧显示 16:10 的缩略图，文章页显示为头图。`content/posts/first-post/cover.svg` 是一张占位图，可以删。

### 公式

KaTeX 0.19.1 自托管在 `static/vendor/katex/`（只保留了 woff2 字体），由 `layouts/_partials/extend_head.html` 加载：正文里出现 `\(...\)`、`\[...\]`、`$$...$$` 或 `$...$` 时才加载，其他页面不加载。

- 行内推荐用 `\(...\)`。`$...$` 也支持，但同一段里出现两个美元符号（比如价格）会被当成公式。
- 带 mhchem 扩展，可以用 `\ce{}` 和 `\pu{}` 写化学式和单位。
- front matter 写 `math: true` 强制加载，`math: false` 强制不加载。
- 升级 KaTeX：把 `static/vendor/katex/` 里的文件换成新版 `dist/` 下的 `katex.min.css`、`katex.min.js`、`contrib/auto-render.min.js`、`contrib/mhchem.min.js` 和 `fonts/*.woff2`。

### 评论

评论用 [giscus](https://giscus.app/zh-CN)（GitHub Discussions），代码在 `layouts/_partials/comments.html`，文章 front matter 里 `comments: true` 才显示。**目前还没生效**，需要你在 GitHub 上做三步：

1. 仓库 Settings → General → Features，勾选 Discussions。
2. 打开 <https://github.com/apps/giscus>，点 Install，安装到 `phychi/phychi.github.io`。
3. 打开 <https://giscus.app/zh-CN>，填入仓库 `phychi/phychi.github.io`，选好分类（默认是 General），页面下方会给出 `data-repo-id` 和 `data-category-id`，把它们填进 `hugo.yml` 的 `params.comments.giscus.repoId` 和 `categoryId`。

填好后评论区会跟随站点的深浅色切换。配置完成前，本地预览（`hugo server`）会在文章底部显示一段提示，线上不会显示。

## 发布

```powershell
git add .
git commit -m "更新博客"
git push
```

推送到 GitHub 的 `main` 分支后，GitHub Actions 会自动构建并发布网站，通常一两分钟上线。可在仓库的 **Actions** 页查看进度。

如果 `git push` 要求登录，运行 `& "D:\CodexTools\gh\bin\gh.exe" auth login`，或在弹出的 Git Credential Manager 窗口里用浏览器登录 GitHub。

## 更新 Hugo 版本

本机预览和 GitHub Actions 自动部署使用同一版本，升级时两处一起改：

1. 升级本机 Hugo 并确认版本：

   ```powershell
   winget upgrade --id Hugo.Hugo.Extended --exact
   hugo version
   ```

2. 更新自动部署：打开 `.github/workflows/hugo.yml`，把 `hugo-version` 的值改成新版本号，`extended: true` 保持不变。可直接在 GitHub 网页编辑该文件，也可以在本地改完提交推送。
3. 本地先跑 `hugo server -D` 检查页面是否正常，再提交推送。
4. 推送后到 **Actions** 页确认 Build 日志显示的是新版本，并且部署成功。

查询最新版：运行 `winget upgrade --id Hugo.Hugo.Extended --exact` 会显示可用更新，或查看 <https://github.com/gohugoio/hugo/releases>。

如果新版本与 PaperMod 主题不兼容，把 `.github/workflows/hugo.yml` 里的 `hugo-version` 改回旧版本号再推送即可回滚线上构建；本机对应装回旧版扩展包即可。

已知 `0.172.4` 与当前 PaperMod 版本构建正常（2026-12-20 验证）。
