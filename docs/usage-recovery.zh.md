# 使用、版本管理与官方固件恢复指南

[文档首页](../README_zh.md) · [启动架构](architecture.zh.md) · [TEE 与 Attestation](security-attestation.zh.md)

> [!WARNING]
> 本指南适用于本人拥有或获授权维护的设备。Canoe 属于非原厂预启动环境，其安全保证与原厂不同。本文提供设备检查、界面说明、版本维护、诊断及官方固件恢复流程，不提供利用 EFI 认证缺陷部署修改版引导器、保留漏洞固件、规避锁定或证明机制的具体操作步骤。

## 1. 先确定版本与使用场景

| 场景 | 应关注的内容 |
|---|---|
| 仅研究源码 | 架构文档、组件职责、版本记录，无需写入设备 |
| 已有 Canoe 环境 | 核对 BDS 与管理器版本，了解菜单与配置状态 |
| 正常系统更新 | 优先厂商支持的 OTA，确认设备状态及备份 |
| 恢复原厂 | 使用厂商针对准确机型提供的完整官方固件及工具 |
| 设备无法启动 | 优先保护数据、记录错误、使用官方恢复途径 |

历史版本采用 BOOTENTRIES，新版采用 ENTRIES.CFG 与 FAT 配置存储。安装包名称相似并不能说明内部布局、功能和行为兼容。1vivy 与 SuperTurtleDev 分支不可视为同一发行版。

## 2. 操作前检查

- [ ] 记录完整型号、区域版本、当前系统版本、安全补丁日期。
- [ ] 确认设备是本人所有，且能够使用厂商支持的恢复渠道。
- [ ] 记录原厂 Bootloader 锁定状态；不要把下游界面显示的状态当成实际状态。
- [ ] 将照片、文档、聊天记录、应用导出、双因素认证恢复码备份至独立存储，并验证可读。
- [ ] 确认当前账户凭据可用；设备恢复可能要求原账户验证。
- [ ] 下载适配精确型号、区域和安全版本的官方固件，核对厂商公布的签名或哈希（如有）。
- [ ] 使用稳定的数据线、充足电量及可靠 USB 连接，避免写入期间断电。
- [ ] 确认是否存在防回滚限制。旧镜像即使签名正确也可能被拒绝。

不要复制其他设备的 persist、TEE、密钥或校准数据；这些内容可能是设备专属的。

## 3. 主机工具与非破坏性检查

从 [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) 下载官方 adb / fastboot。Windows 用户应安装厂商提供的 USB 驱动（如需要），macOS/Linux 根据系统权限及厂商说明配置连接。

在已经正常启动、并且由设备所有者明确授权 USB 调试的 Android 上，可用以下只读命令记录信息：

```sh
adb version
adb devices
adb shell getprop ro.product.model
adb shell getprop ro.build.fingerprint
adb shell getprop ro.build.version.security_patch
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.boot.verifiedbootstate
adb shell getprop ro.boot.flash.locked
```

在已经处于厂商支持的原厂 Fastboot 模式时，可确认主机是否识别设备：

```sh
fastboot --version
fastboot devices
```

系统属性仅表示当前软件所报告的值；在非原厂引导环境中不能独立证明真实锁定状态。日志分享前应脱敏设备序列号、账户、网络标识等信息。

## 4. 已有环境的界面与组件

| 环境 | 主要职责 | 注意 |
|---|---|---|
| Android 管理器 | 展示引导配置、组件状态、本地安全设置 | 版本不匹配时可能无法正确解释配置 |
| BDS Boot Menu | 显示 EFI 启动项及预启动服务 | 不等同于原厂 Bootloader |
| Superfastboot | BDS 提供的维护接口 | 授权策略与原厂 Fastboot 独立 |
| 原厂 Fastboot | 厂商提供的 Bootloader 维护接口 | 受 OEM 锁定及签名策略约束 |
| Fastbootd | Recovery 用户空间的维护接口 | 支持范围由系统和厂商决定 |
| Recovery | 系统恢复、官方更新等 | 恢复出厂设置会丢失数据 |

配置界面的启动项、排序、证书状态及组件版本应分别记录。AUTH_CERTS 属于本地操作授权，BOOT_CERTS 属于本地 EFI 镜像认证，不能代替原厂 Verified Boot。发现安全配置异常时，不应以关闭保护作为通用修复措施。

## 5. 刷写方式的区别：以官方维护为范围

| 方式 | 适用范围 | 风险及边界 |
|---|---|---|
| 系统 OTA | 正常运行的受支持系统 | 优先官方更新；非原厂环境可能无法完成验证 |
| 官方 Recovery 更新 | 厂商支持的签名更新包 | 仅接受符合机型、版本及签名策略的包 |
| 原厂 Fastboot 恢复 | 厂商提供的工厂镜像及恢复流程 | 可能清除数据；部分设备不支持 |
| 厂商 PC 恢复工具 | 厂商指定的恢复场景 | 必须使用官方来源和兼容固件 |
| 授权售后维修 | 早期引导失败、设备无法正常枚举 | 不应使用来历不明的授权绕过工具 |

