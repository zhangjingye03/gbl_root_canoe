# GBL Root Canoe

[中文版](README_zh.md)

An EDK2-based Android pre-OS research workspace. This fork's documentation focuses on the Android boot architecture, UEFI, Verified Boot and hardware-backed attestation trust boundaries.

> [!WARNING]
> A non-stock boot environment is not equivalent to the original end-to-end verified boot chain. Firmware incompatibility, changes in security state and key-binding failures may cause data loss or prevent booting. This documentation is not a device compatibility guarantee.

## Documentation

| Guide | Coverage |
| --- | --- |
| [Boot architecture and security model](docs/architecture.en.md) | Normal boot, trust dependencies, formats, AVB and attestation |
| [Detailed architecture (Chinese)](docs/architecture.zh.md) | Boot stages, component roles, signatures, storage and file formats |
| [TEE, KeyMint, DICE and attestation (Chinese)](docs/security-attestation.zh.md) | Secure-world data flows, encryption, key binding, RKP and certificates |
| [Usage and official firmware recovery (Chinese)](docs/usage-recovery.zh.md) | Device checks, diagnostics, supported recovery paths, OTA and troubleshooting |

The guides use GitHub-rendered Mermaid diagrams to distinguish code execution, authentication and security-state reporting.

## Repository layout

| Path | Role |
| --- | --- |
| `submodules/uefi/` | UEFI boot management and independent EFI components |
| `submodules/patcher/` | Binary-processing component |
| `submodules/ablfvextractor/` | Firmware-container parsing component |
| `targets/` | Platform-specific toolkit and Android manager projects |
| `docs/` | Architecture and security research guides |

## Version notes

Historical documentation refers to BOOTENTRIES; newer BDS and manager documentation describes a FAT configuration store and ENTRIES.CFG. The guides refer to the current repository and the 6.3.226-era design, not all releases or forks. Earlier README revisions remain available in Git history.

This documentation change does not modify firmware, scripts, build configuration or release artifacts.

## References

[Android Verified Boot](https://source.android.com/docs/security/features/verifiedboot) · [GBL](https://source.android.com/docs/core/architecture/bootloader/generic-bootloader) · [Key attestation](https://source.android.com/docs/security/features/keystore/attestation) · [Open Profile for DICE](https://android.googlesource.com/platform/external/open-dice/+/HEAD/docs/specification.md)
