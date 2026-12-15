# 01 — Preparation

## Purpose
Prepare an isolated AWS environment for testing IAM condition-based permissions.

## Prerequisites
- AWS CLI installed and configured.
- A test AWS account or sandbox with permission to create IAM and S3 resources.
- PowerShell terminal.
- Billing awareness: IAM itself has no direct charge, but related AWS services may incur costs.

## Configuration
The lab used PowerShell environment variables for the region, project name, bucket name, and resource names. Keep account-specific values in the local shell or an ignored configuration file; do not publish them.

## Safety checks
1. Confirm the active identity with `aws sts get-caller-identity`.
2. Confirm the intended region with `aws configure get region`.
3. Use a dedicated test account and least-privilege permissions.
4. Never paste access keys, secret keys, session tokens, or account-specific ARNs into public documentation.

## Outcome
Preparation completed in the working environment.