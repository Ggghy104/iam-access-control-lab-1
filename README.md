# AWS IAM Fine-Grained Access Control Lab

A hands-on AWS lab exploring IAM condition keys, attribute-based access control (ABAC), MFA-aware permissions, role assumption, session policies, and S3 resource policies.

## Environment
- AWS CLI
- Windows PowerShell
- Amazon S3 and AWS IAM
- Region: configured locally through the AWS CLI

## Lab progress

| Section | Status |
|---|---|
| Preparation | Completed |
| Time-based policy | Created; fixed UTC window is not recurring and may expire |
| IP-based policy | Created for demonstration; not attached because the sample TEST-NET addresses are documentation-only |
| Tag-based ABAC | Created and attached |
| MFA-required policy | Created and attached |
| Test IAM user and role | Created |
| S3 bucket policy | Applied after correcting an invalid condition key |
| Session policy | Created for use when assuming the role |
| Policy attachment and configuration | Completed |
| IAM policy simulator validation | Unresolved: simulation returned explicitDeny; investigate before treating access as validated |
| Cleanup | Not confirmed; review the cleanup guide before considering the lab finished |

## Important security notes
- Do not commit AWS credentials, account IDs, ARNs, local environment files, or real resource identifiers.
- The IP examples use documentation-only address ranges and must not be mistaken for real trusted networks.
- A successful policy creation does not prove that a request is authorized. Validate effective permissions in the target account.
- The simulator result recorded here was an unexpected explicit deny. It is intentionally documented as unresolved, not as a successful test.

## Repository structure
- `docs/`: step-by-step lab notes, corrections, validation, and cleanup.
- `policies/README.md`: policy design notes.
- `scripts/README.md`: safe scripting guidance.
- `.gitignore`: excludes local configuration and sensitive files.

## Cleanup
See [11-cleanup.md](docs/11-cleanup.md). Cleanup was not confirmed at the time this documentation was prepared.
