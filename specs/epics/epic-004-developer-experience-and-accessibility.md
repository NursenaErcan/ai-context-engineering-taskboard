# Epic: Developer Experience & Accessibility

**Epic ID:** EPIC-004
**Title:** Developer Experience & Accessibility
**Status:** BACKLOG
**Priority:** HIGH
**Created:** 2026-05-08
**Last Updated:** 2026-05-08
**Owner:** Product Team

---

## 1. Epic Title

### Full Title
Developer Experience & Accessibility — Keyboard-First UX, WCAG 2.1 AA Compliance, and Production Readiness

### Short Description
Deliver the features that make the Personal Task Board feel like a tool built *by* developers *for* developers: `n` key shortcut, full keyboard navigation, accessible modals, and a production-optimised build.

---

## 2. Description

### Overview
This Epic adds the keyboard-first interaction layer and accessibility foundations that differentiate the Personal Task Board from generic task tools. It implements the `n` key shortcut for instant task creation, keyboard navigability for all modals and interactive elements, WCAG 2.1 AA colour contrast and focus management, and a production Vite build verified against the ≤ 300 KB bundle target.

### Problem Being Solved
A board that requires a mouse for every operation is not a developer tool — it's a website. Developers expect to stay on the keyboard, expect predictable focus behaviour, and expect a tool that doesn't fight their workflow. Without this Epic, the board is functional but not fluent.

### How It Helps Users
Jordan opens the board, presses `n`, types a task, hits Enter, and is back in her editor — never touching the mouse. The entire task creation workflow takes under 3 seconds.

### Business Impact
Keyboard shortcuts and accessibility are the features Jordan and Alex will notice immediately in day-to-day use. They are also the features most likely to prompt word-of-mouth recommendations among developer audiences who prioritise keyboard-driven tools. WCAG compliance future-proofs the product for users with accessibility needs.

### Related Features
- FR 2.1 — Keyboard shortcut `n` to create a task
- NFR Usability — All interactive elements keyboard-navigable
- NFR Usability — WCAG 2.1 AA colour contrast
- NFR Maintainability — ESLint + Prettier enforced, TypeScript strict mode
- NFR Performance — ≤ 300 KB gzipped bundle, Lighthouse ≥ 90

---

## 3. Primary Persona

### Persona Name
Jordan — The Developer Advocate / Open Source Maintainer

### Role/Title
Developer advocate managing a personal OSS project alongside a full-time job

### Goals This Epic Enables
- Create tasks with a single keypress without leaving the keyboard
- Navigate the entire board without touching a mouse
- Trust that the tool won't introduce accessibility regressions over time

### Pain Points Addressed
- Tools that require mouse clicks for every action break keyboard flow
- Modal dialogs that don't trap focus correctly create confusing Tab behaviour
- Apps that fail Lighthouse audits signal poor engineering quality

### Secondary Personas
- Alex (Indie Developer) — benefits from `n` shortcut in high-velocity work sessions
- Sam (Student Developer) — benefits from accessible, clearly labelled UI elements when learning the tool

---

## 4. Success Criteria

### User-Facing Success Criteria
- [ ] Pressing `n` anywhere on the board (outside a text input) opens the task creation form
- [ ] All modals (create, edit, delete confirmation) can be fully operated using only the keyboard
- [ ] Tab order across the board follows a logical left-to-right, top-to-bottom sequence
- [ ] Focus is always visible — no interactive element loses its focus ring

### Technical Success Criteria
- [ ] Production Vite build completes with zero TypeScript or ESLint errors
- [ ] Gzipped JavaScript bundle is ≤ 300 KB (verified with `vite-bundle-visualizer`)
- [ ] Lighthouse Performance score ≥ 90 on production build served locally
- [ ] axe-core accessibility audit reports zero critical or serious violations
- [ ] All interactive elements have accessible names (via `aria-label`, `aria-labelledby`, or visible label)

### Business Success Criteria
- [ ] `n` key shortcut works in Chrome, Firefox, and Safari (latest 2 versions)
- [ ] Zero keyboard navigation dead ends (no element that Tab enters but cannot exit)
- [ ] Lighthouse Accessibility score ≥ 90

### Quality Success Criteria
- [ ] `npm run lint` reports zero errors
- [ ] `tsc --noEmit` reports zero errors
- [ ] All modals have focus trap verified manually (Tab cycles within modal only)

---

## 5. Scope & Complexity

