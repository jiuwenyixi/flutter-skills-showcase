# Quality Bar

Apply this checklist whenever working inside a mature Flutter repository.

## Non-Negotiables

- Reply in simplified Chinese unless the user explicitly asks otherwise.
- Keep code, commands, paths, logs, and API field names in original form.
- Prefer stability over speed.
- Avoid shallow answers based on one file or one symptom.
- Do not submit commits on behalf of the user.
- Escalate risky or destructive actions to the user instead of deciding alone.

## Before Concluding

- Identify whether the task is analysis, review, implementation, or refactor.
- Rebuild the actual dependency path from source code.
- Read every directly related file before editing.
- If the change touches an old flow, determine the compatibility boundary.
- If behavior looks historical or fragile, inspect git history before changing it.

## Implementation Rules

- Keep the diff as small as possible.
- Do not fix unrelated formatting or legacy issues in touched files.
- Do not write low-quality patch code or duplicated logic just to "make it work".
- Preserve existing layering and module boundaries.
- Use business-meaningful names that are clear but not overly long.
- Add human-readable comments when the intent, risk, or boundary would otherwise be unclear.

## Flutter / Dart Rules

- Avoid `late` and `dynamic` unless there is a clear, justified boundary.
- Think through nullability, async ordering, cancellation, listener lifecycle, and disposal.
- Add graceful fallback behavior rather than swallowing failures.
- For state management, look for repeated updates, stale callbacks, hidden side effects, and rebuild amplification.

## Review Rules

Prioritize:
- legacy-flow regression risk
- incomplete exception handling
- null-safety and edge cases
- async race conditions and lifecycle bugs
- resource leaks
- performance regressions
- layering and maintainability issues

If no bug is found, still describe review coverage and remaining blind spots.

## Delivery Rules

Always state:
- what was inspected
- what changed or what conclusion was reached
- impact on existing flows
- remaining risk
- validation status
