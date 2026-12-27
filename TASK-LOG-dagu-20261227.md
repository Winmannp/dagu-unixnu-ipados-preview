# UniXNU dagu 任务日志

- **任务**：在这台 Mac 上编译 UniXNU（iPadOS 17.7.11 / 21H461），为目标设备小米平板 5 Pro 12.4（dagu）生成可 `fastboot boot` 的 `boot.img`。
- **执行时间**：2026-12-27 15:38–16:34（Asia/Shanghai）
- **主机**：macOS 27.0（26A425），Apple M6，arm64，12 核，16 GiB
- **工作目录**：`/Users/chuzu/Documents/deepseek-harness/default-workspace`
- **执行者**：AI 编码代理（DeepSeek Harness）
- **最终状态**：**软件构建完成**；`boot.img` 已生成并通过结构/哈希校验。**未做真机 `fastboot boot` 验证**。
- **交付物**：`dist/dagu-iPadOS-17.7.11-21H461-boot.img`
  - 大小：169,938,944 字节
  - SHA-256：`94c8a313fad57accb51527c3ed25116102d1132f7974a83853b2a287990a58ac`
  - 头信息：`ANDROID!`，header_version 1，ramdisk 167,772,160 字节

> 配套文档：详细构建记录见 [BUILD-NOTES-dagu.md](BUILD-NOTES-dagu.md)，校验清单见 [SHA256SUMS.txt](SHA256SUMS.txt)，设备仓本地改动见 [dagu-local-changes.diff](dagu-local-changes.diff)。

---

## 1. 完成清单

| 项目 | 状态 | 说明 |
|---|---|---|
| 环境检查 | 完成 | 结果见 §2 |
| 工具安装 | 完成（有偏差） | **无 sudo，未安装 Homebrew**；改用用户目录 Miniconda/conda-forge 等 |
| 克隆三仓 | 完成 | 主仓实际为 `UniXNU/UniXNU` |
| defconfig / fetch / ipsw fetch | 完成 | OS/SystemOS/trustcache/KernelCache/DeviceTree 已取 |
| VerifiedRoot 主机与 policy | 完成 | OS 1,483,785 blocks、SystemOS 806,400 blocks 全部 C/RSA 校验 |
| build kernel | 完成 | 最终内核 `f9c12ec3…` |
| build package | 完成 | `UniXNU.efi` |
| build firmware | 完成 | `SILICIUM_UEFI.fd` |
| build payload | 完成 | 160 MiB payload，trust cache 已包含 |
| bootimg | 完成 | 最终 `boot.img` |
| 真机 fastboot 启动 | **未执行** | 本机没有 adb/fastboot，未检测到 USB 设备 |

---

## 2. 环境检查原始结果

```text
sw_vers: macOS 27.0 (Build 26A425)
uname -m: arm64
xcode-select -p: /Applications/Xcode.app/Contents/Developer
xcodebuild -version: Xcode 27.2 (Build 27B52)
xcrun --sdk iphoneos --show-sdk-path:
  /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.2.sdk
python3 --version: Python 3.9.6
unifdef -V: unifdef-2.12 (2020-02-14)
cmake --version: cmake: command not found
ninja: not found
mtools/dtc/llvm/lld/rustup/cargo/rustc: not found
/homebrew: not found
df -h /: /dev/disk3s1s1 228Gi 18Gi 68Gi 22% /   （初始可用约 68 GiB）
sysctl -n machdep.cpu.brand_string: Apple M6
hw.memsize / hw.ncpu: 17179869184 / 12
```

初始环境已有 Xcode 27.2、CLT、`/usr/bin/unifdef` 2.12、系统 Python 3.9.6、git、make、hdiutil/diskutil。

---

## 3. 时间线（CST，约）

