# Domain Glossary — Personal Task Board

Definitions for every term used in specs, code, and conversations about this project. When writing code or documentation, use these exact terms to keep naming consistent.

---

## Board

The entire Kanban view rendered by the application — a horizontal layout of three `Column` components. There is exactly **one board** in V1 (no multi-board support). The board is the root of all task state and is the scope of everything stored in `localStorage`.

---

## Column

A vertical swimlane within the board. There are exactly **three columns** in V1:

| Column label | `column` field value | Meaning |
|---|---|---|
| To Do | `'todo'` | Work not yet started |
| In Progress | `'inProgress'` | Work actively being done |
| Done | `'done'` | Work completed |

Columns always render even when they contain zero tasks.

---

## Task

The core unit of work. A task is a single item a user wants to track. In code it is represented by the `Task` interface in `src/types.ts`:

```typescript
interface Task {
  id: string;
  title: string;
  description: string;
  column: 'todo' | 'inProgress' | 'done';
  order: number;
}
```

A task always belongs to exactly one column. Moving a task changes its `column` field and triggers a `saveBoard` call.

---

## Task Card

The visual UI element that represents a single `Task` on the board. A task card displays:
- The task's `title` (truncated if long)
- The task's `description` (visible on hover or within the card body)
- Edit and delete affordances (icon buttons visible on hover)

Task cards are draggable. Clicking a card (not its action buttons) opens the **Edit Modal**.

---

## Task Modal

A centred overlay dialog used for both creating new tasks and editing existing ones. The modal:
- Has `role="dialog"` and `aria-modal="true"`
- Contains a required `Title` field and an optional `Description` field
- Traps keyboard focus while open (`useFocusTrap`)
- Closes on Save (submits), Cancel button, or Escape key

---

## CRUD

**Create, Read, Update, Delete** — the four fundamental task lifecycle operations:

| Operation | Trigger | Code path |
|-----------|---------|-----------|
| **Create** | `+Add Task` button click or `n` keyboard shortcut | `useTasks.addTask()` |
| **Read** | Initial render / hydration from localStorage | `useTasks` initial state from `loadBoard()` |
| **Update** | Click task card → edit modal → Save | `useTasks.updateTask()` |
| **Delete** | Click delete icon → confirm dialog → Confirm | `useTasks.deleteTask()` |

Every CRUD operation immediately calls `saveBoard` to persist the new state.

---

## Drag-and-Drop (DnD)

The mouse/pointer interaction allowing users to move task cards between columns or reorder them within a column by clicking, holding, dragging, and releasing. Implemented with `@dnd-kit/core` + `@dnd-kit/sortable`.

Drag-and-drop is composed of:
- **Draggable** — a task card (`useSortable` hook)
- **Droppable** — a column (`SortableContext`)
- **Drag Overlay** — the ghost card that follows the cursor during drag (`DragOverlay` + `CardOverlay`)
- **Drop Zone** — highlighted column border indicating a valid drop target

---

## Ghost Card (Drag Overlay)

A semi-transparent visual copy of the task card that follows the mouse cursor while a drag is in progress. Rendered by `@dnd-kit`'s `DragOverlay` component outside the normal column DOM tree. The ghost card matches the original card's visual dimensions using `CardOverlay.tsx`.

---

## Drop Zone

The visual indicator — typically a highlighted border — shown on a column when a dragged card is hovering over it, indicating where the card will be placed on release.

---

## Snap-Back

The animation that plays when a dragged card is released outside a valid drop target (i.e., not over any column). The card returns to its original column and position with no state change and no `saveBoard` call.

---

## Hydration

The process of loading the board's saved state from `localStorage` into the React component tree when the application starts. Hydration happens **synchronously before the first render** — `useTasks` initialises its state directly from `storage.loadBoard()` so no empty-board flash occurs.

Contrast with server-side hydration (React SSR) — this app is entirely client-side and uses no server.

---

## Persistence Layer

The module `src/lib/storage.ts` — the **sole interface** between the application and `localStorage`. It encapsulates all read/write/clear operations and handles:
- JSON serialisation and deserialisation
- Corrupt data recovery (parse failure → empty board + console warning)
- `QuotaExceededError` detection and propagation
- localStorage availability detection

Nothing outside this module may call `localStorage` directly.

---

## Storage Key

The fixed `localStorage` key under which all board data is stored: **`ptb_board_v1`**. The `_v1` suffix enables future schema migrations without corrupting existing user data.

---

## In-Memory Fallback Mode

The application mode activated when `localStorage` is unavailable (e.g., private/incognito browsing with storage blocked). In this mode:
- All CRUD and DnD operations work normally in React state
- No data is persisted between page loads
- A non-dismissible `StorageWarning` banner is shown at the top of the board

---

## Storage Warning Banner

A non-dismissible `role="alert"` banner rendered by `StorageWarning.tsx` when the application detects that `localStorage` is unavailable. Message: _"Storage unavailable — tasks won't be saved between sessions"_.

---

## Quota Warning

A dismissible toast notification displayed when the estimated localStorage usage exceeds 80% of the browser's 5 MB quota (~4 MB). Message: _"You're using 80%+ of browser storage. Consider deleting completed tasks."_

---

## Column Count Badge

A small numeric indicator shown in each column header displaying the current number of task cards in that column. Updates immediately on every create, delete, and drag-and-drop operation. Shows `0` when the column is empty.

---

## `n` Key Shortcut

A global keyboard shortcut: pressing `n` (or `N`) anywhere on the board while focus is **not inside a text input** opens the Task Modal in create mode and moves focus to the Title field. Implemented in `useKeyboardShortcut.ts`.

The guard prevents the shortcut from firing when the user is typing in `<input>`, `<textarea>`, `<select>`, or any `[contenteditable]` element.

---

## Focus Trap

A keyboard accessibility pattern implemented in `useFocusTrap.ts` that constrains Tab and Shift+Tab navigation to the focusable elements within an open modal. When the last focusable element is focused and Tab is pressed, focus wraps back to the first. Ensures users cannot Tab out of an open dialog into content behind it.

---

## `useTasks`

The central custom React hook (`src/hooks/useTasks.ts`) that owns all task state. It:
- Initialises `Task[]` state from `storage.loadBoard()` on first mount
- Exposes `addTask`, `updateTask`, `deleteTask`, and `moveTasks` handlers
- Calls `saveBoard` synchronously on every mutation

---

## `useDragAndDrop`

The custom React hook (`src/hooks/useDragAndDrop.ts`) that encapsulates all `@dnd-kit` event handler logic:
- `onDragStart` — captures the active task for the `DragOverlay`
- `onDragOver` — updates placeholder position in the target column
- `onDragEnd` — computes new `column` + `order` for all affected tasks; calls `useTasks.moveTasks()`

Column and card components receive DnD state and handlers as props; they have no direct knowledge of `@dnd-kit` internals.

---

## `ptb_board_v1`

See **Storage Key**.

---

## Persona: Alex

The primary user persona — a freelance full-stack developer managing 2–3 concurrent projects. Prioritises speed, keyboard shortcuts, and zero-friction task capture. Used in use cases and stories when demonstrating CRUD workflows.

---

## Persona: Sam

A computer science student managing coursework and side-project tasks. Values simplicity, offline capability, and persistence across sessions. Used in stories related to data persistence and hydration.

---

## Persona: Jordan

A developer advocate / OSS maintainer who expects developer-grade UX: keyboard-first, privacy-respecting (data never leaves the browser), and instant. Used in stories related to the `n` key shortcut, accessibility, and production build quality.
