# 10 — Validation and Troubleshooting

## Recorded simulator test
The IAM policy simulator was run for `s3:GetObject` and `s3:PutObject` against the test user, with a context file containing department tags, encryption context, and MFA context.

Both returned:
- `EvalDecision`: `explicitDeny`
- `MatchedStatements`: empty
- `MissingContextValues`: empty
- `OrganizationsDecisionDetail.AllowedByOrganizations`: false

## Interpretation
This is an unexpected denial and means the intended permissions were **not validated**. An Organizations decision detail of false, by itself, is not enough to identify the cause. Do not assume an SCP is responsible without checking the account's Organizations context and applicable policies.

## Suggested diagnostics
1. Inspect attached user policies: `aws iam list-attached-user-policies`.
2. Inspect inline user policies: `aws iam list-user-policies`.
3. Check whether the user has a permissions boundary.
4. Confirm the active caller identity: `aws sts get-caller-identity`.
5. If the account belongs to AWS Organizations, inspect the applicable SCPs and account/OU hierarchy.
6. Re-check the exact resource ARN and all condition-key values.
7. Test the intended actions with a controlled real request in the isolated lab after understanding the denial.

## Status
Unresolved. Do not describe the simulator validation as passed until the explicit deny has been explained and retested.