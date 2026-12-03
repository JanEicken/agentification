---
name: aws-cdk
description: "Define AWS infrastructure with CDK."
---

# Aws Cdk

## Workflow

1. Inspect CDK version, language, stacks and target environment.
2. Use appropriate constructs and explicit security boundaries.
3. Synthesize templates and inspect diff including IAM and replacements.
4. Test constructs and deploy only with authorization.

## Output

CDK changes, synthesized template and diff findings.

## Constraints

Do not bootstrap or deploy to an unverified account or region.
