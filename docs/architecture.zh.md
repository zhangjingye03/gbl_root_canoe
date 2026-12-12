# Android 启动架构与 Canoe 的信任边界

[文档首页](../README_zh.md) · [TEE、DICE 与 Attestation](security-attestation.zh.md) · [English overview](architecture.en.md)

> **范围**：以本仓库当前代码及 SuperTurtleDev 6.3.226 时代的文档为基线。下文是架构与安全分析，不是部署教程或对某一机型的兼容性承诺。高通私有固件细节未经过完整真机逆向验证。

## 1. 先区分四种安全机制

| 机制 | 负责回答的问题 | 主要组件 |
|---|---|---|
| Hardware Secure Boot | 早期固件是否由平台授权？ | Boot ROM、OTP/eFuse、早期固件 |
| EFI 镜像认证 | 外部 UEFI 程序是否被授权执行？ | 平台加载器及其信任策略 |
| Android Verified Boot (AVB) | Android 镜像是否符合签名、完整性及回滚策略？ | ABL/GBL、libavb、dm-verity |
| Attestation / DICE | 当前密钥及启动身份有哪些可供远端验证的证据？ | KeyMint、DICE、证书基础设施 |

认证、执行、度量和报告并不等价。签名合法的程序仍可能存在逻辑缺陷；真实的硬件签名也不能独立证明上游所有输入都准确。

## 2. 原生启动全景

```mermaid
flowchart TD
    subgraph H["硬件与早期固件"]
      R["OTP / eFuse<br/>硬件信任根"] -->|信任锚| P["Boot ROM / PBL"]
      P -->|认证早期固件| X["XBL / UEFI"]
      X -->|认证平台引导程序| A["OEM ABL"]
      X -->|可信固件初始化，示意| T["Secure World / TEE"]
    end
    subgraph V["Android Verified Boot"]
      A --> B{"平台引导路径"}
      B -->|传统| L["ABL 内置 Android Loader"]
      B -->|平台支持时| G["经平台认证的 GBL EFI"]
      L --> AV["AVB / libavb"]
      G --> AV
      K["可信 AVB 公钥"] -->|验证签名| AV
      AV --> M["vbmeta / chained vbmeta"]
      M -->|Hash descriptor| I["boot / init_boot / vendor_boot / dtbo"]
      M -->|Hashtree descriptor| S["system / vendor / product"]
    end
    I --> N["Linux kernel"]
    N --> F["first-stage init / fs_mgr"]
    S -->|受信哈希树| F
    F -->|建立 dm-verity| U["Android userspace"]
    AV -. 启动安全状态 .-> T
    U <-->|HAL / 安全通信| T
    classDef hw fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef avb fill:#e8f0fe,stroke:#1a73e8,color:#17365d
    classDef tee fill:#f3e8fd,stroke:#9334e6,color:#462277
    classDef app fill:#fce8f3,stroke:#b83280,color:#70234e
    class R,P,X,A,K hw
    class B,L,G,AV,M,I,S,N,F avb
    class T tee
    class U app
```

图中实线表示执行、验证或数据依赖，虚线表示安全状态传递。TEE 通常在 Android 内核启动之前已经建立；图不规定 XBL、可信监控器和 TZ 固件的精确初始化顺序。

### 2.1 PBL、XBL、ABL 与 GBL

- PBL（Primary Boot Loader）通常是芯片 ROM 中的第一阶段程序，使用硬件配置的信任锚认证后续固件。
- XBL（eXtensible Boot Loader）代表高通早期引导环境，涉及硬件初始化与后续固件认证。实际平台还可能存在多个独立固件阶段。
- ABL（Android Bootloader）承担槽位选择、Android 启动策略及与安全固件交互等职责。
- GBL（Generic Bootloader）是 Android 通用引导程序方案；平台用于加载 GBL 的逻辑并不是 GBL 本身。存在加载接口不代表设备一定部署了 GBL。
- EFI 应用是在 UEFI 服务环境中运行的程序，不是 Linux 用户态程序。

### 2.2 AVB 的信任委托

顶层 vbmeta 由受信的 AVB 私钥签名。引导程序必须将镜像携带的公钥与平台认可的信任锚关联，而不能仅凭镜像的自签名成立就接受它。

