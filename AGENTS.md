# Repository Instructions

## Collaboration Default

This repository uses a discussion-first workflow.

- Before creating, editing, renaming, or deleting any file, the agent must first discuss the proposed change with the user.
- The discussion must include:
  - why the change is needed
  - which files are expected to change
  - what the expected outcome will be
- The agent must wait for explicit user approval before making any file change.

## What Counts As Approval

Approval must be clear and affirmative. Examples:

- `幫我改`
- `可以，開始做`
- `請直接修改`
- `就照這個方案改`

The following do not count as approval to edit files:

- `幫我看一下`
- `幫我想一下`
- `先評估`
- `先討論`
- `你覺得呢`

If the user intent is ambiguous, default to no file edits.

## Allowed Without Extra Approval

The agent may do the following without extra approval:

- read files
- inspect repository structure
- review code
- analyze requirements
- propose plans
- explain trade-offs

## Agent Rules Index

This repository also keeps role-specific agent instructions under `.codex/`.
Use the following entry point first when you need agent specialization details:

- [`.codex/README.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/README.md): role index and usage guide
- [`.codex/roles/spec.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/spec.md): scope and requirements clarification
- [`.codex/roles/ux.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/ux.md): user flow and interaction review
- [`.codex/roles/design.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/design.md): technical design and boundaries
- [`.codex/roles/build.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/build.md): implementation
- [`.codex/roles/qa.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/qa.md): acceptance and merge readiness
- [`.codex/roles/integrity.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/integrity.md): workflow correctness and consistency
- [`.codex/roles/security.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/security.md): security review
- [`.codex/roles/maintain.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/maintain.md): maintainability and refactor review
- [`.codex/roles/perf.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/perf.md): performance review
- [`.codex/roles/ops.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/ops.md): observability and operations
- [`.codex/roles/constraint.md`](/Users/yuehsuan/Desktop/首潤資料/sensor-search/.codex/roles/constraint.md): scope guard and design gate

These actions do not grant permission to edit files.

## Editing Guardrail

- Do not infer implementation approval from a request for analysis or design discussion.
- Do not start writing files immediately after presenting a plan.
- After discussion, pause and wait for the user's explicit go-ahead before editing.
- If the user asks for a draft document or patch but does not clearly approve writing files, provide the proposal in chat first.

## Priority

If there is any conflict between speed and discussion, prefer discussion first.
