# rtwo (SM8550 / Moto Edge 40 Pro) — Bring-up progress

Date: 2026-12-26

## Summary

- **Phase 1 (done and validated on device):** pure ACK 6.18.39 kernel (`src/ack-6.18-minimal`). Boot with persistent logs (`pstore/blk` on `logfs`), interactive USB Gadget (ADB + CDC-ACM + CDC-NCM), SPMI/PMICs, thermal sensors, RTC, reboot-mode and physical buttons (Power / Volume).
- **Phase 2 (ready for test 14):** ACK **6.18.67** kernel (`src/android_kernel_motorola_sm8550`) with out-of-tree modules and separate devicetrees, standardized to standard `android_*` repository and directory names (branch `6.18`).
  - All 7 `android_*` repositories are published under `rtwo-kernel` on default branch `6.18` (device and vendor repos created as standalone repositories).
  - Clean vermagic: `6.18.67-android17-6-g5b778c005158`.
  - Phase B blockers fixed and rebuilt; images ready in `build/rtwo-6.18/out/`.

See root `PROGRESS.md` for full details.
