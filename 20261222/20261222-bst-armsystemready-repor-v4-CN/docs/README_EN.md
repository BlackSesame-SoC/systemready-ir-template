# docs Directory Guide

This directory contains patches, declarations, and known-issue material used for BST C1200 platform evaluation with ARM SystemReady IR ACS.

## Root Directory Files

| File | Type | Description |
|---|---|---|
| `0001-arm-systemready-Add-BST-eMMC-Support-to-the-Linux-Ke.patch` | ACS integration patch | Outer ACS repository patch. It adds 10 Linux kernel sub-patches and updates `linux-yocto_6.0.bb` to register those sub-patches, in order, with the Yocto kernel build flow. |
| `BST_eMMC_Support_SystemReady_IR_ACS_EN.md` | English declaration | Describes the purpose and background of BST C1200 eMMC support, the contents and application order of the 10 kernel patches, Yocto integration, open-source origin, and traceability information. |
| `ERRATA-001_ Ubuntu GRUB Serial Console Configuration on BST C1200 Platform.pdf` | Known issue | Describes how `console=tty0` in the default Ubuntu GRUB boot entry prevents the C1200 serial console, `ttyS0`, from displaying installation and boot messages, and provides a workaround to remove that parameter. |
| `acs_patch.jpg` | Review evidence screenshot | Screenshot of ACS integration commit `4359a4d8d374a2c05c79925e4a15ffc6ae5aae84` and its position in the ACS baseline history. |
| `.keep` | Directory placeholder | Keeps the directory present; contains no actual content. |

## `patches/` Directory

This directory contains all Linux kernel sub-patches referenced by the ACS integration patch. Apply them from `0001` through `0010`; do not change the order.

| File | Category | Content |
|---|---|---|
| `0001-mmc-sdhci-allow-drivers-to-pre-allocate-bounce-buffe.patch` | MMC core | Allows platform drivers to use a pre-allocated bounce buffer before the SDHCI core allocates one. |
| `0002-dt-bindings-mmc-add-binding-for-BST-DWCMSHC-SDHCI-co.patch` | DT binding | Adds the BST C1200 DWCMSHC SDHCI controller device-tree binding. |
| `0003-mmc-sdhci-add-Black-Sesame-Technologies-BST-C1200-co.patch` | MMC driver | Adds the BST C1200 SDHCI host-controller driver, integrates it with the Linux SDHCI/MMC framework, and handles the platform DMA constraint. |
| `0004-mmc-sdhci-of-bst-Fix-memory-leak-in-sdhci_bst_alloc_.patch` | Driver fix | Fixes a memory leak in the BST SDHCI driver's reserved-resource release path. |
| `0005-mmc-sdhci-unmap-the-bounce-buffer-before-device-rele.patch` | MMC core | Unmaps the bounce buffer before releasing the device. |
| `0006-arm64-dts-bst-enable-eMMC-controller-in-C1200.patch` | Device tree | Enables the eMMC controller node in the C1200 board device tree. |
| `0007-arm64-defconfig-enable-BST-SDHCI-controller.patch` | Kernel config | Enables the BST SDHCI controller in ARM64 defconfig. |
| `0008-arm64-defconfig-enable-BST-platform-support.patch` | Kernel config | Enables BST platform support in ARM64 defconfig. |
| `0009-arm64-Kconfig-add-ARCH_BST-for-Black-Sesame-Technolo.patch` | Platform framework | Adds the `ARCH_BST` platform option to ARM64 Kconfig. |
| `0010-arm64-dts-bst-add-support-for-Black-Sesame-Technolog.patch` | Device tree | Adds BST C1200 SoC and CDCU1.0 ADAS 4C2G board device-tree support. |

## Suggested Reading Order

1. Read the English declaration first to understand the patch set's objective and validation boundary.
2. Review the sub-patches in `patches/` to understand each layer of kernel modification.
3. Check the outer ACS integration patch and `acs_patch.jpg` when reviewing the ACS repository integration result.
4. Read ERRATA-001 when troubleshooting missing serial output during Ubuntu installation or boot.
