# Todo App Design

**Date:** 2026-04-06
**Status:** Approved

## Overview

A personal productivity todo app that runs in the browser as a single `index.html` file. No build step, no dependencies, no persistence — state lives in memory only.

## Architecture

Single `index.html` containing all HTML, CSS, and JavaScript. State is a plain JS array. A `render()` function re-renders the task list on every state change.

## Data Model

```js
{ id: number, text: string, completed: boolean }
```

State is an in-memory array of these objects.

## UI Components

- **Input area** — text field + "Add" button. Submits on Enter or button click.
- **Task list** — renders each task with its text, a checkbox to mark complete, and a delete button.
- **Empty state** — short message shown when the task list is empty.

## Interactions

- Add: appends a new task object to the array, clears the input
- Complete: toggles `completed` flag on the task (strikethrough + dimmed text)
- Delete: filters the task out of the array
- All changes trigger a full re-render

## Styling

- Dark background (`#1a1a2e`), soft off-white text
- Accent color for interactive elements
- Completed tasks: strikethrough + reduced opacity
- Designed hover and focus states on all interactive elements
- No external CSS libraries

## Constraints

- In-memory only — state resets on page refresh
- No categories, priorities, due dates, or filtering
- Personal use only
