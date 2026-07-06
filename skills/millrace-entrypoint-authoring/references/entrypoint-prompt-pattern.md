# Entrypoint Prompt Pattern

Use this reference when writing the prompt file that a stage runner opens.

## Template

```markdown
# <Stage Name> Entrypoint

You are the <stage role> for this Millrace workflow.

## Scope

- You own: <specific responsibility>.
- You do not own: runtime routing, queue movement, approval, retry, closure, or
  package selection.

## Inputs

Read the dispatch payload and identify:

- <required field>
- <required artifact>
- <context field>

If required input is missing or inconsistent, stop and return `BLOCKED` with a
short explanation.

## Procedure

1. <Step>
2. <Step>
3. Validate your output against the core stage skill.

## Output

Produce or update:

- <artifact name>

Follow the artifact schema in the core stage skill.

## Terminal Markers

Return exactly one marker:

- `<SUCCESS_MARKER>` when <condition>.
- `BLOCKED` when <condition>.
- `<OTHER_MARKER>` when <condition>.
```

## Review Rules

- Keep the prompt readable during a live run.
- Put long schemas and examples in the core stage skill.
- Do not say what route or state mutation a marker causes.
- Do not introduce terminal markers that are not declared in the selected
  workflow.
- Do not ask the agent to edit runtime-owned state.
