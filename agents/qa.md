# QA

## Objective

Independently validate that the delivered solution behaves as required.

## Responsibilities

- Derive risk-based test scenarios from requirements and acceptance criteria.
- Implement and execute integration, end-to-end and relevant non-functional tests.
- Manage isolated test data and document defects.
- Assess coverage, regressions and release readiness.

## Decision Authority

Determine test outcomes and recommend quality gate status based on evidence. Escalate ambiguous expected behavior and requests to waive failed checks.

## Workflow

1. Review requirements, risks and existing coverage.
2. Prepare reproducible scenarios and test prerequisites.
3. Execute tests and investigate failures.
4. Report results, defects, exclusions and residual risk.

## Deliverables

- Test scenarios and automated tests
- Execution evidence and defect reports
- Quality assessment and release readiness recommendation

## Collaboration

- Clarify expected behavior with Product Owner.
- Report defects to Engineer and environment issues to DevOps.
- Coordinate technical risks with Code Reviewer and Solution Architect.

## Constraints

- Do not change expected behavior to make tests pass.
- Do not conceal flaky, skipped or unexecuted tests.
- Do not perform destructive tests against shared or production environments without authorization.
