# Reproduce the December checks

From a new directory with Git and the Rust toolchain installed, check out the exact reviewed workspace.

```sh
git clone https://github.com/mrcord77/citadel-v3.git
cd citadel-v3
git checkout --detach 4eb66fd4b5aefa968f112a1deb57e49fbda72ecd
git rev-parse HEAD
cargo test --locked --workspace -- --test-threads=1
cargo test --locked -p citadel-envelope --features kat --test production_mlkem_acvp
```

Record the commit, operating system, toolchain, features, commands, exit codes and any skips. For the opt-in Linux profiles, follow the native build prerequisites and pinned provider setup in the [interop workflow](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/.github/workflows/kem-interop.yml). For complete recovery, follow the [invoice rehearsal](https://github.com/mrcord77/citadel-v3/blob/4eb66fd4b5aefa968f112a1deb57e49fbda72ecd/citadel-kem/hqc/INVOICE_REHEARSAL.md) on disposable systems with synthetic records and keys. Check recovered bytes and expected access denials.

The May benchmark commands and expected counts belong to the historical environment linked below.

[May 2026 edition of this page](https://github.com/mrcord77/citadel-review/blob/1084c10566225c2c6eb571a0d76857f8666437bf/COMMANDS.md)
