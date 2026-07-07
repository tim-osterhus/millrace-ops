# Artifact Handoff Patterns

Use this reference when defining artifacts passed between stages.

## Minimal Handoff Record

```text
artifact_id:
artifact_kind:
produced_by_stage:
source_work_item_id:
source_run_id:
created_at:
status:
terminal_marker:
summary:
required_fields:
evidence:
assumptions:
next_stage_context:
```

Use stable field names. Avoid prose-only handoffs when a downstream stage must
verify completion.

## Completion Definition Pattern

```text
done_when:
- <observable requirement>
- <test or validation evidence>
- <artifact field that proves it>

not_done_when:
- <known gap>
- <missing evidence>
- <unsafe assumption>
```

## Gap Or Review Packet Pattern

```text
gap_id:
source_artifact_id:
detected_by_stage:
required_change:
blocking_reason:
evidence:
requested_next_action:
```

## Incident Pattern

```text
incident_id:
source_stage:
source_artifact_id:
failure_count:
failure_mode:
operator_relevance:
recommended_terminal_marker:
evidence:
```

The artifact may recommend a marker for the agent to return, but runtime
behavior still depends on selected workflow data.
