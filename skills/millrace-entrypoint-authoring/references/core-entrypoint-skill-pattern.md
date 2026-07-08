# Core Entrypoint Skill Pattern

Use this reference when writing the core stage skill paired with an entrypoint
prompt.

## Purpose

The core stage skill carries the structured handoff contract. It should be
precise enough that a stage agent can produce a valid artifact and the next
stage can verify it without guessing.

## Template

````markdown
---
name: <workflow-stage-core-skill>
description: Use when executing the <stage> stage for <workflow>.
---

# <Stage> Core Skill

## Artifact Schema

Produce `<artifact_id>` with this exact schema:

| Field | Required | Type | Meaning |
| --- | --- | --- | --- |
| `artifact_id` | yes | string | Stable artifact ID. |
| `source_work_item_id` | yes | string | Work item from dispatch. |
| `stage_id` | yes | string | Selected stage identifier. |
| `status` | yes | string | Stage-local artifact status. |
| `summary` | yes | string | Concise result. |
| `evidence` | yes | array | Evidence supporting the result. |
| `assumptions` | yes | array | Assumptions or gaps. |
| `<domain_field>` | yes/no | <type> | <meaning>. |

## Handoff Format

```text
artifact_id:
produced_by_stage:
source_work_item_id:
source_run_id:
terminal_marker:
fields:
evidence:
assumptions:
next_stage_context:
```

## Valid Example

```text
artifact_id: <id>
produced_by_stage: <stage>
source_work_item_id: <work item>
terminal_marker: <marker copied from selected workflow>
fields:
  summary: <supported conclusion>
evidence:
  - <observable evidence>
assumptions: []
next_stage_context:
  <structured handoff data>
```

## Invalid Examples

- Missing required field: <why invalid>.
- Unsupported assumption: <why invalid>.
- Runtime claim in artifact text: <why invalid>.

## Validation Checklist

- Required fields are present.
- Evidence supports the conclusion.
- Completion criteria are satisfied.
- Assumptions are explicit.
- Terminal marker is legal for this selected stage.
- No artifact text claims route, queue, approval, capability, effect, package,
  or durable-state behavior by itself.
- No artifact or skill text includes API keys, OAuth tokens, local credential
  paths, provider secrets, or adapter config secrets.

## Completion Criteria

The stage is complete only when <observable condition tied to selected
workflow definition of done>.
````

## Review Rules

- Keep schemas stable and explicit.
- Include at least one valid example and one invalid pattern.
- Keep runtime authority out of the skill. The skill defines artifact shape and
  stage work quality, not route legality or state mutation.
- Keep secrets out of the skill. Adapter config is local operator config, not
  package authority.
