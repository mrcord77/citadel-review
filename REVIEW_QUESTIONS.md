# Questions for independent reviewers

1. Which assumptions in the A3 and A4 combiner models carry through to the implementation, including wire parsing and context binding?
2. Do the API and keystore enforce the documented differences between repeatable records and single-use messages across restart, tenant boundaries and credential revocation?
3. Can an operator account for every retained key version, backup and provider witness before retiring a source key? Which denials survive restore?
4. For a dual-provider project, do both custodians approve the intended business request and ciphertext? Does withdrawing either required authorization prevent the read?
5. What does existing timing evidence establish about public inputs and private key material separately? Which deployment and hardware assumptions remain unresolved?
6. Can a second operator recover the exact record, retain revocations and issue fresh approvals on independently administered equipment?

Reference the [reviewed source and revision](VERSION.md), [validation record](VALIDATION.md) and [known limitations](known_limitations.md) in your findings.

[May 2026 edition of this page](https://github.com/mrcord77/citadel-review/blob/1084c10566225c2c6eb571a0d76857f8666437bf/REVIEW_QUESTIONS.md)
