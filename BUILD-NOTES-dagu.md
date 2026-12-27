# UniXNU × dagu（iPadOS 17.7.11 / 21H461）本机构建记录

- 构建时间：2026-12-27（Asia/Shanghai）
- 工作目录：`/Users/chuzu/Documents/deepseek-harness/default-workspace`
- 交付文件：`dist/dagu-iPadOS-17.7.11-21H461-boot.img`
- 结论：**boot.img 已生成**，Android boot header `ANDROID!`，header_version 1；**未在真机验证**（本机无 adb/fastboot，也未检测到已连接的设备）。

## 1. 交付物与关键哈希

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `dist/dagu-iPadOS-17.7.11-21H461-boot.img` | 169,938,944 B | `94c8a313fad57accb51527c3ed25116102d1132f7974a83853b2a287990a58ac` |
| `dist/boot.json` | 717 B | 见 `dist/SHA256SUMS.txt` |
| `UniXNU-dagu/out/.../kernel/kernel.macho` | 130,506,752 B | `f9c12ec3b74858cb08fc50c9062fae6ba98b1ab38b1ff69bf23467c1675cf473` |
| `UniXNU-dagu/out/.../payload/payload.img` | 167,772,160 B | `eed487955a37c45a3fa21cbd20f848809a4140d659f7f9f6043ebe81f0a9b2bf` |
| `uefi-dagu/Build/daguPkg/RELEASE_CLANGPDB/FV/SILICIUM_UEFI.fd` | 3.0 MiB | `187655a7715186f5979ea2ca24cd91b4268d4f3f15e7201480b7d855e839cda9` |
| `uefi-dagu/Resources/DTBs/dagu.dtb` | 917 KiB | `11debe3bfdbd6b3fde6ada8a70099736fd3795621a94eafdd225e2479b929784` |
| `UniXNU-dagu/out/.../package/Build/Out/AARCH64-RELEASE/UniXNU.efi` | 97 KiB | `cf6b4088f40dcb57c030282787839135d4aafebf00f48d52834e845ca42a62c5` |
| `UniXNU-dagu/.cache/firmware/ipsw-21H461-trust.bundle` | 61,356 B | `7416ca4f8377146626bb284e2133c76bee6cb4e3ee0af5d648b186235a7323a7` |

`boot.json` 记录：`image_sha256` 与上表一致；`fd_sha256` 与 UEFI FD 一致；`dtb_sha256` 与 DTB 一致；`ramdisk_bytes=167772160`（payload.img）；`hardware_tested=false`。
`payload.json` 记录：`kernel_sha256=payload_kernel_sha256=f9c12ec3…`；`trust_cache_sha256=7416ca4f…`（board 允许的 Apple 基础 bundle）；`gpu_addon_sha256=null`、`data_ramdisk_sha256=null`、`skip_setup=false`。

## 2. 环境（第 1 步）与安装偏差（第 2 步）

- macOS 27.0 (26A425)，Apple M6，12 核，16 GiB，Xcode 27.2 (27B52)，iPhoneOS27.2 SDK。
- **本机没有 sudo 权限，未安装 Homebrew**。所有缺失工具都装在用户目录：
  - `~/miniconda3/envs/unixnu`：Python 3.12.16、cmake 4.5.2、ninja 1.13.2、dtc 1.7.2、unifdef 2.12、LLVM/clang/lld 23.1.7、OpenSSL 3.6.5、pkgconf 3.0.11、zstd。
  - rustup 1.29.4 + rustc 1.98.0 + rust-src（rsproxy.cn）。
  - GNU mtools 4.0.50（源码编译）；ipsw v3.1.763（装入 conda env bin）。
  - 使用清华 conda-forge 镜像和 GitHub 代理 `gh-proxy.org`。
- `/usr/bin/unifdef` 本身已是 2.12；conda 环境内另有 2.12。
- 原请求的 Homebrew、`brew install ...` 路径未使用；这是为了绕过无 sudo 的替代方案，构建本身不依赖 Homebrew。

## 3. 仓库（第 3 步）

| 目录 | 来源 | 检出提交 |
|---|---|---|
| `UniXNU/` | https://github.com/UniXNU/UniXNU.git（main） | `1fdfbc52d9d3aa72e29ac7ff686a02887d22c1eb` |
| `UniXNU-dagu/` | https://github.com/hysonli1/UniXNU-dagu.git | `e72f60627ea82326b1ad1d52e2566c0128b71224` |
| `uefi-dagu/` | https://github.com/hysonli1/UniXNU-uefi-dagu.git | `dbfb86c09ec253a61535ea4096abe8b4f164b510` |

