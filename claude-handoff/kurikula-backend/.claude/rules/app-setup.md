---
paths:
  - "src/main.ts"
  - "src/app.module.ts"
  - "src/common/**"
  - ".env.example"
  - "tsconfig*.json"
---

# App setup

`main.ts` sets the `api` prefix, the `ValidationPipe`, `GlobalExceptionFilter`, `ResponseInterceptor`, and
CORS for `http://localhost:4201` only. The guards are `APP_GUARD` providers in `app.module.ts`, in this order:
`AuthGuard`, then `RolesGuard`.

## Validation

`ValidationPipe({ whitelist: true, transform: true })`. An undeclared field is **stripped, not rejected**, and
that is also what stops a caller from choosing their own role. `forbidNonWhitelisted` is off on purpose.

- **List query DTOs extend `PaginationQueryDto`.** Its `page = 1` and `limit = 25` defaults matter: kurikula
  never sends `limit`, and without a default the skip becomes `NaN` and the list comes back empty.
- `@nestjs/mapped-types` is not installed, so there is no `PartialType()`.
- A rule that must hold on every way in, not only over HTTP, goes in `schema.pre('validate')`.

## The envelope

`ResponseInterceptor` wraps every reply in 7 fields: `data, total, page, limit, hasNextPage, message,
success`. `hasNextPage` drives every "Show more..." button.

A handler that returns a **bare array** gets `total: 0, page: 1`. So a paginated list returns the envelope
itself:

```ts
return { data, message: '…', page: query.page, limit: query.limit, total,
         hasNextPage: query.page * query.limit < total };
```

## Errors

`GlobalExceptionFilter` sends `{ success, message, errors, statusCode }`. `errors` is a string, a list, or an
object keyed by field for a duplicate key. kurikula flattens all three and shows the text.

## Env variables

`DATABASE`, `PORT`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `REFRESH_TOKEN_TTL_DAYS`. `.env.example` documents each.
Port **3001**, because 3000 is the AMS backend and kurikula is pinned to 3001. `JWT_SECRET` is this service's
own and does not have to match AMS's.
