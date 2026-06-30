# Friday Skills

A collection of agent skills for generating HTML artifacts and executing a structured 5-step implementation workflow.

## Skills

### HTML Artifact Generators

| Skill                                                  | Description                                                                                                             |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| [html-plan](skills/html-plan/SKILL.md)                 | Generate thorough implementation plans as self-contained HTML files with mockups, data flow diagrams, and code snippets |
| [html-pr-review](skills/html-pr-review/SKILL.md)       | Review PRs via HTML artifacts with inline diff annotations and severity-coded findings                                  |
| [html-flow-explain](skills/html-flow-explain/SKILL.md) | Explain code flows/topics as HTML with box diagrams, callstack walkthroughs, and gotchas                                |

### Friday Workflow (5-Step Pipeline)

| Step | Skill                                                                              | Description                                      |
| ---- | ---------------------------------------------------------------------------------- | ------------------------------------------------ |
| 1    | [friday-1-create-data-structures](skills/friday-1-create-data-structures/SKILL.md) | Define structs, types, DB schemas for the change |
| 2    | [friday-2-create-definitions](skills/friday-2-create-definitions/SKILL.md)         | Create function/component signatures (no bodies) |
| 3    | [friday-3-create-todos](skills/friday-3-create-todos/SKILL.md)                     | Generate implementation TODOs from definitions   |
| 4    | [friday-4-implement-todos](skills/friday-4-implement-todos/SKILL.md)               | Implement all PENDING TODOs                      |
| 5    | [friday-5-cleanup](skills/friday-5-cleanup/SKILL.md)                               | Strip all FRIDAY-WORKFLOW scaffolding comments   |

Each skill uses annotated multiline comments (`FRIDAY-WORKFLOW`, `FRIDAY-DATA-STRUCTURE`, `FRIDAY-DEFINITION`, `FRIDAY-TODO`, `FRIDAY-TODO-STATUS`) to pass state between pipeline steps.
