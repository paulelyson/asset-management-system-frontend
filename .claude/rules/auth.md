---
paths:
  - "src/app/services/auth.service.ts"
  - "src/app/interceptors/**"
  - "src/app/guards/**"
  - "src/app/models/data/user-profile.model.ts"
  - "src/app/modules/shared/header/**"
  - "src/app/modules/shared/dialogs/login-dialog/**"
---

# Auth

- `localStorage['token']` is the access token (15 minutes by default). `localStorage['refresh_token']`
  carries the session.
- **The token holds identity only**: `_id`, `idNumber`, `name`. Roles come from
  `GET /api/auth/profile`, cached in `AuthService.profile()`. Never read a role from the token.
- `hasRole(roles)` and `primaryDepartmentId()` read that profile synchronously, so it must be loaded first.
  `login` loads it, and both guards wait on `ensureProfile()`.

## The interceptor

`authInterceptor` attaches `Authorization: Bearer`, with these rules:

- Login, refresh and logout never carry a token and never trigger a refresh. Refreshing after a failed
  refresh is an infinite loop.
- With no token, the request passes through untouched.
- An expired token is refreshed before the request goes out. A 401 gets one refresh and one retry. Any
  other error goes to the caller.
- `logout()` runs only after a refresh has failed.

**`refreshAccessToken()` shares one request between all callers, and that is a correctness rule.** The
server rotates the refresh token on every exchange and treats a reused one as theft, which revokes the
whole session. Two parallel refreshes would log the user out.

## Guards

- `authGuard`: a token is present, then warms the profile.
- `roleGuard(roles)`: a factory. On failure it calls `logout()`, which goes to `/login`. There is no 403
  page.
- Role lists shared between a route and the header live in `user-profile.model.ts` (`INVENTORY_ROLES`), so a
  link never shows for a page its guard refuses.
- Guards and hidden buttons are display rules. The server is what refuses the action.

Register sends the visitor to `environment.cms_url + '/register'`, because kurikula owns registration.
