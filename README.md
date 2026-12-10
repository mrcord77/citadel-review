# Citadel technical review

**December 9, 2026.** Reviewers can inspect the complete public Citadel v3 workspace, including the envelope, keystore, authorization, API, signer and provider service. This edition follows the revision merged in [PR #35](https://github.com/mrcord77/citadel-v3/pull/35). Start with the [pinned implementation guide](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/README.md) and [review scope](SCOPE.md).

The integrated release covers offline master rotation, device custody, guarded import and shared credential authority. Its release record includes both earlier workload failures and the verified credential-read repair. [Upgrade evidence](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/docs/releases/2026-12-09.md)

## Choose the material for your review

| If you are reviewing | Start here |
| --- | --- |
| The original Rust foundation | [Original source and history](https://github.com/mrcord77/rust_citadel/tree/63414096a50847f6f69bb6e0a3c92297b8fc9996) |
| The May 2026 paper or its measurements | [Submitted manuscript](paper/Citadel_Hybrid_PQ_Paper_v14_SUBMITTED.docx), [published DOI](https://doi.org/10.5281/zenodo.20293651) and [evidence provenance](VERSION.md) |
| The current system | [Architecture](ARCHITECTURE.md), [threat model](THREAT_MODEL.md) and [open limitations](known_limitations.md) |
| What passed and how to check it | [Validation](VALIDATION.md) and [reproduction commands](COMMANDS.md) |
| An independent assessment | [Audit request](AUDIT_REQUEST.md) and [review questions](REVIEW_QUESTIONS.md) |

The May artifacts document one historical campaign. The December edition links evidence produced by the implementation project. Citadel remains beta. Independent security review, deployment-hardware capacity and independently operated recovery remain open.

[May 2026 edition of this page](https://github.com/mrcord77/citadel-review/blob/1084c10566225c2c6eb571a0d76857f8666437bf/README.md)
