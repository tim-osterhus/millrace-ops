# Planes And Compilation

Use this reference when choosing planes, stages, and selected workflow
authority.

## Planes

A plane is a workflow-defined operating lane. One agent operates per plane in a
selected loop run. Planes are useful when the workflow needs different agent
responsibilities, not because a fixed set of plane names is required.

Examples of plane responsibilities:

- management and intake shaping;
- implementation or execution;
- review and closure;
- research and synthesis;
- policy or compliance evaluation;
- vendor or option selection.

## Stages

A stage belongs to a plane and has:

- a stable stage kind ID;
- input queue families;
- output queue families;
- allowed terminal markers;
- runner binding;
- entrypoint prompt asset;
- optional core stage skill assets.

Stage prompts can instruct the agent. They cannot make a terminal marker legal
or select a runtime route.

## Compiler-Owned Checks

The compiler should reject workflows when:

- IDs are blank, duplicate, malformed, or ambiguous;
- a stage references an unknown plane, queue family, runner, asset, or marker;
- a graph route has no legal target;
- a terminal action references undeclared behavior;
- package assets are missing or unpinned;
- hidden defaults would be needed for the workflow to run.

## Selected Authority

Selected compiled workflow data should include the exact authority the runtime
needs:

- workflow identity and entrypoint;
- graph nodes and routes;
- plane and stage declarations;
- queue families and payload schemas;
- terminal outcomes and actions;
- waits, approvals, recovery, and intervention options;
- runner bindings and capability policy refs;
- selected package and asset pins.

Unselected workflows, unused package assets, source provenance, display text,
and prompt prose do not create selected runtime authority.
