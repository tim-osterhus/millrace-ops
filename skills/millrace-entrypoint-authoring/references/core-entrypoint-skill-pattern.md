# Core Entrypoint Skill Pattern

Use this reference when writing the core stage skill paired with an entrypoint
prompt.

## Purpose

The core stage skill carries the structured handoff contract. It should be
precise enough that a stage agent can produce a valid artifact and the next
stage can verify it without guessing.

## Template

```markdown
---
name: <workflow-stage-core-skill>
description: Use when executing the <stage> stage for <workflow>; defines the
  artifact schema, handoff format, validation checklist, and completion
  criteria for this stage.
---

# <Stage> Core Skill

## Artifact Schema

Produce `<artifact_id>` with:

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `summary` | yes | string | <meaning> |
| `evidence` | yes | array | <meaning> |

## Handoff Format

```text
artifact_id:
produced_by_stage:
source_work_item:
status:
fields:
```

## Valid Example

```text
<example>
```

## Invalid Examples

- Missing required field: <why invalid>.
- Unsupported assumption: <why invalid>.

## Validation Checklist

- Required fields are present.
- Evidence supports the conclusion.
- Completion criteria are satisfied.
- Assumptions are explicit.

## Completion Criteria

The stage is complete only when <condition>.
```

## Review Rules

- Keep schemas stable and explicit.
- Include at least one valid example and one invalid pattern.
- Keep runtime authority out of the skill. The skill defines artifact shape and
  stage work quality, not route legality or state mutation.
