---
name: millrace-loop-configuration
description: Public Millrace loop configuration guide for designing compiler-validated workflow loops as fully specified decision trees. Use when an agent needs to create, revise, validate, package, or review Millrace workflow configuration, including planes, stages, queue families, terminal outcomes/actions, waits, approvals, runner bindings, assets, recovery paths, and package-selected authority.
---

# Millrace Loop Configuration

## Core Rule

Design the workflow before writing loop files or entrypoint prompts. A Millrace
loop is a compiler-validated decision tree that the runtime executes as a
governed multi-step workflow. If a transition, terminal outcome, approval,
wait, recovery path, or package asset is not declared in selected workflow
data, it is not runtime authority.

## Context Gate

Before authoring a loop, ask enough targeted questions to fill these fields:

1. What work enters the loop, and from what operator/source?
2. What artifact proves each unit of work is complete?
3. Which planes are needed, and what does each plane own?
4. Which stage runs in each plane?
5. What input payload does each stage receive?
6. What decisions can each stage make?
7. What terminal markers can each stage return?
8. What happens after every terminal marker?
9. What retries, waits, approvals, quarantines, or interventions are required?
10. What runner/capability boundaries apply?
11. What entrypoint prompts and core stage skills are required assets?
12. What tests or proof pack define success?

If the answers are unclear, ask the user instead of inventing missing
authority.

## Plane Model

A plane is workflow-defined data. One agent operates per plane during a
selected loop run. Plane names are not built-in runtime roles; choose names
that match the workflow's actual authority split.

Good plane boundaries are based on ownership:

- intake and work shaping;
- implementation or execution;
- review and closure;
- research, synthesis, policy, vendor selection, or other domain-specific
  responsibilities.

For details, read `references/planes-and-compilation.md`.

## Authoring Sequence

1. Draft the workflow as a decision tree in plain language.
2. Convert each decision point into a stage, terminal marker, or runtime wait.
3. Declare queue families and payload schemas for every handoff.
4. Declare terminal outcomes/actions for every branch.
5. Declare recovery behavior for blocked or invalid work.
6. Declare runner bindings, capability policy refs, approval policies, and
   package assets.
7. Write entrypoint prompts and core stage skills only after the graph and
   handoffs are known.
8. Compile/validate and iterate from compiler diagnostics.

For a reusable worksheet, read `references/decision-tree-design.md`.

If the active runtime schema or compiler surface is not available, stop at a
decision-tree specification and mark exact config syntax as unresolved. Do not
invent config fields that the compiler has not accepted.

## Boundary Checklist

- Workflow data owns graph shape, queue families, stage kinds, terminal
  outcomes/actions, waits, approvals, and recovery paths.
- Package assets own prompt/skill text and examples.
- The compiler owns validation, default expansion, package asset resolution,
  and selected plan fingerprinting.
- The runtime owns executing the admitted selected plan.
- Prompt text and runner output can report decisions, but cannot make a route
  legal by themselves.

## Reference Map

- `references/decision-tree-design.md`: worksheet for turning user intent into
  a complete workflow decision tree.
- `references/planes-and-compilation.md`: plane/stage/package authority
  boundaries and compiler validation expectations.
