# Changelog

## 2026-12-21
- Client requests page: clients (name, project, phone with Call link) and their requests (details, next step, owner, date, status Open / Waiting on client / In progress / Done), search.
- Meetings, Shared copy tab: Email agenda (subject "Agenda meeting <date>", shared titles only, no greeting) and Email decisions and actions (shared items with a decision or actions) open a prefilled email draft. Recipient set per meeting under Edit details.
- index.html synced with the live page first (Departments grid, documents, priorities from 19 Dec were missing in the repo).

## 2026-12-07
- Departments: actions get a priority (Now, Next, Later) shown as a badge, editable in the panel, sorted first; chips show how many are Now; "Now only" filter.

## 2026-12-05
- Tasks page: each task shows Open notes (or + Notes) to open its linked note, same as the Today page.
- Departments page: open actions per department (problems seen and fixes to make), with department chips and counts, status To check / Planned / In progress / Done, Make task, and Move to Ideas. Ideas get Move to Departments. Ideas and actions share one list component.

## 2026-12-04
- Notes page: raw notes per meeting or conversation (title, department, free text with autosave, To file / Filed). "+ Notes" on each Today task opens a note linked to it. Filing into Handbook, questions, tasks and ideas is done by Claude on request.
- Today page: tasks due today grouped (Sit down with people, Collect, Close the day, Other) with ticks, progress bar, overdue rolled in, quick add. Overview Tasks card replaced by a Today card. Tasks gain optional `g` (group).
- Ideas page: park improvements by department (status idea/planned/in progress/done, note, edit inline, Make task). Added HR and admin as a department option.
- Meetings: "Add agenda title" button; question dropdown replaced by a searchable picker (timing chips, status shown) for linking a question and for "Add from questions". Questions page: grouped by timing with counts, search box.
- Split the hub into pages with a top nav: Overview (headline figures, next meeting, week 1 questions, open tasks and next target, readiness bars, Handbook links), Readiness, Questions, Tasks, Meetings. Links between pages (question to meeting, task to meeting) switch page. Tooltips no longer cause sideways scroll on phones.
- Meetings redesign: compact header with Edit details, three tabs (Agenda, Notes and actions, Shared copy), items fold open one at a time with status badges, carry forward moved to the Notes tab footer.
- Moved into this repo. State at move: department readiness grid, open questions (status, timing, answers, apply-answers flag), targets and tasks (department, urgency, due), meetings (agenda, internal prep, shareable copy, notes, decisions, actions to tasks, carry forward skipping weekends), question-to-meeting links, links into the Handbook.
