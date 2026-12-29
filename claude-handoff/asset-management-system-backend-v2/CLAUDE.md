# AMS Backend (v2)

> **Read `../asset-management-system-frontend/docs/PROJECT-SYNC.md` first.** It covers all five live
> repos, the priority order and the decisions already made. Known defects are in its P1 and P2 sections
> and in `BACKLOG.md` beside it. Check both before "fixing" something that looks broken, because several
> items are deliberate or parked on a decision.

## Overview

NestJS API for the Asset Management System: inventory management and equipment borrowing for a
university. It serves the AMS frontend (`localhost:4200`) from `localhost:3000`, global prefix `api`.

- **NestJS 11, Mongoose 9, CommonJS build, jest, eslint.** `@nestjs/mongoose@11` declares a peer of
  mongoose 8, so we are ahead of its range. Keep that in mind if an aggregation behaves oddly.
- `src/...` absolute imports are the house style here (`from 'src/common/utils/object-id.util'`).
- **Specs exist for the pure logic only**: the three borrow policies and `transaction.util.ts`. Keep
  them in step when a rule changes. I run them.
- `asset-management-system-backend`, without `-v2`, is a **dead** Express app. Never read from it,
  reconcile against it or copy from it.

**The one thing to internalize: the database is shared.** `kurikula-backend` (`:3001`) fronts the same
Mongo database, and **it owns the writes** to users, assignments, courses, course offerings and
locations. This service only reads those, except for a caller changing their own password. See
`database.md` before touching any schema.

## Operating rules

These are hard constraints from the repo owner. They override any default instinct to be helpful by
"just checking". **I** is the developer, **you** is Claude.

- **Never run the app, tests, or any shell command to verify a change.** No `npm run`, `npm start`,
  `npm test`, `npx`, `nest`, `tsc`, `jest`, `eslint`, `prettier`, `docker`, `mongosh` or `curl`. I do all
  testing and every `npm` command by hand. Settings deny the `npm`, `npx` and `nest` ones; do not look for
  a way around it, including chaining one behind `cd … &&`. The `db:*` and `seed` scripts write to a real
  database, so they are always mine to run.
- **Shell is Git Bash, never PowerShell.** The PowerShell tool is denied in `.claude/settings.json`,
  even when the harness offers it. Every command is POSIX, because I will not audit what I cannot
  read.
- **Prefer the built-in tools over shell for reading and searching.** Glob to find files, Grep to
  search, Read to open one, not `find`, `grep`, `cat` or `sed -n`. The `.env` deny rules cover those
  tools only: a `cat` of the same file is a different tool and a different rule. Shell stays right for
  read-only git, for `rm`/`mv`, and for checking what is installed (`npm ls`).
- **Scripts are Node, never Python, and every run is asked for first.** `python`, `py` and `pip` are
  denied: I read JavaScript and will not approve code I cannot review. `node` sits in the settings
  `ask` list, so it prompts every time by design. State what the script does and why before running
  it, and keep it to a one-off computation (a hash, a timestamp, a JSON parse). It is not a way around
  the first rule.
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
- **A new env variable is handed to me as a line**: its name, a comment giving its unit or shape, and a
  sample value. This repo has no `.env.example` yet, so don't create one unless I ask. Say what the code
  falls back to when the variable is missing. Read it through `ConfigService` inside a constructor or a
  factory, never as a module-level `process.env`, which runs before `.env` is loaded.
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
  Name the next phase and its effort: high for planning, business logic, auth and scope policies; medium
  for skeleton, config, schema and hardening.
- **Commit messages use conventional prefixes, exactly five:** `feat` (new capability), `fix` (bug fix),
  `refactor` (restructuring with no behaviour change), `docs` (documentation only), `chore` (tooling,
  config, dependencies). The format is `type(scope): subject`, and the scope is the module touched:
  `equipment`, `borrowed-equipment`, `auth`, `user`, `common`. No `Co-Authored-By` trailer
  (`includeCoAuthoredBy` is false). A spec goes in the same commit as the rule it covers.
