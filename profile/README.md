# rtwo (SM8550 / Moto Edge 40 Pro) — Bring-up progress

Date: 2026-12-27

## Summary

- **Phase 1 (done and validated on device):** pure ACK 6.18.39 kernel (`src/ack-6.18-minimal`). Boot with persistent logs (`pstore/blk` on `logfs`), interactive USB Gadget (ADB + CDC-ACM + CDC-NCM), SPMI/PMICs, thermal sensors, RTC, reboot-mode and physical buttons (Power / Volume).
- **Phase B (done and validated on device):** ACK **6.18.67** kernel (`rtwo-kernel/android_kernel_motorola_sm8550`, branch `6.18`) with out-of-tree modules and separate devicetrees.
  - Clean default boot verified on hardware (Attempt 32, `#11`, **75 loaded modules** including all 72 `vendor_boot` + extra modules):
    - UFS 4.0 + ICE, `pstore_blk` (`panic_write`, `/sys/fs/pstore` mounted), and live USB ADB.
    - `qcom-cpufreq-hw` active on all 3 clusters (`policy0`, `policy3`, `policy7`).
    - Full `sched-walt` working with `android_arch_task_struct_size=512`: `core_ctl` initialized on CPU groups `0` (`0..2`), `3` (`3..6`), and `7` (`7`); **88** `/proc/sys/walt/` entries; `walt` governor active on all 3 clusters.
  - Key fixes landed on `6.18`:
    - **Kernel (`04c470e29`):** UFS clock-gating fix, `sched/walt` `top_tasks` `GFP_KERNEL` pre-allocation, and `CONFIG_GKI_DYNAMIC_TASK_STRUCT_SIZE` runtime guard.
    - **Modules (`76092fcf43`):** `qcom-spmi-sdam` size fix (`385c1d640`), `rpmh-regulator` fix (`05726324f2`), `qcom-tsens` fix (`01b7bdcc2c`), and `gcc-kalama` GP clock fix (`76092fcf43`).
    - **Device common (`ba22c88`):** `android_arch_task_struct_size=512` in `BOARD_KERNEL_CMDLINE` for WALT dynamic `task_struct` vendor data.

## Repositories (`rtwo-kernel`, branch `6.18`)

| Repository | Commit | Content |
|---|---|---|
| [`android_kernel_motorola_sm8550`](https://github.com/rtwo-kernel/android_kernel_motorola_sm8550) | `04c470e29` | ACK 6.18.67, `pstore/blk`, `ashmem_c`, `bootlog_rawdump`, `sched/topology`, UFS clock-gating fix, `sched/walt` fixes |
| [`android_kernel_motorola_sm8550-modules`](https://github.com/rtwo-kernel/android_kernel_motorola_sm8550-modules) | `76092fcf43` | Out-of-tree SM8550/Motorola modules + `qcom-spmi-sdam`, `rpmh-regulator`, `qcom-tsens`, `gcc-kalama` fixes |
| [`android_kernel_motorola_sm8550-devicetrees`](https://github.com/rtwo-kernel/android_kernel_motorola_sm8550-devicetrees) | `f600d9cf` | `rtwo` DTBs/overlays + `simple-framebuffer`, `disable_console_update`, `splash_region` (`no-map`) |
| [`android_device_motorola_sm8550-common`](https://github.com/rtwo-kernel/android_device_motorola_sm8550-common) | `ba22c88` | Standard `lineage.dependencies` + `android_arch_task_struct_size=512` in `BOARD_KERNEL_CMDLINE` |
| [`android_device_motorola_rtwo`](https://github.com/rtwo-kernel/android_device_motorola_rtwo) | `552fb92` | `rtwo` device tree (vendor-neutral overlays) |
| [`android_vendor_motorola_sm8550-common`](https://github.com/rtwo-kernel/android_vendor_motorola_sm8550-common) | `2316e41` | Common vendor blobs |
| [`android_vendor_motorola_rtwo`](https://github.com/rtwo-kernel/android_vendor_motorola_rtwo) | `747e2bc6` | `rtwo` vendor blobs |

## Next milestone (Phase C)

- Rebuild kernel `Image` + in-tree modules under commit `04c470e29` and build all 54 out-of-tree module groups.
- Live-test display/GPU/touch (`msm_drm`/`nt37705`, `kalama-panel-regulator`, `kalama_drm_dp_helper`, `msm_kgsl`, `touchscreen_mmi`, `goodix_brl_mmi`, `goodix_fod_mmi`).
- Package Android 17 `vendor_ramdisk`, `vendor_dlkm.img`, and `system_dlkm.img`.
