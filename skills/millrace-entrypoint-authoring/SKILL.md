---
name: millrace-entrypoint-authoring
description: Public Millrace entrypoint and stage-core skill authoring guide. Use when an agent needs to write, edit, or review Millrace stage entrypoint prompts, core entrypoint skills, terminal marker instructions, structured artifact schemas, handoff formats, validation checklists, or prompt/skill package assets for a compiler-validated workflow.
---

# Millrace Entrypoint Authoring

## Core Rule

Entrypoints are prompt files. A stage runner receives an instruction like:

```text
Open [relative/path/to/entrypoint.md] and follow instructions.
```

The entrypoint prompt tells the stage agent how to act. It does not create
runtime authority. Runtime legality still comes from selected compiled
workflow/package data.

## Required Two-Layer Pattern

Use two assets by default for every stage:

1. Entrypoint prompt:
   - stage role and scope;
   - what input to read;
   - execution procedure;
   - completion definition;
   - terminal marker protocol.
2. Core entrypoint skill:
   - structured artifact schemas;
   - handoff formats;
   - examples;
   - validation checklist;
   - completion criteria.

A prompt-only exception is allowed only for a deliberately trivial stage whose
artifact and handoff contract are fully declared elsewhere. Do not copy old
prompt structure just because an earlier workflow used it. Keep the stage
behavior, then re-author the asset split around structured handoff.

## Entrypoint Prompt Contents

Every entrypoint prompt should include:

- a short role statement;
- the stage's authority boundary;
- required inputs and where to read them from the dispatch payload;
- ordered work procedure;
- output artifact names or references;
- terminal markers and the condition for each marker;
- instruction to stop and report `BLOCKED` when required inputs are missing or
  the stage cannot continue safely.

Read `references/entrypoint-prompt-pattern.md` for a template.

## Core Skill Contents

Every core entrypoint skill should include:

- exact artifact schema, including required and optional fields;
- handoff format expected by the next stage or runtime;
- examples of valid and invalid artifacts;
- validation checklist;
- completion criteria tied to the selected workflow's definition of done;
- instructions for preserving evidence and citing assumptions.

Read `references/core-entrypoint-skill-pattern.md` and
`references/artifact-handoff-patterns.md` before writing a core stage skill.

## Terminal Marker Boundary

Terminal markers are protocol tokens displayed by the agent. They are legal
only when the selected workflow declares them for that stage. A prompt may tell
an agent when to return `WORK_COMPLETE`, `BLOCKED`, `NEEDS_REVIEW`, or another
workflow-specific marker, but it must not claim what route, retry, wait,
approval, or closure that marker causes.

Read `references/terminal-markers-and-runtime-authority.md` before adding or
reviewing terminal-marker text.

## Review Checklist

- The entrypoint prompt is concise enough for the stage runner to follow.
- The core skill carries structured schemas and handoff details.
- The prompt tells the agent how to select terminal markers, not what runtime
  effects those markers cause.
- No prompt or skill text claims queue movement, route legality, retry counts,
  approval, package import, capability grant, or state mutation authority.
- Artifacts contain enough structured information for the next stage to verify
  completeness.
- The asset paths are package-relative and stable.

## Reference Map

- `references/entrypoint-prompt-pattern.md`: prompt template and review rules.
- `references/core-entrypoint-skill-pattern.md`: core stage skill template.
- `references/artifact-handoff-patterns.md`: structured artifact and handoff
  patterns.
- `references/terminal-markers-and-runtime-authority.md`: marker wording and
  runtime-authority boundary.
