# Design Notes (raw ideas, not yet brainstormed/approved)

This file is for capturing ideas as they come up, before they go through
the full brainstorming → spec → plan process. Nothing here is implemented
or approved — treat it as a scratchpad, not a source of truth about how
the app currently works. See `docs/superpowers/specs/` for what's actually
shipped.

---

## 2026-10-08 — Revised tokenomics idea (market cap / coin supply)

Raw idea, as given:

- **Market cap** for a tokenized post should be based on the number of
  people who upvoted it — i.e., upvoter count is what determines
  whether/how a post turns into a crypto currency (token).
- **Coin supply** (amount of coins) should be based on the total number of
  up and down votes combined (upvotes + downvotes/disputes), not on
  purchases.

### How this differs from what's currently shipped (Phase 2)

Worth noting explicitly since this would be a real change, not an
addition:

- **Eligibility today**: a post becomes tokenizable once it clears 4 real
  gates (upvotes ≥ 10,000, cross-cluster validations ≥ 2,500, diversity
  index ≥ 0.72, trust score ≥ 0.88) *and* a separate real community
  tokenize-vote reaches 100 votes with ≥66% YES. Upvoter count alone isn't
  currently the trigger.
- **Supply today**: starts at a flat 1000, then grows only as people *buy*
  the token (`supply = 1000 + total qty purchased`). Vote counts don't
  currently affect supply at all.

### Open questions this idea raises (not yet resolved — for a future brainstorming pass)

- Is "number of people that upvoted" unique upvoters, or the total upvote
  count (same thing today since one vote per person is already enforced)?
- Does vote-based supply apply only to the *initial* supply at the moment
  of tokenization, or does supply keep growing as more votes come in after
  that (would that also mean selling/diluting existing holders)?
- Does this replace the existing bonding-curve purchase-based supply model
  entirely, or sit alongside it (e.g., initial supply from votes, then
  still grows from purchases afterward)?
- Does "market cap" here mean the trigger/eligibility check (replacing or
  supplementing the 4-gate + 100-vote-quorum system), or literally the
  dollar market cap figure (price × supply) shown in the UI?
- Downvotes currently represent *disputes* (used to penalize trust score)
  — folding them into coin supply alongside upvotes would mean a
  heavily-disputed post could end up with a *larger* supply, which seems
  worth sanity-checking against the intent before building it.

Needs a real brainstorming session before this becomes a spec.
