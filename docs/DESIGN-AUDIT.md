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

---

## 2. Header brand in the homepage gold

- **Date:** 2026-10-24
- **Area:** Header (`ely-navbar`) brand title, both apps
- **Repos:** AMS, CMS (no elyui change)
- **Status:** done (confirmed 2026-10-24)

**Change.** The navbar brand title is now gold (`#f1b12b`) at weight 500 (elyui uses 600), matching the large homepage /
landing-page title. Before, it used elyui's neutral `--navbar-accent`, which is the body-text
colour.

**How.** Each app's `src/styles.css` has:
- A new semantic token in the Header block of `:root`:
  `--color-text-brand: var(--color-accent)`. `--color-accent` already held `#f1b12b` in both
  apps.
- A new "Header Commons" rule, `ely-navbar .navbar .navbar__brand { color: var(--color-text-brand); font-weight: 500; }`.

It's done app-side because elyui has no colour token for the brand alone. Setting
`--navbar-accent` would also recolour the active link. The rule lives in the global sheet
for the same reason as the Field Commons underline rule: global styles have no encapsulation
attribute, so they reach elyui's internals without `::ng-deep`. The extra `.navbar` raises
specificity to (0,2,1), which beats elyui's own `.navbar__brand[_ngcontent-*]` (0,2,0).

**Known concern: contrast on the logged-in header.** Over the dark homepage image
(transparent overlay header), the gold reads well. On the solid logged-in header
(`--color-bg-header: #eaefdb`), it's about **1.6:1**, below WCAG's 3:1 minimum even for large
text. Decide after seeing it. If it's too faint, one option is to keep the gold only on the overlay
(`ely-navbar.overlay .navbar .navbar__brand`) and use a dark green (e.g.
`--color-text-primary-strong`) on the solid header.

**Follow-up candidate.** Both homepage titles still hardcode `#f1b12b`
(AMS `homepage.component.css`, CMS `home.component.css`). Pointing them at
`--color-text-brand` would leave one source for the colour.

**Verify.**
- AMS `/login` (overlay) and `/borrow` (logged in): "Asset Management System" is gold and visibly lighter in weight than before. The
  active nav link stays its usual accent colour and is not gold.
- CMS `localhost:4201`, logged out and logged in: the same for "Curriculum Management System".
- Check that the gold is readable on the light logged-in header (see the concern above).

---

## 3. Logged-out header buttons: white ghost Login, gold Register

- **Date:** 2026-10-24
- **Area:** Header (`ely-navbar`) Login / Register buttons, logged out, so always over the dark
  homepage image
- **Repos:** AMS, CMS (no elyui change)
- **Status:** awaiting verification

**Change.**
- **Login:** ghost, text and a 1px border in white at 90% (`#ffffffe6`). Hover is a faint white tint (`#ffffff26`)
  instead of elyui's light grey, because white text on the grey would disappear. CMS's Login
  was `outlined`, and is now `ghost` like AMS.
- **Register:** filled with the brand gold (`--color-text-brand`), text dark brown `#2d1f00`
  (`rgb(45, 31, 0)`).

**How.** Each app's `src/styles.css`, Header block of `:root`, has new tokens:
`--color-text-on-hero: #ffffffe6`, `--color-bg-on-hero-hover: #ffffff26`,
`--color-text-on-brand: #2d1f00`. Header Commons has two new rules, hooked by
`class="header-login"` / `class="header-register"` on the buttons in each
`header.component.html`:
- `ely-navbar ely-button.header-login .btn-custom.ghost` sets `--btn-fg` / `--btn-bg` and `border-color` (elyui's ghost border is transparent).
- `ely-navbar ely-button.header-register .btn-custom.filled` sets `--btn-fg` (the fill) and
  `color`. elyui hardcodes filled text to `--color-text-white`, so color has to be set directly.

elyui sets `--btn-*` on the inner button's variant class (0,3,0), so setting them on the
`ely-button` host would be shadowed. These selectors are (0,3,2). Each rule is tied to its
appearance (`.ghost` / `.filled`), so it stops applying if the appearance in the template
changes.

**Contrast.** Brown on gold is about 8.4:1 (good). White on the hero depends on where the
image sits behind it, and the top gradient darkens it, so check it by eye.

**Verify.**
- AMS `/login` and CMS `localhost:4201` (logged out): Login is white text with a thin white border. Hovering
  shows a faint white tint and the text stays readable. Register is a gold button with dark
  brown text.
- Click both: Login still opens the login flow, and Register still goes to the CMS register
  page.
- Log in: the buttons are replaced by the avatar menu as before.
