# Kurikula (CMS Frontend)

> **Read `../asset-management-system-frontend/docs/PROJECT-SYNC.md` first.** It covers all five live
> repos, the priority order and the decisions already made. This repo's own work is in
> [docs/PHASE-4-UNBREAK.md](./docs/PHASE-4-UNBREAK.md) (what exists and is wrong) and
> [docs/PHASE-5-PRODUCT.md](./docs/PHASE-5-PRODUCT.md) (what doesn't exist yet). Check them before
> "fixing" something that looks broken, because several items are deliberate or parked on a decision.

## Overview

Angular frontend for the curriculum CMS of a university: users, courses, course offerings and locations,
plus public registration for the whole system. It talks to `kurikula-backend` (NestJS) on
`localhost:3001` and runs on `localhost:4201`. It does **not** talk to the AMS backend.

- **Angular 21, standalone components**, zoneless by Angular 21's default.
- **UI is `@paulelyson/elyui`**, our own published library, with Angular Material underneath for dialogs.
- `jwt-decode` reads the token client-side. `rxjs` is for streams that aren't local component state.
- **No path aliases.** Every import is a relative path.
- **There is effectively no test coverage.** The one scaffold spec, `app.spec.ts`, asserts an `<h1>` that
  `app.html` doesn't have. My manual test is the only safety net.

**The one thing to internalize: the URL is the store.** Filter state lives in the query params, not in a
service or a store. See `state-and-routing.md` before touching any list or filter.

**AMS's frontend is the reference.** The header, toolbars, dialogs and auth were ported from it and should
stay in step. When a pattern isn't here yet, look there first, and copy the pattern, not the bugs.

## Operating rules

These are hard constraints from the repo owner. They override any default instinct to be helpful by
"just checking". **I** is the developer, **you** is Claude.

- **Never run the app, tests, or any shell command to verify a change.** No `npm run`, `npm start`,
  `npm test`, `npx`, `ng`, `tsc`, `vitest`, `prettier`, `docker` or `curl`. I do all testing and every
  `npm` command by hand. Settings deny the `npm`, `npx` and `ng` ones; do not look for a way around it,
  including chaining one behind `cd … &&`.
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
- **A new environment key goes into both files, in the same commit:**
  `src/environments/environment.ts` (production, despite the name) and
  `src/environments/environment.development.ts`. A key in only one of them breaks the other build. If
  the production value isn't known, leave it `''` and say so. **Never put a secret there**, because both
  files are committed and everything in them ships to the browser.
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
  Name the next phase and its effort: high for planning, auth, role gating and borrow or offering
  rules; medium for skeletons, models, styling and hardening.
- **Commit messages use conventional prefixes, exactly five:** `feat` (new capability), `fix` (bug fix),
  `refactor` (restructuring or restyling with no new capability), `docs` (documentation only), `chore`
  (tooling, config, dependencies). The format is `type(scope): subject`, and the scope is the feature
  touched: `course`, `user`, `location`, `auth`, `header`, `contract`. No `Co-Authored-By` trailer
  (`includeCoAuthoredBy` is false).
- **One prefix per commit.** When a step touches more than one kind of change, hand over one message
  per prefix and list the files that go in each. I commit them separately. `feat:`/`fix:`/`refactor:`
  is source code. `docs:` is the docs, CLAUDE.md and `.claude/rules/`. `chore:` is tooling and
  settings. A package install (`package.json` + `package-lock.json`) is its own `chore:` commit, never
  folded into the feature that needs it.
- **Dependencies and folder structure are mine.** If the work needs a package this repo doesn't have,
  name it and give me the install command. Don't add stores, caches, path aliases or other
  abstractions beyond what is established without raising it first.
- **The skeleton layer is yours to write.** Don't hand me `ng g` commands. Create the component,
  service and route files yourself, as the generator would, and nothing beyond layer 1 of
  [How we build](#how-we-build).

### Handing over tests

**`/skip-tests` skips this section for the one prompt it starts, and no other.** The step is built and
summarised as usual, with one closing line naming what the end-to-end run must cover for it. A prompt
without it gets the full handover, whatever the prompt before it did.

Tests are handed over whole, as browser steps I can follow without opening the code. Each step gives:

1. **Where and who.** The full URL with its query params, and the account to log in as: its role, plus
   its department or location when the scope matters.
2. **What to do.** The exact clicks, by their visible label, and the exact text to type.
3. **What should show.** The row, badge, message or state that appears, and what must not.
4. **The request to expect** in DevTools → Network: method and path, query params, the whole JSON body,
   and the response fields the UI reads. Skip this only when the step sends nothing.

```
1. http://localhost:4201/course
   Logged in as: a chairman of CPE

2. Click "New Course". Code: cpe415   Title: Embedded Systems Design   Department: CPE   Units: 3
   Click "Create Course".

3. A "Course created." snackbar shows and the dialog closes. "Embedded Systems Design" is the first row,
   with the code CPE415 in capitals. The list did not reload: there is no second GET /api/course in the
   Network tab.

4. POST http://localhost:3001/api/course
   { "code": "cpe415", "title": "Embedded Systems Design", "department": "<CPE's _id>", "units": 3 }
   The UI reads: data, with department populated.

5. Repeat step 2 with the same code. The dialog stays open and the message reads "CPE415 already exists".
```

- **Every value is concrete and shaped like the real thing**: a full name, an ID number such as
  `2019-0001`, a department code, a real-looking serial number. Never `123` or `test`. A step that
  creates a record gets a fresh code or name, so earlier runs cannot collide with it.
- **Only two kinds of value may be placeholders:** credentials I hold, as
  `<anything that will fill out on my side>`, and a value an earlier step produced, named after it
  (`<_id from step 1>`).
- **A test that needs more than one action is numbered steps, in run order.**
- **Cover the non-happy paths too:**
  - an empty list, and an API error (stop the backend, or block the request in DevTools);
  - logged out, and logged in with a role that should not see it;
  - a hard refresh on the page, which reloads the profile before roles are known;
  - back and forward, and pasting the URL into a new tab, because the filters live in the URL;
  - a form submitted empty, and submitted with a value the server refuses;
  - about 480px wide.
- **When a request or response changes, update [docs/API-CONTRACT.md](./docs/API-CONTRACT.md)** in the
  step's `docs:` commit. It describes what this client sends and reads, and the backend is built from it.
- **A visual change hands me its entry for `DESIGN-AUDIT.md`**, with its **Verify** list. That file lives in
  the AMS frontend.

### How work gets picked up

I name an item, such as "P4", "B1a" or "audit #7". That is the instruction to build it, and the flow is
always:

1. **Read the entry first**, before opening any source file.
   - [docs/PHASE-5-PRODUCT.md](./docs/PHASE-5-PRODUCT.md): P items, new screens and write paths.
   - [docs/PHASE-4-UNBREAK.md](./docs/PHASE-4-UNBREAK.md): A to E items, things that exist and are wrong.
   - `../asset-management-system-frontend/docs/DESIGN-AUDIT.md`: numbered visual patches, both apps.
2. **Check the endpoint exists** in [docs/API-CONTRACT.md](./docs/API-CONTRACT.md) and in
   `../kurikula-backend/src/`. If it doesn't, the work starts there: hand over the request and response
   shape this screen needs.
3. **Then check the entry against the code.** The docs drift. If it is wrong, say so before building.
4. **Stop and ask if it needs a product decision**: anything under "Open questions" in PROJECT-SYNC, or
   marked open or undecided. Don't guess a resolution and build on it.
5. **Then build, one layer at a time**, per [How we build](#how-we-build), stopping after each. Naming an
   item is permission to start, not to deliver every layer in one pass.

A bug fix is recorded in PHASE-4 and a new feature in PHASE-5. When an item ships, tick its heading in the
step's `docs:` commit and mark it "awaiting manual verification" until I confirm it.

## How we build

**Walking skeleton first, then escalate.** A feature starts as a routed component showing static text.
Only once that is proven to render does it get enriched, one layer at a time.

| # | Layer | What lands |
|---|---|---|
| 1 | Skeleton | A standalone component with static text, and a route straight to it (`loadComponent`, no `NgModule` shell) |
| 2 | Types | The model, payload and filter types in `models/data/`, `models/filters/` or `models/ui/`. An environment key, if the feature needs one |
| 3 | Static UI | The layout on elyui components and `--color-*` tokens, fed by hardcoded data in the component |
| 4 | Data | The service method, signals for the list, and the URL query params as the filter state |
| 5 | Hardening | Loading, empty and error states, role gating, small screens, keyboard and labels |

Do not skip ahead, and do not deliver layers 1–5 in one pass. Each layer is a place where I open the
page and confirm it before the next one goes on top. When asked for a new feature, build the layer that
is next, not the finished thing. If the endpoint doesn't exist yet, stop after layer 3 and hand over
the request and response shape the backend needs to serve.

### Escalate in place, extract last

A cross-cutting piece (guard, interceptor, pipe, directive, shared component) follows the same
principle on a different ladder. Everything starts in the one file that uses it.

| # | What lands | What I confirm |
|---|---|---|
| 1 | The guard, interceptor or pipe, wired in as a passthrough: `return true`, `next(req)`, the value unchanged | The page still behaves, and the plumbing is wired |
| 2 | A hardcoded behaviour in the same file | It fires |
| 3 | The real logic, still in the same file | The behaviour is correct |
| 4 | Then extract: logic into a service or util, imports updated | Nothing changed, it is a pure move |
| 5+ | Widen to the other call sites, one per commit | Each addition on its own |

Each row is one commit. For UI, row 1 is markup inside the feature's own component. It moves to the
shared folder once a second feature needs it, and to elyui only when both apps do. elyui is its own
repo, so that last move is handed over as text.

### Placeholders for business numbers

A business number the code needs before anyone has decided it (a limit, a threshold, a cooldown) lands
as a marked placeholder: `// PLACEHOLDER: pending sign-off, see Open questions in PROJECT-SYNC.md`.
Hand me the line for that heading with the commit. A limit the server enforces belongs to the backend,
not here.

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
  - Good: `const data: CourseDialogData = { action: action, course: course };` then
    `this.dialog.open(CourseDialogComponent, { data: data })`
  - Bad: `this.dialog.open(CourseDialogComponent, { data: { action, course } })`
- **An outbound HTTP call is split the same way**: `url`, then `params` or `body`, then `request$`.
  Nothing is built inline in the call, and observables keep the `$` suffix.

  ```ts
  getCourses(filter: CourseFilter): Observable<ApiResponse<Course[]>> {
    const url: string = environment.api_url + '/api/course';
    const params: HttpParams = new HttpParams({ fromObject: { page: filter.page } });
    const request$: Observable<ApiResponse<Course[]>> = this.http.get<ApiResponse<Course[]>>(url, { params: params });
    return request$.pipe(catchError(this.exceptionService.handleError));
  }
  ```
- **A computed value gets its own typed const** before it goes into a call argument or an object field.
  Computed means a nested call, a chain (`.map(…)`, `.filter(…)`), a ternary, a `??` or a template
  literal. A variable, a property read, a literal, or a single simple call goes in directly.
- **Lines that prepare one call are one block, with no blank line inside it**: the computed values, the
  const built from them, then the call. Blank lines go between blocks.

  ```ts
  const nextPage: number = this.filter().page + 1;
  const queryParams: Params = { page: nextPage };
  const extras: NavigationExtras = { queryParams: queryParams, queryParamsHandling: 'merge' };
  this.router.navigate([this.url], extras);
  ```

- **A helper does only what its name says.** A side effect the name doesn't announce stays at the call
  site, so the caller reads in order.
  `putCourseOnTop` only updates the list. The snackbar and the dialog stay in the method that calls it.
- **Filter, payload and model parameters stay whole.** Read each field into its own typed const
  (`const page: number = filter.page;`). No destructuring, in the signature or the body.
- **A filter field's default is its initializer, not a `??` at the call site.** `page: number = 1;` on
  the filter class, as `EquipmentFilter` and `CourseFilter` do.
- **Error mapping lives in `ExceptionService`, never in a new local `handleError`.** Every service already
  uses it.
- **Component inputs and outputs use the `@Input()`/`@Output()` decorators**, matching elyui. Nothing here
  uses `input()`, so keep it that way.
- **Reuse before writing**: `humanize()`, `getFullName()`, `getFilterDisplay()`, `isObjectId()`,
  `openConfirmDialog()`.
- **Formatting is Prettier at 150 columns, and I run it.**

### Comments

**The default is no comment.** Code that needs one is usually code that should be clearer instead.
Write one only when a competent reader would otherwise get it *wrong*, not because something was
interesting or took a while to work out.

**One line.** If it does not fit, it belongs in [docs/](./docs/), not the source. **Token handling and role
grants may take three**, where the danger is silent: a refresh that logs the user out, a role offered that the
server refuses.

**Say what it is for, not what it does.** The signature already says what it does.

| Delete | Because |
|---|---|
| `// Loads the equipment.` | the method is called `getEquipment` |
| `// Navigates to the next page.` | the body is `router.navigate` with `page + 1` |
| `// Signal for the total.` | the field is `total = signal(0)` |

**Assume a senior reader.** Never restate a type, a signature or an obvious call. Leave the longer
comments already in the code alone unless I ask.

**Show the value, don't describe it, and use one we have actually seen.** Where the thing a reader gets
wrong is the shape of a payload, paste the shape, taken from the contract or a real response, never
invented. The extra lines are the example itself, never prose about it:

```ts
// `errors` has three shapes. The last is a duplicate key:
//   'This account is not active.'  |  ['title should not be empty']  |  { code: 'CPE101 already exists' }
```

## Where the rest lives (`.claude/rules/`)

Each file loads by itself when a file matching its `paths:` is read or edited. For a docs-only task,
Read the one that matches. When a section changes, update its rules file in the same `docs:` commit.

| File | Holds |
|---|---|
| `state-and-routing.md` | The URL as the store, signals, routes and who may open them |
| `services.md` | The `ApiResponse` envelope, error handling, HTTP conventions, the row builders |
| `auth.md` | Tokens and refresh, the interceptor, the guards, what each role may do |
| `ui.md` | elyui, colour tokens, global overrides, dialogs |
| `models-and-naming.md` | File naming and the typed model folders |
| `environments.md` | The two environment files |

## Not built yet

Department, school and term screens, deleting a course offering, and the K-12 concepts. The full list, with
reasons, is in [docs/PHASE-5-PRODUCT.md](./docs/PHASE-5-PRODUCT.md).
