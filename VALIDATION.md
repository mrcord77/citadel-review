# Validation evidence

| Evidence | Observed outcome | Scope |
| --- | --- | --- |
| May 2026 package | [50 ML-KEM-768 vector cases](acvp/acvp_results.txt), [property tests](test_results/property_results.txt), [concurrency tests](test_results/concurrency_results.txt), [bare-metal](benchmarks/benchmark_results.txt) and [comparative](benchmarks/comparative_results.txt) timings | Original inputs, toolchains and hardware. The [dependency scan](test_results/supply_chain_audit.txt) and [license check](test_results/license_check.txt) are also dated receipts. |
| December local workspace campaign | 461 default, 462 HQC-enabled and 494 FIPS-feature test passes | Counts overlap across feature builds. See [validation matrix](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/VALIDATION_MATRIX.md) for ignored tests, repairs, model assumptions and vector coverage. |
| Invoice recovery | Exact invoice recovered after migration and service restore. Revoked contractor stayed denied. Withdrawing both old grants blocked access until restored custodians signed new grants. | Disposable provider VMs and synthetic records on one physical host. [Invoice rehearsal](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/citadel-kem/hqc/INVOICE_REHEARSAL.md). |
| Deployment and merge checks | Docker and Kubernetes replacement, Linux service restart and Windows API runs exercised retained state. The merge candidate passed its functional, interoperability and dependency checks. The advisory RepoSignal check returned no score. | [Environment-specific results](https://github.com/mrcord77/citadel-v3/blob/bae30a73473c661aa033528214ec921ae8f05511/deploy/VALIDATION.md) and [PR checks](https://github.com/mrcord77/citadel-v3/pull/33/checks). |

This review edition indexes previously recorded measurements. Independent audit and production acceptance require separate evidence.

[May 2026 edition of this page](https://github.com/mrcord77/citadel-review/blob/1084c10566225c2c6eb571a0d76857f8666437bf/VALIDATION.md)
