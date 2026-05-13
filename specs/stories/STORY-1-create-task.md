# User Story

## Story ID

STORY-1

## Story Title

Create Task

## Epic Reference

EPIC-1 Task Management

## User Story

As a solo developer,
I want to create a new task from the board,
so that I can quickly capture work items before I forget them.

## Acceptance Criteria

- [ ] Given I am on the board, when I submit a task with a valid title, then a new task appears in the To Do column.
- [ ] Given I try to create a task with an empty title, when I submit, then the task is not created and I see a validation message.
- [ ] Given I create a task with title and optional description, when creation succeeds, then the task data is saved to localStorage.
- [ ] Given I refresh the page after creating a task, when the board reloads, then the created task is still visible.

## Technical Notes

- Add a task creation form/modal with required title and optional description fields.
- Default new task status to To Do.
- Persist updated task list to localStorage immediately after successful creation.

## Estimation

2 story points

---
