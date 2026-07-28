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

推到 `main` 分支后由 GitHub Actions 构建，产物推到
`Steven2007yhq/Steven2007yhq.github.io` 仓库的 `main` 分支，
线上地址就是 <https://steven2007yhq.github.io/>。

站点地址由 `hugo.toml` 里的 `baseURL` 决定，workflow 不覆盖它。

### 需要一个 PAT

跨仓库推送用不了默认的 `GITHUB_TOKEN`，必须自己配一个：

1. GitHub → Settings → Developer settings → Personal access tokens →
   Fine-grained tokens → Generate new token
2. Repository access 选 `Steven2007yhq/Steven2007yhq.github.io`，
   Permissions 里把 **Contents** 设为 **Read and write**
3. 回到本仓库 Settings → Secrets and variables → Actions → New repository secret，
   名字填 `PERSONAL_TOKEN`，值粘贴刚才的 token

这一步漏了的话，workflow 会在 “Check deploy token” 明确报错停下，
而不是像以前那样抛一个看不出原因的 `git 128`。

> token 有有效期，过期后部署会失败，按上面步骤重新生成即可。

## 主题

基于 [TailBliss](https://github.com/nusserstudios/tailbliss)（Apache-2.0）修改。
