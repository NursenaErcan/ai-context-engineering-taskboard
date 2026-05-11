# Architecture Overview — Personal Task Board

## 1. Tech Stack

| Layer | Technology | Version / Notes |
|-------|------------|-----------------|
| UI framework | React | 18 — functional components and hooks only; no class components |
| Language | TypeScript | Strict mode (`"strict": true` in `tsconfig.json`) |
| Build tool | Vite | Dev server + production bundler |
| Drag-and-drop | `@dnd-kit/core` + `@dnd-kit/sortable` | React 18 strict-mode compatible |
| Persistence | Browser `localStorage` | No backend, no network requests |
| Styling | CSS Modules or Tailwind utility classes | No design-system library dependency |
| Linting | ESLint + Prettier | Enforced on every commit |

There is **no backend**, **no database**, **no authentication**, and **no external API**. The entire application is a static bundle that runs in the browser.

---

## 2. High-Level Architecture

```
Browser
│
├── React Application (single-page, no routing)
│   │
│   ├── Board                    ← root layout; owns DndContext
│   │   ├── Column (×3)          ← To Do / In Progress / Done
│   │   │   ├── TaskCard (×n)    ← per task; useSortable
│   │   │   └── AddTaskButton
│   │   └── DragOverlay          ← ghost card during drag
│   │
│   ├── TaskModal                ← shared create / edit modal
│   └── StorageWarning           ← banner when localStorage unavailable
│
├── Hooks
│   ├── useTasks                 ← single source of truth for task state + CRUD
│   ├── useDragAndDrop           ← DnD event handlers (onDragStart/Over/End)
│   ├── useKeyboardShortcut      ← global `n` key listener with input guard
│   └── useFocusTrap             ← Tab cycling within open modals
│
└── Library
    └── src/lib/storage.ts       ← sole interface to localStorage
```

---

## 3. Folder Structure

```
src/
├── components/
│   ├── Board/
│   │   └── Board.tsx            ← DndContext wrapper; renders three Column components
│   ├── Column/
│   │   └── Column.tsx           ← SortableContext per column; renders TaskCard list
│   ├── TaskCard/
│   │   └── TaskCard.tsx         ← useSortable hook; edit/delete affordances on hover
│   ├── TaskModal/
│   │   └── TaskModal.tsx        ← create and edit modal; role="dialog"; useFocusTrap
│   ├── DragOverlay/
│   │   └── CardOverlay.tsx      ← ghost card rendered by @dnd-kit DragOverlay
│   └── StorageWarning/
│       └── StorageWarning.tsx   ← non-dismissible banner; role="alert"
├── hooks/
│   ├── useTasks.ts              ← task state; init from storage.loadBoard()
│   ├── useDragAndDrop.ts        ← DnD logic; calls saveBoard on onDragEnd
│   ├── useKeyboardShortcut.ts   ← window keydown listener; n/N key guard
│   └── useFocusTrap.ts          ← focusable-element cycling; Escape → onClose
├── lib/
│   └── storage.ts               ← loadBoard / saveBoard / clearBoard
├── types.ts                     ← shared TypeScript interfaces (Task, Column)
├── App.tsx                      ← root component; mounts Board + StorageWarning
└── main.tsx                     ← Vite entry point; ReactDOM.createRoot
```

---

## 4. Data Model

All task data is represented by a single `Task` interface defined in `src/types.ts` and shared across every component and hook.

```typescript
// src/types.ts

export interface Task {
  id: string;                              // UUID generated at creation time
  title: string;                           // required; max display truncated in card
  description: string;                     // optional; can be empty string
  column: 'todo' | 'inProgress' | 'done'; // current Kanban column
  order: number;                           // zero-based integer; sort order within column
}

export type ColumnId = Task['column'];

export interface Column {
  id: ColumnId;
  label: string;   // 'To Do' | 'In Progress' | 'Done'
}
```

