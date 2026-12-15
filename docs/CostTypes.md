# Cost Types

CloudPi reports the same spend in three ways. Each cost type is a different measure of the same invoice line, and which one you use depends on the question you are asking.

| Cost type | What it measures |
|-----------|------------------|
| **Billed Cost** | Cost after discounts and credits — what the bill came to |
| **Effective Cost** | The actual charges after adjustments, which is what a shared-cost or chargeback view is built on |
| **List Cost** | List price before any discount, useful as a comparison point |

The default is the cost type configured for the workspace (carried in the sign-in token as `billType`, falling back to **Billed Cost** when none is set), so it varies by workspace and is not always **Billed Cost**.

---

## Where Cost Types Are Used

| Place | How it appears |
|-------|----------------|
| **[Analysis](MultiCloudBillingHub.md) → Billing Analysis** | The **Cost Types** checkbox group in **Advanced Filters**, and as the cost column in the table and the measure on the chart. Each cost type you select becomes its own column and its own chart series |
| **Saved views and dashboards** | A view or dashboard widget carries the cost type it was built with |
| **[Cost Assignment](CostAssignment.md) → Rules** | Each rule shows a read-only **Billing Type** that follows the workspace's cost type |

---

## What Cannot Be Changed

The three types are fixed:

- They are not a list you can add to — there is no way to create a cost type, because each one corresponds to a field the billing data actually carries
- In the **Cost Types** selector at least one type has to stay selected. When only one is left, its checkbox is disabled, so you cannot end up with a view that has no cost measure
- The type a workspace uses by default is a system-level setting; ask your CloudPi administrator if you need it changed

---

## Which One to Use

- **Billed Cost** for what the finance team reconciles against, and for chargeback
- **Effective Cost** for savings and optimization work, which may be a better fit when credits and amortization matter (what each includes depends on the billing data)
- **List Cost** for pricing comparisons and capacity planning, where you want the undiscounted rate

If two pages disagree on a figure, check the cost type each is using before treating it as a discrepancy — mixing the three is the usual cause.

---

## Related

- [Analysis](MultiCloudBillingHub.md) — where cost types are chosen and reported
- [Cost Assignment](CostAssignment.md) — rules that assign cost by billing type
- [Budgets](Budgeting.md) and [Forecasts](Forecast.md) — spend against allocation
- [Glossary](Glossary.md) — CloudPi terminology
