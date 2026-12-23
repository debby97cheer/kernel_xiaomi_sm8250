# pipa Kernel — RKSU Android 17 `init.rc` Injection Fix

> 修复 Xiaomi Pad 6 (pipa) 在 Android 17 + 4.19 non-GKI + RKSU 下 `ksud post-fs-data` 从不执行、导致所有内核模块无法生效的问题。

## ⚠️ Compatibility — Read Before Flashing

**This kernel is NOT universal. It is built for one specific ROM build.**

| Item | Required value |
|---|---|
| Device | Xiaomi Pad 6 (`pipa` / `23043RP34G`) |
| ROM | **Project Infinity X v4.3 for Xiaomi Pad 6, released 20/12/2026** (maintainer Mufasa) |
| `init.rc` | `/system/etc/init/hw/init.rc` must be **exactly 58,427 bytes** and identical to this ROM's file |
| Root | **RKSU** `v3.0.0-30-legacy-90-g065a2b7d (32424)`, KSU kernel version `919009` |
| Kernel base | `4.19.325-perf` (non-GKI), branch `17.rksu-teo` of `SD870/kernel_xiaomi_sm8250` |
| Android | 17 (`ro.build.version.sdk=37`; fingerprint is spoofed to `pipa:14/.../OS2.0.20.0.UMZCNXM`) |

**Do NOT flash on:** other ROMs, other Android versions, other devices, or later Project Infinity X releases whose `init.rc` differs.

Reason: the fix serves an **equal-length (58,427 B) replacement `init.rc` blob** generated from this exact ROM's `init.rc`. Reading it on a ROM with a different `init.rc` will feed init the wrong configuration and will likely prevent booting.

### 适用范围（中文速览）

仅适用于 **小米平板 6 (pipa) + Project Infinity X v4.3（2026-12-20 发布）+ 内置 RKSU v3.0.0-30-legacy-90-g065a2b7d**。其他 ROM、其他版本、其他机型均不可直刷。ROM 更新后 `boot` 分区会被覆盖，需要重新刷入本内核。

## Problem

On Android 17, `init` reads `init.rc` with `fstat()` for a fixed size followed by a single `read_iter()` call — there is no EOF (`ret == 0`) read. Legacy RKSU's `read_iter_proxy()` only appends `exec u:r:su:s0 root -- /data/adb/ksud post-fs-data` on that EOF read, so the line is never appended and the KernelSU userspace boot stage never runs, silently.

Symptoms before the fix:
- `su` works and the manager shows "Working", but no `ksud post-fs-data` / `ksud service` ever runs
- Every module stays in `/data/adb/modules_update/` with `update: true, remove: true` and is never merged across reboots
- Uninstalling a module only writes the `remove` flag; "Undo" persists after reboot
- ReZygisk / NeoZygisk never activate, LSPosed install is blocked with `A metamodule with custom installer is active / Current state: Pending changes`
- No KSU / overlay mounts, no `zygisk` daemon

Tracked upstream: [KernelSU-Next #1732](https://github.com/KernelSU-Next/KernelSU-Next/issues/1732).

## Fix

Equal-length `init.rc` blob replacement (based on the approach in [zysftd/initrc-shim](https://github.com/zysftd/initrc-shim)):

- `patches/ksu_rc_blob.h` — generated from this ROM's `/system/etc/init/hw/init.rc` (58,427 B) plus RKSU's 4 boot triggers, padded to the exact same length. The `exec` line uses `u:r:su:s0` to match `KERNEL_SU_DOMAIN="su"` in RKSU's `selinux/selinux.h`.
- `patches/android17-initrc-fix.patch` — modifies `drivers/kernelsu/ksud.c` so `read_iter_proxy()` serves the blob by `ki_pos` instead of relying on EOF append.
- `configs/running.config.gz` — baseline config extracted from the running kernel via `/proc/config.gz` (`CONFIG_KSU=y`, `CONFIG_KSU_MANUAL_HOOK=y`, `CONFIG_LOCALVERSION="-perf"`).

## Flash

Download `AnyKernel3-pipa-rksu-fix-v3.zip` from [Releases](../../releases), then:

```bash
adb reboot recovery
# Recovery: Apply update -> Apply from ADB
adb sideload AnyKernel3-pipa-rksu-fix-v3.zip
```

AnyKernel3 replaces only the kernel and keeps your existing ramdisk, cmdline, dtb and AVB layout. No wipe required. It auto-detects the active A/B slot (`_a` / `_b`).

**Back up your original boot partition before flashing:**

```bash
adb shell su -c 'dd if=/dev/block/by-name/boot_$(getprop ro.boot.slot_suffix) of=/data/local/tmp/boot_orig.img'
adb pull /data/local/tmp/boot_orig.img .
```

## Verify

```bash
adb shell su -c 'dmesg | grep "served blob"'
# expected: KernelSU: read_iter_proxy: served blob ret=58427 pos=58427 size=58428
adb shell su -c 'dmesg | grep -iE "escape to root for init executing ksud|post-fs-data triggered"'
adb shell su -c 'grep -i "ksud::" /data/adb/ksu/log/logcat.log'
```

Confirmed on this ROM:
- `ReZygisk v1.0.0 (515-333d423-release)` → `[Monitor: ✅, ReZygisk 64-bit: ✅, ReZygisk 32-bit: ✅]`
- `LSPosed v2.2.3 (7982)` → activated
- Modules merge from `modules_update/` normally, no "Undo" state, no `Pending changes` error

## Rollback

```bash
fastboot flash boot_b boot_orig.img   # or boot_a, depending on your active slot
fastboot reboot
```

Or switch to the other A/B slot / reflash the ROM's original boot image.

## Rebuild

Use the GitHub Actions workflow `.github/workflows/build-kernel.yml` (manual dispatch). It applies the patch and blob, builds with clang-14 using `configs/running.config.gz`, checks `kernelrelease=4.19.325-perf`, and packages an AnyKernel3 zip.

To adapt this fix to a different ROM, regenerate `patches/ksu_rc_blob.h` from that ROM's `init.rc` with [gen_init_rc_blob.py](https://github.com/zysftd/initrc-shim/blob/main/gen_init_rc_blob.py), then rebuild.

## Credits

- Kernel source: [SD870/kernel_xiaomi_sm8250](https://github.com/SD870/kernel_xiaomi_sm8250) (`17.rksu-teo`)
- RKSU: [rsuntk/KernelSU](https://github.com/rsuntk/KernelSU)
- Equal-length init.rc blob approach: [zysftd/initrc-shim](https://github.com/zysftd/initrc-shim)
- AnyKernel3: [osm0sis/AnyKernel3](https://github.com/osm0sis/AnyKernel3)
