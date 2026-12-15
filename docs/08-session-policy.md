# 08 — Session Policy

## Goal
Create a restrictive policy to pass as a session policy when the test role is assumed.

## Correction made
The original draft included questionable condition keys such as `aws:RequestedRole`, `aws:TokenIssueTime`, and `aws:RequestedDuration`. These were not retained in the corrected example.

## Corrected scope
The session policy was limited to CloudWatch Logs stream creation and event writing:
- `logs:CreateLogStream`
- `logs:PutLogEvents`

The role maximum session duration was set to one hour.

## Important behavior
A session policy is passed to the STS AssumeRole request. It is not simply attached to the role as an ordinary managed policy. The resulting session permissions are the intersection of the role's identity-based permissions and the session policy, subject to other applicable controls.

## Lab outcome
The managed session policy was created for use in an AssumeRole request. The actual session-policy assumption test was not confirmed.