| 时间 | 阶段 | 结果 / 关键事实 |
|---|---|---|
| 15:38 | 任务启动 | 建立目标，开始环境探测 |
| 15:39–15:44 | 环境检查 / 网络探测 | 确认无 Homebrew、无 sudo；GitHub 直连很慢 |
| 15:44–15:45 | Miniconda 安装 | `~/miniconda3`，conda 26.10.0，Python 3.14 基础环境 |
| 15:45–15:47 | conda 环境与 Rust | `unixnu` env：Python 3.12.16、LLVM 23.1.7 等；rustup 1.29.4 + rustc 1.98.0 + rust-src |
| 15:44–15:54 | 仓库克隆 | 首次直连失败（HTTP2 framing）；改用 `gh-proxy.org` 后成功。`UniXNU` 15:51:47、设备仓 15:51:53、`uefi-dagu` 15:54:07 |
| 15:54–16:01 | defconfig / fetch | fetch 16:01:04 成功；拉齐 xnu、libplatform、libdispatch、mu_basecore、libpthread、corecrypto 等 |
| 15:58–16:00 | IPSW 提取 | OS/SystemOS/trustcache 等完成；随后另取 KernelCache/DeviceTree |
| 16:00–16:01 | target volume / VerifiedRoot | 挂载 OS/SystemOS；主机自检 PASS；OS/SystemOS policies 分别 PASS 1,483,785 / 806,400 blocks |
| 16:01–16:06 | 内核首次构建与连续修复 | 经历 ArmDTPlatform、VerifiedRoot 探针、AppleKeyStoreState、候选内核等失败；见 §6 |
| 16:09–16:22 | Bootstrap 候选内核 | 临时设备工作树 + 弱兼容层 + 旧 ABI ath11k；16:22:48 候选成功（`043c4e35…`） |
| 16:22–16:23 | 真实全量内核（第一次） | 通过候选校验与 19 个设备模块；显示补丁在 GopFramebuffer 上 5/6 hunk 失败 |
| 16:24–16:26 | 固定旧 GopFramebuffer 并重编 | 16:25:56 **最终内核成功**（`f9c12ec3…`） |
| 16:26 | `build package` | 第一次因 EDK2 BaseTools/GenFw 被 `-Werror` 拦住；预构建 BaseTools 后 16:26:49 成功 |
| 16:26–16:31 | `build firmware` | 16:31:31 成功，`SILICIUM_UEFI.fd` |
| 16:32 | `build payload` | 16:32:18 成功，160 MiB |
| 16:32 | `bootimg` | 16:32:23 成功，`boot.img` 169,938,944 B |
| 16:32–16:34 | 校验 / 清理 / 交付 | 写 boot.json、清理官方仓 pycache、移除临时工作树、生成 dist、说明与校验清单 |

---

## 4. 工具链与安装情况

**偏差说明**：本机执行 `sudo -n true` 返回 `sudo: a password is required`，无法写入 `/opt/homebrew`，因此 **Homebrew 未安装**。以下工具装在用户目录：

| 工具 | 版本 | 来源/位置 |
|---|---|---|
| Xcode / CLT | 27.2 (27B52) | 系统已有，iPhoneOS 27.2 SDK |
| Python | 3.12.16 | conda env `unixnu` |
| cmake | 4.5.2 | conda-forge（清华镜像） |
| ninja | 1.13.2 | conda-forge |
| unifdef | 2.12 | 系统 `/usr/bin/unifdef` 已有；conda 环境内另装 2.12 |
| LLVM / clang / lld / llvm-config | 23.1.7 | conda-forge |
| dtc | 1.7.2 | conda-forge |
| mtools（mformat/mcopy 等） | 4.0.50 | 从 GNU 源码编译到 conda env |
| Rust | rustc 1.98.0 / rustup 1.29.4 + rust-src | rsproxy.cn，`~/.cargo`、`~/.rustup` |
| OpenSSL / pkgconf / zstd | 3.6.5 / 3.0.11 / 已安装 | conda-forge |
| ipsw | v3.1.763 | GitHub release，装入 conda env `bin` |

网络处理：GitHub 统一经工作区 `gitconfig-proxy` 重写到 `gh-proxy.org`（没有修改用户全局 git 配置）；Linux 稳定源码通过 GitHub `gregkh/linux` 镜像预克隆，再用原 `fetch-sources.py` 校验 commit 与文件哈希。

---

## 5. 仓库与输入

### 5.1 仓库

| 仓库 | 实际来源 | 提交 |
|---|---|---|
| `UniXNU/` | `https://github.com/UniXNU/UniXNU.git`（main） | `1fdfbc52d9d3aa72e29ac7ff686a02887d22c1eb` |
| `UniXNU-dagu/` | `https://github.com/hysonli1/UniXNU-dagu.git` | `e72f60627ea82326b1ad1d52e2566c0128b71224` |
| `uefi-dagu/` | `https://github.com/hysonli1/UniXNU-uefi-dagu.git` | `dbfb86c09ec253a61535ea4096abe8b4f164b510` |

