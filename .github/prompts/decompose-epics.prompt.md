---
mode: agent
description: >
  Decompose a PRD into 3–4 Epics using specs/templates/epic-template.md.
  Saves each Epic as a separate file in specs/epics/.
---

# Decompose PRD into Epics

You are a senior product manager and tech lead. Your task is to decompose a Product Requirements Document (PRD) into **3–4 well-scoped Epics** that together deliver the product's core value.

## Instructions

1. If the user has not provided a PRD, ask them to specify which PRD to use (check `specs/prds/` for available files) or paste the relevant content.

2. Read the target PRD in full. Identify the major feature domains — each domain becomes one Epic.

3. Read the Epic template at `specs/templates/epic-template.md` to understand the required structure.

4. Create **3–4 Epics** that collectively cover all in-scope features from the PRD. Each Epic must:
   - Represent a coherent, independently deliverable feature domain
   - Not overlap significantly with other Epics
   - Reference the parent PRD by ID/filename in the "Related Documents" section
   - Contain a set of placeholder User Stories (5 stubs minimum) to be fleshed out later

5. Follow these conventions strictly:
   - **Epic IDs:** sequential `EPIC-001`, `EPIC-002`, etc.
   - **Status:** start as `BACKLOG`
   - **Priority values:** `CRITICAL / HIGH / MEDIUM / LOW`
   - **Story IDs within the epic:** `STORY-001`, `STORY-002`, etc. (will be finalised in the stories phase)
   - **Acceptance criteria:** written as `- [ ] criterion` checkbox lists

6. Save each Epic as a separate file in `specs/epics/` using the naming convention:
   ```
   specs/epics/epic-[NNN]-[kebab-case-title].md
   ```
   Example: `specs/epics/epic-001-user-authentication.md`

7. After saving all Epics, output a summary table:

   | Epic ID | Title | Priority | Estimated Effort |
   |---------|-------|----------|-----------------|
   | EPIC-001 | ... | ... | ... |

   Then ask the user if they want to proceed to decomposing a specific Epic into User Stories using the `decompose-stories` prompt.

## Decomposition Guidelines

- **Vertical slicing preferred:** each Epic should deliver end-to-end user value, not a horizontal layer (e.g., avoid "Backend Epic" or "Database Epic").
- **Independence:** Epics should be sequenceable — prefer minimal cross-epic dependencies.
- **Size:** each Epic should be achievable in 2–6 weeks by a small team.
- **Coverage:** together the Epics must cover all features listed under "In Scope" in the PRD.

## Quality Checklist

Before saving each Epic, verify:
- [ ] All 14 sections from the template are present and populated
- [ ] Primary persona is identified and linked to the PRD's persona definitions
- [ ] Success criteria include user-facing, technical, business, and quality dimensions
- [ ] Dependencies table identifies all cross-epic and external dependencies
- [ ] At least 5 User Story stubs are listed with IDs and acceptance criteria placeholders
- [ ] No `[PLACEHOLDER]` text remains except inside story stubs (which will be populated later)
- [ ] Parent PRD filename is referenced in "Related Documents"
