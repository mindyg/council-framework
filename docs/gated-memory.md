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
decision; upgrading it is always allowed.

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
