# Repo Signals

Use this file when a new Flutter repository does not yet have strong local conventions and you need to infer them from code and config.

## Read order

Start with the smallest set that answers the task:

1. `pubspec.yaml`
2. `analysis_options.yaml` and lint packages
3. workspace config such as `melos.yaml`, if present
4. app entrypoints such as `lib/main.dart`, `app.dart`, bootstrap, flavor, or environment setup
5. router and navigation entry files
6. state-management setup and first real consumers
7. DI, service locator, or dependency wiring
8. network client, API layer, and mapping boundary
9. platform channel wrappers and native bridge files
10. tests, snapshots, golden baselines, or CI checks that reveal expected validation level

## What to infer from each signal

### `pubspec.yaml`

Infer:

- state-management stack
- navigation stack
- DI approach
- networking stack
- code-generation usage
- testing baseline
- monorepo vs single-package shape

Do not propose patterns that fight the installed stack unless the user explicitly asks.

### Lints and analysis config

Infer:

- null-safety strictness
- style expectations
- generated-code exclusions
- warning tolerance level

Follow the repo's lint posture instead of importing your own style preferences.

### Entrypoints and router

Infer:

- app bootstrap sequence
- environment selection
- route ownership
- where feature registration happens

This tells you where a new feature should attach.

### State-management setup

Infer:

- who owns mutation
- who owns side effects
- how UI listens to state
- how async cancellation and disposal are handled

If there is one clear state owner already, keep using it.

### Network and mapping boundary

Infer:

- whether DTO/domain/UI models are separated
- where error translation lives
- whether repositories are real boundaries or thin pass-throughs

Only add model layers that the repo already benefits from.

### Platform bridge

Infer:

- where Dart stops and native begins
- who owns permissions, lifecycle, and callback cleanup
- whether business logic is incorrectly leaking into bridge code

Keep bridges thin whenever possible.

## Practical decision rules

- If the repo already has a pattern in two or more real features, treat it as a convention.
- If the repo has only one incomplete example, copy its intent but do not overfit to its rough edges.
- If there is no pattern, choose the smallest structure that keeps the next feature easy to add.
- If a proposal adds indirection without clarifying ownership, it is probably too early.
