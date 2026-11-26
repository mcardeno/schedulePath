# Schedule Path — brief (Rev 0, 2026-11-25)

History: Rev 0 first published to GitHub Pages on 2026-11-25. It covers the full project lifecycle: plan, estimate, resource, baseline, track, report, change control, risks and issues, and closeout.

## What it is
A scheduling app with two goals:
1. **Make a plan** quickly and flexibly, then lock it as a baseline or send it to Microsoft Project.
2. **Track actuals** against that plan, with or without Microsoft Project, through to closeout.

It's built for experienced schedulers (standard terms, quick controls) and for newcomers (guided mode explains everything in plain words). It's a separate app from Install Path, which is the what-if board for the lab installation schedule; Schedule Path began as a copy of it.

## How it runs
- One file: `index.html`. No outside libraries: Excel and PDF files are read and written by the page itself. Fonts come from Google Fonts, with system fonts as the fallback offline.
- Published with no project data. You start a new schedule, open a saved .xlsx, import a task list (.xlsx or .csv), or load the made-up Example project. Files are read in the browser and never uploaded. The last session is kept in this browser (localStorage); the Save as file is the real backup.
- `?today=YYYY-MM-DD` in the address overrides today, which is also the status date (for testing or rehearsal).
- Two copies, one source: `index.html` on GitHub Pages, and a private claude.ai artifact (https://claude.ai/artifact/7TcuQeds8sjdmJjXba5RxK) generated from it by `scripts/make_artifact.py`. Both show the same revision label. The label changes only when an update is published to both.
- Look: Penpath style. Mostly monochrome, with each colour keeping one meaning everywhere:
  - **blue:** something you can press or change; filled blue marks the ways to add things
  - **red:** needs attention (critical, over capacity, late, today)
  - **orange:** caution (held back by a link, milestones, open risks ⚠, unsaved changes)
  - **green:** better or done
  - Day and night modes.

## Workflow
1. **Start.** The opening screen shows the two goals.
   - **Make a plan:** New schedule, Import tasks, or Example project.
   - **Track actuals:** Open a saved schedule, or Continue last session.
2. **Plan.**
   - **Item types:** each type is a template of steps, each with a role, hours, people and a wait after it, plus extra fields.
   - **Tasks** are items of a type. Effort is in person-hours; days = hours ÷ (people × hours per day), unless you type them; 0 days makes a milestone.
   - **Groups** can sit inside groups. Predecessors can link tasks and groups; a link to a group means nothing in it starts until it's all done. Waits and link delays are in calendar days.
   - **Calendar:** weekends plus holidays and shutdowns. A shutdown is 3 or more weekdays in a row, and work never lands in one.
   - **Four ways to add tasks**, all filled blue: + Add task (Timeline, Network diagram, Task list), + Add task after selected (diagram), + Paste tasks (Task list) and + Import tasks (header).
   - **Timeline:** drag a bar to move it, or the right end of a step to stretch it. Drag ⋮⋮ to move a row or drop it into a group. The weekly loading chart underneath shares the same dates and can show everyone or one role.
   - **Network diagram:** derived from the same data and editable. It opens at the top level and you drill into groups. Dragging from ○ to a box makes a link. Dashed arrows come from links between tasks inside groups. Critical path toggle.
   - **Task list:** inline editing, with predecessor codes like `T1, T3+2, G2`.
   - **Merge** another schedule (it comes in as a new group, with an ID-clash preview and possible-duplicate flags). **Import a list** with column mapping and up to three group levels.
3. **Estimate.**
   - In a task's details, the ≈ button next to Hours opens a three-point estimate: (best + 4 × likely + worst) ÷ 6. The estimates are saved, and it can apply history.
   - **Estimating history** (Reports): actual against planned hours for finished steps, per item type and step. One click sets the type's default hours from the actual average.
4. **Resource.**
   - Roles have a headcount and hours per day; capacity = headcount × hours per day × working days.
   - **Level loading…** (Timeline) moves work that hasn't started to where the people are free. **Smooth** keeps the finish date and uses spare time only; **Level** fits the people available and may move the finish. It counts day by day, then reports the day-by-day overload before and after. Moved tasks get a Start No Earlier Than date. Undoable.
5. **Baseline and change control.**
   - **Lock baseline…** (Track tab) saves every task step's planned start, finish and hours.
   - **Re-baseline…** needs a reason, and every version is kept with when, why and the finish it had then. "Compare with" picks which version to measure against.
   - The header chip shows Planning, Tracking · Baseline n, or Closed.
6. **Track.**
   - Status date = today. The Track tab lists Late (baseline date passed), In progress, Coming up (look-ahead 2 weeks by default, 4 weeks, everything, or a chosen date) and Done.
   - **Started today**, **Done today**, or **Update…** for actual start, % complete, actual finish, actual hours and a note. Actual dates can't be in the future.
   - Re-forecast: finished steps sit on their actual dates. In-progress steps finish from today with the remaining share of their days. Once tracking has started (a baseline locked or any actual entered), unstarted work can't be planned before today. Successors move with all of this.
   - The Timeline shows done steps filled, in-progress steps part-filled, and a grey baseline line under each task. The figures show Finish against the baseline and Progress (% of hours done against planned by now).
7. **Risks and issues.** A log on its own tab: type, what, the task codes it affects, likelihood and impact (H/M/L), owner, action, open or closed, date raised. Tasks with an open risk or issue show an orange ⚠ on the timeline and diagram.
8. **Report.** The Reports tab has:
   - an S-curve of hours done (actual, forecast, baseline, today)
   - the baselines and change-control table
   - tasks slipped against the baseline, with their latest notes
   - a 2-week look-ahead
   - closeout and lessons learned
   - estimating history

   Download report (PDF) makes a summary with the S-curve, slips with change control and risks, the look-ahead, and closeout with lessons. **Close the project** appears when everything is done.
9. **Microsoft Project** (File ▾ › Microsoft Project export, or on Reports): an .xlsx for Project's import wizard. Tabs: Read Me, Tasks and Calendar.
   - Outline levels follow the groups; a multi-step task is a summary row plus one row per step.
   - Links are finish-to-start, with waits and delays as edays. Constraints are Start No Earlier Than.
   - Actual Start/Finish and % Complete are included.
   - Text1 = the fixed code (e.g. "T3 Install"); Text2 = role; Start1/Finish1 = Schedule Path's dates; Baseline Start/Finish = the compared baseline; Number1 = hours. No resources.
   - Importing actuals back from Project is not built yet (planned, as for Install Path Rev 0.4).

## Guided mode
- **On by default** for a new schedule. Turn it on or off in Settings (Start the guide again is there too), or with Turn off guide on the card.
- **9 steps:** add a task, give it hours, add the next task, link them, group them (optional), check people and calendar, read the result, lock the baseline, record actuals.
- **Matched to your view:** each step gives instructions for the view you're in (Timeline, Network diagram or Task list) and highlights the right control there. On other tabs it offers buttons to go to a view where the step can be done.
- **Plain words** for every field in the add-task box, task details, Track updates, the risk log, levelling and Reports.
- **Codes explained:** T = task, G = group, numbered in the order added; T1+2 = 2 days after T1 finishes. This shows on the Task list, in task and group details, and in the diagram's side panel.

## Header and tabs
- **Header (one line on laptops):** Undo · File ▾ (New, Open, Merge, Microsoft Project export, Download report PDF) · Save as (orange dot = unsaved) · + Import tasks · Item types · Settings (schedule name and start, people by role, calendar, guided mode) · day/night.
- **Tabs:** Timeline · Network diagram · Task list · Track (late count) · Risks & issues (open count) · Reports · Changes.
- **Undo** covers every change. Every change is logged. Ctrl/Cmd+S saves, Ctrl/Cmd+Z undoes, and Delete removes a selected single link in the diagram.

## Save file (.xlsx)
- **Tabs read back:** Read Me, Project, Roles, Types, Steps, Fields, Groups, Items, Item Fields, Item Steps (overrides, actuals, notes, three-point estimates), Links, Calendar, Layout, Baselines, Baseline Dates, Risks, Lessons, Changes.
- **Output only:** Status, Look-ahead, Slips, Closeout, Schedule.

## Not yet / ideas
- Import actuals back from Microsoft Project; linking separate schedule files (merge exists).
- Picking predecessors by name from a list (parked; codes stay, explained in guided mode).
- A "+ Add milestone" button (0-day tasks work today).
- Resources by named person, cost tracking.
