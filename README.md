<p align="center">
  <img src="docs/assets/brand/logo.webp" alt="FastScan FS 耳机头像" width="104" height="104" />
</p>

<h1 align="center">FastScan Next V3</h1>
<p align="center"><strong>从定位地址，到验证稳定的指针链</strong></p>
<p align="center">指针扫描 · 对比过滤 · 脚本生成 · 悬浮操作 · MCP 服务</p>

<p align="center">
  <a href="https://github.com/AYssu/fast-scan/releases/latest"><img src="https://img.shields.io/github/v/release/AYssu/fast-scan?color=2563EB" alt="GitHub 最新正式版" /></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-334155" alt="Android 7.0 及以上" />
  <img src="https://img.shields.io/badge/ABI-ARM64%20%7C%20x86__64-334155" alt="ARM64 与 x86_64" />
</p>

<p align="center">
  <a href="https://github.com/AYssu/fast-scan/releases/latest">下载安装</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="FastScan-Next-使用手册.md">使用手册</a> ·
  <a href="releases/">版本更新</a> ·
  <a href="https://github.com/AYssu/fast-scan/issues">反馈问题</a>
</p>

<img align="right" src="docs/assets/brand/mascot.webp" alt="戴耳机、身穿 GitHub 卫衣的 FastScan 看板娘" width="24%" />

FastScan 是面向 Android 的指针链扫描与验证工具。选择目标进程、读取器和内存范围，围绕当前地址扫描链路；通过多次对比、过滤和逐级调试，检查链条是否仍然有效。

原生界面负责配置和结果操作，终端显示任务进度。需要在其他应用上操作时，可以使用悬浮窗与悬浮球；也可以连接 MCP 客户端协助执行查询与分析。

这个仓库提供安装包、使用文档、指针测试工具及配套模板，不是完整 Android 应用与扫描核心的源码仓库。

> 仓库版本：**3.0.10**，配套 SGG **0.1.8**、Pointer Chain Test **2.0**、KPM **5.0.211650**。正式发布及下载以 Releases 为准。

<br clear="right" />

## 本次更新

配套 **Pointer Chain Test 升级至 2.0**：新增错位指针、负偏移链与不可读内存测试，加入搜索检测及完整性检查，更新液态玻璃界面。完整包已同步更新，也可单独下载测试工具 APK。

修复应用退出重开后一直显示“进程未运行”的问题，同一目标的唯一运行实例会自动识别新 PID；多实例仍防止误切换。原 3.0.10 安装包及完整包已替换，请重新下载覆盖安装。

SGG 升级至 **0.1.8**，更新顶部展开提示和 FS 悬浮图标。支持指针链条跳转：可直接粘贴 FS 链条或导入 TXT，单条可保存完整路径，多条批量加入最终地址。模块解析统一使用 FS，设置新增搜索与扫描共用的缺页检测。

FastScan 与 SGG 的 MCP 连接无需访问令牌，复制标准连接配置即可使用；SGG 与内置 FS 工具共用一个服务入口，FS 工具仍需有效账号。

**2026-12-21 更新现有 3.0.10 发布资源。** 本次升级 SGG 至 0.1.8、KPM 至 5.0.211650；FastScan 继续使用 3.0.10，Pointer Chain Test 保持 2.0。SGG 和测试工具均可单独下载 APK。

## 下载安装

