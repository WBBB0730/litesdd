# Verification

Read when proving a task is complete.

## Choose Proof

- UI: screenshots at representative viewport/state combinations
- Motion/workflow: short focused video or frame sequence
- API/backend: request/response samples with secrets redacted
- CLI: command output and exit code
- Data jobs: row counts, invariants, dry-run output
- Manual checks: notes, command output, or screenshots

## Test Harness

Use the project's existing test tools and style. If none exist, create the smallest safe smoke test for the target surface.

Harnesses should start from known state, exercise observable behavior, assert clear pass/fail outcomes, and avoid fixed sleeps when state/event polling is possible.

## Visual Review

Use static review for layout, content, forms, dashboards, documents, responsive states, and non-moving screens.

Use dynamic review for animation, transitions, drag/drop, gestures, streaming, progress, loading-to-ready handoff, and workflow continuity.

Treat major or minor visual issues as blocking unless the user explicitly accepts them.

Store temporary captures under `screenshots/` or another ignored verification directory. Inspect captures against `PLAN.md`; do not only check that files exist.
