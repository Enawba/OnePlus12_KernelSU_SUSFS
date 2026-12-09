# OnePlus 12 KernelSU Next + NMS + SUSFS

GKI AnyKernel3 builds for the OnePlus 12 (`waffle` / SM8650) with KernelSU Next, NoMount Suite (NMS), SUSFS v2.4.0, BORE and ADIOS schedulers, BBRv3, and critical CVE backports, built from OnePlus official sources (`OnePlusOSS`) and the WildKernels / Bouteillepleine patch stacks.

[![Latest Release](https://img.shields.io/github/v/release/Enawba/OnePlus12_KernelSU_SUSFS?style=for-the-badge&logo=github&label=Latest%20Release&color=6C4AB6)](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Enawba/OnePlus12_KernelSU_SUSFS/total?style=for-the-badge&logo=icloud&logoColor=white&label=Downloads&color=2E8B57)](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/Enawba/OnePlus12_KernelSU_SUSFS/build-kernel-release.yml?style=for-the-badge&logo=githubactions&logoColor=white&label=Build)](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/actions)
[![SUSFS](https://img.shields.io/badge/SUSFS-v2.4.0-C2410C?style=for-the-badge)](https://gitlab.com/simonpunk/susfs4ksu)

Latest builds: [Releases](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/releases) | [Changelog](CHANGELOG.md)

## Disclaimer

Flashing a custom kernel can cause bootloops or data loss. Before flashing:

- Back up your data and your stock `boot.img` / `init_boot.img`.
- Know how to restore the stock boot images with `fastboot`.

You flash this kernel at your own risk.

## Device and compatibility

| Property | Value |
|---|---|
| Device | OnePlus 12 (`waffle`) |
| Models | `CPH2573`, `CPH2581`, `CPH2583` (`EX01`), `PJD110` (`CN01`) |
| SoC / platform | Snapdragon 8 Gen 3 (`SM8650` / `pineapple`) |
| Kernel KMI | `android14-6.1` |
| ROMs | Stock ColorOS 17 (current); older builds: stock OxygenOS / ColorOS 14–16 |
| Kernel `uname` | `<kernel>-android14-OP12-SUSFS` |

> **Note:** OnePlus has discontinued OxygenOS. From version 17 onward the stock firmware is **ColorOS 17**, and all builds here target ColorOS 17 going forward.

### Supported OS and kernel versions

| OS version | Kernel version(s) | Source tree |
|---|---|---|
| Android 17 | `android14-6.1.157` | [Enawba/android_kernel_common_oneplus_sm8650](https://github.com/Enawba/android_kernel_common_oneplus_sm8650/tree/oneplus/sm8650_c_17.0.0_oneplus12) (6.1.141 to 6.1.157, `android14-6.1-2025-12_r24` merge) |
| Android 16 | `android14-6.1.157`, `android14-6.1.141`, `android14-6.1.118` | `OnePlusOSS/android_kernel_common_oneplus_sm8650` |
| Android 15 | `android14-6.1.118`, `android14-6.1.75` | `OnePlusOSS/android_kernel_common_oneplus_sm8650` |
| Android 14 | `android14-6.1.57` | `OnePlusOSS/android_kernel_common_oneplus_sm8650` |

Check that your running kernel (`uname -r`) matches the ZIP version before flashing. Do not flash a kernel with a lower sublevel than your installed firmware.

## Features

- KernelSU Next root, compatible with the attached KernelSU Next / spoofed manager APK
- **NoMount Suite (NMS)** hookless support built in (stays dormant unless you install `00_NoMount-Module-vX.Y.Z.zip`)
- **SUSFS v2.4.0** (`susfs4ksu`): mount, path, kstat, uname, cmdline and memory-map hiding, plus ADB JDWP socket hiding
- **BORE CPU scheduler** (Burst-Oriented Response Enhancer)
- **ADIOS I/O scheduler** (Adaptive Deadline I/O Scheduler; switch back to `mq-deadline` at runtime via `/sys/block/<dev>/queue/scheduler`)
- **Critical CVE backports** (20 upstream CVE fixes for `android14-6.1`)
- **KMI check vs stock** (compares exported symbol CRCs against the GKI ABI)
- **MLGO** (`-mllvm -regalloc-enable-advisor=release`) enabled via Clang 19.1.2
- **Stock `/proc/config.gz` spoofing** (`spoof_config_gz`, automatically enabled when Droidspaces is active)
- **Re-Kernel KSU module** (optional `rekernel_module` build input for NoActive / Freezeit)
- Baseband Guard (BBG): LSM that protects critical partitions
- BBRv1 and BBRv3 TCP congestion control
- CAKE and PIE qdiscs
- ThinLTO
- Memory, I/O, CPU scheduler and network tuning patches (`opt`)
- TTL / HL target support
- IP set and IPv6 NAT
- tmpfs xattr and POSIX ACL (for meta-modules and Mountify)
- Unicode bypass fix for path traversal using non-printable codepoints
- Droidspaces container support
- NTSync
- Faster SDP charging: 900 mA instead of 500 mA on USB data ports that support it (USB 3.0)

## Installation

Requirements:

- Unlocked bootloader
- Backup of the stock `boot.img` / `init_boot.img` for your exact ColorOS build
- Existing root (Magisk, KernelSU or APatch) to use Kernel Flasher

Steps:

1. Download the `AK3_OP12_*.zip` that matches your Android and kernel version, plus one `KernelSU_Next_*-release.apk` (plain or `-spoofed_`) from [Releases](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/releases).
2. If you are switching from another root method:
   - Magisk: do a full Magisk uninstall after flashing the ZIP.
   - KernelSU LKM (patched `init_boot` / `boot`): restore the stock image first so LKM does not conflict with GKI KernelSU.
   - APatch: clean up `/data/adb` leftovers after flashing the ZIP.
3. Flash the kernel ZIP to the active slot with [Kernel Flasher](https://github.com/fatalcoder524/KernelFlasher/releases).
4. Install the attached KernelSU Next manager APK from the same release (use the `-spoofed_` APK if you want a randomized package name; avoid updating the manager past the kernel's UAPI version).
5. Install a metamodule (KernelSU Next mounts modules only through a metamodule):
   - **NoMount Suite (recommended, optional):** download `00_NoMount-Module-vX.Y.Z.zip` from the release assets and flash it in KernelSU Next Manager -> Modules -> Install from storage. Remove any existing metamodule and reboot first if switching.
   - **SUSFS userspace module (optional):** flash [ksu_module_susfs](https://github.com/sidex15/ksu_module_susfs/releases) from the manager.
6. Reboot and check `uname -r` and root status.

## NoMount Suite (optional)

NoMount (`CONFIG_NOMOUNT=y`) is compiled into the kernel in hookless mode and stays dormant unless you install `00_NoMount-Module-vX.Y.Z.zip`. Unlike traditional metamodules that overlay/bind-mount module files over system partitions, NoMount serves module files in place per file and per app without creating mounts.

- Rules, per-app hiding, and health checks are managed from the NoMount Suite WebUI inside KernelSU Next Manager.
- **Safety fallback:** if three consecutive boots fail to complete, NoMount disables itself automatically and the fourth boot comes up without it.
- Without the NoMount Suite module installed, the in-kernel NoMount code stays idle.

## Runtime controls and build options

- **ADIOS I/O scheduler:** active by default on supported `6.1` builds (`6.1.118`, `6.1.141`, `6.1.157`). Switch back to `mq-deadline` at runtime by writing `mq-deadline` to `/sys/block/<dev>/queue/scheduler`.
- **BORE CPU scheduler:** active on `6.1` builds (`enable_bore` workflow input).
- **Workflow inputs:** [build-kernel-release.yml](.github/workflows/build-kernel-release.yml) exposes `op_model` (`OP12-A17`, `OP12-A16`, `OP12-A15`, `OP12-A14`, `ALL`, `android14-6.1`), `op_target_model`, `enable_bore`, `enable_adios`, `enable_mlgo`, `susfs_ref`, `nomount_ref`, `patches_ref`, `spoof_config_gz`, `rekernel_module`, and `optimize_level` (`O2`/`O3`).

## Upstream monitoring and CI

- [`op12-source-monitor.yml`](.github/workflows/op12-source-monitor.yml) checks [`OnePlusOSS`](https://github.com/OnePlusOSS) every 12 hours, and on manual dispatch, for OnePlus 12 updates in:
  - `OnePlusOSS/kernel_manifest` (`oneplus/sm8650` files matching `oneplus_12*`)
  - `OnePlusOSS/android_kernel_common_oneplus_sm8650`, `android_kernel_modules_and_devicetree_oneplus_sm8650` and `android_kernel_oneplus_sm8650` (`*oneplus12*` / `waffle` branches, commit SHAs and `Makefile` sublevels)
  - New `SM8650` / OnePlus 12 repositories
- [`nms-canary.yml`](.github/workflows/nms-canary.yml) checks weekly for upstream drift across KernelSU Next, WildKernels, Bouteillepleine, NoMount Suite, SUSFS, and Baseband Guard, and dispatches a canary build on `OP12-A17` when tracked refs move.
- [`validate-configs.yml`](.github/workflows/validate-configs.yml) validates device JSON configs and XML manifests on push and pull requests.

State is stored on the [`monitor-state`](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/tree/monitor-state) branch. A new branch, manifest or kernel update opens an issue labeled `op12-source-update`.

## Links

- [WildKernels kernel patches](https://github.com/WildKernels/kernel_patches)
- [Kernel Flasher](https://github.com/fatalcoder524/KernelFlasher)
- [KernelSU Next manager](https://github.com/KernelSU-Next/KernelSU-Next/releases) / [WildKSU manager](https://github.com/WildKernels/Wild_KSU/releases)
- [SUSFS userspace module](https://github.com/sidex15/ksu_module_susfs/releases)

## Credits

Based on [WildKernels/OnePlus_KernelSU_SUSFS](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS) by fatalcoder524 and [Bouteillepleine/OnePlus-KsuNext_NMS](https://github.com/Bouteillepleine/OnePlus-KsuNext_NMS) by Bouteillepleine.

- [WildKernels kernel patches](https://github.com/WildKernels/kernel_patches)
- [Bouteillepleine kernel patches](https://github.com/Bouteillepleine/kernel_patches) & [Clang 19.1.2](https://github.com/Bouteillepleine/Clang)
- [NoMount Suite](https://github.com/Bouteillepleine/NoMount-Suite) by Bouteillepleine & Contributors
- [KernelSU](https://github.com/tiann/KernelSU) by tiann
- [KernelSU Next](https://github.com/KernelSU-Next/KernelSU-Next) by rifsxd
- [Magic-KSU](https://github.com/5ec1cff/KernelSU) by 5ec1cff
- [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) by simonpunk
- [SUSFS module](https://github.com/sidex15/ksu_module_susfs) by sidex15
- [BORE Scheduler](https://github.com/firelzrd/bore-scheduler) by firelzrd
- [ADIOS I/O Scheduler](https://github.com/firelzrd/adios) by firelzrd
- [Re-Kernel](https://github.com/Sakion-Team/Re-Kernel) by Sakion-Team
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3) by osm0sis
- [Baseband Guard](https://github.com/vc-teahouse/Baseband-guard) by vc-teahouse
- [Droidspaces](https://github.com/ravindu644/Droidspaces-OSS) by ravindu644
- [OnePlus kernel source](https://github.com/OnePlusOSS) by OnePlusOSS

## Issues

Report problems with these builds in [Enawba/OnePlus12_KernelSU_SUSFS issues](https://github.com/Enawba/OnePlus12_KernelSU_SUSFS/issues).
