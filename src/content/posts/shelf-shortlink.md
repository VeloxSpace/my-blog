---
title: Shelf：基于 Cloudflare Workers + D1 的轻量短链服务
author: Velox
pubDatetime: 2026-12-01T23:00:00+08:00
slug: shelf-shortlink
featured: true
draft: false
tags:
  - Cloudflare
  - 短链
  - 开源项目
  - Workers
  - Github
description: Shelf 是一个短链服务，跑在 Cloudflare Workers + D1 + KV 上，不用 VPS。把长网址转成自定义短链接方便发送给朋友或自己，顺便把网址都存在一个地方。
---

Shelf 就干两件事：**把长网址转成自定义短链接，发给朋友或自己；把网址都存在一个地方，随时找得到。**

项目完全运行在 Cloudflare 边缘网络上，没有后端服务器，也没有引入前端构建工具，适合个人自托管使用。

项目已在 GitHub 开源：

**[Shelf](https://github.com/VeloxSpace/Shelf)**

## 技术选型与结构

整体代码量不大，核心逻辑都在 `src/` 目录下：

* **运行时与路由 (`src/index.ts`, `src/edge.ts`)**：基于 Cloudflare Workers 处理请求分发与基础鉴权。
* **数据存储 (`src/api.ts`, `migrations/0001_init.sql`)**：使用 Cloudflare D1（SQLite）存储短链，KV 做跳转缓存，免费额度足够日常个人使用。
* **零构建页面 (`src/ui.ts`, `src/landing.ts`, `src/ui/`)**：没有用 React/Vue 等框架，直接在 TypeScript 中拼接 HTML 模板和样式，在边缘节点直接完成渲染输出，省去了打包和客户端水合的开销。
* **PWA 与多语言 (`public/`, `*-i18n.ts`)**：内置了 `manifest.webmanifest` 和 Service Worker，支持添加到手机主屏幕；界面支持中英文切换。

## 它能干什么

* **自定义短码**：3 到 12 位字母数字，重复报 409，编辑不改短码；也可以随机生成 7 位。
* **密码门**：敏感链接设密码，验证只走 POST，密码存 SHA-256 加随机盐。
* **按国家分流**：同一个短链，不同国家跳不同目标，按 `cf.country` 判断。
* **过期时间**：按小时设寿命，到期返回 410。
* **导出导入**：一键导出全部链接为 JSON，批量导入一次完成。
* **不记点击统计**：特意删掉的，爬虫和测试占大多数，数字没意义；token 只保护后台和接口，短链跳转不设防。

## 部署步骤

不用把真实 ID 写进仓库——`wrangler.toml` 里只有占位符，真实 ID 走变量，部署脚本在部署时自动填进去、建表、部署。

### 方法一：Git 集成（不用装 Node.js）

全部在网页上操作。

#### 1. Fork 仓库

先把仓库 Fork 到你自己的 GitHub 账号下，你推不了我的仓库。

#### 2. 建 D1 和 KV

去 Cloudflare 控制台，建一个 D1 数据库，名字必须是 `shelf`；再建一个 KV 命名空间。建完把它们的 ID 记下来。

#### 3. 导入仓库

在 Cloudflare 里 **Workers & Pages → Create application → Workers → Continue with GitHub**，选你 Fork 的那个仓库，配置构建设置：

- **Build command：** `npm install`
- **Deploy command：** `npm run deploy`
- **点击 Deploy**

#### 4. 设构建变量

在 Worker 的 **Settings → Builds → Variables and secrets** 里，加两个构建变量（普通变量，不是 Secret）：

- `DEPLOY_D1_DATABASE_ID`：你 D1 数据库的 ID
- `DEPLOY_KV_NAMESPACE_ID`：你 KV 命名空间的 ID

>注意：构建变量和运行时变量是两回事。这两个只在构建时用，别加到 **Settings → Runtime Variables and Secrets**（运行时变量）那去，构建读不到。

#### 5. 设管理员密码

在 Worker 的 **Settings → Runtime Variables and Secrets** 里加一个 Secret，名字 `ADMIN_TOKEN`，值只能用字母和数字，带 `!`、空格或中文会直接 400。

生成一个可以用（任选一种，生成的都是一串 64 位十六进制字符）：

Linux / macOS 终端：
```bash
openssl rand -hex 32
```

Windows PowerShell：

```powershell
[guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N")
```

#### 6. 推代码，自动部署

连上仓库之后，Cloudflare 会自动部署一次，不用你推代码。部署脚本会生成配置、跑 D1 建表、部署 Worker。建表是部署脚本自动跑的（跑仓库里 `migrations/0001_init.sql` 的语句），你不用自己去 D1 控制台执行 SQL。几十秒后拿到一个 `*.workers.dev` 域名，也可以在控制台绑定自己的域名。

以后改了代码想更新，就推到 `main`。推就是把改动传到 GitHub 上你那个 Fork 的仓库里，有三种办法：

- **GitHub 网页上（不用装东西）：** 打开你 Fork 的仓库，点开任意文件，点铅笔图标按个空格，点 **Commit changes**。
- **电脑上用命令：** 在代码文件夹里跑 `git add .`、`git commit -m "更新"`、`git push origin main`。
- **GitHub Desktop：** 点一下 Push 按钮。

推完 Cloudflare 会自动重新部署，几十秒后打开网址就是新版。

部署完去 **Settings → Bindings** 看一眼，正常情况下 D1（`DB`）和 KV（`KV`）已经自动加上了。要是没有，就手动加：**Add binding → D1 database → `DB` → `shelf`**，和 **Add binding → KV namespace → `KV` → `shelf`**。

## 总结

Shelf 就是一个轻量短链服务：把长网址转成自定义短链接发给朋友或自己，顺便把常用网址都存在这里。跑在 Cloudflare Workers + D1 + KV 上，不用 VPS，免费额度够日常用。

部署用 Git 集成，全程网页操作，不用装东西。也不用把真实 ID 写进仓库，部署脚本自动建表、自动上线。

---

> 本文首发于 [Velox 的极客空间](https://222382.xyz)。

