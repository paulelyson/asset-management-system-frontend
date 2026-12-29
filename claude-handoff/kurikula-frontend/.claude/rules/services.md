---
paths:
  - "src/app/services/**"
  - "src/app/models/data/api-response.model.ts"
  - "docs/API-CONTRACT.md"
---

# Services

Every HTTP service is `providedIn: 'root'`, builds its URL from `environment.api_url + '/api/…'`, sends
filters as `HttpParams`, and returns `Observable<ApiResponse<T>>`.

- `ApiResponse<T>` has 7 fields: `data, message, success, page, limit, total, hasNextPage`.
- **`limit` is never sent, on purpose.** The server's default of 25 is the page size.
- **Ids go in, populated records come out.** A payload sends `department: "<_id>"`. The reply has
  `department: { _id, code, name }`, in the same shape as the list.
- Every endpoint is described in `docs/API-CONTRACT.md`. Update it when a call changes.

## Errors

The backend sends `{ success, message, errors, statusCode }`. `ExceptionService.handleError` turns it into an
`Error` whose message is ready to show: it flattens a list or a field-keyed object, and survives a response with
no body. A 409 on delete names what is in the way, so show it as is and keep the row.

## Row builders

`getCourseRowData`, `getCourseOfferingRowData`, `getLocationRowData` and `UserService.getRowData` build the
`ely-data-row` column configs inside the service. Follow that pattern for a new list.

- **Optional-chain every populated path, with a fallback**: `course.department?.code ?? '-----'`. These run
  inside the template's `@for`, so one `TypeError` blanks the whole list. One missing instructor once hid 113
  offerings. `required` on the server says nothing about whether the target still exists.
- `canEdit` is decided by the component and passed in. It only hides buttons. The server refuses the write.
- Action colours follow what the action does, not the status of the row.
