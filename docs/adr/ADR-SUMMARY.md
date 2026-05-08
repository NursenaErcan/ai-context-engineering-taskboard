# ADR Summary — Task Board Lab

> This document provides a consolidated reference for all Architecture Decision Records in this project.
> Each ADR captures a significant technical decision, the reasoning behind it, and the trade-offs accepted.
> Full details for each decision are available in the individual ADR files linked below.

---

## Table of Contents

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-001](./ADR-001-localstorage-over-backend.md) | Use localStorage Instead of a Backend Database | `ACCEPTED` | 2026-05-08 |
| [ADR-002](./ADR-002-react-vite-typescript-stack.md) | Use React + Vite + TypeScript as the Frontend Stack | `ACCEPTED` | 2026-05-08 |

---

## ADR-001 — Use localStorage Instead of a Backend Database

### Decision

All task board data is persisted using the browser's native **`localStorage` API**, serialized as JSON. A thin `StorageService` abstraction wraps all reads and writes, keeping the storage mechanism decoupled from business logic.

### Why This Decision Was Made

The task board is a **frontend-only, solo-developer tool** with three non-negotiable constraints: it must work **offline**, require **zero infrastructure**, and be **deployable as a static site**. Every backend alternative (Firebase, Supabase, Node.js REST API) requires network access, account setup, or a running server process — all of which contradict those constraints. `localStorage` is built into every browser, needs no configuration, and satisfies the full set of requirements without any additional dependencies.

### Alternatives Rejected

| Alternative | Primary Rejection Reason |
|---|---|
| Firebase (Firestore) | Cloud dependency; breaks offline-first; requires Google account and API key |
| Supabase | Network-dependent; no native offline support; unnecessary auth surface |
| REST Backend (Node.js) | Requires two running processes; adds deployment and configuration overhead |

### Key Trade-offs

| Gained | Sacrificed |
|---|---|
| Zero infrastructure, instant offline operation | Cross-device data availability and sync |
| Static deployment anywhere (GitHub Pages, Netlify, `file://`) | Resilience against browser storage being cleared |
| No auth or security surface to manage | Ability to share boards or collaborate |
| Simplified local dev (no server to start) | Storage capped at ~5–10 MB per origin |

---

## ADR-002 — Use React + Vite + TypeScript as the Frontend Stack

### Decision

The UI is built with **React** (component model), **Vite** (build toolchain and dev server), and **TypeScript** (language). The project is scaffolded with `npm create vite@latest` using the `react-ts` template — a single command that delivers a fully configured, production-ready starting point.

### Why This Decision Was Made

Four priorities drove the stack selection: **fast feedback loops**, **type safety**, **minimal configuration**, and **frontend-only output**. Vite's native ES module dev server provides sub-second cold starts and near-instantaneous HMR — a step-change improvement over Webpack-based tooling. TypeScript enforces data contracts across the entire codebase at compile time, which is essential for a project where the storage layer, component props, and business logic all share the same type definitions. React provides the mature, component-based model needed to manage the inherently stateful UI (task creation, drag-and-drop, filtering) without devolving into imperative DOM spaghetti.

### Alternatives Rejected

| Alternative | Primary Rejection Reason |
|---|---|
| Create React App (CRA) | Webpack-based (slow HMR); effectively deprecated since 2022 |
| Next.js | SSR/API-route overhead unnecessary for a static, frontend-only app |
| Vanilla JavaScript | Stateful task board UI becomes unmanageable; no compile-time safety |

### Key Trade-offs

| Gained | Sacrificed |
|---|---|
| Sub-second HMR and fast dev server cold starts | Webpack plugin ecosystem compatibility |
| Compile-time type safety and rich IDE support | Freedom to skip types during rapid prototyping |
| Zero-config setup via Vite's `react-ts` template | Flexibility of a fully custom build pipeline |
| Long-term maintainability via typed contracts | Small initial learning curve for TypeScript newcomers |

---

## How These Decisions Support AI-Native Development and Rapid Iteration

