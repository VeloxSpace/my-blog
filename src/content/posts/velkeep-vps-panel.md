---
title: velkeep：纯 Bash 写的 VPS 管理面板
author: Velox
pubDatetime: 2026-03-01T12:00:00+08:00
modDatetime: 2026-12-26T17:15:00+08:00
slug: velkeep-vps-panel-release
featured: true
draft: false
tags:
  - VPS
  - Linux
  - 开源项目
  - 运维脚本
  - Github
description: velkeep 是我自用的 VPS 管理面板，纯 Bash、单文件、零常驻。SSH 审计告警、资产备份跨机恢复、流媒体解锁检测、证书与系统维护收在一个终端菜单里，Ubuntu / Debian 可用。
---

velkeep 是我给自己 VPS 写的终端管理面板，原名 Velox-VPS-Panel，2026 年 12 月改名 velkeep。纯 Bash、单文件、没有常驻进程，装完输 `vk` 打开（`velkeep` 全名和旧命令 `velox` 也行）。

项目在 GitHub 开源：

**[VeloxSpace/velkeep](https://github.com/VeloxSpace/velkeep)**

![velkeep 面板主菜单](https://pub-65eb3861e8d64d24a3280e55bd221735.r2.dev/blog-img-1798293881249.jpg)
*velkeep 面板主菜单，23 个功能分五组，输编号进入。*

---

## 它能干什么

不是探针，是直接动系统的运维工具。常用的是这几块：

### SSH 审计与登录告警

- 从日志里揪爆破 IP，支持拉黑，Bash 防爆破 / Fail2Ban
- 查看当前 SSH 会话，异常连接可踢出
- 一键部署 Telegram 登录 / 开机告警

### 备份与跨机恢复

- 扫端口和大文件，选资产打包（节点配置、面板数据、Acme 证书等），可选加密
- 新机执行 `vk restore` 解包恢复并拉起相关服务，换机不用从头配

### 网络与代理周边

- 流媒体 / AI 解锁检测：菜单 11 号自动拉我另一个项目 [VeloxUnlock](https://github.com/VeloxSpace/VeloxUnlock) 的最新版，原生与 WARP 出口对比，IPv4 / IPv6 分开测
- WARP / Argo 状态查看（只看不部署，不干预节点本身）
- NextTrace 回程 / 去程排障，BBR 与 TCP/UDP 参数调优

### 证书与系统维护

- Acme 证书列表与续签
- 系统更新、日志/缓存清理，包管理自动识别 apt / dnf / yum
- vnstat 流量统计与阈值 Telegram 报警

输入有格式校验，非法输入拦在菜单层；危险操作才二次确认，提示都是大白话，输 0 返回。

---

## 一键安装

在 VPS 上用 root 执行：

```bash
bash <(curl -sL https://raw.githubusercontent.com/VeloxSpace/velkeep/main/install.sh)
```

装完输 `vk` 打开面板。卸载在主菜单按 `U`，只删面板和它自己的定时任务，vnstat 历史、Swap、主机名和你自己的定时任务默认保留。

---

## 写在最后

velkeep 是我实机天天在用的工具，功能都是自己踩坑后加的，还在持续迭代，以仓库为准。帮你省过搬家或排障时间的话，去仓库点个 Star 就是最大支持；有想法或 Bug 欢迎开 Issue。

**[项目主页：VeloxSpace/velkeep](https://github.com/VeloxSpace/velkeep)**

---

本文首发于 [VeloxSpace](https://222382.xyz)
