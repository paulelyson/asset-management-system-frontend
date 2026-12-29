---
paths:
  - "src/app/services/**"
  - "src/app/models/ApiResponse.ts"
---

# Services

Every HTTP service is `providedIn: 'root'`, builds its URL from `environment.api_url + '/api/…'`, sends
filters as `HttpParams`, and returns `Observable<ApiResponse<T>>`.

## The envelope

`ApiResponse<T>` has 7 fields: `data, message, success, page, limit, total, hasNextPage`. An optional
`meta` carries endpoint extras, today only the equipment list's `pendingApprovalCount`. Every response is
wrapped in it except the PDF report, which is a `blob`.

## Errors

The backend sends `{ success: false, message, errors, statusCode }`. `errors` can be a string, an array or
an object keyed by field.

**Error handling is half migrated.** `ExceptionService.handleError` is the intended handler, used by
`equipment`, `borrow` and `location`. `auth`, `user`, `department` and `course-offering` still carry their
own. When you touch one of those, propose moving it over. Never add another local variant.

Two gaps in the shared handler: it reads `err.error.errors` without optional chaining, so a response with
no body throws a `TypeError`, and an object-shaped `errors` renders as `[object Object]`. kurikula's copy
handles both.

## Row builders

`BorrowService.getRowData` / `getRowActions` and `EquipmentService.getRowData` build the `ely-data-row`
column configs inside the service. That is the existing pattern, so follow it rather than inventing a
second one, and don't extend it further than needed.

- `getRowActions` **mirrors the server's borrow policies**
  (`borrowed-equipment/policies/` in the backend). It only decides which buttons show. The server
  re-checks everything. A rule change there has to be made here too.
- A joined field can be missing when its reference no longer resolves. Optional-chain every populated path
  with a fallback. These run inside the template's `@for`, so one `TypeError` blanks the whole list, not
  one row.

## Who owns the data

kurikula's backend owns writes to users, assignments, courses, course offerings and locations. AMS only
reads them. Don't add a create or update call for those here.
