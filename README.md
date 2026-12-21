# Cypex Ops Hub: source

Published page: https://claude.ai/artifact/K6ddL9gRBZRc49PoYKkULq (claude.ai Artifact, capabilities: db, user)
Content lives in the Cypex Operations Handbook (Claude Doc): https://claude.ai/artifact/1SFK4Sj7QA2BJf2p8NoKHg

`index.html` is the whole page: HTML, CSS and one script. Publishing wraps it in a document skeleton.

## Data (artifact db, collections)
- `sections`: id `<dept>__<0-6>`, `{s}` 0 empty, 1 drafted, 2 confirmed. Depts: sales, projects, operations, logistics, factory, aftersales.
- `questions`: q01..q25 `{n, t, tab, s (0 open/1 asked/2 answered), p (0 week 1/1 first month/2 later), a, by, at, applied}`.
- `tasks`: `{t, kind task|target, dept, u (0 urgent/1 high/2 normal), due YYYY-MM-DD, done, at, mid?, iid?}`.
- `meetings`: `{title, with, date, status (0 planned/1 held), type meeting|review, prev?, closed?, email?}`. `email` = recipient for the Email agenda / Email decisions and actions buttons (mailto drafts; shared items only).
- `clients`: `{name, project, phone, at}`. `requests`: `{cid, t, note, next, owner, date, s 0 open/1 waiting on client/2 in progress/3 done, at}`. Client requests page.
- `agenda`: `{mid, n, title (shared wording), share, prep (internal), notes, decision, qid, done, carried, from}`.
- `tasks.g` (optional): meet | collect | close, the group on the Today page.
- `notes`: `{title, dept, text, tid (task id, optional), filed, at}`. Routine "file notes": read notes where filed is false, sort each fact into the Handbook (tagged [Confirmed], source = note), questions (answers or new ones), tasks and ideas, flag conflicts, then set filed=true.
- `ideas`: `{t, dept (adds hr = HR and admin), note, s 0 idea/1 planned/2 in progress/3 done, at, task}`. "Make task" creates a task with `idea` set and stores its id in `task`.
- `actions`: `{t, dept, note, s 0 to check/1 planned/2 in progress/3 done, at, task}`. Department actions (problems and fixes), shown on the Departments page. Optional `p` priority 0 now/1 next/2 later (default 1). Same shape as ideas; "Make task" sets `action` on the task. Ideas are improvement initiatives; anything that needs fixing in a department is an action.

## Routines
- "Apply answers": questions with `a` set and `applied` false get written into the Handbook, then `applied` = true.
- Carry forward: new meeting +7 days (weekends move to Monday) holding unresolved items.
