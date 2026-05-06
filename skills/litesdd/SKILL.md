---
name: litesdd
description: |
  Keep application work organized through lightweight state documents. Use when an Agent should read and update PLAN.md, STRUCTURE.md, MEMORY.md, and verification notes while planning, changing architecture, implementing tasks, or proving completion.
---

# litesdd

Use this skill to keep project documentation current while doing app work. It defines which Markdown files to read before each flow and which state files to update when facts change.

## Runtime Files

| File | Read when |
|------|-----------|
| `decomposer.md` | Turning a product request into `PLAN.md` |
| `scaffold.md` | Creating or updating architecture and `STRUCTURE.md` |
| `task-execution.md` | Implementing tasks from `PLAN.md` |
| `verification.md` | Proving behavior, UI, logs, tests, or flows satisfy requirements |

## Read Rules

Before starting a flow, read its flow file and any existing state file it names:

- Planning or changing scope -> read `decomposer.md` and current `PLAN.md`
- Architecture, screens, modules, or ownership changes -> read `scaffold.md` and current `STRUCTURE.md`
- Implementation -> read `task-execution.md`, current `PLAN.md`, and relevant `STRUCTURE.md`
- Verification -> read `verification.md`, current `PLAN.md`, and any existing verification notes
- Repeating an investigation or revisiting a decision -> read `MEMORY.md`

When unsure whether a document is relevant, read it before acting.

## Update Rules

Update state documents as soon as the underlying fact changes:

- `PLAN.md` — scope, tasks, risk tasks, task status, or verification criteria change
- `STRUCTURE.md` — architecture, entry points, modules, ownership, data/state, or interfaces change
- `MEMORY.md` — decisions, discoveries, constraints, blockers, useful commands, or follow-ups appear
- `verification.md` — criteria, evidence, results, skipped checks, or gaps change

Keep notes concise, current, and useful for another agent to resume from.

## Flow

1. Resume from `PLAN.md`, `STRUCTURE.md`, and `MEMORY.md` if they already exist.
2. Otherwise read `decomposer.md`, then create `PLAN.md`.
3. Read `scaffold.md` when architecture, screens, modules, or project skeleton work is needed, then create/update `STRUCTURE.md`.
4. Execute with `task-execution.md`.
5. Read `verification.md` when proving completion.

For library, framework, SDK, API, CLI, or cloud-service details, fetch current docs before relying on memory.
