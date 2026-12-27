# LineageOS MT6785 (4.19) — BakaSU + SUSFS 2.3.00

![Kernel](https://img.shields.io/badge/Linux-4.19-blue)
![Root](https://img.shields.io/badge/Root-BakaSU%20(Multi--Manager)-green)
![SUSFS](https://img.shields.io/badge/SUSFS-2.3.00%20Inline%20Hook-purple)
![SoC](https://img.shields.io/badge/SoC-MediaTek%20MT6785-orange)
![Toolchain](https://img.shields.io/badge/Clang-r416183b%20(LLVM)-lightgrey)
![License](https://img.shields.io/badge/License-GPL--2.0-red)

Custom **Linux 4.19** kernel for Xiaomi **MediaTek MT6785** devices, based on [`LineageOS/android_kernel_xiaomi_mt6785`](https://github.com/LineageOS/android_kernel_xiaomi_mt6785) (`lineage-24.0`), compiled with **BakaSU** (formerly ReSukiSU) and **SUSFS 2.3.00** inline hooks.

> **WARNING — READ BEFORE FLASHING**
> - **Linux 4.19 AOSP / LineageOS ROMs ONLY.** **Do NOT flash** on stock MIUI 14 / Android 13 or any ROM using a **4.14** kernel — it will not boot.
> - **Always back up your active `boot` partition** before flashing.
> - Flashable ZIPs are packaged with **AnyKernel3** configured specifically for MT6785 (`block=/dev/block/by-name/boot;`, `is_slot_device=1;`). Never touch `boot_para`.

---

## Table of Contents

- [Supported Devices & Build Info](#supported-devices--build-info)
- [Features & Kernel Configuration](#features--kernel-configuration)
- [Quick-Start Post-Flash Setup](#quick-start-post-flash-setup)
- [1. Root Managers (Multi-Manager Support)](#1-root-managers-multi-manager-support)
- [2. Mount Metamodules (Required for Modules)](#2-mount-metamodules-required-for-modules)
- [3. SUSFS Management (ReSuSFS vs. Built-in)](#3-susfs-management-resusfs-vs-built-in)
- [Installation & Recovery Guide](#installation--recovery-guide)
- [Verification Commands](#verification-commands)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Building From Source](#building-from-source)
- [Maintainer Hardening Notes (Optional Future Rebuild)](#maintainer-hardening-notes-optional-future-rebuild)
- [Security Notes & Disclaimer](#security-notes--disclaimer)
- [Credits](#credits)

---

## Supported Devices & Build Info

| Field | Value |
| --- | --- |
| **Devices** | Redmi Note 10S (`rosemary`, `secret`, `maltose`), POCO M5s (`rosemary_p`) |
| **SoC** | MediaTek Helio G95 (`MT6785`) |
| **Defconfig** | `rosemary_defconfig` |
| **Kernel Base** | `LineageOS/android_kernel_xiaomi_mt6785` (`lineage-24.0`, Linux `4.19`) |
| **Root Driver** | [BakaSU](https://github.com/Baka-SU/BakaSU) (`main` built Dec 26, 2026 — `v1.0.0` era) |
| **Hiding Stack** | SUSFS `2.3.00` (built-in via `CONFIG_KSU_SUSFS=y`, inline hooks) |
| **Compiler** | Android Clang `r416183b` (`LLVM=1 LLVM_IAS=1`) |
| **Partition Layout** | A/B slots — `/dev/block/by-name/boot_a` (`sdc36`), `/dev/block/by-name/boot_b` (`sdc56`) |
| **Release** | [`v1.0-bakasu-susfs`](https://github.com/taoidr/android_kernel_xiaomi_mt6785/releases/tag/v1.0-bakasu-susfs) |
| **Verified Build** | `Image.gz-dtb` (`Dec 26 22:46`, ~16 MB) |

---

## Features & Kernel Configuration

| Feature / Option | State | Notes |
| --- | --- | --- |
| `CONFIG_KSU` | `y` | BakaSU kernel driver built directly into kernel image |
| `CONFIG_KSU_MULTI_MANAGER_SUPPORT` | `y` | Accepts BakaSU, official KernelSU, and KowSU managers |
| `CONFIG_KSU_TRACEPOINT_HOOK` / `MANUAL_HOOK` | `not set` | Disabled (mutually exclusive with SUSFS inline hooks) |
| `CONFIG_KSU_SUSFS` | `y` | Built-in SUSFS `2.3.00` inline hooks (no LKM needed) |
| `CONFIG_KSU_SUSFS_SUS_PATH` | `y` | Hide suspicious files and directories from target apps |
| `CONFIG_KSU_SUSFS_SUS_MOUNT` | `y` | Hide module/root mounts (manually merged into `vfs_create_mount`) |
| `CONFIG_KSU_SUSFS_SUS_KSTAT` | `y` | Spoof `stat` / inode metadata |
| `CONFIG_KSU_SUSFS_SPOOF_UNAME` | `y` | Spoof kernel `uname` string |
| `CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG` | `y` | Spoof `/proc/cmdline` / bootconfig values |
| `CONFIG_KSU_SUSFS_OPEN_REDIRECT` | `y` | Redirect file open paths inside kernel |
| `CONFIG_KSU_SUSFS_SUS_MAP` | `y` | Hide mapped files from `smaps_rollup` and `pagemap` |
| `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER` | `y` | UID priority filtering |
| `CONFIG_KSU_SUSFS_ENABLE_LOG` | `y` | Kept on in `v1.0` for boot debugging (see [Hardening Notes](#maintainer-hardening-notes-optional-future-rebuild)) |
| `CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS` | `not set` | Kept off in `v1.0` for post-flash verification |
| **NoMount (`CONFIG_NOMOUNT`)** | **Not included** | Not compiled into this 4.19 kernel; use a mount metamodule below |

**Manual LineageOS 4.19 backport merges:** Because LineageOS backported newer VFS/MM APIs (`<linux/fs_context.h>` and `mmap_lock`) into Linux 4.19, `fs/super.c`, `fs/namespace.c` (`vfs_create_mount()`), and `fs/proc/task_mmu.c` (`show_smaps_rollup()` / `pagemap_read()`) were manually merged instead of forcing raw rejected patch hunks.

---

## Quick-Start Post-Flash Setup

1. **Flash** `BakaSU-SUSFS-mt6785.zip` from Recovery and reboot to Android.
2. **Install** one supported manager APK (**BakaSU Manager** recommended; `arm64`, non-`-wear`).
3. **Install** **one** mount metamodule (e.g., **Meta-Overlayfsx** or **Hybrid Mount**) so systemless modules can mount, then reboot.
4. **Configure SUSFS** using **either** **ReSuSFS** (`v26.10.23`, full reboot required) **or** BakaSU Manager's built-in SUSFS tab — pick one to avoid conflicting rules.

---

## 1. Root Managers (Multi-Manager Support)

Because this kernel enables `CONFIG_KSU_MULTI_MANAGER_SUPPORT=y`, the driver recognizes the APK v2 signing certificates of **BakaSU Manager**, **official KernelSU Manager**, and **KowSU Manager** by default.

> **Version snapshot verified as of December 27, 2026.** Always pick a manager matching the current driver API — mixing older ReSukiSU / SukiSU-Ultra APKs can cause `Unsupported` or `AppProfile` struct mismatches.

| Manager | Tested / Current Version (Dec 2026) | Package / Notes | Download |
| --- | --- | --- | --- |
| **BakaSU Manager** *(Recommended)* | **`v1.0.0`** (Dec 19, 2026, commit `5a0e8dd`) | Native driver match + **built-in SUSFS UI**. Download the **`arm64` APK (NOT `-wear`)**. Avoid `universal` unless needed. | [Releases (`latest`)](https://github.com/Baka-SU/BakaSU/releases/latest) · [v1.0.0](https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0) · [Nightlies](https://github.com/Baka-SU/BakaSU/actions) |
| **Official KernelSU** (`tiann/KernelSU`) | **`v3.3.2` (`32767`)** (Dec 12, 2026) | Asset: `KernelSU_v3.3.2_32767-release.apk`. Works for root/modules, **no built-in SUSFS UI** (pair with ReSuSFS). | [Releases (`latest`)](https://github.com/tiann/KernelSU/releases/latest) |
| **KowSU** (`KOWX712/KernelSU`) | Tracks **KernelSU `v3.3.2`** (`master` CI `#ci_2800`, Dec 13, 2026) | Package: `com.kowx712.supermanager`. Use KowSU's signed APK from Releases or its `build-manager.yml` Actions artifact. | [Releases (`latest`)](https://github.com/KOWX712/KernelSU/releases/latest) · [Repo](https://github.com/KOWX712/KernelSU) |

### Manager Tips
- **Skip `arm64-wear`:** BakaSU's `-wear` APK is for Wear OS only and should not be installed on phones.
- **Ignore LKM / "Direct Install" prompts:** Root is built straight into the kernel image. BakaSU intentionally masks embedded LKM status to stop third-party managers from nagging you to overwrite your boot image.
- **Only run one manager if possible:** Although multi-manager recognizes multiple valid managers simultaneously, installing extra managers increases your root attack surface.
- **Custom/spoofed managers:** Must be signed with a **2048-bit RSA key using APK Signature Scheme v2 only**. You can register one additional custom signature inside BakaSU Manager.
- **Don't install unnecessary helper apps:** Standalone tools like `KsuWebUI` are unnecessary here (BakaSU/KernelSU/KowSU render module WebUIs natively) and are frequently flagged by root detectors.

---

## 2. Mount Metamodules (Required for Modules)

Modern KernelSU / BakaSU builds separate module mounting into pluggable **metamodules**. Because **NoMount is not compiled into this kernel**, you need a mount-based metamodule to install systemless modules (hosts blockers, audio mods, system overlays, etc.), while built-in **SUSFS** hides those mounts from target apps.

> **Important rules:**
> - Install **only ONE metamodule** at a time. Remove any previous metamodule (including NoMount) and reboot before flashing a different one.
> - **Avoid abandoned / vanished repos (late 2026):**
>   - `KernelSU-Modules-Repo/meta-overlayfs` (`v1.3.1`) and `KernelSU-Modules-Repo/meta-mm` were **archived read-only on October 21, 2026**.
>   - `backslashxx/mountify` returned **HTTP 404** as of December 22, 2026 — do **not** download random re-uploads from unverified mirrors.

| Metamodule | Current Version (Dec 2026) | Backend / Best For | Download |
| --- | --- | --- | --- |
| **Meta-Overlayfsx** *(Recommended OverlayFS)* | **`v1.4.0`** (Dec 24, 2026) | Maintained fork of `meta-overlayfs` (`meta-overlayfsx`). Single sparse ext4 image, no background daemon, offline WebUI, conflict inspector, staged updates, rotating boot logs. | [Releases](https://github.com/RipperHybrid/Meta-Overlayfsx/releases) |
| **Hybrid Mount** | **`v6.3.0`** (Dec 23–24, 2026) | Per-module / per-path policy engine combining **OverlayFS** and **Magic Mount** (skip VFS rules — no kernel VFS provider is present on this build). | [Releases](https://github.com/Hybrid-Mount/meta-hybrid_mount/releases) · [KSU Repo](https://modules.kernelsu.org/en/modules/hybrid_mount/) |
| **Magic Mount-rs** | **`v4.2.1`** (GitHub, Dec 12, 2026) / **`v4.3.1-1017`** (KSU Repo, Dec 26, 2026) | Pure **Magic Mount** (bind mounts) in Rust. Great alternative if a specific module behaves better without OverlayFS. | [Releases](https://github.com/Tools-cx-app/meta-magic_mount-rs/releases) · [KSU Repo](https://modules.kernelsu.org/en/modules/magic_mount_rs/) |
| *Legacy: `meta-overlayfs`* | *`v1.3.1` (Dec 2, 2025 — archived)* | Reference implementation only; no longer maintained. Prefer **Meta-Overlayfsx** above. | [Archived Releases](https://github.com/KernelSU-Modules-Repo/meta-overlayfs/releases) |

### Why doesn't the NoMount module integrate here?
Both [`maxsteeel/nomount`](https://github.com/maxsteeel/nomount) (`v2.4.0`) and [`NoMount-Suite`](https://github.com/Bouteillepleine/NoMount-Suite) require either a kernel compiled with **`CONFIG_NOMOUNT=y`** or a GKI (`5.10–6.18`) kernel with LKM loading support. This non-GKI **4.19** kernel uses **SUSFS 2.3.00** for path/mount hiding without NoMount's kernel patch.

---

## 3. SUSFS Management (ReSuSFS vs. Built-in)

Your kernel already includes built-in **SUSFS `2.3.00`**. Pick **one** of the two methods below to configure it so two tools do not overwrite each other at boot:

### Option A — ReSuSFS Module *(Recommended for Power Users & KernelSU/KowSU Managers)*
- **Download:** [`ahmed-alnassif/ReSuSFS`](https://github.com/ahmed-alnassif/ReSuSFS/releases) — latest verified release: **`v26.10.23`** (Oct 23, 2026)
- **Why use it:**
  - Official SUSFS module supporting **KernelSU and BakaSU** (works smoothly if you prefer KernelSU Manager or KowSU Manager, which lack built-in SUSFS UIs).
  - **Auto-detects built-in `CONFIG_KSU_SUSFS=y`** and automatically skips downloading any SUSFS LKM.
  - Strong default hiding rules out of the box, clean config files under `/data/adb/ReSuSFS/`, export/restore backups, WebUI config editor, and **UserHub** script manager (`post-fs-data` / `boot-completed` / scheduled scripts).
- **Install rule:** Flash the ZIP in your manager and perform a **full reboot** (**hot install is NOT supported**).
- **Verify:** Run `ReSuSFS --status` in a root shell to confirm SUSFS is active and see which features are enabled.

### Option B — BakaSU Manager Built-in SUSFS Tab *(Minimal / Zero Extra Modules)*
- If you use **BakaSU Manager**, you can manage built-in SUSFS toggles directly from the manager's dedicated SUSFS page without flashing an extra module.
- Features unsupported by SUSFS `2.3.00` (such as `2.4+`-only APIs) automatically remain disabled/unavailable — this is normal.

> **Compatibility note:** Avoid mixing **ReSuSFS** auto-rules and **BakaSU Manager** SUSFS overrides at the same time. If you switch from built-in management to ReSuSFS, clear or disable duplicate built-in overrides first.

---

## Installation & Recovery Guide

### 1. Back Up Your Active `boot` Partition First
From **Recovery** (TWRP / PBRP / LineageOS Recovery) via ADB on your PC:
```powershell
adb shell "getprop ro.boot.slot_suffix; ls -la /dev/block/by-name/boot*"
# Replace boot_b with boot_a if getprop prints _a (NEVER touch boot_para!)
adb shell "dd if=/dev/block/by-name/boot_b of=/tmp/boot_b-backup.img bs=4096"
adb pull /tmp/boot_b-backup.img boot_b-backup.img
```
Confirm `boot_b-backup.img` is a full partition image (tens of MB, never 0 bytes) and keep a copy off the phone.

### 2. Flash the Kernel ZIP
- **LineageOS Recovery:** **Apply update → Apply from ADB**, then run:
  ```powershell
  adb sideload BakaSU-SUSFS-mt6785.zip
  ```
  Accept the unsigned-package confirmation if prompted, then reboot to system.
- **TWRP / PBRP:** Copy `BakaSU-SUSFS-mt6785.zip` to the device → **Install** → select ZIP → swipe to flash → reboot.
- **Existing Root (Kernel Flasher / Manager):** Use the updated ZIP containing `block=/dev/block/by-name/boot;` and `is_slot_device=1;` (always flash from Recovery on first install).

### 3. Emergency Recovery (If Bootlooping)
Boot into **Fastboot** and restore your backup to the active slot:
```powershell
fastboot flash boot_b boot_b-backup.img
fastboot reboot
```
*(Swap `boot_b` for `boot_a` if your active slot is `_a`.)*

---

## Verification Commands

Run after booting Android:
```powershell
# Confirm kernel timestamp (expect Dec 26 22:46) and slot
adb shell "uname -a; getprop ro.boot.slot_suffix"

# Confirm SUSFS & BakaSU symbols + ReSuSFS status (if installed)
adb shell "su -c 'ReSuSFS --status 2>/dev/null; ls -la /data/adb/metamodule'"
```
Inside **BakaSU Manager** (or **KernelSU / KowSU**), the home screen should show **Working** with your kernel version.

---

## Troubleshooting & FAQ

- **AnyKernel3 aborts with `unable to determine /dev/block/bootdevice/by-name/boot partition`:**
  MT6785 does **not** expose `/dev/block/bootdevice/by-name/`. On this device, partitions live under `/dev/block/by-name/` (and `/dev/block/platform/11270000.ufshci/by-name/`). Ensure `anykernel.sh` uses:
  ```sh
  block=/dev/block/by-name/boot;
  is_slot_device=1;
  ```
- **Why does the NoMount module say it isn't integrated?**
  NoMount requires `CONFIG_NOMOUNT=y` in the kernel (or a GKI LKM), which is intentionally omitted in this build. Remove NoMount, reboot, and install **Meta-Overlayfsx**, **Hybrid Mount**, or **Magic Mount-rs**.
- **Manager shows "Unsupported" or breaks App Profiles:**
  Make sure you are not using an outdated ReSukiSU/SukiSU APK. Uninstall the old manager and install **BakaSU `v1.0.0`**, **KernelSU `v3.3.2`**, or current **KowSU**.
- **Detectors flag a WebUI app:**
  Uninstall standalone `KsuWebUI` — modern managers open module WebUIs natively.
- **ReSuSFS didn't apply after updating/installing:**
  ReSuSFS does **not** support hot install — perform a full reboot.

---

## Building From Source

1. **Dependencies (Ubuntu / WSL2):** `bc`, `bison`, `build-essential`, `cpio`, `curl`, `flex`, `gcc-aarch64-linux-gnu`, `git`, `libelf-dev`, `libssl-dev`, `python-is-python3`, `xz-utils`, `zip`, and Android Clang **`r416183b`**.
2. **Source & Patches:**
   - Kernel base: [`LineageOS/android_kernel_xiaomi_mt6785`](https://github.com/LineageOS/android_kernel_xiaomi_mt6785) (`lineage-24.0`)
   - Root driver: [`Baka-SU/BakaSU`](https://github.com/Baka-SU/BakaSU) (`kernel/setup.sh`)
   - SUSFS 4.19 backport & inline hooks: [`JackA1ltman/NonGKI_Kernel_Build_2nd`](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) (`susfs_patch_to_4.19.patch`, `susfs_inline_hook_patches.sh`)
   - Upstream SUSFS reference: [`simonpunk/susfs4ksu`](https://gitlab.com/simonpunk/susfs4ksu)
3. **Sync config & build** (always pass LLVM flags to `olddefconfig` to avoid interactive `syncconfig` loops on `COMPAT_VDSO`):
   ```bash
   export PATH="$HOME/mt6785-build/clang/bin:$PATH"
   make O=out ARCH=arm64 \
     CROSS_COMPILE=aarch64-linux-gnu- \
     LLVM=1 LLVM_IAS=1 \
     CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
     OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump \
     READELF=llvm-readelf OBJSIZE=llvm-size STRIP=llvm-strip \
     rosemary_defconfig olddefconfig

   make -j$(nproc) O=out ARCH=arm64 \
     CROSS_COMPILE=aarch64-linux-gnu- \
     LLVM=1 LLVM_IAS=1 \
     CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
     OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump \
     READELF=llvm-readelf OBJSIZE=llvm-size STRIP=llvm-strip
   ```
4. **Post-build sanity checks (before zipping):**
   ```bash
   grep -E "CONFIG_KSU(=|_SUSFS=|_MANUAL_HOOK=|_TRACEPOINT_HOOK=|_MULTI_MANAGER_SUPPORT=)" out/.config
   grep -E " (kernelsu_init|ksu_handle_setresuid|susfs_alloc_non_unshare_ksu_vfsmnt)" out/System.map
   grep -rnE "ksu_handle_set(res)?uid" kernel/ security/ fs/
   ```
5. **Package with AnyKernel3:** Copy `out/arch/arm64/boot/Image.gz-dtb` beside `anykernel.sh` (`block=/dev/block/by-name/boot;`, `is_slot_device=1;`; switch `dump_boot;`/`write_boot;` to `split_boot;`/`flash_boot;` if recovery shares the `boot` ramdisk) and zip from the root of the folder.

---

## Maintainer Hardening Notes (Optional Future Rebuild)

The `v1.0` build intentionally keeps logging on and kernel symbols visible for easy initial testing. For a stealthier daily-driver rebuild later, consider updating `rosemary_defconfig`:
```kconfig
# CONFIG_KSU_SUSFS_ENABLE_LOG is not set
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
```
Also verify your `kernel/sys.c` `ksu_handle_setresuid` call site explicitly before publishing future builds, and consider publishing a `SHA256SUMS.txt` alongside each Release ZIP so users can verify download integrity.

---

## Security Notes & Disclaimer

- **Multi-manager trade-off:** `CONFIG_KSU_MULTI_MANAGER_SUPPORT=y` relaxes the fixed package-name check so KernelSU and KowSU managers work alongside BakaSU. Only install official signed APKs from the links above.
- **No warranty:** Modifying boot partitions and kernel code carries inherent risk of bootloops or data loss. You assume full responsibility for flashing this image on your device.
- **License:** Linux kernel sources and driver patches are licensed under **GPL-2.0**.

---

## Credits

- [LineageOS/android_kernel_xiaomi_mt6785](https://github.com/LineageOS/android_kernel_xiaomi_mt6785) — MT6785 Linux 4.19 kernel base
- [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) ([docs](https://bakasu.org/)) — BakaSU kernel driver & manager (formerly ReSukiSU)
- [tiann/KernelSU](https://github.com/tiann/KernelSU) — upstream KernelSU
- [KOWX712/KernelSU](https://github.com/KOWX712/KernelSU) — KowSU fork & manager
- [simonpunk/susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) — SUSFS upstream
- [JackA1ltman/NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) — SUSFS 4.19 non-GKI backport & inline hook scripts
- [ahmed-alnassif/ReSuSFS](https://github.com/ahmed-alnassif/ReSuSFS) — ReSuSFS module & UserHub
- [RipperHybrid/Meta-Overlayfsx](https://github.com/RipperHybrid/Meta-Overlayfsx), [Hybrid-Mount/meta-hybrid_mount](https://github.com/Hybrid-Mount/meta-hybrid_mount), [Tools-cx-app/meta-magic_mount-rs](https://github.com/Tools-cx-app/meta-magic_mount-rs) — maintained metamodules
- [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3) — flashable ZIP framework
