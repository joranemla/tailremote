<p align="center">
  <a href="https://joranemla.github.io/tailremote/"><img src="docs/assets/banner.svg" alt="tailremote" width="100%"></a>
</p>

<p align="center"><a href="https://joranemla.github.io/tailremote/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# tailremote · 最快的远程桌面

**The fastest remote desktop** — 0.5 MB 原生主机（macOS · Windows · Linux），走 Tailscale 与局域网；HEVC 编码 + WebRTC 传输 + 虚拟显示器。

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-tailremote-7c3aed?style=flat-square)](https://github.com/joranemla/tailremote)

</div>

---

## 它是什么

TailRemote 是一个**超轻量远程桌面**：主机端只有一个 0.5 MB 的原生程序，
通过 Tailscale 或局域网直连，HEVC 视频编码 + WebRTC 传输，延迟低、画质好。

- **0.5 MB 原生主机**：macOS / Windows / Linux
- **HEVC 编码 + WebRTC**：低延迟高画质
- **虚拟显示器**：无头机器也能用
- **多端客户端**：iPad / Android / 桌面 / Steam Deck
- **Tailscale & LAN**：自动发现

## 快速开始

```bash
git clone https://github.com/joranemla/tailremote
cd tailremote

# macOS（Swift 5.10+ / Xcode CLT + CMake）
./tailrtc/scripts/build_mbedtls_min.sh
./macos/install.sh
open ~/Applications/TailRemote.app

# 用 CLI
tailremote start
tailremote status
```

## 目录

| 路径 | 作用 |
|---|---|
| `macos/` · `linux/` | 主机端（Swift / C） |
| `tailrtc/` · `tailvision/` | WebRTC 编解码 / 显示 |
| `shared/` · `scripts/` | 共享代码 / 构建脚本 |
| `docs/` | 文档 |

## 常见问题

**tailremote 是什么？** — 超轻量远程桌面，0.5MB 主机，Tailscale / LAN 直连。

**支持哪些系统？** — 主机端 macOS / Windows / Linux；客户端 iPad / Android / 桌面 / Steam Deck。

## 许可

AGPL-3.0，见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
