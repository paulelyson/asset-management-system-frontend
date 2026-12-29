---
paths:
  - "src/app/models/**"
  - "src/app/shared/utils/**"
  - "src/app/**/*.module.ts"
  - "src/app/**/*-module.ts"
---

# Models and naming

**Kebab-case, type-suffixed, in a typed folder.** Every model already follows it: `models/data/`,
`models/filters/`, `models/ui/`.

- What the server returns, what a form sends (`CoursePayload`) and what a dialog takes (`CourseDialogData`) are
  separate types in the same `models/data/<name>.model.ts`.
- A populated reference that may no longer exist is typed `| null`, so the compiler forces the guard.
- Components are `<name>.component.ts`, `.html` and `.css` in a folder of the same name.
- `shared/utils/` holds pure functions, named `<topic>.util.ts`.
- `models/data/deparment.model.ts` is misspelled. Rename it only when a task already touches it, with `mv`, and
  update its imports in the same `refactor:` commit.
- `user-module.ts` and `user-routing-module.ts` use the old module naming. New screens shouldn't need a module.
