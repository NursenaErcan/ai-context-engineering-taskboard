# Product Requirements Document (PRD)

**Document Version:** 1.0
**Last Updated:** 2026-05-08
**Author:** Product Team
**Status:** DRAFT

---

## 1. Overview

### Product Name
Personal Task Board

### Executive Summary
Personal Task Board is a lightweight, browser-based Kanban application built for solo developers who need a fast, distraction-free way to manage tasks across multiple personal projects. It runs entirely in the browser with no backend, no accounts, and no friction — just open the tab and start working.

### Product Vision
To be the go-to personal task tool for developers who want Kanban-style clarity without the overhead of enterprise tools. The product should feel as fast and natural as a sticky-note board, while persisting reliably across browser sessions.

### Business Objective
Deliver a fully functional, zero-dependency (no backend) task management tool that can be built and shipped as a static web application. Success is measured by usability and daily-use retention for solo developers managing 2–3 concurrent projects.

### Target Market
Solo software developers and indie hackers who manage personal projects independently and find tools like Jira, Linear, or Trello over-engineered for their solo workflow.

---

## 2. Problem Statement

### Current State
Solo developers currently rely on a mix of makeshift solutions: sticky notes, plain text files, GitHub issues repurposed for personal work, or stripped-down paid tools like Trello. Each comes with friction — logins, slow UIs, unnecessary collaboration features, or no persistence.

### The Problem
There is no fast, keyboard-friendly, privacy-respecting Kanban tool that runs entirely in the browser without an account, a server, or a network connection. Developers want to open a tab and immediately see their task board — not log in, sync data, or configure a workspace.

### Impact
Without a suitable tool, developers context-switch more, lose track of task state between sessions, and waste time managing their task manager instead of building their product. This creates cognitive overhead that compounds when working across 2–3 simultaneous projects.

### Why Now?
Modern browsers support localStorage with sufficient capacity for hundreds of tasks. React 18 and Vite enable a fast, interactive single-page app that can be distributed as a static bundle with zero server costs. The tooling is mature enough to build this correctly in a short development cycle.

---

## 3. User Personas

### Persona 1: Alex — The Indie Developer
- **Role/Title:** Freelance full-stack developer, 1 person shop
- **Goals:** Track tasks for 2–3 client projects and personal side projects in one place without switching tools
- **Pain Points:** Trello requires login and feels slow; GitHub Issues is too code-centric; sticky notes don't persist across machines
- **Motivations:** Stay in flow, reduce context-switch overhead, ship faster
- **Technical Proficiency:** High — comfortable with browsers, keyboard shortcuts, developer tools
- **Age/Demographics:** 25–40, works from home or in cafés

### Persona 2: Sam — The Student/Bootcamp Developer
- **Role/Title:** Computer science student building side projects
- **Goals:** Keep coursework tasks and personal portfolio projects organised in a single lightweight view
- **Pain Points:** Can't justify paid tools on a student budget; Notion is too heavy; wants something that just works offline
- **Motivations:** Learn good habits around task management without a steep tool-adoption curve
- **Technical Proficiency:** Medium — familiar with web apps, learning to code
- **Age/Demographics:** 18–26, primarily laptop-based

### Persona 3: Jordan — The Developer Advocate / Open Source Maintainer
- **Role/Title:** Developer advocate managing a personal OSS project and a day job
- **Goals:** Separate personal project tasks from the work ticketing system; avoid mixing concerns
- **Pain Points:** Wants something ephemeral-feeling but actually persistent; no desire to self-host a full app
- **Motivations:** Privacy (no cloud sync), speed, keyboard-first UX
- **Technical Proficiency:** Very high — expects developer-grade UX (keyboard shortcuts, no unnecessary clicks)
- **Age/Demographics:** 28–45, power browser user

---

## 4. Use Cases

### Use Case 1: Create a New Task
**Actor:** Alex (Solo Developer)

**Preconditions:**
- The Personal Task Board is open in a browser tab
- At least one project column is visible

**Main Flow:**
1. Alex presses the `n` key anywhere on the board
2. A "New Task" modal or inline form opens in the To Do column
3. Alex types a task title and optional description
4. Alex presses Enter or clicks "Save"
5. The new task card appears at the top of the To Do column
6. The task is immediately persisted to localStorage

**Alternative Flows:**
- **If Alex presses Escape:** the form closes without creating a task
- **If the title field is empty on save:** form shows a validation message and does not save

**Postconditions:**
- Task card is visible in To Do
- Task data is saved in localStorage under the board's data key
- Board state survives a page refresh

---

