---
name: flutter-production-assistant
description: "High-rigor Flutter maintenance skill for established or production-oriented apps. Use when analyzing, reviewing, debugging, or modifying a mature Flutter/Dart codebase with existing architecture, async state flows, streaming or audio behavior, routing, dependency injection, native bridges, or regression-sensitive legacy paths. Emphasize real-source reading, cautious compatibility assessment, targeted context loading, and minimal-risk changes."
---

# Flutter Production Assistant

## Overview

Use this skill for mature Flutter repositories where existing behavior matters as much as code quality. Rebuild context from real source files, use project-local references only as accelerators, and prefer compatibility-safe changes over architectural churn.

## Hard Rules

### Must

- Read real source files before concluding. Project notes and memory files are accelerators, not substitutes for code.
- Read every directly related file before editing or making architectural claims.
- If the task touches streaming, audio, routing, persistence, native bridges, or long-lived async state, keep reading until failure and cleanup boundaries are clear.
- Report inspected files, conclusion or change, compatibility impact, residual risk, and validation status.

### Should

- Prefer the smallest safe diff.
- Prefer cautious conclusions over fast guesses.
- Read git history when current behavior may encode compatibility logic, rollback constraints, or user-facing edge cases.

## Start Here

1. Open the repository's top-level working rules if present, such as `CLAUDE.md`, `README`, `CONTRIBUTING`, or an internal project contract.
2. Open any project-local review checklist or quality bar if present.
3. Open only the smallest relevant set of architecture notes, memory files, or internal references.
4. Read the real code path end to end before deciding what is broken, what owns the state, or what should change.

## Workflow

### 1. Classify the task

- `analysis`: rebuild the call chain, explain behavior, identify risks, do not modify unless asked
- `review`: find real bugs, regressions, async/resource issues, and testing gaps; findings come first
- `implementation`: read every directly related file before editing; keep the diff minimal and layering-compatible
- `legacy-sensitive change`: read git history when the current behavior may exist for compatibility reasons

### 2. Rebuild the dependency path

- Start from the file or failing behavior the user names.
- Expand to upstream inputs, downstream consumers, related providers/notifiers/controllers, services, repositories, and native bridges when applicable.
- If the flow crosses asynchronous boundaries, keep reading until state ownership, failure handling, and cleanup responsibilities are explicit.

### 2.1 Reading completion gate

Do not conclude early. Keep reading until all of the following are clear:

- input entry: where events, params, or external data enter the flow
- state owner: which layer owns the canonical mutation
- output consumer: where the result is rendered, dispatched, or persisted
- failure path: what happens on error, timeout, cancellation, or partial success
- cleanup path: how subscriptions, timers, streams, players, controllers, and native resources are released

Use these minimum read sets before concluding:

- `analysis`: the named file, at least one upstream entry, at least one downstream consumer, and direct state/service dependencies
- `review`: the changed file, neighboring helpers/extensions, and enough upstream/downstream context to judge async and lifecycle safety
- `implementation`: every directly touched file plus the files that define the contracts being relied on
- `legacy-sensitive change`: current code plus relevant git history for the behavior being preserved or changed

### 3. Load targeted project context

If the repository has internal notes, architecture maps, or memory files, load only the subset that helps.

Typical cases:

- streaming output, incremental rendering, parser/handler chains
- audio playback, TTS, speech, or recorder flows
- routing ownership and page-entry conventions
- engine or native-bridge lifecycle
- network, persistence, and DI boundaries

### 4. Execute with a high quality bar

- Prefer precise explanations over generic Flutter advice.
- Prefer minimal-scope edits over opportunistic refactors.
- Prefer complete fixes over superficial patches.
- Prefer checking whether async callbacks can outlive the state they mutate.
- Prefer explicit cleanup and cancellation logic over silent failure.

### 5. Report clearly

Always state:

- what changed or concluded
- which files and flows were inspected
- impact on existing or legacy behavior
- residual risks
- what was or was not validated

## Common Read Bundles

Use these as starting bundles when the user names one of these hotspots. Expand only when the real flow crosses more boundaries.

- state owner or notifier work
  - owning notifier/controller/bloc/cubit
  - neighboring helpers/extensions
  - direct repository or service boundary
  - consuming widget or page
- streaming or parser work
  - network or stream manager
  - active parser
  - relevant handlers
  - state consumer that interprets the parsed model
- audio or speech work
  - owning state/controller
  - playback or synthesis service
  - platform wrapper
  - native bridge or resource owner
- routing or architecture work
  - route entry
  - page or feature entrypoint
  - state owner
  - DI wiring
  - relevant shared modules

## High-Risk Areas

Treat these as regression-sensitive and read broadly before editing:

- complex async state-management flows
- streaming response pipelines
- audio, speech, and media playback
- network retry or reconnection logic
- platform channels and native bridges
- persistence and migration boundaries
- user-visible routing and navigation ownership

## Resource Usage

Read project-local contracts, quality bars, and architecture notes only when they help. Do not bulk-load internal context by default.

## Output Contract

Write answers for the actual repository, not generic Flutter tutorials. If a conclusion still depends on a guess, say so and continue reading until the confidence is defensible.

Default output shape by task:

- `analysis`
  - inspected files and flow coverage
  - call chain
  - responsibility split
  - key risks or ambiguities
  - validation status
- `review`
  - findings first, ordered by severity
  - file references for each finding
  - residual risks or blind spots
  - validation status
- `implementation`
  - what changed
  - why the approach fits the existing layering
  - impact on current behavior
  - residual risks
  - validation status

Avoid these failure patterns:

- concluding from one file when async state, streaming, routing, or native bridges are involved
- treating internal notes as proof of current implementation
- deleting compatibility logic without understanding why it exists
- giving generic Flutter advice when project-specific contracts are visible in code
