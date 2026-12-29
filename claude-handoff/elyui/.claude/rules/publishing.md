---
paths:
  - "projects/elyui/package.json"
  - "projects/elyui/ng-package.json"
  - "projects/elyui/README.md"
  - "README.md"
  - "docs/known-issues.md"
  - ".github/workflows/**"
---

# Publishing

**You never publish. I do, by hand.** The full procedure is in the root [README.md](../../README.md), under
"Publishing to npm". Point to it when I ask how, and keep it current when the process changes.

You may prepare a release: bump `version` in `projects/elyui/package.json`, update the docs, and hand me the
commands.

## Before proposing a release

1. Check `docs/known-issues.md`, and say whether anything in it blocks publishing.
2. Look for debug code in `projects/elyui/src/`. All of it ships.
3. Remind me to run `npm run build:demo`. Its production build catches what `npm start` doesn't.

## Which number

| Change | Bump |
|---|---|
| A fix, docs or internal cleanup, with nothing new in the public API | patch |
| A new component, input, output or exported type | minor |
| A renamed or removed input, a changed default, or markup that can move a layout | minor, and say plainly that it breaks |

Before 1.0, a minor bump is the strongest signal there is. `^0.9.1` does not pick up `0.10.0`. A published version
can never be replaced, so even a README fix needs a new number.

## Traps

- **`dist/elyui/package.json` is generated.** A version bump does nothing until `npm run build:lib` runs again.
- **A `.tgz` left in `dist/elyui/`** by `npm pack` gets bundled into the next publish.
- **`git push` deploys the demo, not the package.** They are independent.

## After a publish

Both apps have to bump before they get it. Hand over the install command for each
(`npm install @paulelyson/elyui@<version>`), the pages to recheck, and any app-side override in their
`src/styles.css` that the change makes unnecessary. If the change was a bug tracked in PROJECT-SYNC or
DESIGN-AUDIT, hand me the line to update there.
