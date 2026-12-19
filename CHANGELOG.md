# Changelog

## 2026-12-19
- Notes page: the To file / Filed badge on each row is a button that toggles it; × on each row deletes the note (click twice to confirm).
- Meetings page cleanup: one row per person (meetings linked by follow-up or the same name are grouped), sections Upcoming and Held, no decision yet; a planned meeting whose date has passed is flagged Past date. A person bar above the meeting switches between their meetings and has Close case / Reopen; closed cases are hidden behind Show closed. Closed meetings are left out of the Overview next meeting and the question picker. Meetings gain `closed`, `closedAt`.
- Departments page redesign: a card per department with counts (documents, open tasks with overdue, actions with Now, ideas). Opening one shows tabs Documents, Open tasks (add a task for that department), Actions and Ideas (both editable in place), with chips to switch department.
- Department "ops" on stored records now reads as Operations (it showed as General before).
- Departments: document cards per department (policies, SOPs) above the actions, from the new `docs` collection; a department chip shows when it has documents. First entries: Employee Code of Conduct (HR and admin), Operations Manual (Operations).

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
