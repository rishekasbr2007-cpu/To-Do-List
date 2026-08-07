# The Ledger

A daily task journal — a single-page to-do list application that runs entirely in the browser.

## Overview

**The Ledger** is a self-contained web app for managing tasks across multiple lists. Data is saved automatically to the browser’s local storage. No server, account, or installation is required.

## How to Run

Open `ledger.html` in any modern web browser.

## Technology

- Single HTML file (`ledger.html`) with embedded CSS and JavaScript
- Google Fonts: Newsreader, Manrope, Space Mono
- Data stored in `localStorage` under:
  - `ledger.tasks.v2` — tasks
  - `ledger.lists.v2` — lists
  - `ledger.theme.v1` — light/dark theme
  - `ledger.settings.v1` — app settings

## Features

### Task Management

- Add tasks with title, notes, priority (low, medium, high), due date, tags, and recurrence (daily, weekly, monthly)
- Quick-add syntax in the title field:
  - `#tag` — add a tag
  - `!high`, `!medium`, `!low` — set priority
  - `due:YYYY-MM-DD` — set due date
  - `~daily`, `~weekly`, `~monthly` — set recurrence
  - `today` or `tomorrow` — set due date
- Bulk add multiple tasks (comma- or newline-separated)
- Edit, delete, pin, duplicate, and complete tasks
- Subtasks with progress tracking
- Snooze due dates by one day (click the due badge)

### Lists

- Default lists: **Personal** and **Work**
- Create custom lists with a name and color
- View all tasks or filter by a single list
- Delete lists and move or purge their tasks

### Organization

- Search tasks by title, notes, or tags
- Filter by status (all, pending, completed), tag, and priority
- Sort by manual order, newest first, due date, priority, or title A–Z
- Drag-and-drop reordering (manual sort mode only)
- Pin tasks to keep them at the top

### Views and Modes

- **Focus mode** — shows the top three most urgent pending tasks (overdue first, then by priority and due date)
- **Select mode** — bulk complete, delete, or move selected tasks
- **Command palette** — `Ctrl/Cmd + K` for quick actions

### Statistics

- Counts for total entries, pending, completed, overdue, and day streak
- Completion progress bar
- 7-day bar chart of completed tasks

### Recurring Tasks

- Daily, weekly, or monthly recurrence
- Automatic rollover when a due date passes
- History tracking with heatmap (daily) or list view (weekly/monthly)

### Settings

- Light and dark theme (respects system preference on first visit)
- Due-today browser notifications (optional)
- Export and import data as a `.json` backup file

### Keyboard Shortcuts

- `Enter` — add a task from the title field
- `Ctrl/Cmd + K` — open command palette
- `Escape` — close modals or cancel editing

## Data Backup

Use **Settings → Export** to download a JSON backup (`ledger-backup-YYYY-MM-DD.json`). Use **Import** to restore tasks and lists from a backup file.
