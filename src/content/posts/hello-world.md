---
title: Updata - Hello World
published: 2026-11-27
description: Hexo是什么东西
tags: [随笔, Hexo, 折腾]
category:  '科技'
draft: false
---

……距离上次写Blog过了一年许久，结果回来变成这个鸟样，还想换个Theme……算鸟算鸟，换一个好用的吧。

现在这套是 [Astro](https://astro.build) + Fuwari。

> 实则全靠大肥鱼驱动。
>
> 以下全是大肥鱼的废话。

## 怎么发一篇文章

```shellsession
pnpm new-post 文章文件名
```

它会生成 `src/content/posts/文章文件名.md`，改完开头这几行就能写了：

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

`draft: true` 的文章不会出现在线上，适合写一半先放着。

## Markdown 能用的东西

除了标准语法，还内置了表格、脚注、公式（KaTeX）、代码块行号和高亮：

```ts
const build = async (site: string) => {
  return await fetch(site).then((r) => r.text());
};
```

:::tip
像这样的提示框有五种：`note`、`tip`、`important`、`caution`、`warning`，开头一行写 `:::tip`，收尾单独写 `:::`。
:::

数学公式直接写 `$E = mc^2$`，独立成行用两个美元符号。

## 本地怎么跑

```shellsession
pnpm install   # 第一次
pnpm dev       # http://localhost:4321
pnpm build     # 产物在 dist/
```

别忘了 Node 要 ≥ 20，包管理器只认 pnpm。

## 待办

- [ ] 换个头像
- [ ] 把旧站那几篇搬过来
- [ ] 想想要不要挂个域名
