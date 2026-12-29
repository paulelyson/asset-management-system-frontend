---
paths:
  - "src/app/models/**"
  - "src/app/**/*.module.ts"
  - "src/app/**/*-module.ts"
---

# Models and naming

**Kebab-case, type-suffixed, in a typed folder**: `equipment-filter.model.ts` under `models/filters/`. The
folders are `models/data/`, `models/filters/` and `models/ui/`.

Eleven files in `src/app/models/` still break this: `ApiResponse.ts`, `BorrowedEquipment.ts`,
`BorrowedEquipmentFilter.ts`, `BorrowedEquipmentHistory.ts`, `Course.ts`, `CourseOffering.ts`,
`Department.ts`, `Equipment.ts`, `MongoDocument.ts`, `School.ts`, `User.ts`.

**Rename one only when a task already touches it, never as a bulk pass.** Move it into its typed folder at
the same time, use `mv` (not `git mv`), and update every import. That is its own `refactor:` commit.

- Components are `<name>.component.ts`, `.html` and `.css` in a folder of the same name.
- Module files are mixed: `*-module.ts` and `*.module.ts`. `angular.json` generates the second. New
  features shouldn't need either.
- `BorrowedEquimentFilter` is misspelled throughout, and `IEquipment` has both `inventorytype` and
  `inventoryType`. Both are known P2 items, so don't fix them in passing.
