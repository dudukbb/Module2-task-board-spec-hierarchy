---
name: Decompose PRD into Epics
description: Decompose PRD into Epics
---

# Decompose PRD into Epics

<!-- Guidance: Use this prompt to turn a Product Requirements Document into a small set of well-scoped epics. Keep the output aligned to the PRD, avoid overlap, and preserve implementation clarity. -->

## Input

- Read the existing PRD from the workspace.
- If multiple PRDs exist, use the most relevant one for the current task.
- Identify the core product themes, user outcomes, and major delivery slices.

## Task

1. Analyze the PRD and extract the main product objectives.
2. Decompose the PRD into 3-4 epics.
3. For each epic, use the structure from `specs/templates/epic-template.md`.
4. Keep epics independent, meaningful, and sized for iterative delivery.
5. Avoid duplicating scope across epics.
6. Save each epic as a separate markdown file under `specs/epics/`.

## Output Requirements

- Create 3-4 epic files in `specs/epics/`.
- Use clear, professional epic titles.
- Include concise descriptions, primary persona, success criteria, scope/complexity, dependencies, and user story placeholders.
- Keep the epics directly traceable to the PRD.

## Suggested Process

<!-- Guidance: Review the PRD first, then map product needs into delivery slices. Use the template consistently for every epic. -->

- Identify the primary user journey(s).
- Group related requirements into a single epic when they deliver one cohesive outcome.
- Split large, unrelated outcomes into separate epics.
- Confirm the final set covers the PRD without leaving major gaps.

## Example Output Pattern

- `specs/epics/01-[epic-name].md`
- `specs/epics/02-[epic-name].md`
- `specs/epics/03-[epic-name].md`

## Notes

<!-- Guidance: If the PRD is incomplete or ambiguous, note assumptions briefly before generating the epics. -->

[ASSUMPTIONS OR FOLLOW-UP NOTES HERE]
