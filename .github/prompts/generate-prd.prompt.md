---
description: "Generate a PRD from project brief"
mode: "agent"
---

# Generate PRD

Use this prompt to create a complete Product Requirements Document from a project brief.

## Instructions

1. Read the PRD template in `specs/templates/prd-template.md` and follow its structure.
2. Analyze the project brief and extract key product context.
3. Generate a complete PRD with clear, concise, and actionable content.
4. Ensure the PRD includes:
	- Goals
	- Target users
	- Main features
	- Functional and non-functional requirements
	- Success metrics
5. Save the generated PRD in `specs/prds/` with a clear file name such as `prd-<project-name>.md`.

## Output Expectations

- Use professional markdown formatting.
- Keep the PRD concise but specific.
- Prefer measurable statements over vague wording.
- Align all sections with the source brief.

## Quality Checklist

- Follows `specs/templates/prd-template.md`
- Includes goals, users, features, requirements, and success metrics
- Uses realistic and testable requirements
- Defines scope clearly (in scope / out of scope)
- Saves output to `specs/prds/`
