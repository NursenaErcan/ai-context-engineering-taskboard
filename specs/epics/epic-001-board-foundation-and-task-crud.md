# Epic: Board Foundation & Task CRUD

**Epic ID:** EPIC-001
**Title:** Board Foundation & Task CRUD
**Status:** BACKLOG
**Priority:** CRITICAL
**Created:** 2026-05-08
**Last Updated:** 2026-05-08
**Owner:** Product Team

---

## 1. Epic Title

### Full Title
Board Foundation & Task CRUD — Core Kanban Layout with Full Task Lifecycle Management

### Short Description
Establish the three-column Kanban board and deliver complete task creation, editing, and deletion capabilities. This Epic makes the app immediately useful as a task management tool.

---

## 2. Description

### Overview
This Epic delivers the structural foundation of the Personal Task Board: a three-column Kanban layout (To Do / In Progress / Done) with fully functional task cards. Users can create tasks via an inline form, edit them by clicking a card, and delete them with a confirmation step. All state lives in React component state (localStorage integration is handled in EPIC-002).

### Problem Being Solved
Developers have no fast, zero-friction place to capture and track tasks. This Epic gives them a working board — open the app, see your tasks, manage the full lifecycle — without needing drag-and-drop or persistence in place first.

### How It Helps Users
Alex can open the board, immediately create tasks for the day's work, update them as scope changes, and delete ones that are no longer relevant — all within seconds, with no login or setup.

### Business Impact
Unblocks all other epics. Without a working board and task CRUD, there is nothing to persist (EPIC-002), nothing to drag (EPIC-003), and no UX surface to make keyboard-friendly (EPIC-004). Delivers a demonstrable, shareable MVP.

### Related Features
- FR 1.1 — Three-column board layout
- FR 1.2 — Column task count badges
- FR 2.1 — Task creation (click path; keyboard shortcut in EPIC-004)
- FR 2.2 — Task editing
- FR 2.3 — Task deletion with confirmation

---

## 3. Primary Persona

### Persona Name
Alex — The Indie Developer

### Role/Title
Freelance full-stack developer managing 2–3 projects simultaneously

### Goals This Epic Enables
- Quickly capture tasks without leaving the browser
- Edit task details as requirements change
- Remove completed or cancelled tasks to keep the board clean

### Pain Points Addressed
- Existing tools require login and feel slow to open
- GitHub Issues conflates code and task management
- Sticky notes don't persist and don't scale to multiple projects

### Secondary Personas
- Sam (Student Developer) — needs a simple, low-friction task list for coursework
- Jordan (OSS Maintainer) — needs a clean board to separate personal from work tasks

---

## 4. Success Criteria

### User-Facing Success Criteria
- [ ] Users can view a three-column board immediately on page load without any configuration
- [ ] Users can create a task and see it appear in To Do within 1 interaction
- [ ] Users can edit any task field and see the update reflected immediately without a page reload
- [ ] Users can delete a task and have it confirmed before removal — no accidental deletes

### Technical Success Criteria
- [ ] All React components are functional components using hooks only (no class components)
- [ ] TypeScript strict mode passes with zero type errors on `tsc --noEmit`
- [ ] All interactive elements render and respond within 100ms on a modern laptop
- [ ] Board renders correctly on viewport widths ≥ 1024px

### Business Success Criteria
- [ ] A fully functional board with task CRUD is demonstrable at end of Phase 1
- [ ] All 5 FRs covered by this Epic (FR 1.1, 1.2, 2.1–2.3) have passing acceptance criteria
- [ ] Zero unhandled runtime errors in the production Vite build

### Quality Success Criteria
- [ ] Each component has a corresponding TypeScript interface for its props
- [ ] No `any` types used in component code
- [ ] ESLint reports zero errors on `npm run lint`

---

## 5. Scope & Complexity

### Scope Definition

#### Included in This Epic
- Vite + React 18 + TypeScript project scaffold
- Three-column board layout component
- Task card component (display mode)
- Task creation form/modal (click-triggered; `n` key shortcut is EPIC-004)
- Task edit modal (click on card)
- Task deletion with confirmation dialog
- Column task count badge
- In-memory React state management (no localStorage yet)

#### Explicitly Excluded (Out of Scope)
- localStorage persistence — handled in EPIC-002
- Drag-and-drop interaction — handled in EPIC-003
- Keyboard shortcut (`n`) for task creation — handled in EPIC-004
- Keyboard accessibility and focus management — handled in EPIC-004
- Mobile layout — out of V1 scope entirely

### Complexity Assessment

