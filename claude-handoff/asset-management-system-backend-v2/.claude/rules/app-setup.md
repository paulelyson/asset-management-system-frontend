---
paths:
  - "src/main.ts"
  - "src/app.module.ts"
  - "src/common/**"
  - "Dockerfile"
  - "eslint.config.mjs"
---

# App setup

`main.ts` registers, in order: `AuthGuard`, then `RolesGuard` (both resolved with `app.get()`), the `api`
prefix, the `ValidationPipe`, `GlobalExceptionFilter`, `ResponseInterceptor`, and CORS for
`localhost:4200` and `localhost:4201`.

## Validation

`ValidationPipe({ whitelist: true, transform: true })`. An undeclared field is **stripped, not rejected**.
`forbidNonWhitelisted` is off on purpose, because the frontends still send a few fields the server now
derives. So the DTO is the contract: a field missing from it never reaches the service.

`CreateSchoolDto`, `CreateTermDto` and `CreateDepartmentDto` declare nothing, so every field is stripped
and their `POST` routes fail schema validation. The school, term and department query DTOs have no
`page`/`limit` defaults either.

## The envelope

`ResponseInterceptor` wraps every reply in `{ data, total, page, limit, hasNextPage, message, success }`,
plus an optional `meta` for endpoint extras. A handler that returns a bare array gets `total: 0`, so a
paginated list returns `{ data, total, page, limit, hasNextPage }` itself. A handler using `@Res()`, such
as the PDF report, bypasses the wrapper.

## Errors

`GlobalExceptionFilter` sends `{ success: false, message, errors, statusCode }`.

| Thrown | Reply |
|---|---|
| Mongoose `ValidationError` | 400, `errors` is a list of messages |
| Duplicate key (`11000`) | 400, `errors` is `{ code: 'CPE101 already exists' }` |
| Any `HttpException` | Its own status. `errors` is its message, a string or a list |
| Anything else | 500, and logged with its stack |

## Env variables

| Name | Read by | If missing |
|---|---|---|
| `DATABASE` | `app.module.ts` | `mongodb://127.0.0.1:27017/asset_mgt_local` |
| `PORT` | `main.ts` | `3000` |
| `JWT_SECRET` | `auth.module.ts` | a development fallback that must never ship |
| `JWT_EXPIRES_IN` | `auth.module.ts` | `15m` |
| `REFRESH_TOKEN_TTL_DAYS` | `auth.service.ts` | `7`. Read at module level, before `.env` loads, so the `.env` value is probably ignored |

The Dockerfile's comment mentions `CORS_ORIGIN`, but no code reads it.

`common/` must not import from a feature module. `transaction.util.ts` and `roles.decorator.ts` already do;
don't add more.