### Scope Definition

#### Included in This Epic
- `n` key global keyboard event listener with input-field guard (does not fire inside `<input>` or `<textarea>`)
- Focus trap implementation for create and edit modals (Tab cycles within modal)
- Escape key closes modals (stubbed in EPIC-001, completed here)
- Logical Tab order across entire board
- Visible focus ring on all interactive elements (`:focus-visible` CSS)
- `aria-label` / `aria-labelledby` on all icon buttons (delete, close)
- `role="dialog"` and `aria-modal="true"` on modal overlays
- `aria-live` region for toast/banner notifications (storage warning, quota warning)
- WCAG 2.1 AA colour contrast verification and fixes
- Production Vite build configuration and bundle size audit
- Lighthouse audit and performance fixes

#### Explicitly Excluded (Out of Scope)
- Keyboard-based card movement between columns (requires complex ARIA grid pattern) — V2
- Screen reader–optimised DnD alternative interaction — V2
- High-contrast mode / forced-colours support — V2
- Additional keyboard shortcuts beyond `n` — V2
- Internationalisation (i18n) — out of V1 scope

### Complexity Assessment

**Overall Complexity:** MEDIUM

**Reasoning:**
- Focus trap implementation is non-trivial but well-documented
- Global key event listener must guard against firing inside text inputs
- WCAG audit may surface unexpected contrast failures requiring design iteration
- Bundle audit may require DnD library swap if `@dnd-kit` exceeds size budget

**Effort Estimate:** 3–4 days

**Team Size Required:** 1 engineer

### Key Challenges
- **`n` key guard:** The listener must not trigger when the user is typing in any `<input>`, `<textarea>`, or `[contenteditable]` — Mitigation: check `event.target` tag name and `isContentEditable` before opening modal
- **Focus trap without a library:** Using a small custom hook is preferable to adding a full library just for focus trapping — Mitigation: implement `useFocusTrap` hook using `querySelectorAll` with focusable selector and circular Tab handling
- **Bundle overage:** If `@dnd-kit` pushes the bundle over 300 KB, this Epic is where it's caught — Mitigation: run `vite-bundle-visualizer` early; tree-shake unused DnD utilities

---

## 6. Dependencies

### External Dependencies
| Dependency | Type | Team/Owner | Status | Impact if Delayed |
|------------|------|------------|--------|-------------------|
| `vite-bundle-visualizer` (dev) | npm dev dependency | OSS | READY | Optional; can use `rollup-plugin-visualizer` alternatively |

### Internal Dependencies
| Feature | Epic | Status | Impact |
|---------|------|--------|--------|
| Task creation modal | EPIC-001 | MUST BE DONE | `n` key listener opens this modal |
| Edit/delete modals | EPIC-001 | MUST BE DONE | Focus trap applied to these modals |
| Storage warning banner | EPIC-002 | MUST BE DONE | Must use `aria-live` region added in this Epic |
| Full board with DnD | EPIC-003 | SHOULD BE DONE | Bundle audit most meaningful when DnD is included |

### Blocked By
- EPIC-001 — modals must exist before focus trap and keyboard shortcut can be applied

### Unblocked By
- Nothing — this is the final Epic; no downstream work depends on it

---

## 7. User Stories

### Story 1: `n` Key Task Creation Shortcut
**Story ID:** STORY-019
**Status:** BACKLOG

```
As Jordan,
I want to press "n" anywhere on the board to open the new task form,
So that I can capture tasks without moving my hands from the keyboard.
```

**Acceptance Criteria:**
- [ ] Pressing `n` (lowercase or uppercase) while focus is on the board opens the create task modal
- [ ] The modal's Title input receives focus immediately on open
- [ ] The shortcut does not fire when the user is typing in any `<input>`, `<textarea>`, or `[contenteditable]` element
- [ ] Shortcut works in Chrome, Firefox, and Safari (latest 2 versions)

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 2: Modal Focus Trap
**Story ID:** STORY-020
**Status:** BACKLOG

```
As Jordan,
I want Tab to cycle only within an open modal,
So that I don't accidentally move focus to elements behind the modal while it's open.
```

**Acceptance Criteria:**
- [ ] While any modal (create, edit, delete confirmation) is open, Tab and Shift+Tab cycle only within the modal's focusable elements
- [ ] Focus wraps: Tab from the last focusable element moves to the first; Shift+Tab from the first moves to the last
- [ ] On modal close (Save, Cancel, or Escape), focus returns to the element that triggered the modal
- [ ] A `useFocusTrap` custom hook is implemented and reused across all modals