**Rules:**
- `id` is generated once at creation; never mutated.
- `column` and `order` are the only fields mutated by drag-and-drop.
- `order` values are always recomputed as contiguous integers after every drag.
- No other types or schemas exist — everything derives from `Task`.

---

## 5. localStorage Storage Schema

All board data is serialised as a JSON array and stored under a single fixed key:

```
Key:   ptb_board_v1
Value: JSON.stringify(Task[])
```

Example stored value:
```json
[
  { "id": "a1b2c3", "title": "Fix login bug", "description": "", "column": "inProgress", "order": 0 },
  { "id": "d4e5f6", "title": "Write release notes", "description": "Cover v1.2 changes", "column": "todo", "order": 0 }
]
```

The `_v1` suffix in the key allows future schema migrations without corrupting existing data.

**Storage module contract (`src/lib/storage.ts`):**
- `loadBoard(): Task[]` — parses JSON; returns `[]` on missing key or parse error; logs a warning on corrupt data.
- `saveBoard(tasks: Task[]): void` — serialises and writes synchronously; throws on `QuotaExceededError` (caller handles).
- `clearBoard(): void` — removes the key entirely.
- No other code in the codebase may call `localStorage` directly.

---

## 6. State Management

There is **no external state management library** (no Redux, Zustand, Jotai, etc.).

All task state lives in the `useTasks` hook:

```
useTasks
  ├── state: Task[]              ← initialised from storage.loadBoard() on first render
  ├── addTask(task)              ← appends + saveBoard
  ├── updateTask(id, patch)      ← merges fields + saveBoard
  ├── deleteTask(id)             ← filters out + saveBoard
  └── moveTasks(updatedTasks)    ← full list replacement after DnD + saveBoard
```

`useTasks` is instantiated once in `App.tsx` (or `Board.tsx`) and passed as props down the tree. There is no React Context for task state in V1.

---

## 7. Drag-and-Drop Architecture

Built on `@dnd-kit/core` + `@dnd-kit/sortable`. The board component wraps the entire column layout in a single `DndContext`.

```
DndContext (Board.tsx)
  onDragStart → set activeTask state (for DragOverlay)
  onDragOver  → update placeholder position in target column
  onDragEnd   → compute new column + order; call moveTasks(updatedTasks)
  │
  ├── SortableContext (Column.tsx, one per column)
  │   └── useSortable (TaskCard.tsx, one per card)
  │
  └── DragOverlay → renders <CardOverlay> cloned from active TaskCard
```

**`onDragEnd` logic:**
1. If `over` is null → no-op (snap-back via `@dnd-kit` default).
2. Determine `targetColumn`: if `over.id` is a column ID, use it; otherwise look up the column of the task with `id === over.id`.
3. Compute insertion index from `over` position.
4. Recompute all `order` values as contiguous integers for all affected columns.
5. Call `moveTasks(updatedTasks)` once — updates state and writes to `localStorage` atomically.

---

## 8. Keyboard & Accessibility Architecture

| Hook / Component | Responsibility |
|-----------------|----------------|
| `useKeyboardShortcut` | Listens for `keydown` on `window`; fires `openCreateModal()` on `n`/`N`; guards against firing inside `<input>`, `<textarea>`, `<select>`, or `[contenteditable]` |
| `useFocusTrap` | On mount, queries all focusable children within a modal ref; intercepts Tab/Shift+Tab to cycle within the modal; calls `onClose` on Escape; restores focus to triggering element on unmount |
| `TaskModal` | Applies `useFocusTrap`; sets `role="dialog"`, `aria-modal="true"`, `aria-labelledby` pointing to modal title |
| `StorageWarning` | Uses `role="alert"` for assertive announcement; non-dismissible |

---

## 9. Build & Output

- **Dev server:** `npm run dev` → Vite HMR on `localhost:5173`
- **Production build:** `npm run build` → outputs static files to `dist/`
- **Bundle target:** gzipped JS ≤ 300 KB (verified with `vite-bundle-visualizer`)
- **Deployment:** Any static host (GitHub Pages, Netlify, Vercel free tier) — no server needed
