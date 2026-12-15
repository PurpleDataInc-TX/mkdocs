# Budgets

**Budgets** (menu: **Financials → Budgets**) is where you set what a project may spend in a fiscal year, watch actual spend and forecast against it, and lock the number once it is agreed.

![Budgets page](images/Budget1.png)

---

## Fiscal Year

Every budget belongs to a **fiscal year**, and the page works on one fiscal year at a time — the **Current Fiscal Year** selector at the top switches between the years configured for your workspace.

Budgets are created against a fiscal year, and the Budgets and [Forecast](Forecast.md) pages, their charts and their totals all follow the year you have selected. Create the budgets for the coming year after the year itself is configured, so the monthly buckets line up.

---

## The Page

### Summary cards

| Card | What it shows |
|------|---------------|
| **Total Budget** | Budget allocated across the projects in view |
| **Total Spend** | Spend recorded so far |
| **Total Forecast** | The current forecast for those projects |
| **Projected Cost** | Where spend is heading, calculated from the trend |

### Budget Analysis Chart

The chart plots four series across the fiscal year, per month:

| Series | What it is |
|--------|------------|
| **Yearly Budget** | The allocated budget, spread over the year |
| **Cumulative Spend** | Spend to date, accumulated |
| **Forecast** | The current forecast |
| **Projected Cost** | The projected trend |

Reading the chart is about the gaps: spend above the budget line is overspend in the making, and a forecast line above the budget line is what the escalation threshold exists to catch.

### Filters

| Filter | What it does |
|--------|--------------|
| **Budget Query Filter** | Limits the list to budgets matching what you type |
| **Current Fiscal Year** | Switches the fiscal year the page is showing |
| **ProjectGroups/Projects** | Limits the page to specific project groups or projects |

### Budget table

Budgets are listed grouped by **project group**. Each group row carries the group's name and its roll-up: number of **Projects**, number of **Budgets**, **Budget**, **Spend** and **Variance**.

Expand a group to see its projects:

| Column | What it shows |
|--------|---------------|
| **Project** | The project the budget belongs to |
| **Budget Period** | The budget's period — **Annually** |
| **Budget** | The amount allocated |
| **Total Spend** | Spend recorded against it |
| **Spend %** | Spend as a share of the budget, coloured as it climbs: over 80%, over 90%, and over 100% (shown as `>100%`) |
| **Threshold Type** | Whether the alert threshold is a **Percentage** or an **Amount** |
| **Threshold Value** | The threshold itself |
| **Start Date** | When the budget period starts |
| **Project Owner** | Who owns the project |
| **Actions** | Per-row actions — see below |

A project with no budget for the selected year still appears, with its spend shown and its budget columns blank, so gaps are visible rather than missing.

---

## Actions

| Action | What it does |
|--------|--------------|
| **View Budget Details** (eye) | Expands the row with the budget's allocation, spend and forecast across the year |
| **Edit Budget Details** (pencil) | Opens the budget for editing |
| **Lock** (padlock) | Freezes the budget: no further edits to the budget or its forecast |
| **Unlock** (open padlock) | Removes the freeze |
| **Create Task** | Raises a task for the project, for example to investigate overspend |
| **Raise Ticket** | Raises a ticket in your ticketing tool |

To act on every budget at once, use **Lock All** / **Unlock All** above the table; each asks for confirmation first (**Lock All Budgets** / **Unlock All Budgets**). Locking is the way to close off a budget that has been signed off.

---

## Creating a Budget

Click **+ Create Budget**.

![Create Budget](images/CreateBudget.png)

| Field | What to enter |
|-------|---------------|
| **Fiscal Year** | The year the budget belongs to |
| **Project** | The project it applies to. Only projects that do not already have a budget for that year can be selected — one budget per project per fiscal year |
| **Budget Name** | A name you will recognise, e.g. `Budget_Beta` |
| **Period** | **Annually** |
| **Allocated Budget** | The amount for the period |
| **Escalation Threshold** | **Percentage** or **Amount** |
| **Escalation Value** | The threshold itself, in the unit chosen above |

Click **Create Budget** to save. The budget appears in its project group, and its card, chart and totals update.

### What the escalation threshold does

It sets how far a forecast change may go before it needs a person: a change within the threshold is approved automatically, and one beyond it waits for a Workspace Admin or Workspace User to approve or reject it on the [Forecast](Forecast.md) page.

- **Percentage** — `70` auto-approves requests within 70% of the approved forecast
- **Amount** — `50000` auto-approves requests up to that amount

Set it low enough that a large change is always seen by someone, and high enough that routine monthly adjustments do not queue up.

---

## Editing a Budget

**Edit Budget Details** reopens the form with the current values. The fields you can change are the **Budget Name**, **Period**, **Allocated Budget**, and the **Escalation Threshold** and **Escalation Value**. Click **Update** to save.

A locked budget cannot be edited until it is unlocked.

---

## Related

- [Financials overview](Financials.md) — how budgets and forecasts fit together
- [Forecast](Forecast.md) — the forecast per project, and the change approval flow
- [Analysis](MultiCloudBillingHub.md) — where the underlying cost is reported
- [Cost Types](CostTypes.md) — which cost measure the numbers use