Hash descriptor 保护镜像内容摘要；Hashtree descriptor 保护哈希树根及相关参数；Chain partition descriptor 将部分验证职责委托给指定子公钥。大型系统分区可由内核 dm-verity 按需验证，不必在开机时逐块读取整个分区。回滚索引还要求当前版本满足平台保存的最低安全版本约束。

AVB 支持分区级密钥委托，但这不是任意混用签名的许可。每一条委托必须由已授权的上级签名建立。支持用户自设信任根的设备可以采用厂商支持的自定义 Verified Boot 方案；具体能力因设备而异。

## 3. Canoe 与原厂信任链的关系

```mermaid
flowchart TB
    H["硬件信任根与已认证早期固件"]
    H --> O["OEM Bootloader"]
    O --> Q{"外部代码是否经过<br/>完整平台认证？"}
    Q -->|正常安全模型| V["可信 Android 验证器"]
    Q -->|认证边界存在缺陷| C["非原厂预启动环境"]
    V --> S["原厂验证策略"]
    C --> D["下游策略的可信性不能沿用原厂保证"]
    S --> E["Android 与安全状态证据"]
    D --> F["Android 与安全状态证据<br/>须重新评估可信性"]
    classDef good fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef bad fill:#fce8e6,stroke:#d93025,color:#721c17
    classDef custom fill:#fff4e5,stroke:#e37400,color:#754100
    class H,O,V,S,E good
    class Q,D,F bad
    class C custom
```

Canoe 是非原厂预启动环境的一个实例。其安全影响在于外部代码认证边界失效；不能因此推断 OEM 私钥泄露、密码算法失效或 TEE 被直接控制。

### 3.1 ABL 程序与 abl 分区并不是一回事

仓库中的 BDS 是启动管理器，Android Loader 是另一个角色。Android 引导程序与平台早期固件的认证属于不同的职责；两个阶段的兼容性也应分别判断。不能仅根据文件名、文件头或同属 ABL 就断定两个组件需要相同版本或存在相同缺陷。不同组件必须与其运行环境、接口及安全策略相容。

### 3.2 锁定状态与可信性

| 维度 | 原厂锁定 | 原厂解锁 | 非原厂环境中的锁定状态呈现 |
|---|---|---|---|
| 原厂刷写权限 | 受锁定策略约束 | 由 OEM 解锁策略决定 | 取决于实际持久化锁状态 |
| 端到端信任 | 依赖完整正确的验证链 | 不等同于原厂锁定保证 | 不应视为恢复原厂信任 |
| 安全证明 | 依赖可信状态来源 | 如实反映平台状态 | 需要独立评估证据 |
| 恢复难度 | 取决于 OEM 恢复机制 | 通常更灵活 | 可能出现数据丢失或无法启动 |

社区所谓“真回锁”指实际原厂锁状态改变，“假回锁”指实际状态与下游呈现不一定一致。两者都不能仅凭名称判断 TEE、RKP 或远程完整性验证结果。

## 4. 分区、容器与 EFI 文件

| 名称 | 角色 |
|---|---|
| abl | 平台 Android Bootloader 固件所在分区 |
| efisp | 部分高通设备使用的外部 EFI 存储区域；并非所有 Android 设备都有 |
| android_esp | Android GBL 参考方案的 EFI 系统分区概念；不应与所有厂商 efisp 实现画等号 |
| persist | 厂商持久化数据，常见为校准参数等，实际内容因设备而异 |
| userdata | Android 用户数据，通常使用 FBE，并可能配合元数据加密 |
| vbmeta | AVB 签名元数据，与 EFI 配置不是同一种对象 |

persist 在许多平台是可写文件系统，但权限、SELinux 策略、完整性措施和出厂重置行为都应以机型为准。没有整分区 AVB 签名不意味着任何进程可以写入，也不代表每个文件都没有独立保护。

### 4.1 为什么使用 FAT 容器？

FAT 便于 EFI 环境与多个操作系统共享，能够把引导配置与其他厂商数据逻辑隔离，并简化块设备和文件系统管理。它不自带现代访问控制或日志保护，也不是密码学信任根。一个 FAT 文件或一个分区中的 FAT 区域都可以提供逻辑存储容器。

