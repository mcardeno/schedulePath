# Schedule Path — brief (Rev 0.3, 2026-11-28)

History: Rev 0.3 (2026-11-28) adds the one input workbook, system names, the After integration order and the Shortest path tab (Alternatives A and B against the current plan, from an interface list and a higher assembly list), the Available from column, and the business profile with its setup wizard. Rev 0.2 (2026-11-26) opens Install Path files, adds the two Microsoft Project export modes, quick updates from the timeline drop-down, moving a step back, % complete only once a step has started, and jumps between the timeline and the task list. Rev 0.1 (2026-11-26) adds optional roles, a role picker on each step, predecessors picked by name, a + Add milestone button, a movable/minimisable guide, a % box on Track rows, the actual-effort question on Done, and the Microsoft Project import and actuals-only update export (kept in step with Install Path Rev 0.4). Rev 0 files open unchanged. Rev 0 first published to GitHub Pages on 2026-11-25. It covers the full project lifecycle: plan, estimate, resource, baseline, track, report, change control, risks and issues, and closeout.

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
   - **Track actuals:** Open a saved schedule (or an Install Path file), or Continue last session.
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
   - Two modes since Rev 0.2; see the Rev 0.2 section.

## Guided mode
- **On by default** for a new schedule. Turn it on or off in Settings (Start the guide again is there too), or with Turn off guide on the card.
- **9 steps:** add a task, give it hours, add the next task, link them, group them (optional), check people and calendar, read the result, lock the baseline, record actuals.
- **Matched to your view:** each step gives instructions for the view you're in (Timeline, Network diagram or Task list) and highlights the right control there. On other tabs it offers buttons to go to a view where the step can be done.
- **Plain words** for every field in the add-task box, task details, Track updates, the risk log, levelling and Reports.
- **Codes explained:** T = task, G = group, numbered in the order added; T1+2 = 2 days after T1 finishes. This shows on the Task list, in task and group details, and in the diagram's side panel.

## Header and tabs
- **Header (one line on laptops):** Undo · File ▾ (New, Open, Merge, Microsoft Project export, Download report PDF) · Save as (orange dot = unsaved) · + Import tasks · Item types · Settings (schedule name and start, people by role, calendar, guided mode) · day/night.
- **Tabs:** Timeline · Network diagram · Task list · Track (late count) · Risks & issues (open count) · Shortest path · Reports · Changes.
- **Undo** covers every change. Every change is logged. Ctrl/Cmd+S saves, Ctrl/Cmd+Z undoes, and Delete removes a selected single link in the diagram.

## Save file (.xlsx)
- **Tabs read back:** Read Me, Project, Roles, Types, Steps, Fields, Groups, Items (with Available from), Item Fields, Item Steps (overrides, actuals, notes, three-point estimates, date basis, floor date), Links, Calendar, Layout, Baselines, Baseline Dates, Risks, Lessons, Higher Assemblies, Interfaces (with After), System Names, Teams, Shortest Path Settings, Terms, Changes.
- **Output only:** Status, Look-ahead, Slips, Closeout, Schedule.

