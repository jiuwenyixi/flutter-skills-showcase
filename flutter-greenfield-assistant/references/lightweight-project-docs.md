# Lightweight Project Docs

Use this file when deciding whether a new Flutter project should add project-local docs to help future work.

## When lightweight docs are worth it

Add small project docs when at least one of these is true:

- the same architectural explanation has already been rediscovered multiple times
- multiple contributors are touching the repo
- feature work keeps drifting because boundaries are still implicit
- AI-assisted work is recurring and needs a stable contract

Do not add docs just because the repo is new. Add them when they reduce repeated confusion.

## Good lightweight docs

### `docs/ai/project-contract.md`

Keep it short. Capture:

- language and communication norms
- validation expectations
- dependency direction
- edit strategy
- review priorities

This is the best first doc when the repo has recurring work but still limited structure.

### `docs/ai/architecture-map.md`

Capture:

- app entrypoints
- route registration
- state owners
- network boundaries
- platform boundaries
- major shared modules

This is useful once the project has two or more meaningful feature paths.

### `docs/ai/quality-bar.md`

Capture:

- async and lifecycle checks
- state-management checks
- validation expectations
- review focus

This helps once the team wants more consistent code review outcomes.

## What not to do

- Do not create a large architecture manifesto for a repo that still has one feature.
- Do not document hypothetical layers that are not present in code.
- Do not create a process document that no future task will actually open.
- Do not duplicate README content unless the AI-facing version needs different execution guidance.

## Size guidance

- `project-contract.md`: usually 30 to 80 lines
- `architecture-map.md`: usually 40 to 120 lines
- `quality-bar.md`: usually 20 to 60 lines

If a file grows much larger, split reference details out instead of bloating the main contract.
