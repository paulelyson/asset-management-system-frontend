---
paths:
  - "src/**/*.controller.ts"
  - "src/**/*.module.ts"
---

# Routes and what is real

All paths are under `/api`. Everything needs a token except login, refresh and logout.

| Route | State |
|---|---|
| `POST /auth/login`, `/auth/refresh`, `/auth/logout` | Real, public |
| `PATCH /auth/change-password`, `GET /auth/profile` | Real |
| `GET /equipment`, `/equipment/distinct/:field`, `/equipment/:id`, `/equipment/:id/status`, `/equipment/:id/change-logs` | Real |
| `POST /equipment`, `PATCH /equipment/:id` | Real, role-gated |
| `POST /equipment/report/download` | Real, streams a PDF |
| `DELETE /equipment/:id` | 501. Meant to be a soft delete |
| `GET /equipment-change-log` | Real |
| `PATCH /equipment-change-log/:changeLogId/resolve` | Real, role-gated |
| `POST`, `GET /:id`, `PATCH /:id`, `DELETE /:id` on `/equipment-change-log` | 501 |
| `POST /borrowed-equipment`, `GET /borrowed-equipment` | Real |
| `PATCH /borrowed-equipment/:borrowId/equipment/:equipmentId/transactions` | Real. The only way a borrow changes state |
| `GET /:id`, `PATCH /:id`, `DELETE /:id` on `/borrowed-equipment` | 501 |
| `GET /course`, `GET /course-offering` | Real. `GET /:id` is 501 on both |
| `GET /location` | Real, unpaged, query ignored |
| `GET /user`, `GET /user/:id` | Real. See the gaps in `auth.md` |
| `GET /department`, `GET /department/:id` | Real. The list is unpaged and ignores its query |
| `GET /school`, `GET /term` | Real, unpaged |
| `POST` on `/department`, `/school`, `/term` | Wired, but the DTOs are empty, so they fail validation |
| `GET /:id` on `/school`, `/term`; `PATCH`, `DELETE` on all three | 501 |

**No write routes exist for user, course, course offering or location**, because kurikula owns them. Don't
add them back.

`Term` is an orphan: nothing references it, and a course offering has no term.
