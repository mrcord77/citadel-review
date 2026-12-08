# Security boundaries

Citadel authenticates the caller and checks domain, scopes, key state and record binding on the documented API paths. The application controls which rows a permitted caller may request. Opening an authentic envelope does not identify its sender. Ephemeral sender-side X25519 alone does not guarantee secrecy of archived records after recipient key compromise. [Guarantee boundaries](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/SECURITY_GUARANTEES.md).

Availability and rollback depend on custody. An older application backup needs current credential, revocation/checkpoint and provider witness state. A process holding a software root key falls within the trusted computing base. The local recovery tests used different provider kernels on one physical computer. [Implementation threat model](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/THREAT_MODEL.md) and [recovery evidence](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/deploy/VALIDATION.md).

The A3/A4 combiner proofs apply under the assumptions of their formal models. Timing behavior is a separate implementation question. The historical private-byte observation remains unresolved. [Model results](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/gauntlet/tier12_combiner_proof/README.md) and [timing record](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/TIMING.md).

[May 2026 edition of this page](https://github.com/mrcord77/citadel-review/blob/1084c10566225c2c6eb571a0d76857f8666437bf/THREAT_MODEL.md)
