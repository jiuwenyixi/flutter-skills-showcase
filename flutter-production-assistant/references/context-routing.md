# Context Routing

Use this reference when a mature Flutter repository has internal notes, architecture docs, or memory files and you need to decide what to load.

## Principle

Treat project notes as accelerators, not as the source of truth. Re-read real source files before making claims about the current implementation.

## Read selection guide

### Architecture and dependency direction

Read architecture maps or overview docs when you need to decide:

- which layer should own a change
- allowed dependency direction
- startup, routing, or module boundaries

### Streaming, parsing, or incremental output flows

Read streaming or parser notes when the task involves:

- stream managers
- parser and handler chains
- reconnection logic
- incremental rendering behavior

### Audio, speech, or media flows

Read audio or speech notes when the task involves:

- playback state machines
- speech synthesis or recognition
- append or incremental media protocols
- native player callback paths
- session isolation and cleanup

### Native bridges and engine lifecycle

Read bridge or platform notes when the task involves:

- platform channels
- shared engines
- lifecycle ownership
- cross-platform data sync

### Routing, UI ownership, and rendering

Read UI notes when the task involves:

- route-builder patterns
- page ownership
- rendering packages
- theme or design-system behavior

## Rules

- Load the smallest useful set of notes.
- If notes conflict with code, trust the code and call out the mismatch.
- Do not bulk-load every internal document by default.