注意：`hysonli1/UniXNU` 返回 404；主仓库实际为 `UniXNU/UniXNU`。官方 `UniXNU/` 仓库现在 `git status` 为空（只读使用，无修改）。

## 4. 输入与 VerifiedRoot（第 4 步）

- `defconfig dagu_defconfig` → `UniXNU-dagu/out/dagu/ipados-17.7.11-21H461/dagu/.config`。
- `fetch` 拉取 xnu、libplatform、libdispatch、AvailabilityVersions、mu_basecore、IOStorageFamily、libpthread、corecrypto-2023 等。设备 `feeds.toml` 的 sm8250 源 commit 为 `166235ec…`。fetch 写回 `UniXNU-dagu/unixnu.lock`。
- IPSW 通过 `ipsw fetch OS Cryptex1,SystemOS StaticTrustCache Cryptex1,SystemTrustCache`（另拉 `KernelCache DeviceTree`）获取到 `UniXNU-dagu/out/ipsw/21H461/`：
  - OS `044-76040-038.dmg`（4.8 GiB，SHA-256 被 profile pin 校验）
  - SystemOS `044-76034-038.dmg`（3.1 GiB）
  - 两个 trustcache、`kernelcache.decompressed`、`DeviceTree.j120ap.im4p`
- 只读挂载到 `UniXNU-dagu/.cache/firmware/target-volumes/{os-mount,systemos-mount}`；卷 UUID 与脚本期望一致：OS `04769D26-2CA0-4825-B443-E2E5F88300F2`，SystemOS `8846FE78-2910-4297-AF97-D59BB6F8FC16`。两个只读卷在交付时仍挂载，方便继续调试。
- VerifiedRoot 主机自检（`kits/VerifiedRoot/tests/check.py`）：**PASS 9 groups**，生成 RSA-3072 owner/other 密钥与 `verified-root.dylib`。
- `scripts/build-owner-os-policy.py`：**PASS — 1,483,785 blocks 全部由 C/RSA 校验**。
- `scripts/build-owner-systemos-policy.py`：**PASS — 806,400 blocks 全部由 C/RSA 校验**；该脚本上游 main 未提供，使用设备仓 `package/_NO_USE/scripts/build-owner-systemos-policy.py` 复制进构建树（tree）执行，未修改官方源码。
- 基础 trust bundle 由 `scripts/bundle-ipsw-trust.py` 用 StaticTrustCache + Cryptex1,SystemTrustCache 合成，哈希 `7416ca4f…`，与 board 允许值一致。

## 5. 关键失败与修复（按出现顺序）

完整原始输出在工作区 `logs/` 以及 `UniXNU-dagu/out/dagu/ipados-17.7.11-21H461/dagu/logs/`。

