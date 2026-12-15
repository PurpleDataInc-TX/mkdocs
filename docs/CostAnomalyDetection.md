# Anomalies

## Overview

Cost anomalies are days when spend moves well outside its normal pattern. Examples are a service that suddenly costs twice as much, or an account whose spend drops to almost nothing. CloudPi watches your billing data for these movements so that you can investigate them before they reach the invoice.

CloudPi finds anomalies in three places. Each one answers a different question:

| Where | What it answers | How it runs |
|-------|-----------------|-------------|
| **[Analysis → Anomalies](#the-anomalies-page)** | "What unusual cost changes happened, and which ones have we dealt with?" | Detection runs once a day for the whole workspace. Results are kept so that you can triage them |
| **[Billing Analysis → Anomaly Analysis](#anomaly-analysis-in-billing-analysis)** | "Which days in this period were unusual, and what caused them?" | Detection runs on the fly for the data you are viewing |
| **[Cost anomaly policy → Recommendations](#anomaly-alerts-through-policies-and-workflows)** | "Tell me, or open a ticket, when a project's cost spikes." | The policy runs and creates recommendations that your workflows act on |

```text
Analysis
  ├── Billing Analysis  → Analysis type: Anomaly Analysis   (explore)
  └── Anomalies                                             (triage)
        ├── Anomalies
        ├── Suppression Rules
        └── Detection Settings
Automation → Policy and Workflow → cost anomaly policy → Recommendations   (alert and act)
```

![Cost Anomalies page](images/anomalies-page.png)

## Before You Begin

- [ ] At least one cloud project is connected and its billing data is syncing into CloudPi.
- [ ] You have at least **7 days** of billing history. Detection compares each day against a baseline of earlier days, and a series with fewer than 7 baseline days is skipped.
- [ ] The Anomalies page is shown unless your deployment turns it off with the build/runtime flag `VITE_COST_ANOMALY_UI` (on by default). If you cannot find it, ask your administrator.
- [ ] To change detection settings, you need write access to the **Anomalies** feature. Users who can only view do not see the **Detection Settings** tab.

!!! note "On by default"
    Cost anomaly detection is enabled for every workspace. No setup is needed to start seeing anomalies. The first results appear the day after billing data is available.

## The Anomalies Page

Open **Analysis → Anomalies**. The **Cost Anomalies** page lists every unexpected cost spike and drop that CloudPi has detected against your rolling baseline. You triage, acknowledge and suppress anomalies from this page.

### How Detection Works

Detection runs **once a day for each workspace**, after that day's billing data has finished loading. It checks **yesterday's** cost, because today's billing data is not yet complete.

For each monitored dimension (for example, each account, service or region), CloudPi:

1. **Builds a baseline** from the average and the normal variation (standard deviation) of the previous *Lookback days* (default **14**).
2. **Compares yesterday's cost to the baseline.** It flags the day when the cost is far from the average, as set by the **Detection method**:
    - **Sigma.** The cost is more than *Sigma multiplier* standard deviations from the average. The default is **3**.
    - **Percentage threshold.** The cost differs from the average by more than *Percent threshold*. The default is **20%**.
    - **Both.** The day is flagged when **either** check is met. This is the default.
3. **Ignores small changes.** An anomaly is kept only if the change is at least **Min delta (USD)** (default **$50**) **and** at least **Min delta (%)** (default **10%**). This stops tiny line items from creating noise.
4. **Marks the direction.** A cost above the baseline is a **Spike**. A cost below it is a **Drop**. Both directions are always detected.
5. **Scores the severity.** See [Severity](#severity).

Anomalies are linked together where possible. A service anomaly is linked to the anomaly on its account, so you can see whether one change explains another.

### Severity

Severity reflects how large the change is compared with your minimum thresholds. The score multiplies two ratios: the dollar change divided by *Min delta (USD)*, and the percentage change divided by *Min delta (%)*. Two weights can raise it further:

- The **Environment weight** applies when the resource carries your production tag (default `environment = prod`, weight **2.0**).
- The **Criticality weight** applies when the resource carries your critical tag (default `service_criticality = critical`, weight **1.5**).

| Score | Severity |
|-------|----------|
| Above 10 | **Critical** |
| Above 4 | **High** |
| Above 1 | **Medium** |
| 1 or below | **Low** |

**Example:** with the default settings, a service that jumps by $500 (+50%) scores (500 / 50) × (50 / 10) = 50, so it is **Critical**. A $60 (+12%) change scores 1.44, so it is **Medium**.

### Summary Cards

| Card | Shows |
|------|-------|
| **Total Anomalies** | All anomalies that match the current Dimension, Direction and date filters |
| **Open** | Anomalies that no one has acted on yet, for the same filters |
| **Critical / High** | Open or acknowledged anomalies with the two highest severities, for the same filters |
| **Cost Increase (this page)** | The total extra spend from open or acknowledged spikes on the page you are viewing. Drops are shown separately |

The three count cards ignore the **Status** and **Severity** filters, so they always give an overview across statuses.

### Filtering the List

Use the filter bar above the table to narrow the list:

| Filter | Options |
|--------|---------|
| **Status** | All Statuses, Open, Acknowledged, Suppressed, Resolved |
| **Severity** | All Severities, Critical, High, Medium, Low |
| **Dimension** | All Dimensions, Organization, Cloud Provider, Account, Service, Region |
| **Direction** | All Directions, Spike, Drop |
| **From / To** | The date range of the anomalies |

Click **Reset** to clear all filters.

The table shows **Severity**, **Status**, **Direction**, **Dimension**, **Provider**, **Period**, **Expected** (baseline cost), **Actual** (cost on the day), **Delta** (the difference) and **Actions**. It shows 25 rows per page by default. You can switch to 10, 50 or 100 rows.

### Investigating an Anomaly

Click an anomaly row, or its eye icon, to open its detail panel.

![Anomaly detail panel](images/anomaly-detail-drawer.png)

The panel shows:

- **Where the anomaly happened:** Dimension, Cloud Provider, Account, Service and Region.
- **How large it is:** Period, Expected, Actual and Delta.
- **Why it was flagged:** Detector, Deviation (how far the cost is from the expected cost, for example *88% lower than the expected $6.47 (14-day average)*), Confidence and a plain-language **Explanation**.
- **The Detection Run** that found it.

### Triage: Acknowledge, Resolve and Give Feedback

Every anomaly starts as **Open**. From the detail panel:

1. Click **Acknowledge** to show that someone is looking into it.
2. Click **Resolve** when the cause has been dealt with. You can resolve an anomaly directly from Open or from Acknowledged.
3. Optionally, record feedback in the separate **Anomaly Feedback** dialog: choose a **Feedback** option (**Valid Anomaly**, **False Positive**, **Expected Change**, **Duplicate** or **Fixed**) and add an optional **Note** (up to 2000 characters).

**Suppress** is available only for **Open** or **Acknowledged** anomalies. **Resolved** and **Suppressed** are terminal statuses.

| Status | Meaning |
|--------|---------|
| **Open** | Newly detected, with no action taken yet |
| **Acknowledged** | Someone is investigating |
| **Resolved** | The cause is understood or fixed |
| **Suppressed** | Covered by a suppression rule |

!!! note "Your triage is kept"
    Anomalies are never resolved automatically. If detection runs again for the same day, an anomaly you have acknowledged, resolved or suppressed keeps its status.

### Suppressing Expected Changes

Some cost changes are expected, such as a planned migration, a month-end batch job or a load test. To stop these changes from being reported:

1. Open the anomaly and click **Suppress**. The **Suppress Anomaly** dialog opens.
2. Set **Suppress from** and **Suppress until**.
3. Check the **Dimension** and **Dimension value** to suppress, for example *Service = Amazon EC2*. They are filled in from the anomaly.
4. Optionally, enter a **Reason** (up to 500 characters) so that your team knows why.
5. Click **Suppress**. The anomaly is suppressed and a suppression rule is created.

The **Suppression Rules** tab lists all of your rules with their **Dimension**, **From**, **Until**, **Reason** and **Status** (Active or Inactive). Click **Add Rule** to open **New Suppression Rule** and create a rule without starting from an anomaly; leaving the dimension blank applies the rule to all dimensions (a wildcard) for the selected window. Use the row actions **Edit window / reason** (opens **Edit Suppression Rule**, where only the window and reason can change) or **Deactivate rule**.

![New Suppression Rule form, opened with Add Rule](images/anomaly-suppression-rules.png)

### Detection Settings

The **Detection Settings** tab controls how sensitive detection is for your workspace. Only users who can update settings see this tab.

![Detection Settings tab](images/anomaly-detection-settings.png)

| Setting | Default | What it does |
|---------|---------|--------------|
| **Lookback days** (7–90) | 14 | How many earlier days form the baseline |
| **Detection method** | Both | Sigma, Percentage threshold, or Both. The option is labelled **Both (sigma AND percentage)**, but the backend flags a day when either check is met |
| **Sigma multiplier** (1–10) | 3.0 | How many standard deviations count as unusual. Lower values find more anomalies |
| **Percent threshold** (1–1000) | 20 | How far from the average, in percent, counts as unusual |
| **Min delta (USD)** | 50 | Changes smaller than this dollar amount are ignored |
| **Min delta (%)** | 10 | Changes smaller than this percentage are ignored |
| **Production tag key / value** | `environment` / `prod` | Tag that marks production resources |
| **Environment weight** (1–10) | 2.0 | Severity multiplier for production resources |
| **Critical tag key / value** | `service_criticality` / `critical` | Tag that marks business-critical resources |
| **Criticality weight** (1–10) | 1.5 | Severity multiplier for critical resources |
| **Detection dimensions** | All | Which levels to monitor: Organization, Cloud Provider, Account, Service and Region. You must select at least one |
| **Include allocated (shared) costs in detection** | On | Whether allocated shared costs are included in the costs that detection checks |

Click **Save Settings**. The new settings apply from the next daily run.

!!! tip "Tuning for less noise"
    If you see too many small anomalies, raise **Min delta (USD)** first. That setting is usually the quickest way to remove noise. To keep only the most extreme movements, raise the **Sigma multiplier** or choose **Sigma** as the detection method.

## Anomaly Analysis in Billing Analysis

Use **Anomaly Analysis** to find the days that stand out in a period and to drill into what caused them.

1. Open **Analysis → Billing Analysis**.
2. Choose **Anomaly Analysis** as the analysis type.
3. Choose a date range: **Last 7 Days** (the default), **Last 14 Days** or **Last 30 Days**. Anomaly Analysis always works with daily figures.
4. Choose the **Group By** dimension the days are grouped by — Service Name, Region, Sub Account Name, Service Category, Resource Name, Resource Group, SKU Meter or a tag. Labels follow each provider's own terms.
5. Optionally, change **Top N** (default 10). The projects the analysis covers come from the **ProjectGroups/Projects** selector; all of your projects are included by default. Advanced Filters is not shown in the current Billing Analysis page, so the filters you have are the analysis controls themselves: the analysis type, the period, the primary dimension and Top N.

![Anomaly Analysis in Billing Analysis](images/billing-analysis-anomaly.png)

The **Anomaly Details** table shows the daily cost of each group. Next to each day's cost, the **Spike** column shows an anomaly icon on unusual days and a dash on other days. Hover over the icon to see whether it is a **Cost Spike** or a **Cost Drop**, the cost on that day, the change and the deviation.

### How Anomaly Analysis Flags a Day

Anomaly Analysis works only on the data you are viewing, so its results can differ from the Anomalies page. A day is flagged when all of the following are true:

- The cost is outside the normal range for that group in the selected period. The range adjusts to how much data is shown: a narrower range for short periods and 3 standard deviations for longer ones.
- The cost changed by at least **25%** from the previous day.
- The cost on that day is at least **$10**.

When more than one cost type is selected, detection uses the first one.

### Drilling Down

Click any row or chart point and choose the column to drill into next. For example, go from a service spike to the regions it happened in, and then to the resources. Use the breadcrumb to step back up.

!!! tip "Save it as a view"
    Save your Anomaly Analysis as a view to reopen it later, or share it on a schedule from **Billing Views**.

## Anomaly Alerts Through Policies and Workflows

To get **notified** about cost spikes, or to open a ticket automatically, use the cost anomaly policy together with a workflow.

1. Go to **Automation → Policy and Workflow** and find the cost anomaly spike detection policy.
2. Click the **Policy** icon on its row — *View details & edit criteria* — to review its parameters.
3. Make sure the policy is enabled.
4. Create or update a **workflow** that matches the policy and adds the actions you want: **Send Email**, **Create Ticket**, **Create Task** or **Trigger Webhook**. See [Policy and Workflow](AutomationPolicies.md).

| Parameter | Default | Meaning |
|-----------|---------|---------|
| **Lookback Period** | 3 | Days of history used as the baseline (3–90) |
| **Scope Levels** | Project | The levels to check. Resource Group checks apply to Azure projects only |
| **Detection Method** | Both (Recommended) | **Sigma**, **Percentage** or **Both (Recommended)** |
| **Sigma Multiplier** | 3.0 | Standard deviations that count as unusual (0.5–5) |
| **Percentage Threshold** | 25 | Minimum percentage change from the baseline (5–500) |
| **Minimum Daily Cost** | 10 | Minimum daily cost, in USD, for a change to count (0–10000) |
| **Detection Direction** | Spike | Spike, Drop or Both |

Which checks a change must pass before a recommendation is created depends on the **Detection Method**:

- **both** (the default): the sigma check, the percentage check **and** the minimum cost.
- **sigma**: the sigma check only.
- **percentage**: the percentage check and the minimum cost.

Note that this differs from **Both** in Detection Settings on the Anomalies page, where either check is enough.

### What Happens When a Spike Is Found

1. CloudPi creates a recommendation under the **Cost Anomaly Detection** service. It describes the spike or drop and the size of the change.
2. The recommendation gets a severity from the percentage change:

    | Change | Severity |
    |--------|----------|
    | 100% or more | Critical |
    | 50% to 99% | Warning |
    | Less than 50% | Info |

3. Your workflow runs its actions, such as an email to the project owner or a ticket in your ticketing tool.
4. View anomaly recommendations, together with all other recommendations, under **Recommendations**.

The same anomaly is not raised twice on the same day. When the anomaly disappears, the recommendation is resolved automatically.

## Troubleshooting & FAQs

### I don't see any anomalies

- Detection needs at least **7 days** of billing history for each dimension.
- Detection runs once a day after billing data loads. A newly connected project shows results only from the following day.
- Your **Min delta** settings may be filtering everything out. Lower **Min delta (USD)** in **Detection Settings**.
- Check that the **Status** filter is not set to a single status, such as Resolved.

### The Anomalies page and Anomaly Analysis show different results

This is expected. The Anomalies page uses the saved **Detection Settings** and a baseline from the previous *Lookback days*. Anomaly Analysis calculates on the fly from the period and grouping you are viewing, using its own fixed thresholds. Use the Anomalies page for triage and Anomaly Analysis for exploration.

### Today's spend is unusual, but it isn't flagged

Detection checks **yesterday**, because today's billing data is still arriving. Today's figures are checked in tomorrow's run.

### Too many anomalies for small services

Raise **Min delta (USD)** and **Min delta (%)**, or suppress the services you expect to fluctuate.

### A planned change keeps showing up as an anomaly

Create a [suppression rule](#suppressing-expected-changes) for the dimension value and the dates of the change.

### I can't see the Detection Settings tab

Only users who can update settings see this tab. Ask your Workspace Admin.

## Glossary

| Term | Meaning |
|------|---------|
| **Baseline** | The average daily cost over the lookback period, used as the expected cost |
| **Expected** | The baseline cost for the day |
| **Delta** | The difference between the actual cost and the expected cost |
| **Sigma (σ)** | One standard deviation, a measure of how much cost normally varies from day to day |
| **Spike / Drop** | A cost above or below the baseline |
| **Suppression rule** | A rule that hides expected changes for a dimension value over a date range |

## Related Documentation

- [Analysis](MultiCloudBillingHub.md)
- [Policy and Workflow](AutomationPolicies.md)
- [Policy Settings](GlobalPolicies.md)
- [Alerts & Notifications](AlertsNotifications.md)
- [Cost Types](CostTypes.md)
