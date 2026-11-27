# JiangzhiX 的博客

基于 [Fuwari](https://github.com/saicaca/fuwari) 主题的 Astro 站点，构建和发布都交给 GitHub Actions，本地只管写。

- 线上：https://jiangzhix.github.io/
- 主题锁在 Astro 5.13.10，**不要升级 Astro**（Fuwari 还不兼容 6/7）

## 写文章

```powershell
pnpm new-post 我的文章标题
```

会在 `src/content/posts/` 生成一个 md，改开头这段就行：

```yaml
---
title: 标题
published: 2026-11-27
description: 一句话摘要，会出现在首页卡片和搜索结果里
tags: [标签一, 标签二]
category: 分类
draft: false
---
```

`draft: true` 的文章不会出现在线上。

## 本地预览

```powershell
pnpm dev        # http://localhost:4321
pnpm build      # 只做构建自检，产物在 dist/
```

## 发布

```powershell
.\push.ps1                    # 提交信息自动用当前时间
.\push.ps1 补两篇文章          # 自定义提交信息
.\push.ps1 -NoBuild           # 跳过本地构建自检
.\push.ps1 -NoPush            # 只提交，不推
```

脚本会先跑 `pnpm build` 自检，通过了才 commit + push 到 `main`。推上去之后
`.github/workflows/deploy.yml` 在 GitHub 上装依赖、构建、发 Pages，大约 1~2 分钟。

## 改东西的位置

| 想改什么 | 改哪 |
| --- | --- |
| 站点标题、副标题、头像、导航、主题色 | `src/config.ts` |
| 域名、构建集成 | `astro.config.mjs` |
| 关于页 | `src/content/spec/about.md` |
| 正文排版 / 分割线 / 提示框样式 | `src/styles/markdown-extend.styl` |
| 主题变量（主色、暗色） | `src/styles/variables.styl` |
| 文章配图 | `public/img/<文章名>/`，正文写 `/img/<文章名>/x.webp` |

图片请用 webp，长边 1600px 以内就够了（正文栏 740px，2x 屏 1480px）。
