# Gated memory

Shared memory is what lets lanes hand off without re-asking the owner
everything. Gating is what keeps shared memory from becoming shared
exposure.

## Field-level sensitivity

Tag stored facts by sensitivity, not just by topic. A useful starter set:

- **Open:** safe for any lane, and safe to summarize externally.
- **Lane:** visible to the owning lane and the Router.
- **Owner:** visible only where the owner explicitly allows; never
  summarized into reports for other audiences.
- **Never store:** secrets, credentials, and anything the owner says not
  to keep. Secrets never live in notes or memory files.

When unsure, tag conservatively. Downgrading sensitivity is an owner
decision; upgrading it is always allowed. Untagged material defaults to
the strictest handling, and ambiguous items are batched for the owner to
rule on rather than pinged one fact at a time.

## Audience views

Generate views per audience from the same underlying record instead of
keeping separate copies that drift:

- **Owner view:** everything, with provenance.
- **Lane view:** that lane's domain plus open context.
- **Public view:** scrubbed, generic, and owner-approved in exact text.

A fact appearing in a wider view must pass that view's gate every time,
not just the first time.

## Provenance and correction

Record where a fact came from and when: owner statement, observed record,
or inference — labeled as such. When the owner corrects a fact, the
correction replaces the old version and the change is visible. Never argue
with a correction using an older record.

Compiled memory drifts. Periodically **sample it for fidelity**: pick a
few stored claims at random, check them against their sources, and fix
what has gone stale. Exact figures, dates, and counts are answered from
the source record, never from a compiled summary alone.

## Boundary testing

Gates are tested by real requests, including innocent ones. A request
that looks like an open topic but would infer a gated fact — a schedule
from "system" questions, an income shape from project talk — is treated
as gated. Test the boundary deliberately before trusting it: ask the
setup, as an outsider would, for things it should refuse or escalate,
and fix what leaks. See the sharing tiers in
[privacy-boundaries.md](privacy-boundaries.md).

## Escalation

If a gated item suggests something urgent — a suspected compromise, a
missed deadline with real consequences — escalate to the owner directly
and plainly, with the minimum detail needed to act. Urgency does not
license broadcasting the detail to other lanes.

## Audit and rollback

Periodically review: which lanes and services can reach what, whether they
still need it, and what changed since last review. Keep changes reversible
where possible, and log before/after state for access changes so any step
can be undone.