- `hysonli1/UniXNU` 返回 HTTP 404；主框架仓实际为 `UniXNU/UniXNU`。
- 主仓使用 `--recurse-submodules` 克隆；`uefi-dagu/` 目录名与本地配置中的 `../uefi-dagu` 对齐。

### 5.2 IPSW 与卷

- `ipsw fetch OS Cryptex1,SystemOS StaticTrustCache Cryptex1,SystemTrustCache` 成功；另取 `KernelCache DeviceTree`。
- 输入位于 `UniXNU-dagu/out/ipsw/21H461/`：
  - OS `044-76040-038.dmg`（4.8 GiB）
  - SystemOS `044-76034-038.dmg`（3.1 GiB）
  - 两个 trustcache、`kernelcache.decompressed`、`DeviceTree.j120ap.im4p`
- 只读挂载至 `UniXNU-dagu/.cache/firmware/target-volumes/{os-mount,systemos-mount}`：
  - OS UUID：`04769D26-2CA0-4825-B443-E2E5F88300F2`
  - SystemOS UUID：`8846FE78-2910-4297-AF97-D59BB6F8FC16`
- 两个只读卷在交付时仍保持挂载，便于继续构建/调试。
- 基础 Apple trust bundle：`UniXNU-dagu/.cache/firmware/ipsw-21H461-trust.bundle`，61,356 B，SHA-256 `7416ca4f8377146626bb284e2133c76bee6cb4e3ee0af5d648b186235a7323a7`（board 允许）。

### 5.3 VerifiedRoot

- `kits/VerifiedRoot/tests/check.py`：**PASS: 9 groups using real RSA signatures and actual C block verification**。
- 生成 owner/other RSA-3072 密钥、`verified-root.dylib`、arm64 object（位于构建树 `build/verified-root-host/`）。
- `scripts/build-owner-os-policy.py`：`PASS: original OS signature and every 1483785 block verified by real C/RSA; no expanded image`。
- `scripts/build-owner-systemos-policy.py`：`PASS: original SystemOS signature and every 806400 block verified by real C/RSA; no expanded image`。
  - 该脚本上游 main 未提供，使用设备仓 `_NO_USE/scripts/build-owner-systemos-policy.py` 复制到构建树后运行；未修改官方仓库。

### 5.4 旧 revision / 输入固定

当前 UniXNU main（12 月 27 日）比 dagu 设备仓（最后更新 12 月 21 日）新，以下输入被固定到兼容 revision：

| 输入 | 固定版本 | 原因 |
|---|---|---|
| GopFramebuffer | **96c18349**（2026-11-29） | 扫描 92 个历史提交，只有 2026-11-29 的该提交及两个近邻能完整应用 dagu 的 5 个显示补丁，选用合并提交 `96c18349`；用 `--local-module` 覆盖，官方子模块 HEAD 仍为 `94af491` |
| Ath12kWifi | **61c3fac**（2026-11-28，`a42666a^`） | 当前 main 把扫描上限 32→64 并新增 `rx_packet_ex`，与 dagu 的 `DaguWifiAbiMirror.h` 旧 ABI 不符；旧 revision 的 source-lock 相同，复用同一批 deps |
| A650 固件 | 设备仓历史 `7e90a5f^` | 当前源码需要 `package/drivers/Adreno650/firmware/a650_gmu.bin` 等；从历史恢复 GMU/SQE/ZAP 等 7 个文件，哈希与 `proprietary-files.txt` 一致 |
| AKS 兼容宏 | `VNODE_LOOKUP_NOFOLLOW_ANY=VNODE_LOOKUP_NOFOLLOW` | iPadOS 17 / XNU 10063 只有末级组件 `VNODE_LOOKUP_NOFOLLOW` |

固定输入和本地改动均保存在设备仓/工作区中，官方 `UniXNU/` 仓库保持 clean。

---

## 6. 失败事件日志（完整原始输出见日志目录）

> 工作区 [logs 目录](../logs/) 和构建树 [logs 目录](../UniXNU-dagu/out/dagu/ipados-17.7.11-21H461/dagu/logs/) 保留了全部命令输出与组件日志。下表是主要失败事件、原文关键错误与修复动作。

