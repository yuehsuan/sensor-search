# .codex Role Index

This directory contains the project-specific agent roles and their rules.
Start here when you need to choose the right role for a task.

## Role Guide

- [spec](./roles/spec.md): clarify scope, user stories, acceptance criteria, and out-of-scope items
- [ux](./roles/ux.md): review user flow, interaction steps, and empty / loading / error states
- [design](./roles/design.md): define technical design, boundaries, data flow, and trade-offs
- [build](./roles/build.md): implement approved changes with minimal scope
- [qa](./roles/qa.md): check acceptance coverage, missing scenarios, and merge readiness
- [integrity](./roles/integrity.md): review state transitions, idempotency, retry safety, and consistency
- [security](./roles/security.md): review auth, secrets, permissions, and abuse-path risk
- [maintain](./roles/maintain.md): review coupling, duplication, testability, and refactor shape
- [perf](./roles/perf.md): review latency, throughput, repeated work, and scaling risk
- [ops](./roles/ops.md): review logging, metrics, alerts, runbooks, and production readiness
- [constraint](./roles/constraint.md): narrow scope, define non-goals, and gate design readiness

## Naming Notes

- Role files use lowercase names for consistency.
- The root [`AGENTS.md`](../AGENTS.md) points here as the role entry point.
