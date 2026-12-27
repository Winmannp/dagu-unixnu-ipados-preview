# UniXNU × dagu —— 小米平板 5 Pro 12.4 的 iPadOS 17.7.11 移植（开发预览）

> **状态：开发中，还不能进入 iPadOS 桌面。**  
> 当前的 `boot.img` 已在真机上通过 `fastboot boot` 跑起来：UEFI 固件 → UniXNU 菜单 → XNU 内核 → GPU/音频/传感器/触控驱动探测 → Apple USB 复合设备枚举；  
> 但因为**还没有构建 userdata 根卷（单 47 GiB APFS 容器）**，内核在 123.7 秒时打印 `Still waiting for root device` 后 panic。  
> 这是一个「让更多人一起参与」的预览发布，不是可日常使用的成品。

---

## 目标硬件 / 系统

| 项目 | 值 |
|---|---|
| 设备 | 小米平板 5 Pro 12.4（`dagu`，型号 22081281AC，China Wi-Fi） |
| SoC | Qualcomm SM8250-AC（骁龙 870）/ Adreno 650 |
| 目标系统 | iPadOS 17.7.11（21H461，arm64，iPad7,1 目标） |
| 引导方式 | `fastboot boot`（bootloader 需解锁） |

## 本 release 包含的文件

| 文件 | 大小 | 说明 |
|---|---:|---|
| `dagu-iPadOS-17.7.11-21H461-boot.img` | 169,938,944 B | boot 镜像（Android `ANDROID!` 头，header_version 1；含 UEFI FD + DTB + payload 160 MiB）<br>SHA-256 `94c8a313fad57accb51527c3ed25116102d1132f7974a83853b2a287990a58ac` |
| `boot.json` | 717 B | 打包元数据（kernel/fd/dtb/payload 哈希、`hardware_tested=false`） |
| `BUILD-NOTES-dagu.md` | — | 详细构建记录：环境、仓库提交、每一步失败与修复 |
| `TASK-LOG-dagu-20261227.md` | — | 从环境检查到 boot.img 产出的完整任务日志 |
| `dagu-local-changes.diff` | — | 设备仓（UniXNU-dagu）上为通过构建所做的本地改动补丁 |
| `SHA256SUMS.txt` | — | 以上文件的校验和 |

> 本仓库**不包含** Apple 的 iPadOS 镜像（IPSW / dmg / kernelcache）或厂商专有固件（A650 GMU/SQE/ZAP、ath11k 等）。  
> 需要时请用 `ipsw fetch` 从 Apple CDN 自行获取，并从你自己的设备/官方包提取固件。

## 真机验证记录（2026-12-27）

在小米平板 5 Pro 12.4（dagu）上：

1. `adb reboot bootloader` → `fastboot boot dagu-iPadOS-17.7.11-21H461-boot.img`
   - `Sending 'boot.img' (165956 KB) OKAY` → `Booting OKAY`
2. 平板屏幕出现 **UniXNU 菜单 v0.1.0**：`config: \EFI\UniXNU\unixnu.toml`，条目 `1 UniXNU - iPadOS 17.7.11 (xnu)`，19 秒倒计时自动启动，`drivers 0 loaded / 0 failed kits 0 acpi 0`
3. XNU 内核 verbose 启动：GPU Accelerator、音频、USB、Sensor（`DaguSensorHidSink` 等）、Touch（`DaguTouchProbe`，`display=1 published=1`）等驱动都在 probe
4. USB 枚举为 **Apple 复合设备 `VID_05AC PID_8600`**，序列号 `DAGUDBG01`；CDC 控制台映射为串口（Windows 上 COM3，可实时读内核日志）
5. 串口日志：`[  123.748698]: Still waiting for root device` → 随后 `cpu_signal failed in DebuggerXCallEnter` → panic 回溯

结论：**UEFI / 内核 / 大量驱动已能在真机运行**；缺的是根文件系统（userdata）。

## 还没完成 / 已知限制

- ❌ **userdata 根卷未构建**：payload 里 `data_ramdisk=null`；没有 `Still waiting for root device` 需要的根设备
- ❌ **hooks / userland 未构建**：GPU Metal 插件、音频 HAL、Wi-Fi supplicant、diag/OSD 等
- ❌ **`unixnu` 分区**：hysonli1 的方案是与 Android 双系统共存 + 独立 48 GiB `unixnu` 分区；目前 dugu 仍是原厂分区表（userdata 为 F2FS），刷 rootfs 需要重新分区（会清数据）
- ⚠️ **`unique_chip_id`** 用的是 dagu 历史构建脚本里的默认平台种子 `ac6ddcb54ddd360b`（作者设备的）；正式使用请替换为自己设备的 UniqueChipID 后重跑 payload + bootimg
- ⚠️ 构建时为了兼容当前 UniXNU main 做了本地 pin：GopFramebuffer `96c18349`（旧版，能套用 dagu 全部显示补丁）、Ath12kWifi `61c3fac`（旧 ABI）；设备仓有弱符号兼容层，见 `BUILD-NOTES-dagu.md`

## 怎么试（风险自负）

前置：平板 bootloader 已解锁；数据已备份（`fastboot boot` 不会写分区，但后续刷 rootfs 会清数据）。

```powershell
adb reboot bootloader
fastboot boot dagu-iPadOS-17.7.11-21H461-boot.img
# 设备上应出现 UniXNU 菜单并自动启动 XNU；当前会在 "Still waiting for root device" 后 panic
# 退出：长按电源键 ~10 秒强制重启，即回到原来的 Android
```

## 构建信息（摘要）

- 框架：`UniXNU/UniXNU` @ `1fdfbc52d9d3aa72e29ac7ff686a02887d22c1eb`
- 设备仓：`hysonli1/UniXNU-dagu` @ `e72f60627ea82326b1ad1d52e2566c0128b71224`（+ 本地改动，见 diff）
- UEFI：`hysonli1/UniXNU-uefi-dagu` @ `dbfb86c09ec253a61535ea4096abe8b4f164b510`
- 构建环境：macOS 27.0 (Apple M6, 16 GiB)、Xcode 27.2、conda 的 Python 3.12.16 / LLVM 23.1.7 / cmake 4.5.2 / unifdef 2.12 / dtc 1.7.2、rustc 1.98.0 + rust-src
- 产物：`boot.img` SHA-256 `94c8a313…9a58ac`；kernel `f9c12ec3…`；UEFI FD `187655a7…`；DTB `11debe3b…`
- 详见 `BUILD-NOTES-dagu.md`、`TASK-LOG-dagu-20261227.md`

## 许可与致谢

- [UniXNU](https://github.com/UniXNU/UniXNU) — BSD-2-Clause-Patent
- [hysonli1/UniXNU-dagu](https://github.com/hysonli1/UniXNU-dagu)、[hysonli1/UniXNU-uefi-dagu](https://github.com/hysonli1/UniXNU-uefi-dagu)
- Project Silicium / Microsoft Project Mu（Mu-Silicium UEFI）
- 以及 LineageOS / 开源社区工具链（LLVM、cctools 等）

本项目与 Apple、小米官方无关。
