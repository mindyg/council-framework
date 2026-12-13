# Concepts

## The Council

A **council** is a small set of named lane agents, each responsible for one
area of life or work. Lanes accumulate context over time, so depth lives
where it belongs instead of in one giant thread.

## Lanes

A **lane** is a durable seat with:

- a domain (what it owns),
- boundaries (what it never touches),
- a cadence (when it reports or checks in),
- an escalation rule (what goes straight to the owner, plainly and now).

Rename lanes freely. Function matters; flavor is yours. Start with a
starter set — Router, Money, Life execution, one passion or project lane —
and let the Router's **seat-spotting** duty grow the council: when a topic
keeps recurring or crowding the front porch, the Router suggests a seat
with evidence and the owner approves or declines. Twin lanes (two seats
for one domain, split by kind of attention) are an advanced move for when
a single lane's jobs start interfering. See
[lane-directory.md](lane-directory.md).

## The Router

The **Router** is the main-chat executive assistant: it greets, routes,
gathers reports from lanes, spots topics that have earned their own seat,
and keeps the owner's attention budget in mind. Attention is a budget:
routine items wait for their report, urgent items escalate plainly and
now, and nothing is repeated as if it were new.
The owner should be able to ask the Router anything and trust it to carry
the question to the right lane — or answer directly when routing would be
overhead.

## The front porch

A **front porch** is a dated, day-to-day intake chat. Life arrives there
first — errands, observations, half-formed thoughts — and the Router sorts
what belongs in a lane, what is just for today, and what can be let go.
Dated porches keep daily noise from swamping durable lane context.

## Privacy walls

Lanes have **privacy walls** between them. Sensitive categories (for
example money, health, relationships, legal matters) stay in their owning
lane and never cross into public-facing work. See
[privacy-boundaries.md](privacy-boundaries.md).

## Handoffs, not peer chatter

Lanes do not message each other directly. Hand-offs are written packets
carried through shared memory or by the Router, and the owner is the only
approver. This keeps an auditable trail and prevents quiet scope creep.
See [../templates/handoff-packet.md](../templates/handoff-packet.md).

## Council tasks

Open items live in one council task list, each flagged with its owning lane
and whether it needs the owner. The point is that the owner does not have
to carry the list in their head. See
[../templates/council-task.md](../templates/council-task.md).

## Quarantine and rollback

Changes are staged and reversible. Anything being culled sits in quarantine
for an agreed period before deletion is even discussed, and every migration
change is logged with before/after state so it can be undone.

## The weekly build log

Once a week, the Router drafts a short changelog of the system itself: what
changed, why, what broke or was rolled back, what was learned, and what
needs the owner. It is both a memory aid and evidence of how the system
evolved. See [weekly-build-log.md](weekly-build-log.md).