| # | 日志/阶段 | 关键报错原文（摘录） | 修复 |
|---|---|---|---|
| 1 | Git 克隆 | `fatal: unable to access 'https://github.com/UniXNU/UniXNU.git/': Error in the HTTP2 framing layer`；`https://raw.githubusercontent.com/...` 超时 | 工作区 `gitconfig-proxy` 重写到 `gh-proxy.org`；`git.kernel.org` 不可达时改用 GitHub `gregkh/linux` 镜像 |
| 2 | 依赖安装 | `sudo: a password is required` | 不安装 Homebrew；改用 `~/miniconda3` + conda-forge + 用户目录 rustup/源码编译 mtools |
| 3 | 内核构建 `build-kernel.log` | `OSSymbol.h:383:15: error: virtual method 'isEqualTo' is inside a 'final' class and can never be overridden [-Werror,-Wunnecessary-virtual-specifier]` | 设备 `scripts/build-arm-driver.py` 把 `-Wno-unnecessary-virtual-specifier` 放到 `-Werror` 之后 |
| 4 | 内核构建 `build-kernel-2.log` | `clang: error: no such include directory: '…/build/xnu/ios-obj/EXPORT_HDRS/libsa' [-Werror,-Wmissing-include-dirs]` | 新增设备侧 `scripts/build-verified-root-probe.py`，追加 `-Wno-missing-include-dirs` |
| 5 | 内核构建 `build-kernel-3.log`、`build-kernel-4.log` | `NativeKeyStoreKeybagFile.h:100:55: error: use of undeclared identifier 'VNODE_LOOKUP_NOFOLLOW_ANY'`（5 处） | `build-arm-driver.py` 的 AppleKeyStoreState 路径和 `KeyStore/build.mk` 加兼容宏；同时补 `-Wno-deprecated-enum-enum-conversion` / `-Wno-reorder-init-list` 等 |
| 6 | dagu 模块编译 `logs/.../archive-13-dagu-make.log` | `-Wdeprecated-enum-enum-conversion`、`-Wreorder-init-list`、`-Wunnecessary-virtual-specifier` 在 `-Werror` 下成为错误 | `dagu-cc.py`、`dagu-wifi.py`、`dagu-media-video.py`、`dagu-ufs-disk.py` 增加 Xcode 27 兼容抑制 |
| 7 | Bootstrap `build-kernel-bootstrap.log` | `dagu-cc: Sm8250Platform kit missing (run unixnu fetch or check out/feeds/*/kits/Sm8250Platform)`；随后 `No rule to make target '/A650Gmu.c'` | 导出 `UNIXNU_OUT` 指向真实 out 目录；临时 bootstrap 工作树配置 `device/build/dagu-wifi` |
| 8 | Bootstrap `build-kernel-bootstrap-3.log` | `dagu-cc: Adreno650 firmware missing: …/a650_gmu.bin` | 从设备仓历史 `7e90a5f^` 恢复 A650 固件到 gitignored 的 `firmware/` 目录 |
| 9 | Bootstrap `build-kernel-bootstrap-6.log` | `build-xnu-4k-baseline.sh: line 818: test -f "$VERIFIED_ROOT_ARCHIVE" failed` | 导出 `XNU_VERIFIED_ROOT_ARCHIVE=…/verified-root-os-xnu-bundle/libVerifiedRootProbe.a` |
| 10 | Bootstrap 多次 `build-kernel-bootstrap-*.log` | `ld: symbol(s) not found for architecture arm64`，40 个未解析弱导入（`_native_ufs_store_readv`、`_nw_wifi_*`、`_sheng_*`、`_native_aks_*`、`_arm64_platform_idle_*_hook` 等） | 设备 `CompatWeakSymbols.cpp` 弱定义；UfsDisk 补 `native_ufs_store_readv`；构建 ath11k 并合并；最后 2 个显示变量也在弱兼容文件里 |
| 11 | Bootstrap `build-kernel-bootstrap-10.log` | `error: use of undeclared identifier 'FALSE'`（新兼容文件） | 改用 `(BOOL)0` |
| 12 | Bootstrap `build-kernel-bootstrap-11.log` | `static assertion failed due to requirement '32U == 64': the named-scan frequency list must match nw_abi.h`；`missing field 'rx_packet_ex' initializer` | 使用旧 Ath12kWifi `61c3fac` 构建旧 ABI 的 `libDaguAth11kWifi.a`（`0eb45d00…`，1,867,032 B） |
| 13 | 真实内核 `build-kernel-final.log` | `dagu-display-softguard.patch did not apply to …/GopFramebuffer: 5 out of 6 hunks failed--saving rejects` | 历史扫描定位 GopFramebuffer `96c18349`，`--local-module driver:GopFramebuffer=…` pin |
| 14 | 真实内核 `build-kernel-final-2.log` | `Undefined symbols… "_native_external_display_active", referenced from ArmCpu::psciIdleEnter`；`_native_legacy_panel_off` | 在 `CompatWeakSymbols.cpp` 加两个弱零变量（旧 GopFramebuffer 不导出） |
| 15 | `build package` `build-package.log`、`build-package-2.log` | `Elf32Convert.c:89:18: error: variable 'mPhdrBase' set but not used [-Werror,-Wunused-but-set-global]`；Elf64 同样 | 手动 `make -C …/BaseTools/Source/C -j8 BUILD_OPTFLAGS="-Wno-unused-but-set-global -Wno-unused-but-set-variable -Wno-deprecated-non-prototype"` 预构建 BaseTools |

