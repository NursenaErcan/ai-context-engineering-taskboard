# ADR-001: Use localStorage Instead of a Backend Database

## Status

> `ACCEPTED`

---

## Date

2026-05-08

---

## Context

The task board is a lightweight, frontend-only application designed for a **solo developer** managing personal tasks. The project's primary priorities are:

- **Simplicity** — minimal setup and zero infrastructure to provision or maintain.
- **Speed of deployment** — the app should be deployable as a static site with no backend services.
- **Offline capability** — the app must be fully functional without an internet connection.
- **No authentication** — there is a single implicit user; multi-user access control is out of scope.

Given these constraints, introducing a backend database would add deployment overhead, hosting costs, and operational complexity that are disproportionate to the application's needs. A client-side persistence strategy using the browser's built-in `localStorage` API satisfies all current requirements without any of that complexity.

---

## Decision

We will use **`localStorage`** as the sole persistence layer for task board data.

All task data (boards, lists, cards, and metadata) will be serialized as JSON and stored directly in the browser's `localStorage`. A thin data-access module will wrap read/write operations to isolate the storage mechanism from the rest of the application, making a future migration to a different persistence layer straightforward.

---

## Alternatives Considered

### Alternative 1: Firebase (Firestore)

- **Description:** Google's managed NoSQL cloud database with a real-time sync SDK. Could be integrated directly into a frontend app without a custom backend.
- **Why not chosen:** Requires a Google account, project setup, and API key configuration. Data lives in the cloud, breaking the offline-first requirement unless the offline SDK is explicitly configured. Introduces a third-party dependency and potential future cost for a solo tool that has no need for real-time sync or cloud storage.

### Alternative 2: Supabase

- **Description:** An open-source Firebase alternative backed by PostgreSQL. Offers a REST and real-time API consumable from the frontend.
- **Why not chosen:** Requires account creation, a hosted project, and network access for all reads/writes. Offline support is not native. Adds authentication surface area and deployment coupling for an app explicitly scoped to a single local user with no auth requirement.

### Alternative 3: REST Backend with Node.js

- **Description:** A custom Express (or similar) Node.js API server backed by a database such as SQLite or PostgreSQL, consumed by the frontend over HTTP.
- **Why not chosen:** Dramatically increases setup and deployment complexity — the app would require running two processes (frontend + server), managing a database, and handling environment configuration. This is architecturally mismatched with the goal of a zero-infrastructure, deployable-anywhere static app.

---

## Consequences

### Positive

- **Zero infrastructure:** The app ships as pure static files. It can be opened directly in a browser (`file://`) or deployed to any static host (GitHub Pages, Netlify, Vercel) with no backend configuration.
- **Instant setup:** No accounts, API keys, environment variables, or network connectivity required to start using the app.
- **Full offline support:** All reads and writes are synchronous and local — the app works completely without internet access.
- **Simplicity of implementation:** `localStorage` is a native browser API; no SDK, ORM, or database driver is needed.

### Negative

- **Data is device- and browser-scoped:** Tasks stored in `localStorage` are not accessible from other devices or browsers. Clearing browser data or switching browsers loses all task history.
- **No cross-device sync:** There is no mechanism to synchronize state across multiple machines or share boards with other users.
- **Storage quota is limited:** Browsers typically enforce a 5–10 MB limit per origin. Very large task histories or attachments cannot be stored.
- **No server-side backup:** Data loss is unrecoverable if the browser's storage is cleared. There is no automatic backup mechanism.

### Neutral

- Switching to a networked persistence layer in the future will require extracting the data-access module and replacing it — a deliberate migration effort, not a trivial config change.
- Developers accustomed to DevTools can inspect and manually edit `localStorage` data, which may be useful for debugging but also means data is not opaque.

---

## Trade-offs

| What We Gain | What We Give Up |
|---|---|
| Zero-dependency, zero-infrastructure setup | Cross-device data availability |
| Offline-first by default | Resilience against accidental browser data deletion |
| Instant deployment as a static site | Scalability beyond a single user on a single machine |
| No authentication or security surface to manage | Ability to share boards or collaborate |
| Simplified local development (no server to run) | Storage capacity beyond ~5–10 MB |

---

## Related Stories / Epics

| Type | ID | Title |
|---|---|---|
| Epic | EPIC-001 | Core Task Board Functionality |
| Story | STORY-001 | As a developer, I want my tasks to persist between browser sessions |
| Story | STORY-002 | As a developer, I want the app to work without an internet connection |

---

## Notes

- The data-access layer should be encapsulated behind an interface (e.g., `storage.js` or a `StorageService`) so that `localStorage` can be swapped for `IndexedDB`, a REST API, or another backend without changes to business logic.
- If storage quota becomes a concern in the future, `IndexedDB` is a natural next step — it supports significantly larger payloads and binary data while remaining fully client-side and offline-capable.
- A manual **export to JSON** feature (download tasks as a file) should be considered to mitigate the risk of data loss from browser storage being cleared.
