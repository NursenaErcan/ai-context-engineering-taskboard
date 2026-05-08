# Epic: Drag-and-Drop Task Movement

**Epic ID:** EPIC-003
**Title:** Drag-and-Drop Task Movement
**Status:** BACKLOG
**Priority:** HIGH
**Created:** 2026-05-08
**Last Updated:** 2026-05-08
**Owner:** Product Team

---

## 1. Epic Title

### Full Title
Drag-and-Drop Task Movement — Pointer-Based Cross-Column and In-Column Task Reordering

### Short Description
Implement drag-and-drop so users can move task cards between Kanban columns and reorder them within a column using mouse/pointer. All position changes are persisted immediately to localStorage.

---

## 2. Description

### Overview
This Epic adds the definitive Kanban interaction: picking up a card and dropping it into a new column or position. Built on `@dnd-kit/core` (React 18 compatible), it wraps the board layout from EPIC-001 with drag context, column drop zones, and sortable card lists. Every drop triggers a `saveBoard` call through the persistence layer from EPIC-002.

### Problem Being Solved
Without drag-and-drop, moving a task across workflow stages requires opening the edit modal and manually changing a status field — an unnatural, high-friction interaction for a visual Kanban board. Drag-and-drop is the interaction model users expect and the one that makes the board feel alive.

### How It Helps Users
Alex can pick up an "In Progress" card, drag it to "Done" when work is complete, and rearrange the remaining cards to reflect priority — all in one fluid gesture, without opening any modal.

### Business Impact
Drag-and-drop is the feature most strongly associated with Kanban tools. Without it, the board feels like a static list manager, not a Kanban. Completing this Epic elevates the product from functional to delightful.

### Related Features
- FR 3.1 — Drag cards between columns and reorder within columns
- FR 3.2 — Persist board state after every drag-and-drop operation
- FR 4.1 — All state changes (including DnD) write to localStorage

---

## 3. Primary Persona

### Persona Name
Alex — The Indie Developer

### Role/Title
Freelance full-stack developer managing tasks across 2–3 projects simultaneously

### Goals This Epic Enables
- Move tasks between workflow stages with a natural pointer gesture
- Reorder tasks within a column to reflect current priorities
- See the board update instantly after dropping — no lag, no reload

### Pain Points Addressed
- Edit-modal-based column changes are slow and break the flow state
- Static ordered lists can't reflect changing priorities without cumbersome workarounds
- Tools that require right-click menus or dropdowns for status changes feel dated

### Secondary Personas
- Jordan (OSS Maintainer) — appreciates the immediate, direct-manipulation feel of DnD
- Sam (Student Developer) — benefits from the visual clarity of physically moving tasks between states

---

## 4. Success Criteria

### User-Facing Success Criteria
- [ ] Users can drag any task card to any column and it lands where they drop it
- [ ] Users can reorder cards within a column by dragging
- [ ] A clear visual indicator (drop zone highlight, ghost card) shows where the card will land during drag
- [ ] Dropping outside a valid column returns the card to its original position with no state change
- [ ] Board state after a drag survives a page refresh (persisted)

### Technical Success Criteria
- [ ] `@dnd-kit/core` (or chosen alternative) integrated with no React 18 strict-mode warnings
- [ ] Drag operations produce no layout jank or reflow visible at 60fps
- [ ] `saveBoard` is called synchronously on `onDragEnd` with the updated task list
- [ ] TypeScript strict mode passes with zero errors after this Epic
- [ ] No `any` casts introduced for DnD event payloads

### Business Success Criteria
- [ ] All DnD acceptance criteria from FR 3.1 and FR 3.2 are met and verified
- [ ] DnD works correctly on Chrome, Firefox, and Safari (latest 2 versions)
- [ ] Zero regressions in EPIC-001 (CRUD) or EPIC-002 (persistence) functionality

### Quality Success Criteria
- [ ] DnD logic is encapsulated in a custom hook (`useDragAndDrop`) and not scattered in components
- [ ] Column and card components require no direct knowledge of DnD internals — they receive props only

---

## 5. Scope & Complexity

### Scope Definition

#### Included in This Epic
- `@dnd-kit/core` and `@dnd-kit/sortable` integration
- `DragOverlay` for ghost card during drag
- Drop zone visual highlight on valid targets
- Cross-column card movement (any column → any column)
- In-column card reordering by drag position
- `order` field update on all affected tasks after each drop
- Integration with `saveBoard` on every `onDragEnd`
- Snap-back animation for invalid drops

#### Explicitly Excluded (Out of Scope)
- Touch/mobile drag support — V1 targets desktop only
- Multi-select drag (dragging multiple cards at once) — V2
- Drag-to-create (dragging from a palette) — not in product vision
- Keyboard-based card moving (e.g., arrow keys to shift cards) — covered in EPIC-004 if feasible

### Complexity Assessment

**Overall Complexity:** HIGH

