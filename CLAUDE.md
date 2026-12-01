# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## 项目背景

这是一个跟着 Astro 官方入门教程（Build a Blog）一步步搭建的学习项目，基于 `minimal` 模板，Astro 7，Node 要求 `>=22.23.4`。页面内容都是简体中文。

## 常用命令

- `npm run dev` — 本地开发（`localhost:4321`）；按 AGENTS.md，由 agent 启动时用 `astro dev --background`
- `npm run build` — 构建到 `dist/`
- `npm run preview` — 预览构建结果
- `npm run astro -- check` — 类型检查（需要先装 `@astrojs/check` 和 `typescript`，目前未安装）

项目没有测试框架、linter 或 formatter，验证改动的方式就是 `npm run build` 能通过、并在 dev server 里看页面。

## 结构与现状

- 没有任何 integration（`astro.config.mjs` 为空配置），tsconfig 继承 `astro/tsconfigs/strict`。
- 纯文件路由：`src/pages/` 下每个 `.astro` / `.md` 文件就是一个页面，例如 `src/pages/posts/post-1.md` → `/posts/post-1/`。
- 还没有 `src/layouts/` 或 `src/components/`：每个 `.astro` 页面都完整复制了一份 `<html><head>…`，导航链接也是每页手写的，所以各页导航并不一致（`index.astro` 没有导航，`about.astro` 缺少「博客」链接）。改导航或 `<head>` 时需要逐个页面改，或者按教程后续步骤抽成组件/布局。
- 样式写在页面内的 `<style>` 里（Astro 默认作用域只对当前组件生效）。

## 已知的坑

- `blog.astro` 链接了 `/posts/post-3/`，但该文件不存在（会 404）。
- `post-2.md` 有教程规定的 frontmatter（`title`、`pubDate`、`description`、`author`、`image`、`tags`），`post-1.md` 完全没有 frontmatter。后续如果给文章加 Markdown 布局、读取 `frontmatter.title` 等字段，`post-1.md` 需要先补上 frontmatter。
- 所有页面都写的是 `<html lang="en">`，但内容是中文。
