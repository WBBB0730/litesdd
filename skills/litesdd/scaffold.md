# Scaffold

Read when creating/updating architecture, project skeleton, screens, routes, modules, commands, workers, schemas, or `STRUCTURE.md`.

## Rules

- Inspect existing project conventions before creating files.
- Preserve version-sensitive config unless migration is requested.
- Create only the files the chosen stack needs.
- Stubs must compile/load and make ownership clear.
- Do not implement full behavior here unless the task is tiny.

## Visual Targets

For visual products, record platform, viewport, primary workflow, visible layout, states, interaction expectations, and any user-provided screenshots/design references.

## `STRUCTURE.md` Shape

```markdown
# {Project Name}

## Stack
| Layer | Choice | Notes |

## Entry Points
| Entry | File | Purpose |

## Routes / Screens / Commands
### {Name}
- **File:** ...
- **Purpose:** ...
- **Uses:** ...

## Modules
### {Name}
- **File:** ...
- **Responsibilities:** ...
- **Called by:** ...

## State and Data
- ...

## Integration Map
- ...

## Build Order
1. ...
```

Include only sections that fit the project.

## Output Shape

For each screen, route, module, command, or generated file, define path, purpose, inputs/outputs, state or data ownership, dependencies, and verification path.

UI involving data should include loading, empty, error, and ready states. Preserve responsive behavior and accessibility labels/focus expectations. Non-UI modules should document public API, side effects, expected errors, callers, and test fixtures.
