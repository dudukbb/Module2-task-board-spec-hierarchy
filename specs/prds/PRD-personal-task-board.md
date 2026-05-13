# Product Requirements Document (PRD)

## Project Overview

**Project Name:** Personal Task Board

**Summary:** Personal Task Board is a lightweight Kanban-style task management application for solo developers. It provides a fast, simple interface to capture tasks, move work across status columns, and maintain progress with minimal setup.

**Business Context:** Solo developers often find enterprise project tools too complex for personal workflows. This project focuses on a low-friction experience that supports daily productivity without backend infrastructure.

## Problem Statement

Solo developers managing two to three projects need a fast way to organize tasks and track progress. Existing heavy tools introduce unnecessary overhead, while ad hoc notes are hard to maintain and easy to lose.

## Goals

- Enable users to create and organize tasks in under 10 seconds per task.
- Reduce manual task tracking friction through drag-and-drop and keyboard-first interactions.
- Preserve task board state reliably between sessions using localStorage.
- Keep the application simple and maintainable with a frontend-only architecture.

## Target Users

### User Group 1: Solo Developers

- **Profile:** Individual developers managing personal or freelance projects.
- **Needs:** Quick task capture, clear visual status, and low maintenance overhead.
- **Pain Points:** Too much complexity in enterprise tools and fragmented tracking methods.

### User Group 2: Side-Project Builders

- **Profile:** Developers balancing a primary job and personal projects.
- **Needs:** Fast daily planning and progress updates with minimal context switching.
- **Pain Points:** Losing track of in-progress work across multiple projects.

## Main Features

- Three-column Kanban board: To Do, In Progress, Done.
- Drag-and-drop task movement between columns.
- Keyboard shortcuts for core board actions.
- Persistent task storage in localStorage.

## Functional Requirements

- FR1: The system shall display three default columns named To Do, In Progress, and Done.
- FR2: The system shall allow users to create a task with a required title and optional description.
- FR3: The system shall allow users to move tasks between columns via drag and drop.
- FR4: The system shall save task data and column state to localStorage after create, edit, delete, or move operations.
- FR5: The system shall restore the latest saved board state from localStorage on application load.
- FR6: The system shall support keyboard shortcuts for at least creating a task, opening task edit, and moving focus between columns.
- FR7: The system shall allow users to edit and delete existing tasks.

## Non-Functional Requirements

- NFR1: Initial board render should complete within 2 seconds on a standard modern laptop browser.
- NFR2: Task operations (create, move, edit, delete) should reflect in the UI within 100 ms under normal usage.
- NFR3: The interface should be keyboard-accessible for core actions and focus navigation.
- NFR4: The application should run entirely in the browser with no backend dependency.
- NFR5: The codebase should follow TypeScript typing for task models and component props.

## Success Metrics

- 95% of task changes are successfully restored after browser refresh.
- Users can move a task from To Do to Done in fewer than 5 interactions.
- At least 80% of test users report the app is simpler than their current personal tracking approach.
- Daily active usage remains consistent for users managing two or more projects over a two-week pilot.

## Scope

### In Scope

- React 18 + Vite + TypeScript frontend application.
- Kanban board with To Do, In Progress, Done columns.
- Task create, edit, delete, and move workflows.
- Drag-and-drop behavior and keyboard shortcuts.
- localStorage persistence and restore behavior.

### Out of Scope

- Backend APIs, databases, or authentication.
- Multi-user collaboration or real-time sync.
- Cloud synchronization across devices.
- Advanced reporting, analytics dashboards, or notifications.
