# ARM SystemReady IR ACS 平台专用内核补丁说明

## BST eMMC 存储介质支持

  项目                 说明
  -------------------- --------------------------------------------------------------
  平台                 BST C1200 CDCU1.0 ADAS 4C2G
  ACS                  ARM SystemReady IR ACS
  Kernel Recipe        `linux-yocto_6.0.bb`
  Linux Kernel Patch   `patches/0001` 至 `patches/0010`，共 10 个按序应用的补丁
  ACS 集成 Commit      `4359a4d8d374a2c05c79925e4a15ffc6ae5aae84`
  Patch 作者           Gordon Ge，`gordon.ge@bst.ai`
  Patch 日期           2026 年 12 月 22 日
  文档状态             提交 Lab 审核

## 1. 目的

本文档用于说明在 ARM SystemReady IR ACS 的 Yocto 构建中集成的平台专用
Linux Kernel 补丁集合。

本次修改为 BST C1200 平台提供板载 eMMC 存储介质支持，使 ACS 环境使用的
Linux Kernel 能够匹配 BST SDHCI Host Controller、初始化 eMMC 控制器，并
通过 Linux MMC 子系统访问 eMMC 设备。

该修改针对平台兼容性需求：ACS Kernel 需要包含 BST C1200 平台配置、设备
树描述、BST SDHCI 控制器驱动以及 DMA bounce buffer 相关支持。

## 2. 背景说明

BST C1200 平台通过 SDHCI 兼容控制器提供板载 eMMC 存储。该控制器存在平台
专用 DMA 约束，需要使用预留内存作为 bounce buffer；同时，ACS 使用的
Linux Kernel 还需要识别 BST 平台、启用对应构建选项并加载平台设备树。

因此，本次集成不是单一驱动文件变更，而是按以下顺序组织的内核补丁集合：
先扩展 SDHCI 核心，再引入 BST 控制器 Binding 与驱动，随后修复驱动资源处
理问题，最后完成设备树、Kconfig 和 defconfig 集成。

## 3. Patch 信息及集成方式

### 3.1 ACS 仓库修改

-   Commit ID：`4359a4d8d374a2c05c79925e4a15ffc6ae5aae84`
-   Commit Subject：`arm-systemready: Add BST eMMC Support to the Linux Kernel`
-   修改文件：11 个文件变更，新增 1233 行，删除 1 行
-   新增目录：
    `IR/Yocto/meta-woden/recipes-kernel/linux/files/patches`
-   修改文件：
    `IR/Yocto/meta-woden/recipes-kernel/linux/linux-yocto_6.0.bb`

### 3.2 Patch 清单及应用顺序

ACS 集成补丁中的内核修改均来自本仓库 `patches/` 目录。Yocto 构建时必须
保持下列顺序，以保证依赖关系和补丁上下文正确。

| 序号 | 补丁文件 | 分类 | 作用 |
|---:|---|---|---|
| 1 | `0001-mmc-sdhci-allow-drivers-to-pre-allocate-bounce-buffe.patch` | MMC 核心 | 允许平台驱动预分配 SDHCI bounce buffer |
| 2 | `0002-dt-bindings-mmc-add-binding-for-BST-DWCMSHC-SDHCI-co.patch` | DT Binding | 新增 BST C1200 DWCMSHC SDHCI 控制器 Binding |
| 3 | `0003-mmc-sdhci-add-Black-Sesame-Technologies-BST-C1200-co.patch` | MMC 驱动 | 新增 BST C1200 SDHCI Host Controller 驱动 |
| 4 | `0004-mmc-sdhci-of-bst-Fix-memory-leak-in-sdhci_bst_alloc_.patch` | 驱动修复 | 修复 BST SDHCI 驱动中的内存泄漏 |
| 5 | `0005-mmc-sdhci-unmap-the-bounce-buffer-before-device-rele.patch` | MMC 核心 | 在设备释放前解除 bounce buffer DMA 映射 |
| 6 | `0006-arm64-dts-bst-enable-eMMC-controller-in-C1200.patch` | Device Tree | 启用 C1200 平台 eMMC 控制器节点 |
| 7 | `0007-arm64-defconfig-enable-BST-SDHCI-controller.patch` | 内核配置 | 在 ARM64 defconfig 中启用 BST SDHCI 控制器 |
| 8 | `0008-arm64-defconfig-enable-BST-platform-support.patch` | 内核配置 | 在 ARM64 defconfig 中启用 BST 平台支持 |
| 9 | `0009-arm64-Kconfig-add-ARCH_BST-for-Black-Sesame-Technolo.patch` | 平台框架 | 新增 `ARCH_BST` 平台配置项 |
| 10 | `0010-arm64-dts-bst-add-support-for-Black-Sesame-Technolog.patch` | Device Tree | 新增 BST C1200 平台及板级设备树支持 |

