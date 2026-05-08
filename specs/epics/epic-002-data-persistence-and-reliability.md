# Epic: Data Persistence & Reliability

**Epic ID:** EPIC-002
**Title:** Data Persistence & Reliability
**Status:** BACKLOG
**Priority:** CRITICAL
**Created:** 2026-05-08
**Last Updated:** 2026-05-08
**Owner:** Product Team

---

## 1. Epic Title

### Full Title
Data Persistence & Reliability — localStorage Integration with Hydration and Graceful Degradation

### Short Description
Wire all board state to browser `localStorage` so tasks survive page refreshes and browser restarts. Adds error handling for storage unavailability and data corruption recovery.

---

## 2. Description

### Overview
This Epic transforms the in-memory board from EPIC-001 into a reliable, session-persistent tool. Every create, edit, delete, and move operation is immediately written to `localStorage` under a fixed key. On load, the board hydrates from stored data. When storage is unavailable (private browsing, browser restrictions), the app detects this and falls back to in-memory mode with a visible user warning.

### Problem Being Solved
Without persistence, every page refresh wipes the board. Developers lose their task context between work sessions, defeating the core purpose of the tool. Persistence is what transforms a demo into a daily-use product.

### How It Helps Users
Sam can close her laptop at the end of a study session, open the tab the next morning, and see exactly where she left off — with no login, no sync, no setup.

### Business Impact
This Epic is the single feature most directly tied to daily retention. A board that loses data on refresh will not be used after the first session. Completing this Epic makes the product viable for real daily use.

### Related Features
- FR 4.1 — localStorage read/write with fixed key
- FR 4.2 — Fully offline, no network requests
- NFR — Graceful degradation when `localStorage` is unavailable
- NFR — No data corruption on any code path

---

## 3. Primary Persona

### Persona Name
Sam — The Student/Bootcamp Developer

### Role/Title
Computer science student managing coursework tasks and side projects

### Goals This Epic Enables
- Return to the board the next day and see all tasks intact
- Trust the tool to remember state without manual export/import
- Use the app offline (on campus, in cafés with spotty Wi-Fi)

### Pain Points Addressed
- Apps that reset on refresh feel unreliable and are quickly abandoned
- Cloud-sync tools add login friction students don't want for personal tasks
- Offline-first tools remove the dependency on network availability

### Secondary Personas
- Alex (Indie Developer) — needs tasks to survive browser restarts between work sessions
- Jordan (OSS Maintainer) — values privacy; localStorage means data never leaves the device

---

## 4. Success Criteria

### User-Facing Success Criteria
- [ ] Tasks created in one session are visible after a full page reload
- [ ] Board state (task order, columns) is restored exactly as left after browser restart
- [ ] Users see a clear, actionable warning when localStorage is unavailable (not a silent failure)
- [ ] App remains fully usable in localStorage-unavailable environments (in-memory fallback)

### Technical Success Criteria
- [ ] All board mutations (create, edit, delete, move) write to localStorage synchronously before returning
- [ ] Board hydrates from localStorage within the first render cycle (no flash of empty board)
- [ ] Storage availability is detected before first render; fallback mode activated if unavailable
- [ ] JSON serialisation/deserialisation handles all valid `Task` shapes without data loss
- [ ] No `localStorage` calls exist outside the designated persistence layer (`src/lib/storage.ts`)

### Business Success Criteria
- [ ] Zero data loss incidents attributable to application code
- [ ] localStorage hydration is reliable across Chrome, Firefox, and Safari (latest 2 versions)
- [ ] Board loads with correct data within 100ms of page open

### Quality Success Criteria
- [ ] Storage module has isolated unit tests covering: write, read, empty state, corrupt JSON, unavailable storage
- [ ] TypeScript strict mode passes with zero errors after this Epic

---

## 5. Scope & Complexity

### Scope Definition

