# GBL Root Canoe

[English](README.md)

基于 EDK2 的 Android 预启动环境研究项目。本 Fork 的文档重点是理解 Android 启动架构、UEFI、Verified Boot 以及硬件密钥证明的信任边界。

> [!WARNING]
> 非原厂引导环境不能被视为原厂端到端 Verified Boot 的等价替代。固件不兼容、安全状态改变和密钥绑定失败可能导致数据丢失或设备无法启动。本文档不构成机型兼容性保证。

## 文档导航

| 文档 | 内容 |
| --- | --- |
| [启动架构与信任边界](docs/architecture.zh.md) | PBL、XBL、ABL、GBL、AVB、原生与非原厂启动对比、签名关系、分区与 EFI 文件、ELF/PE 格式 |
| [TEE、KeyMint、DICE 与 Attestation](docs/security-attestation.zh.md) | 安全世界、RootOfTrust、FBE、版本绑定、App 请求与证书链、RKP、局部安全机制 |
| [English architecture overview](docs/architecture.en.md) | 英文架构概述 |
| [使用、版本管理与官方固件恢复](docs/usage-recovery.zh.md) | 操作前检查、ADB 只读诊断、维护界面、官方刷写与恢复、OTA、故障排查 |

技术文档使用 GitHub 原生 Mermaid 流程图，区分代码执行、签名验证及安全状态数据流。

## 仓库结构

| 路径 | 角色 |
| --- | --- |
| `submodules/uefi/` | UEFI 引导管理器及独立 EFI 组件 |
| `submodules/patcher/` | 二进制处理组件 |
| `submodules/ablfvextractor/` | 固件容器解析组件 |
| `targets/` | 各平台工具包及 Android 管理器的工程目录 |
| `docs/` | 本 Fork 的架构与安全研究文档 |

## 阅读前须知

旧版说明使用 BOOTENTRIES；较新的 BDS 与 Android 管理器文档采用 FAT 配置容器及 ENTRIES.CFG。不要将不同版本、不同分支的功能描述混为一谈。本次文档以当前仓库及 6.3.226 时代的设计说明为依据，不宣称所有机型或发布包具有相同特性。

既有历史 README 可在 Git 提交历史中查阅；本次只整理文档入口与技术说明，不改变引导程序、脚本、构建配置或发布产物。

## 参考

[AOSP Verified Boot](https://source.android.com/docs/security/features/verifiedboot) · [GBL](https://source.android.com/docs/core/architecture/bootloader/generic-bootloader) · [Key Attestation](https://source.android.com/docs/security/features/keystore/attestation) · [Open Profile for DICE](https://android.googlesource.com/platform/external/open-dice/+/HEAD/docs/specification.md)