**Overall Complexity:** MEDIUM

**Reasoning:**
- Standard React component composition with hooks
- Modal state management requires careful focus handling stubs (completed in EPIC-004)
- TypeScript interfaces for task data model must be defined here and reused by all other Epics — getting the data shape right matters

**Effort Estimate:** 1 week

**Team Size Required:** 1 engineer

### Key Challenges
- **Data model design:** The `Task` TypeScript interface (id, title, description, column, order) must be stable enough that EPIC-002 and EPIC-003 don't require breaking changes — Mitigation: define and freeze the interface in a shared `types.ts` before building components
- **Modal accessibility stubs:** The edit/create modal needs focus trap and Escape-to-close stubs so EPIC-004 can layer in full keyboard support cleanly — Mitigation: implement basic Escape handling in this Epic; full accessibility in EPIC-004

---

## 6. Dependencies

### External Dependencies
| Dependency | Type | Team/Owner | Status | Impact if Delayed |
|------------|------|------------|--------|-------------------|
| Vite + React 18 + TypeScript toolchain | Build tooling | Engineering | READY | Blocks all development |
| CSS solution (CSS Modules or Tailwind) | Styling | Engineering | READY | Minor — can swap early |

### Internal Dependencies
| Feature | Epic | Status | Impact |
|---------|------|--------|--------|
| Stable `Task` TypeScript interface | EPIC-001 (self) | READY | EPIC-002, 003, 004 all import from this |
| Board layout and column components | EPIC-001 (self) | READY | EPIC-003 (DnD) wraps these components |

### Blocked By
- None — this is the first Epic and has no upstream dependencies

### Unblocked By
- EPIC-002 (Data Persistence) — requires board + task components to exist
- EPIC-003 (Drag and Drop) — wraps the column and card components built here
- EPIC-004 (Developer Experience) — adds keyboard behaviour to forms built here

---

## 7. User Stories

### Story 1: Project Scaffold & Board Layout
**Story ID:** STORY-001
**Status:** BACKLOG

```
As a developer opening the app for the first time,
I want to see a three-column Kanban board immediately,
So that I can start adding tasks without any setup.
```

**Acceptance Criteria:**
- [ ] Running `npm run dev` serves the app with zero errors
- [ ] Three columns (To Do, In Progress, Done) are visible on load
- [ ] Columns display a count badge showing `0` when empty
- [ ] Layout renders correctly at viewport widths ≥ 1024px

**Estimation:** 3 points | **Priority:** CRITICAL

---

### Story 2: Task Data Model
**Story ID:** STORY-002
**Status:** BACKLOG

```
As an engineer working on this codebase,
I want a shared TypeScript interface for the Task entity,
So that all components have a consistent, type-safe data contract.
```

**Acceptance Criteria:**
- [ ] `src/types.ts` exports a `Task` interface with: `id`, `title`, `description`, `column` (union type), `order`
- [ ] `column` is typed as `'todo' | 'inProgress' | 'done'`
- [ ] `tsc --noEmit` passes with zero errors
- [ ] All components that reference task data import from `src/types.ts`

**Estimation:** 1 point | **Priority:** HIGH

---

### Story 3: Task Card Component
**Story ID:** STORY-003
**Status:** BACKLOG

```
As Alex,
I want to see my tasks displayed as cards in the correct column,
So that I can scan my board at a glance.
```

**Acceptance Criteria:**
- [ ] Task card renders title and (truncated) description
- [ ] Card displays a hover state with edit and delete affordances visible
- [ ] Card is displayed in the column matching its `column` field
- [ ] Empty columns show a placeholder message ("No tasks yet")

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 4: Create Task Form
**Story ID:** STORY-004
**Status:** BACKLOG

```
As Alex,
I want to create a new task by clicking an "+ Add Task" button,
So that I can capture work items without leaving the board.
```

**Acceptance Criteria:**
- [ ] Clicking "+ Add Task" opens a modal with Title (required) and Description (optional) fields
- [ ] Submitting with an empty Title shows a validation error and does not save
- [ ] Submitting a valid form adds the task to the To Do column and closes the modal
- [ ] Pressing Escape closes the modal without saving

**Estimation:** 3 points | **Priority:** HIGH

---

### Story 5: Edit Task
**Story ID:** STORY-005
**Status:** BACKLOG

```
As Alex,
I want to click on a task card to edit its title and description,
So that I can update task details as my work evolves.
```

