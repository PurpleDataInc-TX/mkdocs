# Dashboards

The Dashboards page shows pre-built executive and cost reports across all of your connected cloud providers. Reports are configured by CloudPi administrators and stored centrally — you select a report, apply filters, and view the rendered charts.

You can't change the built-in report definitions, but you can adjust each report's layout and add charts (see [Customizing a Report](#customizing-a-report)).

## Accessing the Dashboards Page

1. Sign in to CloudPi.
2. From the left navigation menu, click **Dashboard → Dashboards**.
3. The page opens with the **Report Name** dropdown and filter controls at the top, followed by the report. The header shows when the data was **Last synced**.

![Dashboards page — Executive Summary report with KPI cards and charts](images/dashboards-page.png)

The selected report's content appears below the filter bar — KPI cards at the top, then charts and tables. Scroll to see additional charts further down the report.

## Selecting a Report

Click the **Report Name** dropdown to choose which report to view. Reports are grouped by category.

| Category | Report | What it shows |
|----------|--------|---------------|
| **Executive** | **MoM Cost Summary** | Month-over-month cost comparison |
| | **Budget Summary** | Spend against configured budgets |
| | **FinOps** | FinOps performance metrics |
| | **Executive Summary** | High-level KPIs for cloud spend (opens by default) |
| | **Invoice Summary** | Invoices raised for the period, with their totals and status. Month-only presets, since invoices follow billing periods |
| **Cost** | **Cost By Projects** | Spend grouped by project |
| | **Cost By Region** | Spend grouped by cloud region |
| | **Cost By Service Category** | Spend grouped by service category |
| | **Cost by Tags** | Tag coverage and spend grouped by tag |
| **Inventory** | **Cloud Inventory** | Cloud resources across providers |
| **AI** | **AI Cost & Usage** | Cost of AI and machine learning services |
| **Databricks** | **Databricks** | Databricks cost and usage. Shown only when a Databricks account is onboarded |
| **FinOps** | **TRUE Savings** | Savings confirmed by billing data, from schedules and workflows |

## Inside the Executive Summary Report

The report that opens by default is worth knowing card by card, because it is the one most people land on:

| Card | What it shows |
|------|---------------|
| **Total Cloud Spend** | Spend for the period, with **EOM Projected** and the share of the month elapsed |
| **Cloud Provider Savings** | Savings the provider reports back, where the provider publishes them |
| **Third Party Marketplace Purchase** | Spend through cloud marketplaces |
| **Unassigned Cost** | Spend no cost assignment rule has claimed — the number to watch when attribution looks wrong |
| **EOM Projected** | Where the month lands at the current rate |
| **Top Project** and **Top Service** | The biggest single contributors, with the top ten services list beside them |
| **Spend by Account** | Spend split across the accounts behind the projects |
| **AI Spend** and **Cost by Model** | AI cost for the period, with the model and resource breakdown and their DBUs |

## Filters

The filter bar applies to the charts in the selected report. **The filters shown depend on the report.** For example, Executive Summary has **Date Range**, **Top N**, and **Billing Entity**, while Cost By Projects has **Date Range**, **Projects**, **Granularity**, and **Cloud Provider**.

### Date Range

Most reports offer **Current Month**, **Previous Month**, **Last 3 Months**, and **Custom** (pick a start and end date). Some reports differ: **Budget Summary** uses **Fiscal Year**, **MoM Cost Summary** defaults to the last two months, **Cloud Inventory** defaults to the last 14 days, and **Invoice Summary** works in whole months, since invoices follow billing periods.

### Top N

Limits charts and tables to the top items by cost. Options are **Top 5 + Others**, **Top 10 + Others**, and **No Limit**.

### Granularity

Controls how time-series data is grouped. The options depend on the length of the date range:

| Date range | Options |
|------------|---------|
| Fewer than 7 days | **Daily** |
| 7 to 29 days | **Daily**, **Weekly** |
| 30 days or more | **Daily**, **Weekly**, **Monthly** |

### Cloud Provider

Select **All Providers** (default) or a single provider.

### Billing Entity

Filters the report to one billing entity. Use **All Entities** to see every connected entity.

### Projects

A multi-select of the projects and project groups you have access to.

### Tag Filter (Cost by Tags only)

These filters appear when the **Cost by Tags** report is selected.

1. Pick a tag key from the **Group By Tag** dropdown (e.g., `Environment`, `CostCenter`).
2. Optionally pick one or more values in **Filter Values (Optional)** to narrow the report (e.g., `production`, `staging`). Leave it empty to see every value for the selected tag key.
3. The charts in the report refresh to group cost by the selected tag and apply the value filter.

![Tag filter on the Cost by Tags report — Group By Tag and Filter Values dropdowns](images/dashboards-tag-filter.png)

## Customizing a Report

- Where Chart Builder is enabled, click **+ Add Chart** in the page header to add a chart of your own to the report.
- Click **Customize** (bottom-right) to edit the layout. Use **Add chart** to add or remove charts, **Reset** to restore the default, or **Cancel** to discard your changes. Click the button again to save.

## Role-Based Access to Executive Reports

The **Executive** category covers the whole workspace, so it is hidden from Project Admins, Project Users, and anyone whose access is limited to particular projects or project groups.

| Role | Sees Executive reports? |
|------|:---:|
| Workspace Admin | ✓ |
| Workspace User | Only with access to the whole workspace |
| Project Admin | ✗ |
| Project User | ✗ |

If you don't have access, the category is hidden from the **Report Name** dropdown.

For role definitions, see [Role-Based Access Control](rbac.md).

## Cost Type

The current cost type is shown in the page header (e.g., **Effective Cost**) so you can see which cost type the charts are using. The value is set at the **system / client-settings level** by an administrator and cannot be toggled per user from this page.

If your workspace's cost type is changed in client settings, all reports automatically render with the new cost type the next time they are loaded.

## Data Refresh and Empty States

- Charts cache their data for performance. Repeat queries within a short window load instantly from cache.
- If no data matches the current filters, the chart shows an empty state instead of a broken chart.
- If a single chart fails to load, the rest of the report continues to render.
