# 11 — Cleanup

## Important status
Cleanup was not confirmed when this repository was published. Treat the lab resources as potentially still present until you verify and remove them.

## Cleanup checklist
- [ ] Remove the S3 bucket policy.
- [ ] Empty the lab bucket, then delete it.
- [ ] Delete the lab CloudWatch log group, if created.
- [ ] Detach managed policies from the test user and role.
- [ ] Delete the test user's inline AssumeRole policy.
- [ ] Delete the test IAM user.
- [ ] Remove the role from its instance profile, if one was created.
- [ ] Delete the test IAM role.
- [ ] Delete the lab's customer-managed IAM policies after they are detached and no longer needed.
- [ ] Verify that the bucket, user, role, policies, and log group are gone.

## Safe cleanup order
Remove resource-based policy dependencies and empty the bucket before deleting the bucket. Detach managed policies before deleting those policies. Remove role trust/inline dependencies as appropriate.

## Cost and safety
Check the AWS Billing console and resource inventories after cleanup. Do not delete unrelated resources. Keep local records of the resource names needed for cleanup, but never publish sensitive account identifiers or credentials.