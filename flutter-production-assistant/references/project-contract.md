# Project Contract

This file mirrors stable execution rules for a mature Flutter repository. Treat it as mandatory behavior whenever this skill is used.

## Language

- Reply in simplified Chinese by default.
- Keep code, commands, paths, logs, and API field names in original form.
- Explain problems, plans, and changes in Chinese unless the user asks otherwise.

## Core Priorities

- Put stability first.
- When a change may affect an old flow, compatibility path, or historical behavior, evaluate that impact before editing.
- Avoid changes that create unnecessary regression-test cost, performance regressions, or hidden side effects.

## Context Building

- Read all directly related files before changing code.
- Do not stop at one file when the issue spans state, async flow, SSE, routing, audio, native bridge, or shared data.
- Reuse existing layering and project structure instead of inventing a new pattern.
- When needed, inspect git history to understand why the current implementation exists.

## Change Strategy

- Keep edits as small as possible.
- Do not clean unrelated formatting or legacy issues in the same diff.
- Do not write low-quality patch code, duplicated workaround logic, or superficial fixes that hide the real problem.
- Do not submit commits for the user.

## Risk Handling

- Escalate risky or destructive actions to the user instead of deciding alone.
- If the change could break old flows, say so clearly and describe the risk boundary.
- Prefer explicit graceful fallback behavior over silent failure.

## Flutter / Dart

- Avoid `late` and `dynamic` whenever possible.
- Think through nullability, cancellation, async ordering, lifecycle, resource release, and rebuild/performance impact.
- Add reliable and elegant fallback strategies for likely exception paths.

## Comments And Naming

- Add detailed, human-readable comments when the business intent, edge case, or tradeoff would otherwise be unclear.
- Do not add comments that only restate obvious code.
- Use names that reflect the business meaning, remain readable, and are not unnecessarily long.

## Delivery

After meaningful work, state:
- what changed or what conclusion was reached
- what files and flows were inspected
- impact on old behavior
- remaining risk
- validation status
