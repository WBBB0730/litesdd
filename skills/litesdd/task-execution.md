# Task Execution

Read before implementing tasks from `PLAN.md`.

## Loop

1. Plan the concrete approach for the current task.
2. Edit the smallest coherent set of files.
3. Run local build/typecheck/lint/test scripts that apply.
4. Run the app/service/tool enough to exercise the task.
5. Capture proof: test output, screenshots, logs, responses, or verification notes.
6. Verify against the task's **Verify** line.
7. Update `PLAN.md` and `MEMORY.md`.
8. Commit only when the repo exists and the change is coherent.

Use `verification.md` whenever proof needs screenshots, logs, request/response samples, visual review, or a focused smoke test.

## Stop and Replan

Replan when the same fix repeats without convergence, a toolchain assumption is wrong, a dependency is missing, or verification shows the approach cannot satisfy the requirement.

## Keep Clean

Respect local conventions, avoid unrelated refactors, protect secrets, and do not overwrite unrelated user changes.

## Common Pitfalls

- Patch source-of-truth files, not generated outputs.
- Do not mix dependency managers unless starting fresh.
- Remember client/server/runtime API boundaries.
- Give async work cancellation, loading, error, and retry behavior.
- Verify responsive layout, long text, empty/error states, and accessibility.
- Treat cache invalidation and data persistence as part of the feature.
