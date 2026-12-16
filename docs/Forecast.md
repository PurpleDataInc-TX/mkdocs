# Forecasts

**Forecast** (menu: **Financials → Forecasts**) shows, per project, what was budgeted for the fiscal year, what has been spent, what is forecast, and where the year is heading — and it is where a forecast change is requested, approved or rejected.

![Forecast page](images/Forecast.png)

---

## Summary Cards

| Card | What it shows |
|------|---------------|
| **Total Budget** | Budget allocated across the projects in view for the fiscal year |
| **Total Spend** | Spend recorded so far |
| **Total Forecast** | The forecasts your team has entered |
| **Projected Cost** | Where spend is heading, calculated from the trend |
| **Requested Forecast Change** | The change currently waiting for approval |
| **Variance** | Forecast against spend, with the percentage underneath |

The **Current Fiscal Year** selector and the **ProjectGroups/Projects** selector above the cards decide what all of it covers.

---

## Forecast Table

| Column | What it shows |
|--------|---------------|
| **Project Name** | The project |
| **Budget (Yr)** | Budget allocated for the fiscal year |
| **Total Spend** | Spend to date |
| **Forecast (Yr)** | The forecast for the year |
| **Projected Cost (Yr)** | Projected cost derived from the trend |
| **Variance** | How the forecast compares with spend so far. The comparison runs to date, so a month in progress does not distort it |
| **Forecast Change** | The change requested — the amount, in green when the forecast rises and red when it falls, or **No Changes** |
| **Forecast Accuracy%** | How close the forecast has been to actual spend: `(1 - |forecast to date - spend| / forecast to date) × 100`. 100% is a perfect forecast; **N/A** until there is spend to compare with |
| **Status** | **Approved** or **Pending** chip. Hidden by default; turn it on from the table's column selector |
| **Start Date** | Start date of the forecast entry (DD-MM-YYYY). Hidden by default; turn it on from the column selector |
| **Actions** | Always shown. **View Forecast Details** (eye) opens the forecast page. **Update Forecast** (pencil) shows when the forecast is not pending. When it is pending, users with full access see **Approve Forecast** (green check) and users with write access see **Request Pending** |

---

## Forecast Details

The eye icon opens the project's forecast as its own page (`/workspace/forecast/details/<budgetId>`). The header carries the fiscal year, the project and the forecast's status — **Draft**, **Pending**, **Active** or **Rejected**.

![Forecast details](images/Forecast1.png)

### Month by month

Under the heading **Monthly forecast - FY year**, the body is the year laid out month by month, with a **Total** column at the end of each row:

| Row | What it holds |
|-----|---------------|
| **Budget** | The allocated budget, spread across the year |
| **Spend** | Actual spend per month |
| **Forecast** | The forecast currently in force |
| **Variance** | Forecast against spend — positive in green, overspend in red |
| **Projected Cost** | The projected trend per month |
| **Requested Change** | The change awaiting approval, where one has been requested |
| **New Forecast** | The values you are proposing, editable while the forecast is not pending approval |

The **Forecast vs. requested change** chart plots the same year with three series — **Budget**, **Current forecast** and **New forecast** — so the effect of a proposal is visible before you submit it.

### Requesting a change

1. Edit the **New Forecast** figures for the months concerned
2. Give a reason in **Reason for Forecast Changes** (16 to 1000 characters) — the placeholder reads *Provide context for the changes*
3. Click **Request Approval**. The button stays disabled until something actually changes

**Request Approval** sends the change for review. The project's [budget](Budgeting.md) sets an escalation threshold as headroom over the annual budget: a change that keeps the total forecast inside that headroom is approved automatically, and one that goes past it waits for a user with full access to the Forecast feature (a Project Admin cannot approve). If the new total exceeds the annual budget, the page warns *Forecast exceeds Annual budget. Submit for approval.*

### Approving or rejecting

This part of the page is titled **Review this forecast change**.

A forecast waiting for approval shows as **Pending**. A reviewer with full access to the Forecast feature (Project Admin excluded) sees the proposed figures, the **Reason for Approval or Rejection** field (*Please provide a reason for your action*, 16 to 1500 characters), and two buttons. Each opens a confirm dialog (**Approve Forecast Change** / **Reject Forecast Change**):

- **Approve** — accepts the new forecast
- **Reject** — turns the request down

Both are disabled when no changes are detected. A user with write but not full access sees **Reason for Cancellation** (16 to 1500 characters) and a **Cancel Request** button on a pending forecast instead.

Either way a reason is recorded with the decision, so the trail explains itself later.

Once approved, the new forecast takes effect: the month rows, the table on the Forecast page and the summary cards all update.

### Change Logs

The **Forecast change log** at the foot of the details page is the history of that forecast, newest first. Each entry shows the changed amount, its status (**Approved**, **Pending**, **Rejected** or **Cancelled**), the requested date, the description, who requested it, who reviewed it and when, and the reviewer's comment. Use it to answer why a number moved, and who agreed to it.

---

## Related

- [Financials overview](Financials.md)
- [Budgets](Budgeting.md) — the allocation, the escalation threshold and the lock
- [Analysis](MultiCloudBillingHub.md) — the cost the forecast is compared against
- [Cost Types](CostTypes.md) — which cost measure is behind the numbers
