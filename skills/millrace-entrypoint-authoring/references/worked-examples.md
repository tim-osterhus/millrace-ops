# Worked Examples

Use these examples for asset-shape guidance. They describe selected workflow
data, not kernel defaults.

## `kernel_ping`

Entrypoint prompt shape:

```text
Role: Taskmaster or Worker for the selected diagnostic workflow.
Scope: produce or validate the selected task artifact.
Inputs from dispatch: prompt payload, work item ID, activation ID, legal markers.
Readable assets: selected core stage skill and artifact schema.
Writable artifacts: task_artifact or task_incident.
Required evidence: input prompt, produced result, validation notes.
Legal terminal markers rendered by runtime: TASK_COMPLETE, WORK_COMPLETE, NEEDS_REVIEW, BLOCKED.
Forbidden claims: do not say these markers close or route work everywhere.
How to return evidence: artifact summary plus exactly one legal marker.
When to stop: missing prompt payload, invalid selected schema, or unsafe ambiguity.
```

Core skill carries:

- `task_artifact` schema;
- `task_incident` schema;
- valid result and blocked examples;
- validation checklist for Taskmaster/Worker evidence.

## `simple_loop`

Entrypoint prompt shape:

```text
Role: Management, Implementation, Review, or Troubleshooter stage as selected.
Scope: operate only the selected stage and handoff contract.
Inputs from dispatch: work_prompt, work_packet, gap_packet, incident_report, or lineage context.
Readable assets: selected stage skill, schema, and examples.
Writable artifacts: work_packet, gap_packet, incident_report, or closeout evidence.
Required evidence: completed work, review findings, gap evidence, or incident facts.
Legal terminal markers rendered by runtime: selected markers for that stage.
Forbidden claims: do not claim cooldown, quarantine, or review routing from prompt text.
How to return evidence: structured artifact plus marker and assumptions.
When to stop: missing work packet, unsafe implementation context, or invalid review input.
```

Core skill carries:

- artifact schemas for `work_prompt`, `work_packet`, `gap_packet`, and
  `incident_report`;
- handoff formats between Management, Implementation, Review, and
  Troubleshooter stages when those stages are selected;
- cooldown/quarantine evidence fields, not the runtime action itself.

These artifact names are illustrative, not exhaustive. Use the selected
workflow/package schema for the exact current artifact fields, markers,
payload projections, waits, interventions, and asset pins.

## Hosted LAD Workflows

Entrypoint prompt shape:

```text
Role: builder, planner, arbiter, or another selected LAD stage role.
Scope: operate the selected execution, planning, or learning stage only.
Inputs from dispatch: task, spec, probe, idea, or selected lineage payload.
Readable assets: selected LAD core skill, schema, and examples.
Writable artifacts: task/spec/probe/idea artifact required by the selected stage.
Required evidence: observed inputs, generated artifact, checks, and assumptions.
Legal terminal markers rendered by runtime: selected markers for that LAD stage.
Forbidden claims: do not treat LAD names as kernel vocabulary.
How to return evidence: artifact envelope plus marker and blocked/wait context.
When to stop: missing selected schema, missing payload, or unresolved wait/intervention context.
```

Core skill carries:

- exact artifact schemas for `task`, `spec`, `probe`, or `idea`;
- handoff format for builder/planner/arbiter evidence;
- valid/invalid examples for hosted LAD stages;
- validation checklist tied to selected workflow completion criteria.

Prompt/core-skill text must not claim that `execution`, `planning`,
`learning`, `task`, `spec`, `probe`, `idea`, `builder`, `planner`, or
`arbiter` are generic runtime concepts. They are selected workflow/package
data when the hosted workflow declares them.
