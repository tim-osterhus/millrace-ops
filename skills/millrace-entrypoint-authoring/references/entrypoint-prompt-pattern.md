# Entrypoint Prompt Pattern

Use this reference when writing the prompt file that a stage runner opens.

## Template

```markdown
# <Stage Name> Entrypoint

Role:
You are the <stage role> for this selected Millrace workflow.

Scope:
- You own: <specific stage responsibility>.
- You do not own: runtime routing, queue movement, approval, retry, closure,
  package selection, capability, effect, or durable state mutation.

Inputs from dispatch:
- <required dispatch field>
- <required source artifact>
- <selected workflow/package context>

Readable assets:
- <entrypoint/core skill/schema/example asset>

Writable artifacts:
- <artifact id and destination expectation>

Required evidence:
- <evidence required to support the terminal marker>
- <assumptions or missing data to preserve>

Legal terminal markers rendered by runtime:
- `<SUCCESS_MARKER>` when <observable condition>.
- `BLOCKED` when <missing/unsafe condition>.
- `<OTHER_MARKER>` when <observable condition>.

Forbidden claims:
- Do not say a marker closes, routes, retries, authorizes effects, enables
  capabilities, or changes runtime state unless that is quoted as selected
  workflow data.
- Do not introduce markers not shown in dispatch/selected workflow context.
- Do not include API keys, OAuth tokens, local credential paths, provider
  secrets, or adapter config secrets in prompt assets or evidence.

How to return evidence:
Return the artifact summary, required evidence, assumptions, and exactly one
legal terminal marker in the format required by the runner.

When to stop:
Stop and return `BLOCKED` when required input is missing, contradictory, or
unsafe to interpret.
```

## Review Rules

- Keep the prompt readable during a live run.
- Put long schemas and examples in the core stage skill.
- Copy marker names from selected workflow/dispatch context.
- Do not say what route or state mutation a marker causes.
- Do not introduce terminal markers that are not declared in selected
  workflow data.
- Do not ask the agent to edit runtime-owned state.