原厂支持的刷写路径不能从某个分区名称推导出来。不同厂商的镜像布局、动态分区、锁定规则和恢复程序不同，不存在适用于全部高通手机的通用刷写命令清单。

### 官方恢复流程

```mermaid
flowchart TD
    A["确认机型、区域、系统版本"] --> B["备份并验证数据"]
    B --> C["获取匹配的官方完整固件"]
    C --> D{"厂商支持的恢复入口可用？"}
    D -->|是| E["按照 OEM 官方文档使用恢复工具"]
    D -->|否| F["联系授权售后"]
    E --> G{"原厂系统可正常启动？"}
    G -->|否| F
    G -->|是| H["检查更新、数据与安全功能"]
    H --> I["按 OEM 指引评估是否恢复锁定"]
    classDef ok fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef risk fill:#fff4e5,stroke:#e37400,color:#754100
    class A,B,C,E,H,I ok
    class D,F,G risk
```

1. 先确认厂商支持的恢复方案和数据清除条件，不确定时联系厂商。
2. 按官方文档进入恢复入口，使用对应官方工具及完整签名固件；不要自行拼接来自不同版本的底层固件。
3. 等待官方工具报告成功，避免中途拔线、强制重启。
4. 验证设备是否能正常启动及完成官方更新，检查电话、网络、摄像头、传感器和安全服务。
5. 只有在确认整条启动链均恢复至厂商认可的状态且厂商允许时，才考虑按官方流程重新锁定。不要在残留非原厂引导组件或不完整固件时尝试回锁。

出厂重置只处理用户数据，不能代替恢复受信任的底层固件，也不能保证清除非原厂预启动组件。

## 6. OTA 与版本维护

A/B OTA 通常更新非当前槽位，启动成功后由系统标记该槽位可用。Virtual A/B 还涉及快照与合并过程。不要假定所有分区都有 A/B 副本，也不要假定存在可用的备用槽位。

更新前确认有备份、完整官方恢复包及厂商支持的恢复方式。更新过程中不要并行修改关键固件。若非原厂环境与更新不兼容，优先恢复受支持的原厂状态，再使用官方 OTA，而不是保留存在认证缺陷的固件。

## 7. 数据与回锁风险

| 情况 | 应如何理解 |
|---|---|
| 原厂锁定或解锁 | 可能触发用户数据清除，厂商规则优先 |
| 启动身份变化后无法访问数据 | 可能是加密密钥绑定条件不兼容 |
| 能生成硬件密钥但证明异常 | TEE 服务可用不代表启动状态可信 |
| 系统恢复后仍有安全告警 | 需要核实实际固件与完整信任链 |

如果旧数据仍然重要，不要立即格式化。格式化会销毁数据及相关密钥材料，不能修复启动认证问题。优先咨询厂商支持，并评估能够安全恢复数据的途径。

## 8. 故障排查

| 现象 | 检查方向 | 建议 |
|---|---|---|
| adb 无设备 | USB 数据线、驱动、调试授权、当前环境 | 先解决连接，避免刷写 |
| Fastboot 无设备 | 当前是否为原厂支持的维护模式、驱动 | 查 OEM 说明 |
| 组件版本不一致 | 管理器、BDS 与发行版记录 | 不混用其他分支；先评估恢复方案 |
| 更新后卡启动画面 | 固件兼容性、官方恢复状态 | 使用匹配官方固件或售后 |
| userdata 无法解密 | 启动身份、版本、密钥绑定 | 保留数据，不反复格式化 |
| 仅能进入紧急维修模式 | 早期固件启动失败等 | 联系授权服务 |
| KeyMint / RKP 异常 | 服务可用性、证书与启动证据 | 不替换证明材料或关闭验证来掩盖问题 |

## 9. 反馈问题模板

提供完整机型及区域、系统版本、项目分支及版本、操作系统、连接环境、故障出现前的事件、脱敏错误日志、是否具备官方恢复包，以及数据是否必须保留。不要附上私钥、密钥容器、账户令牌或未脱敏的设备唯一标识。

## 10. 官方参考

- [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)
- [AOSP Bootloader locking and unlocking](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking)
- [AOSP A/B OTA](https://source.android.com/docs/core/ota/ab)
- [AOSP Verified Boot flow](https://source.android.com/docs/security/features/verifiedboot/boot-flow)
- [AOSP File-based encryption](https://source.android.com/docs/security/features/encryption/file-based)

本指南未针对任何具体型号执行刷写测试；设备特定操作以厂商官方支持文档为准。