**Reasoning:**
- DnD libraries have non-trivial integration surface with React rendering
- Cross-container sorting (between columns) requires careful `onDragOver` / `onDragEnd` logic to compute new column and order index simultaneously
- Visual feedback (overlay, highlights) must not cause layout shift in the static columns
- `@dnd-kit` strict-mode compatibility with React 18 needs early verification

**Effort Estimate:** 1 week

**Team Size Required:** 1 engineer

### Key Challenges
- **Cross-column sort index calculation:** When a card is dropped into a new column at a specific position, both the `column` field and `order` index of the dragged card (and all displaced cards) must be updated atomically — Mitigation: derive the full new task list in `onDragEnd` before calling `setState` and `saveBoard` once
- **DnD overlay and column layout:** `DragOverlay` renders outside the column DOM tree; it must match the card's visual dimensions exactly — Mitigation: extract card dimensions as CSS variables; `DragOverlay` child re-uses `TaskCard` component
- **React 18 strict-mode double-invoke:** `@dnd-kit` is compatible with strict mode; confirm early with a minimal prototype — Mitigation: build a DnD spike in day 1

---

## 6. Dependencies

### External Dependencies
| Dependency | Type | Team/Owner | Status | Impact if Delayed |
|------------|------|------------|--------|-------------------|
| `@dnd-kit/core` + `@dnd-kit/sortable` | npm library | dndkit OSS | READY | Core DnD implementation; evaluate in day 1 spike |

### Internal Dependencies
| Feature | Epic | Status | Impact |
|---------|------|--------|--------|
| Board layout, Column, TaskCard components | EPIC-001 | MUST BE DONE | DnD wraps these components — cannot integrate without them |
| `saveBoard` persistence layer | EPIC-002 | MUST BE DONE | Every `onDragEnd` must call `saveBoard`; cannot be deferred |
| `Task` interface with `column` and `order` fields | EPIC-001 | MUST BE DONE | DnD mutates both fields; interface must include them |

### Blocked By
- EPIC-001 (Board Foundation) — components must exist
- EPIC-002 (Persistence) — `saveBoard` must be available

### Unblocked By
- EPIC-004 (Developer Experience) — can proceed independently after EPIC-001; not blocked by EPIC-003

---

## 7. User Stories

### Story 1: DnD Library Integration & Spike
**Story ID:** STORY-013
**Status:** BACKLOG

```
As an engineer,
I want to validate @dnd-kit/core integration with React 18 strict mode early,
So that library incompatibility is discovered before DnD logic is built.
```

**Acceptance Criteria:**
- [ ] `@dnd-kit/core` and `@dnd-kit/sortable` installed and importable with no TypeScript errors
- [ ] A single draggable card can be moved between two columns in a minimal prototype
- [ ] No React 18 strict-mode warnings related to DnD appear in the browser console
- [ ] Spike findings documented as a comment in `src/hooks/useDragAndDrop.ts`

**Estimation:** 2 points | **Priority:** CRITICAL

---

### Story 2: Cross-Column Card Movement
**Story ID:** STORY-014
**Status:** BACKLOG

```
As Alex,
I want to drag a task card from one column and drop it into another,
So that I can move tasks through workflow stages with a natural pointer gesture.
```

**Acceptance Criteria:**
- [ ] A card dragged from To Do and dropped on In Progress moves to In Progress
- [ ] The card's `column` field is updated and `saveBoard` is called on drop
- [ ] The originating column loses the card; the target column gains it
- [ ] A page refresh after the move shows the card in its new column

**Estimation:** 5 points | **Priority:** HIGH

---

### Story 3: In-Column Card Reordering
**Story ID:** STORY-015
**Status:** BACKLOG

```
As Alex,
I want to drag cards within the same column to reorder them,
So that I can prioritise tasks visually by position.
```

**Acceptance Criteria:**
- [ ] Dragging a card within a column and dropping it above/below another card reorders them
- [ ] The `order` field of all affected cards is updated atomically
- [ ] `saveBoard` is called once per drop (not once per displaced card)
- [ ] Reordered sequence is preserved after page refresh

**Estimation:** 3 points | **Priority:** HIGH

---

### Story 4: Drag Visual Feedback
**Story ID:** STORY-016
**Status:** BACKLOG

```
As Alex,
I want to see a ghost card and highlighted drop zone while dragging,
So that I know exactly where the card will land before I release it.
```

**Acceptance Criteria:**
- [ ] A semi-transparent ghost card (`DragOverlay`) follows the pointer during drag
- [ ] The column currently under the drag pointer displays a highlighted drop-zone border
- [ ] A placeholder gap appears in the target position within a column during drag
- [ ] Ghost card matches the original card's width and approximate height

**Estimation:** 3 points | **Priority:** MEDIUM

---

### Story 5: Invalid Drop Snap-Back
**Story ID:** STORY-017
**Status:** BACKLOG

```
As Alex,
I want a card that I drop outside a column to snap back to where it came from,
So that I never accidentally move a card to an invalid location.
```

**Acceptance Criteria:**
- [ ] Releasing a drag outside any column returns the card to its original column and position
- [ ] No state change or `saveBoard` call occurs on an invalid drop
- [ ] A brief snap-back animation plays (CSS transition, ≤ 200ms)

