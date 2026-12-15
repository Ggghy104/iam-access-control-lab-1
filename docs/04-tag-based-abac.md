# 04 — Tag-Based ABAC

## Goal
Use principal and resource tags to implement attribute-based access control.

## Condition logic
For reads, compare the existing object's tag with the principal tag:
- `s3:ExistingObjectTag/Department`
- `aws:PrincipalTag/Department`

For writes, compare the requested object tag with the principal tag:
- `s3:RequestObjectTag/Department`
- `aws:PrincipalTag/Department`

The policy uses the principal tag as the comparison value. This ensures the caller's department attribute must match the object's department attribute.

## Additional consideration
Bucket listing is a bucket-level operation. If listing is restricted by prefix, use the appropriate `s3:prefix` condition and ensure the requested prefix is compatible.

## Lab outcome
The ABAC policy was created and attached to the test user. A successful policy simulation was not established; see [validation](10-validation.md).