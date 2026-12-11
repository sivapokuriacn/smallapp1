---
name: spec-driven-development
description: Teaches the requirements-to-spec-to-stories workflow. Use when turning a feature idea or requirements doc into docs/specs/<feature>.md and docs/stories/<feature>.md.
---

# Spec-driven development

Write down what the software must do before deciding how to build it. Each step produces a file the next step reads.

```
docs/requirements/<feature>.md   (product-manager)  WHAT and WHY
        ↓
docs/specs/<feature>.md          (spec)             observable behavior, testable
        ↓
docs/design/<feature>.md         (architect)        HOW, with alternatives
        ↓
docs/stories/<feature>.md        (planner)          shippable stories
```

`<feature>` is a kebab-case slug, the same in every file.

## Workflow

1. **Read the requirements.** Open `docs/requirements/<feature>.md`. If it is missing, ask for it. Do not invent requirements.
2. **Number everything.** Give each requirement an ID (R1, R2...) and keep the IDs through every later document.
3. **Write the spec.** Use the template below. Describe behavior a user or caller can observe. Leave out internal design.
4. **Gap-analyze.** For each requirement ID, point to the spec section that covers it. List any that are uncovered, contradicted, or untestable under *Open questions*.
5. **Write acceptance criteria** as Given/When/Then. Each one must be checkable by a test.
6. **Hand off.** Architect and planner read the spec. After design, the planner turns the spec into stories.

## Spec template

```markdown
# <Feature> spec
## Scope
In scope / out of scope.
## Requirements
- R1 (MUST): ...
## Behavior
Normal flows, then error and edge cases.
## Acceptance criteria
- AC1 (R1): Given ... When ... Then ...
## Open questions
- Q1: ... (owner)
```

## Spec to stories

Planner rules for `docs/stories/<feature>.md`:

- One story is one track: FE, BE, QA, or DevOps.
- A story ships on its own and carries its acceptance criteria, copied from or linked to the spec's AC IDs.
- List dependencies by story ID and tag each story risk H/M/L with a reason.
- Order by dependency, then risk descending.

```markdown
## S1: <title>
- Track: BE
- Covers: R1, AC1
- Description: ...
- Acceptance criteria: ...
- Depends on: none
- Risk: M, new external API
```

## Checks before handoff

- Every requirement ID appears in the spec and in at least one story.
- Every acceptance criterion maps to a test the QA story will write.
- No open question is hidden inside a requirement.
