# docs 目录说明

本目录存放 BST C1200 平台在 ARM SystemReady IR ACS 评估中使用的补丁、说明文档和已知问题材料。

## 根目录文件

| 文件 | 类型 | 说明 |
|---|---|---|
| `0001-arm-systemready-Add-BST-eMMC-Support-to-the-Linux-Ke.patch` | ACS 集成补丁 | 外层 ACS 仓库补丁。它新增 10 个 Linux Kernel 子补丁，并修改 `linux-yocto_6.0.bb`，将这些子补丁按序注册到 Yocto 内核构建流程。 |
| `BST_eMMC_Support_SystemReady_IR_ACS_CN.md` | 中文说明文档 | 说明 BST C1200 eMMC 支持的目的、背景、10 个内核补丁的内容、应用顺序、Yocto 集成方式、开源来源和追溯信息。 |
| `ERRATA-001_ Ubuntu GRUB Serial Console Configuration on BST C1200 Platform.pdf` | 已知问题说明 | 描述 Ubuntu 默认 GRUB 启动项中的 `console=tty0` 会导致 C1200 平台串口 `ttyS0` 无法显示安装与启动信息，并提供移除该参数的临时解决方法。 |
| `acs_patch.jpg` | 审核证据截图 | ACS 集成 Commit `4359a4d8d374a2c05c79925e4a15ffc6ae5aae84` 及其在 ACS 基线历史中的位置截图。 |
| `.keep` | 目录占位文件 | 用于保留空目录，不包含实际内容。 |

## `patches/` 目录

该目录保存 ACS 集成补丁引用的全部 Linux Kernel 子补丁。应用顺序为 `0001` 到 `0010`，不能调整。

| 文件 | 分类 | 内容 |
|---|---|---|
| `0001-mmc-sdhci-allow-drivers-to-pre-allocate-bounce-buffe.patch` | MMC 核心 | 允许平台驱动在 SDHCI 核心分配 bounce buffer 前使用预分配缓冲区。 |
| `0002-dt-bindings-mmc-add-binding-for-BST-DWCMSHC-SDHCI-co.patch` | DT Binding | 新增 BST C1200 DWCMSHC SDHCI 控制器设备树 Binding。 |
| `0003-mmc-sdhci-add-Black-Sesame-Technologies-BST-C1200-co.patch` | MMC 驱动 | 新增 BST C1200 SDHCI Host Controller 驱动，接入 Linux SDHCI/MMC 框架并处理平台 DMA 约束。 |
| `0004-mmc-sdhci-of-bst-Fix-memory-leak-in-sdhci_bst_alloc_.patch` | 驱动修复 | 修复 BST SDHCI 驱动预留资源释放路径中的内存泄漏。 |
| `0005-mmc-sdhci-unmap-the-bounce-buffer-before-device-rele.patch` | MMC 核心 | 在释放设备前解除 bounce buffer 的 DMA 映射。 |
| `0006-arm64-dts-bst-enable-eMMC-controller-in-C1200.patch` | Device Tree | 在 C1200 板级设备树中启用 eMMC 控制器节点。 |
| `0007-arm64-defconfig-enable-BST-SDHCI-controller.patch` | 内核配置 | 在 ARM64 defconfig 中启用 BST SDHCI 控制器。 |
| `0008-arm64-defconfig-enable-BST-platform-support.patch` | 内核配置 | 在 ARM64 defconfig 中启用 BST 平台支持。 |
| `0009-arm64-Kconfig-add-ARCH_BST-for-Black-Sesame-Technolo.patch` | 平台框架 | 在 ARM64 Kconfig 中新增 `ARCH_BST` 平台配置项。 |
| `0010-arm64-dts-bst-add-support-for-Black-Sesame-Technolog.patch` | Device Tree | 新增 BST C1200 SoC 和 CDCU1.0 ADAS 4C2G 板级设备树支持。 |

## 阅读建议

1. 先阅读中文说明文档，了解补丁集的整体目标和验证边界。
2. 再查看 `patches/` 目录中的子补丁，理解每一层内核修改。
3. 需要核对 ACS 仓库集成结果时，查看外层 ACS 集成补丁和 `acs_patch.jpg`。
4. 在 Ubuntu 安装或启动过程中排查串口输出问题时，查看 ERRATA-001 PDF。