### Use Case 2: Move a Task Across Columns
**Actor:** Alex (Solo Developer)

**Preconditions:**
- At least one task card exists on the board

**Main Flow:**
1. Alex clicks and holds a task card
2. Alex drags the card to the In Progress column
3. A drop-zone highlight indicates a valid target
4. Alex releases the card
5. The card appears in In Progress at the position it was dropped
6. The updated board state is persisted to localStorage

**Alternative Flows:**
- **If Alex drops the card outside a valid column:** the card snaps back to its original position

**Postconditions:**
- Task column is updated to `inProgress`
- localStorage reflects the new state immediately

---

### Use Case 3: Edit an Existing Task
**Actor:** Sam (Student Developer)

**Preconditions:**
- A task card exists on the board

**Main Flow:**
1. Sam clicks on a task card
2. An edit modal opens pre-populated with the task's current title and description
3. Sam updates the title and/or description
4. Sam clicks "Save"
5. The modal closes; the card reflects the updated content
6. Changes are persisted to localStorage

**Alternative Flows:**
- **If Sam clicks "Cancel" or presses Escape:** the modal closes with no changes saved

**Postconditions:**
- Task card shows updated content
- localStorage reflects the new task data

---

### Use Case 4: Delete a Task
**Actor:** Jordan (OSS Maintainer)

**Preconditions:**
- A task card exists on the board

**Main Flow:**
1. Jordan hovers over a task card — a delete icon (×) appears
2. Jordan clicks the delete icon
3. A brief confirmation prompt appears ("Delete this task?")
4. Jordan confirms
5. The task card is removed from the board
6. localStorage is updated to remove the task

**Alternative Flows:**
- **If Jordan cancels the confirmation:** the task remains unchanged

**Postconditions:**
- Task no longer appears on the board
- Task data is removed from localStorage

---

## 5. Functional Requirements

### Feature 1: Kanban Board

**FR 1.1:** The board must display exactly three columns: **To Do**, **In Progress**, and **Done**, always visible regardless of task count.
- **Priority:** HIGH
- **Acceptance Criteria:**
  - [ ] Three columns render on initial load with correct labels
  - [ ] Columns are visible even when they contain zero tasks
  - [ ] Column layout is responsive and usable on screens ≥ 1024px wide

**FR 1.2:** Each column must display a task count badge showing the number of cards currently in that column.
- **Priority:** MEDIUM
- **Acceptance Criteria:**
  - [ ] Count badge updates immediately when a task is added, moved, or deleted
  - [ ] Badge displays `0` for empty columns

---

### Feature 2: Task Cards

**FR 2.1:** Users must be able to create a new task by pressing the `n` key or clicking a "+ Add Task" button in any column.
- **Priority:** HIGH
- **Acceptance Criteria:**
  - [ ] Pressing `n` anywhere on the page opens the task creation form in the To Do column
  - [ ] The form includes a required Title field and an optional Description field
  - [ ] Pressing Enter submits the form; pressing Escape cancels it
  - [ ] An empty title prevents submission and shows an inline validation error

**FR 2.2:** Users must be able to edit a task's title and description by clicking on the task card.
- **Priority:** HIGH
- **Acceptance Criteria:**
  - [ ] Clicking a card opens an edit modal pre-filled with current values
  - [ ] Saving updates the card in place without a page reload
  - [ ] Cancelling leaves the task unchanged

**FR 2.3:** Users must be able to delete a task.
- **Priority:** HIGH
- **Acceptance Criteria:**
  - [ ] A delete affordance (icon or button) is visible on card hover
  - [ ] Clicking delete prompts for confirmation before removing the task
  - [ ] Confirmed deletion removes the card from the board and from localStorage

---

### Feature 3: Drag and Drop

**FR 3.1:** Users must be able to drag task cards between columns using mouse drag-and-drop.
- **Priority:** HIGH
- **Acceptance Criteria:**
  - [ ] Cards can be dragged from any column and dropped into any other column
  - [ ] Cards can be reordered within the same column by dragging
  - [ ] A visual drop-zone indicator highlights the valid target during drag
  - [ ] Dropping outside a valid column returns the card to its origin

**FR 3.2:** Board state after every drag-and-drop operation must be persisted to localStorage.
- **Priority:** HIGH
- **Acceptance Criteria:**
  - [ ] Task column and order are preserved after a page refresh
  - [ ] localStorage is updated synchronously on drop

---

### Feature 4: Persistence

