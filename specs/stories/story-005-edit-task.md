# User Story

**Story ID:** STORY-005
**Epic ID:** EPIC-001
**Title:** Edit Task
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
I want to click on a task card to open an edit form pre-filled with the task's current content,
So that I can update a task's title or description as my work evolves without recreating it.
```

---

## 2. Acceptance Criteria

- [ ] **AC-1:** Given a task card is visible on the board, when Alex clicks the **edit icon** (pencil) on the card, then a modal opens with the Title and Description fields pre-populated with the task's current values.
- [ ] **AC-2:** Given the edit modal is open, when Alex changes the title to "Updated title" and clicks **Save**, then the modal closes and the task card immediately reflects the new title — without a page reload.
- [ ] **AC-3:** Given the edit modal is open, when Alex clears the Title field and clicks **Save**, then no update is applied, the modal remains open, and "Title is required" validation error appears.
- [ ] **AC-4:** Given the edit modal is open, when Alex clicks **Cancel** or presses **Escape**, then the modal closes and the task retains its original, unmodified values.
- [ ] **AC-5:** Given Alex edits the description only (title unchanged), when she saves, then only the `description` field is updated — `id`, `column`, and `order` remain identical to before the edit.
- [ ] **AC-6:** Given two task cards exist, when Alex edits one, then only that card's content changes; the other card is unaffected.

---

## 3. Technical Notes

### Implementation Guidance
The edit flow reuses the `<TaskModal>` component built in STORY-004 with `mode: 'edit'` and `initialValues` set to the selected task's current `{ title, description }`. The `onSave` callback calls `updateTask` from `useTasks`.

`updateTask` logic in `useTasks`:
```typescript
updateTask(id: string, changes: Pick<Task, 'title' | 'description'>): void {
  setTasks(prev =>
    prev.map(t => t.id === id ? { ...t, ...changes } : t)
  )
}
```
Only `title` and `description` are editable in V1 — `column` and `order` changes are handled by DnD (EPIC-003). The function signature enforces this via the `Pick` type.

The `onEdit` callback prop of `TaskCard` should set a `editingTaskId: string | null` state in the parent (Column or Board) — the modal renders conditionally based on this value. Do not store the full task object in state — derive it from `tasks.find(t => t.id === editingTaskId)` to avoid stale data.

### Affected Areas
- **Frontend:** `src/hooks/useTasks.ts` (add `updateTask`), `src/components/TaskModal/TaskModal.tsx` (edit mode), `src/components/Column/Column.tsx` (wire `onEdit`)
- **Backend:** None
- **Database:** In-memory state only in this story (EPIC-002 persists changes)
- **API:** None

### Dependencies
- **Depends On:** STORY-003 (`TaskCard` with edit icon), STORY-004 (`useTasks` hook and `TaskModal` already exist)
- **Blocks:** Nothing — STORY-006 (delete) is independent of edit
- **External:** None

### Security & Privacy Considerations
Input fields must enforce the same `maxLength` constraints as the create modal (200 chars title, 2000 chars description). Editing must not expose or mutate any field other than `title` and `description` — enforce this at the `updateTask` type signature level.

---

## 4. Estimation

| Field | Value |
|---|---|
| **Story Points** | 2 |
| **T-Shirt Size** | S |
| **Estimated Hours** | 3–4 |
| **Complexity** | LOW |

---

## 5. INVEST Checklist

- [x] **I — Independent:** Requires STORY-004's `TaskModal` and `useTasks` to exist, but adds only an incremental extension (`updateTask` + pre-filling). Can be developed immediately after STORY-004 merges.
- [x] **N — Negotiable:** Whether clicking the card body (not just the pencil icon) also opens edit is negotiable. ACs specify the pencil icon; body-click can be added without breaking scope.
- [x] **V — Valuable:** Without editing, every mistake in a task title requires deletion and recreation. Editing is a critical quality-of-life feature for daily use.
- [x] **E — Estimable:** Reuses `TaskModal` from STORY-004 — the hard work is done. 2 points for wiring `updateTask` and edit modal pre-fill.
- [x] **S — Small:** Extends an existing modal and adds one new hook method. No new components. Completable in half a day.
- [x] **T — Testable:** All ACs testable with React Testing Library: render board with task, simulate edit icon click, change input, save, inspect updated state.

---

## 6. Design & Assets

- **Figma / Design Link:** TBD — same modal layout as create; header changes to "Edit Task"
- **Screenshots / Mockups:** Modal identical to create modal but with "Edit Task" header and pre-filled inputs
- **Related Design System Components:** `TaskModal` (shared with STORY-004)

---

## 7. Testing Notes

### Test Cases
| ID | Scenario | Expected Result | Type |
|----|----------|-----------------|------|
| TC-1 | Click pencil icon on card; verify modal opens | Modal visible; Title and Description pre-filled with current values | Unit |
| TC-2 | Change title; click Save | Card shows new title; modal closed; no page reload | Integration |
| TC-3 | Clear title; click Save | Validation error "Title is required"; modal stays open | Unit |
| TC-4 | Change description only; click Save | Description updated; title, column, order unchanged | Integration |
| TC-5 | Click Cancel on edit modal | Modal closes; original title and description unchanged | Unit |
| TC-6 | Press Escape on edit modal | Same result as TC-5 | Unit |
| TC-7 | Edit task 1 of 2; inspect task 2 | Task 2 data completely unchanged | Integration |

### Edge Cases to Consider
- If `editingTaskId` refers to a task that no longer exists (e.g., deleted in another tab — V2 concern), `tasks.find` returns `undefined` — guard with an early return and close the modal
- Pre-filled inputs should show the *current* value at the moment the modal opens, not a cached snapshot from the last open — derive from live state
- Saving without making any changes (title and description identical) is a valid no-op — `updateTask` still runs but state does not visually change; this is acceptable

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
