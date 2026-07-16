# Sol brief — ShiftSync Project Command Centre (single-file HTML dashboard)

## Goal
A beautiful, fully self-contained `dashboard.html` where Matt (clinician-founder, NOT a developer) sees his project's journey, progress, and — centrally — makes his outstanding decisions by clicking option buttons. Each click opens a pre-filled GitHub new-issue page (his receipt); the page also remembers the click locally.

## Inputs (read all three before writing code)
1. `CONTENT.md` — every section, decision, option, and mechanic. It is normative for content and copy tone (plain English, no developer jargon in any user-facing string).
2. `DESIGN.md` — the Lumina design system. Reproduce its exact tokens (colors, type scale, radii, shadows, spacing). Reference implementation of the aesthetic: `~/Projects/st4-evidence-dashboard/public/dashboard.html` (read it for patterns: nav, cards, pills, section rhythm).
3. This file.

## Hard requirements
- ONE file: `public/dashboard.html`. Zero external requests — no CDN fonts/scripts (system font fallback stack as in the ST4 page). Works from file:// AND https:// (GitHub Pages).
- All dynamic data lives in a single `const DASHBOARD_DATA = {...}` object near the top of the script, with `snapshotDate` and `version` — future refreshes edit that block only.
- Decision cards: question, plain-English context, impact strip, option buttons. Button click → `window.open()` the pre-filled GitHub URL (per CONTENT.md mechanics) AND persist `{decisionId, option, clickedAt}` to `localStorage` → card flips to "Sent" state with the chosen option shown and a small "clear" link.
- Notes-to-Claude box per CONTENT.md.
- Stale-snapshot banner per CONTENT.md (pure JS date comparison; no clock use server-side — this is client-only, fine).
- Responsive: gorgeous on iPhone (single column) and Mac (max-width ~1080px, two-column where it helps). Large tap targets on mobile.
- Accessible: focus-visible styles, aria-labels on buttons, prefers-reduced-motion respected.
- Light theme only (matches ST4 page). Motion restrained: subtle card hover, no parallax.
- No secrets, no real rota URLs, no colleague/trust names beyond what CONTENT.md contains.

## Acceptance criteria
1. Opens from file:// with zero console errors; all interactivity works offline except the GitHub tab itself.
2. Every decision in CONTENT.md §open renders with all its options; locked and not-ready sections render greyed per spec.
3. GitHub URLs are correctly percent-encoded (spot-check: titles with colons/spaces).
4. localStorage round-trip: click → reload page → card still shows "Sent"; clear link resets it.
5. Page passes a plain-English sweep: no user-facing string contains developer jargon (repo, commit, CI, endpoint, localStorage...).
6. Lumina-faithful: token values match DESIGN.md exactly.

## Verify
- `python3 -c "import html.parser"`-level checks aren't enough; open your own review pass over the file. Static checks: grep for `http` (only GitHub receipt URLs + none else), grep user-facing strings for jargon.
- Report: file size, sections built, any deviation from CONTENT.md and why.

## Output
`public/dashboard.html` only (plus nothing else). Do not commit — the reviewer commits after review.
