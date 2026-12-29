---
paths:
  - "src/borrowed-equipment/**"
  - "src/common/utils/transaction.util.ts"
  - "src/common/utils/transaction.util.spec.ts"
---

# Borrowing

A borrow holds items, and each item holds an append-only list of `transactions`. Its current state is worked
out from them by `getAccumulatedStatus()`: how many units sit at each stage now. Nothing stores a status
directly.

## The lifecycle

`requested → approved → released → mark_returned → returned`, with exits to `cancelled` and `unreturned`.

The status says **what** happened. **Who** did it is `updatedBy` and `actedAsRole`, both stamped by the server
and never read from the body.

| Move to | Who may |
|---|---|
| `requested` | The borrower |
| `approved` | The class's instructor, a chairman of the class's department, or the lab in charge of the room the equipment is in |
| `released`, `returned` | The lab in charge or assistant of that room |
| `mark_returned` | The borrower only. They claim it, staff confirm it |
| `cancelled` | The borrower, or anyone who could approve it. Only while still `requested` |
| `unreturned` | Lab staff, from `mark_returned` |

## Where each rule lives

- `policies/approval.policy.ts`, `transaction.policy.ts`, `visibility.policy.ts`: pure functions, each with a
  spec. A rule change edits the function **and** its spec.
- `transaction.util.ts`: quantity arithmetic only. "Are there enough units" is a separate question from "may
  you".
- `enums/borrowed-equipment.enum.ts`: edit `STATUS_GROUPS` and `STATUS_EXITS`. `STATUS_FLOW`,
  `STATUS_SOURCE` and `EXIT_SOURCES` are derived from them.

**The AMS frontend mirrors these rules** in `BorrowService.getRowActions` to decide which buttons show. Any
change to who may do what is handed over for that file too.

## Traps

- **Do not remove `APPROVED` from `STATUS_EXITS`** to stop late cancellations. Old records were cancelled
  after approval, and their totals would stop balancing. `CANCELLABLE_FROM` is the setting for that.
- `SWAP POINT` comments mark rules the client may change. Two are open: how many approvals are needed
  (`REQUIRED_APPROVALS`), and how late a borrow can be cancelled. Ask before moving either.
- `instructor`, `department` and `classLocations` are a snapshot taken when the borrow is made, on purpose.
  The equipment's **location is read live**, because equipment moves and authority follows the room.
- Lab authority is the room, never the room's department. `Location.department` is empty on nearly every
  record.
- Visibility is wider than approval: an assistant sees a room's borrows but can't approve one. The clauses
  are joined with OR. A mistake here is a leak between departments.
- The `status` filter on the list runs **after** paging, so a filtered page can come back short while
  `total` still counts everything.
