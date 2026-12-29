<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# Nudgelane · 引鹿

> 哪条路该通，轻轻告诉你。  
> A cross-platform proxy client powered by the mihomo core.

Nudgelane（中文名 **引鹿**，谐音“引路”）是一个以 [mihomo](https://github.com/MetaCubeX/mihomo) 为内核的跨平台代理客户端：
兼容 Outline 访问密钥与 Clash / mihomo 配置，支持**按应用白名单**，并希望在某个应用**直连失败**时轻声提醒你——
“要不要让它走代理？”——由你决定，而不是让你去记哪些应用需要翻墙。

> 项目正处于起步阶段。当前仓库只有这份 README；现有 Python 原型仍在 `PythonProjects/outline2clash`，后续会迁入本仓库的 `desktop/` 目录。

## 想解决的问题

- **不知道哪些应用需要代理**：默认“国内直连、其余走代理”可以覆盖大部分场景；但想尽量少接管流量时，按应用白名单又很难靠人工维护。
- **白名单维护麻烦**：每个平台的进程名/包名格式不同，手动查、手动填很容易出错。
- **配置门槛高**：Outline 的 `ss://` 密钥不能直接当 Clash 配置用，CMFA / Clash Verge Rev 需要一份完整的 YAML。

Nudgelane 的目标是把这几件事串起来：粘贴（或扫码）Outline 密钥 → 自动生成可用配置 → 按应用决定走代理还是直连 →
发现直连失败时提示加入白名单 → 一键生效。

## 计划中的能力

### 桌面端（Windows / macOS，后续可扩展 Linux）

- **Outline 密钥转换**：解析 `ss://` 静态密钥，生成 Clash / mihomo YAML；支持常用 AEAD 加密方式，忽略 Outline `prefix` 并给出提示。
- **默认分流**：`GEOIP,CN,DIRECT` + `MATCH,PROXY`，无需维护白名单即可覆盖海外流量。
- **程序白名单**：按平台维护进程名单（Windows `xxx.exe` / macOS 实际进程名 / Linux 可执行名 / Android 包名），生成
  `find-process-mode` + `PROCESS-NAME,...,PROXY` + `MATCH,DIRECT` 规则，只有名单内程序走代理。
- **候选程序读取**：Windows 用 `tasklist`、macOS/Linux 用 `ps` 列出当前运行进程；通过 adb 读取 Android 应用列表，
  用内嵌的小 DEX helper 调手机 `PackageManager` 拿到真实应用名（失败回退内置常见应用映射）。
- **导出与分享**：复制 / 保存 YAML；局域网临时 HTTP 服务 + 二维码，手机 CMFA 扫码导入（路径带随机 token，用完即停）。
- **失败提示（规划中的差异化功能）**：
  - 基于 mihomo 日志 / API，收集被规则判为直连但连接失败的记录（含发起进程与目标）；
  - 过滤内网、国内地址和明显噪声，按进程聚合、阈值触发、冷却去重；
  - 弹出提示：某应用访问某目标失败，是否加入代理白名单？可选「加入白名单 / 忽略此应用 / 本次忽略」；
  - 仅提示、不自动修改；用户确认后写入规则并热重载。

### Android（后续）

- 基于 Kotlin + Jetpack Compose + `VpnService` 的自有客户端，内置 mihomo 内核。
- 与桌面端一致的白名单/规则模型；优先走 YAML `PROCESS-NAME` 规则 + 热重载，避免频繁重建 VPN。
- 连接失败提示走通知 / 应用内提示，一键把对应应用加入代理名单。
- 说明：`VpnService` 的系统级 allowed-apps 白名单变更需要重建 VPN，且未选中的应用不经过内核、无法感知失败；
  失败提示功能将基于“所有应用先进入内核，再由规则决定直连/代理”的模式。

### iOS

暂不做自研客户端：iOS 需要 Network Extension + 自研 Packet Tunnel，受 Apple 审核与开发者账号限制，成本较高。
可先用 Shadowrocket / Stash / Clash Mi 等现成客户端导入本项目生成的 YAML。

## 仓库规划（monorepo）

```
Nudgelane/
├── desktop/        # 桌面端（Python + Tkinter 起步；从 PythonProjects/outline2clash 迁入并演进）
├── android/        # Android 客户端（Kotlin + Compose + VpnService + mihomo，后续）
├── shared/         # 跨端契约与测试向量（白名单 schema、规则模板、Outline 解析样例/期望 YAML）
├── docs/           # 架构、构建、发布说明
├── .github/        # CI：桌面 Windows/macOS 打包、Android 构建（按路径过滤）
└── README.md
```

- 桌面端先延续现有 Python 工程（Python 3.10+、Tkinter、`qrcode`），负责密钥转换、白名单管理、二维码分享等，
  再逐步加入失败检测与提示，以及独立运行所需的 mihomo 内核管理与权限处理。
- Android 与桌面各自实现解析/规则生成逻辑，但共用 `shared/` 中的测试向量，保证两端行为一致。

## 设计原则

- **本地优先**：密钥、配置和名单默认只保存在本机，不上传服务器；局域网分享只在用户点击期间开启。
- **由用户拍板**：失败检测只做提示，不自动切换；白名单增删始终由用户确认。
- **少噪声**：失败提示按进程聚合、过滤内网/国内与常见后台流量，并提供“忽略此应用”。
- **独立品牌**：Nudgelane 是独立项目，与 MetaCubeX、Outline/Jigsaw 官方无关；“支持 Outline 访问密钥”“基于 mihomo 内核”
  仅用于描述兼容性。

## 许可

本项目以 [GNU General Public License v3.0 or later](LICENSE)（[GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)）授权。

Copyright (C) 2026 fourmigh

- 你可以按 GPL-3.0-or-later 的条款自由使用、修改和分发本项目；对外分发时请附带 [LICENSE](LICENSE) 并提供对应源码。
- 如果本项目分发或内嵌 [mihomo](https://github.com/MetaCubeX/mihomo) 二进制/库，相关部分同时遵循其 **GPL-3.0** 许可，需附带许可证与对应源码获取方式；第三方声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 当前仓库尚未包含 mihomo 的源码或二进制。

## 致谢

- 感谢 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)（代理内核）与
  [Outline](https://getoutline.org/)（访问密钥与 `ss://` 使用习惯）等开源项目。
- mihomo / Clash / Outline 等名称归各自项目与权利人所有，本项目名称不包含上述名称，也不代表与它们存在关联或获得背书。

## 路线图

- [ ] 迁移 `outline2clash` Python 工程到 `desktop/`，补齐 `shared/` 测试向量与基础 CI
- [ ] 桌面端失败检测提示原型（先 Windows，验证误报率与体验）
- [ ] 桌面端独立运行（内置/下载 mihomo、TUN 或系统代理、权限与打包签名），适配 macOS
- [ ] Android 客户端（VpnService + mihomo 内核 + 白名单/失败提示）
- [ ] 发布与自动更新

## 状态

早期规划阶段，接口、目录和功能仍可能调整；构建与使用说明会在代码迁入后补全。
