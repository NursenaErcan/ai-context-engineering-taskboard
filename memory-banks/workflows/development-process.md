# Development Process — Personal Task Board

This document describes how work flows from product specification to shipped code for the Personal Task Board project.

---

## 1. Project Commands

```bash
# Install dependencies (run once after clone)
npm install

# Start development server (Vite HMR on http://localhost:5173)
npm run dev

# Type-check without emitting (must pass with zero errors)
npx tsc --noEmit

# Lint (must pass with zero errors)
npm run lint

# Format with Prettier
npm run format

# Production build → outputs to dist/
npm run build

# Preview the production build locally
npm run preview

# Bundle size audit (add vite-bundle-visualizer or rollup-plugin-visualizer)
npm run build -- --mode analyze
```

All PRs must pass `tsc --noEmit` and `npm run lint` with **zero errors** before merging.

---

## 2. Epic Delivery Order

The four Epics are delivered in strict dependency order:

```
EPIC-001: Board Foundation & Task CRUD
    │
    ▼
EPIC-002: Data Persistence & Reliability
    │
    ▼
EPIC-003: Drag-and-Drop Task Movement
    │
    ▼
EPIC-004: Developer Experience & Accessibility
```

| Epic | What it delivers | Blocks |
|------|-----------------|--------|
| **EPIC-001** | Vite scaffold, `types.ts`, three-column layout, task card, create/edit/delete modals, in-memory state | EPIC-002, EPIC-003 |
| **EPIC-002** | `src/lib/storage.ts`, localStorage hydration, mutation persistence, fallback mode, corrupt-data recovery | EPIC-003 |
| **EPIC-003** | `@dnd-kit` integration, cross-column move, in-column reorder, visual feedback, persistence on drop | EPIC-004 (bundle audit) |
| **EPIC-004** | `n` key shortcut, `useFocusTrap`, Tab order, ARIA labels, WCAG contrast, production build audit | — |

**Do not start EPIC-002 work until EPIC-001's `Task` interface and `useTasks` hook are stable.** EPIC-003 requires `saveBoard` from EPIC-002. EPIC-004 applies keyboard and accessibility polish to the components built in EPIC-001.

---

## 3. Story Lifecycle

Stories are tracked in `specs/stories/`. Each story follows this flow:

```
BACKLOG → IN PROGRESS → IN REVIEW → DONE
```

Before marking a story **DONE**, all acceptance criteria checkboxes must be checked and verified manually.

### Story reference map

| Story ID | Title | Epic |
|----------|-------|------|
| STORY-001 | Project Scaffold & Board Layout | EPIC-001 |
| STORY-002 | Task Data Model (`src/types.ts`) | EPIC-001 |
| STORY-003 | Task Card Component | EPIC-001 |
| STORY-004 | Create Task Form | EPIC-001 |
| STORY-005 | Edit Task | EPIC-001 |
| STORY-006 | Delete Task with Confirmation | EPIC-001 |
| STORY-007 | Storage Abstraction Module | EPIC-002 |
| STORY-008 | Board Hydration on Load | EPIC-002 |
| STORY-009 | Persist All Mutations | EPIC-002 |
| STORY-010 | localStorage Availability Detection & Fallback | EPIC-002 |
| STORY-011 | Corrupt Data Recovery | EPIC-002 |
| STORY-012 | Storage Quota Warning | EPIC-002 |
| STORY-013 | DnD Library Integration & Spike | EPIC-003 |
| STORY-014 | Cross-Column Card Movement | EPIC-003 |
| STORY-015 | In-Column Card Reordering | EPIC-003 |
| STORY-016 | Drag Visual Feedback | EPIC-003 |
| STORY-017 | Invalid Drop Snap-Back | EPIC-003 |
| STORY-018 | DnD Persistence Integration Test | EPIC-003 |
| STORY-019 | `n` Key Task Creation Shortcut | EPIC-004 |
| STORY-020 | Modal Focus Trap | EPIC-004 |
| STORY-021 | Keyboard Navigation & Tab Order | EPIC-004 |
| STORY-022 | Visible Focus Indicators | EPIC-004 |
| STORY-023 | Accessible Labels & ARIA Attributes | EPIC-004 |
| STORY-024 | Production Build & Bundle Audit | EPIC-004 |
| STORY-025 | WCAG 2.1 AA Colour Contrast Compliance | EPIC-004 |

---

## 4. Starting a New Feature (Step-by-Step)

1. **Read the story file** in `specs/stories/` — understand the acceptance criteria before writing any code.
2. **Check the architecture overview** (`memory-banks/architecture/overview.md`) — confirm which file/hook/component you're working in.
3. **Check coding standards** (`memory-banks/conventions/coding-standards.md`) — follow TypeScript, React, and accessibility rules.
4. **Build the feature** in the correct location per the folder structure.
5. **Wire persistence** — if your change creates, edits, deletes, or moves tasks, ensure `saveBoard` is called synchronously.
6. **Run the type-check and linter** — `npx tsc --noEmit && npm run lint` must pass.
7. **Manually verify acceptance criteria** — check each `- [ ]` item in the story.
8. **Update story status** to `DONE` in the story file.

