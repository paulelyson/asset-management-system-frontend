---
paths:
  - "src/course/**"
  - "src/course-offering/**"
  - "src/department/**"
  - "src/location/**"
  - "src/school/**"
  - "src/user/**"
---

# Routes and module rules

All paths are under `/api`.

| Route | Who |
|---|---|
| `GET /course`, `/course/:id`, `/course-offering`, `/course-offering/:id`, `/location`, `/location/:id`, `/department/:id` | Any logged-in user |
| `GET /department` | Public |
| `POST /course`, `PATCH /course/:id`, `DELETE /course/:id` | Administrator, dean, or a chairman in a department they chair |
| `POST /course-offering`, `PATCH /course-offering/:id` | Same, through the offering's course. There is no delete |
| `POST /location`, `PATCH /location/:id`, `DELETE /location/:id` | Administrator, dean |
| `GET /user` | Any logged-in user, scoped to what they may see |
| `GET /user/instructors` | Administrator, dean, chairman |
| `POST /user` | Public registration |
| `POST /user/managed`, `PATCH /user/:id` | Administrator, dean, chairman, within the write policy |

`school` is a schema with no routes. `term` has no module.

## Users

- **`GET /user/instructors` is the one deliberate exception to visibility.** Departments borrow faculty from
  each other, so it lists every active instructor and chairman, trimmed to name, ID number and roles. Don't
  widen it, and don't fold it into `GET /user`. It must stay declared above any future `GET /user/:id`.
- **Registration and managed creation are separate routes**, so the public one keeps its hardcoded student
  role whatever the other grows into.
- **Who may grant what:** an administrator grants every role. A dean grants chairman and below. A chairman
  grants instructor and student in a department they chair, and the two lab roles to someone who has a row in
  one of those departments. Nobody edits a user holding a role they could not grant.
- `assignments` on `PATCH` is the full set **the caller may manage**, not the user's whole set. Rows outside
  the caller's reach are never touched. Removing one sets `active: false`, which keeps the history.
- A managed account gets a generated first password, returned once in the response. The rule is in
  `common/utils/initial-password.util.ts` and matches the AMS seeder.

## Courses, offerings, locations

- A course `code` is trimmed and uppercased in the DTO, not the schema, because the schema is shared.
- Moving a course to another department checks the caller against both departments.
- A schedule entry either has `isOpen: true` and no times, or both times as `HH:mm`.
- A location's `department` is optional and empty on nearly every record, so there is no chairman scope for
  locations. Sending `null` clears it.
