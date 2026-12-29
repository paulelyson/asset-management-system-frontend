---
paths:
  - "src/**/schemas/**"
  - "src/course/schema/**"
  - "src/**/*.repository.ts"
  - "src/**/*.service.ts"
  - "src/database/**"
  - "src/common/utils/object-id.util.ts"
---

# Database

Mongoose schemas only. There is no migration system.

## The database is shared with kurikula-backend

| Collection | Who writes |
|---|---|
| `users`, `assignments` | kurikula. Here, only a caller's own password change |
| `courses`, `courseofferings`, `locations` | kurikula |
| `departments`, `schools` | Not decided yet |
| `equipment`, `equipmentchangelogs`, `borrowedequipments` | This service |

- **The schema class name is the collection name**, lowercased and pluralised by Mongoose. Rename `Course`
  here and this service starts writing to a second, empty collection, with no error.
- Adding a field is usually safe. Renaming, retyping or changing a `unique` index is a two-repo change, so
  hand over the kurikula half as text.
- kurikula refuses to delete a location that `equipment.location` or `borrowedequipments.classLocations`
  still uses. **A new schema here with a location ref has to be added to that check.**

## Cast every ObjectId except `_id`

Use `toObjectId(value, label)`. It turns a malformed id into a 400.

Mongoose casts `_id` for you. In this project it does **not** cast any other ObjectId path, in a filter or
in `save()`/`create()`/`findByIdAndUpdate()`, and an aggregation `$match` never casts. `@IsMongoId()` checks
the format and leaves the value a string.

Both halves fail silently:
- **A read** returns an empty result. It has shown up as a user with no roles, a 404 on a borrow that
  exists, and a badge stuck at 0.
- **A write** stores a string in an ObjectId column, which then breaks every `$lookup` on it. It has shown
  up as "Unknown equipment" on a new borrow.

## Reads

- Lookup-heavy reads are a `$facet` aggregation in a `*.repository.ts`, typed as `PaginatedAggregate<TRow>`.
- `$unwind` after a `$lookup` uses `preserveNullAndEmptyArrays: true`, so a row whose reference is gone
  shows a blank field instead of vanishing from the list and the count.
- `deleted` is `select: false` on equipment, which hides it from `find()` but not from `aggregate()`. Filter
  `deleted: false` explicitly.

## Seeders and scripts, all run by me

- `npm run seed` runs the user seeder only. The offerings and equipment seeders are commented out, and
  their data folder is gitignored.
- The `db:*` scripts live in `src/database/scripts/`. A new one must be safe to re-run, report by default,
  and write only with `-- --apply`, as `hash-legacy-passwords.ts` does.

The course schema is in `course/schema/`, singular. Every other module uses `schemas/`, so copy that.
