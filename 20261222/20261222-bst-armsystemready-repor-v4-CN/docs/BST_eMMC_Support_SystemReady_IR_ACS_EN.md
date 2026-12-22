# Platform-Specific Kernel Patch Declaration

## BST eMMC Storage Support for ARM SystemReady IR ACS

  Item                     Details
  ------------------------ --------------------------------------------------------------
  Platform                 BST C1200 CDCU1.0 ADAS 4C2G
  ACS                      ARM SystemReady IR ACS
  Kernel recipe            `linux-yocto_6.0.bb`
  Kernel patches           `patches/0001` through `patches/0010`, 10 patches in order
  ACS integration commit   `4359a4d8d374a2c05c79925e4a15ffc6ae5aae84`
  Patch author             Gordon Ge, `gordon.ge@bst.ai`
  Patch date               22 December 2026
  Document status          Submitted for laboratory review

## 1. Purpose

This document declares the platform-specific Linux kernel patch set
integrated into the ARM SystemReady IR ACS Yocto build.

The change provides BST C1200 platform support for the onboard eMMC
storage device. It allows the Linux kernel used by the ACS environment
to bind the BST SDHCI host controller, initialize the eMMC controller,
and access the eMMC device through the Linux MMC subsystem.

The change addresses a platform compatibility requirement: the ACS
kernel needs the BST C1200 platform configuration, device-tree
description, BST SDHCI controller driver, and DMA bounce-buffer support.

## 2. Background

The BST C1200 platform provides onboard eMMC storage through its
SDHCI-compatible controller. The controller has a platform-specific DMA
constraint and requires reserved memory for its bounce buffer. The ACS
kernel also needs to identify the BST platform, enable the corresponding
build options, and load the platform device tree.

Therefore, this integration is not a single driver-file change. It is a
patch set organized in the following order: extend the SDHCI core, add
the BST controller binding and driver, fix driver resource handling, and
complete device-tree, Kconfig, and defconfig integration.

## 3. Patch Identification and Integration

### 3.1 ACS repository change

-   Commit: `4359a4d8d374a2c05c79925e4a15ffc6ae5aae84`
-   Subject: `arm-systemready: Add BST eMMC Support to the Linux Kernel`
-   Change summary: 11 files changed, 1233 insertions(+), 1 deletion(-)
-   Added directory:
    `IR/Yocto/meta-woden/recipes-kernel/linux/files/patches`
-   Updated file:
    `IR/Yocto/meta-woden/recipes-kernel/linux/linux-yocto_6.0.bb`

### 3.2 Patch list and application order

The kernel changes in the ACS integration patch come from the
`patches/` directory in this repository. The following order must be
preserved during the Yocto build to satisfy patch dependencies and
context.

| No. | Patch file | Category | Purpose |
|---:|---|---|---|
| 1 | `0001-mmc-sdhci-allow-drivers-to-pre-allocate-bounce-buffe.patch` | MMC core | Allow platform drivers to pre-allocate the SDHCI bounce buffer |
| 2 | `0002-dt-bindings-mmc-add-binding-for-BST-DWCMSHC-SDHCI-co.patch` | DT binding | Add the BST C1200 DWCMSHC SDHCI controller binding |
| 3 | `0003-mmc-sdhci-add-Black-Sesame-Technologies-BST-C1200-co.patch` | MMC driver | Add the BST C1200 SDHCI host-controller driver |
| 4 | `0004-mmc-sdhci-of-bst-Fix-memory-leak-in-sdhci_bst_alloc_.patch` | Driver fix | Fix a memory leak in the BST SDHCI driver |
| 5 | `0005-mmc-sdhci-unmap-the-bounce-buffer-before-device-rele.patch` | MMC core | Unmap the bounce buffer before releasing the device |
| 6 | `0006-arm64-dts-bst-enable-eMMC-controller-in-C1200.patch` | Device tree | Enable the C1200 eMMC controller node |
| 7 | `0007-arm64-defconfig-enable-BST-SDHCI-controller.patch` | Kernel config | Enable the BST SDHCI controller in ARM64 defconfig |
| 8 | `0008-arm64-defconfig-enable-BST-platform-support.patch` | Kernel config | Enable BST platform support in ARM64 defconfig |
| 9 | `0009-arm64-Kconfig-add-ARCH_BST-for-Black-Sesame-Technolo.patch` | Platform framework | Add the `ARCH_BST` platform option |
| 10 | `0010-arm64-dts-bst-add-support-for-Black-Sesame-Technolog.patch` | Device tree | Add BST C1200 platform and board device-tree support |

The changes fall into five areas:

1.  **SDHCI DMA bounce-buffer extensions**
    -   Allow a driver to supply a pre-allocated bounce buffer before
        the SDHCI core allocates one.
    -   Provide framework support for the C1200 platform to use reserved
        memory for its controller DMA constraint.
    -   Correct the DMA unmapping order when releasing the bounce
        buffer.
