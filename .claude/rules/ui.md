---
paths:
  - "src/app/**/*.html"
  - "src/app/**/*.css"
  - "src/styles.css"
  - "src/custom-theme.scss"
  - "src/app/services/dialog.service.ts"
  - "src/app/modules/shared/**"
---

# UI

## elyui first

Buttons, badges, inputs, dropdowns, tabs, rows, the navbar, menus and snackbars come from
`@paulelyson/elyui`. Check there before writing a component.

- **What we can import is what the installed package exports**:
  `node_modules/@paulelyson/elyui/types/paulelyson-elyui.d.ts`. elyui's own source can be ahead of the
  version published to npm.
- A bug in an elyui component is fixed in elyui, then published, then bumped here. Hand it over as text.
- An app-side override of elyui goes in `src/styles.css`, under the matching "Commons" section. Global
  styles reach a component's internals without `::ng-deep`. Read the specificity notes there first,
  because elyui's own selectors carry an extra attribute.
- `modules/shared/` holds only what elyui doesn't have: the header, the dialogs, `empty-placeholder` and
  `course-offer-detail-card`.

Material is used directly for `MatDialog`, `mat-divider`, and the drawer on `/borrow`.

## Colour and spacing

Use the semantic tokens in `src/styles.css` (`--color-bg-*`, `--color-text-*`, `--color-border-*`), never a
literal hex in a component's CSS. `--accent`, `--card-bg` and `--primary-700` are legacy names, so don't
use them in new CSS.

- `field-underline` with `[hasRadius]="false"`: the underline field style. Both parts are needed.
- `btn-brand` with `appearance="filled"`: the gold button.
- Row action colours follow what the action does, not the status of the row.

## Dialogs

- Every dialog is opened through `DialogService`, and its `open…` method returns `afterClosed()`.
- **One dialog component serves create and update.** `openUpdateEquipmentDialog(equipment, action)` takes
  the action beside the record, which is also how "Create a Copy" works. Don't build separate create and
  edit dialogs.

## Templates

`@if` / `@for` / `@switch`, never `*ngIf` / `*ngFor`. Every list has an `@empty` block.

Visual patches and open findings are logged in `docs/DESIGN-AUDIT.md`, one numbered entry per patch.
