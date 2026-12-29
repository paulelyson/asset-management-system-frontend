---
paths:
  - "projects/elyui/src/lib/**"
  - "projects/elyui/styles/**"
  - "projects/elyui/src/public-api.ts"
  - "src/app/**"
---

# Design

## The Badge standard

`projects/elyui/src/lib/components/badge/` is the reference for a finished component. New and enhanced CSS
follows it:

- **Nothing that scales with `size` is a hardcoded pixel value.** Padding, border radius, gap and font size come
  from a `--<property>-xs/sm/md/lg` variable (`--padding-*`, `--border-radius-*`, `--gap-*`, `--font-size-*`),
  referenced once per size class.
- **No hardcoded colours.** Background, text and border come from `--color-bg-*`, `--color-text-*` and
  `--color-border-*`. No literal hex or rgb in a component's `.css`.
- **Fixed structural values stay hardcoded.** Badge's `min-width: 40px` is a layout constraint, not a token. Only
  what scales with `size` or varies with `variant` or theme becomes a variable.
- **A new token is defined once, in `projects/elyui/styles/elyui.css`**, never in the demo's `src/styles.css`,
  which doesn't ship. A size token gets all four sizes.
- **A component with a border gets `@Input() hasBorder: boolean = true`**, so a consumer can go seamless.
- **A component with a focus glow gets `@Input() hasFocusGlow: boolean = true`.**

## Conventions

- One folder per component: `lib/components/<name>/<name>.ts`, `.html` and `.css`, with no `.component` suffix.
  Shared types go in `lib/models/ui/<name>.model.ts`.
- The selector is `ely-<name>`. The class is the bare name, except `TextInput` (`ely-input`), because `Input`
  collides with Angular's decorator.
- Most components take `size: Size` and `variant: Variant`, from `common-config.model.ts`.
- **A component or type that isn't in `public-api.ts` doesn't exist for a consumer.**
- The library imposes no font. It inherits the app's, so no component declares a `font-family`.

## What still sits on Material

`MatTooltip` (Icon, Toggle, Button), `MatIcon` (Icon), `MatBadge` (Toggle) and `MatSnackBar`. Nothing uses
`mat-form-field`. Our own `Tooltip` directive exists to replace `MatTooltip`, and that swap hasn't been made.

## Two things that fail quietly

- **An overlay renders on `document.body`**, outside the component's host. Its tokens work only from `:root`, and
  its global CSS goes in `elyui.css`. Menu, Tooltip and Snackbar are all like this.
- **Form controls implement `ControlValueAccessor` by hand**, so they own `writeValue`, `registerOnTouched` and
  `setDisabledState`. SegmentedControl is not a form control yet.

## The demo page

Each example in `src/app/app.html` has its source as a string in `src/app/demo-snippets.ts`. Change both in the
same edit. The published component docs are `projects/elyui/README.md`. The root `README.md` is about this
workspace.
