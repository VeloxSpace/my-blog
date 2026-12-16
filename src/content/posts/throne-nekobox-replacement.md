---
title: 🚀[实战] NekoBox 停更后，我换Throne：双核通杀与 8 条路由配置
author: Velox
pubDatetime: 2026-12-08T00:30:00+08:00
slug: throne-nekobox-replacement
featured: true
draft: false
tags:
  - Android
  - Throne
  - NekoBox
  - sing-box
  - Xray-core
  - 网络分流
  - 隐私安全
description: NekoBox 1.4.2 是最后一版，Throne for Android 与它并存试用。实测：聚合链接六条全通，TCP XHTTP 三条在 Xray 核下也通，sing-box + Xray 双核都通；注意预设里多路复用默认开启，关掉再更新订阅；另附 8 条路由配置档，一键导入。
---

NekoBox 作者 MatsuriDayo 在 2026-11-21 归档了项目，1.4.2 是最后一版。sing-box 本体还在更新，客户端不跟进内核版本，迟早会掉队。

我先试的是 Throne for Android 2.1.1（2026-12-02，arm64-v8a），它是 NekoBox 的正统后续，sing-box + Xray 双核，界面和 NekoBox 很像，只是更丰富。NekoBox 不用卸，两个并存，先用聚合链接逐个测。

下载地址：https://github.com/throneproj/ThroneForAndroid/releases

去发布页下最新版，选 arm64-v8a 那个 APK。本文实测的是 2.1.1，新版出来就下新版，别盯着这版。

---

## 一、实测结果：全通

聚合链接导进来，先测了六条，全通：

- Hy2 跳端口、TUIC v5：通，测速正常
- SS-2022、Vless-gRPC、Vless-reality、VMess-Argo：通，测速正常

这六条在 NekoBox 上也通，节点本身没问题，Throne 这边一样能用。

## 二、注意：多路复用默认开启

只提醒一点，导入之前先看预设：**「设置 → 预设」里多路复用（Multiplex）的默认开启别开着。**

它是开着的时候，导入的节点就跟着开。SS-2022、VLESS-gRPC、VMess-Argo 各自的编辑页里开关都是开着的，TCP 三条会报 `connection reset by peer` / `EOF`，测速不通。逐个关掉，三条立刻全通。

**注意两点：**

1. 「设置 → 预设」里把多路复用配置的默认开启关掉，再更新一次订阅，节点就不会再自动打开多路复用，实测就是这样。不要再打开它，不然 TCP 不通。
2. Hy2、TUIC 是 UDP，不走多路复用，所以不受影响。

## 三、TCP XHTTP 三条：Xray 核下也通，双核通杀

上面五条走的是 sing-box 核，XHTTP 这三条走的是 Xray 核，在 Throne 的分组里测的。

- vless-xhttp-tcp、vless-xhttp-udp、vless-xhttp-argo：全通：

三条下面都标着 `VLESS (Xray)`，就是 Xray 核在跑。sing-box 那五条通，Xray 这三条也通，两个核在同一个客户端里都通，这就是 Throne 双核的好处，不用换客户端就能吃两种核的节点。

---

## 四、通用与 TUN

侧边栏「设置 → 通用」：运行模式保持 `VPN`，网络变化 / 睡眠唤醒时重置出站连接开着，「允许应用绕过 VPN」保持关闭。电池优化里把 Throne 设为无限制，后台锁定卡片。

「设置 → TUN / VPN」：

- Tun IPv6：关
- MTU：1500

---

## 五、DNS：保持全局，别改自定义

「设置 → DNS」，保持全局 DNS 设置：

```text
远程 DNS：https://8.8.8.8/dns-query
或者添加: https://dns.google/dns-query
直连 DNS：223.5.5.5
默认 DNS 服务器：远程 DNS
```

