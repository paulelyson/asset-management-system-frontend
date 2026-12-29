---
paths:
  - "src/auth/**"
  - "src/assignment/**"
  - "src/user/**"
  - "src/common/decorators/**"
  - "src/common/utils/password.util.ts"
---

# Auth

Hand-rolled, no Passport. Passwords are bcrypt at 10 rounds. **kurikula-backend hashes into the same
`users` collection, so the rounds and the format must match.**

## Tokens

- The access token carries identity only: `_id`, `idNumber`, `name`. It lasts 15 minutes by default.
- The refresh token is stored as a sha256 hash in `refreshtokens`, grouped by `family`. Every refresh
  rotates it. **Presenting a revoked one revokes the whole family**, because two holders means theft.
- `refreshtokens` is not a shared session. The two services sign with their own secrets.

## The guards

- **`AuthGuard`** verifies the token, then loads the caller's active assignments from Mongo on every
  request. That is what makes revoking a role take effect at once. Don't move roles into the token.
- **`RolesGuard`** enforces `@Roles()` and does nothing on a route without it.
- `@Public()` opts out. Only `login`, `refresh` and `logout` carry it.

**A role is not a scope.** `@Roles(CHAIRMAN)` answers "may you call this route". Which records they may
touch is decided by a pure function in a `policies/` folder, called by the service. Never pass
`UserRole.STUDENT` to `@Roles()`: a student row records affiliation and grants nothing.

## Assignments

One document per role and scope. `instructor` and `chairman` need a department, `lab_in_charge` and
`assistant` need a location, `student` may not have a location. The schema's `pre('validate')` enforces it.
`administrator` and `dean` have no scope yet, which is still undecided.

An authorization query always asks for a **specific** role, never "any assignment with a department".

## Known gaps

- `signIn` ignores `account_status`, so a deactivated account can still log in here. kurikula checks it.
  Listed in PROJECT-SYNC P1.
- `GET /api/user/:id` calls the login lookup. It matches on `idNumber` and returns the password hash to
  any logged-in caller. Listed in PROJECT-SYNC P1.
- `GET /api/user` is open to any logged-in account and is not scoped by the caller's department.
