---
name: flutter-greenfield-assistant
description: "Use when building, planning, reviewing, or debugging a new or early-stage Flutter/Dart project before strong repo conventions exist, especially for requests such as setting up project structure, adding the first few features, choosing or refining state management, routing, DI, networking, platform-channel boundaries, feature folder layout, or deciding whether shared abstractions or lightweight project docs are justified. Helps Codex infer architecture from real repo signals such as `pubspec.yaml`, `analysis_options.yaml`, entrypoints, routing, state ownership, and platform bridges; keep feature work aligned with the current structure; and avoid premature abstraction."
---

# Flutter Greenfield Assistant

## Overview

Use this skill for new Flutter repositories where the architecture is still forming and the team wants clean growth without unnecessary ceremony. Rebuild context from repo signals first, deliver features in small vertical slices, and only add structure when it will clearly reduce future repeated work.

## Core Rules

### Must

- Read real repo signals before proposing structure or naming conventions.
- Follow existing conventions when they are visible in code or config.
- If conventions are missing, introduce the smallest stable rule that solves the current repeated problem.
- Read enough code to identify input entry, state owner, output consumer, failure path, and cleanup path before concluding.
- Always report inspected files, architectural impact, residual risk, and validation status.

### Should

- Prefer one obvious state owner per screen or flow.
- Prefer feature-local code over shared abstractions until there is a second real use case.
- Prefer explicit dependency direction over convenience imports or global reach-through.
- Prefer lightweight project docs only when repeated work would otherwise re-discover the same rules.

## Workflow

### 1. Classify the task

- `bootstrap`: establish or refine app structure, tooling, or first feature boundaries
- `feature`: add or extend user-facing functionality with minimal architecture drift
- `bugfix`: find the real owner of the broken state or async path, then fix the smallest correct boundary
- `refactor`: improve structure without inventing a new architecture unless the current one is already failing
- `review`: find maintainability, async, lifecycle, and layering problems before they harden into project debt

### 2. Read repo signals first

Start with the smallest set of files that reveal how this project wants to work.

Always inspect the relevant subset of:

- `pubspec.yaml`
- `analysis_options.yaml` and lint config
- `melos.yaml` or workspace config, if present
- app entrypoints such as `lib/main.dart`, `app.dart`, or bootstrap files
- router or navigation entry files
- state-management entry files such as providers, notifiers, blocs, cubits, or controllers
- DI or service-locator setup
- network client, API layer, and model mapping boundaries
- platform channel wrappers and native bridge files when platform work is involved
- `README`, `CONTRIBUTING`, or repo-local docs if they contain real working rules

If the repo already exposes a stable contract, follow it. If it does not, infer a working contract from code and config rather than guessing from generic Flutter habits.

### 3. Reading completion gate

Do not conclude early. Keep reading until all of the following are clear for the current task:

- input entry: where events, params, or external data enter the flow
- state owner: which layer owns the canonical mutation
- output consumer: where the result is rendered, dispatched, or persisted
- failure path: what happens on error, timeout, cancellation, or partial success
- cleanup path: how controllers, subscriptions, timers, streams, and platform resources are released

Use these minimum read sets:

- `bootstrap`: repo signals plus every file that defines the proposed structure boundary
- `feature`: the entry widget/page, the state owner, the service or repository boundary, and the consumer path
- `bugfix`: the failing file, the upstream trigger, the downstream consumer, and the resource/lifecycle owner
- `refactor`: all directly touched files plus the files that define their contract
- `review`: enough upstream and downstream context to judge async safety, state ownership, and dependency direction

### 4. Apply development-stage defaults

- Prefer vertical slices over speculative frameworks.
- Prefer clear feature boundaries over deep shared-base hierarchies.
- Add helpers, mixins, base classes, or managers only when they remove repeated semantics, not just repeated syntax.
- Keep DTO, domain model, and UI model boundaries explicit once networking or persistence appears.
- Keep platform bridges thin; do not bury product logic in method-channel glue.
- Add tests where the project already has a testing pattern or where the changed behavior is likely to regress.
- When the project is still small, optimize first for clarity and changeability; optimize for extensibility only when the next extension is already visible.

### 5. Introduce lightweight project docs only when justified

If repeated work keeps rediscovering the same rules, it is worth creating small project-local references. If not, avoid adding process weight.

Useful lightweight docs:

- `docs/ai/project-contract.md`: coding and review rules that this repo actually follows
- `docs/ai/architecture-map.md`: entrypoints, routing, state owners, data boundaries, platform boundaries
- `docs/ai/quality-bar.md`: checklist for async safety, lifecycle, validation, and code review expectations

Open `references/lightweight-project-docs.md` when deciding whether these docs would help.

## Common Read Bundles

Use these as practical starting bundles. Expand only when the real flow crosses more boundaries.

- screen or feature work
  - route entry
  - page or screen widget
  - state owner
  - service or repository
  - shared theme or design-system dependency when UI consistency matters
- state-management work
  - consumer widget
  - provider/notifier/bloc/cubit/controller
  - side-effect owner
  - data source or repository
- networking work
  - API client
  - request/response models
  - mapper or transformation layer
  - state owner that consumes the result
- platform integration work
  - Dart wrapper
  - feature caller
  - iOS/Android bridge
  - lifecycle or permission owner
- app bootstrap or architecture work
  - `pubspec.yaml`
  - lints
  - entrypoint
  - router
  - DI setup
  - first real feature path

## References

Open only what helps:

- `references/repo-signals.md`
- `references/lightweight-project-docs.md`

## Output Contract

Write answers for the actual repository, not for generic Flutter tutorials.

Always state:

- what was inspected
- what changed or what conclusion was reached
- what architectural rule was followed or introduced
- residual risks
- validation status

Default output shape by task:

- `bootstrap`
  - repo signals
  - proposed structure or rule
  - why it fits this repo
  - risks of over- or under-structuring
- `feature`
  - files and path inspected
  - chosen implementation boundary
  - architectural impact
  - validation and residual risk
- `bugfix`
  - root cause
  - fix boundary
  - regression risks
  - validation
- `review`
  - findings first
  - file references
  - residual blind spots
  - validation status

Avoid these failure patterns:

- inventing architecture before reading repo signals
- applying generic clean-architecture templates to a repo that has not earned them
- extracting shared helpers on first use
- letting feature work bypass the current state owner because it feels faster
- creating heavyweight docs for one-off tasks with no repeated payoff
