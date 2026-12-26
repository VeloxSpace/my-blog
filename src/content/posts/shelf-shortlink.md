---
title: Shelf：用 Cloudflare Workers + D1 的轻量短链服务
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

![Shelf 主页](https://pub-65eb3861e8d64d24a3280e55bd221735.r2.dev/blog-img-1798295135839.jpg)
*Shelf 主页，六个核心功能：短链跳转、导入导出、自定义与随机短码、链接过期，全部跑在 Cloudflare 边缘。*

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

## 部署步骤 （两种方式）

不用把真实 ID 写进仓库——`wrangler.toml` 里只有占位符，真实 ID 走变量，部署脚本在部署时自动填进去、建表、部署。

### 方式一、Git 集成 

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

>部署完去 **Settings → Bindings** 看一眼，正常情况下 D1（`DB`）和 KV（`KV`）已经自动加上了。要是没有，就手动加：**Add binding → D1 database → `DB` → `shelf`**，和 **Add binding → KV namespace → `KV` → `shelf`**。

---

### 方式二、Wrangler CLI（本地 Node.js 部署）

>这种方式不用 Fork 仓库，直接拉原仓库就行

如果你想在本地自己掌控构建、预览或脚本化部署，也可以直接用 Node.js + Wrangler CLI 完成。前置条件是本机已安装 **Git** 和 **Node.js 18+**（推荐 20 / 22）。

#### 1. 拉取代码并安装依赖

在本地找一个合适的目录（比如项目盘，不建议直接丢在系统盘根目录），打开终端执行：

```bash
git clone https://github.com/VeloxSpace/Shelf.git
cd Shelf
npm install
```

#### 2. 登录 Cloudflare

```bash
npx wrangler login
```

运行后会弹出浏览器窗口，点击 **Allow** 完成授权即可。

> 注意：如果浏览器弹出 `Authorization denied`，先确认浏览器里已经登录了正确的 Cloudflare 主账号且邮箱已验证，再重新执行一次 `npx wrangler login`；或者直接在 Cloudflare 控制台 **My Profile → API Tokens** 创建一个带 Workers / D1 / KV 编辑权限的 Token，在终端里通过环境变量登录（Windows PowerShell 用 `$env:CLOUDFLARE_API_TOKEN="你的Token"`，macOS / Linux 用 `export CLOUDFLARE_API_TOKEN="你的Token"`），然后跑 `npx wrangler whoami` 确认账号已连上。

#### 3. 创建 D1 数据库和 KV 命名空间

```bash
npx wrangler d1 create shelf
npx wrangler kv namespace create KV
```

两条命令分别会打印出 D1 的 `database_id` 和 KV 的 `id`，把这两个 ID 复制记下来。

如果这个账号里之前已经建过名为 `shelf` 的 D1，不需要重复新建，跑 `npx wrangler d1 list` 和 `npx wrangler kv namespace list` 查现有 ID 就行。

#### 4. 设置环境变量并执行首次部署

> 注意：**一定要先运行 `npm run deploy`，再写 `ADMIN_TOKEN` 密钥**。因为首次部署前 Cloudflare 上还没有 `shelf` 这个 Worker，而且仓库里的 `wrangler.toml` 写的是占位符，`npm run deploy` 会生成填入真实 ID 的 `wrangler.deploy.toml`（已被 `.gitignore` 忽略，不会提交进仓库）、自动跑完 `migrations/0001_init.sql` 建表并把 Worker 部署上线。

**Windows PowerShell：**

```powershell
$env:DEPLOY_D1_DATABASE_ID="填入你的 D1 ID"
$env:DEPLOY_KV_NAMESPACE_ID="填入你的 KV ID"
npm run deploy
```

**macOS / Linux：**

```bash
export DEPLOY_D1_DATABASE_ID="填入你的 D1 ID"
export DEPLOY_KV_NAMESPACE_ID="填入你的 KV ID"
npm run deploy
```

#### 5. 生成并写入管理员密钥 `ADMIN_TOKEN`

`ADMIN_TOKEN` 只能包含**字母和数字**，不能带 `!`、空格或中文，否则登录接口会直接报 `400 Bad Request`。

生成一串 64 位纯字母数字密钥：

- **macOS / Linux：**

```bash
openssl rand -hex 32
```

- **Windows PowerShell（生成并自动复制到剪贴板）：**

```powershell
([guid]::NewGuid().ToString("N") + [guid]::NewGuid().ToString("N")) | Tee-Object -Variable k; $k | Set-Clipboard
```

然后**必须带上 `--config wrangler.deploy.toml`** 把密钥写进线上 Worker（不加 `--config` 会去读带占位符的 `wrangler.toml`）：

```bash
npx wrangler secret put ADMIN_TOKEN --config wrangler.deploy.toml
```

提示输入值时粘贴刚才生成的密钥，按回车即可看到 `Success! Uploaded secret ADMIN_TOKEN`。

#### 6. 本地预览与常见排坑

部署完成后就可以直接打开访问了：`/` 是首页，`/admin` 输入 `ADMIN_TOKEN` 进入管理面板。如果需要在本地调试，也可以运行：

```bash
npx wrangler dev --config wrangler.deploy.toml
```

启动后终端提示 `Ready on http://127.0.0.1:8787`，按 `b` 键即可在浏览器打开本地预览，按 `x` 键退出。

> 实测排坑：如果这个 Cloudflare 账号此前从来没有启用过 Workers，部署完成后直接访问默认分配的 `*.workers.dev` 域名可能会遇到全站 **Error 1101**，且后台 **Metrics** 里的 **Invocations** 和 **Asset requests** 都是 `0`（请求在边缘层就没放进 Worker）。此时在 **Cloudflare Dashboard → Workers & Pages → `shelf` → Domains** 里绑定一个托管在当前账号下的自定义域名，就可以立刻正常访问。

## 卸载与清理

如果只是测试或之后不再使用，按下面顺序可以彻底删干净，不留残留资源。**注意删除顺序：先解绑域名、再删 Worker，最后才能删 D1 数据库**（Worker 还在时，绑着它的 D1 会被保护删不掉）。

### 1. 解绑自定义域名（如果绑过）

在 **Cloudflare Dashboard → Workers & Pages → `shelf` → Domains** 里，点对应自定义域名右侧的 **`...` → Remove**；如果之后域名里还留着解析记录，去对应域名的 **DNS → Records** 里把那条记录删掉即可。

### 2. 删除云端 Worker、KV 和 D1

**命令行方式（推荐，需在 `Shelf` 项目目录内执行）：**

```bash
npx wrangler delete --config wrangler.deploy.toml
npx wrangler kv namespace delete --namespace-id 填入你的KV_ID
npx wrangler d1 delete shelf --config wrangler.deploy.toml
```

每条命令提示确认时输入 `y` 并回车。

> 注意：`wrangler d1 delete` 同样要带上 `--config wrangler.deploy.toml`；如果不加，Wrangler 会去读 `wrangler.toml` 里的 `__DEPLOY_D1_DATABASE_ID__` 占位符并报错 `Invalid uuid [code: 7400]`。如果此时你已经先删掉了本地文件夹，直接在 Cloudflare 网页端删除也可以。

**网页端方式：**

1. 打开 **Cloudflare Dashboard → Workers & Pages → `shelf` → Settings**，拉到底部点 **Delete**，输入 `shelf` 确认删除 Worker。
2. Worker 删掉之后，再去左侧 **Storage & Databases → D1 SQL Database** 和 **KV** 里分别删掉 `shelf` 数据库与对应的 KV 命名空间。

### 3. 删除本地代码文件夹（如使用 CLI 部署）

先确保终端已经退出 `Shelf` 目录（否则 Windows 会提示目录被占用无法删除）：

**Windows PowerShell：**

```powershell
cd ..
Remove-Item -LiteralPath ".\Shelf" -Recurse -Force
```

**macOS / Linux：**

```bash
cd ..
rm -rf Shelf
```

### 4. 删除 Fork 仓库（如使用 Git 集成部署）

如果之前通过 Git 集成部署过，去 GitHub 上打开你自己 Fork 出来的 `Shelf` 仓库 → **Settings** → 最底部 **Delete this repository** 即可彻底移除。

## 总结

Shelf 就是一个轻量短链服务：把长网址转成自定义短链接发给朋友或自己，顺便把常用网址都存在这里。跑在 Cloudflare Workers + D1 + KV 上，不用 VPS，免费额度够日常用。

部署支持 **Git 集成**（全程网页操作，不用装东西）和 **Wrangler CLI**（本地 Node.js 一键部署、预览和清理）两种方式，也不用把真实 ID 写进仓库，部署脚本自动建表、自动上线。

---

> 本文首发于 [VeloxSpace](https://222382.xyz)。