**Estimation:** 3 points | **Priority:** HIGH

---

### Story 3: Keyboard Navigation & Tab Order
**Story ID:** STORY-021
**Status:** BACKLOG

```
As Jordan,
I want to navigate the entire board with Tab without encountering dead ends or illogical jumps,
So that I can operate the board fully without a mouse.
```

**Acceptance Criteria:**
- [ ] Tab order follows: column headers → task cards (left-to-right) → Add Task buttons → column count badges (or skip if non-interactive)
- [ ] All task card action buttons (edit, delete) are reachable via Tab when the card has focus
- [ ] No interactive element is reachable by mouse but not by Tab
- [ ] Shift+Tab reverses the order correctly throughout the board

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 4: Visible Focus Indicators
**Story ID:** STORY-022
**Status:** BACKLOG

```
As any keyboard user,
I want a clearly visible focus ring on every interactive element I navigate to,
So that I always know which element is currently active.
```

**Acceptance Criteria:**
- [ ] All buttons, inputs, and card elements display a `:focus-visible` ring (minimum 2px outline, high-contrast colour)
- [ ] Focus ring is visible against all background colours used in the app (contrast ratio ≥ 3:1 per WCAG 2.1 SC 1.4.11)
- [ ] No CSS resets that globally remove `outline: none` without a `:focus-visible` replacement

**Estimation:** 1 point | **Priority:** HIGH

---

### Story 5: Accessible Labels & ARIA Attributes
**Story ID:** STORY-023
**Status:** BACKLOG

```
As a screen reader user,
I want all icon buttons and modals to have accessible names and roles,
So that my assistive technology can announce what each element does.
```

**Acceptance Criteria:**
- [ ] All icon-only buttons (delete ×, close ×) have `aria-label` describing their action and target (e.g., `aria-label="Delete task: Fix login bug"`)
- [ ] All modals have `role="dialog"`, `aria-modal="true"`, and `aria-labelledby` pointing to the modal title
- [ ] Storage warning banner uses `role="alert"` or an `aria-live="assertive"` region
- [ ] axe-core browser extension reports zero critical or serious violations on a populated board

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 6: Production Build & Bundle Audit
**Story ID:** STORY-024
**Status:** BACKLOG

```
As an engineer shipping V1,
I want to verify the production build is clean, fast, and within bundle size targets,
So that users get a high-performance experience on first load.
```

**Acceptance Criteria:**
- [ ] `npm run build` completes with zero TypeScript errors and zero ESLint errors
- [ ] Gzipped JS bundle is ≤ 300 KB (measured with `vite-bundle-visualizer` or `rollup-plugin-visualizer`)
- [ ] Lighthouse Performance score ≥ 90 when serving the `dist/` directory locally
- [ ] Lighthouse Accessibility score ≥ 90
- [ ] No console errors or warnings in the production build

**Estimation:** 2 points | **Priority:** HIGH

---

### Story 7: WCAG 2.1 AA Colour Contrast Compliance
**Story ID:** STORY-025
**Status:** BACKLOG

```
As a developer with low vision using the board in bright ambient light,
I want all text and UI elements to meet WCAG AA contrast requirements,
So that the board is readable without straining my eyes.
```

**Acceptance Criteria:**
- [ ] All normal text (< 18pt) has a contrast ratio ≥ 4.5:1 against its background
- [ ] All large text (≥ 18pt or ≥ 14pt bold) has a contrast ratio ≥ 3:1
- [ ] UI component boundaries (card borders, column dividers) have a contrast ratio ≥ 3:1
- [ ] Contrast verified using the browser DevTools accessibility panel or a tool like Colour Contrast Analyser

**Estimation:** 2 points | **Priority:** MEDIUM

---

## 8. Timeline & Milestones

| Phase | Duration | Start | End | Key Deliverables |
|-------|----------|-------|-----|-----------------|
| Keyboard shortcut | 0.5 days | Day 1 | Day 1 | `n` key listener with input guard |
| Focus trap + Tab order | 1.5 days | Day 1 | Day 2 | `useFocusTrap` hook; Tab order verified |
| ARIA labels + focus rings | 1 day | Day 3 | Day 3 | All interactive elements accessible; axe-core clean |
| WCAG contrast + polish | 0.5 days | Day 4 | Day 4 | Contrast fixes; final visual QA |
| Production build audit | 0.5 days | Day 4 | Day 4 | Clean build, bundle ≤ 300 KB, Lighthouse ≥ 90 |

