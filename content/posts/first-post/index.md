---
title: "欢迎来到我的博客"
date: 2026-11-10T10:00:00+08:00
lastmod: 2026-11-10T10:00:00+08:00
summary: "这是博客的第一篇文章，也是一份可以随时删除和替换的示例。"
categories:
  - 随笔
tags:
  - Hugo
  - 博客
draft: false
ShowToc: true
TocOpen: false
comments: true
cover:
  image: cover.svg
  alt: "示例封面：青色渐变背景上的波形曲线"
---

## 你好，世界

这是博客的第一篇文章。我使用 **Hugo** 生成静态网站，使用 **PaperMod** 作为主题，并通过 GitHub Pages 免费发布。

以后新增文章时，只需在 `content/posts/` 下创建新的 Markdown 文件，提交到 GitHub，网站就会自动更新。

## 写作方式

这个博客使用 Markdown 写作，支持标题、列表、链接、图片、引用和代码块等常用格式。

```text
content/posts/文章名称/
├── index.md
└── 图片.webp
```

## 公式

正文里出现公式就会自动渲染。行内公式用 `\(...\)`，例如傅里叶导热定律 \(q = -k\nabla T\)；独立公式用 `$$...$$`：

$$
\frac{\partial T}{\partial t} = \alpha \nabla^2 T
$$

行内也可以写 `$...$`，不过正文里如果出现两个美元符号（比如价格）会被当成公式，所以更推荐 `\(...\)`。

这篇文章只是示例，可以删除，也可以把它改成真正的第一篇文章。
