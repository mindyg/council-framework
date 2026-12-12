# Rollback log

Log every migration change with before/after state, in order, so any step
can be undone. Undo in reverse order.

| # | Change | Before | After | Approved by owner | Undone |
| --- | --- | --- | --- | --- | --- |
| 1 | <rename / archive / handoff> | <prior title or state> | <new title or state> | <yes, when> | <no / yes, when> |

## Rules

- No entry, no change. If it is not logged, it does not happen.
- Deletions are not migration changes; they are not permitted here.
- Quarantined items list their quarantine start and earliest review date.
- If a change cannot be undone, stop and ask the owner before making it.
