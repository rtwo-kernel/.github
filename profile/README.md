# rtwo (SM8550 / Moto Edge 40 Pro) — Bring-up progress

Date: 2026-12-25

## Summary

- **Phase 1 (done and validated on the device):** kernel 6.18.39 from the ACK
  tree (`src/rtwo-6.18`). Boot with persistent logs (`pstore/blk` on `logfs`),
  interactive USB Gadget (ADB + CDC-ACM + CDC-NCM), SPMI/PMICs, thermal
  sensors, RTC, reboot-mode and physical buttons (Power / Volume).
- **Phase 2 (in progress):** run the stock Android 17 of rtwo on kernel
  **6.18.67** from the `moto-sm8550-Evo` tree (`src/kernel_motorola_sm8550-618`),
  using the out-of-tree modules and the separate devicetrees.
  - Current vermagic: `6.18.67-android17-6-gfc9c946199e5-dirty`.
  - There is **no complete boot** with this kernel yet. The device does not
    enumerate USB and returns to fastboot by itself. There is no new record
    on `logfs` or `ramdump`.

## Repositories (org `rtwo-kernel`, branch `6.18`)

| Repository | Content | State |
|---|---|---|
| `android_kernel_motorola_sm8550` | ACK 6.18 kernel + local patches: `pstore/blk` (offset/size + panic write), `ashmem_c`, `bootlog_rawdump` (`ramdump` partition), `sched/topology`, `rtwo-bringup.config` fragment | In sync on `6.18` (`fc9c94619`) plus the pending `rtwo-bringup.config` patch (41 built-in drivers). |
| `android_kernel_motorola_sm8550-devicetrees` | rtwo DTBs/overlays adapted to ACK 6.18 (cpufreq, LLCC, PCIe, USB) | In sync on `6.18` (`13bc427d`). |
| `android_kernel_motorola_sm8550-modules` | ~190 out-of-tree modules (QC base + Motorola) | In sync on `6.18` (`ddd0f4255c`). |
| `android_kernel_motorola_sm8550-bootstrap` | Empty temporary repository | Can be deleted (the current token has no `delete_repo` scope). |

## Local trees and environment

- `src/kernel_motorola_sm8550-618` — ACK kernel + local patches (branch `6.18`).
- `src/kernel_motorola_sm8550-modules-618` — out-of-tree modules.
- `src/kernel_motorola_sm8550-devicetrees-618` — rtwo DTBs/overlays.
- `src/device_motorola_sm8550-common-618`, `src/device_motorola_rtwo-618` — device trees.
- `build/evo618/` — `dtb.img`, `dtb-splash.img`, `dtbo.img`, `dtbs/`, `rtwo-old.dtb`,
  `evo618.config.bak` (original config), `attempt4.config` (original config +
  41 built-in drivers), `Image-origconfig-devtmpfs`, `Image-attempt4-builtin-oldDTB`,
  `modules_staging/` (262 `.ko`), `initramfs-root/`, `out/` (generated images).
- `logs/evo618/` — dumps of `logfs` and `ramdump` after each attempt.
- Toolchain: Yuki clang 24 (`~/toolchains/yuki`) with `HOSTLDFLAGS=-fuse-ld=lld`.
- Scripts: `build-evo618-modules.sh`, `build-evo618-vb.sh`, `pack-evo618.sh`.

## Work done in Phase 2

- Build of `Image` 6.18.67, the out-of-tree modules (last groups: `qcom/soc`,
  `tmecom`, `ice`, `ufs`, `eusb2`, `dwc3`, `securemsm-kernel`) and the
  controlled initramfs (~3.0 MiB, with `uadbd`, `pstore_blk` and watchdog).
- `pack-evo618.sh` packs the kernel, the initramfs, the 66 modules from
  `modules.load.vendor_boot` (+ USB extras from `vendor_dlkm`), `dtb` and `dtbo`.
- Fix in the Evo `.config`: `CONFIG_DEVTMPFS=y` (the original config did not
  set it, so `/dev` stayed empty in the initramfs).
