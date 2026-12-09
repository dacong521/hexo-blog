---
title: 我的写作流程：Markdown、图床和一键发布
date: 2026-12-08 20:30:00
tags:
  - 写作
  - Markdown
  - 工作流
categories:
  - 随笔
---

写了一年多博客，最大的体会是：**发布这一步越省事，写得越多**。所以我把整个流程压到三步——写、存图、发布。

<!-- more -->

## 一、写：一个 Markdown 文件就够

新建文章用命令行，文件名就是 slug：

```bash
hexo new post "写作流程"
```

生成的文件在 `source/_posts/`，front-matter 里我只填几项：

```yaml
title: 写作流程
date: 2026-12-08 20:30:00
tags: [写作, Markdown]
categories: [随笔]
```

`<!-- more -->` 之前的内容会作为首页摘要，所以开头两三句话要能把事情说清楚。

## 二、存图：别直接引用会过期的链接

截图和示意图我统一放在 `source/images/` 下，按文章建子目录：

```
source/images/2026/hexo-flow/
```

引用时写站内路径：

```markdown
![发布流程](/images/2026/hexo-flow/deploy.png)
```

为什么不直接贴图床外链？因为很多免费图床会在几个月后失效，回头修几十篇文章里的死链，纯属自找麻烦。放在仓库里，跟着代码一起备份，永远不会丢。

## 三、发布：一条命令

```bash
hexo clean && hexo generate && hexo deploy
```

`hexo deploy` 需要先在 `_config.yml` 里配好：

```yaml
deploy:
  type: git
  repo: git@github.com:yourname/yourname.github.io.git
  branch: main
```

如果站点托管在别的平台，`public/` 目录直接上传也行，它就是一个纯静态目录。

## 四、几个坚持的小习惯

- **一次只写一个主题**，写不完就存草稿，别硬凑字数。
- **命令都贴完整**，包括 `cd` 和参数，半年后自己看得懂。
- **报错信息留在文章里**，那是别人搜得到、也是自己最容易忘的部分。
- **发布前本地 `hexo server` 看一遍**，尤其是代码块和图片。

工具不复杂，难的是持续写。流程足够顺，才有下一次打开编辑器的动力。
