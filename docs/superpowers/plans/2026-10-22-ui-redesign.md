# VERIDAX UI/UX Redesign — Plan

**Status:** approved, in progress
**Branch:** `ui-redesign` (built on top of `ui-interactivity`, which carries the
universal hover/press-state fix already committed there)

## Background

VERIDAX's visual identity (warm amber/dark-earth palette, Playfair Display +
Palatino pairing, custom emoji/unicode iconography) is already distinctive —
not a generic AI-slop look. A design audit (via `redesign-existing-projects`)
and a real screenshot pass of the live dev build found the gap is in motion
and polish, not identity: the layout is heavily centered/symmetrical, several
sections are flat and empty, interactive elements had almost no feedback
(partially fixed on `ui-interactivity`), and there's no real motion language
anywhere beyond a few existing keyframes (`fadein`, `slideInRight`, `pulse`,
`sway`, `blink`).

Visually confirmed from a live screenshot, two small real bugs not previously
caught:
- The homepage stat row renders the label "NODES" twice (should presumably be
  two distinct labels — needs checking against what the two values actually
  represent).
- Clicking "Discover" via its accessible role (`role=link`) found nothing —
  nav items are very likely `<div onClick>` rather than real links, meaning
  no keyboard focus, no semantic nav, degraded screen-reader experience.

## Decisions (locked — do not re-litigate)

| # | Decision | Chosen | Why |
|---|---|---|---|
| D1 | Redesign scope | **Evolve current identity**, not reinvent | Palette/type/iconography are already good and tied to real backend data (category colors, trust-score-driven styling); full reinvention risks regressions for no clear benefit |
| D2 | Motion intensity | **Tasteful & moderate** (staggered entrances, scroll reveals, smooth transitions) | Matches a trust/knowledge-validation platform's serious tone; avoids the performance/complexity cost of parallax/pinned-scroll set pieces |
| D3 | Rollout | **Phased, same branch, check-in after each phase** (screenshot review) | File is 3700+ lines; phased review catches regressions early |
| D4 | Found bugs | **Fix opportunistically-found real bugs in this pass** (duplicate stat label, non-semantic nav) | Cheap, real, and the nav fix is directly relevant to "better interactions" (keyboard focus, proper `:focus-visible`) |

## Always / Never

**Always:**
- Respect `prefers-reduced-motion` on every new animation (precedent already set in the hover/press fix).
- Use only the existing stack — no animation library, no CSS framework migration. Keyframes/CSS + vanilla React state (IntersectionObserver for scroll-triggered reveals).
- Keep `npm run build` and `npm run test` green after every phase.
- Keep changes on this isolated branch; nothing touches `main` or deploys until reviewed.

**Never:**
- Touch backend/data logic (`src/lib/*`, Supabase calls, RLS, any of the three migrations). This is a visual/UI pass only.
- Introduce a new color accent beyond the existing palette (`C` object in `App.jsx`) without a real reason tied to semantic meaning (status/error/success already have their colors).
- Change component prop signatures / data flow between components (risk of breaking the real wallet/tokenization/voting wiring built across Phases 1–3).

## Phases

### Phase 1: Motion foundation + homepage hero — Size: M

**Files:** `src/App.jsx` (top-level `<style>` block, the home/landing section only)

- Add reusable CSS: a staggered fade/slide-up entrance utility (`.vdx-reveal` + nth-child delay steps, building on the existing `fadein` keyframe) and a scroll-triggered reveal mechanism (one small `useInView`-style hook using `IntersectionObserver`, toggling a class — no new dependency).
- Apply staggered entrance to the hero's headline, subhead, CTA row, and stat row on mount.
- Break the dead-center symmetry in the hero (asymmetric offset for the stat row or badge, not a full re-layout).
- Add subtle visual depth to the hero's flat empty space (a soft radial glow or very low-opacity texture behind the headline, consistent with the existing dark palette — not a stock photo).
- Fix the duplicate "NODES" stat label (first: read the actual stat-row data source to confirm what the two values represent, then correct the label).
- Fix nav items to be real, keyboard-focusable, semantically correct links (`<a href>` where it's a real route, or `role="link"` + `tabIndex={0}` + `onKeyDown` handling Enter/Space where it's client-side routing) with a visible focus ring.