前往 [Releases](https://github.com/AYssu/fast-scan/releases) 下载已发布版本。以下是 3.0.10 的配套文件安排：

| 文件 | 适合谁 | 包含什么 |
| --- | --- | --- |
| **FastScan-Next-V3.0.10.zip** | 首次使用，或需要配套工具 | FastScan、SGG、Pointer Chain Test、离线手册、可选驱动、libfs C++ 与 Lua 模板。 |
| **FastScan-V3.0.10.apk** | 只需要安装或升级应用 | Android 安装包，支持 ARM64 与 x86_64。 |
| **Sea-GameGuardian-v0.1.8.apk** | 使用 SGG 内存工具与内置基址工具 | SGG 独立安装包，包名 `com.sea.tools`；完整包内位于 `ssg/`。 |
| **Pointer-Chain-Test-v2.0.apk** | 验证扫描、读取及子进程选择 | 独立测试工具；完整包内位于 `测试软件/`。 |
| **FastScan-Next-Manual.md** | 希望离线查阅操作 | 使用流程、参数说明、MCP 连接与常见问题。 |
| **SHA256SUMS** | 需要核对下载完整性 | 对应发布附件的 SHA-256 校验值。 |

- **ARM64 / arm64-v8a**：大多数 Android 手机。
- **x86_64**：对应架构的设备与 Android 模拟器。
- 最低安装要求为 **Android 7.0 / API 24**，不代表所有厂商系统与读取器均已验证。

GitHub 自动生成的 **Source code** 压缩包是本仓库快照。日常安装请选择发布附件中的 APK 或完整包；驱动按需使用，无需复制进 APK。

## SGG · Sea GameGuardian 0.1.8

[ssg 目录](ssg/)提供 SGG 安装包。SGG 可进行数值搜索、保存、内存查看与调试，并内置 FS 基址扫描、对比、过滤和格式转换工具；账号在 SGG 内单独配置。

SGG 提供指针链条跳转和全局缺页检测；0.1.8 更新顶部展开提示和 FS 悬浮图标。内置 ARM64 与 x86_64 扫描核心和 FastScan 使用同一批产物。原 GG 引擎保持 102.0；两个应用可同时安装。具体使用方法见 [SGG 说明](ssg/README.md)。

## KPM · FastScan 5.0.211650

[KPM 目录](内核驱动/kpm/)包含正式模块和三种 ARM64 读写库。先通过兼容的 KernelPatch/APatch 环境加载 `FastScan-5.0.211650.kpm`，再在应用的内核读写设置中选择所需 SO。

| 文件 | 用途 |
| --- | --- |
| `FastScan-5.0.211650.kpm` | 内核模块，提供读写、进程与模块查询、硬件断点等接口。 |
| `libfscan_standard.so` | 普通读写，建议先用此库验证。 |
| `libfscan_safe.so` | 使用独立的 safe 读取接口。 |
| `libfscan_fast.so` | 使用独立的 fast 读取接口。 |

三个 SO 共用同一 KPM，切换失败不会自动回退；名称不代表速度或隐蔽性保证。KPM 还提供持续断点、可选原生帧指针调用链、虚拟触摸和陀螺仪接口，这些底层能力不代表 FastScan 或 SGG 的每个页面均已接入。调用链不保证完整 Java/JIT 栈。最低 KernelPatch 0.13.3，适配范围以设备实际测试为准；x86_64 模拟器请使用其他兼容读取方式。

<details>
<summary>查看 KPM 支持范围</summary>

<img src="内核驱动/kpm/支持范围.png" alt="KPM 已记录的内核与设备支持范围" width="100%" />

</details>

## 界面预览

<table>
  <tr>
    <td align="center"><img src="docs/assets/product/scan.webp" alt="扫描页面：选中 Pointer Chain Test，设置目标地址与扫描参数" width="260" /></td>
    <td align="center"><img src="docs/assets/product/scan-output.webp" alt="真实扫描输出弹窗：完成扫描并找到 9082 条链路" width="260" /></td>
    <td align="center"><img src="docs/assets/product/mcp.webp" alt="MCP 服务页面：服务控制、核心调用与写入权限设置" width="260" /></td>
  </tr>
  <tr>
    <td align="center">扫描配置</td>
    <td align="center">扫描输出</td>
    <td align="center">MCP 服务</td>
  </tr>
</table>

## 你可以做什么

| 场景 | 功能 |
| --- | --- |
| **查找指针链** | 设置目标地址、层数与最大偏移，按内存范围采集、按模块筛选根节点；支持从文件导入地址。 |
| **筛选稳定结果** | 对比多次扫描结果，再按当前地址过滤；匹配上限可配置，对比与过滤默认 3000 万条。 |
| **核对链条** | 查看逐级跳转、最终地址和读取值，复制链路继续验证；支持为 start 链设置起始地址。 |
| **输出脚本与程序** | 将 TXT 指针链生成 GG Lua、C++ 工程或可执行文件，支持选取前 1～1000 条及自定义文件名。 |
| **整理结果文件** | 转换 OUT、TXT 等结果格式，便于后续对比、查看与调试。 |
| **选择界面外观** | 设置中可选跟随系统、深色或浅色，自动保存，主窗口与悬浮窗同步。 |
| **切换目标与读取器** | 在“进程与模块”集中选择进程、读取器、内存范围和模块，并运行读取器测试。 |
| **在其他应用上操作** | 从首页开启悬浮窗，用悬浮球收起与展开；支持移动、右下角缩放及横竖屏操作。 |
| **查看系统公告** | 主页右上角通知铃铛打开公告，默认红点，可勾选三天不提醒；主页竖排查看最近任务。 |
| **观察长任务** | 在终端查看彩色阶段、进度与耗时，结束后检查结果数量和文件状态；短任务可能直接完成。 |
| **连接 MCP 客户端** | 共享当前目标和配置，执行扫描、对比、过滤、链路跟踪及受限内存读写。 |

## 开始使用

1. **配置账号与权限**：在「设置 → 账号与服务」填写自己的账号密码，点击「登录并查询授权」保存；在「路径与存储」检查数据目录及所需权限。
2. **选择目标**：进入“进程与模块”，确认目标进程、读取器、内存范围和扫描模块，先运行“测试读取器”。
3. **完成一次扫描**：填写当前有效的目标地址，建议先以 **4 层 / 最大偏移 2048** 验证流程，再按需扩大范围。
4. **重新定位并对比**：重启目标应用后获取新地址，再次扫描，通过对比筛选稳定链。
5. **过滤与调试**：按当前地址过滤结果，逐级检查链路；停止或异常结束后，确认输出文件是否完整再继续使用。

默认数据目录为 `/storage/emulated/0/fscan/data/`。目标进程重启后，PID 和绝对地址可能变化，应重新确认目标；保存的选择不代表旧地址仍然有效。

完整操作见[使用手册](FastScan-Next-使用手册.md)，安装和权限提醒见[注意事项](注意事项.txt)。

## 从指针链生成脚本与程序

进入「工具 → 脚本与程序」，选择扫描导出的 **TXT**，填写目标包名、目标位数及生成条数（1～1000）。可获取地址或批量修改数值，GG Lua 还可选择冻结。

- **GG Lua**：生成脚本，在 GameGuardian 中运行。
- **C++ 工程**：导出 ZIP，包含代码、libfs 静态库和编译文件，便于继续修改或使用 NDK 编译。
- **可执行文件**：选择 ARM64 或 x86_64，配置能在当前设备运行的 NDK，检测通过后生成；电脑 NDK 不能直接在 Android 上运行。

生成前会检查 TXT 的全部非空行，每行都应包含模块和偏移；格式错误会提示行号。输出只需填写文件名，默认提供 `script.lua`、`project.zip` 或 `pointer-tool`，可自行修改，按原名保存在 TXT 同目录，不会覆盖已有文件。生成完成后可查看并复制完整路径。

详细操作及输入示例见[使用手册](FastScan-Next-使用手册.md#脚本与程序生成)。

## 配套测试与集成

### Pointer Chain Test 2.0

[测试软件](测试软件/)中提供 `Pointer-Chain-Test-v2.0.apk`，包名 `com.ayssu.chainlab`。可从 [最新发布页面](https://github.com/AYssu/fast-scan/releases/latest) 单独下载，也包含在完整 ZIP 中。

- **原有链条保留**：APK 内加载、独立 SO 加载两组各 1～4 级 JNI 链条；主进程与服务子进程分别显示 PID，可复制地址、值和 Cd 链路，当前进程的整数独立随机为 1～999。
- **错位指针**：页头 `+0x4` 放置 8 字节指针，1 级链，用于检查 4 字节步进是否漏扫；指针没有跨越页面边界。
- **负偏移链**：两级偏移 `-0x2C → -0x18`，用于验证负偏移扫描。
- **不可读内存**：目标位于真实不可读页面，显示预期整数与链路；普通读取失败是预期现象，可用支持该页面的读取器验证。
- **检测实验**：提供环境检测、数值与代码完整性检查；搜索检测使用 4000 个随机页面监测点，发现访问迹象时提醒。关闭提醒后继续检测，“不再提示”仅本次关闭，重启默认开启。
- **外观与设置**：液态玻璃面板、深浅主题、滑动 Dock，独立功能、设置及关于页面，适配横竖屏。
- **大规模采集**：主进程默认开启 32 GiB 稀疏虚拟空间及约 3000 万条背景指针引用；可在设置关闭，修改后重启生效，服务子进程保持轻量。

32 GiB 是虚拟地址空间，背景对象实际约占用 **464 MiB**，另有应用自身开销。检测只观察有限特征与访问迹象，不能识别所有扫描或证明设备安全。测试工具无需 Root 即可运行，跨应用扫描仍需读取器自己的权限。

<table>
  <tr>
    <td align="center"><img src="docs/assets/pointer-test/chains.webp" alt="Pointer Chain Test 2.0 主页与双模块链条" width="220" /></td>
    <td align="center"><img src="docs/assets/pointer-test/features.webp" alt="功能列表：错位指针、负偏移链、不可读内存及检测实验" width="220" /></td>
    <td align="center"><img src="docs/assets/pointer-test/search-detected.webp" alt="搜索检测触发提醒，关闭后继续检测" width="220" /></td>
  </tr>
  <tr>
    <td align="center">链条主页</td>
    <td align="center">测试功能</td>
    <td align="center">搜索检测提醒</td>
  </tr>
</table>

### libfs 静态库与模板

[C++ 模板](动态基址模板/cpp模板/README.md)使用 **libfs 0.1.1**，提供 Android `arm64-v8a` 与 `x86_64` 的 `libfs.a`、C / C++ 头文件及模块查询、整数读取示例。两架构示例已通过 NDK 构建与链接验证。

每个实例独立持有目标 PID 和读取器，可使用内置读写方式，也能接入自己的驱动实例或字节数回调。最低 API 24，使用 C++17；具体约定见 [libfs 使用说明](动态基址模板/cpp模板/libfs-使用说明.md)。

当前模板已移除 libSea3 与旧 smemory 接口。libfs 只提供模块和内存读写，不解析 OUT / NORM 文件，也不自动请求 Root；链条需由调用方按实际偏移逐级解引用。[Lua 模板](动态基址模板/lua模板/)沿用既有示例，使用前核对链路格式。

## 通过 MCP 协助操作

MCP 已内置在应用中，无需另装服务程序。进入「工具 → MCP 服务」，确认所需配置后启动。

<details>
<summary>展开电脑连接示例</summary>

使用 ADB 转发手机服务端口：

```bash
adb -s DEVICE_SERIAL forward tcp:47653 tcp:37653
```

在支持 Streamable HTTP 的客户端中填写：

```json
{
  "mcpServers": {
    "fastscan": {
      "type": "http",
      "url": "http://127.0.0.1:47653/mcp"
    }
  }
}
```

连接无需访问令牌或认证请求头。服务默认只监听手机本机，转发断开后需重新建立连接。

内存写入默认关闭，需要在手机端单独授权，客户端不能自行开启。连接方式、工具与权限边界见手册中的 MCP 服务章节。

</details>

## 使用范围与配套文件

- **进程访问**：跨进程读取取决于 Root、读取器及系统权限；普通模式不会绕过 Android 的访问限制。
- **可选驱动**：[内核驱动](内核驱动/)包含 KPM、RT 配套文件，适配情况取决于设备内核和加载环境，不保证全机型可用。
- **后台任务**：收起悬浮窗或切后台不会主动停止任务；系统结束应用后不保证任务继续执行，也不会自动恢复原任务。文件存在不代表结果完整。
- **终端入口**：隐藏模式改变终端访问入口，底层仍使用 PTY，不保证规避检测。
- **版本文件**：当前目录只保留最新配套 APK，历史安装包从对应 Releases 获取；历史更新说明保留在[版本更新](releases/)中。

```text
fast-scan/
├── 扫描软件/                  FastScan 3.0.10
├── 测试软件/                  Pointer Chain Test 2.0
├── ssg/                       Sea GameGuardian 0.1.8
├── 动态基址模板/
│   ├── cpp模板/               libfs.a、头文件与 C++ 示例
│   └── lua模板/               Lua 链路示例
├── 内核驱动/                  可选配套驱动
├── FastScan-Next-使用手册.md   完整操作说明
└── releases/                  版本日志与分发清单
```

## 问题反馈

可以在 [Issues](https://github.com/AYssu/fast-scan/issues) 或 QQ 群 **903485530** 反馈。请提供应用版本、设备型号、Android 版本、读取器、复现步骤及必要截图或日志；链路问题尽量附上对应参数与一条可核对的链路。

分享前请隐去账号、密码和个人信息。只在已获授权的设备和应用上使用，并在操作前保存重要数据。
