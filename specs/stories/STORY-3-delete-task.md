# User Story

## Story ID

STORY-3

## Story Title

Delete Task

## Epic Reference

EPIC-1 Task Management

## User Story

As a solo developer,
I want to delete completed or unnecessary tasks,
so that my board stays clean and focused on active work.

## Acceptance Criteria

- [ ] Given a task exists on the board, when I choose delete, then I am prompted to confirm the action.
- [ ] Given the confirmation prompt is shown, when I cancel, then the task remains unchanged on the board.
- [ ] Given the confirmation prompt is shown, when I confirm delete, then the task is removed from the board immediately.
- [ ] Given a task was deleted, when the board state is saved, then localStorage is updated to remove that task.
- [ ] Given I refresh the page after confirming delete, when the board reloads, then the deleted task is not restored.

## Technical Notes

- Implement delete action at task-card level with a confirmation dialog (native confirm or modal).
- Remove task by unique task ID from in-memory board state.
- Persist updated board state to localStorage immediately after successful deletion.

## Estimation

2 story points

---
