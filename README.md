<!-- SPDX-License-Identifier: GPL-3.0-or-later -->

# Nudgelane · 引鹿

> 哪条路该通，轻轻告诉你。  
> A cross-platform proxy client powered by the mihomo core.

Nudgelane（中文名 **引鹿**，谐音“引路”）是一个以 [mihomo](https://github.com/MetaCubeX/mihomo) 为内核的跨平台代理客户端：
支持静态 Outline 访问密钥与 mihomo 配置，支持**按应用白名单**，并希望在某个应用**直连失败**时轻声提醒你——
“要不要让它走代理？”——由你决定，而不是让你去记哪些应用需要翻墙。

> 项目处于早期阶段。本仓库目前包含品牌图标、跨端测试向量、第三方声明与总体文档；
> **Android 客户端源码在 `AndroidProjects` 仓库中**，详细构建与使用说明写在各工程自己的 README 里：
>
> - 客户端：[AndroidProjects/Nudgelane](../AndroidProjects/Nudgelane/README.md)（GitHub: `fourmigh/AndroidProjects` → `Nudgelane/`）
> - 可复用内核/VPN 库：[AndroidProjects/MihomoKit](../AndroidProjects/MihomoKit/README.md)
> - 可复用扫码库：[AndroidProjects/QrScanKit](../AndroidProjects/QrScanKit/README.md)
>
> 桌面端原型仍在同级目录 `PythonProjects/outline2clash`，后续迁入本仓库的 `desktop/` 目录。

## 分流模式

Nudgelane 只有一种业务分流模式：

> **在代理名单里的应用走代理，不在名单里的应用全部直连。**

- 名单以 Android 包名维护，生成 mihomo 本地 `rule-provider`：
  `RULE-SET,app-whitelist,PROXY` + `MATCH,DIRECT`。
- 所有应用流量先进入内核，由规则决定直连或代理；名单增删通过控制器热重载 rule-provider，不重建 VPN。
- 不提供“国内直连、其余走代理”的默认分流模式，也不需要维护 GEOIP 规则。
- 代理节点自身的出站流量由 mihomo 直接发出，不经过应用规则。

## 想解决的问题

- **不知道哪些应用需要代理**：想尽量少接管流量时，按应用白名单很难靠人工维护。
- **白名单维护麻烦**：每个平台的进程名/包名格式不同，手动查、手动填很容易出错。
- **配置门槛高**：Outline 的 `ss://` 密钥不能直接当 Clash 配置用，CMFA / Clash Verge Rev 需要一份完整的 YAML。

Nudgelane 的目标是把这几件事串起来：粘贴（或扫码）Outline 静态密钥 → 自动生成可用配置 →
按应用决定走代理还是直连 → 发现直连失败时提示加入名单 → 一键生效。

## Android 客户端（已实现首阶段）

Android 客户端基于 Kotlin + Jetpack Compose + `VpnService` + 内嵌 mihomo 内核，当前首阶段已覆盖可用主链路：

- **导入静态 Outline 密钥**：粘贴或扫码，校验并给出中英文提示；只支持静态 `ss://` 密钥，
  **不支持 `ssconf://`、`ssd://` 等动态密钥**，也不支持订阅链接或 Clash YAML 导入；`prefix`、`plugin` 参数会被忽略并提示。
- **只保留一条当前配置**：导入新密钥直接替换旧密钥，无多配置切换。
- **代理名单**：列出可启动应用（图标、名称、包名、搜索），开关决定是否走代理；名单持久化并热更新到 mihomo。
- **连接管理**：`VpnService` 建立 TUN，mihomo 负责规则与出站；前台服务 + 通知保持运行；界面跟随系统深浅色，中英双语。
- **本地优先**：密钥与密码用 Android Keystore 加密保存在本机；mihomo 控制器只监听 `127.0.0.1` 随机端口并使用一次性随机 secret。
- **尚未实现（第二阶段）——直连失败提示**：基于控制器 `/connections` 与 `/logs` 检测被规则判为直连但连接失败的记录，
  过滤内网/国内/噪声并按进程聚合，通知中提供“加入白名单 / 忽略此应用 / 本次忽略”，只提示不自动修改。
  内核对 DNS/连接级失败可感知，但无法感知“连接已建立、应用层被拒/被墙”的情况。

工程结构、构建签名、测试向量路径、调试方式与已知限制见 [AndroidProjects/Nudgelane/README.md](../AndroidProjects/Nudgelane/README.md)。

### 可复用模块（各自独立工程）

| 工程 | 模块 | 能力 |
|---|---|---|
| [MihomoKit](../AndroidProjects/MihomoKit/README.md) | `:mihomo` | mihomo 固定版本 `v1.19.36` 的 gomobile 封装、`VpnService` 前台服务、loopback 控制器客户端；权限与 Service 声明在模块清单内；自带单测 |
| [QrScanKit](../AndroidProjects/QrScanKit/README.md) | `:qrscan` | 基于内嵌 ZXing 的 Compose 扫码启动器；`CAMERA` 权限在模块清单内；自带单测 |

MihomoKit 的固定版本源码位于 `mihomo/src/main/golang/mihomo-src/`，含四处必要的 Android 适配修改（跳过不可读的
`/data/system/packages.xml` 与 `/proc` 进程名查找，改用 `ConnectivityManager.getConnectionOwnerUid` 查连接所属 uid、再由宿主 `PackageManager` 解析 uid→包名；fake-ip 连接保留原始 fake-ip 供 uid 查询），详细说明与修改后的源码见 `MihomoKit/README.md`。

### 跨端测试向量

`shared/vectors/` 是解析与规则生成的共享真源，Android 端 `core` 模块的单元测试直接读取本目录（可用 `nudgelane.shared.dir` 覆盖路径）：

```
shared/vectors/
├── outline/v1.json   # 静态 ss:// 解析：输入 → 期望字段 / 忽略项 / 错误码
└── rules/whitelist.json # 包名名单 → 期望 rule-provider payload 与规则
```

## 桌面端（后续）

- **Outline 密钥转换**：解析静态 `ss://` 密钥（SIP002 与旧格式），生成 mihomo YAML；支持常用 AEAD 加密方式，忽略 Outline `prefix` 并给出提示。
- **程序白名单**：按平台维护进程名单（Windows `xxx.exe` / macOS 实际进程名 / Linux 可执行名），生成
  `PROCESS-NAME,...,PROXY` + `MATCH,DIRECT` 规则，与 Android 端保持同一分流模型。
- **候选程序读取**：Windows 用 `tasklist`、macOS/Linux 用 `ps` 列出当前运行进程；通过 adb 读取 Android 应用列表。
- **导出与分享**：复制 / 保存 YAML；局域网临时 HTTP 服务 + 二维码，手机 CMFA 扫码导入（路径带随机 token，用完即停）。
- **失败提示（规划中）**：与 Android 第二阶段同一思路，基于 mihomo API/日志收集直连失败记录，过滤聚合后提示用户确认。
- 现有 Python 原型（Python 3.10+、Tkinter、`qrcode`）位于 `PythonProjects/outline2clash`，后续迁入 `desktop/`。

## iOS

暂不做自研客户端：iOS 需要 Network Extension + 自研 Packet Tunnel，受 Apple 审核与开发者账号限制，成本较高。
可先用 Shadowrocket / Stash / Clash Mi 等现成客户端导入本项目生成的 YAML。

## 仓库规划

本仓库（品牌、文档与共享数据）：

```
Nudgelane/
├── shared/vectors/       # 跨端测试向量（唯一真源）
├── assets/icon.svg       # 应用图标源文件
├── THIRD_PARTY_NOTICES.md
├── LICENSE
└── README.md
```

`AndroidProjects` 仓库中的相关工程与文档：

```
AndroidProjects/
├── Nudgelane/            # Android 客户端工程（app + core，详见其 README）
├── MihomoKit/            # mihomo + VpnService 可复用库（详见其 README）
├── QrScanKit/            # 二维码扫码可复用库（详见其 README）
└── README.md             # 工作区工程清单（指向各工程 README）
```

未来桌面端迁入本仓库后增加 `desktop/` 与 `docs/`；`shared/` 继续作为跨端契约与测试向量来源。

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
- Android 端内嵌 mihomo 内核（`v1.19.36`，GPL-3.0），固定版本源码与四处 Android 适配修改位于
  `AndroidProjects/MihomoKit/mihomo/src/main/golang/mihomo-src/`；分发相关产物时需遵守 GPL-3.0，附带许可证与对应源码获取方式。
  第三方声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 本仓库目前不包含 mihomo 的二进制；`libcore.aar` 由 `MihomoKit/tools/build-mihomo-aar.sh` 生成且不入库。

## 致谢

- 感谢 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)（代理内核）与
  [Outline](https://getoutline.org/)（访问密钥与 `ss://` 使用习惯）等开源项目。
- mihomo / Clash / Outline 等名称归各自项目与权利人所有，本项目名称不包含上述名称，也不代表与它们存在关联或获得背书。

## 路线图

- [x] Android 客户端首阶段：静态 `ss://` 导入、按应用白名单（名单内代理/名单外直连、热更新）、VpnService + mihomo、前台通知、中英双语
- [ ] Android 第二阶段：直连失败提示（连接/日志监控、过滤聚合、通知动作与忽略名单）
- [ ] 迁移 `outline2clash` Python 工程到 `desktop/`，补齐桌面端对 `shared/vectors` 的测试与基础 CI
- [ ] 桌面端失败检测提示原型（先 Windows，验证误报率与体验）
- [ ] 桌面端独立运行（内置/下载 mihomo、TUN 或系统代理、权限与打包签名），适配 macOS
- [ ] 发布与自动更新

## 状态

早期规划阶段，接口、目录和功能仍可能调整；Android 首阶段可用主链路已经过真机验证，构建与使用说明见各工程 README。
