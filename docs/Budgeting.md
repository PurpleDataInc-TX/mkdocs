# Budgets

**Budgets** (menu: **Financials → Budgets**) is where you set what a project may spend in a fiscal year, watch actual spend and forecast against it, and lock the number once it is agreed.

![Budgets page](images/Budget1.png)

---

## Fiscal Year

Every budget belongs to a **fiscal year**, and the page works on one fiscal year at a time — the **Current Fiscal Year** selector at the top switches between the years configured for your workspace.

Budgets are created against a fiscal year, and the Budgets and [Forecasts](Forecast.md) pages, their charts and their totals all follow the year you have selected. Create the budgets for the coming year after the year itself is configured, so the monthly buckets line up.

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
| **Budget Query Filter** | A dropdown of presets that limits the list: **Spend < 50% of Budget**, **Spend > 80% of Budget**, **Spend > 90% of Budget**, **Exceeding 100%**, **No Budgets Defined**, **Budget with Zero Spend**. Choose **All Projects** to clear it. While a preset is active the card title changes from **Budgets by Project Groups** to **Filtered Budget List** |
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
| **Variance (MTD)** | Budget accrued so far this fiscal period, with the current month pro-rated, minus actual spend |
| **Spend %** | Spend as a share of the budget, coloured as it climbs: over 80%, over 90%, and over 100% (shown as `>100%`) |
| **Threshold Type** | Whether the threshold is a **Percentage** or an **Amount** (a **Fixed** type may also appear) |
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
| **Edit Budget Details** (pencil) | Expands the row into the edit form; the pencil then reads **Close Edit**. Needs full access and an unlocked budget |
| **Lock** (padlock) | Stops changes to the budget itself — its allocation and settings. It does **not** freeze the forecast: forecast change requests on the project still flow while the budget is locked. Needs full access; asks for confirmation (**Lock Budget**) |
| **Unlock** (open padlock) | Allows budget changes again, after confirmation (**Unlock Budget**) |
| **Create Task** | Raises a task for the project, for example to investigate overspend |
| **Raise Ticket** | Raises a ticket in your ticketing tool |

To act on every budget at once, use the single padlock icon in the header of the **Budgets by Project Groups** card (tooltip *Budgets are unlocked. Click to lock all budgets*, or *All budgets are locked. Click to unlock all budgets*); it asks for confirmation first (**Lock All Budgets** / **Unlock All Budgets**) and needs full access. Locking is the way to close off a budget that has been signed off.

---

## Creating a Budget

Click **+ Create Budget**.

![Create Budget](images/CreateBudget.png)

| Field | What to enter |
|-------|---------------|
| **Fiscal Year** | The year the budget belongs to |
| **Project** | The project it applies to. Projects that already have a budget for that year, or whose budget is locked, are disabled with a tooltip — one budget per project per fiscal year |
| **Budget Name** | A name you will recognise, e.g. `Budget_Beta`. Up to 16 characters: letters, digits, underscore and space |
| **Period** | **Annually** |
| **Allocated Budget** | The amount for the period: at least 1, up to 11 digits |
| **Escalation Threshold** | **Percentage** or **Amount** |
| **Escalation Value (%)** | The threshold itself, in the unit chosen above (the label shows the currency symbol for **Amount**). A percentage must be 0 to 100; an amount must be at least 1 |

Click **Create Budget** to save. The budget appears in its project group, and its card, chart and totals update.

### What the escalation threshold does

It is **headroom over the annual budget**, measured against the total forecast: a change that keeps the forecast inside that headroom is approved automatically, and one that goes past it waits for a user with full access to the Forecast feature to approve or reject it on the [Forecasts](Forecast.md) page.

- **Percentage** — `70` auto-approves until the total forecast reaches **170% of the annual budget**
- **Amount** — `50000` auto-approves until the total forecast reaches **budget + 50,000**

Either way the comparison is against the annual budget for the fiscal year, not against the current forecast. Set it low enough that a large overshoot is always seen by someone, and high enough that routine monthly adjustments do not queue up.

---

## Editing a Budget

**Edit Budget Details** expands the row into an edit form with the current values: **Budget Name**, **Period**, **Fiscal Year** (read-only), **Budget**, **Escalation Type** and **Escalation Value**. Click **Update** to save; it stays disabled until something changes.

!!! warning "Any update resets the forecast from the current month on"
    Saving a budget cancels the forecast requests still waiting for a decision, and resets the project's forecast from the current month onwards. That applies to any change, even renaming the budget — so make your edits before the month's forecast numbers are agreed, not after.

A locked budget cannot be edited until it is unlocked.

---

## Related

- [Financials overview](Financials.md) — how budgets and forecasts fit together
- [Forecasts](Forecast.md) — the forecast per project, and the change approval flow
- [Analysis](MultiCloudBillingHub.md) — where the underlying cost is reported
- [Cost Types](CostTypes.md) — which cost measure the numbers use
