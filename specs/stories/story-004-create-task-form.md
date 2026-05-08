# User Story

**Story ID:** STORY-004
**Epic ID:** EPIC-001
**Title:** Create Task Form
**Status:** BACKLOG
**Priority:** HIGH
**Sprint:** Sprint 1
**Created:** 2026-05-08
**Last Updated:** 2026-05-08
**Assigned To:** [NAME]

---

## 1. User Story

```
As Alex,
I want to create a new task by clicking the "+ Add Task" button in any column,
So that I can capture work items instantly and see them appear on the board without a page reload.
```

---

## 2. Acceptance Criteria

- [ ] **AC-1:** Given the board is visible, when Alex clicks the **"+ Add Task"** button in any column, then a modal opens with a **Title** input (required) and a **Description** textarea (optional) pre-focused on the Title field.
- [ ] **AC-2:** Given the modal is open with the Title field empty, when Alex clicks **Save** or presses **Enter**, then no task is created, the modal remains open, and an inline validation message "Title is required" appears below the Title input.
- [ ] **AC-3:** Given Alex has typed a title ("Build login page"), when she clicks **Save** or presses **Enter**, then the modal closes, a new task card appears at the **top of the To Do column**, and the column count badge increments by 1.
- [ ] **AC-4:** Given the modal is open, when Alex presses **Escape** or clicks **Cancel**, then the modal closes with no task created and no validation messages shown on re-open.
- [ ] **AC-5:** Given a task is created, when the board state is inspected in React DevTools, then the new task has a unique `id` (UUID), `column: 'todo'`, and `order: 0` (inserted at the front, existing tasks shift by +1).
- [ ] **AC-6:** Given the modal opens from any column's "+ Add Task" button, when the modal saves, then the task always lands in **To Do** (column is not inherited from the button's column in V1).

---

## 3. Technical Notes

### Implementation Guidance
Create a `useTasks` hook in `src/hooks/useTasks.ts` that owns the `Task[]` state and exposes `addTask`, `updateTask`, `deleteTask` handlers. `STORY-004` implements `addTask`.

`addTask` logic:
1. Generate `id` via `crypto.randomUUID()`
2. Set `column: 'todo'`
3. Set `order: 0`; increment `order` of all existing `'todo'` tasks by 1
4. Prepend the new task to the state array

The modal is a shared `<TaskModal>` component that accepts `mode: 'create' | 'edit'`, an optional `initialValues`, an `onSave` callback, and an `onCancel` callback. In create mode, `initialValues` is `{ title: '', description: '' }`. The modal renders as a portal (`ReactDOM.createPortal`) appended to `document.body` to avoid z-index and overflow issues.

Title validation: use controlled input with a `touched` flag — only show validation error after the first Save attempt, not on initial render.

### Affected Areas
- **Frontend:** `src/hooks/useTasks.ts` (new), `src/components/TaskModal/TaskModal.tsx` (new), `src/components/Column/Column.tsx` (add button + open handler)
- **Backend:** None
- **Database:** In-memory state only in this story (EPIC-002 adds localStorage)
- **API:** None

### Dependencies
- **Depends On:** STORY-001 (column layout), STORY-002 (`Task` interface), STORY-003 (`TaskCard` renders the result)
- **Blocks:** STORY-005 (edit modal reuses `TaskModal`), STORY-006 (delete requires tasks to exist)
- **External:** `ReactDOM.createPortal` — built into React, no additional dependency

### Security & Privacy Considerations
Title and description inputs must render user input as text content only. `TaskModal` must never call `dangerouslySetInnerHTML`. Input length should be capped at the HTML level (`maxLength={200}` on title, `maxLength={2000}` on description) to prevent excessively large localStorage payloads.

---

## 4. Estimation

| Field | Value |
|---|---|
| **Story Points** | 3 |
| **T-Shirt Size** | S |
| **Estimated Hours** | 5–6 |
| **Complexity** | MEDIUM |

---

## 5. INVEST Checklist

- [x] **I — Independent:** Requires STORY-001–003 to be merged; otherwise independent. The `useTasks` hook introduced here is a clean boundary — no other stories need to be in progress simultaneously.
- [x] **N — Negotiable:** Modal layout, button labels ("Save" vs "Create"), and validation message wording are open. The data contract (title required, lands in To Do at order 0) is fixed.
- [x] **V — Valuable:** This is the first time a user can actually add data to the board. Without task creation, the board is read-only and useless. The highest-value interaction in the entire product.
- [x] **E — Estimable:** Controlled form with validation + portal modal is a well-understood React pattern. 3 points accounts for the `useTasks` hook scaffolding and portal integration.
- [x] **S — Small:** Single creation flow. Edit and delete are separate stories. Completable in one day.
- [x] **T — Testable:** All ACs are verifiable via DOM interaction tests (React Testing Library) or manual testing against the running app.

---

## 6. Design & Assets

- **Figma / Design Link:** TBD
- **Screenshots / Mockups:** Centred modal overlay with backdrop. Header: "New Task". Title input (full width, autofocused). Description textarea (4 rows). Footer: "Cancel" (secondary) | "Save" (primary, blue). Validation error in red below Title when triggered.
- **Related Design System Components:** None — custom modal in V1

---

## 7. Testing Notes

### Test Cases
| ID | Scenario | Expected Result | Type |
|----|----------|-----------------|------|
| TC-1 | Click "+ Add Task"; type title; click Save | Modal closes; card appears in To Do; count badge = 1 | Integration |
| TC-2 | Click "+ Add Task"; leave title empty; click Save | Modal stays open; "Title is required" error shown | Unit |
| TC-3 | Click "+ Add Task"; type title; press Escape | Modal closes; no card added; count badge unchanged | Unit |
| TC-4 | Click "+ Add Task"; type title; press Enter | Same result as TC-1 — form submits on Enter | Integration |
| TC-5 | Create 3 tasks sequentially | All 3 appear in To Do in reverse creation order (latest at top) | Integration |
| TC-6 | Open modal; type title; click Cancel | Modal closes; no task added; re-opening modal shows empty inputs | Unit |
| TC-7 | Inspect created task in state | `id` is a valid UUID; `column` is `'todo'`; `order` is `0` | Unit |

### Edge Cases to Consider
- Title input with only whitespace (spaces/tabs) should be treated as empty — trim before validation
- Creating tasks rapidly (multiple quick clicks on Save) should not generate duplicate IDs
- The modal backdrop click should close the modal (same as Cancel) — confirm expected behaviour with PO before implementing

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
