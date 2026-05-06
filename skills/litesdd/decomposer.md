# Decomposer

Read when creating `PLAN.md`.

## Do

1. Capture the original request verbatim.
2. Identify target platforms and existing project constraints.
3. List only real risk tasks that should be isolated.
4. Put routine work in **Main Build**.
5. Give every task a concrete **Verify** line.

## Isolate Risks

Use risk tasks for auth, payments, migrations, realtime/concurrency, offline sync, native/device APIs, AI/model integrations, complex interaction/animation, performance-critical paths, and security-sensitive flows.

## `PLAN.md` Shape

```markdown
# App Plan: {Name}

## Product Request
{verbatim request}

## Target Platforms
{platforms}

## Risk Tasks
### 1. {Risk}
- **Why isolated:** ...
- **Approach:** ...
- **Verify:** ...

## Main Build
{routine build scope}

- **Verify:**
  - build/typecheck/test expectations
  - primary user flow expectations
  - UI/data/error/accessibility expectations
  - product-specific checks
```

Omit **Risk Tasks** when no isolated risks are needed.
