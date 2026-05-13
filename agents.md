# Personal Task Board - agents.md

## Project Overview

- Personal Task Board is a lightweight task management app for individual developers.
- The app supports simple Kanban-style tracking for personal project work.
- Data persistence is client-side only using localStorage.
- No backend services, APIs, or database infrastructure are required.

## Tech Stack

- React 18
- Vite
- TypeScript
- Browser localStorage for persistence
- No backend

## Folder Structure

- src/: Application source code
- src/components/: Reusable UI components
- src/App.tsx: Main app composition
- src/main.tsx: Application bootstrap
- src/index.css: Global styles
- src/types.ts: Shared types and interfaces
- specs/: Product and planning documents

## Specification Structure

- specs/templates/: Reusable templates (PRD, epic, story)
- specs/prds/: Product Requirements Documents
- specs/epics/: Epic definitions
- specs/stories/: User stories and delivery slices

## Naming Conventions

- Use PascalCase for React components and component file names.
- Use camelCase for variables, functions, hooks, and utility helpers.
- Use descriptive names aligned with task-board concepts (task, column, status, board).
- Keep file names consistent with exported symbols where practical.

## Coding Standards

- Prefer functional React components with hooks.
- Keep components focused and avoid unnecessary abstraction.
- Use explicit TypeScript types for props, task models, and persisted data.
- Preserve lightweight architecture; do not introduce backend assumptions.
- Keep UI behavior predictable and simple for quick daily use.

## AI Assistant Instructions

- Make the smallest safe change that satisfies the request.
- Prioritize clarity, maintainability, and type safety.
- Follow existing project patterns before introducing new ones.
- Do not add backend code, external storage, or server-side dependencies unless explicitly requested.
- When changing task data structures, update related types, components, and localStorage logic together.
- Keep specs synchronized with functional changes that impact scope or behavior.
