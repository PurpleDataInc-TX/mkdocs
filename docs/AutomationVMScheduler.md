# Scheduler

The Scheduler controls when compute instances start, stop, and resize. Define a schedule once, attach instances to it, and CloudPi sends the start, stop, or resize commands to your cloud provider on the schedule's clock. Schedules apply to the project you are working in.

Use the Scheduler to:

- Stop non-production instances outside working hours
- Block instance activity during planned downtime (office closures, holidays)
- Run instances at a smaller size during off-peak hours instead of stopping them
- Apply automatic resizing at recurring maintenance windows, based on observed CPU and memory usage

The Scheduler is reached from **Automation → Scheduler**, and has three screens: **Overview**, **Schedules** and **Instances**.

---

## Supported Services

The Scheduler supports a range of cloud resource types, including **virtual machines**, **app service plans**, **SQL databases** and others, depending on the provider connected to your workspace.

Check with your CloudPi administrator for the complete list of resource types supported in your workspace.

---

## Overview

The Overview screen summarises scheduling coverage and savings across the projects you have selected.

![Scheduler Overview](images/scheduler-dashboard.png)

Use the **ProjectGroups/Projects** selector in the top-right corner to change which projects the screen covers; the selection is remembered across the Scheduler screens and the other pages that use a project filter.

### Summary cards

| Card | What it shows |
|------|---------------|
| **Total Scheduled** | The percentage of instances that have a start/stop schedule attached, with the raw count under it (e.g. *0 of 82 instances*) |
| **Hours Off-Duty** | How many hours scheduled instances are powered off over the period, measured weekly or over the last 30 days |
| **Estimated Savings** | What the schedules are projected to save over the period, in the month-to-date or monthly basis shown under the value |
| **TRUE Savings** | Savings the billing data confirms, measured over the last 30 days |
| **Optimization Gaps** | How many schedulable instances have no schedule at all, with the projects those instances belong to |

**Optimization Gaps** is the one to watch: those instances are running without a schedule and are the cheapest savings available. The card itself is not clickable; to work the gap, expand the project's row in the table below — it opens the **Instances** screen for that project, where you can filter it to the unscheduled instances.

### Project Scheduling Performance

The table under the cards breaks the same picture down by project:

| Column | What it shows |
|--------|---------------|
| **Project Name** | The project the row covers |
| **Scheduled / Total** | The ratio of scheduled to total instances, as a progress bar (e.g. *1 of 2*), or *No instances* when the project has none |
| **Weekly Off-Hours** | Hours per week the project's instances are scheduled to be off |
| **Est. Savings/mo** | The schedule's projected savings for the project, per month |
| **TRUE Savings** | Savings confirmed by billing data |
| **Compliance** | The share of the project's instances that follow a schedule, as a percentage |

The toolbar above the table exports the list, shares it, or changes which columns are visible.

---

## Schedules

The Schedules screen is where schedules are created and managed for the selected projects.

![Schedules screen](images/schedules.png)

### Screen controls

