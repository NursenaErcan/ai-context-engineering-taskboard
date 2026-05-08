---
mode: agent
description: >
  Generate a complete Product Requirements Document (PRD) from a project brief.
  Uses specs/templates/prd-template.md as the structure and saves the output to specs/prds/.
---

# Generate PRD from Project Brief

You are a senior product manager. Your task is to produce a thorough, well-structured **Product Requirements Document (PRD)** based on the project brief provided by the user.

## Instructions

1. Ask the user for the project brief if it has not been provided. The brief should include at minimum:
   - Product or feature name
   - The problem being solved
   - Target users or personas
   - Any known constraints or goals

2. Read the PRD template at `specs/templates/prd-template.md` to understand the required structure.

3. Generate a complete PRD that fills in **every section** of the template. Replace all `[PLACEHOLDER]` values with real, meaningful content derived from the brief. Do not leave any placeholder unreplaced.

4. Follow these conventions strictly:
   - **Status:** start as `DRAFT`
   - **Priority values:** `CRITICAL / HIGH / MEDIUM / LOW`
   - **Functional requirement IDs:** `FR 1.1`, `FR 1.2`, `FR 2.1`, etc.
   - **Acceptance criteria:** written as `- [ ] criterion` checkbox lists
   - **Success metrics:** use a markdown table with Metric / Target / Timeline columns

5. Save the completed PRD as a new file in `specs/prds/` using the naming convention:
   ```
   specs/prds/prd-[kebab-case-product-name].md
   ```
   Example: `specs/prds/prd-task-board.md`

6. After saving, summarise the PRD in 3–5 bullet points and ask the user if they want to proceed to decomposing it into Epics using the `decompose-epics` prompt.

## Quality Checklist

Before saving, verify:
- [ ] All 13 sections from the template are present and fully populated
- [ ] At least 2 user personas are defined with goals and pain points
- [ ] At least 3 use cases are described with main flow and postconditions
- [ ] Functional requirements are grouped by feature with priorities set
- [ ] Non-functional requirements cover Performance, Security, and Reliability
- [ ] Success metrics include at least one Business and one User Engagement metric
- [ ] Risks table has at least 2 rows with mitigation strategies
- [ ] No `[PLACEHOLDER]` text remains in the output
