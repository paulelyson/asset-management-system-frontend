---
paths:
  - "src/equipment/**"
  - "src/equipment-change-log/**"
---

# Equipment

- Reads are open to any logged-in user, because students browse the catalogue to borrow. Creating and
  updating need `LAB_IN_CHARGE`, `CHAIRMAN` or `ASSISTANT`. That is a role check only: nothing yet limits
  them to their own department or room.
- `GET /api/equipment` returns the list in `data` and the badge number in `meta.pendingApprovalCount`.
- `distinct/:field` accepts `brand`, `type`, `categories`, `status` and `color`. `status` is not a schema
  field.

## Change logs

Creating equipment writes a `pending` log. Updating it writes one with the field diff, and sets
`confirmed: false`. An update that changes nothing writes none. Resolving a log sets `approved` or
`rejected`, and `confirmed` becomes true once no pending log is left, **whichever way they were resolved**.

A log is an audit trail. It is written as a side effect, never posted directly.

`update` stamps `updatedBy` from the token. **`create` still takes `updatedBy` from the body**, so a caller
can name someone else.

## The PDF report

`POST /api/equipment/report/download` renders `templates/equipment-report.hbs` with Puppeteer and streams it
through `@Res()`. It reuses `find()`, so it covers only the page and limit it is given. The Docker image does
not install Chromium, so the report fails in a container.

## Names to leave alone unless asked

- `EquipmentTag.NON_INVENTORY` is `non_inventory`, while `EquipmentInventoryType.NON_INVENTORY` is
  `non-inventory`. `hasTag` carries the same idea a third time.
- `dto/report.equipment.dto.ts` and `utils/diff-eqipment.util.ts` are misnamed. Rename one only when a task
  already touches it.