- 启用 DNS 路由：开
- FakeDNS： 开
>FakeDNS 这条是实测踩出来的: 我服务端脚本里 Gemini、Play 是靠域名分流走 WARP 的。FakeDNS 关着时，Throne 先在手机这边把域名查成 IP 再送给节点，服务端认不出是 Gemini，就走原生 IP 出去，Gemini 报“不支持此国家/地区”。打开 FakeDNS、断开重连后，Gemini 立刻正常。

---

## 六、路由：先下 China，再导 8 条配置档

### 1. 直接选 China 下载官方分流

这是最省事的一步，不用自己一条一条写：

侧边栏「路由」→ 右上角下载配置 → 选 `China` → 自动更新开着 → 确定 → 点一下 `Bypass China` 卡片，让蓝勾落到它上面。

这样就拿到官方 4 条规则的 `Bypass China`：私有 IP 直连、被封网站走代理、中国域名和 IP 直连，默认出站走代理。
>新手下载官方的路由配置基本够用，想加屏蔽防护的，继续执行第 2 步。

### 2. 再导 Velox 的 8 条配置档

官方 `Bypass China` 只有分流，没有屏蔽。我自己编辑规则了，一共 8 条，顺序就是生效顺序，屏蔽在前，分流在后：

1. 小米遥测屏蔽：17 条域名，`sec.miui.com` 等，reject
2. WebRTC 屏蔽：关键词 `stun`、`turn`、`rtc`，reject
3. 屏蔽 QUIC：UDP 443，reject
4. 屏蔽广告：`geosite-category-ads-all`，reject
5. 中国 Play 商店走代理：`googleapis.cn`，proxy
6. 被封网站走代理：`geosite-category-anticensorship`，proxy
7. 局域网直连：私有 IP，direct
8. 中国直连：`geoip-cn`、`geosite-cn`、`geosite-geolocation-cn`，direct

点下面这条链接，Throne 会直接问你要不要导入：

