# Millrace Ops

Millrace Ops is a public skill collection for operating Millrace and authoring
Millrace workflow assets safely.

The initial collection contains three Codex skills:

- `millrace-instruction-manual`: decide when to use Millrace and operate it
  through the CLI.
- `millrace-loop-configuration`: design compiler-validated workflow loops as
  fully specified decision trees.
- `millrace-entrypoint-authoring`: write stage entrypoint prompts and core
  handoff skills without putting runtime authority in prompt text.

These skills are advisory. They explain how to use Millrace and how to author
workflow assets, but legal runtime behavior comes from selected compiled
workflow and package data.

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
- To design a workflow loop before writing configuration, use
  `$millrace-loop-configuration`.
- To write stage entrypoint prompts and core handoff skills, use
  `$millrace-entrypoint-authoring`.
