# User Story

**Story ID:** STORY-002
**Epic ID:** EPIC-001
**Title:** Task Data Model
**Status:** BACKLOG
**Priority:** HIGH
**Sprint:** Sprint 1
**Created:** 2026-05-08
**Last Updated:** 2026-05-08
**Assigned To:** [NAME]

---

## 1. User Story

```
As an engineer building the Personal Task Board,
I want a shared TypeScript interface that defines the shape of a Task,
So that all components and hooks have a single, consistent, type-safe contract for task data.
```

---

## 2. Acceptance Criteria

- [ ] **AC-1:** Given `src/types.ts` exists, when any component or hook imports `Task`, then it receives an interface with at minimum: `id: string`, `title: string`, `description: string`, `column: 'todo' | 'inProgress' | 'done'`, `order: number`.
- [ ] **AC-2:** Given a developer attempts to assign an invalid column value (e.g., `column: 'review'`), when TypeScript compiles, then a type error is raised at the assignment site.
- [ ] **AC-3:** Given `tsc --noEmit` is run after this story is merged, when compilation completes, then there are zero TypeScript errors across the entire project.
- [ ] **AC-4:** Given any component references task data, when the file is inspected, then it imports types exclusively from `src/types.ts` — no local inline type definitions for `Task`.
- [ ] **AC-5:** Given the `Column` type is needed (e.g., for column metadata), when it is used, then it is exported from `src/types.ts` as `type Column = { id: 'todo' | 'inProgress' | 'done'; label: string }`.

---

## 3. Technical Notes

### Implementation Guidance
Create `src/types.ts` as the single source of truth for all shared domain types. In addition to `Task` and `Column`, export a `ColumnId` type alias (`type ColumnId = 'todo' | 'inProgress' | 'done'`) to avoid repeating the union literal in multiple places. Use `crypto.randomUUID()` (available in all target browsers) as the ID generation strategy — document this in a comment so it is not changed without consideration.

```typescript
// src/types.ts

export type ColumnId = 'todo' | 'inProgress' | 'done';

export interface Task {
  id: string;           // UUID generated via crypto.randomUUID()
  title: string;        // Required; max 200 chars enforced at form level
  description: string;  // Optional content; empty string default
  column: ColumnId;
  order: number;        // Zero-based integer; lower = higher in column
}

export interface Column {
  id: ColumnId;
  label: string;        // Display label: 'To Do' | 'In Progress' | 'Done'
}

export const COLUMNS: Column[] = [
  { id: 'todo',       label: 'To Do' },
  { id: 'inProgress', label: 'In Progress' },
  { id: 'done',       label: 'Done' },
];
```

The `COLUMNS` constant provides the canonical column order used by the board renderer — prevents magic strings and ensures column order is controlled in one place.

### Affected Areas
- **Frontend:** `src/types.ts` (new file); all subsequent components import from here
- **Backend:** None
- **Database:** The `Task` interface directly maps to the localStorage JSON schema
- **API:** None

### Dependencies
- **Depends On:** STORY-001 (project must be scaffolded)
- **Blocks:** STORY-003, STORY-004, STORY-005, STORY-006 — all require the `Task` interface
- **External:** None

### Security & Privacy Considerations
`crypto.randomUUID()` is used for ID generation — it is cryptographically random and safe. No PII is stored in the data model; task titles and descriptions are user-controlled.

---

## 4. Estimation

| Field | Value |
|---|---|
| **Story Points** | 1 |
| **T-Shirt Size** | XS |
| **Estimated Hours** | 1–2 |
| **Complexity** | LOW |

---

## 5. INVEST Checklist

- [x] **I — Independent:** Depends only on having a project scaffold (STORY-001); no logic or UI dependencies.
- [x] **N — Negotiable:** Field names and types are open to discussion before merging; once merged, treated as a stable contract.
- [x] **V — Valuable:** Without a shared type definition, each component would define its own local shape, leading to drift and runtime bugs. This story prevents that category of defect for the entire project lifetime.
- [x] **E — Estimable:** Writing a TypeScript interface and a constant array is a well-understood, bounded task. 1 point.
- [x] **S — Small:** Single file, pure type definitions, no runtime logic. Completable in under 2 hours.
- [x] **T — Testable:** AC-1 to AC-5 are all verifiable via TypeScript compilation (`tsc --noEmit`) and code inspection.

---

## 6. Design & Assets

- **Figma / Design Link:** N/A — data model story, no UI
- **Screenshots / Mockups:** N/A
- **Related Design System Components:** None

---

## 7. Testing Notes

### Test Cases
| ID | Scenario | Expected Result | Type |
|----|----------|-----------------|------|
| TC-1 | Assign `column: 'review'` to a `Task` object | TypeScript compiler error at that line | Unit (type-check) |
| TC-2 | Import `Task` in a new component file | IntelliSense shows all 5 fields with correct types | Manual / IDE |
| TC-3 | Run `tsc --noEmit` after this story merges | Zero errors | Build |
| TC-4 | Inspect `COLUMNS` array at runtime | Length is 3; ids are `'todo'`, `'inProgress'`, `'done'` in order | Manual |

### Edge Cases to Consider
- Ensure `description` defaults to `''` (empty string) rather than `undefined` — this simplifies form binding and JSON serialisation
- The `order` field must be zero-based and contiguous within a column; document that gaps are allowed but the board should re-normalise on every mutation

---

## 8. Definition of Done

- [ ] Code implemented and peer-reviewed (PR approved)
- [ ] All acceptance criteria verified
- [ ] Unit / integration tests written and passing
- [ ] No new linting errors introduced
- [ ] Documentation updated (if applicable)
- [ ] Product Owner sign-off received

---

**Document Control**
- Version: 1.0
- Last Updated: 2026-05-08
