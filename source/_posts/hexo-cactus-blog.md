---
title: 用 Hexo + Cactus 搭一个安静的个人站
date: 2026-12-01 21:40:00
tags:
  - Hexo
  - 博客
categories:
  - 折腾笔记
---

选博客方案这件事，我折腾过好几轮：WordPress 太重，VitePress 更像文档站，最后又回到 Hexo——它生成的是纯静态文件，扔到哪都能跑，改主题也只动模板，不用碰后端。

主题我挑了 **Cactus**：深色、等宽字体、只有绿和粉两色点缀，没什么花哨动效，正合适写字。

<!-- more -->

## 一、把站点跑起来

```bash
npm install -g hexo-cli
hexo init my-blog
cd my-blog
npm install
```

`hexo init` 会顺手克隆官方的 hexo-starter 并装依赖。跑起来看看：

```bash
hexo server
# http://localhost:4000
```

## 二、换上 Cactus 主题

```bash
git clone https://github.com/probberechts/hexo-theme-cactus.git themes/cactus
```

然后改站点根目录的 `_config.yml`：

```yaml
theme: cactus
language: zh-CN
```

主题的配置文件在 `themes/cactus/_config.yml`，常改的就几项：

- `colorscheme`：`dark` / `light` / `classic` / `white`
- `nav`：导航菜单，键名对应语言包里的 `nav.*`
- `social_links`：图标用 Font Awesome 的名字，`mail` 是特例
- `logo` 和 `favicon`：换成自己的图片，放在 `source/images/`

## 三、首页改成个人单页

Cactus 默认的首页是文章列表。我想要的是「个人单页」：头像、一句自我介绍、最近在做的事、技能标签、精选文章和联系方式。

做法是重写 `themes/cactus/layout/index.ejs`，把内容读自 `source/_data/profile.yml`：

```yaml
name: 阿豆
role: 采购员 · 电脑折腾爱好者
avatar: /images/avatar.png
tagline: 在供应链里搬砖，在终端里折腾。
skills:
  - Hexo
  - Linux
  - Docker
```

模板里用 EJS 取数据，文章列表复用主题原来的 partial：

```ejs
<% var profile = site.data.profile %>
<h2 class="profile-name"><%= profile.name %></h2>
<% site.posts.sort('date', 'desc').limit(3).each(function(post) { %>
  <%- partial('_partial/post/title', { post: post }) %>
<% }) %>
```

文章列表挪去 `/archives/`，导航里把 `home` 指向 `/`、`articles` 指向 `/archives/`，互不打架。

## 四、样式往哪加

别直接改主题的核心 stylus，新建一个 `_partial/profile.styl`，在 `style.styl` 末尾 `@import` 进来。这样以后更新主题，只冲突这一个文件，好处理。

配色直接复用主题变量：

```stylus
.profile-name
  color: $color-text
  font-size: 2rem
```

## 五、生成与部署

```bash
hexo clean && hexo generate
```

`public/` 里就是整站，扔给 GitHub Pages、Cloudflare Pages 或者自己的 Nginx 都行。写完文章只要 `hexo generate` 再传一次，没有数据库，也没有后台要维护。

这套东西不新，但足够稳——对我这种只想安静写字的人来说，刚刚好。
