---
paths:
  - "src/**/schemas/**"
  - "src/**/*.service.ts"
  - "src/**/*.repository.ts"
  - "src/common/utils/object-id.util.ts"
  - "scripts/**"
---

# Database

## The database is shared with the AMS backend

| Collection | Who writes |
|---|---|
| `users`, `assignments` | This service. AMS only changes a caller's own password |
| `courses`, `courseofferings`, `locations` | This service |
| `departments`, `schools` | Not decided yet |
| `equipment`, `borrowedequipments` | AMS. No schema here |

> **The schema class name is the collection name.** Mongoose lowercases and pluralises it. Rename `Course` here
> and this service starts writing to a second, empty collection while AMS keeps using the first. Nothing errors.

Every mirrored schema carries a `SHARED COLLECTION` comment naming its AMS counterpart. When you change one,
read the other. Adding a field is usually fine. Renaming, retyping or changing a `unique` index is a two-repo
change, so hand over the AMS half as text.

## Writes

- **`doc.save()`, not `findByIdAndUpdate`.** Update queries skip document middleware, so the `Schedule` and
  `Assignment` guards would silently not run.
- **`toObjectId()` before every write and every `$match`.** A string matched against an ObjectId column returns
  nothing, with no error.
- **Check that a reference exists before storing it.** Mongo won't. A soft-deleted department counts as
  missing. Dangling references are how the offerings list came to show `Unassigned` for a required field.
- **A write returns the record populated exactly as the list is**, because kurikula puts it straight into the
  list without refetching. That is why each service has one shared `POPULATE`.

## Deletes

Course and location deletes are real deletes, refused with a 409 while anything still points at the record. The
message counts what is in the way. The location check also counts AMS's `equipment` and `borrowedequipments`
through the raw driver. **A new location reference in either repo has to be added there.**

## Reads

- Pagination is `.limit(limit).skip(limit * (page - 1))`, counted with
  `Promise.all([find, countDocuments])`.
- **Populate is part of the contract.** kurikula reads `course.department.code`, `offering.course.title`,
  `offering.instructor.lastName` and `offering.schedule[].location.name`. Dropping one shows a blank or a
  fallback rather than an error, so it is easy to break quietly.
- Lookup-heavy reads use `$lookup` + `$facet` in a `*.repository.ts`. The `$sort` goes **inside** the `$facet`
  branch, before `$skip`/`$limit`, or pages overlap.
- Mongoose 9 renamed `FilterQuery` to `QueryFilter`.
