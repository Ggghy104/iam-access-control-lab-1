# 09 — Attach and Configure Policies

## Completed configuration
- Attached the ABAC policy to the test user.
- Attached the MFA-aware policy to the test user.
- Attached the time-based policy to the test role.
- Added an inline user policy allowing `sts:AssumeRole` on the designated test role.
- Did not attach the IP policy because its sample TEST-NET ranges are documentation-only and could block real requests.
- Kept the session policy for use as a parameter to AssumeRole rather than attaching it as a normal role policy.

## Verify
Use the IAM list/get APIs to inspect attached managed policies, inline policies, role trust relationships, and tags. Do not publish raw account-specific output.