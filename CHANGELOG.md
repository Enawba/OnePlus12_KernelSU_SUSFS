# Changelog

All notable changes to this repository are documented in this file.

## Unreleased

### Added
- **NoMount Suite (NMS)** hookless metamodule support (`NMS: true` across all OnePlus 12 configs, `nomount_ref` workflow input, and `00_NoMount-Module-vX.Y.Z.zip` release mirroring).
- **BORE CPU scheduler** (`enable_bore`, `bore_default_on`) for `android14-6.1`.
- **ADIOS I/O scheduler** (`enable_adios`) for `android14-6.1` (`6.1.118`, `6.1.141`, `6.1.157`).
- **Critical upstream CVE backports** (`common/cve/6.1`, 20 fixes) with automated reporting in build summaries and release notes.
- **SUSFS v2.4.0** integration with `Bouteillepleine/kernel_patches` (`susfs_ref`, `patches_ref`, CFI SELinux symbol fix, seccomp filter preservation, `_ghost/_hook/_pathhide` cloaks).
- **MLGO register allocation** on OnePlus 12 `6.1` using Clang 19.1.2 (`Bouteillepleine/Clang`).
- **KMI ABI verification** against stock `abi.stg` (`.github/scripts/kmi_check.py`) plus OPlus duplicate export and `task_struct` KABI slot fixes.
- **Stock `/proc/config.gz` spoofing** (`spoof_config_gz`), automatically enabled when Droidspaces is active.
- **Re-Kernel KSU module** optional build (`rekernel_module`).
- **Android 16 `6.1.157`** OnePlus 12 configuration (`configs/a16/OP12-6.1.157.json`) and manifest (`manifests/a16/oneplus_12_6.1.157_w.xml`).
- **CI & release tooling**: config/manifest validation (`validate-configs.yml`), weekly upstream canary (`nms-canary.yml`), `00_DOWNLOADS.md`, `00_CHECKSUMS.txt`, spoofed KernelSU Next manager APK attachment, and ccache flag fingerprinting/normalization.

### Preserved
- **OnePlus 12 targets**: ColorOS 17 (`OP12-A17`), Android 16 (`OP12-A16`), Android 15 (`OP12-A15`), and Android 14 (`OP12-A14`).
- **OnePlus 12 features**: Faster SDP Charging (`sdp900ma`, 900 mA USB 3.0), ThinLTO, Baseband Guard (BBG), BBRv3, CAKE/PIE qdiscs, TTL/HL target, IP Set, IPv6 NAT, tmpfs xattr/POSIX ACL, Unicode bypass fix, Droidspaces (`ds`), NTSync (`ntsync`), and `op12-source-monitor.yml`.
