---
paths:
  - "projects/elyui/src/lib/components/**"
  - "docs/known-issues.md"
---

# Migration

The strict rules (one component, on an explicit go signal, then stop) are in CLAUDE.md. This is the detail.

**The aim is to copy a component as it is. Enhancement comes later.** Don't refactor, improve or restructure one
while copying it.

## Classify the source first

That rule assumes the source is good. The package is published, so copying a defect ships it. Before copying,
say which of these the source is:

- **`solid`**: copy as is.
- **`stub`, `broken` or `unstyled`**: say exactly what is missing or wrong and what would need building, then
  **wait for my call.** Don't copy the defect silently, and don't fix it silently either.

## What is left

| Component | State |
|---|---|
| `empty-placeholder` | Flag it: the text "No items." is hardcoded, with no input |
| `side-navigation` | Flag it: a near-stub with no API. Menu and Navbar already fill its slot, and whether it is dropped is **undecided** |
| `toggle-button-group` | **Dropped.** An empty stub, superseded by SegmentedControl |

Everything else has been migrated. Tooltip, Menu and Navbar were written here, not migrated.

When a component lands, update the Status section of the root `README.md` and the component list in
`projects/elyui/README.md`.
