# Council Framework

> **Status: v0.1.0, first public release.** A lived-in system, shared as
> it evolves. Licensed under CC BY 4.0 — use freely with credit; see
> [LICENSE-STATUS.md](LICENSE-STATUS.md). Start at
> [START_HERE.md](START_HERE.md).

A lived-in operating system for a personal AI assistant: a small council of
named lane agents, each with a clear domain, privacy boundaries between lanes,
a main-chat router, a daily report rhythm, and a safe, reversible way to
migrate an existing sprawl of side chats into lanes.

This is not a prompt pack. It is a way of organizing long-running assistant
work so that context accumulates in the right places, sensitive topics stay
in their lanes, and the human remains the approver of anything consequential.

It grew out of one person's real, crowded life: running a small business,
raising teenagers, and rebuilding routines during a major life transition,
with an assistant whose side chats had multiplied faster than anyone could
organize them. The framework is what turned that sprawl into a council —
named lanes with jobs, boundaries, and a rhythm — instead of a pile of
threads nobody could find again.

> **Want the lived-in version?** The framework above is complete and free. The Council Flavor Pack is the worked example: nine chapters covering onboarding, fictional agent cards, morning, midday, and evening report kits, the Admin & Agents calendar system, front-porch routing, weekly lane briefings, tips and tricks, and making it yours. It is a 37-page PDF plus template files, written in plain language for non-technical Muse users. $29 on Gumroad: https://heresmindy.gumroad.com/l/council-flavor-pack
>
> Buying it supports the framework. Not buying it costs you nothing but tuning time.

## Who it is for

- People whose assistant side chats have multiplied faster than their
  organization of them.
- People who want one place to ask ("the front porch") and specialist lanes
  that hold depth behind it.
- People who want privacy walls by design: for example, money, health, or
  relationship details never crossing into a public-facing lane.

## Placeholders, with flavor

Every role name in this package is a placeholder. Lanes are described by
function — Router, Money lane, Body & habits lane, and so on — so you can
keep the functions and choose names, voices, and flavors that fit your life.
Nothing here depends on a particular cast.

But do give them flavor. A lane with a name, a voice, and a bit of
personality is easier to remember, easier to talk to, and easier to keep
separate from its neighbors than "the finance chat." The placeholders are
scaffolding, not a dress code: rename freely, invent a cast that delights
you, and let each lane sound like itself. The boundaries are the serious
part; the names are where the joy lives.

## Ten-minute quickstart

1. Read [docs/concepts.md](docs/concepts.md) for the core ideas.
2. Skim [docs/lane-directory.md](docs/lane-directory.md) and start with the
   starter set: a Router, a Money lane, a Life execution lane, and one
   lane for a passion or project. The Router's job includes spotting
   topics that keep recurring and suggesting when one has earned its own
   seat — you approve, it seats. Grow the council as topics earn it, not
   all at once.
3. Read [docs/privacy-boundaries.md](docs/privacy-boundaries.md) and decide
   what never crosses lanes in your setup.
4. If you already have many side chats, follow the agent runbook in
   [installer/INSTALL.md](installer/INSTALL.md): audit first (read-only),
   plan in small bites, approve each batch, hand off before archiving, and
   keep a rollback log.
5. Seat each lane with [templates/lane-brief.md](templates/lane-brief.md)
   and [templates/onboarding-questions.md](templates/onboarding-questions.md).

## Safety promise

- **Audit before change.** Migration starts read-only.
- **Approval gates.** No bulk changes on a single yes; each batch is approved.
- **Reversible only.** Rename, archive, and hand off — never delete chats or
  memory during migration.
- **No credentials.** The installer is an agent runbook, not code that touches
  accounts. It never collects passwords or tokens.
- **No external sends.** Migration never messages third parties or shares
  your data outside your own assistant setup.
- **Human approver.** Consequential actions — money movement, health or
  legal steps, public posts — always need the owner's explicit approval.

## Package map

- `START_HERE.md` — the single entry point, owner and assistant together.
- `CREDITS.md` — influences borrowed with thanks, in our own words.

- `docs/` — concepts, lane directory, privacy boundaries, report rhythm,
  gated memory, and the weekly build log habit.
- `templates/` — lane brief, handoff packet, onboarding questions, and
  council task templates.
- `installer/` — the migration runbook, audit checklist, migration plan,
  and rollback log templates.
- `examples/fictional-household/` — a fully invented example. No real
  people, accounts, or events.
- `SECURITY.md` — scrubbing rules and what never to commit.
- `CHANGELOG.md` — what changed in this package, and why.

## Honest limits

This is a personal system, shared in draft form. Assistant platforms evolve;
date-stamp your assumptions and re-check behavior rather than assuming any
feature works a particular way.

Shared as-is, with love. Issues are welcome — questions, adaptations,
what worked and what didn't — and replies come as life allows. If you
build on this, credit is appreciated and a link back helps others find
the source.
