# Boot architecture and security model

[Documentation home](../README.md) · [Detailed Chinese architecture](architecture.zh.md) · [TEE and attestation (Chinese)](security-attestation.zh.md)

## Scope

This guide describes Android's normal verified-boot architecture and the security implications of a non-standard pre-OS environment such as Canoe. The repository contains historical and newer documentation; this guide uses the 6.3.226-era component design as its reference. It is not a device compatibility certification or deployment procedure.

## Normal boot and trust dependencies

```mermaid
flowchart TD
    R["Hardware root of trust"] --> P["Boot ROM / PBL"]
    P -->|Authenticate firmware| X["XBL / UEFI"]
    X -->|Authenticate| A["OEM ABL"]
    X -->|Early secure initialization, schematic| T["TEE"]
    A --> V["Trusted Android loader / AVB"]
    V -->|Verify signature and rollback policy| M["vbmeta"]
    M -->|Hashes| B["Boot images"]
    M -->|Authenticated hashtree roots| S["System partitions"]
    B --> K["Kernel / init"]
    S --> K
    K -->|dm-verity| U["Android userspace"]
    V -. Boot security state .-> T
    U <-->|KeyMint HAL| T
    classDef hw fill:#e6f4ea,stroke:#188038,color:#153e22
    classDef avb fill:#e8f0fe,stroke:#1a73e8,color:#17365d
    classDef tee fill:#f3e8fd,stroke:#9334e6,color:#462277
    class R,P,X,A hw
    class V,M,B,S,K,U avb
    class T tee
```

On platforms supporting a separate Generic Bootloader (GBL), the platform must authenticate the EFI application before transferring control. The GBL loader and GBL itself are distinct roles. Exact Qualcomm secure-firmware initialization is platform-specific.

The trust chain depends not only on signatures but also on correct enforcement by every authenticated verifier. An authenticated program can still contain a security defect. Canoe illustrates the implications of a broken external-EFI authentication boundary; a non-standard boot path cannot inherit the original end-to-end security guarantee merely because earlier firmware signatures remain valid.

## Component and format vocabulary

| Component | Role |
|---|---|
| BDS | EFI boot management and pre-OS services |
| Android Loader | Android boot policy and loading |
| Secure Fastboot | Local session authorization |
| BOOT_CERTS | Local EFI image authentication |
| persist | Vendor-persistent storage, device-specific |
| efisp | Vendor-specific EFI storage region |
| FAT | Interoperable configuration filesystem, not a trust anchor |
| ELF | Executable/container format, including some platform firmware images |
| PE/COFF | EFI executable format, often beginning with MZ |
| vbmeta | Android Verified Boot signed metadata |

Older documentation refers to BOOTENTRIES; newer BDS documentation refers to ENTRIES.CFG and a FAT configuration store. The 1vivy fork uses a distinct design and terminology. Do not assume interchangeability.

## Trust and signatures

Firmware signing, EFI image authentication, AVB signing and hardware key attestation use distinct keys and policies. AVB can delegate authority to partition-specific signing keys through authenticated descriptors. A local EFI signing policy does not itself verify Android boot.img or reestablish the hardware root of trust.

Bootloader lock state is an enforcement-policy input, not proof that the enforcement code is trustworthy. A modified boot environment may affect security-state reporting; it is not evidence of private-key compromise or direct control of the TEE.

## Attestation data flow

```mermaid
sequenceDiagram
    participant S as Server
    participant A as App
    participant K as Keystore2
    participant H as KeyMint HAL
    participant T as TEE or StrongBox
    S->>A: Fresh challenge
    A->>K: Request key generation and attestation
    K->>H: Key authorization parameters
    H->>T: Secure request
    T-->>H: Attestation certificate chain
    H-->>K: Result
    K-->>A: Certificates
    A->>S: Evidence
    Note over S: Validate trust anchor, signatures, freshness and policy
```

RootOfTrust includes verifiedBootKey, deviceLocked, verifiedBootState and verifiedBootHash. OS version and patch levels are separate authorization fields. A genuine certificate signature establishes its cryptographic provenance; the reliability of the claims also depends on trusted inputs.

KeyMint keys may be bound to boot trust and version information. Changes to those inputs can make previously protected keys unusable, including keys needed to access encrypted data. Data loss and recovery restrictions are real risks.

DICE derives layered identities from a device secret and measured software/configuration. RKP provisions attestation-key certificates and may consume DICE evidence. Neither service should be equated with AVB enforcement or assumed fully functional from a single reported boot status.

## References

- [Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot)
- [AVB implementation](https://android.googlesource.com/platform/external/avb/)
- [GBL](https://source.android.com/docs/core/architecture/bootloader/generic-bootloader)
- [Key attestation](https://source.android.com/docs/security/features/keystore/attestation)
- [Version binding](https://source.android.com/docs/security/features/keystore/version-binding)
- [Open Profile for DICE](https://android.googlesource.com/platform/external/open-dice/+/HEAD/docs/specification.md)

No device-level reverse engineering or hardware validation was performed for this guide.
