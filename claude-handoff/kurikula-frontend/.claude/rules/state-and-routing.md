---
paths:
  - "src/app/app.routes.ts"
  - "src/app/app.config.ts"
  - "src/app/modules/**/*.ts"
  - "src/app/models/filters/**"
  - "src/app/shared/utils/filter.util.ts"
---

# State and routing

## The URL is the store

There is no NgRx and no client-side cache. Filter state lives in the URL:

1. A toolbar calls `router.navigate([url], { queryParamsHandling: 'merge' })`.
2. The list component subscribes to `ActivatedRoute.queryParams` in `ngOnInit`.
3. `queryParamsHandling(params)` sets the `filter` signal from the params and refetches.

What follows from that:

- **Search, a tab change and closing a badge all set `page: 1`.** The list only resets on page 1. A later page
  appends its rows to whatever is already shown.
- **"Show more..." is a navigation**, to `page + 1`. The response is appended to the list signal. Reset
  `hasMore` in the same branch that clears the list.
- **After a save, the record the server returned goes to the top of the list signal.** There is no refetch.
  After a delete, it is filtered out.
- `getFilterDisplay(filter, unClosable, hidden)` builds the toolbar badges. Page state, such as `tab`, belongs
  in the hidden list.
- Don't add a store or a cache without raising it.

**A trap in `UserComponent`.** `filterEffect` rewrites `filter().department` from the ObjectId to the department
*code*, for the badge. `UserService.getUsers` sends it only when `isObjectId()` passes. Keep that guard.

## Signals and streams

Local component state is signals: `signal()`, `computed()`, `effect()`. The app is zoneless, so a plain field
changed in a subscription re-renders only if a signal happens to change with it. New state that a template
reads is a signal. Shared state is on `AuthService`: `profile` is a signal, `loggedInSubject` a
`BehaviorSubject`.

`inject()` is used only where a field initializer needs the dependency, as in the header. Elsewhere it is
constructor injection.

## Routes

| Path | Who |
|---|---|
| `/`, `/register` | Public. AMS's Register button lands on `/register` |
| `/user`, `/course`, `/location` | `authGuard` + `roleGuard(BACK_OFFICE_ROLES)` |

`/course` has two tabs, Courses and Course Offerings, held in `?tab=`.

`/location` routes straight to its component with `loadComponent`. **Copy that for new screens.** The others
load through a near-empty routing `NgModule`, which is legacy scaffolding.
