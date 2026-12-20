# Repository Guide for AI Agents

## Project

- This repository contains the Android common kernel source customized for the Xiaomi POCO M5 / Redmi 11 Prime 4G (`rock`, MediaTek MT6789).
- The kernel tree is built with Kleaf and Bazel for `android16-6.12`.
- Keep changes focused and preserve upstream kernel conventions.

## Build Configuration

- Device kernel configuration: `arch/arm64/configs/rock_612.fragment`.
- Kleaf build configuration: `build.config.rock.kleaf`.
- Device build and distribution targets are defined in `BUILD.bazel`.
- The device distribution target is `//common:rock_dist`.
- That target builds the kernel, device DTBs, in-tree modules, and MediaTek external modules.

## GitHub Actions

- The vanilla build workflow is `.github/workflows/vanilla-build.yml`.
- It supports optional AnyKernel3 packaging through the `package_anykernel` input.
- The `modversions` input controls `CONFIG_MODVERSIONS`; keep its default enabled unless asked otherwise.
- AnyKernel3 device packaging uses `scripts/ci/anykernel.sh` and targets the `rock` / `stone` device family.
- Validate workflow YAML and embedded shell after editing the workflow.
- Do not claim a GitHub Actions build succeeded unless its run completed successfully.

## Kernel Changes

- Follow Linux kernel style and keep C changes minimal.
- When changing kernel C code, run the narrowest relevant tests and `scripts/checkpatch.pl` where applicable.
- Avoid changing generated files or build outputs unless explicitly requested.
- Preserve existing local modifications; do not revert unrelated work.

## Communication and Verification

- Write repository guidance, source comments, and documentation.
- State clearly which checks were run and which were not.
- Do not commit or push changes unless explicitly requested.