```text
throne://route/eyJraW5kIjoidGhyb25lLXJvdXRlLXByb2ZpbGUiLCJ2IjoxLCJuYW1lIjoiVmVsb3gtQnlwYXNzQ2hpbmEtQmxvY2siLCJkZWZhdWx0X291dGJvdW5kIjoicHJveHkiLCJydWxlcyI6W3sibmFtZSI6IuWwj-exs-mBpea1i-Wxj-iUvSIsInR5cGUiOiJjdXN0b20iLCJhY3Rpb24iOiJyZWplY3QiLCJkb21haW5fc3VmZml4IjpbInNlYy5taXVpLmNvbSIsImZsYXNoLnNlYy5taXVpLmNvbSIsInRyYWNraW5nLm1pdWkuY29tIiwiZGF0YS5taXN0YXQueGlhb21pLmNvbSIsImNsb3Vkc2VydmljZS5taXVpLmNvbSIsIm1pc3RhdC54aWFvbWkuY29tIiwiYWJ0ZXN0Lm1pc3RhdC54aWFvbWkuY29tIiwiYXBpLmFkLnhpYW9taS5jb20iLCJzZGtjb25maWcuYWQueGlhb21pLmNvbSIsInRyYWNraW5nLmludGwubWl1aS5jb20iLCJkYXRhLm1pc3RhdC5pbnRsLnhpYW9taS5jb20iLCJmcmF1ZC1kZXRlY3Rpb24uZW5naW5lLm1pdWkuY29tIiwiZGV0ZWN0aW9uLWFpZ2MuZW5naW5lLm1pdWkuY29tIiwidmlydXMtZW5naW5lLnNlYy5taXVpLmNvbSIsIm5vdGlmeS5zZWMubWl1aS5jb20iLCJkbS53by5jb20uY24iLCJsb2MubWFwLmJhaWR1LmNvbSJdfSx7Im5hbWUiOiJXZWJSVEPlsY_olL0iLCJ0eXBlIjoiY3VzdG9tIiwiYWN0aW9uIjoicmVqZWN0IiwiZG9tYWluX2tleXdvcmQiOlsic3R1biIsInR1cm4iLCJydGMiXX0seyJuYW1lIjoi5bGP6JS9UVVJQyIsInR5cGUiOiJjdXN0b20iLCJhY3Rpb24iOiJyZWplY3QiLCJuZXR3b3JrIjoidWRwIiwicG9ydCI6NDQzfSx7Im5hbWUiOiLlsY_olL3lub_lkYoiLCJ0eXBlIjoiY3VzdG9tIiwiYWN0aW9uIjoicmVqZWN0IiwicnVsZV9zZXQiOlsiZ2Vvc2l0ZS1jYXRlZ29yeS1hZHMtYWxsIl19LHsibmFtZSI6IuS4reWbvVBsYXnllYblupfotbDku6PnkIYiLCJ0eXBlIjoiY3VzdG9tIiwiYWN0aW9uIjoicm91dGUiLCJvdXRib3VuZCI6InByb3h5IiwiZG9tYWluX3N1ZmZpeCI6WyJnb29nbGVhcGlzLmNuIl19LHsibmFtZSI6Iuiiq-Wwgee9keermei1sOS7o-eQhiIsInR5cGUiOiJjdXN0b20iLCJhY3Rpb24iOiJyb3V0ZSIsIm91dGJvdW5kIjoicHJveHkiLCJydWxlX3NldCI6WyJnZW9zaXRlLWNhdGVnb3J5LWFudGljZW5zb3JzaGlwIl19LHsibmFtZSI6IuWxgOWfn-e9keebtOi_niIsInR5cGUiOiJjdXN0b20iLCJhY3Rpb24iOiJyb3V0ZSIsIm91dGJvdW5kIjoiZGlyZWN0IiwiaXBfaXNfcHJpdmF0ZSI6dHJ1ZX0seyJuYW1lIjoi5Lit5Zu955u06L-eIiwidHlwZSI6ImN1c3RvbSIsImFjdGlvbiI6InJvdXRlIiwib3V0Ym91bmQiOiJkaXJlY3QiLCJydWxlX3NldCI6WyJnZW9pcC1jbiIsImdlb3NpdGUtY24iLCJnZW9zaXRlLWdlb2xvY2F0aW9uLWNuIl19XX0
```

导入后点一下 `Velox-BypassChina-Block`，让蓝勾落到它上面，再点「更新远程规则集」，不然 `geosite-cn` 那些规则集是空的。

### 3. 另外几条路由可以删了吗

可以删 `Bypass China` 和 `Proxy China Blocked`，`Velox-BypassChina-Block` 里已经包含了 `Bypass China` 的分流规则。`Default` 留着别删，它是 0 条规则的全代理，排障、测节点的时候用得上。

删之前确认两件事：蓝勾已经在 `Velox-BypassChina-Block` 上，点进去能看到 8 条规则全在。

---

## 七、验证

1. 连上节点，逐个测速，六条加 XHTTP 三条都通。
2. 浏览器打开 `browserleaks.com/dns` 和 `browserleaks.com/webrtc`，确认 DNS 没漏本地，WebRTC 没漏真实本地 IP。
3. 国内 App 打开是直连，海外是代理，日志里看得到 `[direct]` / `[proxy]`。

调完后去「备份与恢复 → 创建备份」，导出 `.thrbackup`，重装、换机都能直接恢复。

---

## 八、声明

这篇只是我自己在 Redmi 上用着合适，Throne 2.1.1、聚合链接那几条节点、我这套 8 条路由，换到你那儿不一定一样。

安卓客户端很多，NekoBox、Hiddify、Karing、v2rayNG 这些各有各的顺手，节点、网络、手机也不一样，结果也会不一样。照着做之前先备份，觉得不合适就换回自己原来那个，不用硬跟。

---

> 本文首发于 [Velox 的极客空间](https://222382.xyz)。

