---
paths:
  - "src/auth/**"
  - "src/assignment/**"
  - "src/common/decorators/**"
  - "src/common/utils/password.util.ts"
  - "src/**/policies/**"
  - "src/**/*.controller.ts"
---

# Auth

JWT access tokens plus rotating refresh tokens. Passwords are bcrypt at 10 rounds, and **must stay that way**:
AMS checks the same `users` records.

## Public routes

**Everything needs a token unless it carries `@Public()`.** There are exactly six, and each is something that
cannot present a token by definition:

| Public | Why |
|---|---|
| `GET /api` | A health check |
| `POST /api/user` | Self-registration. The visitor has no account yet |
| `GET /api/department` | The register form's department picker. **Returns `_id`, `code` and `name` only. Keep it that way** |
| `POST /api/auth/login`, `/refresh`, `/logout` | They create or destroy tokens |

Being public is not what makes registration safe; the service is. It hardcodes the role to `student` and the
status to `pending_approval`, and `CreateUserDto` declares no role or status field. **Do not add one.**

## A role gate is not a scope gate

- `@Roles()` answers "may you call this endpoint". `RolesGuard` does nothing on a route without it. Never pass
  `UserRole.STUDENT`: a student row records affiliation and grants nothing.
- A **policy** answers "which records may you touch". It is a pure function in `<module>/policies/` with a
  vitest spec beside it. The service applies it once it has the record.
- A policy lives with the module whose concept it scopes, never in `common/`, which must not import a feature
  module.
- Only a `CHAIRMAN` row grants department scope. Ask for the specific role, never "any assignment with a
  department".

| Policy | Decides |
|---|---|
| `user/policies/visibility.policy.ts` | Which users the caller sees |
| `user/policies/user-write.policy.ts` | Which users they may edit, and which roles they may grant |
| `department/policies/department-write.policy.ts` | Courses, and offerings through their course |

`user-write.policy.ts` has a copy in kurikula, `shared/utils/user-permission.util.ts`, which decides which
buttons show. Hand over the matching change when the rule moves.

## Login needs `account_status: 'active'`

A correct password is not enough. The status is checked again on every refresh, so deactivating someone ends
the session they already have. The error does not say which status the account is in, on purpose.

- Self-registered accounts start `pending_approval`. Someone activates them on kurikula's Users screen
  (`PATCH /api/user/:id`).
- Accounts made through `POST /api/user/managed` start `active`.
- The first administrator comes from `scripts/create-admin.mongosh.js`, which I run.

AMS does not check the status at login yet. That gap is on the AMS side and is in PROJECT-SYNC.

## Easy to break

- `refreshtokens` is not a shared session. The two services sign with different secrets.
- Refresh **rotates**. Presenting a revoked token revokes the whole family, because two holders means theft. A
  client that sends parallel refreshes logs itself out.
- `AuthGuard` reloads assignments from Mongo on every request. That is what makes revoking a role take effect
  at once. Don't turn it into a token claim.
