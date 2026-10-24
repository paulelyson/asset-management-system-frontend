# Design audit — patch log

A design audit of both frontends: AMS (this repo) and kurikula/CMS (`kurikula-frontend`).
When a problem lives in a component the two apps share, it's fixed at the source in elyui
(`@paulelyson/elyui`), not patched separately in each app.

One entry per patch, however small, numbered in the order it was made. Each entry records
which repos it touched, so this one file covers all three.

**Status values:** `done` (verified in the app), `awaiting verification` (code changed, not yet
checked by hand), `awaiting release` (fixed in elyui, waiting on publish + app bump).

---

## 1. Header brand clips the descenders of g and y

- **Date:** 2026-10-24
- **Area:** Header (`ely-navbar`), both apps
- **Repos:** elyui (fix), AMS + CMS (dependency bump only)
- **Status:** awaiting release (elyui `0.9.2`)

**Symptom.** In the header brand ("Asset Management System" / "Curriculum Management System"),
the bottoms of **g** and **y** are cut off.

**Root cause.** Each app sets `body { font: var(--mat-sys-body-small) }` (AMS
`src/custom-theme.scss`, CMS `src/material-theme.scss`). That includes a fixed 16px
line-height, which every element inherits. With `size="lg"`, `ely-navbar` renders the brand at
`calc(var(--font-size-lg) * 1.25)` (about 20px) but never resets line-height, so the line box
stays 16px. The brand `<span>` has `overflow: hidden` (for the ellipsis), and because it's a
flex item it is treated as a block box, so it clips everything outside those 16px. That's where
the descenders sit. The nav links didn't have the problem because `.navbar__link` already sets
`line-height: 1.5`.

**Fix.** elyui `projects/elyui/src/lib/components/navbar/navbar.css`: added `line-height: 1.5`
to `.navbar__brand`, matching the links. It's unitless, so it scales with `--navbar-brand-size`
at every size. Library version bumped to `0.9.2`. No app CSS changes.

**To finish.**
1. Publish elyui `0.9.2` (root README → "Publishing to npm").
2. Run `npm install @paulelyson/elyui@^0.9.2` in `asset-management-system-frontend` and in
   `kurikula-frontend`.

**Verify.**
- AMS `/login` (transparent overlay header) and `/borrow` (logged in): the g and y in the brand
  show in full, the bar stays 75px, and the brand is still vertically centred against the
  buttons/avatar.
- CMS (`localhost:4201`): the same for "Curriculum Management System", logged out and logged in.
- At about 480px wide, the brand still truncates with an ellipsis and nothing is clipped
  vertically.
