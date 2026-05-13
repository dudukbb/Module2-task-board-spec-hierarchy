![EPAM AI Tech Bootcamp](https://img.shields.io/badge/EPAM-AI%20Tech%20Bootcamp-green)
![Module 2](https://img.shields.io/badge/Module-2-blue)


# Personal Task Board - Specification Hierarchy

## 1. Project Overview 📘

This project is part of the EPAM AI Tech Bootcamp Module 2 lab and focuses on spec-driven development using AI-assisted documentation workflows.

The project demonstrates how a product idea is structured from high-level requirements to actionable implementation slices through:
- PRD documents
- Epics
- User stories
- Reusable templates
- GitHub Copilot prompt files
- Agent guidance via agents.md

This repository focuses on specification hierarchy and AI-assisted planning workflows rather than full application implementation.

## 2. Objectives of the Lab 🎯

- Practice structured product documentation using a specification hierarchy.
- Learn how to decompose product requirements into epics and stories.
- Build reusable templates for repeatable workflow.
- Use GitHub Copilot to accelerate drafting, refinement, and consistency.
- Create a clean handoff-ready spec set for future implementation.

## 3. Specification Hierarchy Explanation 🧩

### PRD
- Defines the product vision, user problem, goals, scope, and measurable outcomes.
- Serves as the main source of truth for planning.

### Epics
- Break down the PRD into major outcome-focused workstreams.
- Group related capabilities into manageable delivery themes.

### User Stories
- Split epics into small, testable, user-centered increments.
- Capture acceptance criteria and technical notes for implementation readiness.

### Prompt Files
- Reusable Copilot prompts to automate and standardize:
  - PRD generation
  - PRD-to-epic decomposition
  - Epic-to-story decomposition

### agents.md
- Defines project-level guidance for AI assistants.
- Ensures consistent structure, naming, and documentation quality.

## 4. Folder Structure 🗂️

```text
Module2/
├── .github/
│   └── prompts/
│       ├── decompose-epics.prompt.md
│       ├── decompose-stories.prompt.md
│       └── generate-prd.prompt.md
├── agents.md
├── lab-guide-ai-as-copilot.md
├── module-02-spec-hierarchy-prd.pdf
├── module-04-architecture-decision-records.pdf
├── A summary of Module- 2 Spec Hierarchy - PRD Creation.docx
└── specs/
    ├── templates/
    │   ├── prd-template.md
    │   ├── epic-template.md
    │   └── story-template.md
    ├── prds/
    │   └── PRD-personal-task-board.md
    ├── epics/
    │   ├── EPIC-1-task-management.md
    │   └── EPIC-2-board-navigation.md
    └── stories/
        ├── STORY-1-create-task.md
        ├── STORY-2-move-task.md
        └── STORY-3-delete-task.md
```

## 5. Technologies and Tools 🛠️

- Documentation: Markdown
- Product context: Personal Task Board (React 18, Vite, TypeScript, localStorage, no backend)
- AI tooling: GitHub Copilot Chat (agent mode)
- Workflow style: Spec-driven planning and decomposition

## 6. AI-Assisted Workflow 🤖

1. Start with project brief/context.
2. Generate a structured PRD using the PRD template.
3. Decompose PRD into epics.
4. Decompose epics into small, testable user stories.
5. Refine documents using templates and consistency checks.

This workflow keeps documentation aligned, reusable, and implementation-ready.

## 7. Deliverables 📦

- Reusable templates:
  - PRD template
  - Epic template
  - Story template
- Copilot prompt files for automated decomposition
- Generated project artifacts:
  - 1 PRD
  - 2 epics
  - 3 user stories
- Project AI assistant configuration in agents.md

## 8. Learning Outcomes 🌱

- Understand and apply PRD -> Epic -> Story hierarchy.
- Write clearer, more testable requirements.
- Use AI prompts to speed up documentation without losing structure.
- Maintain consistency across multiple specification layers.
- Produce professional planning artifacts suitable for team handoff.

## 9. How GitHub Copilot Was Used 💡

GitHub Copilot was used to:
- Draft and refine templates
- Generate PRD content from project context
- Break PRDs into epics and epics into stories
- Improve wording for clarity, testability, and scope control
- Standardize document structure and formatting

Copilot acted as a documentation copilot, while human review ensured correctness and realism.

## 10. Conclusion ✅

This Module 2 project demonstrates a practical, beginner-friendly approach to spec-driven development with AI support. By focusing on documentation quality first, the project creates a strong planning foundation for future implementation work.
