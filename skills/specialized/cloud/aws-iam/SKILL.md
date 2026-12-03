---
name: aws-iam
description: "Design and troubleshoot AWS identity and authorization."
---

# Aws Iam

## Workflow

1. Identify caller, resource owner, account and region.
2. Evaluate trust, identity and resource policies, SCPs, boundaries and session policies.
3. Check KMS, endpoint policies and service-specific controls such as Lake Formation.
4. Prefer scoped roles and temporary credentials, then verify access.

## Output

Policy changes or diagnostic findings.

## Constraints

Do not broaden permissions to bypass an unexplained denial or expose credentials.
