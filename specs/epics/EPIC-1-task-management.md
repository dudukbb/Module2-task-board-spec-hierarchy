# Epic Template

## 1. Epic Title

Task Management

## 2. Description

Deliver the core task lifecycle for Personal Task Board so users can create, update, move, and delete tasks quickly. This epic establishes the primary workflow that enables solo developers to manage day-to-day work across To Do, In Progress, and Done columns.

## 3. Primary Persona

Solo Developer

- **Role:** Individual developer managing 2-3 personal or freelance projects
- **Needs:** Fast task capture, quick status updates, and simple board maintenance
- **Pain Points:** Heavy tools create overhead; manual notes are hard to keep consistent

## 4. Success Criteria

- Users can create a new task and see it on the board in under 10 seconds.
- Users can move a task between columns with drag and drop and see the updated status immediately.
- Users can edit and delete tasks without breaking board layout or task order.
- Task updates (create, edit, move, delete) persist reliably via localStorage after page refresh.

## 5. Scope / Complexity

Medium complexity. The epic includes complete CRUD behavior for tasks plus drag-and-drop movement across board columns and local persistence. Complexity is mainly in interaction consistency, state updates, and preserving a smooth user experience while keeping implementation frontend-only.

## 6. Dependencies

- Existing React 18 + Vite + TypeScript project structure
- Shared task type definitions and board state model
- localStorage utility or persistence logic for save/restore behavior
- Drag-and-drop interaction library or native implementation approach

## 7. User Stories Placeholder

- As a solo developer, I want to create a task so that I can capture work items quickly.
- As a solo developer, I want to edit a task so that I can keep details accurate as work changes.
- As a solo developer, I want to move a task between columns so that I can reflect progress visually.
- As a solo developer, I want to delete obsolete tasks so that my board stays focused.

---
