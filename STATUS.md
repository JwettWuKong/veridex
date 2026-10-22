---
status: active
last-touched: 2026-10-15
stack: [react, vite, vitest]
runs-on: web (veridax.app)
vault-note: "[[Veridax]]"
---
# Veridax

Social verification / prediction web app, live at https://www.veridax.app/ (folder is named `veridex`; the product is Veridax).

## Current state
- Live front end. Most app logic is still one large client-side React component with state in `localStorage`.
- Backend work designed in specs (foundation, tokenization market, wallet integrity) — see the specs folder for how far each got.
- Latest work: UI interactivity (hover/press feedback on clickable elements) on branch `ui-interactivity`.

## Where I left off
2026-10-15: added universal hover/press feedback. A vote-based tokenomics idea was considered and rejected (design note in the repo).

## Next steps
1. Decide whether to merge `ui-interactivity`.
2. Resume the backend foundation (Phase 1 of 4) from `docs/superpowers/specs/2026-08-06-backend-foundation-design.md`.

## How to run
`npm install`, `npm run dev` (Vite), `npm test` (vitest), `npm run build`.

## Where things live
GitHub: https://github.com/JwettWuKong/veridax (branch `ui-interactivity` checked out). Live site: veridax.app.

## Related
- Vault: [[Veridax]]
- Specs: `docs/superpowers/specs/`
- Plans: `docs/superpowers/plans/`
