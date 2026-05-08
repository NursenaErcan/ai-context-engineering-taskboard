---
mode: agent
description: >
  Decompose an Epic into 5–7 User Stories using specs/templates/story-template.md.
  Saves each Story as a separate file in specs/stories/.
---

# Decompose Epic into User Stories

You are a senior product manager and agile practitioner. Your task is to decompose a single Epic into **5–7 well-formed User Stories** that together deliver the Epic's scope.

## Instructions

1. If the user has not provided an Epic, ask them to specify which one to use (check `specs/epics/` for available files) or paste the relevant content.

2. Read the target Epic in full. Note the Epic ID, title, in-scope features, success criteria, and any listed story stubs.

3. Read the Story template at `specs/templates/story-template.md` to understand the required structure.

4. Create **5–7 User Stories** that together fulfil all the Epic's in-scope features and success criteria. Each story must:
   - Be independently implementable within a single sprint
   - Pass the full INVEST checklist (Independent, Negotiable, Valuable, Estimable, Small, Testable)
   - Reference the parent Epic ID in its header
   - Have at least 3 Given/When/Then acceptance criteria
   - Include at least 2 test case entries in the Testing Notes section

5. Follow these conventions strictly:
   - **Story IDs:** sequential within the Epic — `STORY-001`, `STORY-002`, etc.
   - **Status:** start as `BACKLOG`
   - **Priority values:** `CRITICAL / HIGH / MEDIUM / LOW`
   - **Story points:** Fibonacci scale — `1 / 2 / 3 / 5 / 8 / 13`
   - **Acceptance criteria format:** `Given [context], when [action], then [outcome]`

6. Save each Story as a separate file in `specs/stories/` using the naming convention:
   ```
   specs/stories/story-[NNN]-[kebab-case-title].md
   ```
   Example: `specs/stories/story-001-user-login-form.md`

7. After saving all stories, output a summary table:

   | Story ID | Title | Priority | Points | INVEST ✓ |
   |----------|-------|----------|--------|----------|
   | STORY-001 | ... | ... | ... | ✓ / ✗ |

   Then ask the user if they want to refine any story or move on to decomposing the next Epic.

## Story Splitting Guidelines

When a story is too large, split it using these strategies (in order of preference):
1. **By workflow step** — split the happy path into sequential steps
2. **By user role** — separate stories for different personas acting on the same feature
3. **By data variation** — one story per major input/output variant
4. **By CRUD operation** — Create, Read, Update, Delete as separate stories when each is non-trivial
5. **By acceptance criterion** — promote a complex AC to its own story

Avoid splitting by technical layer (e.g., "frontend story" vs "backend story") — stories must always deliver user-visible value.

## Quality Checklist

Before saving each Story, verify:
- [ ] All 8 sections from the template are present and populated
- [ ] User story follows exact `As a / I want to / So that` format
- [ ] All acceptance criteria use Given/When/Then structure
- [ ] INVEST checklist is filled in with real justifications (not just checkmarks)
- [ ] Story points are assigned using Fibonacci scale
- [ ] At least 2 test cases are listed in Testing Notes
- [ ] Definition of Done section is present and unmodified
- [ ] No `[PLACEHOLDER]` text remains in the output
- [ ] Parent Epic ID is referenced in the story header