## Rev 0.4 (2026-11-29)
- **Deadlines:** the Shortest path setting "End milestone" is split into optional **Installation deadline** (checked against the last installation) and **Project end** (checked against the finish, last test). Blank = just the earliest finish. Cards show days early or late and interfaces tested by the project end; the technicians table shows "Installed by the deadline?" and "Meets the project end?"; the curve marks both dates. Files saved with "End milestone" open with it as Project end. Input workbook Settings: "Installation deadline", "Project end" ("End milestone" still reads as Project end).
- **Readiness list** (Shortest path tab and the load review): each input workbook tab marked Already have / Required / Optional, with what it's for and whether the workbook has it.
- **Pre-filled template (missing tabs):** with a schedule open, "Input workbook template" gives only the tabs it is missing, pre-filled (systems from the schedule, racks and consoles listed on Higher Assemblies).
- **Differences review** when loading an input workbook into an open schedule: errors, readiness, what gets added, and every difference (part hours, system names, item names, part numbers, crews, settings, whole Higher Assemblies / Interfaces / Teams lists) as old vs new with Keep / Take new per row, Keep all existing / Take all new. Blank settings are filled in automatically. Statuses and actual dates always stay. "New project instead…" is offered. Undoable.
- **Check Project import** (File menu and Reports): the same as Install Path Rev 0.8. Project XML vs the export file (default) or Schedule Path's current plan, matched on Text1; import problems / edits made in Project / expected changes / changed in Schedule Path since / check (finish more than 10 working days from Schedule Path's finish). Verdict on screen; workbook with Verdict, Problems (Fixed column) and Expected changes tabs. Reports only.
- **Read back from Project** (replaces "Import from Microsoft Project…"): Project XML or Excel with Text1; each change as Schedule Path vs Project with Keep / Take per row, Keep all / Take all. Undoable.

## Rev 0.3 (2026-11-28)
**Goal:** answer “what is the optimum setup?”: the installation order that gets every interface integrated and tested soonest with the people available. Integration justifies the order; installation sets the limits. It supplements Microsoft Project: Project stays the business master and the source of official S-curves and metrics.

- **Shortest path tab** (new, between Risks & issues and Reports). Five input cards, then **Find the shortest path**:
  1. **Installation list:** the schedule’s items with work (hours, status, actuals). The system comes from an item field named SWBS or System, else the item code’s leading number (420.01-E0001 → 42001), else its group. Items still to install with no system can only fill gaps.
  2. **Higher assembly list** (upload .xlsx/.csv, template provided): one row per tag inside, with the higher assembly’s tag and the tag inside it. A higher assembly is one job with its own hours; its contents add no hours and only tell which systems it serves. A system counts as installed once its own items and every higher assembly holding its equipment are installed.
  3. **Interface list** (upload, template): System A, System B, Team. The number before “ - ” is what matters (dots ignored). Pairs listed both ways count once. The older four-column list (crew, crew available from, system A, system B) also works and sets team start dates. Each interface = integration, then the official test, by its team, once both systems are installed.
  4. **Teams and people:** technicians installing (default = the technician role’s headcount); crew per installation (1); per interface 1 technician + 2 engineers; per team its engineers, technicians, available from date and hours budget (blank = profile default). A team runs as many interfaces at once as its people allow.
  5. **Settings:** hubs = top % (20), hours per interface when there’s no budget (40), integration share (60%), end milestone, search effort, and “allow pausing work in progress”.
  - Every upload is checked first, listing problems such as unknown tags or unreadable numbers before anything changes. One undoable change.
- **How it works.** All three options run through the same day-by-day simulation (working days, holidays, technician limit, team limits):
  - **Availability:** Available from, fixed deliveries, and for items not yet requested, today (or the restart) + request lead + receipt buffer.
  - **Installation length:** remaining hours ÷ (hours per day × crew).
  - **Alternative A (full method):** whenever a technician is free, it picks the available item worth most for its hours: the sum over interfaces it feeds of 1 ÷ their remaining unlock hours, weighted by the owning team’s workload. Three weightings are tried, plus B’s order and the current order as starting points. Then it tries swaps (search effort: 100/300/1,000) and keeps any that finish sooner, or finish the same with more tests done earlier.
  - **Alternative B (hubs first, in waves):** hubs = top % of systems by interface count = wave 1; their partners = wave 2; and so on outward. Items take the earliest wave of the systems they serve (ties: more interfaces first). Hours set the dates, not the order.
  - **Current plan:** the order of the current planned starts. In a fresh project it is the order as listed.
  - **Floor (best possible):** the latest of (a) the longest chain with unlimited people, (b) technician hours ÷ technicians, and (c) each team’s interface time ÷ its parallel capacity.