**Verification:** `npm run build` && `npm run test` both pass; screenshot comparison (before/after) of the homepage, confirmed manually by the coordinator before moving to Phase 2.

**Blocked by:** none (first phase).

### Phase 2: Discover feed + Market page card treatments — Size: M

**Files:** `src/App.jsx` (`PostCard`, the Discover grid/list render, the Market token list)

- Scroll-triggered staggered entrance for post cards and token rows as they enter the viewport.
- A card-specific hover treatment layered on top of the universal brightness/press rule from `ui-interactivity` (e.g., a subtle lift + soft shadow bloom scoped to card components specifically, not every clickable element).
- Review the Discover category grid for the "uniform 3-equal-columns" pattern flagged in the audit; adjust only if genuinely applicable without breaking the real category-filter data binding.

**Verification:** `npm run build` && `npm run test` pass; screenshot comparison of Discover + Market pages.

**Blocked by:** Phase 1 (shares the reveal-on-scroll primitive built there).

### Phase 3: Modal and transition polish — Size: S/M

**Files:** `src/App.jsx` (`TokenizeModal`, `BuyModal`, `ValidationModal`, `DashboardSidebar` tab switching)

- Consistent enter/exit transition for every modal (currently inconsistent — `DashboardSidebar` already slides in via `slideInRight`; others likely pop in instantly).
- Smooth transition when switching tabs inside `DashboardSidebar` (Works/Portfolio/Wallet/Activity/Account).

**Verification:** `npm run build` && `npm run test` pass; manual click-through of each modal and the dashboard tabs.

**Blocked by:** Phase 1 (shared transition timing/easing constants).

## What is not yet specified (fog, not a question)

Exact visual treatment of the hero's "depth" element (radial glow vs. texture vs. something else) isn't locked — it's a judgment call made during Phase 1 implementation, shown in the Phase 1 check-in screenshot for a quick thumbs up/down rather than pre-approved in the abstract.

## Progress

| Phase | Status |
|---|---|
| 1. Motion foundation + hero | done — commit `2e5069d` on `ui-redesign` |
| 2. Discover/Market cards | done — commit `7485044` on `ui-redesign` |
| 3. Modal/transition polish | not started |

## Execution notes

- Two of the three things D4 approved fixing turned out to be false
  alarms on investigation, not real bugs — corrected rather than silently
  fixed: (1) the suspected duplicate "NODES" stat label was a misread of
  the screenshot at small font size, the labels were always distinct; (2)
  nav items are real `<button>` elements with default keyboard focus — my
  Playwright probe just used the wrong ARIA role (`link` instead of
  `button`), not evidence of a real accessibility gap.
- A genuinely real bug was found in its place during that same
  investigation: the "NODES" stat itself was hardcoded to a literal `1`
  with no real data model behind it, unlike every other number on that
  row. Confirmed with the user and removed.
- Phase 2: two more planned items turned out to be non-issues on
  investigation (PostCard already has a good bespoke hover treatment;
  the "3-equal-columns" pattern doesn't exist anywhere in this
  codebase — every grid already uses responsive auto-fill/minmax). A
  real bug was found instead: the Phase-1/ui-interactivity universal
  `:active{transform:scale(.97)}` rule silently never applied on any
  element managing its own inline hover transform (like PostCard),
  since inline styles always beat stylesheet rules regardless of
  selector specificity — fixed with a scoped `!important`.
- Footer has a 4-column link farm (Platform/Security/Network/Mission/
  Documents) matching a generic pattern flagged in the original audit —
  out of scope for Phases 1-3, noted for a possible future pass.
