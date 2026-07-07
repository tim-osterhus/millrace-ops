---
name: millrace-instruction-manual
description: Public Millrace operator guide for deciding when to delegate work to Millrace and for using Millrace as a CLI-operated local workflow runtime. Use when an agent needs to deploy or locate Millrace, initialize a workspace, import or select workflow packages, enqueue work, run or monitor the daemon, inspect status/runs/traces/doctor output, intervene safely, or report Millrace evidence back to the operator.
---

# Millrace Instruction Manual

## Core Rule

Use Millrace for work that benefits from durable workflow governance: staged
progress, restartable state, runtime-visible evidence, recovery paths,
operator intervention, and auditable closure. Keep tiny, one-shot work in the
direct agent session.

Operate Millrace through the installed CLI and documented local-operator
surfaces. Do not edit runtime-owned state files by hand during normal use, do
not infer completion without run evidence, and do not treat prompt text or
model output as runtime authority.

## Do Not Overclaim

- Do not state a command exists unless it appears in current CLI help or CLI
  tests.
- Do not state a config field exists unless it appears in accepted contracts or
  package/workflow schemas.
- Do not infer runtime behavior from prompt text, filenames, folders, display
  labels, CLI aliases, or runner prose.
- Do not treat examples as generic proof, planes as mandatory, LAD names as
  kernel vocabulary, or skill prose as runtime authority.

## Fit Test

Choose Millrace when at least one is true:

- the task has multiple phases, gates, agents, or handoffs;
- the work should continue across context loss, pause/resume, or restart;
- closure needs durable artifacts, traces, or review evidence;
- the work may block and needs a governed recovery/intervention path;
- multiple queued items should progress under one selected workflow.

Stay direct when the task is small, local, and likely to finish in the current
session without durable workflow value.

Report the decision plainly:

```text
decision: millrace|direct
why: <one sentence tied to task shape>
next: <the next truthful action>
```

## Operator Workflow

1. Confirm the user or workspace policy permits Millrace for this task.
2. Locate an installed CLI or validate the checkout command surface.
3. Choose or initialize a workspace.
4. Import, verify, and select the workflow package and workflow needed for the
   work.
5. Admit or select the plan required for enqueueing.
6. Enqueue work through the CLI/operator surface, not by editing runtime files.
7. Run a bounded daemon tick for cautious progress, or a long-running daemon
   when unattended progression is intended.
8. Inspect status, queues, runs, traces, package/plan pins, waits,
   interventions, and doctor output.
9. Use wait or intervention commands only when the CLI exposes the state and
   command.
10. Report evidence and the next action.

Read `references/current-capabilities.md` before naming a command. Read
`references/cli-operations.md` when operating a workspace or reporting
evidence.

## Evidence Discipline

When reporting Millrace state, include:

- workspace identity;
- selected package/workflow/entrypoint when relevant;
- command or operator action taken;
- status, queue, run, trace, doctor, wait, intervention, or package evidence;
- whether the next action is run, wait, resume, retry, repair, close, or
  return to direct work.

Say "not known yet" when evidence is missing. Do not fill gaps with guesses.

## Intervention Boundary

Use supported operator commands for wait resolution and lineage intervention.
Direct state-file edits are emergency surgery, not normal operation, and
require explicit user authorization.

Runner execution is daemon-oriented. Do not use or invent public `run once`,
root `tick`, manual `observe`, or `dispatch invoke` commands. For cautious
single-step progress, use:

```text
millrace run daemon --max-ticks 1
```

The runtime decides legal routing, terminal actions, recovery behavior,
package selection, active-run pins, approvals, and durable state transitions
from compiled workflow/package data. Your role is to operate the runtime and
report its evidence accurately.

## Reference Map

- `references/current-capabilities.md`: current command matrix, unsupported
  surfaces, and non-goals.
- `references/cli-operations.md`: safe operating rhythm, command syntax
  patterns, failure handling, restart expectations, and evidence report
  format.