- **Results** (what-ifs until applied):
  - A ranked line, with the A-vs-B verdict: within the “small gap” (5 working days), B’s simple story holds.
  - A card per option: finish (last test), last installation, first interface start, half the interfaces tested, tested by the end milestone, working days above the floor, and pros/cons with live numbers.
  - A chart of interfaces tested over time.
  - **How many technicians?** A with 4…10, extra people delayed by ramp-up: 2 weeks at 50% ≈ 5 working days late.
  - The assumptions list, the installation order for A, B or current with a reason per item, and an interface table (ready and tested dates per option).
- **Apply this order…** (A or B): each remaining item’s installation step gets a start-no-earlier-than date at its what-if start and a length from its hours. One undoable change.
- **Downloads:** results Excel (Summary, Assumptions, Order A/B/Current, Interfaces, Technicians) and a 2-page summary PDF (comparison with pros/cons and assumptions; A’s first 30 items with reasons).
- **Available from** column on the Task list (blank = available now). Bulk upload of tag + date on the Shortest path tab. The schedule never starts an item before it.
- **One input workbook** (added before publishing Rev 0.3). One .xlsx file, tabs matched ignoring case, extra columns ignored. The whole file is checked first and every problem is listed before anything loads. Tabs:
  - **Systems** (first): System number, System name. Optional when the schedule already has names.
  - **Items:** Tag, Name, System, Part number, plus optional Available from, Crew, Status, Actual start, Actual finish and % complete.
  - **Parts:** Part number, Hours. Every item with that part takes those hours; there is no per-item override.
  - **Higher Assemblies, Interfaces** (System A, System B, Team, After), **Teams, Settings** (Project name, Project start, Technicians, Hours a day, Crew per installation, Technicians per interface, Engineers per interface, Hours per interface, Integration share %, Hub %, End milestone, Default After) and **Calendar**.
  - **Open** (start screen or File ▾) recognises an input workbook and makes a **new project**: one group per system, an Install type with System and Part number fields, the technician and engineer roles, holidays and shutdown from the business profile, and the Shortest path inputs filled in.
  - **Load input workbook…** (Shortest path tab) adds it to the open schedule. Statuses and actual dates are never changed. From Items, only new items and missing Available from dates are taken. One undoable change.
  - **Input workbook template** downloads every tab with an example row and a Read Me tab of instructions.
- **System names:** the Systems tab names every system in results and reports (saved as a System Names tab). Without it, names come from the schedule’s own data.
- **Integration order (After):** optional After column on Interfaces. Leave it blank to start as soon as both systems are installed.
  - `431.10 / 428.04` = wait for that integration; separate several with semicolons; either order matches.
  - `431.10 / all` = wait for every integration involving 431.10.
  - Settings › **Default After** applies to every interface with a blank After; 431.10’s own interfaces don’t wait on themselves.
  - Wait = the other integration step is finished, not its official test.
  - Pairs not on the Interfaces tab, and loops, are listed as problems; loops are ignored.
  - The simulation, the floor, the assumptions and the interface table (“Waits for”) all use it.
  - Tested: every After wait was respected in A, B and the current plan, including 65 waits from a Default After.
- **Business profile and setup wizard** (Settings › Business profile…, or from the Shortest path tab). Five steps:
  1. **Words:** Tag, System, Higher assembly, Interface, Technician, Engineer, and the phases Install / Integrate / Test.
  2. **People and crews:** 4 technicians at 8 h; 4 teams of 2 engineers + 2 technicians; crews; most people on one task 4; ramp-up 2 weeks at 50%.
  3. **Calendar:** BC statutory + Boxing Day + Easter Monday; shutdown Dec 21, 2026 – Jan 8, 2027.
  4. **Lead times and review:** 14 / 7; review 7 days after install, not before May 3, 2027, 1 day.
  5. **Hubs and Project columns:** hubs 20%; Project spare columns Text3 = phase, Text4 = team, Text5 = system.

  Values marked Assumed are listed in every result until the profile is accepted. The profile is kept in this browser. New schedule offers “Use my business profile” (roles, holidays, shutdown, words). Terms are saved with the project (Terms tab) and used on the Shortest path tab and its reports.