**FR 4.1:** All board data must be stored in and loaded from browser `localStorage` using a fixed key.
- **Priority:** CRITICAL
- **Acceptance Criteria:**
  - [ ] On page load, the board hydrates from `localStorage` if data exists
  - [ ] An empty board is shown on first load (no data in `localStorage`)
  - [ ] All create, edit, delete, and move operations update `localStorage` immediately
  - [ ] No network requests are made at any point

**FR 4.2:** The application must function entirely offline with no backend dependency.
- **Priority:** CRITICAL
- **Acceptance Criteria:**
  - [ ] App loads and works correctly with no internet connection
  - [ ] No API calls or external service dependencies exist in the codebase

---

## 6. Non-Functional Requirements

### Performance
- **Response Time:** All user interactions (create, edit, delete, drag) must produce a visible response within 100ms.
- **Initial Load:** First contentful paint must occur within 1.5 seconds on a modern laptop over a local file or fast connection.
- **Bundle Size:** Production JavaScript bundle must be under 300 KB gzipped.

### Security
- **Authentication:** None — no user accounts or login required.
- **Authorization:** N/A — single-user, browser-only application.
- **Data Encryption:** Task data is stored in plaintext localStorage. Users should be advised not to store sensitive information.
- **Compliance:** No PII is collected. No GDPR obligations.

### Reliability & Availability
- **Uptime SLA:** N/A — static application with no server.
- **Data Durability:** Task data persists until the user clears browser storage. The app must not corrupt localStorage data on any code path.
- **Error Handling:** If localStorage is unavailable (e.g., private browsing with storage blocked), the app must display a clear warning and degrade gracefully (in-memory only).

### Usability
- **Accessibility:** All interactive elements must be keyboard-navigable. WCAG 2.1 AA target for colour contrast.
- **Browser Support:** Latest two versions of Chrome, Firefox, and Safari.
- **Device Support:** Desktop and laptop only (≥ 1024px). Mobile layout is out of scope for V1.
- **Keyboard Shortcuts:** `n` key to create a task. All modal actions reachable without a mouse.

### Maintainability
- **Code Standards:** TypeScript strict mode; ESLint + Prettier enforced.
- **Component Architecture:** React functional components with hooks only; no class components.
- **State Management:** Local React state + localStorage only; no external state library in V1.

---

## 7. Success Metrics

### Business Metrics
| Metric | Target | Timeline |
|--------|--------|----------|
| Application builds successfully with zero errors | 100% clean build | Before V1 release |
| All functional requirements implemented | FR coverage ≥ 95% | V1 release |
| Lighthouse performance score | ≥ 90 | V1 release |

### User Engagement Metrics
| Metric | Target | Timeline |
|--------|--------|----------|
| Task creation via keyboard shortcut (`n`) | ≥ 50% of task creations | First 30 days of use |
| Return sessions (board loaded with existing data) | Board hydrates correctly 100% of the time | Day 1 |
| Task completion rate (tasks moved to Done) | Measurable improvement vs. no-tool baseline | 60 days post-launch |

### Product Quality Metrics
| Metric | Target | Timeline |
|--------|--------|----------|
| localStorage corruption incidents | 0 | All time |
| Unhandled runtime errors in production build | 0 | V1 release |
| Bundle size (gzipped JS) | ≤ 300 KB | V1 release |

### Key Performance Indicators (KPIs)
- **KPI 1:** Zero data loss — no task data is ever silently lost due to a code defect
- **KPI 2:** Keyboard-first UX — every core action (create, edit, delete, move) is reachable without a mouse
- **KPI 3:** Instant feel — no operation produces a loading state or network delay

---

## 8. Scope

### In Scope

#### Core Features
- Three-column Kanban board (To Do / In Progress / Done)
- Task creation via keyboard shortcut (`n`) and click
- Task editing (title + description)
- Task deletion with confirmation
- Drag-and-drop between and within columns
- localStorage persistence with hydration on load
- Column task count badges
- Graceful degradation when localStorage is unavailable

#### Platform/Channels
- Web application (static, served via `vite dev` or as a built static bundle)
- Desktop browsers: Chrome, Firefox, Safari (latest 2 versions)

#### Tech Stack
- React 18 (functional components, hooks)
- TypeScript (strict mode)
- Vite (build tool and dev server)
- localStorage (sole persistence mechanism)
- A drag-and-drop library compatible with React 18 (e.g., `@dnd-kit/core`)

#### Deliverables
- Complete React/TypeScript/Vite source code
- Production build output (`dist/`) deployable as static files
- This PRD and derived Epics/Stories

### Out of Scope