The two decisions above are not independent choices — together they form a deliberately **AI-native, rapid-iteration architecture**. Each property of the stack was selected with the developer-as-primary-user in mind, and each maps directly to behaviours that make AI-assisted development faster and more reliable.

### 1. The Entire Codebase Lives in One Place

Both decisions eliminate the need for a backend, a database server, or any infrastructure. The complete application — all logic, all state, all UI — exists in a single directory of source files. This means:

- An AI assistant can read and reason about the **entire system in one context window** without jumping across services, repos, or environments.
- There are no hidden runtime dependencies (environment variables, secrets, network endpoints) that an AI must infer or ask about.
- Onboarding a new AI session requires no setup steps beyond cloning the repo and running `npm install`.

### 2. TypeScript Makes AI-Generated Code Safer and More Precise

TypeScript's static type system acts as a **machine-readable specification** for every data structure in the project. When AI tools generate or suggest code:

- Type errors are caught **immediately at the editor level**, before code is even run — shortening the feedback loop from "generate → test → debug" to "generate → type-check".
- Typed interfaces for `Task`, `Board`, `Column`, and `StorageService` give the AI unambiguous contracts to work against, reducing hallucinated property names or incorrect function signatures.
- Strict mode enforces completeness: the AI cannot generate code that silently ignores `null` or `undefined` cases.

### 3. Vite's Feedback Loop Accelerates AI-Assisted Iteration

AI-assisted development is inherently iterative — a suggestion is made, tested, adjusted, and re-tested. Vite's sub-second HMR means:

- Each AI-generated UI change is visible in the browser **within milliseconds**, keeping the human in a tight review loop.
- There is no "wait for the build" step that breaks concentration between AI suggestion and human verification.
- The absence of complex build configuration means the dev environment is **reliable and reproducible** — AI suggestions that touch `vite.config.ts` or `tsconfig.json` are low-risk because the baseline is minimal.

### 4. localStorage's Simplicity Enables Fearless Prototyping

Because there is no database schema to migrate and no backend to redeploy, AI-generated changes to the data model (e.g., adding a `priority` field to `Task`) require only:

1. Update the TypeScript interface.
2. Update the components that use it.
3. Optionally add a migration helper in `StorageService`.

There is no SQL migration, no API contract to version, no server to restart. This dramatically lowers the cost of **architectural experimentation** — a core requirement for AI-assisted product development where the model of the domain evolves quickly.

### 5. Static Deployment Removes All Deployment Friction

Every change can be verified with a simple `npm run build && npm run preview`. The output is a folder of static files. Deployment to GitHub Pages or Netlify is a single command or a git push. This means:

- AI-suggested changes can be **shipped to a real URL for review** with zero infrastructure concern.
- There is no risk of an AI suggestion accidentally breaking a production database, misconfiguring a cloud service, or exposing credentials.
- The entire deployment surface is auditable by reading the source — no hidden cloud configuration exists.

---

## Decision Relationship Diagram

```
ADR-001: localStorage              ADR-002: React + Vite + TypeScript
─────────────────────              ───────────────────────────────────
  Persistence layer         ←──────  StorageService typed interface
  Offline-first             ←──────  No SSR / no server requirement
  Zero infrastructure       ←──────  Static build output (Vite/Rollup)
  JSON data model           ←──────  TypeScript interfaces for Task/Board
```

The `StorageService` interface defined in ADR-002 (TypeScript) is the seam that connects both decisions. Replacing `localStorage` with any future backend requires only reimplementing that interface — no React components, no Vite config, and no TypeScript types need to change.

---

## Adding Future ADRs

When recording a new architectural decision:

1. Copy `adr-template.md` to a new file: `ADR-NNN-short-description.md`
2. Fill in all sections — replace every `[PLACEHOLDER]` before committing.
3. Add a row to the **Table of Contents** table at the top of this file.
4. Add a new summary section following the pattern above.
5. Update the **Decision Relationship Diagram** if the new ADR interacts with existing ones.
