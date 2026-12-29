---
paths:
  - "src/app/services/auth.service.ts"
  - "src/app/interceptors/**"
  - "src/app/guards/**"
  - "src/app/models/data/user-profile.model.ts"
  - "src/app/shared/utils/user-permission.util.ts"
  - "src/app/shared/components/layout/header/**"
  - "src/app/modules/auth/**"
---

# Auth

- `localStorage['token']` is the access token (15 minutes by default). `localStorage['refresh_token']` carries
  the session. It is not an AMS session: the two services sign with different secrets.
- **The token holds identity only**: `_id`, `idNumber`, `name`. Roles come from `GET /api/auth/profile`, cached
  in `AuthService.profile()`. Never read a role from the token.
- `hasRole()` reads that profile synchronously, so it must be loaded first. `login` loads it, and both guards
  wait on `ensureProfile()`.
- Login is a dialog opened from the header. There is no login route, so `logout()` goes to `/`.
- An account must be `active` to log in. A new registration is `pending_approval` until someone activates it
  on the Users screen.

## The interceptor

- Login, refresh and logout never carry a token and never trigger a refresh. Refreshing after a failed refresh
  is an infinite loop.
- With no token, the request passes through untouched. Logging out here would break every public screen.
- An expired token is refreshed before the request goes out. A 401 gets one refresh and one retry. Any other
  error goes to the caller. `logout()` runs only after a refresh has failed.

**`refreshAccessToken()` shares one request between all callers, and that is a correctness rule.** The server
rotates the refresh token on every exchange and treats a reused one as theft, which revokes the whole session.
Two parallel refreshes would log the user out.

## Who sees what

- `BACK_OFFICE_ROLES` (administrator, dean, chairman, instructor) is shared by the route guards and the header
  links, so a link never shows for a page its guard refuses.
- Creating and editing courses and offerings shows for administrator, dean and chairman.
- `user-permission.util.ts` is this client's copy of `kurikula-backend/src/user/policies/user-write.policy.ts`.
  It decides which buttons, roles and rows the user dialog offers. **When one changes, the other has to.** Hand
  the backend half over as text.

All of these are display rules. The server is what refuses the action.
