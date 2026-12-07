---
title: 🚀[实战] NekoBox 停更后，Throne 接班：实测多路复用坑与路由配置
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
  - 网络分流
  - 隐私安全
description: NekoBox 1.4.2 是最后一版，Throne for Android 与它并存试用。实测：三条 TCP 节点测速报 EOF / connection reset，根因是预设里多路复用默认开启，关掉预设再更新订阅就通；另附 8 条路由配置档，一键导入。
---

NekoBox 作者 MatsuriDayo 在 2026-11-21 归档了项目，1.4.2 是最后一版。sing-box 本体还在更新，客户端不跟进内核版本，迟早会掉队。

我先试的是 Throne for Android 2.1.1（2026-12-02，arm64-v8a），它是 NekoBox 的正统后续，sing-box + Xray 双核，界面和 NekoBox 很像，只是更丰富。NekoBox 不用卸，两个并存，先用聚合链接逐个测。

下载地址：https://github.com/throneproj/ThroneForAndroid/releases

去发布页下最新版，选 arm64-v8a 那个 APK。本文实测的是 2.1.1，新版出来就下新版，别盯着这版。

SHA256（2.1.1 这版的）：`6419056515b3091d58c392b7c690edaf0f8e2a6d43f70994c2ead9b942e9c171`，新版对照该版 Assets 里的 `SHA256SUMS` 验一下。
---

## 一、实测结果：UDP 通，TCP 挂

聚合链接导进来，先测了五条：

- Hy2 跳端口、TUIC v5：通，测速正常
- SS-2022、VLESS-gRPC、VMess-Argo：测速报 `connection reset by peer` / `EOF`，不通

但这三条在 NekoBox 上全通，在 v2rayN 上也通，上传也有数值，节点本身没问题。

## 二、真因：每个节点里单独开着多路复用

先排掉的说法，都不对：

- uTLS 指纹从 `chrome` 改回默认，还是不通
- 服务模式改成仅代理、浏览器走 SOCKS5 `127.0.0.1:2080`，还是不通，TUN 不是问题
- 换 Xray 核心那步还没走到，找到真因就不用换了

最后找到的根因在预设里：**「设置 → 预设」里多路复用（Multiplex）的默认开启是开着的，导入的节点就跟着开。SS-2022、VLESS-gRPC、VMess-Argo 各自的编辑页里开关都是开着的，逐个关掉，三条立刻全通。**

**注意两点：**

1. 「设置 → 预设」里把多路复用配置的默认开启关掉，再更新一次订阅，节点就不会再自动打开多路复用，实测就是这样。不要再打开它，不然 TCP 又不通。
2. Hy2、TUIC 是 UDP，不走多路复用，所以没受影响。这正好对上只有 TCP 三条挂的现象。

---

## 三、通用与 TUN

侧边栏「设置 → 通用」：运行模式保持 `VPN`，网络变化 / 睡眠唤醒时重置出站连接开着，「允许应用绕过 VPN」保持关闭。电池优化里把 Throne 设为无限制，后台锁定卡片。

「设置 → TUN / VPN」：

- Tun IPv6：关
- MTU：1500

---

## 四、DNS：保持全局，别改自定义

「设置 → DNS」，保持全局 DNS 设置：

```text
远程 DNS：https://8.8.8.8/dns-query
或者添加: https://dns.google/dns-query
直连 DNS：223.5.5.5
默认 DNS 服务器：远程 DNS
```

启用 DNS 路由开着，FakeDNS 关着。路由配置档里不用再选自定义 DNS，自定义是给某个配置档单独换 DNS 用的，这里没这个需求。

---

## 五、路由：先下 China，再导 8 条配置档

### 1. 直接选 China 下载官方分流

这是最省事的一步，不用自己一条一条写：

侧边栏「路由」→ 右上角下载配置 → 选 `China` → 自动更新开着 → 确定 → 点一下 `Bypass China` 卡片，让蓝勾落到它上面。

这样就拿到官方 4 条规则的 `Bypass China`：私有 IP 直连、被封网站走代理、中国域名和 IP 直连，默认出站走代理。

### 2. 再导 Velox 的 8 条配置档

官方 `Bypass China` 只有分流，没有屏蔽。我把 NekoBox 那边的规则全挪过来了，一共 8 条，顺序就是生效顺序，屏蔽在前，分流在后：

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

## 六、验证

1. 连上节点，逐个测速，TCP 三条不再报 EOF / reset。
2. 浏览器打开 `browserleaks.com/dns` 和 `browserleaks.com/webrtc`，确认 DNS 没漏本地，WebRTC 没漏真实本地 IP。
3. 国内 App 打开是直连，海外是代理，日志里看得到 `[direct]` / `[proxy]`。

调完后去「备份与恢复 → 创建备份」，导出 `.thrbackup`，重装、换机都能直接恢复。

---

> 本文首发于 [Velox 的极客空间](https://222382.xyz)。