### 4.2 文件角色速查

| 文件 | 职责 |
|---|---|
| BDS.efi | UEFI 启动管理、预启动服务 |
| boot.efi | Android Loader；不同于 boot.img |
| boot_backup.efi | 备用 Loader；不是系统或用户数据备份 |
| secure_fastboot.efi | 将本地会话权限策略延伸到后续引导环境 |
| BLTools.efi | Bootloader 状态管理组件 |
| ArbTools.efi | Android 防回滚相关管理组件；不等同于硬件熔丝 |
| RebootTools.efi | 重启目标管理 |
| ENTRIES.CFG | 新版启动项配置；不是签名元数据 |
| BOOTENTRIES | 早期版本使用的配置名称 |

不是每个发行包都包含全部文件；独立工具并不都是正常开机的必要组件。

### 4.3 版本差异

旧 README 使用 BOOTENTRIES，新版 BDS 文档描述独立 FAT 配置容器及 ENTRIES.CFG。1vivy 7.x 则有不同的容器设计、槽位管理与 Profile 概念。不能把一个分支的模式、配置结构或更新行为当成另一个分支的规范。本文不提供迁移操作，兼容性需按版本与设备分别确认。

## 5. ELF、FV 和 PE/COFF

```mermaid
flowchart TD
    ELF["高通固件容器：ELF"]
    ELF --> HASH["平台认证信息：段哈希、签名、证书"]
    ELF --> FV["Firmware Volume / FFS"]
    FV --> PE["EFI 应用：PE/COFF"]
    PE --> TEXT["ARM64 指令、数据、重定位"]
    classDef a fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef b fill:#e8f0fe,stroke:#1a73e8,color:#17365d
    classDef c fill:#fff4e5,stroke:#e37400,color:#754100
    class ELF,HASH a
    class FV b
    class PE,TEXT c
```

| 格式 | 常见头部 | 用途 |
|---|---|---|
| ELF | 7F 45 4C 46 | 通用可执行或固件容器格式 |
| PE/COFF | 4D 5A (MZ)，另有 PE 签名 | Windows、UEFI 可执行文件 |
| Android boot image | ANDROID! | Android 启动镜像 |
| AVB vbmeta | AVB0 | AVB 签名元数据 |

MZ 是传统 DOS 头标识而非 CPU 架构；ARM64 EFI 也可以具有 MZ 头。ELF 格式没有统一强制的签名体系，高通固件可以附带平台特定认证结构。实际 FV 可能压缩，图并非精确镜像偏移表。

## 6. 谁签发谁，谁验证谁

| 签名者或授权来源 | 对象 | 验证者 |
|---|---|---|
| SoC/OEM 固件签名体系 | 早期固件、ABL | Boot ROM 或上游认证固件 |
| 平台 EFI 授权体系 | 外部 EFI 程序 | 平台 EFI 验证器 |
| OEM AVB 私钥 | 顶层 vbmeta | 可信 Android Loader |
| 受授权的子密钥 | chained vbmeta | libavb |
| 已认证 vbmeta 中的摘要 | boot 等镜像及系统哈希树 | libavb / dm-verity |
| Attestation CA 体系 | 证明密钥证书 | 远程验证者 |
| 硬件保护的证明密钥 | 应用密钥证明证书 | 远程验证者 |

签名私钥通常不在验证者一侧；验证者持有受信公钥、摘要或证书链信任锚。不同认证体系不可相互替代。

## 7. 参考资料与证据范围

- [AOSP Verified Boot](https://source.android.com/docs/security/features/verifiedboot)
- [AVB reference implementation](https://android.googlesource.com/platform/external/avb/)
- [AOSP Generic Bootloader](https://source.android.com/docs/core/architecture/bootloader/generic-bootloader)
- [UEFI specifications](https://uefi.org/specifications)
- [Microsoft PE format](https://learn.microsoft.com/en-us/windows/win32/debug/pe-format)
- 本仓库版本依据：BDS 配置存储设计、AndroidToolsPkg 构建描述、EFI Boot Mgr 文档及 6.3.226 时代的安全模型说明。

本文是架构导读，不是对专有固件内部实现的证明。设备具体支持情况、精确时序、持久化状态和远端证明结果仍需独立的授权测试与审计。