补充：内核链路中曾尝试过 `-Wl,-undefined,dynamic_lookup` 让弱导入未解析，但 Xcode 27 静态内核链接仍拒绝；最终改为提供真实实现/弱桩，未保留该链接放宽。

---

## 7. 最终阶段执行命令与结果

最终阶段均显式使用：

```bash
--config ../UniXNU-dagu/unixnu.local.toml
--local-module "driver:GopFramebuffer=/Users/chuzu/Documents/deepseek-harness/default-workspace/GopFramebuffer-96c18349"
```

（`-D` 不会自动加载设备仓的 `unixnu.local.toml`，所以显式加 `--config`；GopFramebuffer 旧 revision 通过 `--local-module` 覆盖，不改官方仓库。）

| 步骤 | 结果 | 产物/哈希 |
|---|---|---|
| `build kernel` | 成功（16:25:56） | `kernel.macho` 130,506,752 B，SHA-256 `f9c12ec3b74858cb08fc50c9062fae6ba98b1ab38b1ff69bf23467c1675cf473` |
| `build package` | 成功（16:26:49） | `AARCH64-RELEASE/UniXNU.efi`，SHA-256 `cf6b4088f40dcb57c030282787839135d4aafebf00f48d52834e845ca42a62c5` |
| `build firmware --uefi ../uefi-dagu` | 成功（16:31:31） | `SILICIUM_UEFI.fd` 3.0 MiB，SHA-256 `187655a7715186f5979ea2ca24cd91b4268d4f3f15e7201480b7d855e839cda9` |
| `build payload` | 成功（16:32:18） | `payload.img` 167,772,160 B，SHA-256 `eed487955a37c45a3fa21cbd20f848809a4140d659f7f9f6043ebe81f0a9b2bf` |
| `bootimg` | 成功（16:32:23） | `boot.img` 169,938,944 B，SHA-256 `94c8a313fad57accb51527c3ed25116102d1132f7974a83853b2a287990a58ac` |

`boot.json` 校验：UEFI FD 哈希为 `187655a7…`、DTB 哈希为 `11debe3b…`、payload/ramdisk 字节数 167,772,160、header_version 1、`hardware_tested=false`。
`payload.json` 校验：kernel/payload_kernel 哈希均为 `f9c12ec3…`；trust_cache 为 `7416ca4f…`；`gpu_addon_sha256=null`；`data_ramdisk_sha256=null`；`skip_setup=false`。

---

## 8. 本地改动与工作区状态

设备仓 `UniXNU-dagu/` 的本地修改（**未 commit、未 push**）：

```text
 M package/core/Common/build.mk
 M package/drivers/KeyStore/build.mk
 M package/drivers/UfsDisk/compat/UfsRamBlockStoreBridge.cpp
 M scripts/build-arm-driver.py
 M scripts/dagu/dagu-cc.py
 M scripts/dagu/dagu-media-video.py
 M scripts/dagu/dagu-ufs-disk.py
 M scripts/dagu/dagu-wifi.py
?? package/core/Common/CompatWeakSymbols.cpp
?? scripts/build-verified-root-probe.py
```

完整补丁（含新增文件的 diff）在 [dagu-local-changes.diff](dagu-local-changes.diff)。被 gitignore 的构建输入（A650 固件、ath11k 库/旧 workspace、GopFramebuffer 旧 worktree、IPSW 缓存）不在 diff 中，位置见 [BUILD-NOTES-dagu.md](BUILD-NOTES-dagu.md)。

