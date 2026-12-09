# 布点的布吉岛 · Hexo + Cactus

基于 [Hexo](https://hexo.io) + [hexo-theme-cactus](https://github.com/probberechts/hexo-theme-cactus) 的个人博客，首页是一个个人单页（头像、简介、最近在做、技能栈、精选文章、项目、联系方式）。

## 本地运行

```bash
npm install
npx hexo server        # http://localhost:4000
```

常用命令：

```bash
npx hexo new post "文章标题"
npx hexo clean && npx hexo generate   # 产物在 public/
```

## 改成自己的

| 想改什么 | 改哪里 |
| --- | --- |
| 名字、头像、简介、状态、技能、最近在做 | `source/_data/profile.yml` |
| 首页「在做的东西」 | `source/_data/projects.yml` |
| 站点标题、副标题、作者 | `_config.yml` |
| 导航、社交图标、配色、RSS | `themes/cactus/_config.yml` |
| 首页模板 / 样式 | `themes/cactus/layout/index.ejs`、`themes/cactus/source/css/_partial/profile.styl` |
| 文章 / 关于页 | `source/_posts/*.md`、`source/about/index.md` |
| 头像与站点图标 | `source/images/`（SVG） |

## 部署到 GitHub Pages

仓库里已经带了 `.github/workflows/pages.yml` 和 `_config.pages.yml`：

1. 把完整源码推到仓库 `main` 分支；
2. 打开 Settings → Pages → Source 选 **GitHub Actions**（工作流里已调用 `actions/configure-pages`，多数情况下会自动开启）；
3. 之后的每次 push 都会自动构建并发布到 `https://dacong521.github.io/hexo-blog/`。

换成自己的域名时，改 `_config.pages.yml` 里的 `root` 和 `url`。

## 说明

- 页面图标、字体来自 CDN（cdnjs），仓库里不放二进制字体文件，克隆体积很小。
- 头像与站点图标是 SVG，`source/images/avatar.svg` 内嵌了位图，方便纯文本仓库保存。
