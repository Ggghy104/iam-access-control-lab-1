# Policy Design Notes

This directory is reserved for sanitized policy examples.

## Review before applying
- Use correct resource types: bucket ARNs for bucket actions and object ARNs for object actions.
- Use supported IAM condition keys for the service and action.
- Distinguish principal tags, existing object tags, and requested object tags.
- Remember that explicit denies override allows.
- Consider permissions boundaries, SCPs, resource policies, session policies, and identity policies when troubleshooting effective permissions.
- Validate policy JSON and test in a sandbox before production use.

Do not commit account-specific ARNs, real IP allowlists, credentials, or live environment configuration.