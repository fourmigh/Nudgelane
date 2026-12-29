# Third-Party Notices · 第三方声明

本项目（Nudgelane）自身以 [GPL-3.0-or-later](LICENSE) 授权。
对外分发本项目或其打包产物时，请一并保留本文件及其中列出的第三方许可证与声明。

## mihomo

- **项目**：mihomo（原 Clash.Meta）
- **仓库**：<https://github.com/MetaCubeX/mihomo>
- **使用版本**：`v1.19.36`（源码获取地址：<https://github.com/MetaCubeX/mihomo/tree/v1.19.36>）
- **许可证**：GNU General Public License v3.0（GPL-3.0）
- **版权**：Copyright (C) MetaCubeX and mihomo contributors
- **用途**：Nudgelane Android 客户端（`AndroidProjects/Nudgelane`）通过可复用模块 `AndroidProjects/MihomoKit` 内嵌 mihomo 作为代理内核；桌面端后续作为独立进程或内置运行。
- **分发形式**：`MihomoKit/tools/build-mihomo-aar.sh` 使用 gomobile 将固定版本源码编译为 `mihomo/libs/libcore.aar`（不入库），随宿主 APK 分发。
- **源码位置**：`AndroidProjects/MihomoKit/mihomo/src/main/golang/mihomo-src/`（上游 `v1.19.36` 源码副本，`go.mod` 通过 `replace` 指向该目录）。
- **对 mihomo 的修改**（修改后的源码即上述 `mihomo-src/` 中对应文件）：
  1. `listener/sing_tun/server_android.go`：Android 下 `buildAndroidRules` 直接返回 `nil`，不再初始化需要读取 `/data/system/packages.xml` 的 sing-tun PackageManager（普通 VPN 应用无权读取该文件，会导致 TUN 创建失败）。
  2. `component/process/process_linux.go`（并新增 `component/process/android_uid_resolver.go`）：新增 `process.AndroidUidResolver` 钩子；Android 下 `findProcessName` 仅返回查到的 UID、不读取 `/proc/<pid>/cmdline` 查找进程名。
  3. `constant/metadata.go` 与 `tunnel/tunnel.go` 的 `preHandleMetadata`：`Metadata` 新增不序列化的 `OriginalDstIP` 字段；fake-ip 连接在清空 `DstIP` 前保存原始 fake-ip，供连接属主 UID 查询使用。
  4. `tunnel/tunnel.go` 的 `FindProcess`：在非 CMFA 构建下优先调用 `process.AndroidUidResolver`（由宿主用 `ConnectivityManager.getConnectionOwnerUid` 查询连接五元组所属 UID；fake-ip 连接使用 `OriginalDstIP`），再经 `process.FindPackageName`（`PackageManager.getPackagesForUid`）得到包名，供 `PROCESS-NAME` 规则使用；钩子失败时回退原生逻辑。
- **其它说明**：编译参数为 `-tags with_gvisor`、`-trimpath`、`-ldflags "-s -w"`；未修改其它 mihomo 代码。详细说明见 `AndroidProjects/MihomoKit/README.md`。

分发包含 mihomo 的产物时，请附带 GPL-3.0 许可证全文，并按 GPL-3.0 要求提供对应源码（上游 tag 与本仓库 `mihomo-src/` 中的修改）。

## Android 依赖

Android 客户端引入的第三方库（版本见 `AndroidProjects/Nudgelane/gradle/libs.versions.toml`）：

- **AndroidX / Jetpack Compose**（Apache-2.0）：Copyright (C) The Android Open Source Project
- **Kotlin / kotlinx.coroutines**（Apache-2.0）：Copyright (C) JetBrains s.r.o.
- **zxing-android-embedded** `4.3.0` 与 **ZXing core**（Apache-2.0）：Copyright (C) JourneyApps / ZXing authors，用于 `AndroidProjects/QrScanKit`

## 其它第三方依赖

项目后续引入的 Python / Android / 前端等第三方依赖，在引入或分发时在本文件补充其名称、版本、许可证与版权声明。