1. **Git 直连失败**：`fatal: unable to access 'https://github.com/…': Error in the HTTP2 framing layer`，且 raw/kernel.org 直连超时。改用工作区 `gitconfig-proxy` 把 GitHub 重写到 `gh-proxy.org`，Linux stable 源码通过 GitHub `gregkh/linux` 镜像预克隆。
2. **无 sudo**：`sudo: a password is required`。改用用户目录 Miniconda/conda-forge 工具链（见 §2）。
3. **显示库警告顺序**（已知坑）：`OSSymbol.h:383:15: error: virtual method 'isEqualTo' is inside a 'final' class and can never be overridden [-Werror,-Wunnecessary-virtual-specifier]`。把设备 `scripts/build-arm-driver.py` 的 `-Wno-unnecessary-virtual-specifier` 从探测插入（位于 `-Wall` 前）改为追加在 `-Werror` 之后。
4. **VerifiedRoot 探针缺少 libsa 导出目录**：`clang: error: no such include directory: '…/build/xnu/ios-obj/EXPORT_HDRS/libsa' [-Werror,-Wmissing-include-dirs]`。新增设备同名覆盖 `scripts/build-verified-root-probe.py`，在 `-Werror` 后追加 `-Wno-missing-include-dirs`。
5. **AppleKeyStoreState 与 XNU 10063 不匹配**：`NativeKeyStoreKeybagFile.h:100:55: error: use of undeclared identifier 'VNODE_LOOKUP_NOFOLLOW_ANY'`（5 处）与 `-Wdeprecated-enum-enum-conversion` / `-Wreorder-init-list`。设备 `scripts/build-arm-driver.py` 为 `AppleKeyStoreState` 追加 `-DVNODE_LOOKUP_NOFOLLOW_ANY=VNODE_LOOKUP_NOFOLLOW`；`package/drivers/KeyStore/build.mk` 同样补该宏；`dagu-cc.py`、`dagu-wifi.py`、`dagu-media-video.py`、`dagu-ufs-disk.py` 补 Xcode 27 新告警抑制（`-Wno-deprecated-enum-enum-conversion`、`-Wno-enum-enum-conversion`、`-Wno-reorder-init-list`、`-Wno-c99-designator`、`-Wno-missing-designated-field-initializers`、`-Wno-unnecessary-virtual-specifier`）。
6. **A650 固件缺失**：`dagu-cc: Adreno650 firmware missing: …/package/drivers/Adreno650/firmware/a650_gmu.bin`。从设备仓历史删除前提交 `7e90a5f^` 的 `package/A650/firmware/` 恢复 GMU/SQE/ZAP 等 7 个文件到当前 gitignored 目录；GMU/SQE/ZAP 哈希与 `proprietary-files.txt` 一致。
7. **GopFramebuffer 候选内核循环依赖**：`kernel candidate not found; pass --candidate out/…/kernel/kernel.macho`。用临时 `UniXNU-dagu-bootstrap` 设备工作树关闭 legacy display/Touch/Sensors，构建并 prelink 出候选内核（候选 SHA-256 `043c4e35…`，备份在 `logs/kernel-bootstrap-candidate.macho`）。该临时工作树在最终构建后已移除。
8. **Xcode 27 静态链接不接受未解析弱导入**：`ld: symbol(s) not found for architecture arm64`，包含 `_native_ufs_store_readv`、`_nw_wifi_*`、`_sheng_*`、`_native_aks_*`、`_arm64_platform_idle_*_hook` 等 40 个弱符号。分别处理：
   - 在 `package/core/Common/CompatWeakSymbols.cpp` 为当前 ArmCpu/AppleKeyStoreState 引入但 dagu/iPadOS 17 不存在的可选 hook 提供**弱定义**（空指针/0/false/-1/no-op），语义等于“原本未解析为 0”；
   - 在 `UfsDisk/compat/UfsRamBlockStoreBridge.cpp` 补 `native_ufs_store_readv` 的无持久 store 拒绝实现；
   - 构建 ath11k 并合并进 `libWifi.a`（见下一项）；
   - GopFramebuffer pin 的旧 revision 不导出两个 ArmCpu 使用的显示变量，也在 `CompatWeakSymbols.cpp` 中加弱零定义。
9. **ath11k 库缺失及 ABI 漂移**：`libWifi.a` 缺少 `_nw_wifi_*`；接入 `UniXNU/Ath12kWifi` main 后出现 `static_assert(DAGU_WIFI_SCAN_FREQUENCIES == NW_WIFI_SCAN_FREQUENCIES_MAX)` 失败（**32U == 64**）与 `NW_WIFI_OPS` 缺少 `rx_packet_ex`。`a42666a`（2026-12-07）把 ABI 从 32 频点/无 `rx_packet_ex` 改为 64/有；dagu 的 `DaguWifiAbiMirror.h` 仍是旧 ABI。使用同一 source-lock 的 `Ath12kWifi` 提交 `61c3fac`（`a42666a^`，11 月 28 日）在 `build/dagu-wifi/Ath12kWifi-old` 构建出旧 ABI 的 `libDaguAth11kWifi.a`（`0eb45d00…`，1,867,032 B，32/32 符号导出）；当前 main 工作区的源码抓取与旧 worktree 复用 deps。
10. **dagu 显示补丁与新版 GopFramebuffer 不兼容**：`dagu-display-softguard.patch did not apply … 5 out of 6 hunks failed`（后续 vsync60/scanout-kona 也失败）。完整历史扫描（92 个提交）后，只有 2026-11-29 的 `96c18349`（及其近邻）能干净应用全部 5 个补丁；最终通过 `--local-module driver:GopFramebuffer=<绝对路径>/GopFramebuffer-96c18349` 使用该旧 revision。官方子模块 HEAD 仍为 main 的 `94af491`，`UniXNU` 仓库未改。
11. **BaseTools 编译被新 clang 以 -Werror 阻断**：`Elf32Convert.c:89:18: error: variable 'mPhdrBase' set but not used [-Werror,-Wunused-but-set-global]`（Elf64 同样）。用 `make -C <edk2>/BaseTools/Source/C -j8 BUILD_OPTFLAGS="-Wno-unused-but-set-global -Wno-unused-but-set-variable -Wno-deprecated-non-prototype"` 预构建 BaseTools；随后 `build package`/`build firmware` 成功。

## 6. 设备仓库本地改动（未提交、未 push）

`git -C UniXNU-dagu status --short`：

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

完整 patch（含新增文件）见 `dist/dagu-local-changes.diff`。被 gitignore 的构建输入（A650 固件、ath11k 库、GopFramebuffer 旧 worktree、IPSW/target-volume 缓存）不在 diff 中。