- `Image-origconfig-devtmpfs` (original config + `DEVTMPFS`) and
  `Image-attempt4-builtin-oldDTB` (config + 41 built-in drivers) were generated.

## Boot attempts (Phase 2)

| # | Kernel | DTB / DTBO | Initramfs | Result |
|---|---|---|---|---|
| 1 | Evo original | Evo `dtb.img` + `dtbo.img` | `/skip_modules` | No USB; fastboot after ~139 s; no log |
| 2 | Evo original | Evo | USB first | No USB; fastboot after ~52 s; no log |
| 3 | Evo original | Evo | 66 modules | No USB; fastboot after ~124 s; no log |
| 4 | Evo + 41 built-in | old rtwo DTB + noop dtbo | `/skip_modules` | Hung for ~2 h; no log |
| 5 | Evo original + `DEVTMPFS` | Evo `dtb-splash` + `dtbo` | `/skip_modules` | No USB; fastboot after ~580 s; logfs/ramdump empty |
| 6 | Evo original + `DEVTMPFS` | Evo | 66 modules | Fastboot after ~210 s; no record (logfs, ramdump) |
| 7 | Evo original + `DEVTMPFS` | Evo | 5 UFS modules | Fastboot in <150 s; no record |
| 8 | Evo original + `DEVTMPFS` | Evo | `/skip_modules` (retest) | No USB; fastboot after ~580 s; no record |
| 9 | Evo original + `DEVTMPFS` | Evo | 66 modules (full list) | Fastboot after ~210 s; no record |
| 10 | Evo original + `DEVTMPFS` | Evo | only 5 UFS modules | Fastboot in <150 s; no record |
| 11 | Evo + 41 built-in (attempt4 config) | Evo `dtb-splash` + `dtbo` | `/skip_modules` | Fastboot after ~500 s; logfs/ramdump empty |
| 12 | Evo original + `DEVTMPFS` | Evo | base + USB (36 modules) | No USB; fastboot in <100 s; no record |
| 13 | Evo original + `DEVTMPFS` | Evo | UFS chain first (42) + rest (24) | Returned to fastboot after a long wait (>25 min); no log (logfs empty) |

Files: `logs/evo618/logfs-after-attempt8.img` to
`logs/evo618/logfs-after-attempt13.img` and
`logs/evo618/ramdump-after-attempt9-head.img` to
`ramdump-after-attempt11-head.img` (all without a kernel 6.18.67 record).

## Findings

- The Evo DTB selected by ABL is `kalama-v2-rtwo-base.dtb` (msm-id `519 65536`)
  and the device `qcom,board-id` (`577 45488`) matches overlay 7
  (`kalama-rtwo-row-dvt1b-overlay.dtbo`).
- The Evo DTB uses `qcom,kalama-*` compatibles (for example `qcom,kalama-ufshc`,
  `qcom,kalama-dwc-usb3-msm`). The ACK in-tree drivers do not match; the
  out-of-tree modules (`ufshcd_kalama`, `dwc3_kalama`, etc.) are required.
- Without UFS there is no `logfs`, so the init cannot write progress before
  `ufshcd_kalama` comes up. `bootlog_rawdump` also writes only after the
  `ramdump` partition appears.
- `Image` is a valid ARM64 Image; the `boot.img` format is the same as the old
  kernel that boots.

## Next steps

1. Finish attempt 13 (UFS chain first). If a log appears on `logfs`, use the
   per-module progress to find the module that hangs or fails.
2. If there is no log, check whether `/init` runs on the Evo kernel (for
   example, a diagnostic build with built-in UFS and early logging, or a
   bisection of the base modules).
3. With UFS and USB working: live `adb shell`, check `dmesg`, `pstore`, `logfs`,
   and compare the Evo DTB with the old DTB.
4. Phase C: display (`msm_drm`), touch, charger. Phase D: stock Android init,
   `vendor_dlkm` 6.18, encrypted `/data`.
