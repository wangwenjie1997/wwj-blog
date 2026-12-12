---
title: "Hugo搭建博客(服务端)"
date: 2026-12-05T10:00:00+08:00
draft: false
tags: [hugo,博客搭建]
---





## 实现大体逻辑

1. 将本地Hugo项目托管到GitHub
2. 通过GitHub的Action编译Hugo，将编译出的html静态文件传到服务器里
3. nginx指向服务器的Hugo的静态html



## 基础说明

服务器系统：Debain

Hugo静态html存放在`/var/www/wwj-blog`下



## 将项目托管到GitHub

略



## 创建一个用户

GitHub用此用户把文件传到服务器。这里用户名设为`hugo`

```bash
sudo adduser --disabled-password --gecos "" hugo
```

**给hugo用户配置密钥**

```bash
sudo mkdir -p /home/hugo/.ssh
# 写入公钥后，务必修正权限和所有者
echo "ssh-rsa AAAA...你的公钥" | sudo tee /home/hugo/.ssh/authorized_keys > /dev/null
sudo chown -R hugo:hugo /home/hugo/.ssh
sudo chmod 700 /home/hugo/.ssh
sudo chmod 600 /home/hugo/.ssh/authorized_keys
```



## 配置hugo项目目录

```bash
sudo mkdir -p /var/www/wwj-blog
sudo chown -R hugo:www-data /var/www/wwj-blog
sudo chmod -R 755 /var/www/wwj-blog
```

把 `/var/www/wwj-blog` 文件夹及里面所有子文件、子文件夹的所有者改成 `hugo`，所属用户组改成 `www-data`

系统通常会默认创建 `www-data` 这个用户和用户组，用来运行 Nginx 工作进程



## 编写 GitHub Actions 工作流

在仓库根目录创建 `.github/workflows/deploy.yml`，它的核心职责是：**拉取源码 -> 安装 Hugo -> 构建 `public/` -> 通过 `rsync` 增量同步到 Debian 服务器**。

```yml
name: Deploy Hugo to Debian

on:
  push:
    branches:
      - main # 推送到 main 分支时自动触发
  workflow_dispatch: # 允许在 GitHub Actions 页面手动点击触发

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Hugo
        uses: peaceiris/actions-hugo@v3.3.0
        with:
          hugo-version: '0.171.0' # 建议改为与你本地一致的固定版本号
          extended: true

      - name: Build site with Hugo
        run: hugo --minify

      - name: Install SSH agent and load key
        uses: webfactory/ssh-agent@v0.10.0
        with:
          ssh-private-key: ${{ secrets.DEPLOY_SSH_KEY }}

      - name: Add server host key and sync public/ via rsync
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          ssh-keyscan -p "${{ secrets.DEPLOY_PORT }}" -H "${{ secrets.DEPLOY_HOST }}" >> ~/.ssh/known_hosts
          chmod 600 ~/.ssh/known_hosts

          # ./public/ 末尾带斜杠表示同步 public 目录“内部文件”，避免生成多层嵌套的 public/public
          rsync -avz --delete \
            -e "ssh -p ${{ secrets.DEPLOY_PORT }}" \
            ./public/ \
            "${{ secrets.DEPLOY_USER }}@${{ secrets.DEPLOY_HOST }}:${{ secrets.DEPLOY_PATH }}/"
```

- DEPLOY_SSH_KEY：私钥
- DEPLOY_PORT：ssh端口
- DEPLOY_HOST：ip
- DEPLOY_USER: hugo
- DEPLOY_PATH：/var/www/wwj-blog

## Nginx配置



`/etc/nginx/sites-available/wangwenjie.com.conf`

```conf
# ---------- 80：ACME 直通 + 跳转 ----------
server {
    listen 80;
    listen [::]:80;
    server_name wangwenjie.com www.wangwenjie.com;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
        default_type text/plain;
    }
    location / {
        return 301 https://wangwenjie.com$request_uri;
    }
}

# ---------- 443：www → 裸域 ----------
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name www.wangwenjie.com;

    ssl_certificate     /etc/nginx/ssl/wangwenjie.com.crt;
    ssl_certificate_key /etc/nginx/ssl/wangwenjie.com.key;

    return 301 https://wangwenjie.com$request_uri;
}

# ---------- 443：主站 ----------
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name wangwenjie.com;

    ssl_certificate     /etc/nginx/ssl/wangwenjie.com.crt;
    ssl_certificate_key /etc/nginx/ssl/wangwenjie.com.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;

    root /var/www/wwj-blog;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/wangwenjie.com.conf /etc/nginx/sites-enabled/
```