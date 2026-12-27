# LineageOS MT6785 (4.19) - BakaSU + SUSFS 2.3.00

![Kernel](https://img.shields.io/badge/Linux-4.19-blue)
![Root](https://img.shields.io/badge/Root-BakaSU%20(Multi--Manager)-green)
![SUSFS](https://img.shields.io/badge/SUSFS-2.3.00-purple)
![SoC](https://img.shields.io/badge/SoC-MediaTek%20MT6785-orange)
![Toolchain](https://img.shields.io/badge/Clang-r416183b-lightgrey)
![License](https://img.shields.io/badge/License-GPL--2.0-red)

Custom **Linux 4.19** kernel for Xiaomi **MediaTek MT6785** devices built from [`LineageOS/android_kernel_xiaomi_mt6785`](https://github.com/LineageOS/android_kernel_xiaomi_mt6785) (`lineage-24.0`), with **BakaSU** (multi-manager root) and **SUSFS 2.3.00** inline hooks compiled directly into the kernel image.

> **Read before flashing**
> - **For Linux 4.19 AOSP / LineageOS ROMs only.** Do **not** flash on stock MIUI 14 / Android 13 or any ROM running a **4.14** kernel. It will not boot.
> - **Back up your active `boot` partition** before installing.
> - Never flash or modify `boot_para`.

---

## Quick Start

1. **Download** the flashable ZIP from [**Releases (`v1.0-bakasu-susfs`)**](https://github.com/taoidr/android_kernel_xiaomi_mt6785/releases/tag/v1.0-bakasu-susfs).
2. **Back up** your current `boot` partition and **flash** the ZIP from Recovery.
3. **Install one root manager** (**BakaSU Manager** recommended; official **KernelSU** and **KowSU** also work).
4. **Install one mount metamodule** (such as **Meta-Overlayfsx** or **Hybrid Mount**) if you plan to use modules, then reboot.
5. **Configure SUSFS** using **either** the **ReSuSFS** module **or** BakaSU Manager's built-in SUSFS tab (pick one, not both).

---

## Supported Devices & Build Info

| Field | Details |
| --- | --- |
| **Devices** | Redmi Note 10S (`rosemary`, `secret`, `maltose`), POCO M5s (`rosemary_p`) |
| **SoC** | MediaTek Helio G95 (`MT6785`) |
| **Kernel Base** | LineageOS `4.19` (`lineage-24.0`, `rosemary_defconfig`) |
| **Root** | [BakaSU](https://github.com/Baka-SU/BakaSU) (multi-manager enabled) |
| **SUSFS** | `2.3.00` (built-in inline hooks, no LKM required) |
| **Compiler** | Android Clang `r416183b` (`LLVM=1 LLVM_IAS=1`) |
| **Partition Target** | A/B slots: `/dev/block/by-name/boot_a` (`sdc36`), `/dev/block/by-name/boot_b` (`sdc56`) |
| **Latest Release** | [`v1.0-bakasu-susfs`](https://github.com/taoidr/android_kernel_xiaomi_mt6785/releases/tag/v1.0-bakasu-susfs) |

---

## What's Included

| Feature | Status | Description |
| --- | --- | --- |
| **BakaSU (`CONFIG_KSU`)** | Enabled | Built-in kernel root driver (formerly ReSukiSU) |
| **Multi-Manager (`CONFIG_KSU_MULTI_MANAGER_SUPPORT`)** | Enabled | Supports BakaSU, official KernelSU, and KowSU |
| **SUSFS (`CONFIG_KSU_SUSFS`)** | Enabled | Built-in `2.3.00` inline hooks (`MANUAL_HOOK` / `TRACEPOINT_HOOK` disabled) |
| **Path & Mount Hiding (`SUS_PATH`, `SUS_MOUNT`)** | Enabled | Hides root files, folders, and module mounts from target apps |
| **Metadata & Maps Hiding (`SUS_KSTAT`, `SUS_MAP`)** | Enabled | Spoofs inode `stat` metadata; hides mapped entries from `smaps_rollup` and `pagemap` |
| **Spoofing (`SPOOF_UNAME`, `SPOOF_CMDLINE_OR_BOOTCONFIG`)** | Enabled | Spoofs `uname` and `/proc/cmdline` / bootconfig output |
| **Open Redirect & UID Filter (`OPEN_REDIRECT`, `PRIORITY_UID_FILTER`)** | Enabled | Kernel-level path redirection and UID priority filtering |
| **SUSFS Logging (`ENABLE_LOG`)** | Enabled | Active in `v1.0` for troubleshooting |
| **Symbol Hiding (`HIDE_KSU_SUSFS_SYMBOLS`)** | Disabled | Disabled in `v1.0` |
| **NoMount** | Not included |
