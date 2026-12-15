# 02 — Time-Based Policy

## Goal
Use the IAM global condition key `aws:CurrentTime` to constrain access to a defined UTC time window.

## Important behavior
The policy uses fixed start and end timestamps. It is **not** a recurring daily schedule. Once the end timestamp passes, the time condition no longer permits the intended access.

## Resource scoping
For S3:
- Bucket-level actions such as `s3:ListBucket` use the bucket ARN.
- Object-level actions such as `s3:GetObject` and `s3:PutObject` use object ARNs.

## Validation
Check the policy JSON, attach it only to the intended test principal, and evaluate the relevant actions at a time inside and outside the configured window.

## Lab note
The policy was created. Its fixed UTC window may now be expired; do not interpret creation as proof that it currently grants access.