- **Microsoft Project export:** Text3–Text5 follow the profile’s column map (phase, team, system). Text1 (code) and Text2 (role) are unchanged.
- **Tested** on the Install Path data with made-up lists (70 interfaces, 10 higher assemblies): the run takes about 1 s; A finished Oct 26, 2027, B Nov 9, and the current order Oct 28; 5 technicians would bring it to Aug 26. Apply + Undo, save/reopen, and Rev 0.2 opening a Rev 0.3 file all pass. Rev 0.2 tests and the Project export comparison still pass (249 of 249 install rows).
- **Not yet:** interfaces as tasks in the schedule (and in the Project export), engineers shared across teams, crews larger than the default on big jobs, test-to-test links, ramp-up beyond the extra-technician delay, and the terms throughout the rest of the app.

## Rev 0.2 (2026-11-26)
- **Open an Install Path file.** Open (start screen, File ▾ › Open or drag and drop) recognises an Install Path data or saved file (tabs Settings, Milestones, Rows, Tags, Parts) and turns it into a new schedule. The Install Path file isn’t changed.
  - Each row becomes a group (row comments kept as group notes). Each tag becomes a task whose code is its tag number, with the four steps **Request, Receive, Install, Engineer Reviewed**. Tags installed before the plan with no row go into “<SWBS> · installed before the plan” groups. A Milestones group holds MS-NAV, MS-FDCR (and any others) on their dates plus MS-REVIEW (review team available).
  - Item types: “Install tag” (receipt still to plan: Request, wait 14 days, Receive, wait 7 days, Install), “Install tag (receipt date known)” (receive → install with no buffer, as Install Path does for actual, forecast or after-request receipts), and “Install tag (factory)” (no Request; linked from its delivery milestone). Install → review wait is 6 days, because Schedule Path counts waits from the day after a finish; this gives Install Path’s “7 days after”.
  - Role “Technicians” (headcount and hours per day from Install Path). Install hours come from the part number. Install steps keep the row window (start no earlier than the row start, duration = working days in the window). Requests use Install Path’s planned dates (Tag Dates tab) or are worked back from the install start, never before the restart.
  - Actual dates, install and review % complete, actual hours and comments come across; steps done in Install Path without a date use the status date. Item fields: Part number, SWBS, Install Path Task ID. Install Path’s change log is copied to Changes. It opens in Planning, with no baseline.
  - Each step date has a basis, saved in a new Item Steps column “Date basis”: **fixed** for real outside dates (supplier forecasts, deliveries, review team date) or **planned** for dates worked out by the plan. A “Floor date” column holds the restart for requests not yet made.
  - Checked against Install Path on the 2026-11-25 data file: every request, install start, install finish and review date matches for all 161 unfinished tags. Every Install Path Text1 code (1,240) appears in Schedule Path’s Project export. Tags already in progress can differ, because Schedule Path finishes in-progress work from today with the remaining share of its days.
- **Microsoft Project export, two modes** (File ▾ and Reports). The dialog matches Install Path’s.
  - **Let Project schedule:** every task Auto Scheduled. Each unfinished step with a role gets Work = hours, Resource Names = role (or role[n00%]) and Duration = hours ÷ (hours per day × n), with no date constraint. n is each step’s People, or “From the planned windows” = hours ÷ (hours per day × working days), rounded up, at most the pool. One resource per role on a Resources tab, with Max Units = the pool entered (default headcount). Priority per group from the earliest start of its unfinished work (1000 down in steps of 900 ÷ groups, minimum 100, ties by name); finished work and other rows get 500. Kept as Start No Earlier Than: milestone dates, fixed dates, dates on steps without a role unless marked planned, and the restart floor while it’s still ahead.
  - **Fixed dates:** as before (every unstarted step held at its date, no resources), now with Task Mode.
  - Summary rows of imported tags use the Install Path Task ID as Text1, as Install Path does. On the data file, all 249 install rows match Install Path’s “Let Project schedule” export (duration, work, resource, priority). One difference: Schedule Path has no step-to-milestone links, so the review team date and console deliveries go in as Start No Earlier Than on the review and receive steps (same dates). Install Path links those steps to the milestone tasks instead.
