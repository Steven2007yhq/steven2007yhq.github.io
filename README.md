# Steve 的博客

袁华卿 (Steve) 的个人博客，Hugo + TailBliss（已按 [personal-profile](https://github.com/Steven2007yhq/personal-profile) 的视觉风格改过）。

线上地址：<https://steven2007yhq.github.io/>

## 本地开发

```bash
npm install          # 只需第一次
npm run dev          # 构建样式 + 启动 hugo server
```

单独构建样式：

```bash
npm run build:css
```

> **改了模板里的 Tailwind 类名，一定要重新跑 `npm run build:css`。**
> Tailwind 是按扫描到的类名生成 CSS 的，漏跑的话新类不会有任何样式，
> 页面不会报错，只会静默排版错乱。CI 里也会重新构建一次兜底。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `content/` | 文章与页面 |
| `layouts/` | 覆盖主题的模板（主题本体保持原样，改动都在这里） |
| `assets/css/blog.src.css` | Tailwind 构建入口，品牌配色写在这里的 `@theme` |
| `assets/css/components.css` | 渐变文字、模糊色块、卡片悬浮等自定义组件 |
| `assets/css/blog.built.css` | 构建产物（已提交，方便不装 node 时直接 `hugo server`） |
| `themes/tailbliss/` | 主题原始文件，尽量不要直接改 |

## 写文章

```bash
hugo new content posts/my-post.md
```

front matter 建议带上这些字段：

```yaml
---
title: "标题"
date: 2026-07-28
draft: false
author: "袁华卿 (Steve)"
description: "一句话摘要，会用在列表卡片和搜索结果里"
tags: ["标签"]
categories: ["分类"]
math: true        # 需要 MathJax 时才加
---
```

### 写公式

行内用 `$...$`，行间用 `\[ ... \]` 或 `$$...$$`，并在 front matter 里加 `math: true`。

**注意：公式里不要直接写 `<` 和 `>`**，用 `\lt` `\gt` `\le` `\ge`。
公式是原样透传到 HTML 的，`$n<m$` 会被浏览器当成 `<m...>` 标签的开头，
后面的内容会整段消失。

## 部署

本仓库两个分支分工不同：

| 分支 | 内容 |
| --- | --- |
| `source` | **Hugo 源码，平时改的就是这里** |
| `main` | 构建产物，GitHub Pages 直接 serve 它，不要手动改 |

往 `source` 推一次，GitHub Actions 就构建一次并把产物推到 `main`，
线上地址 <https://steven2007yhq.github.io/> 随之更新。

两个分支在同一个仓库里，用默认的 `GITHUB_TOKEN` 就能推，
**不需要任何 Personal Access Token** —— 以前跨仓库部署时那个看不出原因的
`git 128` 报错，根因就是 PAT 缺失，这套布局从源头上避开了它。

站点地址由 `hugo.toml` 里的 `baseURL` 决定，workflow 不覆盖它。

### 日常流程

```bash
git checkout source
# 写文章、改模板…
npm run build:css     # 改过模板里的 class 才需要
git commit -am "..."
git push              # 推完等 Actions 跑完即可
```

> 注意别在 `main` 上直接改东西，下次部署会被整个覆盖掉。

## 主题

基于 [TailBliss](https://github.com/nusserstudios/tailbliss)（Apache-2.0）修改。
