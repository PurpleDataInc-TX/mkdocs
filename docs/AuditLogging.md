# Activity Logs

The Activity Logs page is CloudPi's own record of what it has been doing: schedule runs, workflow runs, recommendation generation, data collection and system events — plus the login audit trail for your users. Use it to confirm that a run succeeded, see how long it took, and find out why one failed.

---

## Accessing Activity Logs

1. In the left navigation, open **Admin Settings → Activity Logs**
2. Pick the tab for the kind of event you are looking for (see [Tabs](#tabs))

![Activity Logs](images/admin-activity-logs.png)

---

## What the Page Shows

**Health strip** — the summary for the selected period:

- **Total events** — every entry in range
- **Outcome breakdown** — **Successful**, **Failed** and **Initiated**, with counts and percentages. **Initiated** groups everything that has not finished yet (Initialized, Pending, In Progress)
- Click **Successful**, **Failed** or **Initiated** to filter the table by that outcome; click **Total events** to clear it
- When there are failures, a red attention panel shows the failed count with a **Review failures** link that filters the table to failed events

**Daily event volume** — a sparkline of events per day across the selected period. Red dots mark days that had failures, and the caption shows the daily average and how many days had failures.

**Header actions** — the **Live** switch, plus icon buttons for export and refresh that show a tooltip on hover:

| Action | What it does |
|--------|--------------|
| **Live** (switch) | Re-checks for new events every 30 seconds while it is switched on |
| **Export** (download icon) | Downloads the matching rows as CSV — up to 5,000 rows per source — see [Exporting](#exporting) |
| **Refresh** (icon) | Clears the cached results and reloads the table |

---

## Tabs

| Tab | What it lists |
|-----|---------------|
| **All** | Activity logs and the login audit trail together, newest first |
| **Schedules** | Schedule runs (**Schedule run**) |
| **Workflows** | Workflow runs (**Workflow run**) |
| **Generate Recommendations** | Recommendation generation runs |
| **Data Collection** | Cost and inventory collection runs |
| **System** | System events, right-sizing runs and ticket status sync |
| **Login Audit Trail** | Sign-ins, failed sign-ins and workspace selection |

Each row shows the friendly event name with the raw event code underneath it in small type — for example **Schedule run** with `SCHEDULE_PROCESSING`.

---

## Filters

- **Billing Entity** — shown on the Schedules, Workflows, Generate Recommendations and Data Collection tabs. The tabs that span the whole platform (All, System, Login Audit Trail) do not need one
- **Search events…** — free-text search across the logs
- **Status** — All Status, Initialized, Pending, In Progress, Success, Failed, Paused, Resolved, Cancelled
- **Date Range** — Last 7 Days (default), Last 14 Days, Last 30 Days, Last 90 Days, or Custom Range with a **Start Date** and **End Date**
- **Clear filters** — appears once a status, a search term or a non-default date range is set

The filters are kept in the page address, so a filtered view can be bookmarked or shared and comes back the same way when it is opened again.

---

## Log Columns

| Column | What it shows |
|--------|---------------|
| **Event** | What ran, in plain words, plus the raw event code |
| **Context** | What the run belonged to — a workflow, a schedule, a billing entity, a project, a cloud provider, or the user for login events |
| **Status** | Success, Failed, Initiated, Pending, In Progress, Paused, Resolved or Cancelled, as a labelled chip |
| **Start Time** | When the run started, with a relative time such as *2h ago* underneath; hover for the full timestamp |
| **Duration** | How long the run took. Runs still going show the elapsed time, marked *(running)* |
| **Steps** | How many steps the run has. A red chip means at least one step failed |
| **Provider** | The cloud provider the run collected or acted on |

**Duration** and **Provider** are not shown on the **Login Audit Trail** tab, which lists user events instead.

---

## Viewing Run Details

Click the arrow at the start of a row to expand it:

- **Failure reason** — a failed run opens with a red banner carrying the error from the step that failed
- **Context details** — a workflow run shows the workflow's name, description, status and its execution, success and failed counts. A schedule run shows the timezone, the resource ID and the execution counts. A data collection run shows the cloud provider
- **Steps** — one row per step with **Step** (**Action** on a schedule run), **Started at**, **Duration**, **Status** and **Message**. On a schedule run the table is called **Execution History** and adds the instance (hover it for account, region and status) and the **State Change** from one state to another

---

## Exporting

**Export** downloads a CSV of the rows matching the current filters, not only the page on screen. It covers up to **5,000 rows per source** — with more than that, narrow the filters and export again to get the rest.

| Column | Contents |
|--------|----------|
| **Event** | Friendly event name |
| **Event Code** | Raw event code |
| **Description** | Event description, where the event carries one |
| **Context** | Workflow, schedule, billing entity, project or user |
| **Status** | Success, Failed, Initiated and so on |
| **Start Time** | Full timestamp |
| **Steps** | Number of steps |
| **Duration** | Run duration — not included in a Login Audit Trail export |
| **Provider** | Cloud provider — not included in a Login Audit Trail export |

---

## Login Audit Trail

The **Login Audit Trail** tab records who signed in and what happened:

- **Context** shows the user's name (or email) with the tenant or authentication type underneath
- Events include **Login succeeded**, **Login failed**, **Workspace selected at login**, **Workspace selected** and **Workspace selection failed**

Use it alongside [User Management](UserManagement.md) and [Security](security.md) when you need to show who had access and when.

---

## Related

- [Admin Settings](AdminSetting.md) — where Activity Logs sits
- [Security](security.md)
- [User Management](UserManagement.md)
- [Alerts & Notifications](AlertsNotifications.md)
