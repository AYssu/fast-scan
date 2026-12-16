# SGG · Sea GameGuardian 0.1.6

安装 `Sea-GameGuardian-v0.1.6.apk`，包名 `com.sea.tools`，支持 ARM64 和 x86_64。可与 FastScan 同时安装；Root 和读取器权限以设备实际支持为准。

SGG 包含数值搜索、保存列表、内存查看和调试，以及内置 FS 基址扫描、对比、过滤与格式转换工具。账号在 SGG 的账号管理中配置，内核读写需要选择配套 SO。

本次重新构建，内置两架构 `scan`、`assets.dat`、`app-tool` 与 FastScan 3.0.10 同批更新。SGG 版本仍为 0.1.6，原 GG 引擎保持 102.0。

可从 GitHub Releases 单独下载该 APK，或使用 FastScan 完整包内的 `ssg/`。完整包另附 Pointer Chain Test、KPM 与三种读写库；详细配置见根目录使用手册和 `内核驱动/kpm/README.md`。

2026-12-17 重新打包同批新版核心，增加加载失败时的具体诊断信息。FS 任务始终在提权后核对实际 Root 身份并切换核心目录。
