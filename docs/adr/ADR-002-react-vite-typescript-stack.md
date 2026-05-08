# ADR-002: Use React + Vite + TypeScript as the Frontend Stack

## Status

> `ACCEPTED`

---

## Date

2026-05-08

---

## Context

The task board is a **frontend-only** single-page application. The team needs to select a UI framework, build toolchain, and language that align with the following priorities:

- **Fast development experience** — hot module replacement, near-instant feedback loops, and minimal waiting on builds are essential for productivity.
- **Type safety** — the codebase must use static typing to catch errors at compile time, improve refactoring confidence, and serve as living documentation for data shapes (tasks, boards, lists).
- **Minimal configuration** — the project should be productive from day one with little or no custom build configuration. Boilerplate and ceremony should be kept to a minimum.
- **Frontend-only scope** — there is no server-side rendering requirement, no API routes to handle, and no Node.js runtime to manage in production. The output is a static bundle of HTML, CSS, and JavaScript.

The combination of **React**, **Vite**, and **TypeScript** was evaluated against alternatives to determine the best fit for these constraints.

---

## Decision

We will build the task board using **React** as the UI library, **Vite** as the build tool and development server, and **TypeScript** as the language.

- **React** provides a mature, component-based model with a large ecosystem, broad community support, and excellent TypeScript integration via `@types/react`.
- **Vite** replaces the traditional bundler-first dev server with a native ES module approach, delivering sub-second cold starts and instantaneous hot module replacement (HMR) regardless of project size.
- **TypeScript** enforces static types across the entire codebase, reducing runtime errors, improving IDE support, and making data contracts between components and the storage layer explicit.

The project will be scaffolded using `npm create vite@latest` with the `react-ts` template, requiring no manual Webpack, Babel, or tsconfig setup.

---

## Alternatives Considered

### Alternative 1: Create React App (CRA)

- **Description:** The long-standing official React scaffolding tool. Bundles Webpack, Babel, ESLint, and Jest into a zero-config setup. Supports TypeScript via a template flag.
- **Why not chosen:** CRA is built on Webpack, which produces noticeably slower cold starts and HMR compared to Vite — particularly as the project grows. CRA has been effectively deprecated by the React team, with no significant updates since 2022, signaling a lack of long-term support. Ejecting to customize the build exposes substantial Webpack configuration complexity.

### Alternative 2: Next.js

- **Description:** A full-stack React framework with built-in file-based routing, server-side rendering (SSR), static site generation (SSG), and API routes.
- **Why not chosen:** The task board is intentionally frontend-only with no server-side rendering or API route requirements. Next.js would introduce SSR/SSG concepts, a more opinionated routing model, and a larger dependency surface that are all unnecessary for this use case. The additional mental overhead and deployment model (requiring a Node.js host for SSR features) contradicts the simplicity and static-deployment goals of the project.

### Alternative 3: Vanilla JavaScript (no framework)

- **Description:** Building the UI directly with the DOM API, without a component framework or build step. Could optionally be combined with a lightweight bundler.
- **Why not chosen:** A task board involves significant dynamic state (task creation, drag-and-drop, filtering, status updates) that quickly becomes difficult to manage with imperative DOM manipulation. The absence of TypeScript means no compile-time safety over the data layer. The long-term maintainability cost of a vanilla JS approach outweighs the short-term reduction in tooling setup time.

---

## Consequences

### Positive

- **Near-instant dev server startup:** Vite serves source files as native ES modules during development, bypassing the full bundle step. Cold start times remain fast even as the project scales.
- **Instantaneous HMR:** Changes to React components are reflected in the browser in milliseconds, with state preserved where possible, dramatically reducing the edit–refresh cycle.
- **Compile-time error detection:** TypeScript surfaces type mismatches, missing properties, and incorrect function signatures before the code runs, reducing debugging time and runtime surprises.
- **Excellent IDE integration:** TypeScript enables rich autocomplete, inline documentation, and safe rename refactoring in VS Code and other editors out of the box.
- **Minimal initial configuration:** The `react-ts` Vite template provides a fully working `tsconfig.json`, `vite.config.ts`, and project structure with a single command — no manual Webpack or Babel setup required.
- **Production build quality:** Vite uses Rollup under the hood for production builds, producing well-optimized, code-split bundles suitable for static hosting.

### Negative

- **TypeScript compilation step:** Developers unfamiliar with TypeScript face an initial learning curve. Type errors can occasionally feel like friction when prototyping quickly.
- **React overhead for simple UI:** React's virtual DOM and component model add a small runtime overhead compared to vanilla JS, though this is negligible for an app of this scope.
- **Vite ecosystem maturity:** While Vite is now mainstream, some legacy plugins and tooling built for Webpack may not have Vite equivalents, though this is unlikely to be an issue for this project's scope.

### Neutral

- The project will require Node.js and npm to be installed locally for development, but the production artifact is purely static and has no Node.js runtime dependency.
- Adopting TypeScript now means all future contributors must write typed code — a positive constraint for quality, but one that should be communicated upfront.

---

## Trade-offs

| What We Gain | What We Give Up |
|---|---|
| Sub-second HMR and fast cold starts (Vite) | Webpack ecosystem compatibility |
| Compile-time type safety across the codebase | Freedom to skip type annotations during rapid prototyping |
| Component-based UI with mature React ecosystem | Slightly larger runtime than vanilla JS |
| Minimal zero-config setup via Vite template | Flexibility of a fully custom build pipeline |
| Long-term maintainability via TypeScript contracts | Initial ramp-up cost for TypeScript newcomers |
| Static output deployable anywhere | Local Node.js toolchain required for development |

---

## Related Stories / Epics

| Type | ID | Title |
|---|---|---|
| Epic | EPIC-001 | Core Task Board Functionality |
| Epic | EPIC-002 | Developer Experience & Project Setup |
| Story | STORY-003 | As a developer, I want a fast feedback loop when making UI changes |
| Story | STORY-004 | As a developer, I want type-safe data models for tasks and boards |

---

## Notes

- Scaffold the project with: `npm create vite@latest task-board -- --template react-ts`
- TypeScript strict mode (`"strict": true` in `tsconfig.json`) should be enabled from the start to enforce the highest level of type safety; retrofitting strict mode onto an existing codebase is significantly harder than starting with it enabled.
- Vite's `vite.config.ts` should remain minimal — resist the temptation to add plugins until there is a concrete need.
- If the project later requires routing, **React Router v6** integrates naturally with this stack without requiring a framework change.
- See ADR-001 for the persistence layer decision, which this stack directly supports through typed storage service interfaces.
