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

生成的 `content/posts/文章名称/index.md` 默认 `draft: true`，写完把 `draft` 改成 `false` 才会正式发布。默认字段来自 `archetypes/posts.md`，可以在那里预设分类、标签等。

文章图片放在 `index.md` 同一目录，通过相对路径引用：

```markdown
![图片说明](图片.webp)
```

## 常改文件

| 想改什么 | 改哪里 |
| --- | --- |
| 站点标题、简介、首页问候语、导航菜单、社交链接 | `hugo.yml` |
| 关于页内容 | `content/about/_index.md` |
| 示例文章（可删除或改写） | `content/posts/first-post/index.md` |
| 新文章的默认字段 | `archetypes/posts.md` |
| 部署流程与 Hugo 版本 | `.github/workflows/hugo.yml` |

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
