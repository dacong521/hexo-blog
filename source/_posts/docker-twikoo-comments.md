---
title: 用 Docker 跑 Twikoo，给静态博客加个留言板
date: 2026-12-05 22:10:00
tags:
  - Docker
  - Twikoo
  - Hexo
categories:
  - 折腾笔记
---

静态博客最大的遗憾是没人能说话。加评论的方案很多，Disqus 在国内加载慢，GitHub Issues 类方案要读者登录，最后选了 **Twikoo**：一个云函数或 Docker 就能跑起来，数据存在自己的 MongoDB 里。

<!-- more -->

## 一、先起一个 MongoDB

Twikoo 的数据都放在 MongoDB，先用 Docker 把它拉起来：

```bash
docker run -d \
  --name twikoo-mongo \
  --restart unless-stopped \
  -v /opt/twikoo/db:/data/db \
  -e MONGO_INITDB_ROOT_USERNAME=twikoo \
  -e MONGO_INITDB_ROOT_PASSWORD=换成你的强密码 \
  mongo:6
```

`-v` 把数据挂到宿主机，容器删了数据还在。

## 二、再起 Twikoo 本体

```bash
docker run -d \
  --name twikoo \
  --restart unless-stopped \
  -p 8080:8080 \
  -e TWIKOO_MONGODB_URL="mongodb://twikoo:密码@twikoo-mongo:27017/twikoo" \
  -e TWIKOO_THROTTLE=1 \
  -e TWIKOO_FORCE_NOTIFY=0 \
  imaegoo/twikoo
```

这里有个坑：两个容器默认不在同一个网络里，`twikoo-mongo` 这个名字解析不到。要么用 `--link`（不推荐），要么建一个自定义网络，把两个容器都加进去：

```bash
docker network create twikoo-net
docker network connect twikoo-net twikoo
docker network connect twikoo-net twikoo-mongo
```

连上之后 `curl http://127.0.0.1:8080` 应该能看到 Twikoo 的响应。

## 三、Nginx 反代 + HTTPS

前端是 https 的博客，评论接口也必须是 https，否则浏览器会拦混合内容。

```nginx
location /twikoo/ {
    proxy_pass http://127.0.0.1:8080/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

证书用 1Panel 或 acme.sh 签一张都行，签完记得把 `proxy_pass` 后面的地址留成本机，别暴露到公网。

## 四、接进 Cactus 主题

Cactus 原生支持 Utterances 和 Disqus，Twikoo 得自己加一段。在 `themes/cactus/layout/_partial/comments.ejs` 里追加：

```html
<script src="https://cdn.jsdelivr.net/npm/twikoo@1.6.39/dist/twikoo.min.js"></script>
<script>
  twikoo.init({
    envId: 'https://你的域名/twikoo',
    el: '#twikoo'
  });
</script>
```

再在文章模板合适的位置放一个 `<div id="twikoo"></div>` 就行。

## 五、顺手做的两件事

- **备份**：`mongodump` 写成定时任务，导出的文件再同步一份到别的机器。
- **防灌水**：Twikoo 自带限流，`TWIKOO_THROTTLE=1` 就是每人每分钟 1 条，够用了。

评论系统跑起来之后，博客才算真的能「对话」。不过说实话，大部分时间还是自己写给自己看。