**Acceptance Criteria:**
- [ ] Clicking a card opens an edit modal pre-filled with current values
- [ ] Saving updates the card in place with no page reload
- [ ] Cancelling (button or Escape) closes the modal with no changes applied
- [ ] Edited data is reflected in the column task count if the title changes

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 6: Delete Task with Confirmation
**Story ID:** STORY-006
**Status:** BACKLOG

```
As Alex,
I want to delete a task with a confirmation step,
So that I don't accidentally remove tasks I still need.
```

**Acceptance Criteria:**
- [ ] Clicking the delete icon on a card shows a confirmation dialog
- [ ] Confirming deletion removes the card from the board immediately
- [ ] Cancelling the dialog leaves the task unchanged
- [ ] Column count badge decrements after confirmed deletion

**Estimation:** 2 points | **Priority:** HIGH

---

## 8. Timeline & Milestones

| Phase | Duration | Start | End | Key Deliverables |
|-------|----------|-------|-----|-----------------|
| Scaffold & Data Model | 2 days | Day 1 | Day 2 | Vite project, `types.ts`, board layout, empty columns |
| Task Card & Create | 2 days | Day 3 | Day 4 | Card component, create modal with validation |
| Edit & Delete | 2 days | Day 5 | Day 6 | Edit modal, delete confirmation, count badges |
| Integration & QA | 1 day | Day 7 | Day 7 | End-to-end CRUD flow working, zero lint errors |

### Key Milestones
- **Day 2:** Board layout visible in browser with three empty columns
- **Day 4:** Tasks can be created and appear on board (in-memory)
- **Day 6:** Full task lifecycle (create, view, edit, delete) working
- **Day 7:** EPIC-001 handoff — ready for EPIC-002 and EPIC-003 to branch from

---

## 9. Resources & Effort

### Team Composition
- **Engineering Lead:** [NAME] — 100%

### Effort Breakdown
| Activity | Effort | Owner |
|----------|--------|-------|
| Project scaffold + types | 0.5 days | Engineering Lead |
| Board + column layout | 1 day | Engineering Lead |
| Task card component | 1 day | Engineering Lead |
| Create/Edit modals | 2 days | Engineering Lead |
| Delete + count badge | 1 day | Engineering Lead |
| QA + lint pass | 0.5 days | Engineering Lead |

**Total Estimated Effort:** 6–7 engineer-days

---

## 10. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation Strategy |
|------|------------|--------|-------------------|
| `Task` interface changes break downstream Epics | MEDIUM | HIGH | Freeze the interface after STORY-002; treat changes as breaking and version accordingly |
| Modal focus/accessibility stubs insufficient for EPIC-004 | LOW | MEDIUM | Agree on focus trap API surface with EPIC-004 before building modals |

---

## 11. Design & Technical Considerations

### Design Approach
Minimal utility-first styling. Three columns in a horizontal flex layout. Cards use a clean white/light card pattern. Modals are centred overlays with a backdrop. No design system dependency — vanilla CSS Modules or Tailwind utility classes.

### Technical Architecture
- `src/types.ts` — shared TypeScript interfaces (`Task`, `Column`)
- `src/components/Board/` — top-level board layout
- `src/components/Column/` — individual column with card list and add button
- `src/components/TaskCard/` — card display with edit/delete affordances
- `src/components/TaskModal/` — shared create/edit modal
- `src/hooks/useTasks.ts` — task state management hook (returns tasks + CRUD handlers)

### Data Model Changes
- `Task`: `{ id: string; title: string; description: string; column: 'todo' | 'inProgress' | 'done'; order: number }`

### API Changes
- N/A — no API; state managed via `useTasks` hook

---

## 12. Success Tracking

| Metric | Baseline | Target | Measurement Method | Frequency |
|--------|----------|--------|-------------------|-----------|
| FR coverage (EPIC-001 FRs) | 0% | 100% | Manual AC verification | End of Epic |
| TypeScript errors | N/A | 0 | `tsc --noEmit` | Each PR |
| ESLint errors | N/A | 0 | `npm run lint` | Each PR |
| Runtime errors in dev build | N/A | 0 | Browser console review | End of Epic |

---

## 13. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [NAME] | [ ] | [ ] |
| Engineering Lead | [NAME] | [ ] | [ ] |

---

## 14. Related Documents

- **Related PRD:** `specs/prds/prd-personal-task-board.md`
- **Dependent Epics:** EPIC-002, EPIC-003, EPIC-004
- **Story Files:** `specs/stories/story-001-*.md` through `story-006-*.md` (to be generated)

---

**Document Control**
- Version: 1.0
- Last Updated: 2026-05-08
- Next Review Date: 2026-05-15