上述修改可归纳为五部分：

1.  **SDHCI DMA Bounce Buffer 扩展**
    -   允许驱动在 SDHCI 核心分配 bounce buffer 前提供预分配缓冲区。
    -   为 C1200 平台使用预留内存满足控制器 DMA 地址限制提供框架支持。
    -   修正 bounce buffer 在设备释放阶段的 DMA 映射解除顺序。
2.  **BST SDHCI Controller 驱动**
    -   新增 `drivers/mmc/host/sdhci-of-bst.c`。
    -   通过设备树匹配 BST C1200 控制器并接入 Linux SDHCI/MMC 框架。
    -   按设备树 `memory-region` 描述使用预留 bounce buffer。
    -   修复预留缓冲区相关内存释放路径中的内存泄漏。
3.  **设备树 Binding 与平台描述**
    -   新增 BST C1200 DWCMSHC SDHCI 控制器 Binding。
    -   新增 BST C1200 SoC 和 CDCU1.0 ADAS 4C2G 板级设备树支持。
    -   在板级设备树中启用 eMMC 控制器。
4.  **ARM64 平台及构建配置**
    -   在 ARM64 Kconfig 中增加 `ARCH_BST`。
    -   在 ARM64 defconfig 中启用 BST 平台和 BST SDHCI 控制器。
5.  **Yocto Recipe 集成**
    -   将 10 个内核补丁按序复制到 ACS Yocto layer 的 `files/patches`
        目录。
    -   在 `linux-yocto_6.0.bb` 的 `SRC_URI` 中按相同顺序引用全部补丁。

### 3.3 Yocto 集成方式

`linux-yocto_6.0.bb` 的 `SRC_URI` 中增加以下补丁引用：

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

实际 BitBake 语法中的行尾续行符和原 `SRC_URI` 分隔符必须保持完整。上述
引用将补丁纳入 ACS Yocto 构建过程中的内核补丁应用流程。

### 3.4 开源主线来源及平台适配说明

BST SDHCI 相关能力基于开源 Linux 主线中的补丁内容移植和整理。补丁集合
同时包含 BST C1200 平台描述、平台 Kconfig、defconfig 以及 Yocto Recipe 集
成适配。

适配工作包括：将 BST 专用驱动、设备树 Binding、设备树、构建配置纳入 ACS
使用的 Linux Kernel 6.0 源码树，并将全部内核补丁注册到 `linux-yocto_6.0.bb`。
因此，本次提交属于基于开源 Linux 主线代码进行移植和平台适配后的集成，并
非从零开始重新开发 eMMC 控制器驱动。

本仓库 `patches/` 中的补丁保留 Git format-patch 元数据。Lab 如需追溯上游
实现，可结合补丁头中的作者、署名和 commit 信息核对；本文档不推断未在补丁
元数据中直接给出的上游版本、分支或合并信息。

## 4. 修改范围及预期效果

本次修改范围限定为：使 ACS 环境使用的 Linux Kernel 具备 BST C1200 板载
eMMC 存储支持能力。

在使用对应 BST 设备树描述及内核配置的情况下，预期 Linux Kernel 能够匹配
BST SDHCI 驱动、初始化 eMMC Host Controller，并通过 Linux MMC/块设备子
系统提供 eMMC 存储设备访问能力。

本次修改增加了平台专用内核支持，并将补丁集合集成到 ACS Kernel Recipe 中。
补丁本身不代表 eMMC 初始化或读写功能已经通过验证；相关功能验证结果应通
过独立测试日志或证据材料提供。

## 5. 不涉及的修改

本次 Patch 不以以下事项为目的：

-   新增、删除或修改 ACS 测试用例。
-   修改 ACS 测试执行流程或测试通过/失败判定标准。
-   修改 ARM SystemReady IR 的测试目的或认证覆盖范围。
-   要求 ACS 环境必须从 eMMC 启动。

本次修改的目标是为 ACS Linux 环境提供 eMMC 设备支持，而不是改变 ACS 测试
方法。

## 6. Patch 追溯信息

-   ACS 集成 Commit ID：`4359a4d8d374a2c05c79925e4a15ffc6ae5aae84`
-   ACS Patch Subject：`arm-systemready: Add BST eMMC Support to the Linux Kernel`
-   内核子补丁数量：10 个
-   子补丁来源目录：本仓库 `patches/`
-   ACS 集成目录：
    `IR/Yocto/meta-woden/recipes-kernel/linux/files/patches`
-   Yocto Recipe：
    `IR/Yocto/meta-woden/recipes-kernel/linux/linux-yocto_6.0.bb`
