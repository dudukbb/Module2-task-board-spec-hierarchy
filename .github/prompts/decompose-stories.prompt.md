---
name: Break Epic into User Stories
description: Break Epic into User Stories
---

# Break Epic into User Stories

<!-- Guidance: Use this prompt to turn a single epic into a small, well-structured set of user stories. Keep stories independent, INVEST-aligned, and sized for iterative delivery. -->

## Input

- Read the existing epic from the workspace.
- If multiple epics exist, use the most relevant one for the current task.
- Identify the epic goal, primary persona, dependencies, and expected outcomes.

## Task

1. Analyze the epic and extract the core user outcomes.
2. Generate 5-7 user stories from the epic.
3. For each story, use the structure from `specs/templates/story-template.md`.
4. Make sure each story follows INVEST principles.
5. Keep stories small, testable, and logically independent.
6. Save each story as a separate markdown file under `specs/stories/`.

## Output Requirements

- Create 5-7 story files in `specs/stories/`.
- Use clear story titles and unique story IDs.
- Include the user story format, acceptance criteria, technical notes, estimation, and INVEST checklist.
- Keep each story directly traceable to the epic.

## Suggested Process

<!-- Guidance: Review the epic first, then split it into the smallest meaningful delivery slices. Preserve the epic intent while avoiding overlap between stories. -->

- Identify the primary workflow and supporting flows.
- Group only tightly related behavior into a single story.
- Split larger or risky behavior into separate stories where needed.
- Verify the final story set covers the epic without gaps.

## Example Output Pattern

- `specs/stories/01-[story-name].md`
- `specs/stories/02-[story-name].md`
- `specs/stories/03-[story-name].md`

## Notes

<!-- Guidance: If the epic is ambiguous or incomplete, document assumptions before generating the stories. -->

[ASSUMPTIONS OR FOLLOW-UP NOTES HERE]