**Estimation:** 2 points | **Priority:** MEDIUM

---

### Story 6: DnD Persistence Integration Test
**Story ID:** STORY-018
**Status:** BACKLOG

```
As Alex,
I want every card movement to be persisted to localStorage automatically,
So that my board layout is always saved without any manual action.
```

**Acceptance Criteria:**
- [ ] After any cross-column move, refreshing the page shows the card in its new column
- [ ] After any in-column reorder, refreshing the page shows the cards in their new order
- [ ] `localStorage.getItem('ptb_board_v1')` reflects the correct state immediately after drop
- [ ] No extra `saveBoard` calls occur during drag (only on `onDragEnd`)

**Estimation:** 2 points | **Priority:** CRITICAL

---

## 8. Timeline & Milestones

| Phase | Duration | Start | End | Key Deliverables |
|-------|----------|-------|-----|-----------------|
| DnD spike | 1 day | Day 1 | Day 1 | Library confirmed compatible; spike prototype |
| Cross-column movement | 2 days | Day 2 | Day 3 | Cards move between columns; persistence wired |
| In-column reordering | 1.5 days | Day 4 | Day 5 | Sort order within columns; order field updated |
| Visual feedback + snap-back | 1.5 days | Day 6 | Day 7 | Ghost card, drop zone highlight, snap-back animation |

### Key Milestones
- **Day 1:** DnD library confirmed compatible with React 18 strict mode
- **Day 3:** Cards can be moved between any two columns and survive refresh
- **Day 5:** Full DnD interaction complete (cross-column + in-column)
- **Day 7:** EPIC-003 handoff — all visual feedback and edge cases handled

---

## 9. Resources & Effort

### Team Composition
- **Engineering Lead:** [NAME] — 100%

### Effort Breakdown
| Activity | Effort | Owner |
|----------|--------|-------|
| Library spike and integration | 1 day | Engineering Lead |
| `useDragAndDrop` hook + cross-column logic | 2 days | Engineering Lead |
| In-column sort + order index computation | 1.5 days | Engineering Lead |
| `DragOverlay` + drop zone highlight | 1 day | Engineering Lead |
| Snap-back + persistence integration test | 0.5 days | Engineering Lead |

**Total Estimated Effort:** 6–7 engineer-days

---

## 10. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation Strategy |
|------|------------|--------|-------------------|
| `@dnd-kit` strict-mode incompatibility | LOW | HIGH | Spike on day 1; fall back to `react-beautiful-dnd` v4 or manual pointer-events if needed |
| Order index drift (out-of-sequence `order` values accumulate) | MEDIUM | MEDIUM | Recompute all `order` values as contiguous integers on every drop rather than inserting mid-sequence |
| DnD jank at 60fps with many cards | LOW | MEDIUM | Test with 50 cards; if jank observed, use `will-change: transform` and `translate3d` on dragging card |
| Cross-column drop registers wrong target column | MEDIUM | HIGH | Use column ID as the droppable id; derive new column from `over.id` in `onDragEnd`, not from position |

---

## 11. Design & Technical Considerations

### Technical Architecture
```
src/
  hooks/
    useDragAndDrop.ts     ← DnD state, onDragStart, onDragOver, onDragEnd handlers
  components/
    Board/
      Board.tsx           ← wraps DndContext from @dnd-kit/core
    Column/
      Column.tsx          ← SortableContext per column
    TaskCard/
      TaskCard.tsx        ← useSortable hook per card
    DragOverlay/
      CardOverlay.tsx     ← ghost card rendered during drag
```

### Key `onDragEnd` Logic (pseudocode)
```
onDragEnd({ active, over }):
  if no over → no-op (snap-back)
  sourceColumn = task[active.id].column
  targetColumn = over.id is a column? over.id : task[over.id].column
  newIndex = compute insertion index from over position
  updatedTasks = recompute all tasks with new column + order
  setState(updatedTasks)
  saveBoard(updatedTasks)
```

---

## 12. Success Tracking

| Metric | Baseline | Target | Measurement Method | Frequency |
|--------|----------|--------|-------------------|-----------|
| DnD cross-column success rate | 0% | 100% | Manual QA matrix (all 6 column-pair combinations) | End of Epic |
| Frame rate during drag | N/A | ≥ 60fps | Chrome DevTools Performance tab | End of Epic |
| State after drop = state after refresh | N/A | 100% | Manual: drag → refresh → verify | End of Epic |

---

## 13. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [NAME] | [ ] | [ ] |
| Engineering Lead | [NAME] | [ ] | [ ] |

---

## 14. Related Documents

- **Related PRD:** `specs/prds/prd-personal-task-board.md`
- **Depends On:** `specs/epics/epic-001-board-foundation-and-task-crud.md`, `specs/epics/epic-002-data-persistence-and-reliability.md`
- **Story Files:** `specs/stories/story-013-*.md` through `story-018-*.md` (to be generated)

---

**Document Control**
- Version: 1.0
- Last Updated: 2026-05-08
- Next Review Date: 2026-05-15
