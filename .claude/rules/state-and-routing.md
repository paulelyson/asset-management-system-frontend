---
paths:
  - "src/app/app.routes.ts"
  - "src/app/app.config.ts"
  - "src/app/modules/**/*.ts"
  - "src/app/models/filters/**"
  - "src/app/utils/filter.util.ts"
---

# State and routing

## The URL is the store

There is no NgRx and no client-side cache. Filter state lives in the URL:

1. A toolbar or filter dialog calls `router.navigate(..., { queryParamsHandling: 'merge' })`.
2. The list component subscribes to `ActivatedRoute.queryParams` in `ngOnInit`.
3. `queryParamsHandling(params)` sets the `filter` signal from the params and refetches.

What follows from that:

- **A filter change also sets `page: 1`.** The list only resets on page 1. A later page appends its rows
  to whatever is already shown, so unfiltered rows would stay mixed in.
- **"Show more..." is a navigation**, to `page + 1`. The response is appended to the list signal.
- **Clearing one filter** sets its param to `null`. Clearing all navigates to the bare path.
- **Every dialog open and list load hits the API again.** Don't add a store or a cache without raising
  it. The pattern is consistent today, and changing it is a cross-cutting decision.
- After a create or update, the saved record from `afterClosed()` goes to the top of the list signal.
  There is no refetch.

**A trap in `InventoryComponent`.** `filterEffect` rewrites `filter().department` from the ObjectId to
the department *code*, for the badge, while `EquipmentService.getEquipment` sends that same field as a
query param. It works only because `queryParamsHandling` sets the id again and fetches before the effect's
own request returns. PROJECT-SYNC P2 has the fix: guard the param with `isObjectId()`.

## Signals and streams

- Local component state is signals: `signal()`, `computed()`, `effect()`. The app is zoneless, so a plain
  field changed in a subscription re-renders only if a signal happens to change with it. New state that a
  template reads is a signal.
- State shared across components and not driven by the URL is on `AuthService`: `profile` is a signal, and
  `loggedInSubject` is a `BehaviorSubject`.

## Inputs and outputs

`@Input()` / `@Output()` decorators are the house style, matching elyui. Only `inventory-toolbar` and
`borrow-toolbar` use `input()`, for `filters`, because a `computed()` reads it. Don't spread `input()`
without a decision.

## Routes

Four features, each lazy: `login` (the homepage module), `borrow`, `inventory`, `borrowed-equipment`.
`''` and `**` both go to `/borrow`. `inventory` adds `roleGuard(INVENTORY_ROLES)` on top of `authGuard`.

Each lazy module is a near-empty `NgModule` whose only job is to route to a standalone component. That is
legacy scaffolding. **Don't copy it:** a new feature uses `loadComponent` straight to its component.
