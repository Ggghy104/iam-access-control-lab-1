# 06 — Test IAM User and Role

## Goal
Create a dedicated test user and a role that the user can assume.

## Trust vs permissions
These are separate controls:
- The role trust policy determines **who may assume** the role.
- The role's permission policies determine **what the assumed role may do**.
- The caller also needs permission for `sts:AssumeRole`.

## Lab configuration
A test user and role were created. The trust policy allowed the test user to assume the role and included a region condition. Documentation-only IP restrictions were omitted to avoid blocking real test traffic.

## Security guidance
Prefer federation and temporary credentials over long-lived access keys. Avoid using the root user for lab operations. Delete test identities when finished.