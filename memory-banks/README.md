# Personal Task Board — Memory Bank

This directory is the **Module 03 memory bank** for the Personal Task Board project. It captures persistent context that GitHub Copilot (and human contributors) need to make correct, consistent decisions without re-reading the full spec on every session.

---

## What Is This?

A memory bank is a set of structured reference documents that answer the most common questions any contributor — human or AI — will ask about this codebase:

- What is this project and why does it exist?
- How is it structured technically?
- What conventions must I follow?
- What do domain terms mean?
- How does development flow from idea to shipped code?

---

## Project in One Sentence

**Personal Task Board** is a zero-backend, browser-only Kanban application built with React 18 + Vite + TypeScript that stores all task data in `localStorage` and targets solo developers who want sticky-note-speed task management without logins, sync, or noise.

---

## Memory Bank Contents

| File | What It Answers |
|------|-----------------|
| [`architecture/overview.md`](./architecture/overview.md) | Tech stack, folder layout, component tree, data model, hooks, storage strategy |
| [`conventions/coding-standards.md`](./conventions/coding-standards.md) | TypeScript rules, React patterns, file naming, ESLint/Prettier, do's and don'ts |
| [`domain/glossary.md`](./domain/glossary.md) | Definitions for every domain and technical term used in specs and code |
| [`workflows/development-process.md`](./workflows/development-process.md) | Epic delivery order, dev/build/lint commands, QA checklist, contribution process |

---

## Spec Hierarchy

The full product specification lives in `specs/` and feeds this memory bank:

```
specs/prds/prd-personal-task-board.md       ← source of truth for product intent
specs/epics/epic-001-board-foundation-*.md  ← CRUD board, task lifecycle
specs/epics/epic-002-data-persistence-*.md  ← localStorage integration
specs/epics/epic-003-drag-and-drop-*.md     ← @dnd-kit drag-and-drop
specs/epics/epic-004-developer-experience-*.md ← keyboard UX, WCAG, production build
specs/stories/story-001 … story-006         ← granular stories for EPIC-001
```

---

## Key Facts at a Glance

| Fact | Value |
|------|-------|
| Framework | React 18 (functional components + hooks only) |
| Build tool | Vite |
| Language | TypeScript (strict mode) |
| Persistence | Browser `localStorage`, key `ptb_board_v1` |
| Backend | None — 100% frontend |
| Drag-and-drop | `@dnd-kit/core` + `@dnd-kit/sortable` |
| Columns | To Do · In Progress · Done |
| Key shortcut | `n` to create a new task |
| Bundle target | ≤ 300 KB gzipped |
| Browser support | Chrome, Firefox, Safari (latest 2 versions each) |
| Device target | Desktop ≥ 1024 px (mobile out of V1 scope) |

---

## How to Use This Memory Bank

- **Before starting a new feature:** read `architecture/overview.md` to understand where your code fits.
- **Before writing any TypeScript or React:** read `conventions/coding-standards.md`.
- **When an unfamiliar term appears in a spec or PR:** look it up in `domain/glossary.md`.
- **When planning work or onboarding:** follow `workflows/development-process.md`.

Keep these documents updated whenever a significant architectural or process decision changes.