#### Features Not Included (V1)
- User authentication or multi-user support
- Cloud sync or any backend API
- Multiple named boards (single board only in V1)
- Task labels, tags, or colour coding
- Due dates and date-based sorting
- Search or filter functionality
- Dark mode / theme switcher
- Mobile or touch-optimised layout
- Import/export of task data

#### Platforms Not Included
- Native iOS/Android apps
- Browser extensions
- Desktop apps (Electron, etc.)

#### Future Considerations
- Multiple project boards (V2)
- Task labels and priority flags (V2)
- Export to JSON/CSV (V2)
- Optional cloud sync with end-to-end encryption (V3)
- Collaboration features (V3+)

#### Known Limitations
- Data is stored in a single browser profile; not shared across devices or browsers
- Clearing browser data or using private/incognito mode will lose all tasks
- No undo/redo for destructive operations in V1

---

## 9. Timeline & Milestones

### Phase 1: Foundation
**Duration:** 1 week
- Project scaffolding with Vite + React 18 + TypeScript
- Board layout with three columns
- Basic task card component (read-only)

### Phase 2: Core Features
**Duration:** 1 week
- Task create, edit, delete with localStorage persistence
- Keyboard shortcut (`n`) for task creation
- Column task count badges

### Phase 3: Drag and Drop
**Duration:** 1 week
- Drag-and-drop integration (within column + cross-column)
- Persist order and column changes to localStorage
- Drop-zone visual feedback

### Phase 4: Polish & QA
**Duration:** 3–4 days
- Keyboard accessibility pass
- Error handling (localStorage unavailable)
- Production build optimisation and Lighthouse audit
- Final QA pass against all acceptance criteria

---

## 10. Resources & Budget

### Team
- **Product Manager:** [NAME]
- **Engineering Lead:** [NAME] (also sole engineer for V1)
- **Design Lead:** [NAME] (or self-directed engineer design)
- **QA Lead:** [NAME] (or engineering lead doing self-QA)

### Estimated Budget
- **Development:** Solo developer time (~3–4 weeks)
- **Design:** Minimal — utility-first CSS or a lightweight component library
- **QA/Testing:** Integrated into development sprints
- **Infrastructure:** $0 — static hosting (GitHub Pages, Netlify, or Vercel free tier)

---

## 11. Risks & Mitigation

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|-----------|
| Drag-and-drop library incompatible with React 18 strict mode | HIGH | MEDIUM | Evaluate `@dnd-kit/core` and `react-beautiful-dnd` early in Phase 1; choose based on React 18 compatibility |
| localStorage quota exceeded with large task datasets | MEDIUM | LOW | Cap task body at 2000 characters; warn users if storage nears 80% of quota |
| localStorage unavailable in certain browser contexts (e.g., Firefox with `dom.storage.enabled = false`, Safari ITP) | HIGH | LOW | Detect availability on load, fall back to in-memory state, display persistent warning banner |
| Scope creep (requests for multi-board, labels, etc.) | MEDIUM | HIGH | Maintain strict V1 scope; all additional feature requests logged to a V2 backlog |
| Bundle size grows beyond target due to drag-and-drop library | MEDIUM | MEDIUM | Audit bundle with `vite-bundle-visualizer`; consider a lighter alternative or manual DnD if needed |

---

## 12. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [NAME] | [ ] | [ ] |
| Engineering Lead | [NAME] | [ ] | [ ] |
| Design Lead | [NAME] | [ ] | [ ] |
| Stakeholder | [NAME] | [ ] | [ ] |

---

## 13. Appendix

### A. Glossary
**Kanban board:** A visual task management system using columns to represent workflow stages.
**localStorage:** A browser Web Storage API that persists key-value data with no expiration, scoped to the origin.
**Task card:** A single unit of work displayed as a UI card on the Kanban board.
**Drag-and-drop (DnD):** A mouse/pointer interaction pattern allowing direct manipulation of UI elements across containers.
**Hydration:** The process of loading saved state from localStorage into the React component tree on application start.

### B. References
- [React 18 Release Notes](https://react.dev/blog/2022/03/29/react-v18)
- [Vite Documentation](https://vitejs.dev/guide/)
- [@dnd-kit Documentation](https://docs.dndkit.com/)
- [MDN localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [WCAG 2.1 AA Guidelines](https://www.w3.org/TR/WCAG21/)

### C. Related Documents
- Epic files: `specs/epics/` (to be generated)
- Story files: `specs/stories/` (to be generated)
- Epic Template: `specs/templates/epic-template.md`
- Story Template: `specs/templates/story-template.md`

---

**Document Control**
- Version: 1.0
- Last Updated: 2026-05-08
- Next Review Date: 2026-05-22
