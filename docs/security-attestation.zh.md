# TEE、KeyMint、DICE、RKP 与硬件密钥证明

[文档首页](../README_zh.md) · [启动架构](architecture.zh.md)

## 1. 安全世界不是 Android 的下一层应用

TEE 是与普通世界隔离的可信执行环境。高通平台通常通过早期可信固件建立安全世界，并提供 KeyMint/Keymaster、Gatekeeper 等可信应用。StrongBox（若支持）则是具有独立安全硬件的 KeyMint 实现，不应画成 TEE 内的普通进程。

```mermaid
flowchart TD
    subgraph PRE["启动阶段"]
      H["已认证的早期固件"]
      B["Android Loader / AVB"]
      H --> B
    end
    subgraph NW["Normal World"]
      K["Linux / Android"]
      A["App"]
      S["AndroidKeyStore / keystore2"]
      HAL["KeyMint HAL / vendor service"]
      A --> S --> HAL
    end
    subgraph SW["Secure World"]
      T["TEE 固件及可信应用"]
      M["KeyMint TA"]
      G["Gatekeeper / 其他 TA"]
      T --> M
      T --> G
    end
    H -->|早期认证与初始化| T
    B --> K
    B -. 平台安全状态 .-> M
    HAL <-->|安全通信| M
    K --> A
    HAL <-->|可选独立安全硬件| SB["StrongBox"]
    classDef hw fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef normal fill:#e8f0fe,stroke:#1a73e8,color:#17365d
    classDef secure fill:#f3e8fd,stroke:#9334e6,color:#462277
    class H hw
    class B,K,A,S,HAL normal
    class T,M,G,SB secure
```

安全世界仍可正常提供加密服务，而整个设备的启动可信性已经降低。这两种结论可以同时成立。具体平台的安全状态来源、接口和可信应用分工需要单独审计。

## 2. RootOfTrust 与版本绑定

Android Key Attestation 的 RootOfTrust 结构描述启动状态，而不是一个完整的实时内存测量。

| 字段 | 含义 |
|---|---|
| verifiedBootKey | 验证启动所使用的信任根公钥摘要，具体编码依规范和状态 |
| deviceLocked | 启动锁定状态 |
| verifiedBootState | Verified、SelfSigned、Unverified、Failed 等状态 |
| verifiedBootHash | 启动验证数据摘要；AVB 参考实现为 vbmeta digest |

OS 版本、OS 安全补丁级别、boot/vendor 补丁级别等是其他授权列表字段，不是 RootOfTrust 内部成员。Attestation challenge 也位于证明记录的独立字段中。

Android 的 KeyMint 密钥可绑定到启动信任根与版本。正常版本升级与安全版本降级不是对称操作；不兼容的状态可能使既有密钥无法使用。

## 3. 为什么改变启动环境可能影响 userdata？

```mermaid
flowchart TD
    A["磁盘上的加密密钥材料"]
    B["当前可信启动环境与版本"]
    A --> C["KeyMint / 安全密钥服务"]
    B --> C
    C --> D{"绑定条件兼容？"}
    D -->|是| E["vold / FBE 可使用相关密钥"]
    D -->|否| F["密钥使用失败<br/>部分数据可能不可访问"]
    classDef good fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef bad fill:#fce8e6,stroke:#d93025,color:#721c17
    classDef secure fill:#f3e8fd,stroke:#9334e6,color:#462277
    class C,D secure
    class E good
    class F bad
```

FBE 使用文件加密密钥及多级保护机制，并不意味着所有文件内容均由 TEE 直接加解密。TEE/KeyMint、vold、锁屏凭据和存储加密机制可能共同参与。具体 DE/CE 密钥设计和硬件包装密钥依设备与版本而异。

不能将数据无法访问直接判定为 TEE 损坏，也不能从某个通用字段推断原有数据一定能恢复。格式化 userdata 会丢弃原有数据及相应密钥材料，不是修复认证缺陷的方法。任何可能改变安全状态的维护应先确认备份与官方恢复能力。

## 4. App 请求 Key Attestation 的完整数据流

