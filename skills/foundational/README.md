# Foundational skills

75 technology-independent skills across 10 capability domains, mapped to seven agent roles.

- `skills/foundational/<domain>/<skill>/SKILL.md`: canonical skill definitions.
- `agent-skills.json`: suggested role-to-skill mapping, not permissions or runtime configuration.

Load only skills relevant to the task. Supply project facts, conventions and decisions separately. Specialized skills can be added under `skills/specialized/`.

The Product Owner absorbs business analysis and consulting capabilities. Feasibility assessment is shared with the Solution Architect. Review and QA remain independent from implementation. Human approval is required for actions outside delegated authority.

This repository does not assume a particular model, agent runner or discovery mechanism. For runtimes requiring flat skill directories, expose each leaf skill directory through an adapter or copy step. T3 Code integration and automatic discovery have not been tested.

Each skill defines a workflow, output and constraints. The agent mapping is advisory and can be adapted per project.
