---
title: AetherCore：双核代理部署与原生 WARP 分流
author: Velox
pubDatetime: 2026-12-13T18:00:00+08:00
slug: aethercore-dual-core-warp
featured: true
draft: false
tags:
  - AetherCore
  - Xray-core
  - sing-box
  - WARP
  - Argo
  - VPS
  - 代理协议
description: AetherCore 是我从零设计的双核代理编排引擎：浏览器 5 步向导编排、Xray 与 Sing-box 双核单进程合并、零守护原生 WireGuard WARP 分流、18 种协议四梯队、命令即配置存档。真机全循环实测，GPL-3.0 开源。
---

市面上的代理一键脚本并不算少，但在自己长期折腾 VPS 的过程里，总会反复遇到几件让人难受的事：

1. **进程与内存碎裂**：每加一个协议就多起一个进程，或者为了兼顾 Xray 与 Sing-box 的特性同时跑好几套互不相通的脚本，小内存 VPS 动辄吃紧。
2. **官方 WARP 客户端过于沉重**：装一个 `warp-svc` 常驻守护进程，内存占用高、重启容易叠加残留，而且跟代理内核之间的分流路由总显得别扭。
3. **改一次配置等于重头再来**：以前跑过的一行命令过几个月就忘了当时怎么配的；换个端口、换套证书或者临时开关一下隧道，要么手工啃几百行 JSON，要么干脆卸载重装。
4. **边缘细节经不起真机拷打**：自签证书订阅被客户端域名校验拦死、切回自签却忘了删 `acme.sh` 续签定时任务、卸载删不干净 `iptables` 跳跃规则和虚拟内存残留……

我之前先后自己写过闭源和开源的脚本，踩过不少真机坑，也攒了一套自己顺手的工作流。后来干脆把这些积累的实战经验推倒重来，从零设计了一套新的项目——**AetherCore**。

它面向愿意自己掌控配置的用户，不是点几下就完事的傻瓜面板。整套东西只做三件事：**双核合并部署、防呆校验、部署记录可导出恢复**。

