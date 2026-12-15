# 05 — MFA-Required Policy

## Goal
Demonstrate conditional permissions based on the `aws:MultiFactorAuthPresent` context key.

## Design note
Separate bucket-level and object-level S3 resources. A policy can allow read actions while requiring MFA context for selected write actions.

## Important distinction
A policy condition does not enable MFA on an IAM user. MFA must be configured on the identity and the request must use credentials/session context that carries MFA information. Long-term IAM access-key requests generally do not provide an MFA-authenticated session context.

## Lab outcome
The MFA-aware policy was created and attached to the test user. Effective access still requires validation in the actual request context.