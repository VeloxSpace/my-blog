---
title: VeloxUnlock：自己写的流媒体与 AI 解锁检测
author: Velox
pubDatetime: 2026-12-26T23:28:00+08:00
slug: veloxunlock-unlock-check
featured: true
draft: false
tags:
  - 开源项目
  - 流媒体
  - VPS
  - Github
description: VeloxUnlock 是我自己写的解锁检测工具，Go 单文件、79 个探针，测 AI、流媒体、音乐等服务的解锁情况，支持原生与 WARP 两路出口对比，IPv4、IPv6 分开跑。
---

测节点解锁，之前一直用现成脚本。问题有两个：一是判定不准，Spotify、DMM 这类老是报错或者假报；二是有些检测站是大陆个人新站，在浏览器里跑会拿你的 IP 和线路信息，这种不敢用。

干脆自己写一个。[VeloxUnlock](https://github.com/VeloxSpace/VeloxUnlock) 是 Go 写的单文件程序，79 个探针，测 AI、流媒体、音乐、社交、商店这些服务的解锁情况，支持原生和 WARP 两路出口对比，IPv4、IPv6 分开跑。

功能：

- 79 个探针，AI、流媒体、音乐、社交、商店分组显示，带地区码判定
- 原生 vs WARP 两路对比，Delta 列直接看走 WARP 变好还是变差
- IPv4、IPv6 分开测，SOCKS5 代理远程 DNS
- 一条命令跑，下载验 sha256，测完自动清理不留文件
- 表格和 JSON 两种输出，进度实时显示，测完进程退干净
- 五平台二进制（Linux/macOS/Windows，amd64/arm64）

![VeloxUnlock 检测结果对比表](https://pub-65eb3861e8d64d24a3280e55bd221735.r2.dev/blog-img-1798298857712.jpg)
*原生与 WARP 两路出口对比，同一台机器两路判定并排看。*

判定口径说清楚，免得误读：

- 带地区码的 UNLOCK、REGION、PARTIAL 是调各家真实接口测的，基本可信。
- REACH 只代表首页能打开，不等于解锁，只能参考。
- Google Play 和 Spotify 的接口不给地区，这两项按出口 IP 的国家判定，证据里会标明是推断，不是接口实测。

velkeep 面板的流媒体检测就是引用它，运行时拉最新 Release、校验后运行，缓存只留最新一份。VeloxUnlock 发新版，velkeep 不用改，自动跟上。

项目开源，AGPL-3.0：

**[VeloxSpace/VeloxUnlock](https://github.com/VeloxSpace/VeloxUnlock)**

---

本文首发于 [VeloxSpace](https://222382.xyz)