- **在线编排控制台**：[https://veloxspace.github.io/AetherCore/](https://veloxspace.github.io/AetherCore/)
- **完整使用手册**：[https://veloxspace.github.io/AetherCore/docs/](https://veloxspace.github.io/AetherCore/docs/)
- **GitHub 开源仓库**（GPL-3.0）：[https://github.com/VeloxSpace/AetherCore](https://github.com/VeloxSpace/AetherCore)
- **Telegram 交流**：[@Velox95](https://t.me/Velox95)

![AetherCore 配置向导](https://pub-65eb3861e8d64d24a3280e55bd221735.r2.dev/blog-img-1798295459575.jpg)
*AetherCore 向导第一步：四个场景预设选一个填好大半，右侧实时拓扑摘要，检查通过可直接生成部署命令。*

---

## 一、核心架构：纯静态前端编排 + 单实例双核合并

AetherCore 刻意不做常驻 Web 后台面板——VPS 上不跑任何多余的 Node、Nginx 或 Panel 服务，防止额外内存开销和端口暴露风险。

整套编排逻辑完全运行在浏览器的纯静态 5 步向导里（支持「极简白 / 曜石黑」双主题），而服务器端只保留两个核心进程：

- **Xray-core**（`ac-xray`）：所有勾选的 Xray 协议自动合流至同一份 `/etc/aethercore/xray.json`
- **Sing-box**（`ac-singbox`）：所有勾选的 Sing-box 协议自动合流至同一份 `/etc/aethercore/sing-box.json`

无论勾选 2 个协议还是 18 个协议全开，Xray 的协议合并成一个进程、sing-box 的协议合并成一个进程，同一内核不重复起进程。再配合纯前端生成的紧凑配置参数（`AC_CFG`）与服务器端轻量 Python/Bash 引擎（`apply_cfg.py` + `aether` CLI），部署结果高度确定、可预期。

按需装核，不背包袱：只勾一个内核的协议时，另一个内核根本不下载、不安装——比如只选 Xray 协议，机器上就没有 sing-box 二进制，`aether update` / `upgrade` 也自动跳过它。双核是能力上限，不是每台机器的必装清单。

---

## 二、零守护原生 WireGuard WARP：把“稳”和“省内存”做到实处

用过官方 WARP 客户端的都知道，`warp-svc` 本身就是一个不小的常驻包袱。AetherCore 采用的思路是**彻底放弃 `warp-svc`，直接由 Xray 与 Sing-box 内核加载原生 WireGuard 出站**：

- **零额外守护进程**：部署时直连 Cloudflare `v0a2158` 注册接口（受限时自动降级走 `wgcf`），拿到 WireGuard 私钥、客户端 IP 与 `reserved` 字节后，直接写进内核配置。
- **单核兜底不缺席**：即便在一台只安装了 Xray、完全不装 `sing-box` 二进制的机器上，脚本和热切换引擎也会通过标准库 `python3` 内置实现的 RFC 7748 X25519 算法生成合法密钥对，不依赖内核二进制也能完成直连注册。
- **双核独立凭据，彻底解决并发抢握手**：实测中曾遇到一个隐蔽坑——如果 Xray 与 Sing-box 共用同一把 WireGuard 私钥并发向同一 Cloudflare PoP 握手，会导致会话互相挤占甚至长时断流。AetherCore 在底层把两套凭据完全隔离开（`warp_sb.json` 与 `warp_xr.json`），两核错峰启动，并各自暴露本机回环探针（`127.0.0.1:40000` 与 `40001`）。
- **分应用精细分流 + 看门狗自愈**：内置 11 项高频应用分组（ChatGPT/OpenAI、Gemini、Claude、Netflix、Disney+、TikTok、YouTube、Meta、X/Reddit、Prime/Spotify、Google/Play）以及自定义域名规则，支持一键 `aether warp <模式>` 热切换；看门狗每 60 秒分别探测双核出口，连续 3 次不通只重启故障的那一核（带 600 秒防抖冷却），热切换失败还会自动触发重新注册新凭据兜底。

对于 Gemini 容易遇到地区风控的场景，也单独提供了 Sing-box 侧 `prefer_ipv6` 优先解析开关。

---

## 三、18 种协议矩阵：为什么按“四梯队”设计

协议并不是越多越高级，不同网络环境需要不同安全等级的协议。AetherCore 内置了 **Xray-core（10 种）+ Sing-box（8 种）共 18 种精选协议**，但并不鼓励盲目全开，而是按安全与抗检测能力划成四个梯队：

| 安全梯队 | 代表协议 | 核心定位 |
| :--- | :--- | :--- |
| **第一梯队：隐蔽优先主力（9 个）** | `VLESS+XHTTP+TCP`、`VLESS+XHTTP+UDP/H3`、`VLESS+XHTTP+Reality`、`NaiveProxy`、`VLESS+TCP+Reality` *(Xray / Sing-box)*、`AnyTLS` / `Any-Reality`、`Hysteria2` | 日常翻墙主力首选。XHTTP 排第一：能过 CDN/Argo、上下行分离、XMUX 形态像浏览器；NaiveProxy 复用 Chrome 栈、强制 CA 真证书；Reality 直连场景首选但 IP 露面（固定 `xtls-rprx-vision` 流控，Xray 版可选后量子 `ML-KEM-768`）；AnyTLS 系列动态包长填充；Hysteria2 直连 UDP 按隐蔽排本梯队末尾，晚高峰速度仍强，带原生 `mport` 端口跳跃。 |
| **第二梯队：成熟 TLS + 传输层封装（6 个）** | `VLESS+WS+TLS`、`VLESS+gRPC+TLS`、`VMess+WS+TLS`、`VMess+WS`、`Trojan+TCP+TLS`、`TUIC v5` | 适合多客户端兼容与中转兜底（其中 `WS` 系列支持接入 Cloudflare Argo 隧道，`gRPC`、`Trojan` 与 `TUIC v5` 为直连 TLS，不走 Argo）；TUIC 与 Hysteria2 同为直连 UDP、IP 露面，按隐蔽排靠后，晚高峰速度仍强。 |
| **第三梯队：纯现代对称加密（2 个）** | `Shadowsocks 2022` *(Xray / Sing-box)* | AEAD-2022 套件，无证书依赖、CPU 开销极低，适合海外低负载互连与前置中转。 |
| **第四梯队：明文 / 特殊用途（1 个 + 1 特例）** | `Socks5`、`XHTTP security=none` *(未开 ML-KEM)* | **严禁国内公网直连**。之所以保留 `Socks5`，是为了链式代理纯净落地、指纹浏览器或仅本机回环（`127.0.0.1`）转发场景——不仅在面板中挂了红色「明文·慎用」警示，选 `127.0.0.1` 时还会自动跳过防火墙放行并绑定回环地址导出。 |

值得一提的是**订阅收敛的工程诚实性**：同一套部署下，Base64 与单节点列表会完整输出全部节点；但导出 `Clash Meta / Mihomo` 时会自动过滤内核暂不支持的 `NaiveProxy` 与 `Any-Reality`，导出 `Sing-box` 时会自动过滤 `XHTTP` 及开启了 `ML-KEM-768` 的节点——宁可按目标内核边界提前剔除，也绝不把客户端加载即报错的“坏配置”塞进订阅文件里。

---

## 四、一些不妥协的工程细节

真正用起来顺不顺手，往往取决于那些平时不显山露水、出问题时却能救命的细节：

1. **命令即配置存档，且把敏感信息锁在服务器**
   网页第 5 步真正拿来部署的只有前两项（「一行极简命令」与「完整独立部署脚本」），后四个客户端页签在浏览器里明确标注为「结构预览」。因为真实公网 IP、Reality/ML-KEM 密钥和 192-bit 随机订阅 Token 只在服务端生成与保留，不回写进 `aether cmd`——这样你日后无论把部署命令保存下来迁移新机，还是复制出来发人排障，都不用担心顺手把订阅 Token 泄了；反向导入时还有「来源闸门 + 白名单 Schema」拦截，防止外部或格式错乱的指令污染本地状态。

2. **证书切换与归档机制，不烧 Let's Encrypt 限额**
   支持 `sslip.io` 免域名可信证书、自签 P-384（带 `pcs=` 指纹钉扎，订阅自动回落纯 HTTP 确保 GUI 客户端拉取一次过）、`acme.sh` HTTP-01 / CF / 阿里云 DNS API 以及手动证书。每次签发过的 ACME 证书都会本地归档；从 ACME 切回自签或手动证书时，会自动清理该域名的 `acme.sh` 续签注册避免 60 天后证书被暗中覆写；日后再切回 ACME 或换回旧域名，直接从归档恢复证书与续签任务，不反复触发签发限流。

3. **单点防呆的 Cloudflare Argo 隧道**
   无论是临时隧道（`trycloudflare.com`，支持重启由 `ac-argo-sync` 自动刷新订阅）还是固定隧道（`HTTP/2` / `QUIC`），一次只绑定一个承载协议（`SB-VMess-WS`、`XR-VMess-WS`、`XR-VLESS-WS`，或固定隧道专属的 `XR-XHTTP-TLS`），服务端自动为承载节点剥离源站 TLS、其余直连协议丝毫不受影响；执行 `aether argo off` 关闭隧道时自动复原原节点 TLS。

4. **彻底接管，也彻底离开**
   安装阶段注入 1GB SWAP 防 OOM、内存自适应 BBR + TFO 与原子备份机制；更新时支持 `aether update` 一键升级程序与双核且保留所有身份态与 Token；一旦你想清空机器，执行 `aether del` 会无条件清理服务单元、DNAT `aethercore-hop` 规则、放行端口、双核与二进制、证书目录、SWAP 与写入的 sysctl 调优行，干干净净退场。

---

## 五、系统支持与快速开始

AetherCore 面向运行 `systemd` 的主流 Linux 发行版（`Debian 11/12+`、`Ubuntu 20.04/22.04/24.04+`、`Rocky / AlmaLinux / Fedora / CentOS 7+ / RHEL`），兼容 `x86_64`、`aarch64` 与 `armv7l`（不支持 `Alpine / OpenRC` 或非 systemd 容器）。

使用方式很简单：打开在线控制台编排好拓扑，复制一行命令在 `root` 终端运行即可：

- **在线控制台**：[https://veloxspace.github.io/AetherCore/](https://veloxspace.github.io/AetherCore/)
- **详细实战手册**：[https://veloxspace.github.io/AetherCore/docs/](https://veloxspace.github.io/AetherCore/docs/)

部署完成后，日常运维只需记住一个命令入口：`aether`（`status` / `nodes` / `sub` / `sub-reset` / `warp` / `argo` / `update` / `upgrade` / `restart` / `cmd` / `del`）。

如果你也在寻找一套克制、透明、不瞎折腾宿主机环境、又把现代协议与原生 WARP 分流打磨到位的方案，欢迎去 GitHub 仓库翻看源码与文档，有问题或建议也欢迎在 Telegram 交流。

---
> 本文首发于 [VeloxSpace](https://222382.xyz)。

