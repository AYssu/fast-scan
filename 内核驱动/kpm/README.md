# FastScan KPM 5.0.081131

适用于 ARM64，要求兼容的 KernelPatch/APatch 环境，KernelPatch 最低 0.13.3。不是全机型通用驱动，支持情况见同目录 `支持范围.png`，仍以设备实际测试为准。

1. 通过 KernelPatch/APatch 加载 `FastScan-5.0.081131.kpm` 正式模块。
2. 将本目录的 SO 解压到手机可读位置；FastScan 或 SGG 的内核读写设置填写所选 **SO 的绝对路径**。
3. 建议先选择 `libfscan_standard.so` 并运行测试读取器，再根据实际需要尝试其他方式。

| 动态库 | 读取方式 |
| --- | --- |
| `libfscan_standard.so` | 普通读取 |
| `libfscan_safe.so` | 独立 safe 读取 |
| `libfscan_fast.so` | 独立 fast 读取 |

三个库共用同一 KPM，写入均使用配套写入接口。名称不代表速度或隐蔽性保证；读取失败会报错，不会自动切换方式。无需额外的 libc++_shared.so。

本次替换旧 `fscan-prctl.kpm` 和 `libkpm.so`，升级后请核对实际加载的模块版本，并修改旧动态库路径。不要把 `.kpm` 文件填到 `.so` 路径。

KPM 还提供进程/模块查询、硬件断点、持续命中、可选原生帧指针调用链、虚拟触摸和陀螺仪接口。这些是底层接口，应用中是否提供对应操作取决于各自接入；调用链不保证完整 Java/JIT 栈。x86_64 模拟器不能加载此 ARM64 KPM，可使用其他兼容读取器。
