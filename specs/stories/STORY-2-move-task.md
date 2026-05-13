# User Story

## Story ID

STORY-2

## Story Title

Move Task Between Columns

## Epic Reference

EPIC-1 Task Management

## User Story

As a solo developer,
I want to move tasks between To Do, In Progress, and Done using drag and drop,
so that I can keep task status accurate with minimal effort.

## Acceptance Criteria

- [ ] Given a task in any column, when I drag and drop it into another column, then the task appears in the target column.
- [ ] Given a task is moved, when the drop action completes, then the task status is updated to match the target column.
- [ ] Given a task move is completed, when the board state is saved, then updated task data is written to localStorage.
- [ ] Given I refresh the page after moving a task, when the board reloads, then the task remains in its moved column.

## Technical Notes

- Use drag-start and drop handlers to update task status in board state.
- Persist board state to localStorage immediately after a successful drop.
- Keep move logic limited to status change (no backend calls).

## Estimation

3 story points

---