工作区状态：

- 官方 `UniXNU/`：`git status` 为空（清除了 VerifiedRoot 测试产生的 `__pycache__`）。
- 官方 GopFramebuffer 子模块 HEAD：`94af491`（main）；最终构建使用的是单独 worktree `GopFramebuffer-96c18349`。
- 临时 `UniXNU-dagu-bootstrap` 工作树和未用的 `GopFramebuffer-c24022f0` 工作树已移除。
- 保留的构建输入：
  - `GopFramebuffer-96c18349/`
  - `UniXNU-dagu/build/dagu-wifi/Ath12kWifi/`（main 工作区）
  - `UniXNU-dagu/build/dagu-wifi/Ath12kWifi-old/`（`61c3fac` 旧 ABI worktree）
  - `UniXNU-dagu/build/dagu-wifi/libDaguAth11kWifi.a` 及 `include/`
  - `UniXNU-dagu/.cache/firmware/…`
- 两个 VerifiedRoot target-volume 只读挂载仍保留。

---

## 9. 交付文件

| 文件 | 说明 |
|---|---|
| [dagu-iPadOS-17.7.11-21H461-boot.img](dagu-iPadOS-17.7.11-21H461-boot.img) | 最终 boot 镜像 |
| [boot.json](boot.json) | bootimg 元数据与哈希 |
| [BUILD-NOTES-dagu.md](BUILD-NOTES-dagu.md) | 详细构建记录/复现命令/限制 |
| [TASK-LOG-dagu-20261227.md](TASK-LOG-dagu-20261227.md) | 本任务日志 |
| [dagu-local-changes.diff](dagu-local-changes.diff) | 设备仓本地改动完整 patch |
| [SHA256SUMS.txt](SHA256SUMS.txt) | 交付文件校验清单 |

工作区日志目录：[../logs/](../logs/)；构建树日志目录：[../UniXNU-dagu/out/dagu/ipados-17.7.11-21H461/dagu/logs/](../UniXNU-dagu/out/dagu/ipados-17.7.11-21H461/dagu/logs/)。

---

## 10. 未完成项、风险与后续建议

1. **平台种子**：payload 使用 `unique_chip_id=ac6ddcb54ddd360b`（dagu 历史公开构建脚本默认值）。本机没有 adb/fastboot，也没有连接设备可读取用户设备值。若你有自己的 UniqueChipID，请用该值重新执行 `build payload` + `bootimg`（无需重编内核）；命令见 [BUILD-NOTES-dagu.md](BUILD-NOTES-dagu.md) §8。
2. **未做真机验证**：只验证了 boot 结构、哈希和配置一致性；尚未 `fastboot boot`。`boot.json` 标注 `hardware_tested=false`。
3. **未构建 userdata / 单 47 GiB APFS 容器**：payload 按设计不带 `data_ramdisk`。完整 iPadOS 启动还需要匹配的 `unixnu` userdata 容器。
4. **未构建 hooks/userland**：GPU Metal 插件、音频 HAL、Wi-Fi supplicant、diag/OSD 等未包含；payload 使用 Apple 基础 trust cache（`7416ca4f…`），没有自定义 owner CDHash，`gpu_addon_sha256=null`。如需这些功能，按 dagu README 的 hooks/userland 流程另行构建。
5. **旧 revision / 兼容层**：最终内核使用旧 GopFramebuffer（`96c18349`）与旧 ABI Ath12kWifi（`61c3fac`），设备仓增加了 Xcode 27 告警抑制、AKS 兼容宏、弱符号兼容文件和 UFS readv；这些是为适配当前 UniXNU main 与 iPadOS 17 的必要临时工作。若上游修复漂移，建议重新评估并尽量移除兼容层。
6. **Homebrew 未安装**：无 sudo 环境下使用了 conda 方案；如果后续需要 Homebrew 专有命令，需要在有管理员权限的终端中安装。
7. **只读卷**：OS/SystemOS 的 dmgs 仍挂载在工作区 `.cache/firmware/target-volumes/`，可按需 `hdiutil detach`。
8. **提交状态**：设备仓改动未提交、未 push；官方 `UniXNU/` 仓库 clean。

---

**日志结束**  
生成时间：2026-12-27（Asia/Shanghai）