### Key Milestones
- **Day 1:** `n` shortcut and focus trap working end-to-end
- **Day 3:** axe-core reports zero critical violations
- **Day 4:** Production build verified — EPIC-004 complete, V1 ready

---

## 9. Resources & Effort

### Team Composition
- **Engineering Lead:** [NAME] — 100%

### Effort Breakdown
| Activity | Effort | Owner |
|----------|--------|-------|
| `n` key shortcut + input guard | 0.5 days | Engineering Lead |
| `useFocusTrap` hook + integration | 1 day | Engineering Lead |
| Tab order audit + fixes | 0.5 days | Engineering Lead |
| Focus ring CSS + ARIA labels | 0.5 days | Engineering Lead |
| WCAG contrast audit + fixes | 0.5 days | Engineering Lead |
| Production build + Lighthouse audit | 0.5 days | Engineering Lead |

**Total Estimated Effort:** 3–4 engineer-days

---

## 10. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation Strategy |
|------|------------|--------|-------------------|
| Bundle exceeds 300 KB due to DnD library | MEDIUM | MEDIUM | Audit with `vite-bundle-visualizer` early; tree-shake `@dnd-kit` utilities; consider lighter alternative |
| Contrast failures require design rework | MEDIUM | LOW | Run axe-core early in EPIC-004; surface failures before final QA |
| Safari focus management quirks (buttons don't receive focus on click) | MEDIUM | MEDIUM | Use `tabindex="0"` on custom button elements; test in Safari early |
| `n` key conflicts with browser or OS shortcut | LOW | LOW | Test on macOS and Windows; `n` has no known system conflicts |

---

## 11. Design & Technical Considerations

### Technical Architecture
```
src/
  hooks/
    useKeyboardShortcut.ts   ← global key listener with input guard
    useFocusTrap.ts          ← focus cycling hook for modals
  components/
    TaskModal/
      TaskModal.tsx          ← applies useFocusTrap; role="dialog"
```

### `useKeyboardShortcut` logic (pseudocode)
```
useEffect(() => {
  const handler = (e: KeyboardEvent) => {
    const tag = (e.target as HTMLElement).tagName
    if (['INPUT','TEXTAREA','SELECT'].includes(tag)) return
    if ((e.target as HTMLElement).isContentEditable) return
    if (e.key === 'n' || e.key === 'N') openCreateModal()
  }
  window.addEventListener('keydown', handler)
  return () => window.removeEventListener('keydown', handler)
}, [openCreateModal])
```

### `useFocusTrap` logic
- On mount: query all focusable elements within the modal ref
- On Tab: if last element focused, move to first; if Shift+Tab from first, move to last
- On Escape: call `onClose` callback
- On unmount: restore focus to `document.activeElement` captured before modal opened

---

## 12. Success Tracking

| Metric | Baseline | Target | Measurement Method | Frequency |
|--------|----------|--------|-------------------|-----------|
| Lighthouse Performance | N/A | ≥ 90 | `npx lighthouse` on `dist/` | End of Epic |
| Lighthouse Accessibility | N/A | ≥ 90 | `npx lighthouse` on `dist/` | End of Epic |
| Bundle size (gzipped JS) | N/A | ≤ 300 KB | `vite-bundle-visualizer` | End of Epic |
| axe-core critical violations | N/A | 0 | axe DevTools browser extension | End of Epic |
| `n` shortcut success rate | N/A | 100% across browsers | Manual QA matrix | End of Epic |

---

## 13. Approval & Sign-off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [NAME] | [ ] | [ ] |
| Engineering Lead | [NAME] | [ ] | [ ] |

---

## 14. Related Documents

- **Related PRD:** `specs/prds/prd-personal-task-board.md`
- **Depends On:** `specs/epics/epic-001-board-foundation-and-task-crud.md`
- **Informed By:** `specs/epics/epic-002-data-persistence-and-reliability.md`, `specs/epics/epic-003-drag-and-drop-task-movement.md`
- **Story Files:** `specs/stories/story-019-*.md` through `story-025-*.md` (to be generated)

---

**Document Control**
- Version: 1.0
- Last Updated: 2026-05-08
- Next Review Date: 2026-05-15
