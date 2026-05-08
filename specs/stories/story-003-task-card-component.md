# User Story

**Story ID:** STORY-003
**Epic ID:** EPIC-001
**Title:** Task Card Component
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
I want to see my tasks displayed as cards inside the correct Kanban column,
So that I can scan the state of all my work at a glance without opening anything.
```

---

## 2. Acceptance Criteria

- [ ] **AC-1:** Given a `Task` object is passed to `<TaskCard>`, when the component renders, then the task's `title` is visible and the `description` (truncated to 2 lines) is visible below it.
- [ ] **AC-2:** Given a task belongs to column `'inProgress'`, when the board renders, then that task's card appears inside the **In Progress** column — not in To Do or Done.
- [ ] **AC-3:** Given a column contains zero tasks, when the board renders, then the column displays the placeholder message "No tasks yet" in place of any card.
- [ ] **AC-4:** Given the user hovers over a task card, when the pointer enters the card, then an **edit icon** (pencil) and a **delete icon** (×) become visible on the card.
- [ ] **AC-5:** Given the user moves the pointer away from the card, when the pointer leaves, then the edit and delete icons are hidden again (not just invisible — not consuming click events).
- [ ] **AC-6:** Given a task has an empty `description`, when the card renders, then no description area or empty space is shown below the title.

---

## 3. Technical Notes

### Implementation Guidance
`TaskCard` is a pure presentational component — it receives a `Task` prop and two callbacks (`onEdit`, `onDelete`) and renders nothing else. Do not put any state inside `TaskCard` beyond hover state for icon visibility. Use CSS `visibility: hidden` / `visible` (not `display: none`) so the card height does not jump on hover. Description truncation should be achieved with CSS (`-webkit-line-clamp: 2; overflow: hidden; display: -webkit-box; -webkit-box-orient: vertical`) rather than JavaScript string slicing.

Column rendering: the `<Column>` component receives a filtered array of tasks (filtered by `column` field, sorted by `order`) and maps them to `<TaskCard>` instances.

```typescript
// Suggested component signature
interface TaskCardProps {
  task: Task;
  onEdit: (task: Task) => void;
  onDelete: (taskId: string) => void;
}
```

### Affected Areas
- **Frontend:** `src/components/TaskCard/TaskCard.tsx`, `src/components/TaskCard/TaskCard.module.css`, `src/components/Column/Column.tsx`
- **Backend:** None
- **Database:** None
- **API:** None

### Dependencies
- **Depends On:** STORY-001 (Column component scaffold), STORY-002 (`Task` interface)
- **Blocks:** STORY-004, STORY-005, STORY-006 (all render or interact with `TaskCard`)
- **External:** None

### Security & Privacy Considerations
Task `title` and `description` are rendered as text content, not `innerHTML` — no XSS risk. Do not use `dangerouslySetInnerHTML` anywhere in this component.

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

- [x] **I — Independent:** Requires STORY-001 and STORY-002 to be merged, but has no other dependency. Can be developed as soon as those land.
- [x] **N — Negotiable:** Visual design of the card (colours, border radius, shadow) is open; the data shown (title, description, action icons) is fixed by AC.
- [x] **V — Valuable:** Without cards, the board is empty columns. This story makes user data visible for the first time — the primary value proposition of the Kanban board.
- [x] **E — Estimable:** Presentational component with CSS hover state. 2 points is confident; no unknowns.
- [x] **S — Small:** Single component + column integration. No state logic, no async behaviour. Completable in half a day.
- [x] **T — Testable:** All ACs verifiable by rendering the component with mock data and inspecting the DOM / visual output.

---

## 6. Design & Assets

- **Figma / Design Link:** TBD
- **Screenshots / Mockups:** Card: white background, subtle box-shadow, 8px border-radius. Title in 14px medium weight. Description in 12px muted colour, max 2 lines. On hover: edit (pencil) icon top-right, delete (×) icon top-right next to edit.
- **Related Design System Components:** None — custom card styles in V1

---

## 7. Testing Notes

### Test Cases
| ID | Scenario | Expected Result | Type |
|----|----------|-----------------|------|
| TC-1 | Render `<TaskCard>` with title "Fix login bug" and description "Check token expiry" | Title and truncated description visible | Unit |
| TC-2 | Render `<TaskCard>` with empty `description` | No description element rendered; title stands alone | Unit |
| TC-3 | Render `<Column>` with 3 tasks assigned to `'todo'` | 3 cards rendered; column count badge shows `3` | Unit |
| TC-4 | Render `<Column>` with 0 tasks | "No tasks yet" placeholder visible; no card elements | Unit |
| TC-5 | Simulate mouse enter on `<TaskCard>` | Edit and delete icons become visible | Unit |
| TC-6 | Simulate mouse leave on `<TaskCard>` | Edit and delete icons hidden; no layout shift | Unit |
| TC-7 | Render task with column `'inProgress'` on full board | Card appears only in In Progress column | Integration |

### Edge Cases to Consider
- Task title at maximum length (200 characters) should not overflow the card — use `word-break: break-word`
- Cards should render in `order` sequence within the column — verify sort is applied before rendering
- Multiple cards in a column should not collapse card heights on hover state change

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
