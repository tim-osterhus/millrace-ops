# Millrace Ops

Millrace Ops is a public skill collection for operating Millrace and authoring
Millrace workflow assets safely.

The collection contains three agent-facing Millrace skills:

- `millrace-instruction-manual`: decide when to use Millrace and operate it
  through the installed CLI.
- `millrace-loop-configuration`: design compiler-validated workflow loops as
  selected workflow/package data.
- `millrace-entrypoint-authoring`: write stage entrypoint prompts and paired
  core stage skills without putting runtime authority in prompt text.

These skills are advisory. They teach operating and authoring patterns, but
legal runtime behavior comes from selected compiled workflow and package data.
Command examples must be checked against the installed `millrace --help`
surface before use.

## Authoring Safeguards

- Copy selected artifact schemas and terminal markers exactly; do not add
  generic handoff fields unless the selected schema declares them.
- Treat payloads as stage input data. A stage implements downstream work only
  when its selected ownership says it owns implementation.
- Record evidence and assumptions in runner evidence/report surfaces, or in
  selected schema fields when those fields exist.
- Distinguish clean live completion from an operator-visible blocker; a
  harness pass alone is not proof of full workflow completion.

## Skill Layout

```text
skills/
├── millrace-instruction-manual/
├── millrace-loop-configuration/
└── millrace-entrypoint-authoring/
```

Each skill is self-contained. Detailed patterns live in each skill's
`references/` folder and are loaded only when needed.

## Start Here

- To decide whether to delegate work or operate an existing workspace, use
  `$millrace-instruction-manual`.
- To design or review a workflow loop before writing package assets, use
  `$millrace-loop-configuration`.
- To write or review stage entrypoint prompts and core stage skills, use
  `$millrace-entrypoint-authoring`.
