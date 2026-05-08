# GitHub Copilot Instructions

## Repository Purpose

This is a **product specification lab** for AI-assisted product planning. It supports a structured workflow to generate and refine product requirements using GitHub Copilot prompt files and a defined document hierarchy.

## Document Hierarchy

```
PRD (Product Requirements Document)
 └── Epics  (large feature initiatives derived from the PRD)
      └── Stories  (granular user stories derived from Epics)
```

- PRDs live in `specs/prds/`
- Epics live in `specs/epics/`
- Stories live in `specs/stories/`
- Templates for all three live in `specs/templates/`

## Copilot Prompt Files

Reusable prompt workflows are stored in `.github/prompts/` and invoked via Copilot Chat (`/` commands or prompt references):

| Prompt File | Purpose |
|---|---|
| `generate-prd.prompt.md` | Generate a PRD from a product idea |
| `decompose-epics.prompt.md` | Break a PRD into Epics |
| `decompose-stories.prompt.md` | Break an Epic into User Stories |

When adding new prompt workflows, follow the `.prompt.md` filename convention and place them in `.github/prompts/`.

## Template Conventions

All spec documents follow the templates in `specs/templates/`. Key conventions:

- **Placeholders** use `[ALL_CAPS]` format — always replace them completely before saving a finished document.
- **Status fields** use fixed values: `BACKLOG / IN PROGRESS / IN REVIEW / DONE / COMPLETED` (epics/stories) or `DRAFT / IN REVIEW / APPROVED` (PRDs).
- **Priority fields** use: `CRITICAL / HIGH / MEDIUM / LOW`.
- **IDs** follow sequential patterns: `EPIC-001`, `STORY-001`, `FR 1.1`, etc.
- **Acceptance criteria** are written as checkbox lists (`- [ ] ...`).
- User stories follow the standard format:
  ```
  As a [PERSONA]
  I want to [ACTION/CAPABILITY]
  So that [BENEFIT/OUTCOME]
  ```

## Workflow for New Features

1. Start by generating or authoring a PRD using `specs/templates/prd-template.md` → save to `specs/prds/`.
2. Decompose the PRD into Epics using `specs/templates/epic-template.md` → save to `specs/epics/`.
3. Decompose each Epic into User Stories using `specs/templates/story-template.md` → save to `specs/stories/`.
4. Each document must reference its parent (e.g., Epic links back to PRD ID; Story links back to Epic ID).

## agents.md

`agents.md` at the repo root is reserved for configuring AI agent behaviors for this repository. Add agent-specific instructions there when setting up automated spec generation pipelines.
