# Design Notes (raw ideas, not yet brainstormed/approved)

This file is for capturing ideas as they come up, before they go through
the full brainstorming → spec → plan process. Nothing here is implemented
or approved — treat it as a scratchpad, not a source of truth about how
the app currently works. See `docs/superpowers/specs/` for what's actually
shipped.

---

## 2026-10-08 — Revised tokenomics idea (market cap / coin supply) — ❌ DISREGARDED

**Status: considered and rejected (2026-10-08). Keeping the shipped Phase 2
model as-is.** Recorded here so the reasoning isn't lost if this comes up
again.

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

### Why it was rejected

- **Breaks the pay-to-mint invariant.** Today, supply only grows when
  someone pays the bonding-curve price for it — every unit of supply
  corresponds to real money committed, which is what makes price mean
  anything. Vote-based supply would mint for free, with no payment event —
  either the price formula stops meaning what it currently means, or
  existing holders get silently diluted every time someone else votes,
  with zero economic action of their own.
- **Downvotes increasing supply is backwards.** Disputes/downvotes
  currently exist to *lower* trust score — a signal the post might be
  wrong or low-quality. Folding them into supply means a heavily-disputed,
  possibly-bad post ends up with *more* tokens, rewarding controversy over
  quality.
- **Reopens the exact gaming hole the current design closes.** The app's
  own copy says it plainly: "This AND-gate design means you cannot game
  any single metric in isolation." Four independent, expensive-to-fake
  gates plus a separate 100-vote/66%-yes community vote exist specifically
  so nobody can just farm upvotes (including via sockpuppets) to tokenize
  or inflate a post. Market cap tied to upvoter count alone collapses that
  back to one gameable number.
- **Would be a step backward on the project's actual mission.** This
  multi-phase effort has been about replacing fake numbers with real,
  earned ones. Vote-count-based supply isn't earned by anyone — it's a
  relabeled vote tally, closer to the kind of "prop number" being
  eliminated, not further from it.

If the underlying motivation resurfaces (e.g. "popularity should visibly
matter more"), note that it already does, indirectly: a genuinely popular/
trusted post is the one that clears the gates and gets voted to tokenize,
and *then* real demand (purchases) drives its price and supply up — that's
popularity mattering through real capital, not a free mint. A future idea
in that spirit would need to preserve pay-to-mint and the AND-gate
resistance to single-metric gaming to be worth revisiting.
