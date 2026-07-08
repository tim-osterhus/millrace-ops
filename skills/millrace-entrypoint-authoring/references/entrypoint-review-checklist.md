# Entrypoint Review Checklist

Use this checklist before approving entrypoint prompts or core stage skills for
package selection.

## Prompt Checklist

- Contains `Role`, `Scope`, `Inputs from dispatch`, `Readable assets`,
  `Writable artifacts`, `Required evidence`,
  `Legal terminal markers rendered by runtime`, `Forbidden claims`,
  `How to return evidence`, and `When to stop`.
- Reads only dispatch-provided context and selected readable assets.
- Names exactly one legal marker per completion path.
- Stops with `BLOCKED` when required input is missing, contradictory, or unsafe.
- Avoids long schemas that belong in the core stage skill.
- Does not claim runtime aftermath from marker text.

## Core Skill Checklist

- Defines exact artifact schema with required and optional fields.
- Defines handoff format for the next stage or runtime evidence.
- Includes at least one valid example and at least one invalid pattern.
- Includes validation checklist and completion criteria.
- Preserves evidence, assumptions, and source work/run IDs.
- Does not add fields unsupported by accepted workflow/package schemas.

## Package Asset Checklist

- Asset path is package-relative and stable.
- Asset kind matches its role: `entrypoint_prompt`, `stage_skill`, `schema`,
  `example`, or another accepted kind.
- Selected asset ID and content digest are declared.
- Optional examples are labeled as examples, not selected behavior.
- Prompt/core skill pair names align with the selected stage.
- Package assets do not contain API keys, OAuth tokens, local credential paths,
  provider secrets, or adapter config secrets.

## Authority Lint

Flag and revise text that says a prompt, skill, example, filename, display
label, or marker by itself:

- routes work;
- moves queues;
- changes durable state;
- enables capabilities;
- authorizes effects;
- selects packages;
- closes or retries work;
- creates hidden terminal actions.
- embeds adapter config secrets or other local credentials.

The safe replacement is: "Return `<MARKER>` when <observable condition> and
include <evidence>." Let selected workflow data define the aftermath.
Adapter config is local operator config, not package authority.