## 7. 最终步骤结果

- `build kernel`：成功；`kernel.macho` `f9c12ec3…`，大小 130,506,752 B；GopFramebuffer 旧 pin、Touch/Sensors、19 个 dagu 模块及 XNU 预链接均通过。
- `build package`：成功；`AARCH64-RELEASE/UniXNU.efi` `cf6b4088…`。
- `build firmware --uefi ../uefi-dagu`：成功；`uefi-dagu/Build/daguPkg/RELEASE_CLANGPDB/FV/SILICIUM_UEFI.fd` `187655a7…`。
- `build payload`：成功；160 MiB，`trust_cache_sha256=7416ca4f…`，kernel hash `f9c12ec3…`。
  - **平台种子 `unique_chip_id` 使用的是 dagu 公开历史构建脚本中的默认值 `ac6ddcb54ddd360b`**（本机没有 adb/fastboot，也没有连接设备可读取）。如果这是你自己的安装，请确认该 seed；需要更换时重新运行 payload+bootimg（无需重编内核），命令见 §8。
- `bootimg`：成功；`boot.img` 169,938,944 B，`94c8a313…`，`ANDROID!` / header_version 1；已复制到 `dist/dagu-iPadOS-17.7.11-21H461-boot.img`。

## 8. 复现/重编命令

```bash
cd /Users/chuzu/Documents/deepseek-harness/default-workspace
source ./env.sh
cd UniXNU

# 仅需在改 seed 后重建 payload + bootimg：
python3 ./unixnu build payload -D ../UniXNU-dagu --out ../UniXNU-dagu/out \
  --config ../UniXNU-dagu/unixnu.local.toml \
  --unique-chip-id <YOUR_SEED> \
  --local-module "driver:GopFramebuffer=/Users/chuzu/Documents/deepseek-harness/default-workspace/GopFramebuffer-96c18349"

python3 ./unixnu bootimg -D ../UniXNU-dagu --out ../UniXNU-dagu/out \
  --config ../UniXNU-dagu/unixnu.local.toml \
  --uefi ../uefi-dagu --dtb ../uefi-dagu/Resources/DTBs/dagu.dtb --target RELEASE \
  --local-module "driver:GopFramebuffer=/Users/chuzu/Documents/deepseek-harness/default-workspace/GopFramebuffer-96c18349"
```

- 重编完整内核时需要同样的 `--local-module` pin；`env.sh` 还设置了 `UNIXNU_OUT`、`UNIXNU_DEVICE`、`XNU_VERIFIED_ROOT_ARCHIVE`、`DYLD_FALLBACK_LIBRARY_PATH` 等。
- 若从干净输出重建，还需再次完成 VerifiedRoot 两步 bootstrap（`check.py` + 两份 policy）并在 `dagu-gop-display.py` 运行前准备候选 `kernel.macho`；当前输出目录已包含这些产物。
- `GopFramebuffer-96c18349/` 是本地 pin 工作树，不要删除；`UniXNU-dagu/build/dagu-wifi/Ath12kWifi-old/` 是旧 ABI 的 ath11k 源码工作树；`build/dagu-wifi/libDaguAth11kWifi.a` 与 `include/nw_*.h` 是当前设备构建输入（gitignored）。

## 9. 未完成/限制

- **未在真机 `fastboot boot` 验证**；本机没有 adb/fastboot，也未检测到 USB 设备。`boot.json` 的 `hardware_tested=false`。
- **未构建 `userdata` / 单 47 GiB APFS 容器**。payload 按 `unixnu.local.toml` 有意不带 `data_ramdisk`；`boot.img` 提供 UEFI FD + DTB + payload（内核/ADT/trust cache）。完整 iPadOS 启动还需要匹配的 `unixnu` userdata/APFS 容器（本任务只要求 boot.img）。
- **未构建 hooks/userland**（GPU Metal 插件、音频 HAL、Wi-Fi supplicant、diag/OSD 等）；payload 的 owner trust cache 使用的是 Apple 基础 bundle（哈希 `7416ca4f…`，board 允许），没有追加自定义 owner CDHash；`gpu_addon_sha256=null`。若需要这些功能，请按设备 README 的 `hooks-boot` / userland 流程另行构建。
- 本构建为了兼容当前 main 使用了多处设备侧兼容层，并用旧 revision 的 GopFramebuffer（11 月 29 日）与旧 ABI 的 Ath12kWifi（11 月 28 日）。这不是对当前 main 的全新原厂组合；若上游后续修复这些漂移，应重新评估并去掉旧的 pin/兼容桩。
- 官方 `UniXNU/` 仓库保持 clean；设备仓改动未提交、未 push。
