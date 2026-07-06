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

Operate Millrace through the CLI and documented operator surfaces. Do not edit
runtime-owned state files by hand during normal use, do not infer completion
without run evidence, and do not treat prompt text or model output as runtime
authority.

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
2. Locate or install the Millrace CLI package.
3. Choose or initialize a workspace.
4. Import, verify, and select the workflow package and workflow needed for the
   work.
5. Enqueue work through the CLI/operator surface, not by editing runtime files.
6. Run a bounded daemon tick for cautious progress, or a long-running daemon
   when unattended progression is intended.
7. Inspect status, queues, runs, traces, package/plan pins, and doctor output.
8. Use pause, resume, retry, approval, wait, or intervention commands when the
   runtime exposes those states.
9. Report evidence and the next action.

For command families and evidence reporting, read
`references/cli-operations.md`.

## Evidence Discipline

When reporting Millrace state, include:

- workspace identity;
- selected package/workflow/entrypoint when relevant;
- command or operator action taken;
- status, queue, run, trace, doctor, approval, wait, or package evidence;
- whether the next action is run, wait, pause, resume, retry, repair, close, or
  return to direct work.

Say "not known yet" when evidence is missing. Do not fill gaps with guesses.

## Intervention Boundary

Use supported operator commands for pause, resume, stop, retry, approval,
quarantine release, wait resolution, and incident handling. Direct state-file
edits are emergency surgery, not normal operation, and require explicit user
authorization.

The runtime decides legal routing, terminal actions, recovery behavior,
package selection, active-run pins, approvals, and durable state transitions
from compiled workflow/package data. Your role is to operate the runtime and
report its evidence accurately.

## Reference Map

- `references/cli-operations.md`: command families, safe operating rhythm, and
  evidence report format.