- **% complete only once a step is in progress:** the % box shows only on started steps (Track, timeline drop-down), and in Update… it unlocks when an actual start is entered.
- **Move a step back** (fix a mistake): ↶ Back on Track rows, in Update… and in the drop-down. Done → in progress (finish and actual hours removed), or not started for 0-day steps. In progress → not started. Logged; undoable.
- **% box shows the real value:** each box shows that step’s own % (Schedule Path updates one step at a time, so “mixed” never appears).
- **Quick updates from the timeline:** tap a task’s bar (a tap, not a drag) and its steps drop down under it. For each step: dates, status, Started today / Done today, % (once started), ↶ Back a step, Update… and a note. Row buttons: Show in list ↓, Details…, ✕. The task list stays for planning details. On phones the drop-down fits the screen width.
- **Jumps:** “Show in list ↓” in the drop-down; “↑ Schedule” on each Task list row opens it on the timeline (expanding its groups).
- Compatibility: Rev 0 and Rev 0.1 files open in Rev 0.2 with the same schedule, finish, loading, baselines, risks and changes. Rev 0.2 files open in Rev 0.1, which ignores the new columns.

## Rev 0.1 (2026-11-26)
- Compatibility: files saved by Rev 0 open in Rev 0.1 with the same schedule, finish, loading, baselines, risks and change log (tested on three Rev 0 files).
- Roles are optional. A new schedule starts with no roles (type “Task”, step “Work”, no role). A step with no role takes hours ÷ 8 days (40 h = 5 days), People is ignored, and it isn’t counted on the loading chart; with no roles at all the chart is replaced by a note and a “+ Add a role” button, the last two figure cards become Workload (none set) and Tasks, and Level loading asks for roles first. The Example project keeps its roles.
- “Done by” on each step in a task’s details: (no role), any role, or “+ New role…” (name, headcount, hours per day; added at once, undoable). A task’s choice overrides its item type’s role for that task only. Item types and Settings use the same choices; every role, even the last, can be removed (its steps go to no role).
- Predecessors by name: “Pick by name…” in task and group details and “⋯” on the Task list open a searchable list (code, name, groups marked “everything in it”) with tick boxes and a wait in days; it writes the codes for you. The codes still work as before.
- “+ Add milestone” (Timeline, Network diagram, Task list): name, optional “on or after” date, group, and on the diagram “link it after” the selected box. Milestones use a one-step “Milestone” item type (created when first needed) with 0 days and show as ◆.
- Guide card: drag it by its top bar anywhere on screen; “–” shrinks it to that bar (▴ brings it back). Position and size are remembered per browser.
- Track: a % box on every unfinished row (type any number; 100 = done today). After Done today, a 100%, or an update that finishes a step, an optional question: As estimated / About half / About double / type the hours (feeds Estimating history).
- Microsoft Project (File ▾ and Reports): “Microsoft Project update (actuals)” = Text1, Name, Actual Start, Actual Finish, % Complete, Notes for steps that started, finished or have a note; merge in Project with Text1 as the merge key. “Import from Microsoft Project…” reads Project’s Excel export (any sheet with Text1; Project-style dates and “60%” understood), lists only the differences as Actuals / Plan dates (become “start no earlier than” on unstarted steps) / Notes with tick boxes, and applies them as one undoable change. Same design as Install Path Rev 0.4.
- Build note: shared code (dates, calendar, Excel reader/writer) and the base styles come from a pinned copy of Install Path Rev 0.3 (lib_source.html), not the live Install Path file.

## Not yet / ideas
- Linking separate schedule files (merge exists).
- Resources by named person, cost tracking.
