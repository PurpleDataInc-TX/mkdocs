# Forecast

**Forecast** (menu: **Financials → Forecast**) shows, per project, what was budgeted for the fiscal year, what has been spent, what is forecast, and where the year is heading — and it is where a forecast change is requested, approved or rejected.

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
| **Actions** | Opens the project's forecast — see below |

---

## Forecast Details

The eye icon opens the project's forecast as its own page (`/workspace/forecast/details/<budgetId>`). The header carries the fiscal year, the project and the forecast's status — **Draft**, **Pending**, **Active** or **Rejected**.

![Forecast details](images/Forecast1.png)

### Month by month

The body is the year laid out month by month, with a **Total** column at the end of each row:

| Row | What it holds |
|-----|---------------|
| **Budget** | The allocated budget, spread across the year |
| **Spend** | Actual spend per month |
| **Forecast** | The forecast currently in force |
| **Variance** | Forecast against spend — positive in green, overspend in red |
| **Projected Cost** | The projected trend per month |
| **Requested Change** | The change awaiting approval, where one has been requested |
| **New Forecast** | The values you are proposing, editable while the forecast is not pending approval |

The chart above the table plots the same year with three series — **Budget**, **Current forecast** and **New forecast** — so the effect of a proposal is visible before you submit it.

### Requesting a change

1. Edit the **New Forecast** figures for the months concerned
2. Give a reason in **Reason for Forecast Changes** — the placeholder reads *Provide context for the changes*
3. Click **Request Approval**. The button stays disabled until something actually changes

**Request Approval** sends the change for review. A change within the project's escalation threshold on the [budget](Budgeting.md) is approved automatically; anything above it waits for a Workspace Admin or Workspace User.

### Approving or rejecting

A forecast waiting for approval shows as **Pending**. A reviewer with full access to the project sees the proposed figures, the **Reason for Approval or Rejection** field (*Please provide a reason for your action*), and two buttons:

- **Approve** — accepts the new forecast. Disabled when no changes are detected
- **Reject** — turns the request down

Either way a reason is recorded with the decision, so the trail explains itself later.

Once approved, the new forecast takes effect: the month rows, the table on the Forecast page and the summary cards all update.

### Change Logs

The **Change Logs** at the foot of the details page are the history of that forecast — each entry with its status (**Approved**, **Pending**, **Rejected** or **Cancelled**), who made the change and the comment they left. Use it to answer why a number moved, and who agreed to it.

---

## Related

- [Financials overview](Financials.md)
- [Budgets](Budgeting.md) — the allocation, the escalation threshold and the lock
- [Analysis](MultiCloudBillingHub.md) — the cost the forecast is compared against
- [Cost Types](CostTypes.md) — which cost measure is behind the numbers
