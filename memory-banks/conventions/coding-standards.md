# Coding Standards — Personal Task Board

These standards are **enforced** by tooling (TypeScript strict mode, ESLint, Prettier) and **expected** by code review. Follow them for every change, regardless of size.

---

## 1. TypeScript

### Strict mode is non-negotiable
`tsconfig.json` has `"strict": true`. This enables:
- `noImplicitAny` — no implicit `any`; every binding must be typed
- `strictNullChecks` — `null` and `undefined` are not assignable without explicit union
- `strictFunctionTypes`, `strictPropertyInitialization`, and others

**Rules:**
- Never use explicit `any`. Use `unknown` + narrowing if the type is genuinely unknown.
- Never use `// @ts-ignore` or `// @ts-expect-error` without a comment explaining why.
- Run `tsc --noEmit` to validate — it must report **zero errors** on every PR.

### Shared types live in `src/types.ts`
All domain types (`Task`, `ColumnId`, `Column`) are defined once in `src/types.ts` and imported from there. Never redeclare a domain type inline in a component or hook.

```typescript
// ✅ correct
import type { Task } from '../types';

// ❌ wrong — never duplicate the interface locally
interface Task { id: string; title: string; ... }
```

### Prefer `interface` over `type` for object shapes
Use `interface` for component props and domain models. Use `type` for union types and aliases.

```typescript
// ✅
interface TaskCardProps {
  task: Task;
  onEdit: (id: string) => void;
  onDelete: (id: string) => void;
}

// ✅
type ColumnId = 'todo' | 'inProgress' | 'done';
```

### All component props must have a named interface
No inline object types for props. Name the interface `<ComponentName>Props`.

---

## 2. React

### Functional components and hooks only
There are **no class components** in this codebase. Every component is a function that returns JSX.

```typescript
// ✅
const TaskCard: React.FC<TaskCardProps> = ({ task, onEdit, onDelete }) => { ... }

// ❌ — never
class TaskCard extends React.Component<...> { ... }
```

### No external state management library
State lives in:
1. `useTasks` hook — all task data and CRUD operations
2. `useState` within a component — local UI state (modal open/closed, form values)

Do not introduce Redux, Zustand, Jotai, Recoil, or any other state library without a deliberate architectural decision.

### Hooks must follow the Rules of Hooks
- Only call hooks at the top level of a function component or custom hook.
- Never call hooks inside conditions, loops, or nested functions.

### Custom hooks are prefixed with `use`
All custom hooks live in `src/hooks/` and their filenames match the export name:

```
src/hooks/useTasks.ts           ← exports useTasks
src/hooks/useDragAndDrop.ts     ← exports useDragAndDrop
src/hooks/useKeyboardShortcut.ts ← exports useKeyboardShortcut
src/hooks/useFocusTrap.ts       ← exports useFocusTrap
```

### Component files are PascalCase; hook/util files are camelCase

```
src/components/TaskCard/TaskCard.tsx     ✅
src/hooks/useTasks.ts                    ✅
src/lib/storage.ts                       ✅
src/taskcard.tsx                         ❌
src/Hooks/UseTasks.ts                    ❌
```

### Each component lives in its own folder
```
src/components/TaskCard/
  TaskCard.tsx
  TaskCard.module.css   (if using CSS Modules)
```

---

## 3. localStorage Access

**All `localStorage` access must go through `src/lib/storage.ts`.** No component, hook, or utility may call `localStorage.getItem`, `localStorage.setItem`, or `localStorage.removeItem` directly.

```typescript
// ✅
import { saveBoard } from '../lib/storage';
saveBoard(updatedTasks);

// ❌
localStorage.setItem('ptb_board_v1', JSON.stringify(tasks));
```

This isolation ensures corrupt-data recovery, quota handling, and availability detection are handled in one place.

### Write on mutation, not in effects
`saveBoard` must be called in the same synchronous handler that updates state — passing the **new value** explicitly:

```typescript
// ✅ — synchronous, passes new value
const addTask = (task: Task) => {
  const updated = [...tasks, task];
  setTasks(updated);
  saveBoard(updated);   // ← new value, not stale state
};

// ❌ — stale closure risk
useEffect(() => {
  saveBoard(tasks);     // tasks may be one render behind
}, [tasks]);
```

---

## 4. ESLint & Prettier

### Running the linter
```bash
npm run lint      # must report zero errors
```

### Running Prettier
```bash
npm run format    # or configure your editor to format on save
```

### Key lint rules
- `react-hooks/rules-of-hooks` — enforced
- `react-hooks/exhaustive-deps` — enforced; always include all dependencies in `useEffect`/`useCallback` arrays
- `@typescript-eslint/no-explicit-any` — error
- `@typescript-eslint/no-unused-vars` — error

---

## 5. Naming Conventions

| Entity | Convention | Example |
|--------|-----------|---------|
| React component | PascalCase | `TaskCard`, `Board`, `TaskModal` |
| Component file | PascalCase `.tsx` | `TaskCard.tsx` |
| Custom hook | camelCase with `use` prefix | `useTasks`, `useFocusTrap` |
| Hook file | camelCase `.ts` | `useTasks.ts` |
| Utility/lib file | camelCase `.ts` | `storage.ts` |
| TypeScript interface | PascalCase | `Task`, `TaskCardProps` |
| Union type alias | PascalCase | `ColumnId` |
| Event handler prop | `on` + PascalCase verb | `onEdit`, `onDelete`, `onClose` |
| Boolean prop | `is`/`has`/`can` prefix | `isOpen`, `hasError` |
| CSS class (CSS Modules) | camelCase | `styles.taskCard`, `styles.isActive` |

---

## 6. Accessibility Requirements (Not Optional)

Every interactive element must meet these requirements before merging:

- **Icon-only buttons** must have `aria-label` that names the action and its target: `aria-label="Delete task: Fix login bug"`.
- **Modals** must have `role="dialog"`, `aria-modal="true"`, and `aria-labelledby` pointing to the modal's visible title.
- **Focus rings** must be visible on all interactive elements using `:focus-visible`. Never add a global `outline: none` without a `:focus-visible` replacement.
- **Storage warning banner** must use `role="alert"` so screen readers announce it immediately.
- **Tab order** must be logical: column headers → task cards (left-to-right columns) → Add Task buttons.
- All modals must use `useFocusTrap` to prevent focus from escaping to elements behind the overlay.

---

## 7. Do's and Don'ts

### Do
- Write one component per file.
- Keep components focused — if a component exceeds ~120 lines of JSX, consider splitting it.
- Use `crypto.randomUUID()` (or a UUID library) to generate task IDs — never use array index as an ID.
- Return `[]` (not `null`) from `loadBoard` on missing or corrupt storage.
- Pass the new task array value directly to `saveBoard` rather than reading it from state.
- Use `:focus-visible` rather than `:focus` for focus ring CSS.

### Don't
- Don't add any library to `dependencies` without checking bundle impact first.
- Don't scatter `localStorage` calls outside `src/lib/storage.ts`.
- Don't use array index as the React `key` for task card lists — use `task.id`.
- Don't use `any` — ever.
- Don't introduce class components.
- Don't add network requests; this app has no backend.
- Don't use `useEffect` to sync state to `localStorage` — do it synchronously in the mutation handler.
