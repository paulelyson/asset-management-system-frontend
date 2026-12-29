# elyui

> **Read [docs/known-issues.md](./docs/known-issues.md) first.** It is the single source of truth for defects
> found and deliberately deferred. The two apps that consume this library, and the decisions that touch all
> five repos, are in `../asset-management-system-frontend/docs/PROJECT-SYNC.md`.

## Overview

An Angular component library, published to npm as **`@paulelyson/elyui`** (ng-packagr, Angular Package
Format). The AMS frontend and the kurikula frontend both use it, so a bug here is a bug in two apps.

The repo is a workspace with two projects:

- **`projects/elyui/` is the library, and the only thing that ships.** Its `package.json` holds the version
  that matters. `src/public-api.ts` is what consumers can import, and `styles/elyui.css` is the shipped theme.
- **The root `src/` is the demo app**, on `localhost:4200`. It imports the library through the `elyui` path
  mapping, the way a consumer would. It is `private` and never published. A push to `main` deploys it to GitHub
  Pages.

- **Angular 21, standalone components.** Angular, the CDK, Material and the router are peer dependencies.
- **Anything in `projects/elyui/src/` ships.** A stray `console.log` fires in every consumer's browser.
- **There is effectively no test coverage.** The one spec is the demo's. The demo page is where I test.

**The one thing to internalize: the demo can be ahead of npm.** It builds from source, while the apps get only
what was published and then bumped there. A fix is not in the apps until both have happened.

A shadcn-style copy-source CLI and registry was considered and is **deferred on purpose**. See
[docs/registry-design.md](./docs/registry-design.md). Revisit it only if this goes open-source and people ask
for it.

### Design philosophy

**Material or CDK behaviour, dressed in our own minimalist CSS.** Material is being reduced on purpose: build on
the CDK, or by hand, and don't add a new Material import without raising it.

1. **Minimalistic look.** No ripple, no default backgrounds, no ornamentation. Flat and clean by default.
2. **Theming through CSS variables only.** Every colour can be overridden by setting a variable. No rebuild and
   no Material theming API on the consumer's side.
3. **Full control over focus glow.** A component exposes a way to turn it off, and never forces it.
4. **DX first.** Using a component is one line of HTML with sensible defaults. The verbosity lives in here,
   never in the consumer's template.

**Badge is the reference standard** for a finished component. See `design.md`.

## Operating rules

These are hard constraints from the repo owner. They override any default instinct to be helpful by
"just checking". **I** is the developer, **you** is Claude.

- **Never run the app, tests, or any shell command to verify a change.** No `npm run`, `npm start`,
  `npm test`, `npx`, `ng`, `ng-packagr`, `tsc`, `vitest`, `prettier` or `curl`. I do all testing and every
  `npm` command by hand. Settings deny the `npm`, `npx` and `ng` ones; do not look for a way around it,
  including chaining one behind `cd … &&`.
- **Never run `npm publish`, or any command that writes to a registry. Ever.** You may prepare a release by
  bumping `projects/elyui/package.json` and updating the docs, then tell me the commands. See `publishing.md`.
- **Shell is Git Bash, never PowerShell.** The PowerShell tool is denied in `.claude/settings.json`,
  even when the harness offers it. Every command is POSIX, because I will not audit what I cannot
  read.
- **Prefer the built-in tools over shell for reading and searching.** Glob to find files, Grep to
  search, Read to open one, not `find`, `grep`, `cat` or `sed -n`. The `.env` deny rules cover those
  tools only: a `cat` of the same file is a different tool and a different rule. Shell stays right for
  read-only git, for `rm`/`mv`, and for checking what is installed (`npm ls`).
- **No scripts.** `python`, `py`, `pip` and `node` are all denied in settings. If a job really needs
  one, say what it would do and hand me the Node version to run.
- **Git is read-only: never run a git command that writes or moves files.** No `commit`, `add`,
  `checkout`/`switch`, `branch`, `merge`, `rebase`, `stash`, `reset`, `restore`, `rm`, `mv`, `push` or
  `tag`. I do all of those myself, so never offer to commit either. Reading is encouraged: `git log`,
  `git show`, `git status`, `git diff`. Check the history for message style before drafting one.
