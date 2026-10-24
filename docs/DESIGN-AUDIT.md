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
- **Status:** awaiting release (elyui `0.9.2`, which also carries #5, #8, #10 and the planned `width-filled` fix noted in #4)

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

---

## 4. Login dialog: drop the CMS title, filled Login button

- **Date:** 2026-10-24
- **Area:** Login dialog, both apps
- **Repos:** AMS, CMS
- **Status:** awaiting verification. The button icon also needs #5 (elyui `0.9.2`).

**Change.**
- **CMS:** removed the `<ely-title-section>Login</ely-title-section>` heading (and the
  `TitleSection` import it no longer needs) from `login-dialog.component.html`. The AMS
  dialog never had one.
- **Size (CMS):** the CMS dialog measured 368×161 against AMS's 280×159. CMS's
  `.login-container` had `min-width: 320px`, and 320 + `2em` padding on each side (24px each)
  = 368. `login-dialog.component.css` is now the same as AMS's: no min-width, and
  `.action-wrapper { display: inline-block }`, which lets the `width-filled` Login button span
  the dialog, as it does in AMS (see "Planned for elyui 0.9.2" below).
- **Inputs (CMS):** both login inputs are now `[hasRadius]="false"` (square corners), like AMS's,
  which the underline style below needs.
- **Input style (CMS):** the login inputs now match AMS: no fill and no box, just a line
  underneath that turns green on focus. AMS gets this from its global `field-underline` rule.
  CMS had no such rule, so it kept elyui's grey fill and full border. Both `field-underline`
  rules (base + `:focus-within`) are copied from AMS's `src/styles.css` into a new "Field
  Commons" section of CMS's, and applied with `class="field-underline"` plus
  `[hasRadius]="false"` on both inputs, the same pair AMS uses. (An interim
  `field-transparent` rule, fill only, was replaced by this before commit.)
- **Both:** the Login button is now `appearance="filled"` (it was elyui's default, `tonal`), still
  `variant="primary"`: a solid green button.

**Known concern: contrast of the filled button.** elyui's filled text is `--color-text-white`
(`#e3e2e6`) on `--color-text-primary-default` (`#539364`), about **2.8:1**. That's below
WCAG's 4.5:1 for normal-size text. It affects every filled primary button, not only this one.
Candidate for a later entry.

**Differences between the two dialogs that remain (not touched, possible next steps):**
- AMS overrides the Material dialog surface (`--bg` background, 10px corners, 600px max width)
  in `custom-theme.scss`. CMS uses Material's defaults.

**Planned for elyui 0.9.2 (next patch): `width-filled` only half works.** `width="width-filled"` sets
`width: 100%` on the inner `<button>`, but the `ely-button` host has no display or width of its
own. So "100%" means 100% of whatever box the host ends up in:
- Inside a block (AMS's `inline-block` `.action-wrapper`, stretched by the column flex
  container), the button spans the row.
- Inside a flex row (both apps' global `.action-wrapper`), the host is a flex item that shrinks
  to its text, so the button does too.

The fix belongs in elyui, the same way `ely-input` does `width-auto`: a host class binding plus
`:host(.width-filled) { display: block; width: 100%; }`. It would visibly widen every
`width-filled` button that sits in a global `.action-wrapper` today: the equipment card's Add,
class-schedule's Submit Request, the update-quantity dialog's actions, and both apps'
change-password dialogs. CMS register (in a `.footer`) needs checking too. It gets its own entry, because `ely-input` already handles its own width on the host and `ely-button` doesn't yet.

**Verify.**
- CMS `localhost:4201` → Login: no "Login" heading. The dialog is about 280px wide like AMS (not
  368), the Login button spans the full width, and both inputs are an underline only, like AMS (green when focused).
- AMS `/login` → Login, and CMS: the button is solid green with light text. Before elyui
  `0.9.2`, the login icon is invisible on it (see #5).
- Login still works in both, including Enter-to-submit in CMS.

---

## 5. elyui: icons on filled buttons match the background

- **Date:** 2026-10-24
- **Area:** `ely-button` with `icon` + `appearance="filled"`, every consumer
- **Repos:** elyui
- **Status:** awaiting release (elyui `0.9.2`, same release as #1)

**Symptom.** Found while doing #4. A filled button's icon disappears. `ely-button` passes its
`variant` down to `ely-icon`, which paints itself in that variant's text colour. A filled
button's background is that same colour.

**Fix.** elyui:
- `icon/icon.css`: each variant colour is now
  `var(--icon-color, <variant colour>)`. That's a new override hook, and nothing changes when it's
  unset.
- `button/button.css`: `.btn-custom.filled` sets `--icon-color: currentColor`, so the icon
  follows the button's text colour. That includes the grey of a disabled button and any app
  override of the text colour.

A custom property rather than `::ng-deep`, which elyui doesn't use anywhere and is deprecated.

**Verify.** After installing `0.9.2`: the login button in both apps shows the login icon in the
same light colour as its text. Tonal, outlined and ghost buttons with icons look unchanged.

---

## 6. CMS toolbars aligned with AMS's: padding, underline search

- **Date:** 2026-10-24
- **Area:** List toolbars. CMS: course, location, user. Reference: AMS inventory, borrow,
  borrowed-equipment.
- **Repos:** CMS
- **Status:** awaiting verification

**Differences found (CMS vs AMS):**
- No `padding: 1rem 0` on `.toolbar-container`, so the CMS toolbar sat tight against the title
  and the list.
- The search input was elyui's boxed, grey-filled default. AMS uses `field-underline` +
  `[hasRadius]="false"`: no fill and no box, just an underline that turns green on focus.
- Spacer as an inline `style="flex: 1"` instead of a `.spacer` class.
- `.badge-wrapper` where AMS uses `.filter-badge-wrapper` (same styles).

**Change.** In each of the three CMS toolbars (`course-toolbar`, `location-toolbar`,
`user-toolbar`):
- `*.component.css` replaced with AMS's toolbar CSS (`.toolbar-container` with
  `padding: 1rem 0`, `.filter-badge-wrapper`, `.spacer`).
- In the template, the search input is `class="field-underline"` + `[hasRadius]="false"`, the
  badges sit in `.filter-badge-wrapper`, and the spacer is `<span class="spacer">`.

The `field-underline` rule is the one ported to CMS's `src/styles.css` in #4. Its comment
now lists the toolbars too.

**Left alone:**
- AMS's borrow toolbar has a ≤480px wrap layout that its other two toolbars don't have. Not
  ported, since it isn't a shared AMS pattern yet.
- `ely-title-section` bottom border: CMS hides it on Courses and Locations
  (`[showBottomBorder]="false"`) but shows it on Users. AMS's Inventory shows it. That's a page
  heading issue, not a toolbar one, and a candidate for its own entry.

**Verify.** CMS `/course` (both tabs), `/location`, `/user`:
- The toolbar has the same vertical breathing room as AMS `/inventory`.
- The search is an underline only, with no box or fill, and turns green on focus.
- Searching still filters the list and updates the URL.
- Badges still show, and on `/user` closing a badge still clears that filter.
- The "New …" button still sits right before the search.

---

## 7. CMS toolbar badges: hide paging state, make filters closable

- **Date:** 2026-10-24
- **Area:** Filter badges in the CMS list toolbars (course, location, user)
- **Repos:** CMS
- **Status:** awaiting verification

**Symptoms.**
- Courses and Locations showed a **page** badge (e.g. "1"), and Courses also showed the active
  **tab** ("Courses" / "Offerings"). Their toolbars ignored `filter.show`, and CMS's
  `getFilterDisplay` hid only `page` (AMS hides `page` and `limit`).
- No badge was closable on Courses or Locations (`[hasCloseIcon]="false"`, no handler). Users
  already was.

**Change.**
- `shared/utils/filter.util.ts`: now matches AMS's `getFilterDisplay`, with the same parameter
  order `(filter, unClosed, dontShow)` and the same `dontShow` default `['page', 'limit']`. No
  caller passed arguments before, so swapping the order broke nothing.
- `course.component.ts`: `getFilterDisplay(this.filter(), [], ['page', 'limit', 'tab'])`. The
  tab is page state the tab strip already shows, so it isn't a filter.
- course/location toolbar templates: badges are wrapped in `@if (filter.show)`, `size="sm"`,
  `[hasCloseIcon]="filter.canClose"`, `(closed)="onBadgeClosed(filter)"`, the same as AMS and the
  user toolbar.
- course/location toolbar `.ts`: new `onBadgeClosed`. It clears that query param and resets
  `page` to 1. user-toolbar's `onFilterClose` is renamed `onBadgeClosed` to match AMS, and gets
  the same page reset.

**Why the page reset.** These lists use "load more" with `page` in the URL, and only clear
themselves on page 1. Closing a badge after loading page 2+ would append unfiltered rows to
the filtered ones. Search already resets to page 1 for the same reason.

**Candidate for AMS.** AMS's toolbars' `onBadgeClosed` doesn't reset `page`, and at least
`/borrow` uses the same load-more pattern, so it likely has that bug. CMS also has no "Clear
Filters" button (AMS shows one when any closable badge is visible).

**Verify.**
- CMS `/course`: no page or tab badge on either tab. Search "math", and a "math" badge
  appears with a close icon. Close it, and the search badge goes, the URL loses `search`,
  and the full list returns.
- Same on `/location`.
- `/course`: load more (page 2), then close the search badge. The list restarts from page 1
  with no duplicate or mixed rows.
- `/user`: the department and search badges still close, and the page badge never shows.

---

## 8. elyui: tab strip shows scroll arrows

- **Date:** 2026-10-24
- **Area:** `ely-tab`. Seen on CMS `/course` (Courses / Course Offerings tabs), the only `ely-tab` in
  either app.
- **Repos:** elyui
- **Status:** awaiting release (elyui `0.9.2`, same release as #1)

**Symptom.** Scroll arrows at the right end of the tab strip.

**Root cause.** `.tabs` has `overflow-x: auto`, so a long strip scrolls sideways. CSS then
forces `overflow-y` to `auto` too. The rail was the strip's `border-bottom`, and each tab used
`margin-bottom: -1px` to pull its 2px indicator down over it. A border sits outside the scroll
area, so the tabs overflowed it by 1px vertically and the strip got a vertical scrollbar.
Windows draws that with up/down arrows. macOS hides scrollbars until you scroll, so it doesn't
show there.

**Fix.** elyui `projects/elyui/src/lib/components/tab/tab.css`:
- The rail is now `box-shadow: inset 0 -1px 0 var(--color-border-gray-idle)` instead of a
  border. An inset shadow is drawn inside the box, under the tabs.
- `margin-bottom: -1px` is removed from `.tab`. The 2px indicator still covers the rail, with
  nothing overflowing.
- `.tabs.borderless` now clears the shadow (`box-shadow: none`) instead of the border colour.

The strip's height is unchanged, since the tab no longer overlaps but the rail no longer adds
height either.

**Verify.** After installing `0.9.2`:
- CMS `/course`: no arrows or scrollbar on the tab strip.
- The grey rail runs full width, and the selected tab's accent underline sits on it, 2px, with
  no gap or double line.
- Switching tabs still works, by click and by arrow keys.

---

## 9. Row action colours by what the action does

- **Date:** 2026-10-24
- **Area:** `ely-data-row` action buttons, all lists in both apps
- **Repos:** AMS, CMS (no elyui change; `RowActionConfig.variant` already existed)
- **Status:** awaiting verification

**Change.** Every action was neutral, except CMS Users, where every action took the *user's
status* colour (all green for an active user, including Deactivate). Each action now takes the
colour of what it does:

| Meaning | Variant | Actions |
| --- | --- | --- |
| Look, no change | neutral (default) | View Detail, Details, Changes History, Transactions |
| Edit | `primary` | Update, Create a Copy |
| Move forward / confirm | `success` | Approve, Activate, Release, Return, Confirm Returns |
| Remove / stop | `danger` | Delete, Deactivate, Cancel |

elyui's own demo already uses `danger` for Delete. `primary` and `success` are the same green
(`#539364`) in both apps today. They're kept apart in the code so they can diverge later.

**Where.**
- AMS: `services/equipment.service.ts` (`getRowData`), `services/borrow.service.ts`
  (`getRowActions`)
- CMS: `services/course.service.ts` (course + offering rows), `services/location.service.ts`,
  `services/user.service.ts`. In users, the actions no longer use `USER_STATUS_VARIANT`, and the
  Status badge still does.

**Verify.**
- AMS `/inventory`: Update and Create a Copy are green, and Details and Changes History are neutral.
- AMS `/borrowed-equipment` with Enable Cancel on: Cancel is red. Approve, Release, Return
  and Confirm Returns are green where they appear.
- CMS `/course`: Update green, Delete red, on both tabs (offerings have no Delete). `/location`:
  the same.
- CMS `/user`: Update green, Deactivate red (active user), Activate green (inactive user),
  View Detail neutral. The Status badge colours are unchanged.
- Every action still does what it did, since only the colour changed.

---

## 10. elyui: muted text column; CMS offering schedule

- **Date:** 2026-10-24
- **Area:** `ely-data-row` text columns. Used first by the Schedule column on CMS
  `/course`, Course Offerings tab.
- **Repos:** elyui (feature), CMS (one line, after the bump)
- **Status:** awaiting release (elyui `0.9.2`). CMS line not applied yet (see below).

**Change.** Schedule should read as secondary detail: italic, grey, smaller. elyui's data row
had no per-column styling, so there's a new opt-in instead of an app-side CSS override, which
would have had to target the 5th column by position:
- `models/ui/data-row.model.ts`: `RowColumnConfig.muted?: boolean`, for `type: 'text'` only.
- `components/data-row/data-row.html`: the text column gets `[class.col--muted]="column.muted"`.
- `components/data-row/data-row.css`: `.col--text.col--muted` sets italic,
  `--color-text-gray-light` (the title subtitle's colour), and `font-size:
  var(--row-muted-font)`. That's one step below the body font: xs→xs, sm→xs, md→sm, lg→sm.
- Demo (`src/app/app.ts`, `demo-snippets.ts`): a muted "Checked" column in the data-row example.

It's an added API, so semver would call it a minor release (`0.10.0`). It ships in the
`0.9.2` already in progress, as agreed.

**CMS step, after installing 0.9.2.** In `services/course.service.ts`,
`getCourseOfferingRowData`, change the Schedule column to
`{ id: 4, type: 'text', header: 'Schedule', content: schedule, weight: 1, muted: true }`.
It isn't applied yet: against 0.9.1, `muted` is an unknown property in a `RowColumnConfig[]`
literal, and TypeScript would fail the whole CMS build.

**Known concern: contrast.** At the default `sm` row size, muted text is 10px
`#adb5bd` on white, about 2.1:1. It's the same colour as the existing title subtitles, but
smaller. Fine for decoration, weak for information people need to read. Watch it when
verifying.

**Verify.** After installing 0.9.2 and applying the CMS line: on CMS `/course`, Course Offerings tab, each
schedule line is italic, light grey and smaller than Instructor/Offer Code. Nothing else in
any list changes.

---

## 11. Borrow form fields: underline style

- **Date:** 2026-10-24
- **Area:** AMS `/borrow` → Open Borrow Form (`class-schedule` in the drawer)
- **Repos:** AMS
- **Status:** awaiting verification

**Change.** All six form fields (Class/Subject and Purpose autocompletes, two datepickers, two
time inputs) now use the same underline style as the toolbar searches and the login dialog:
`class="field-underline"` + `[hasRadius]="false"`. Before, they were boxed with a grey fill.

`field-underline` was an `ely-input`-only rule. In AMS's `src/styles.css`, both selectors (base
and `:focus-within`) now also cover `ely-autocomplete` and `ely-datepicker`. All three
components have the same `.field__box` markup and the same (0,2,0)/(0,3,0) rules, so the
specificity note in the comment still applies unchanged.

**Verify.** `/borrow` → Open Borrow Form:
- Every field is an underline, with no box or fill.
- Focus turns the line green.
- The autocomplete dropdowns still open and select.
- The datepicker calendar still opens.
- The time inputs still accept a time.
- Submitting with a missing field still shows "Please fill out all details."

---

## 12. Borrow form: course offering detail, reworked

- **Date:** 2026-10-24
- **Area:** `shared/course-offer-detail-card`, shown in the borrow form after picking a
  class/subject (its only use)
- **Repos:** AMS
- **Status:** awaiting verification

**Before.** A filled green box (`#cbe7d2` / `#324f2f`, hardcoded) of 10px text lines like
"Offer Code: …", "Course: CODE Title", "Instructor: …", "Schedule:" followed by the
times. The labels and values had the same weight, so nothing stood out. At 10px it was the
smallest text on the page.

**After.**
- **Head:** the course title (bold, primary green), then `COURSE-CODE · OFFER-CODE` in grey.
- **Then two label/value rows:** Instructor (falls back to "Unassigned", since instructors can
  populate to null) and Schedule, one line per meeting (`Mon 08:00 – 10:00`). There's a
  "No schedule set" fallback.
- **Style:** a callout with a 3px primary left border and no fill, so it sits inside the
  form's card without being another box.
- **Tokens:** text at `--font-size-sm`, colours from tokens (`--color-text-primary-strong`,
  `--color-text-gray-strong`, `--color-border-primary-idle`) instead of hex.
- **Null safety:** title and codes go through the `displayName` pipe, which is null-safe.

**Verify.**
- `/borrow` → Open Borrow Form, then pick a class: the callout shows the title, codes,
  instructor and schedule lines.
- Pick an offering with no instructor: "Unassigned".
- Pick one with several meetings: one line each.

---

## 13. Borrow page audit: findings (not yet changed)

- **Date:** 2026-10-24
- **Area:** AMS `/borrow`, whole page
- **Status:** open. These are decisions to make; nothing below is changed yet.

**Backgrounds: the main question.** The page currently stacks four surface colours, and none
of them was chosen with the others in mind:

| Surface | Colour | From |
| --- | --- | --- |
| Page (`body`) | Material surface, about `#f9f9ff` (bluish white) | `custom-theme.scss`. `background-color: var(--bg)` is commented out |
| Drawer container + drawer | `#e1e8d7` (grey-green slab, full width) | `mat.sidenav-overrides` in `custom-theme.scss`. `/borrow` is the only `mat-drawer` in the app |
| Equipment cards, added-equipment cards, form card | `--card-bg` `#fcf8eb` (cream) | component CSS |
| Form card border | `--accent` `#f1b12b` (gold) | `class-schedule.component.css` |

Recommendation: drop the slab. Make the drawer container and content transparent so the
equipment grid sits on the page background like every other list (Inventory and Borrowed
Equipment have no slab). Mark the drawer panel off with a 1px left border instead of a fill.
Give the cream cards a 1px `--color-border-gray-idle` border so they keep their edge on the
lighter background. Separately, decide whether `body` should go back to `--bg` (`#fcfdf8`,
green-tinted) to match the header and dialogs, instead of Material's bluish surface. That one
is app-wide, not borrow-only.

**Form (`class-schedule`).**
- Every field has a section heading and a label saying the same thing: "Purpose" heading over
  "Purpose*", "Start Date of Use" over "Start date". The first heading, "Subject and
  Purpose", sits over only the subject field, because Purpose has its own heading. Keep one
  of the two (labels are the accessible one).
- Required markers are inconsistent: `*` on Class/Subject, Purpose and both times, but not on
  either date, though all six are `Validators.required`.
- ~~Submit Request is `variant="accent"`, tonal: a light-blue button, the only blue on the page.~~ Done in #14.
- The card uses legacy tokens (`--accent`, `--card-bg`, `--primary-700`) where the rest of the
  audit moved to `--color-*`.

**Equipment card.**
- `.equipment-name` declares `font-size` and `font-weight` twice (13px/500, then 14px/600),
  so the first pair is dead.
- The `mat-icon { … }` rule in the card's CSS can't reach inside `ely-icon` (emulated
  encapsulation), so it's dead too.
- `<img>` has no `alt`.

**Added-equipment card (drawer).**
- `.quantity` has `cursor: pointer` but isn't clickable.
- `<img>` has no `alt`.

**Page / drawer.**
- Empty states are bare text: "No items." is unstyled, and "No equipment added yet." is a
  centred span.
- `.bottom-action-wrapper` in `borrow.component.css` is unused.
- "Open Borrow Form" toggles the drawer, but the label never changes to "Close…".
- The drawer is `mode="side"` at a fixed 320px with no small-screen fallback (`mode="over"`),
  so on a phone it squeezes the equipment grid.
- `borrow.component.ts` `onSubmitRequest` has a leftover `console.log('payload', …)`.

---

## 14. Borrow form: Submit Request styled like Register

- **Date:** 2026-10-24
- **Area:** AMS `/borrow` → borrow form's Submit Request
- **Repos:** AMS
- **Status:** awaiting verification

**Change.** Submit Request was a tonal `accent` button (light blue, the only blue on the
page). It's now the header Register look: filled brand gold (`--color-text-brand`) with dark
brown text (`--color-text-on-brand`).

**How.** The Register rule in AMS's `src/styles.css` now also matches a reusable class,
`ely-button.btn-brand .btn-custom.filled:not(:disabled)`, so there's no second copy of the
colours. The button has `class="btn-brand"` + `appearance="filled"`, and `variant="accent"` is
dropped since the rule overrides it. `:not(:disabled)` is only on the shared selector: it
keeps elyui's grey disabled state, which the (0,3,1) rule would otherwise beat. The header
Register is never disabled, so its selector is unchanged. CMS has no `btn-brand` yet, since
nothing there needs it.

**Verify.**
- `/borrow` → Open Borrow Form: Submit Request is a full-width gold button with dark brown
  text, matching Register on the logged-out header.
- Submitting still works, and so does the empty-field error.
- The logged-out header Register looks unchanged.

---

## 15. Toolbar filter badges: borderless

- **Date:** 2026-10-24
- **Area:** Filter badges in all six list toolbars. AMS: inventory, borrow,
  borrowed-equipment. CMS: course, location, user.
- **Repos:** AMS, CMS (no elyui change, no CSS)
- **Status:** awaiting verification

**Change.** Filter badges drop their 1px outline and keep the soft grey fill: elyui's own
`[hasBorder]="false"` on each toolbar `ely-badge`. That's a template change only.

(First pass added an app-side `badge-outline` class plus a global rule to remove the fill
instead. It was replaced before commit, since elyui already has the input for this, and no
global override is needed.)

Not applied to the status/condition badges inside data rows. Those keep their borders.

**Verify.**
- AMS `/inventory`, `/borrow`, `/borrowed-equipment` and CMS `/course`, `/location`,
  `/user`: apply a filter or search. The badge is a grey chip with no outline, and its close
  icon still clears the filter.
- Row status badges are unchanged.