- **One prefix per commit.** When a step touches more than one kind of change, hand over one message
  per prefix and list the files that go in each. I commit them separately. `feat:`/`fix:`/`refactor:`
  is source code. `docs:` is the docs, CLAUDE.md and `.claude/rules/`. `chore:` is tooling and
  settings. A package install (`package.json` + `package-lock.json`) is its own `chore:` commit, never
  folded into the feature that needs it.
- **Dependencies and folder structure are mine.** If the work needs a package this repo doesn't have,
  name it and give me the install command. Don't add stores, caches, path aliases or other
  abstractions beyond what is established without raising it first.
- **The skeleton layer is yours to write.** Don't hand me `nest g` commands. Create the module,
  controller and service files yourself, as the generator would: the default boilerplate plus the
  `AppModule` import, and nothing beyond layer 1 of [How we build](#how-we-build).

### Handing over tests

**`/skip-tests` skips this section for the one prompt it starts, and no other.** The step is built and
summarised as usual, with one closing line naming what the end-to-end run must cover for it. A prompt
without it gets the full handover, whatever the prompt before it did.

Test requests are handed over whole, ready to paste. I test by pasting each request, so:

**Give the method and path on one line, then the entire body**, with every field the route reads, never
a subset. Paths carry the `api` global prefix. JSON is one `--data '{…}'`, pretty-printed.

```
Step 1. As the student borrower, find an item and an offering:
GET http://localhost:3000/api/equipment?canBeBorrowed=true&search=oscilloscope
GET http://localhost:3000/api/course-offering

Step 2. As the same student:
POST http://localhost:3000/api/borrowed-equipment
Authorization: Bearer <anything that will fill out on my side>
--data '{
  "purpose": "class_use",
  "courseOffering": "<_id from step 1>",            // the offering picked in step 1
  "dateOfUse": {
    "start": "2027-01-11T01:00:00.000Z",
    "end": "2027-01-11T04:00:00.000Z"
  },
  "borrowedEquipment": [
    {
      "equipment": "<_id from step 1>",             // the oscilloscope from step 1
      "quantity": 2,
      "transactions": [
        { "quantity": 2, "condition": "functional", "status": "requested" }
      ]
    }
  ]
}'

Expect: 201, success: true, data.borrower = the student's _id.
Mongo: a new `borrowedequipments` document. `instructor` and `department` are filled in from the
offering, and `courseOffering` and `borrowedEquipment[0].equipment` are ObjectIds, not strings.
```

- **Every value is concrete and shaped the way its source shapes it**: a 24-character hex ObjectId, an
  ID number such as `2019-0001`, an ISO date, a department code. Never `123` or `test`. A request that
  creates a record gets a fresh code, email or name, so earlier runs cannot collide with it.
- **Only two kinds of value may be placeholders:** credentials I hold and anything signed with them (a
  Bearer token), as `<anything that will fill out on my side>`; and a value the server generates, named
  after the step that returns it (`<_id from step 1>`).
- **Say whose token each request needs**: the role, plus its department or location when scope matters.
- **Mark the fields that matter with a `//` comment beside them.** Only a value carried over from an
  earlier step qualifies, saying which step. Every other field stays bare. JSON has no comments, so I
  strip them before sending.
- **A test that needs more than one call is numbered steps, in run order.** Each step is its request plus
  what to expect: the status, the reply, and the Mongo document it changes (`collection`, which field,
  the new value).
- **Cover the non-happy paths too:** no token (401), a role that isn't allowed (403), the right role
  outside its scope (403), DTO validation (400), a malformed id (400), a missing record (404), a duplicate
  unique key (400), and a field the DTO doesn't declare, which must be stripped.
- **When a response shape changes, name the frontend that reads it** and the field, so I can take it to
  that session.

### How work gets picked up

I name an item, such as a P1 from PROJECT-SYNC or a phase from the backlog. That is the instruction to
build it, and the flow is always:

1. **Read the entry first**, before opening any source file. Both are in
   `../asset-management-system-frontend/docs/`: `PROJECT-SYNC.md` for the reasons and decisions,
   `BACKLOG.md` for the checklist.
2. **Then check it against the code.** Those docs drift, and some open items are already fixed. If the
   entry is wrong, say so before building.
3. **Check who owns the write.** If it creates or changes a record kurikula owns, it is not this repo's
   work. Hand it over as text.
4. **Stop and ask if it needs a product decision**: anything under "Open questions", or a `SWAP POINT`
   comment in the borrow code. Don't guess a resolution and build on it.
5. **Then build, one layer at a time**, per [How we build](#how-we-build), stopping after each. Naming an
   item is permission to start, not to deliver every layer in one pass.

When an item ships, hand me its updated line for the backlog.

## How we build

**Walking skeleton first, then escalate.** A feature starts as a module, controller and service
returning a hardcoded string, exactly like the `nest new` boilerplate. Only once
that path is proven to run does it get enriched, one layer at a time.

| # | Layer | What lands |
|---|---|---|
| 1 | Skeleton | Module + controller + service, `: string` returns, no dependencies |
| 2 | Config | If the feature needs it: the variable read through `ConfigService`. The `.env` line is handed to me, never written |
| 3 | Database | The Mongoose schema and its indexes, registered with `forFeature`. For a shared collection, the matching change in the other backend is handed over too |
| 4 | Types and service | DTOs, the service logic, and a `*.repository.ts` if the read is lookup-heavy |
| 5 | Hardening | `@Roles()`, the scope policy with its spec, ref checks, and the exceptions each failure throws |

Do not skip ahead, and do not deliver layers 1–5 in one pass. Each layer is a place where I run the app
and confirm the path works before the next one goes on top. When asked for a new feature, build the
layer that is next, not the finished thing. A route is not ready to use before layer 5, so say so when
handing over an earlier one.

### Escalate in place, extract last

For a cross-cutting piece (guard, interceptor, pipe, decorator, policy) the principle is the same but
the ladder is different. Everything starts inside the one file the decorator points at.

| # | What lands | What I confirm |
|---|---|---|
| 1 | The guard, interceptor or pipe and its decorator, mounted on the handler as a passthrough | The route still behaves, and the plumbing is wired |
| 2 | A hardcoded behaviour in the same file (a fixed rejection) | It fires |
| 3 | The real data and logic, still in the same file | The behaviour is correct |
| 4 | Then extract: decisions into a pure `policies/*.policy.ts`, lookups into a service in the owning module | Nothing changed, it is a pure move |
| 5+ | Widen to the other routes, one capability per commit | Each addition on its own |

Each row is one commit. Landing rows 1–4 together is the failure mode, even when it is only four small
files.

### Placeholders for business numbers

A business number the code needs before anyone has decided it (a limit, a threshold, a cooldown) lands
as a marked placeholder: `// PLACEHOLDER: pending sign-off, see Open questions in PROJECT-SYNC.md`. Hand
me the line for that heading along with the commit.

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
  - Good: `const borrow: TransactableBorrow = { borrower: record.borrower, instructor: record.instructor };`
    then `this.transactionPolicyService.authorize(status, actorId, borrow)`
  - Bad: `this.transactionPolicyService.authorize(dto.status, actorId, { borrower: record.borrower })`
- **A computed value gets its own typed const** before it goes into a call argument or an object field.
  Computed means a nested call, a chain (`.map(…)`, `.filter(…)`), a ternary, a `??` or a template
  literal. A variable, a property read, a literal, or a single simple call goes in directly.
- **Lines that prepare one call are one block, with no blank line inside it**: the computed values, the
  const built from them, then the call. Blank lines go between blocks.

  ```ts
  const borrowId: Types.ObjectId = toObjectId(id, 'borrow id');
  const equipmentObjectId: Types.ObjectId = toObjectId(equipmentId, 'equipment id');
  const itemFilter: BorrowItemFilter = { _id: borrowId, 'borrowedEquipment.equipment': equipmentObjectId };
  const record: BorrowedEquipmentDocument | null = await this.borrowedEquipmentModel.findOne(itemFilter);
  ```

- **A helper does only what its name says.** A side effect the name doesn't announce stays at the call
  site, so the caller reads in order.
  `resolveCourseOfferingSnapshot` only reads the offering and returns the keys; saving the borrow stays in
  `create`.
- **DTO parameters stay whole.** Read each field into its own typed const
  (`const code: string = dto.code;`). No destructuring, in the signature or the body.
- **An optional field's default is its initializer, not a `??` in the service.** `page: number = 1;`
  works because the global `ValidationPipe` has `transform: true`, which builds the DTO as an instance.
- **An update DTO is the exception, because absent means unchanged.** Its fields are `?` with no
  initializer, and it is written out by hand. `PartialType(CreateXDto)` would copy the create DTO's
  initializers, so a field the caller never sent would be overwritten. An explicit `null` clears a
  nullable field.
- **Every ObjectId except `_id` is cast with `toObjectId()` at the boundary**, on reads and writes.
  `@IsMongoId()` checks the format and leaves a string. See `database.md`, because a miss fails silently.
- **Throw Nest's `HttpException` subclasses** and let `GlobalExceptionFilter` shape them. A route that
  isn't built throws `NotImplementedException`, never a fake 200.
- **Heavy aggregations go in a `*.repository.ts`** beside the service. Simple reads stay in the service.
- **Formatting is Prettier through eslint, and I run it.** Single quotes, trailing commas, default width.

### Comments

**The default is no comment.** Code that needs one is usually code that should be clearer instead.
Write one only when a competent reader would otherwise get it *wrong*, not because something was
interesting or took a while to work out.

**One line.** If it does not fit, it belongs in the docs, not the source. **Auth, borrow-status and scope
policy code may take three**, where the danger is silent: a leak between departments, a quantity counted
twice, an empty result read as "no roles".

**Say what it is for, not what it does.** The signature already says what it does.

| Delete | Because |
|---|---|
| `// Finds a course by id.` | the method is called `findOne` |
| `// Active assignments only.` | the filter says `active: true` |
| `// Hash the password.` | the call is `hashPassword(password)` |

**Assume a senior reader.** Never restate a type, a signature or an obvious call. Leave the longer
comments already in the code alone unless I ask.

**Show the value, don't describe it, and use one we have actually seen.** Where the thing a reader gets
wrong is the shape of a payload, paste the shape, taken from the contract or a real response, never
invented. The extra lines are the example itself, never prose about it:

```ts
// Two approved units, one released. The result is what sits at each stage now:
//   [{ status: 'approved', quantity: 1 }, { status: 'released', quantity: 1 }]
```

## Where the rest lives (`.claude/rules/`)

Each file loads by itself when a file matching its `paths:` is read or edited. For a docs-only task,
Read the one that matches. When a section changes, update its rules file in the same `docs:` commit.

| File | Holds |
|---|---|
| `app-setup.md` | `main.ts`, the response envelope, the error shape, validation, env variables |
| `auth.md` | Tokens, the two guards, roles and assignments, known gaps |
| `database.md` | The shared collections, the ObjectId rule, schemas, seeders and the `db:*` scripts |
| `equipment.md` | Equipment, change logs, the approval count, the PDF report |
| `borrowing.md` | The borrow lifecycle, who may do what, visibility, the snapshot fields |
| `modules.md` | Every route, what is real and what is a stub |

## Not built yet

School, term and department writes, a single-borrow read, equipment delete, notifications, and any
school-level tenancy. The full list, with reasons, is in PROJECT-SYNC and the backlog. Don't design a new
feature as if school scoping already works.