```mermaid
sequenceDiagram
    participant R as 业务服务器
    participant A as Android App
    participant K as Keystore2
    participant H as KeyMint HAL
    participant T as TEE / StrongBox KeyMint
    R->>A: 随机 challenge
    A->>K: 生成密钥并请求证明
    K->>H: 传递授权参数
    H->>T: 安全密钥请求
    Note over T: 生成应用密钥，使用受保护的证明密钥签发证书
    T-->>H: 公钥证书链及受保护密钥引用
    H-->>K: 返回结果
    K-->>A: X.509 证书链
    A->>R: 提交证书链与业务协议证据
    Note over R: 验证可信根、签名、challenge、吊销状态及策略
```

普通 App 可使用 AndroidKeyStore 的公开密钥生成和证明 API；证明记录通过 X.509 扩展提供。Android 系统属性则是普通世界的软件观察值，并不能替代远程密码学验证。

证明密钥与应用密钥不同：证明密钥签发包含应用公钥及安全属性的证书。应用私钥不会随证书链返回。服务器还应确认应用对密钥的实际持有、请求的新鲜性，以及证据是否符合业务安全策略。Play Integrity 是独立的服务接口，不应等同于直接读取 Key Attestation 字段。

## 5. DICE 与 RKP

DICE（Device Identifier Composition Engine）以设备唯一秘密 UDS 及分层度量为基础派生身份。Open Profile for DICE 区分 Attestation CDI 和 Sealing CDI：前者随被度量的软件和配置变化，后者使用更稳定的授权、模式等输入。实际派生规则以规范为准。

```mermaid
flowchart TD
    U["硬件 UDS"]
    M["代码、配置、授权及模式度量"]
    U --> D["DICE 密钥派生"]
    M --> D
    D --> A["Attestation CDI"]
    D --> S["Sealing CDI"]
    A --> C["分层 DICE 证书链 / BCC"]
    C --> P["受保护的 RKP 组件"]
    P -->|证明材料及证书请求| R["远程配置服务"]
    R -->|签发证明密钥证书| P
    P --> K["KeyMint Attestation"]
    classDef hw fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef dice fill:#e0f7fa,stroke:#00838f,color:#164e63
    classDef secure fill:#f3e8fd,stroke:#9334e6,color:#462277
    class U hw
    class M,D,A,S,C dice
    class P,K secure
```

该图为规范级抽象，不能作为高通某一芯片的精确 DICE 流程图。RKP 为设备配置证明密钥证书；它与 App 发起的一次 Key Attestation 是不同生命周期的活动。DICE 证书链也不是每个普通 App 都能直接取得的 Key Attestation X.509 链。

项目或分支声称某种 DICE 状态或 RKP 兼容性改善，不等同于完整证书链或所有度量均得到验证。本仓库未在此文档中证明存在某个特定 DICE 实现或对全部硬件证明字段的控制。

## 6. Canoe 的局部安全机制与限制

新版 BDS 文档区分两类证书：AUTH_CERTS 用于本地操作授权，BOOT_CERTS 用于后续 EFI 镜像认证。二者用途独立，局部验证不能重新建立已经断裂的硬件信任链。EFI 文件签名不等于 Android boot.img 的 AVB 签名。

评估安全性时应分别检查：

| 检查 | 能支持的结论 |
|---|---|
| TEE 硬件密钥服务可用 | 相应服务能运行，不证明全部启动代码可信 |
| 证明链的签名有效 | 证书来自受信签名体系，仍需评估状态来源 |
| 启动度量证据 | 在可信测量链假设下描述软件身份 |
| RKP 可用 | 配置服务与证据满足相应协议条件 |
| 原厂验证与回滚保护 | 需审计端到端强制执行，而非仅检查界面状态 |

安全恢复的目标应是厂商支持的完整可信固件与启动链，而不是让检测界面显示某种颜色。本页不提供修改证明、规避验证或降低固件安全版本的操作方法。

## 7. 规范参考

- [Key and ID attestation](https://source.android.com/docs/security/features/keystore/attestation)
- [KeyMint version binding](https://source.android.com/docs/security/features/keystore/version-binding)
- [Android Keystore features](https://source.android.com/docs/security/features/keystore/features)
- [File-based encryption](https://source.android.com/docs/security/features/encryption/file-based)
- [AOSP DICE](https://source.android.com/docs/security/features/dice)
- [Open Profile for DICE](https://android.googlesource.com/platform/external/open-dice/+/HEAD/docs/specification.md)
- [Android key attestation developer guide](https://developer.android.com/privacy-and-security/security-key-attestation)
