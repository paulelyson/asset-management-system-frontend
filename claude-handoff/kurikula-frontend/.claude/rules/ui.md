---
paths:
  - "src/app/**/*.html"
  - "src/app/**/*.css"
  - "src/styles.css"
  - "src/material-theme.scss"
  - "src/app/services/dialog.service.ts"
  - "src/app/shared/components/**"
---

# UI

## elyui first

Buttons, badges, inputs, dropdowns, tabs, rows, the navbar, menus and snackbars come from
`@paulelyson/elyui`. Check there before writing a component.

- **What we can import is what the installed package exports**:
  `node_modules/@paulelyson/elyui/types/paulelyson-elyui.d.ts`. elyui's own source can be ahead of the version
  published to npm.
- A bug in an elyui component is fixed in elyui, then published, then bumped here. Hand it over as text.
- An app-side override of elyui goes in `src/styles.css`, under the matching "Commons" section. Global styles
  reach a component's internals without `::ng-deep`. Read the specificity notes there first, because elyui's own
  selectors carry an extra attribute.
- `shared/components/` holds only what elyui doesn't have: the header and the dialogs.
- Material is used directly for `MatDialog` only.

**Keep the header, toolbars and login dialog in step with AMS.** A visual change that applies to both is handed
over for that repo too.

## Colour and spacing

Use the semantic tokens in `src/styles.css` (`--color-bg-*`, `--color-text-*`, `--color-border-*`), never a
literal hex in a component's CSS. `field-underline` with `[hasRadius]="false"` is the underline field style, and
both parts are needed.

## Dialogs

- Every dialog is opened through `DialogService`, and its `open…` method returns the `afterClosed()` stream.
- **One dialog component serves view, create and update**, by an `action` passed beside the record:
  `openCourseDialog('update', course)`. Don't build separate dialogs.
- It closes with the record the server saved, or `undefined` on cancel.
- A delete goes through `openConfirmDialog()` first.

## Templates

`@if` / `@for` / `@switch`, never `*ngIf` / `*ngFor`. Every list has an `@empty` block. Create is a toolbar
button; update and delete are row actions.
