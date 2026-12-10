# Architecture under review

| Path | What the application or operator relies on |
| --- | --- |
| Ordinary stored record | A3 combines X25519 and ML-KEM-768. A4 combines P-384 and ML-KEM-1024. Both use AES-256-GCM. Authorized callers can read a stored record repeatedly with the correct record identity, context and associated data. |
| Single-use managed message | A replay claim gates decryption. Its persistence and sharing depend on the configured replay store. |
| Linux provider-backed records | An enrolled X-Wing provider participates in the opt-in record path. Experimental dual-provider protection requires X-Wing and HQC-1 v5.1 for the selected records or project wrapping keys. |
| Linux device custody | Fresh stores can use PKCS#11 for upper-hierarchy wrapping and credential verification. The rehearsal used SoftHSM2. [Operating scope](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/docs/DEVICE_ROOT_PROVIDER.md). |
| Root and domain custody | The Linux file-root profile loads an external master key into process memory. It protects logical Root and Domain material. Converting a project wrapping key changes the dependencies of its child records. |

The optional AWS-LC FIPS-feature build reports module identity and operating mode. Citadel has no product validation. For the format, exact key hierarchy and feature boundaries, consult the [wire specification](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/WIRE_SPEC_V2.md), [root custody description](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/citadel-keystore/ROOT_CUSTODY_SCOPE.md) and [upgrade register](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/citadel-kem/UPGRADE_STATUS.md).

[May 2026 edition of this page](https://github.com/mrcord77/citadel-review/blob/1084c10566225c2c6eb571a0d76857f8666437bf/ARCHITECTURE.md)
