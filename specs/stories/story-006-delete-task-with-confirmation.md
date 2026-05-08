# User Story

**Story ID:** STORY-006
**Epic ID:** EPIC-001
**Title:** Delete Task with Confirmation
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
I want to delete a task with a confirmation step before it is removed,
So that I can clean up completed or cancelled tasks without risking accidental data loss.
```

---

## 2. Acceptance Criteria

- [ ] **AC-1:** Given a task card is visible and the user hovers over it, when the **delete icon** (×) becomes visible and is clicked, then a confirmation dialog appears containing the message "Delete **[task title]**?" with **Confirm** and **Cancel** buttons.
- [ ] **AC-2:** Given the confirmation dialog is open, when Alex clicks **Confirm**, then the task card is removed from the board immediately, the column count badge decrements by 1, and the dialog closes.
- [ ] **AC-3:** Given the confirmation dialog is open, when Alex clicks **Cancel** or presses **Escape**, then the dialog closes and the task remains on the board unchanged.
- [ ] **AC-4:** Given two tasks exist in the same column, when Alex deletes one, then only the deleted task is removed; the other task remains in its original position.
- [ ] **AC-5:** Given the last task in a column is deleted, when the deletion is confirmed, then the column displays the "No tasks yet" placeholder and the count badge shows `0`.
- [ ] **AC-6:** Given a task is deleted, when the board state is inspected in React DevTools, then the deleted task's `id` no longer exists in the `tasks` array and no orphaned data remains.

---

## 3. Technical Notes

### Implementation Guidance
The confirmation dialog should be a lightweight inline component — not a full modal — rendered conditionally within the `TaskCard` or as a small overlay anchored to the card. A simple approach: render a `<div role="dialog" aria-modal="true" aria-label="Confirm deletion">` as a positioned overlay on the card. This avoids introducing a second full modal pattern.

Alternatively, a shared `<ConfirmDialog>` component (separate from `TaskModal`) can be used if a second modal pattern is acceptable. Decide with the team before implementation.

`deleteTask` logic in `useTasks`:
```typescript
deleteTask(id: string): void {
  setTasks(prev => prev.filter(t => t.id !== id))
}
```

No reordering of `order` values is required after deletion — gaps in the `order` sequence are acceptable. The board renders cards sorted by `order`, so gaps cause no visual issues.

The delete icon should have `aria-label="Delete task: [task title]"` (dynamically interpolated) so screen readers announce what will be deleted before the user confirms.

### Affected Areas
- **Frontend:** `src/hooks/useTasks.ts` (add `deleteTask`), `src/components/TaskCard/TaskCard.tsx` (wire delete icon + confirmation), `src/components/Column/Column.tsx` (pass `onDelete` callback)
- **Backend:** None
- **Database:** In-memory state only in this story (EPIC-002 persists deletions to localStorage)
- **API:** None

### Dependencies
- **Depends On:** STORY-003 (`TaskCard` with delete icon affordance), STORY-004 (`useTasks` hook exists)
- **Blocks:** Nothing — this is the final story in EPIC-001
- **External:** None

### Security & Privacy Considerations
The confirmation dialog prevents accidental deletion — do not add a "don't show again" option in V1, as this removes the safety net for all future deletes. The deleted task must be removed from both React state and (after EPIC-002) localStorage — no tombstone or soft-delete pattern needed in V1.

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

- [x] **I — Independent:** Requires `TaskCard` (STORY-003) and `useTasks` (STORY-004) to exist, but adds a self-contained interaction. Edit (STORY-005) and delete can be developed in parallel by different engineers if needed.
- [x] **N — Negotiable:** The confirmation UI (inline card overlay vs. full modal vs. browser `window.confirm`) is negotiable. ACs specify only that a confirmation step exists before permanent deletion.
- [x] **V — Valuable:** Without a confirmation step, a misclick on the delete icon would permanently remove a task. The confirmation protects the user's data and builds trust in the tool.
- [x] **E — Estimable:** `deleteTask` is a one-liner filter; the only complexity is the confirmation UI component. 2 points is right.
- [x] **S — Small:** One new hook method plus a small confirmation UI. No new components unless the team opts for a `ConfirmDialog`. Completable in half a day.
- [x] **T — Testable:** All ACs are testable via DOM interaction: hover card → click delete → confirm/cancel → verify task presence in state.

---

## 6. Design & Assets

- **Figma / Design Link:** TBD
- **Screenshots / Mockups:** Small confirmation popover anchored below the delete icon. Contains: task title in bold, "Delete [title]?" message, red "Confirm" button, grey "Cancel" button. No backdrop — it is a focused inline interaction, not a blocking modal.
- **Related Design System Components:** None — custom confirmation UI in V1

---

## 7. Testing Notes

### Test Cases
| ID | Scenario | Expected Result | Type |
|----|----------|-----------------|------|
| TC-1 | Hover card; click delete icon | Confirmation dialog visible with task title | Unit |
| TC-2 | Confirmation open; click Confirm | Card removed; count badge decrements; dialog closed | Integration |
| TC-3 | Confirmation open; click Cancel | Dialog closed; card still present; count badge unchanged | Unit |
| TC-4 | Confirmation open; press Escape | Same as TC-3 | Unit |
| TC-5 | Delete one of two tasks in a column | Only the targeted task removed; other task unaffected | Integration |
| TC-6 | Delete the last task in a column | "No tasks yet" placeholder appears; count badge = 0 | Integration |
| TC-7 | Inspect state after deletion | Deleted task's `id` absent from `tasks` array | Unit |

### Edge Cases to Consider
- If the delete icon is clicked while the edit modal for the same task is open, the system should prevent this state (disable delete affordance while that task's edit modal is open — or close the edit modal first)
- Rapidly double-clicking the Confirm button should not call `deleteTask` twice — debounce or disable the button after the first click
- The confirmation dialog must not block keyboard navigation for the rest of the board while open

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