| Control | What it does |
|---------|--------------|
| **ProjectGroups/Projects** | Chooses the projects the list covers |
| **Select Region** | Filters by cloud region |
| **Select Schedule Type** | Filters by type — **Start**, **Stop** or **Snooze (Stop and Start)** |
| **Resource ID** | Finds schedules by a specific resource ID |
| **Create Schedule** | Opens the create dialog (see [Schedule Types](#schedule-types)); hidden for restricted roles |

When the selected projects have no schedules yet, the screen shows **No schedules defined yet.** with a **+ Create Schedule** button (hidden for restricted roles). When CloudPi has paused instances because of an authorization or quota problem, an alert appears on the **Overview** screen with a **View Paused Instances** button — review it before assuming a schedule simply did not run.

### Schedule list columns

| Column | What it shows |
|--------|---------------|
| **Schedule name** | Name of the schedule, with a checkbox for selecting rows |
| **Description** | Purpose of the schedule |
| **Type** | Type badge — Start, Stop, Snooze, Maintenance or RightSize |
| **Date range** | The window the schedule is active for, with its time zone |
| **Resources** | How many instances are attached to the schedule |
| **Est. Savings/mo** | The schedule's projected savings per month; start/stop schedules show that no savings model applies |
| **Status** | **Active** (the schedule is approved but not running) or **Running** (executing now) |
| **Actions** | Per-row actions — see below |

### Schedule types

Each schedule is created from one of four presets. Types also drive how the schedule behaves in the list.

| Type | What it does | Typical use |
|------|--------------|-------------|
| **Vacation** | Snoozes instances for a single date range | Office closures, holiday breaks |
| **Custom** | Starts and stops instances on selected days at fixed times | Dev / test environments with predictable hours |
| **Maintenance** | Automatic resizing at recurring maintenance windows, based on P95 CPU and memory metrics | Variable workloads where the right size shifts over time |
| **RightSize** | Runs instances at full size during business hours and scales them down outside those hours | Production workloads with predictable peak / off-peak patterns |

Maintenance and RightSize both adjust instance size, but they decide differently: Maintenance reads metrics at each window and reacts, while RightSize follows a fixed business-hours clock.

#### Vacation

A Vacation schedule stops instances for a single date range and restarts them when the range ends. Use it for one-off shutdowns that do not repeat.

Fields in the create form:

- **Project** — the project the schedule belongs to
- **Schedule Name** — identifier for the schedule (for example `DECBREAK` — 5 to 10 letters, A–Z only)
- **Description** — purpose of the schedule
- **Start Date** — when the shutdown begins
- **End Date Option** — **No End Date**, **Specific End Date** or **After N Weekdays**; the end date or number of weekdays is asked for accordingly
- **Stop Time** and **Start Time** — times of day instances stop and restart (**Start Time** is hidden for **No End Date**)
- **Time Zone** — the zone the times are interpreted in

![Create Vacation schedule](images/vm-scheduler-create-vacation.png)

#### Custom

A Custom schedule starts and stops instances at fixed times on selected days, with separate weekday and weekend timings if the workload pattern differs across the week.

Fields in the create form:

- **Project**, **Schedule Type** (**Start**, **Stop** or **Snooze (Stop and Start)**), **Schedule Name**, **Description**
- **Days** the schedule applies to (weekday and / or weekend)
- **Start Time** and **Stop Time** for those days
- **Time Zone**
- **Start Date** and **End Date Option** (**No End Date**, **Specific End Date** or **After N Weekdays**)

![Create Custom schedule](images/vm-scheduler-create-custom.png)

#### Maintenance

A Maintenance schedule defines a recurring window in which CloudPi evaluates instance performance and adjusts instance size when needed. At each window CloudPi looks at the **P95 CPU and memory utilisation** of each instance and resizes it against the per-instance thresholds and allowed sizes you set when attaching instances.

!!! note "What does P95 mean?"
    P95 is the value below which 95% of measurements fall over the observed period. It is a more reliable indicator of typical workload than the average (dragged down by idle periods) or the peak (pulled up by short spikes).

Fields in the create form:

- **Project** — the project the schedule belongs to
- **Schedule Name** — 5–10 letters, A–Z only (e.g. `MYMAINT`)
- **Description** — 16–255 characters
- **Maintenance Days** — the days the maintenance window runs on
- **Start Time** — when the window begins each day
- **Time Zone**
- **Start Date** and **End Date Option** (**No End Date** or **Specific End Date**)

Per-instance scaling thresholds and allowed sizes are configured separately, when attaching instances to the schedule.

![Create Maintenance schedule](images/vm-scheduler-create-maintenance.png)

#### RightSize

A RightSize schedule (labelled **Scheduled Sizing** on the instance views) runs instances at their current size during defined business hours, and scales them down to a smaller after-hours size outside those hours. The after-hours window is the remainder of the day.

Fields in the create form:

- **Project** — the project the schedule belongs to
- **Schedule Name** — 3–50 characters (letters, numbers, `_`, `&`)
- **Description** — 16–255 characters
- **Business Days** — the days counted as business days
- **Business Hours Start** and **Business Hours End** — the full-size window
- **Weekend Hours Start** and **Weekend Hours End** — the weekend window, needed only when a weekend day is selected
- **Time Zone**
- **Start Date** and **End Date Option** (**No End Date** or **Specific End Date**)

The smaller after-hours size is selected per instance at attach time, not in this dialog.

!!! warning "Reboot at size changes"
    Instances reboot when switching between sizes. Set the business hours boundaries during low-usage periods to minimise disruption.

![Create RightSize schedule](images/vm-scheduler-create-rightsize.png)

---

## Schedule actions

Each row in the Schedules list carries its actions in the **Actions** column.

### View schedule details

1. Click the **View** (eye) icon.
2. An inline panel expands below the row with the schedule's configuration and the resources attached to it.
3. The action icons stay available in the panel header, so you can move straight from viewing to editing, logs or a manual override.

**Details shown at the top of the panel:**

- **Schedule Type** badge — e.g. *Snooze (Stop and Start)*
- **Description**
- **Date Range** — the period the schedule is active for, with time zone
- **Stop Time** and **Start Time** — times of day, with the time zone (e.g. *12:00 Asia/Kolkata (GMT+05:30)*)

**Resources section** — the instances attached to the schedule, with their **Name**, **Resource ID**, **Region** and **Status** (**Active** or **Paused**). The toolbar above the table exports the resource list, shares it, or changes visible columns.

Click **Close View** in the actions row to collapse the panel.

### Manual Override

Manual Override gives you temporary control over individual instances without changing the schedule.

1. Open **Manual Override** from the row's actions. A panel lists the instances attached to the schedule.
2. Use the filter tabs to narrow the list — **All**, **Active**, **User Paused** and **System Paused**, each with a count (e.g. *All (1)*).
3. Use the toggle on an instance to move it between **Active** (follows the schedule) and **Paused** (ignores the schedule and stays in its current state). The name of whoever paused an instance appears under its status, and CloudPi shows when it paused an instance itself, for example because a resource was unreachable.
4. Each row shows the instance **Name**, **Instance ID**, **Region** and **Status**.

Overrides take effect immediately and do not change the underlying schedule. Click **Close Manual Override** to return to the list.

![Manual Override panel with filter tabs](images/vm-scheduler-manual-override.png)

### Edit a schedule

1. Click the **Edit** (pencil) icon. The schedule opens in an editable form below the row, titled for the type (e.g. *Update Vacation Schedule*).
2. Change any of: **Schedule Name**, **Description**, **Start Date**, **End Date**, **Stop Time**, **Start Time** and **Time Zone**. **Project** is shown read-only, and the full schedule name is displayed beneath the name field.
3. Click **Update** to save, or **Close Edit** to discard.

![Edit schedule form](images/vm-scheduler-edit.png)

### Schedule Logs

**Schedule Logs** shows the execution history of a schedule: each row carries **Action**, **Started at**, **Duration**, **State change**, **Status** and **Message** — the message names the instances the run started or stopped, and a failed action carries the error instead. Use it to confirm a run happened and to find the reason when one failed.

### Delete a schedule

**Delete** removes the schedule and its automation. A confirmation dialog appears first, and the actions are disabled while the schedule is running (Manual Override is disabled while the schedule is **Running**). Deleting a schedule does not change the current state of the instances that were attached to it.

---

## Instances

The Instances screen lists every instance across the projects you have access to. Use it to find unscheduled instances, attach them to a schedule, look at a single instance's details, and review the execution history of the schedules attached to it.

![Instances screen](images/scheduler-instances.png)

A badge under the title shows scheduling coverage, e.g. *1 unscheduled of 1 instances*.

### Filters and controls

- **ProjectGroups/Projects** (top right) — chooses the projects the list covers
- **Schedule Status** — **All**, **Scheduled** or **Unscheduled**
- **Instance State** — **All States**, **Running**, **Stopped** or **Suspended**
- **Region** — narrows by cloud region
- **Schedule Instances** — shown only to users with write access, and enabled once you select one or more unscheduled instances; opens the dialog that attaches the selected instances to a new or existing schedule
- **Download / Share / Add Columns (+)** — the table toolbar; export the list, share it, or change which columns are visible

### Columns

| Column | What it shows |
|--------|---------------|
| **Resource Name** | Name of the instance |
| **Resource ID** | Cloud-provider resource identifier |
| **Project** | Project the instance belongs to |
| **Region** | Cloud region |
| **Type** | Resource type, e.g. *Azure Virtual Machine*, *Google Compute Engine* |
| **Status** | The instance's state from the provider, e.g. *Running* or *Terminated* |
| **Schedule** | The schedules attached to the instance, or an **Unscheduled** chip when it has none |
| **Last Execution** | The outcome of the most recent schedule run, or **No History** when none has run |
| **Actions** | Per-row actions — see below |

### Per-instance actions

Two actions are available on each row.

#### View instance

Click the **View Details** (eye) icon. The row expands to show the instance's details — its identifier, region, environment label and tags.

![View instance](images/vm-instance.png)

#### View logs

Click the **View Logs** (clock) icon. The row expands to show every schedule attached to the instance, with each entry carrying:

- The **schedule name** and its type badge (e.g. *Scheduled Sizing*, *Stop*)
- The **time zone** the schedule runs in
- **Weekday Timing** and **Weekend Timing** — the start and stop times for each, or *Not configured* / *No weekend schedule*
- **Executions** — how many runs have happened, with a success and failure tally (e.g. *10 — 9 ✓ 1 ✗*)

![View logs](images/vm-instance-logs.png)

Click the close icon in the Actions column to collapse either panel.

---

## Related

- [Policy and Workflow](AutomationPolicies.md) — the policy-and-workflow side of automation
- [Activity Logs](AuditLogging.md) — every schedule run, with the failing step when one fails
- [Recommendations](CloudPiOptimisations.md) — where resize and right-size findings surface first
- [Budgets](Budgeting.md) and [Forecasts](Forecast.md) — how scheduling savings land in the numbers
