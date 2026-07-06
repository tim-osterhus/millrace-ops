# CLI Operations

Use this reference when operating Millrace from the command line or reporting
runtime evidence.

## Safe Operating Rhythm

1. Confirm Millrace is the right execution path.
2. Choose the workspace.
3. Inspect package/workflow selection.
4. Validate the selected workflow package and compiled plan.
5. Enqueue work through the supported operator command.
6. Run one bounded daemon tick for cautious progress.
7. Inspect status, queues, runs, traces, waits, approvals, and doctor output.
8. Continue, pause, retry, resolve, or intervene through supported commands.
9. Report only what runtime evidence supports.

## Command Families

Exact flags may vary by install surface. Treat these as illustrative
command-family shapes, then use `millrace --help` or command-specific help to
confirm exact spelling:

```text
millrace --help
millrace workspace init <workspace>
millrace package import <source>
millrace package list
millrace package inspect <package>
millrace package verify <package>
millrace workflow select <package> <workflow> [entrypoint]
millrace workflow validate
millrace queue enqueue <family> --prompt <text-or-file>
millrace run daemon --workspace <workspace>
millrace status --workspace <workspace>
millrace queue list --workspace <workspace>
millrace runs list --workspace <workspace>
millrace runs show <run-id> --workspace <workspace>
millrace runs trace <run-id> --workspace <workspace>
millrace approvals list --workspace <workspace>
millrace waits list --workspace <workspace>
millrace control pause|resume|stop --workspace <workspace>
millrace doctor --workspace <workspace>
```

Do not copy an illustrative command into an automation without confirming the
installed CLI's exact command and flag spelling.

## Evidence Report

Use this compact format:

```text
workspace: <workspace>
selected_workflow: <package>/<workflow>/<entrypoint or default>
action_taken: <command or operator action>
evidence:
- status: <observed state>
- queue: <ready/active/blocked/closed counts or relevant item>
- runs: <run ids and state>
- trace: <notable transition or absence>
- doctor: <healthy|issues>
next: <run|wait|pause|resume|retry|repair|close|direct work>
confidence: <what evidence supports this>
```

If a value is not known, say so. Do not infer hidden progress.

## Direct-State Boundary

Runtime-owned workspace state is not an editing surface. Use direct state-file
edits only when the operator explicitly asks for low-level repair after normal
operator commands are considered.
