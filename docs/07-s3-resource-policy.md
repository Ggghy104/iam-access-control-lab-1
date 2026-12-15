# 07 — S3 Resource-Based Bucket Policy

## Goal
Apply a bucket policy to constrain access to the lab bucket.

## Correction made
The initial draft used `s3:x-amz-meta-project` as an IAM condition key. S3 does not support that key for this policy condition, and AWS returned a malformed-policy error.

The corrected upload conditions used:
- `s3:x-amz-server-side-encryption` = `AES256`
- `s3:RequestObjectTag/Project` to check the requested object tag

A separate GetObject allow statement avoided applying upload-only conditions to reads.

## Transport security
The bucket policy included a deny for S3 requests where `aws:SecureTransport` is false.

## Lab outcome
The corrected bucket policy was accepted by AWS. Policy acceptance alone does not establish that every intended request will be allowed.