- **Never touch a real `.env` file.** No reading, editing, creating or deleting, here or in any sibling
  repo under `personals/`. `.claude/settings.json` denies the known names (`.env`, `.env.local`,
  `.env.*.local`, `.env.development`, `.env.production`, `.env.prod`, `.env.staging`, `.env.test`) and
  leaves `.env.example` open. A new secret file name gets added there, for both `Read` and `Edit`,
  before the file is created. Shell is not a loophole: `cat`, `rm`, `sed -i` and a `>` redirect are the
  same prohibition.
- **This session owns this repo only.** The siblings under `../` are readable for reference and never
  edited, not even for a one-line fix. When a change here needs one there, hand it over as text: the
  repo, the file, what to change and why. I take it to that repo's own session.
- **The cross-repo docs live in the AMS frontend**, under
  `../asset-management-system-frontend/docs/`: `PROJECT-SYNC.md` (facts, decisions, priorities),
  `BACKLOG.md` (the checklist) and `DESIGN-AUDIT.md` (visual patches). When a change here makes one of
  them wrong, hand me the exact line to add or replace.
- **After editing, summarise.** Say what changed and what I should test, handed over as
  [Handing over tests](#handing-over-tests) describes. Never claim anything is verified, because
  nothing was run.
- **Work stops at phase boundaries.** When work spans phases, finish the phase, hand me the commit
  message as text, and stop. Don't start the next phase until I say so.
  Name the next phase and its effort: high for planning, form-control plumbing, keyboard and overlay
  behaviour, and anything that changes the public API; medium for shells, inputs, skins and docs.
  Migration is stricter: one component per go signal, below.
- **Commit messages use conventional prefixes, exactly five:** `feat` (new capability), `fix` (bug fix),
  `refactor` (restructuring or restyling with no new capability), `docs` (documentation only), `chore`
  (tooling, config, dependencies, releases). The format is `type(scope): subject`, and the scope is the
  component touched: `button`, `data-row`, `menu`, `theme`, `demo`. A version bump is
  `chore(release): 0.9.3`. No `Co-Authored-By` trailer (`includeCoAuthoredBy` is false).
- **One prefix per commit.** When a step touches more than one kind of change, hand over one message
  per prefix and list the files that go in each. I commit them separately. `feat:`/`fix:`/`refactor:`
  is source code. `docs:` is the docs, CLAUDE.md and `.claude/rules/`. `chore:` is tooling and
  settings. A package install (`package.json` + `package-lock.json`) is its own `chore:` commit, never
  folded into the feature that needs it.
- **Dependencies and folder structure are mine.** If the work needs a package this repo doesn't have,
  name it and give me the install command. Don't add stores, caches, path aliases or other
  abstractions beyond what is established without raising it first.
- **The skeleton layer is yours to write.** Don't hand me `ng g` commands. Create the component and its
  demo entry yourself, as the generator would, and nothing beyond layer 1 of [How we build](#how-we-build).

### Migrating a component: strict rules

Migration goes **one component at a time, only on my explicit go signal.**

1. **Never copy a component unless I explicitly tell you which one to copy.**
2. Copy exactly **one** component per instruction. "Copy the button component" means the button only, not its
   siblings.
3. After copying it, **stop and wait for my next instruction.** Don't go on to the next one, suggest batching,
   or queue up work.
4. If it depends on a component that isn't here yet, report that and wait. Don't copy the dependency.
5. Before writing any file, say briefly which files you will copy and where. If anything is ambiguous, wait for
   my confirmation.
6. The order and the pace are mine. Execute one step, then hand control back.

Classifying the source first, and what is left to migrate, are in `migration.md`.

### Handing over tests

**`/skip-tests` skips this section for the one prompt it starts, and no other.** The step is built and
summarised as usual, with one closing line naming what the end-to-end run must cover for it. A prompt
without it gets the full handover, whatever the prompt before it did.

Tests are handed over whole, as steps on the demo page that I can follow without opening the code. Each step
gives:

1. **Where.** `http://localhost:4200`, the component's section, and the label of the example block.
2. **What to do.** The exact click, key or text, in order.
3. **What should show.** The look, the emitted value or the state that appears, and what must not.
4. **For a theme check, the exact CSS** to paste into DevTools, with the variable and its value.

```
1. http://localhost:4200, the Badge section, block "Sizes"
   Four badges in a row: xs, sm, md, lg. Text and padding grow from left to right.

2. Same section, block "Border"
   "bordered" has a thin green border. "seamless" has none.

3. DevTools → Elements → :root, add
   --color-bg-primary-idle: #ffd6e7;
   Every primary badge turns pink with no reload. The danger badges do not change.

4. Block "Events — (closed)". Click the × on "dismiss me".
   The text beside it changes from "click the × to emit" to "closed → undefined". (Known issue #2: it should emit a value.)
```

- **Every value is concrete and shaped like the real thing**: a full name, an equipment name, a department
  code. Never `123` or `test`.
- **A test that needs more than one action is numbered steps, in run order.**
- **Cover whichever of these the component has:**
  - every size (`xs`, `sm`, `md`, `lg`) and every variant;
  - disabled, read-only, empty, and a label too long to fit;
  - the keyboard alone: Tab to it, Enter or Space, arrow keys, Escape, and a visible focus ring;
  - `hasBorder` off, and the focus glow off;
  - a form control bound three ways: `[formControl]`, `[(ngModel)]` and the plain `[value]` input, including
    `touched` after a blur and `disabled` set from the control;
  - an overlay near the edge of the window, and inside a scrolling container;
  - about 480px wide.
- **End with what to recheck in the apps** once the version is published and bumped there: the app, the page
  and what to look at. For example: "AMS, `/inventory`: the filter badges in the toolbar, which are borderless".

### How work gets picked up

I name a known issue ("known issue #2"), a component to migrate, or a change one of the apps needs. The flow is
always:

1. **Read the entry first**: [docs/known-issues.md](./docs/known-issues.md), then the component's section in
   [the published README](./projects/elyui/README.md).
2. **Then check it against the code.** If the entry is wrong or already fixed, say so before building.
3. **Stop and ask when the public API is in question**: a renamed input, a changed default, or markup that would
   move a consumer's layout.
4. **Check who uses it.** Grep both apps (`../asset-management-system-frontend/src/`,
   `../kurikula-frontend/src/`) for the selector and for overrides in their `styles.css`. Name what would break.
5. **Then build, one layer at a time**, per [How we build](#how-we-build), stopping after each.

**A defect I decide not to fix now goes in `docs/known-issues.md`**, not only in the conversation: what is
wrong, why it matters to a consumer, how to reproduce it, and the intended fix. When it is fixed, delete the
entry instead of marking it done. Check that file before proposing a release, and tell me if anything in it
blocks publishing.

## How we build

**Walking skeleton first, then escalate.** This is for a new component, or a large addition to one. A migrated
component follows the strict rules above instead.

| # | Layer | What lands |
|---|---|---|
| 1 | Shell | The component with static markup, its export in `public-api.ts`, and a demo section showing it |
| 2 | API | Inputs, outputs, and the types in `lib/models/ui/`, with defaults that make one line of HTML work |
| 3 | Skin | The CSS, on tokens only, to the Badge standard. New tokens go in `projects/elyui/styles/elyui.css` |
| 4 | Behaviour | The Material or CDK behaviour, and `ControlValueAccessor` if it is a form control |
| 5 | Hardening | Keyboard, ARIA and focus, small screens, the published README entry and the remaining demo examples |

Do not skip ahead, and do not deliver layers 1–5 in one pass. Each layer is a place where I open the demo and
confirm it before the next one goes on top. When asked for a new component, build the layer that is next, not
the finished thing.

**An example in `src/app/app.html` and its snippet in `src/app/demo-snippets.ts` change in the same edit.** They
are paired by hand, and nothing catches a mismatch.

### Escalate in place, extract last

A shared piece (a directive, a service, a util, common field CSS) follows the same principle on a different
ladder. Everything starts in the one component that uses it.

| # | What lands | What I confirm |
|---|---|---|
| 1 | The piece, wired in and doing nothing yet | The component still looks and behaves the same |
| 2 | A hardcoded behaviour in the same file | It fires |
| 3 | The real logic, still in the same file | The behaviour is correct |
| 4 | Then extract it to its own file, imports updated | Nothing changed, it is a pure move |
| 5+ | Widen to the other components, one per commit | Each addition on its own |

Each row is one commit. A piece is exported from `public-api.ts` only when a consumer needs it, because
everything exported is API we have to keep.

### Placeholders for undecided numbers

A number the component needs before anyone has decided it (a delay, a maximum file size, a breakpoint) becomes
an input or a token with a default, so a consumer can change it. Mark the default
`// PLACEHOLDER: pending sign-off, see docs/known-issues.md` and add an entry there in the same commit.

### Naming files under `docs/`

- **A new `.md` file under `docs/` is named `<YYYY-MM-DD>-<name>-<status>.md`**: the day it was
  created, a kebab-case name, then its status. For example `2026-12-27-dashboard-plan-draft.md`. Files that
  predate the rule keep their names unless I ask.
- **The status is one of** `draft`, `in-progress`, `done`, `deferred`, `blocked`, `deprecated`. No other
  word. `deprecated` covers both "dropped" and "replaced"; the doc's own header names its replacement.
- **A status change renames the file.** Use `mv`, never `git mv`, because staging is mine. Update every
  link to it in the same `docs:` commit (Grep for the old name). The date stays the creation date.

## Coding style (TypeScript)

These apply to **new code**. Existing code that predates them moves over only when I ask, never as a
drive-by.

- **Explicit return types and parameter types on every function.** No implicit `any`.
- **Constructor parameters sit on consecutive lines**, with no blank line between them. A decorator or
  a comment stays on the line directly above its parameter.
- **An object passed to one of our own methods is built first, as a typed const, then passed.** Library
  calls stay inline. The type is the callee's parameter type, and an anonymous inline type gets named.
  Every property is written out: `userId: userId`, never shorthand `{ userId }`. One or two fields stay
  on one line; three or more go one per line.
  - Good: `const config: ISnackBarConfig = { type: 'success', icon: 'check', message: [text] };` then
    `this.snackbarService.openSnackbar(config)`
  - Bad: `this.snackbarService.openSnackbar({ type, icon, message: [text] })`
- **A computed value gets its own typed const** before it goes into a call argument or an object field.
  Computed means a nested call, a chain (`.map(…)`, `.filter(…)`), a ternary, a `??` or a template
  literal. A variable, a property read, a literal, or a single simple call goes in directly.
- **Lines that prepare one call are one block, with no blank line inside it**: the computed values, the
  const built from them, then the call. Blank lines go between blocks.
- **A helper does only what its name says.** A side effect the name doesn't announce stays at the call
  site, so the caller reads in order.
- **`@Input()` and `@Output()` decorators, not `input()` and `output()`.** Use the signal form only when a
  feature genuinely needs it, and say so.
- **An input's default is its initializer**, typed: `@Input() size: Size = 'sm';`. Not a `??` in the template.
- **Config and model parameters stay whole.** Read each field into its own typed const. No destructuring, in
  the signature or the body.
- **Follow the components already here** for file naming, folder structure and import style. Inside
  `projects/elyui/src/lib/`, imports are relative. The demo imports from `elyui`.
- **Consistency with the existing code beats a newer idiom.** When in doubt about a style decision, ask me.
- **Formatting is Prettier at 100 columns, and I run it.**

### Comments

**The default is no comment.** Code that needs one is usually code that should be clearer instead.
Write one only when a competent reader would otherwise get it *wrong*, not because something was
interesting or took a while to work out.

**One line.** If it does not fit, it belongs in [docs/](./docs/), not the source. **Form-control plumbing, focus
and overlay code may take three**, where the danger is silent: a control that never reaches `ng-touched`, a
panel clipped by its own container. A comment on a public input is documentation: it reaches the consumer's
editor, so write it for them.

**Say what it is for, not what it does.** The signature already says what it does.

| Delete | Because |
|---|---|
| `// Emits the closed event.` | the method is called `onClosed` |
| `/* Size: sm */` | the selector is `.badge-container.sm` |
| `// The size of the badge.` | the field is `size: Size = 'sm'` |

**Assume a senior reader.** Never restate a type, a signature or an obvious call. Leave the longer
comments already in the code alone unless I ask.

**Show the value, don't describe it.** Where the thing a reader gets wrong is the shape of an input, show one:

```ts
// tabs takes plain labels or full options:
//   ['Details', 'History']  |  [{ label: 'Details', value: 'details', icon: 'info' }]
```

## Where the rest lives (`.claude/rules/`)

Each file loads by itself when a file matching its `paths:` is read or edited. For a docs-only task,
Read the one that matches. When a section changes, update its rules file in the same `docs:` commit.

| File | Holds |
|---|---|
| `design.md` | The Badge standard, tokens, what is still on Material, the demo page |
| `migration.md` | Classifying a source component, and what is left to migrate |
| `publishing.md` | Versions, the release traps, what the apps do after a publish |

## Out of scope unless I ask

- Renaming a component or a file during migration.
- Adding features to a component while copying it.
- Changing `projects/elyui/styles/elyui.css` when the task doesn't need it. Every consumer gets that file.