---

## 5. EPIC-001 Completion Checklist

Before starting EPIC-002, verify:

- [ ] `npm run dev` starts with zero console errors
- [ ] Three columns (To Do, In Progress, Done) visible with count badges showing `0`
- [ ] `+Add Task` button opens modal; empty title shows validation error; valid title adds task to To Do
- [ ] Clicking a task card opens edit modal pre-filled; Save updates card; Escape/Cancel leaves it unchanged
- [ ] Delete icon visible on hover; confirmation dialog appears; Confirm removes card; Cancel leaves it
- [ ] Count badge decrements on delete, increments on create
- [ ] `npx tsc --noEmit` → zero errors
- [ ] `npm run lint` → zero errors

---

## 6. EPIC-002 Completion Checklist

Before starting EPIC-003, verify:

- [ ] Create a task → refresh the page → task is still there
- [ ] Edit a task → refresh → changes are preserved
- [ ] Delete a task → refresh → task is gone
- [ ] Open app in private/incognito mode → warning banner appears → board still usable
- [ ] Manually corrupt `ptb_board_v1` in DevTools (set to `"bad json"`) → refresh → empty board loads, no crash
- [ ] `localStorage.getItem('ptb_board_v1')` in DevTools shows correct JSON after every operation
- [ ] Zero `localStorage` calls outside `src/lib/storage.ts`

---

## 7. EPIC-003 Completion Checklist

Before starting EPIC-004, verify:

- [ ] Drag a card from To Do to In Progress → card moves → refresh → card is still in In Progress
- [ ] Drag a card from In Progress to Done → same
- [ ] Drag a card within a column to reorder → refresh → order preserved
- [ ] Drop a card outside all columns → card snaps back; no state change
- [ ] Ghost card (drag overlay) follows cursor during drag and matches card dimensions
- [ ] Drop-zone highlight appears on the column being dragged over
- [ ] All CRUD operations still work correctly (no regressions from EPIC-001)
- [ ] `npx tsc --noEmit` → zero errors

---

## 8. EPIC-004 Completion Checklist (V1 Shippable)

- [ ] Press `n` on the board → create modal opens with focus on Title field
- [ ] Press `n` while typing in an input → nothing happens
- [ ] Open create modal → Tab cycles only within modal → Escape closes modal → focus returns to trigger element
- [ ] Tab through entire board without mouse → no dead ends, no illogical jumps
- [ ] All icon buttons have visible `aria-label` text
- [ ] All modals have `role="dialog"` and `aria-modal="true"`
- [ ] All interactive elements show a visible `:focus-visible` ring
- [ ] axe-core browser extension reports zero critical or serious violations on a populated board
- [ ] `npm run build` completes with zero errors
- [ ] Gzipped JS bundle ≤ 300 KB (measured via `vite-bundle-visualizer`)
- [ ] Lighthouse Performance ≥ 90 on `dist/` served locally
- [ ] Lighthouse Accessibility ≥ 90

---

## 9. Spec Authoring Workflow

When writing new spec documents, follow the hierarchy:

```
1. PRD     → specs/prds/       (use specs/templates/prd-template.md)
2. Epics   → specs/epics/      (use specs/templates/epic-template.md)
3. Stories → specs/stories/    (use specs/templates/story-template.md)
```

**Conventions to follow:**
- Replace all `[ALL_CAPS]` placeholders before saving.
- Status: `BACKLOG / IN PROGRESS / IN REVIEW / DONE / COMPLETED` (epics/stories) or `DRAFT / IN REVIEW / APPROVED` (PRDs).
- Priority: `CRITICAL / HIGH / MEDIUM / LOW`.
- IDs: sequential — `EPIC-001`, `STORY-001`, `FR 1.1`, etc.
- Acceptance criteria: checkbox lists (`- [ ] ...`).
- User stories: `As a [PERSONA] / I want to [ACTION] / So that [BENEFIT]`.
- Each document links back to its parent (story → epic → PRD).

Reusable Copilot prompt workflows are in `.github/prompts/`:
- `generate-prd.prompt.md` — generate a PRD from a product idea
- `decompose-epics.prompt.md` — break a PRD into Epics
- `decompose-stories.prompt.md` — break an Epic into User Stories

---

## 10. Key Non-Functional Targets

| Target | Threshold | How to verify |
|--------|-----------|---------------|
| Bundle size (gzipped JS) | ≤ 300 KB | `vite-bundle-visualizer` |
| Initial page load (FCP) | ≤ 1.5 s | Lighthouse |
| Interaction response time | ≤ 100 ms | Manual observation |
| Lighthouse Performance | ≥ 90 | `npx lighthouse` on `dist/` |
| Lighthouse Accessibility | ≥ 90 | `npx lighthouse` on `dist/` |
| TypeScript errors | 0 | `npx tsc --noEmit` |
| ESLint errors | 0 | `npm run lint` |
| localStorage corruption incidents | 0 | Inject bad JSON; verify recovery |
| Unhandled runtime errors | 0 | Browser console on production build |
