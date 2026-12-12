# Example: a fictional household

Everything in this folder is invented: the people, the lanes, the tasks,
and the events. It exists to show the shapes in use, not to describe
anyone real.

## The setup

A fictional owner, "the Owner", runs a small home-repair business and has
accumulated dozens of assistant side chats: job estimates, a half-finished
website draft, recipe threads, travel ideas, and several chats that are
all, somehow, about scheduling.

They seat four lanes to start:

- **Router** — morning report, routing, weekly council meeting.
- **Workshop (operations)** — jobs, estimates, customer messages drafted
  for approval.
- **Ledger (money)** — invoices, bills, forecasts. Sole holder of
  financial detail.
- **Noticeboard (public-facing)** — website and community posts. Never
  receives customer, money, or family detail.

A dated front-porch chat handles daily intake.

## What migration looked like

1. **Audit:** the assistant inventoried every chat read-only and grouped
   them by apparent lane. Three scheduling chats overlapped; two contained
   customer details and were flagged sensitive.
2. **Plan:** four lanes, privacy wall between Ledger/Workshop and
   Noticeboard, scheduling chats to merge into Workshop.
3. **Batch 1 (approved):** handoff packets written for the scheduling
   chats, then two archived. Rollback log recorded prior titles.
4. **Batch 2 (approved a week later):** website drafts handed to
   Noticeboard with a boundary note: no customer names or prices in posts.
5. **Verify:** Router confirmed each lane had its handoffs; the Owner
   spot-checked and renamed one lane to something that made them smile.

## A week in the rhythm

- Morning report: two estimates need approval, one invoice handled,
  a supply delivery to watch.
- Midday moment: a photo-worthy finished job, suggested for the
  Noticeboard — drafted, not posted, pending exact-text approval.
- Weekly council: Ledger flags a slow month ahead; Workshop proposes
  raising the minimum job size; the Owner decides in one sitting.
- Build log: "Changed: scheduling now lives in Workshop. Learned: three
  chats were really one. Next experiment: estimate template v2."

See [lane-brief-example.md](lane-brief-example.md) and
[handoff-example.md](handoff-example.md) for filled-in templates.