#### Included in This Epic
- `src/lib/storage.ts` — encapsulated localStorage read/write/clear module
- Availability detection (try/catch on `localStorage.setItem` test write)
- Board state serialisation to JSON on every mutation
- Board hydration from JSON on app initialisation
- Warning banner component for localStorage-unavailable environments
- In-memory fallback mode (app works but warns user data won't persist)
- Storage quota monitoring (warn when approaching 80% of 5MB quota)

#### Explicitly Excluded (Out of Scope)
- Export to JSON/CSV — V2 feature
- Cloud sync or cross-device persistence — V2+
- IndexedDB or alternative storage — not needed at task data volume
- Data encryption — out of scope for V1 (user advised in PRD)
- Undo/redo for destructive operations — V2 feature

### Complexity Assessment

**Overall Complexity:** MEDIUM

**Reasoning:**
- localStorage API is simple, but correct integration requires careful placement (all mutations must go through the persistence layer, not scattered across components)
- Hydration timing (before or after first render) requires deliberate React initialisation strategy
- Graceful degradation path requires browser environment feature detection

**Effort Estimate:** 4–5 days

**Team Size Required:** 1 engineer

### Key Challenges
- **Hydration flash:** If storage is read asynchronously or after first paint, users see an empty board before tasks load — Mitigation: initialise `useTasks` hook state directly from `storage.load()` so the first render is already hydrated
- **Stale closure risk:** React state updates are asynchronous; if `localStorage.setItem` is called inside an effect, it may write stale state — Mitigation: write to storage in the same synchronous handler that updates state, passing the new value explicitly
- **Corrupt JSON recovery:** Malformed data in localStorage (e.g., from a past bug) must not crash the app — Mitigation: wrap `JSON.parse` in try/catch; on parse failure, reset to empty board and log a console warning

---

## 6. Dependencies

### External Dependencies
| Dependency | Type | Team/Owner | Status | Impact if Delayed |
|------------|------|------------|--------|-------------------|
| Browser `localStorage` API | Browser built-in | N/A | READY | Core dependency; unavailability handled by fallback |

### Internal Dependencies
| Feature | Epic | Status | Impact |
|---------|------|--------|--------|
| `Task` TypeScript interface | EPIC-001 | MUST BE DONE | Storage serialises/deserialises `Task[]` — interface must be stable |
| `useTasks` hook | EPIC-001 | MUST BE DONE | Persistence layer hooks into this; EPIC-002 extends it |
| Board + column components | EPIC-001 | MUST BE DONE | Warning banner renders within the existing board layout |

### Blocked By
- EPIC-001 (Board Foundation) — persistence layer wraps the task state from EPIC-001

### Unblocked By
- EPIC-003 (Drag and Drop) — drag-and-drop mutations must write through the persistence layer; completing EPIC-002 first ensures DnD changes are also persisted correctly

---

## 7. User Stories

### Story 1: Storage Abstraction Module
**Story ID:** STORY-007
**Status:** BACKLOG

```
As an engineer,
I want a dedicated storage module that abstracts all localStorage access,
So that persistence logic is never scattered across components.
```

**Acceptance Criteria:**
- [ ] `src/lib/storage.ts` exports `loadBoard(): Task[]`, `saveBoard(tasks: Task[]): void`, `clearBoard(): void`
- [ ] `saveBoard` serialises tasks to JSON and writes to the key `ptb_board_v1`
- [ ] `loadBoard` deserialises JSON; returns `[]` if key is absent or JSON is invalid
- [ ] All functions are pure with respect to the storage API (no side effects beyond storage r/w)

**Estimation:** 2 points | **Priority:** CRITICAL

---

### Story 2: Board Hydration on Load
**Story ID:** STORY-008
**Status:** BACKLOG

```
As Sam,
I want my tasks to appear immediately when I open the app,
So that I can pick up exactly where I left off without any extra steps.
```

**Acceptance Criteria:**
- [ ] `useTasks` initialises state via `loadBoard()` so the first render is already hydrated
- [ ] No flash of an empty board is visible before tasks appear
- [ ] Board renders correctly with 0, 1, and 50+ tasks loaded from storage
- [ ] Tasks appear in the correct columns and order as saved

**Estimation:** 2 points | **Priority:** CRITICAL

---

### Story 3: Persist All Mutations
**Story ID:** STORY-009
**Status:** BACKLOG

```
As Alex,
I want every change I make to the board to be saved automatically,
So that I never have to manually save and can trust the board after a refresh.
```

**Acceptance Criteria:**
- [ ] Creating a task calls `saveBoard` with the updated task list synchronously
- [ ] Editing a task calls `saveBoard` immediately after state update
- [ ] Deleting a task calls `saveBoard` immediately after removal
- [ ] Moving a task (column or order change) calls `saveBoard` immediately
- [ ] A page refresh after each operation shows the exact state prior to refresh

**Estimation:** 3 points | **Priority:** CRITICAL

---

### Story 4: localStorage Availability Detection & Fallback
**Story ID:** STORY-010
**Status:** BACKLOG

```
As a developer using private browsing mode,
I want the app to detect that storage is unavailable and warn me clearly,
So that I know my data won't persist rather than experiencing a silent crash.
```

**Acceptance Criteria:**
- [ ] On app init, a test write (`localStorage.setItem('ptb_test', '1')`) is attempted in a try/catch
- [ ] If storage throws, the app activates in-memory-only mode
- [ ] A non-dismissible warning banner reads: "Storage unavailable — tasks won't be saved between sessions"
- [ ] The board remains fully functional in fallback mode (create, edit, delete, drag all work)
- [ ] No uncaught exceptions reach the browser console in either mode

**Estimation:** 3 points | **Priority:** HIGH

---

### Story 5: Corrupt Data Recovery
**Story ID:** STORY-011
**Status:** BACKLOG

```
As any user whose localStorage was corrupted by a past app bug,
I want the app to recover gracefully rather than crashing,
So that I can start fresh without having to manually clear browser storage.
```

**Acceptance Criteria:**
- [ ] If `JSON.parse` throws on the stored board data, `loadBoard` returns `[]` (empty board)
- [ ] A console warning is logged: `[PTB] Corrupt board data found in storage; resetting to empty board`
- [ ] The corrupted key is overwritten with a valid empty array on recovery
- [ ] No error boundary or crash screen is shown to the user — the app opens normally

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 6: Storage Quota Warning
**Story ID:** STORY-012
**Status:** BACKLOG

```
As Alex with hundreds of tasks,
I want to be warned before localStorage runs out of space,
So that I don't lose data due to a silent write failure.
```

**Acceptance Criteria:**
- [ ] After each `saveBoard` call, estimate used storage size via `JSON.stringify` length heuristic
- [ ] If estimated usage exceeds 80% of 5MB (4MB), display a dismissible toast warning
- [ ] Warning message: "You're using 80%+ of browser storage. Consider deleting completed tasks."
- [ ] If `localStorage.setItem` throws a `QuotaExceededError`, show an error toast and do not silently drop the write

**Estimation:** 2 points | **Priority:** MEDIUM

---

## 8. Timeline & Milestones

| Phase | Duration | Start | End | Key Deliverables |
|-------|----------|-------|-----|-----------------|
| Storage module | 1 day | Day 1 | Day 1 | `storage.ts` with load/save/clear, unit tests |
| Hydration integration | 1 day | Day 2 | Day 2 | `useTasks` initialises from storage; no empty-board flash |
| Persist all mutations | 1 day | Day 3 | Day 3 | Create/edit/delete all write through storage |
| Fallback & recovery | 1.5 days | Day 4 | Day 5 | Availability detection, corrupt data recovery, quota warning |

### Key Milestones
- **Day 1:** `storage.ts` is tested and ready to integrate
- **Day 3:** Full persistence loop working — create a task, refresh, task is there
- **Day 5:** EPIC-002 handoff — graceful degradation and corrupt-data recovery complete

---

## 9. Resources & Effort

### Team Composition
- **Engineering Lead:** [NAME] — 100%

### Effort Breakdown
| Activity | Effort | Owner |
|----------|--------|-------|
| `storage.ts` module + unit tests | 1 day | Engineering Lead |
| `useTasks` hydration integration | 0.5 days | Engineering Lead |
| Mutation persistence wiring | 1 day | Engineering Lead |
| Availability detection + fallback UI | 1 day | Engineering Lead |
| Corrupt data recovery + quota warning | 1 day | Engineering Lead |

**Total Estimated Effort:** 4–5 engineer-days

---

## 10. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation Strategy |
|------|------------|--------|-------------------|
| State/storage sync drift (React writes stale value) | MEDIUM | HIGH | Pass new state value directly to `saveBoard`; never read from state inside the write path |
| Safari ITP clears localStorage unexpectedly | LOW | HIGH | Document limitation; V2 will offer export; no mitigation in V1 |
| Quota exceeded with normal use | LOW | MEDIUM | 5MB cap with ~500 bytes per task supports ~10,000 tasks; quota warning at 80% |

---

## 11. Design & Technical Considerations

### Technical Architecture
```
src/
  lib/
    storage.ts       ← sole interface to localStorage
  hooks/
    useTasks.ts      ← extended: initialises from storage, writes on every mutation
  components/
    StorageWarning/  ← banner for unavailable/quota states
```

### Data Model
Stored as JSON array under key `ptb_board_v1`:
```json
[
  { "id": "uuid", "title": "Fix login bug", "description": "", "column": "inProgress", "order": 0 }
]
```
Version suffix `_v1` allows future migrations without corrupting existing data.

---

## 12. Success Tracking

| Metric | Baseline | Target | Measurement Method | Frequency |
|--------|----------|--------|-------------------|-----------|
| localStorage write coverage | 0% | 100% of mutations | Code review | Per PR |
| Data loss incidents | N/A | 0 | Manual QA: create → refresh → verify | End of Epic |
| Corrupt data crash rate | N/A | 0 | Inject invalid JSON to localStorage; verify recovery | End of Epic |

---

## 13. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [NAME] | [ ] | [ ] |
| Engineering Lead | [NAME] | [ ] | [ ] |

---

## 14. Related Documents

- **Related PRD:** `specs/prds/prd-personal-task-board.md`
- **Depends On:** EPIC-001 (`specs/epics/epic-001-board-foundation-and-task-crud.md`)
- **Enables:** EPIC-003 (DnD mutations must go through the persistence layer)
- **Story Files:** `specs/stories/story-007-*.md` through `story-012-*.md` (to be generated)

---

**Document Control**
- Version: 1.0
- Last Updated: 2026-05-08
- Next Review Date: 2026-05-15
