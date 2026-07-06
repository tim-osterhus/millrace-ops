# Decision Tree Design

Use this reference before writing workflow configuration or prompt assets.

## Worksheet

Fill this in first:

```text
workflow_id:
workflow_goal:
entrypoint:
operator_input:
success_definition:

planes:
- id:
  owns:
  stage:
  input_queue_family:
  output_queue_families:

artifacts:
- id:
  produced_by:
  consumed_by:
  required_fields:
  completion_rule:

stage_decisions:
- stage:
  input_payload:
  allowed_terminal_markers:
  actions:
  blocked_behavior:
  approval_or_wait_behavior:

routes:
- from_stage:
  marker:
  action:
  target_queue_or_terminal:
  payload_projection:

recovery:
- trigger:
  counter_or_condition:
  action:
  external_intervention_needed:

assets:
- entrypoint_prompt:
- core_stage_skill:
- schemas_or_examples:

tests:
- compiler_validation:
- runtime_transition:
- restart_or_status_projection:
```

## Design Rules

- Every stage decision must have an explicit legal next action.
- Every terminal marker must be declared before an entrypoint prompt uses it.
- Every handoff needs a payload shape and owning queue family.
- Every runtime wait or approval needs a resolution path.
- Every recovery threshold needs a next action.
- Every artifact needs a producer, consumer, and completion rule.
- Every selected asset needs a stable package path and digest in the package
  layer.

## When To Ask More Questions

Ask the operator for more context if any of these are missing:

- what "done" means;
- who or what receives the output;
- what should happen when a stage cannot continue;
- whether work can close automatically;
- what evidence must survive restart;
- whether a human approval or external event is required.