2.  **BST SDHCI controller driver**
    -   Add `drivers/mmc/host/sdhci-of-bst.c`.
    -   Match the BST C1200 controller from the device tree and integrate
        it with the Linux SDHCI/MMC framework.
    -   Use the reserved bounce buffer described by the device tree
        `memory-region` property.
    -   Fix the memory leak in the release path for the reserved buffer.
3.  **Device-tree bindings and platform description**
    -   Add the BST C1200 DWCMSHC SDHCI controller binding.
    -   Add BST C1200 SoC and CDCU1.0 ADAS 4C2G board device-tree
        support.
    -   Enable the eMMC controller in the board device tree.
4.  **ARM64 platform and build configuration**
    -   Add `ARCH_BST` to the ARM64 Kconfig.
    -   Enable BST platform and BST SDHCI controller support in ARM64
        defconfig.
5.  **Yocto recipe integration**
    -   Copy the 10 kernel patches, in order, to the ACS Yocto layer's
        `files/patches` directory.
    -   Reference all patches in the same order from `SRC_URI` in
        `linux-yocto_6.0.bb`.

### 3.3 Yocto integration

The following patch references are added to `SRC_URI` in
`linux-yocto_6.0.bb`:

``` bitbake
file://patches/0001-mmc-sdhci-allow-drivers-to-pre-allocate-bounce-buffe.patch;patch=1 \
file://patches/0002-dt-bindings-mmc-add-binding-for-BST-DWCMSHC-SDHCI-co.patch;patch=1 \
file://patches/0003-mmc-sdhci-add-Black-Sesame-Technologies-BST-C1200-co.patch;patch=1 \
file://patches/0004-mmc-sdhci-of-bst-Fix-memory-leak-in-sdhci_bst_alloc_.patch;patch=1 \
file://patches/0005-mmc-sdhci-unmap-the-bounce-buffer-before-device-rele.patch;patch=1 \
file://patches/0006-arm64-dts-bst-enable-eMMC-controller-in-C1200.patch;patch=1 \
file://patches/0007-arm64-defconfig-enable-BST-SDHCI-controller.patch;patch=1 \
file://patches/0008-arm64-defconfig-enable-BST-platform-support.patch;patch=1 \
file://patches/0009-arm64-Kconfig-add-ARCH_BST-for-Black-Sesame-Technolo.patch;patch=1 \
file://patches/0010-arm64-dts-bst-add-support-for-Black-Sesame-Technolog.patch;patch=1
```

The line continuations and `SRC_URI` separators in the actual BitBake
syntax must remain intact. These references add the patches to the
kernel patch application flow in the ACS Yocto build.

### 3.4 Open-source origin and platform adaptation

The BST SDHCI capability is based on migrated and organized patches from
open-source Linux mainline. The patch set also contains BST C1200
platform description, platform Kconfig, defconfig, and Yocto recipe
adaptation.

The adaptation includes adding the BST-specific driver, device-tree
binding, device trees, and build configuration to the Linux Kernel 6.0
source tree used by ACS, and registering all kernel patches in
`linux-yocto_6.0.bb`. Therefore, this submission is an integration based
on migrated open-source Linux mainline code and platform adaptation, not
a newly developed eMMC controller driver.

The patches in this repository's `patches/` directory retain Git
format-patch metadata. For upstream traceability, the laboratory can
review the author, sign-off, and commit information in each patch header.
This document does not infer upstream versions, branches, or merge
information that is not directly present in the patch metadata.

## 4. Scope and Expected Effect

The intended scope is limited to enabling BST C1200 onboard eMMC storage
support in the Linux kernel used by the ACS environment.

The expected effect is that, when the relevant BST device-tree
description and kernel configuration are used, the kernel can bind the
BST SDHCI driver, initialize the eMMC host controller, and expose the
eMMC storage through the Linux MMC/block-device subsystem.

The change adds platform-specific kernel support and integrates the
patch set into the ACS kernel recipe. It does not, by itself, constitute
evidence that eMMC initialization or read/write operation has passed
validation; those results should be provided separately as test
evidence.

## 5. Out of Scope

This patch set is not intended to:

-   Add, remove, or modify ACS test cases.
-   Change ACS test execution procedures or test pass/fail criteria.
-   Change the purpose or certification coverage of ARM SystemReady IR.
-   Introduce a requirement that the ACS environment must boot from
    eMMC.

The purpose is eMMC device support in the ACS Linux environment, not a
change to the ACS test methodology.

## 6. Patch Reference

-   ACS integration commit: `4359a4d8d374a2c05c79925e4a15ffc6ae5aae84`
-   ACS patch subject:
    `arm-systemready: Add BST eMMC Support to the Linux Kernel`
-   Kernel sub-patch count: 10
-   Local sub-patch directory: `patches/` in this repository
-   ACS integration directory:
    `IR/Yocto/meta-woden/recipes-kernel/linux/files/patches`
-   Yocto recipe:
    `IR/Yocto/meta-woden/recipes-kernel/linux/linux-yocto_6.0.bb`
