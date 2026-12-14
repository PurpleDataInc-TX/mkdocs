# Analysis

!!! note
    In earlier releases this menu was called **Billing Hub**.

Welcome to your central billing command center! The CloudPi **Analysis** menu offers a comprehensive solution for managing and analyzing billing data across various Cloud Service Providers (CSPs). This hub allows you to create tailored billing views to monitor expenditures based on different dimensions like services, service groups, and user-defined cost tags.

---

## Key Features

**Billing Analysis** - Delivers insights to optimize your cloud spending with multiple analysis types

**Customizable Billing Views** - Easily configure views based on specific dimensions to better understand your cloud expenses

**Invoice Customization and Delivery** - Customize and automatically generate invoices tailored to your organizational needs

**Managed Cloud Services Provider Support** - Receive specialized billing services designed for Managed Cloud Service Providers

---

## Billing Analysis

Billing Analysis delivers insights to optimize your cloud spending. It provides powerful visualization and tabular views to help teams understand cost patterns, detect anomalies, and identify optimization opportunities.

### Accessing Billing Analysis

1. From the left navigation menu, click on **Analysis**
2. Select **Billing Analysis**
3. The Billing Analysis page opens with Quick Filters and visualization options

### Quick Filters

The Quick Filters bar at the top of the page holds the filtering controls. You set them once, click **Apply**, and the chart and table refresh.

| Filter | Options | Notes |
|--------|---------|-------|
| **Analysis Type** | Cost / Anomaly / Trend / Comparative / Budget / Optimization / Preset / Savings | The first control on the Quick Filters row. See [Analysis Types](#analysis-types) |
| **Projects** | Multi-select from your assigned projects | Not shown for Cost, Trend or Comparative, which report across your whole billing scope. Shown for the other types, several of which need at least one project — see [Which analysis types are available](#which-analysis-types-are-available) |
| **Granularity** | Daily / Weekly / Monthly | How time-series data is bucketed. Not shown for Trend (monthly only), Anomaly, Budget or Optimization |
| **Date Range** | Depends on the analysis type — see [Date range presets](#date-range-presets) | Not shown for Budget or Comparative — those set their own periods. Locked to the current month for Optimization |
| **Group By** | Service Name, Region, Sub Account and more — plus your tags and your Cost Assignment Dimensions | The primary grouping. It drives the chart and is the first level you drill from. Not shown for Budget or Preset, whose grouping is fixed |
| **Tag Key** / **Tag Values** | Your tag keys and their values | Appear only when **Group By** is set to a tag. The key is required; leaving values empty shows every value for that key |
| **Preset Report** | Your available preset reports | Preset analysis only |
| **Top N** | Top 5 / Top 10 / All | Cost, Anomaly and Comparative only. Caps how many items the chart draws, rolling the remainder into *Others*. Takes effect immediately, without **Apply** |


Filter selections persist as you move between pages within the same session, so you do not lose your setup if you navigate away and come back.

#### Cost type and provider

Billing Analysis has no **Cost Type** or **Cloud Service Provider** filter. Totals use your workspace's configured cost type, shown at the top right. To compare providers, group by **Host Provider** or **Service Provider**.

#### Default filter state

Opening Billing Analysis without changing anything gives you:

| Control | Default |
|---------|---------|
| Analysis Type | **Cost Analysis** |
| Group By | **Service Name** |
| Granularity | **Monthly** |
| Date Range | **Month to Date** |
| Top N | **10** |
| Cost Type | Your workspace's configured cost type |

#### Date range presets

The presets offered depend on the analysis type and, for some, on the granularity:

| Analysis type | Presets |
|---------------|---------|
| Cost | Last 7 Days and Last 15 Days (Daily only), Month to Date, Quarter to Date, Year to Date (Monthly only), Custom |
| Trend | Month to Date, Quarter to Date, Year to Date, Custom |
| Anomaly | Last 7 Days, Last 14 Days, Last 30 Days, Custom |
| Optimization | Locked to Current Month |
| Savings, Preset | Last 7 Days and Last 15 Days (Daily only), Current Month, Previous Month, Last 3 Months, Custom |

There is no maximum length for a Custom range.

### Analysis Types

The Analysis Type selector provides eight different ways to look at your billing data. Each type drives a different chart, a different default set of dimensions, and (for some types) a different summary panel.

#### Which analysis types are available

You may not see all eight. The list is filtered two ways:

- **By what your workspace has configured.** The available types are served from the backend catalogue, so a type with nothing configured behind it does not appear. Anomaly and Preset always show.
- **By whether you have projects.** With no projects assigned, only **Cost**, **Anomaly**, **Trend** and **Comparative** appear — those can report organisation-wide. Budget, Optimization, Savings and Preset all need a project scope.

![Analysis Type selector with the available analysis types](images/analysis-type-selector.png)

#### 1. Cost Analysis

Resource-level cost detail with time-series visualization. This is the everyday workhorse view: pick a primary dimension (Service Name, Account, Region, etc.) and you get a chart of costs over the date range, plus a detailed table grouped by that dimension.

**What's on the page:**

- **Chart** — Bar / Stacked / Area / Line. Click the chart-type buttons in the top-right corner of the chart to switch between them. Each series corresponds to one value of the Primary Group By (e.g., one bar per service).
- **Detailed Data** table — one row per dimension value, plus a Grand Total row. The columns visible are configurable via the **Columns** dropdown above the table; you can add Region, Account, or any other dimension as additional columns.
- **Search this page** — quick filter inside the table.
- **Pagination** — Rows per page (default 10) and standard page navigation.

**Use Cost Analysis when** you want to break down spend by an arbitrary dimension over a time window — what services cost most this month, which accounts grew the most, where is regional cost concentrated, and so on.

![Cost Analysis chart](images/analysis-cost-analysis.png)

#### 2. Anomaly Analysis

Detect unusual spending patterns and cost spikes across your cloud environment.

**Features:**

**Cost Trend: Service** - Area chart showing monthly cost breakdown by service (Top 10) 

- Displays Billed Cost over time with color-coded services
- Interactive legend - click on service names to show/hide specific services
- Services include: Virtual Machines, Virtual Network, Load Balancer, Azure SQL Database, Azure Private Link, Storage Accounts, etc.

**Detailed Data Table:**

Below the chart, a detailed table shows:

**Service** - Name of the cloud service

**Billed Cost (by month)** - Cost for each month

**Spike** - Indicates if there was a cost spike

**Total** - Total billed cost for the service

![Anomaly Analysis chart](images/analysis-anomaly-analysis.png)

#### 3. Trend Analysis

Monthly cost trends with moving average and cumulative totals to understand spending patterns over time.

**Features:**

**Cost Trend Chart** - Line chart showing monthly trend analysis

**Actual Cost** - Real spending for each period

**Cumulative** - Running total of costs over time

**Moving Average** - Smoothed trend line to identify patterns

**Detailed Data Table:**

**Service** - Name of the cloud service

**Actual** - Actual cost for the period

**Mov Avg** - Moving average cost

**Cumulative** - Cumulative total cost

![Trend Analysis chart](images/analysis-trend-analysis.png)

#### 4. Comparative Analysis

Compare costs across multiple time periods to identify changes and growth patterns.

**Features:**

**3-Month Comparison** - Compare costs across three consecutive months (e.g., Nov 2025 → Dec 2025 → Jan 2026)

**Comparative Analysis Chart** - Grouped bar chart showing period comparison for top dimensions

**Interactive legend** - Show/hide specific months

**Detailed Data Table:**

**Service** - Name of the cloud service

**Month 1 Cost** - Cost for first comparison month

**Month 2 Cost** - Cost for second comparison month

**Difference ($)** - Dollar difference between periods

**Change (%)** - Percentage change (highlighted in red for increases, green for decreases)

**Month 3 Cost** - Cost for third comparison month

The table highlights significant changes:
- **Red badges** indicate cost increases (e.g., +411.62%)
- **Green badges** indicate cost decreases (e.g., -85.04%)

**Use Comparative Analysis when** the question is *"what changed?"* rather than *"what are we spending?"* — month-end reviews, explaining a bill that jumped, or checking whether an optimisation actually took effect. It answers with a period-over-period difference and a percentage per service.

Use [Cost Analysis](#1-cost-analysis) instead when you want the current picture at resource level: what is running, what it costs, and where the money sits right now. A rough rule — Cost Analysis for *how much*, Comparative for *how much more (or less) than before*. Comparative sets its own three-month periods, which is why the Date Range control is hidden while you are in it.

![Comparative Analysis chart](images/analysis-comparative-analysis.png)

#### 5. Budget Analysis

Track budget consumption and compare actual spending against allocated budgets. Use this view to see at a glance whether projects are on track, where forecasted spend will land, and which periods are over or under budget.

!!! note "Requires configured budgets"
    Budget Analysis only works if budgets have been set up for your projects. If no budgets are configured, the page shows a message prompting you to configure them first. See your administrator if you have permission to create budgets.

**What's on the page:**

A fiscal-year selector (e.g., **FY 2026 (Jan–Dec)**) in the top-right scopes everything below to that fiscal period.

**Budget Performance Overview** — four KPI cards:

| Card | Shows |
|------|-------|
| **Total Budget** | Total allocated budget for the period |
| **Total Cost** | Current actual spend, with an **On Track** / **Off Track** badge based on pace vs. budget |
| **Total Forecast** | Forecasted spend for the remainder of the period |
| **Projected Cost** | Total expected spend for the full period (current + forecast). A warning icon appears if the projection exceeds the budget |

**Budget Utilization** — progress bar showing spend as a percentage of budget (e.g., *$336.8 / $500.0 (67%)* with *$163.28 remaining*).

**Budget vs Spend chart** — a multi-series line chart spanning the fiscal year. Four series:

- **Budget** — the allocated monthly budget line
- **Spend** — actual spend per month (already incurred)
- **Forecast** — predicted spend for upcoming months
- **Projected** — total trajectory line combining actual and forecast

Click any series in the legend to show or hide it.

**Budget Variance Details** — table at the bottom showing one row per budget period (or per project, depending on the budget definition):

| Column | Description |
|--------|-------------|
| **Period** | Project or period name |
| **Budget Allocated** | Budget assigned to this period |
| **Spend** | Actual spend so far |
| **Forecast** | Predicted remaining spend |
| **Projected Cost** | Total projected spend |
| **Variance Amount ($)** | Dollar difference between budget and projected cost |
| **Variance Percentage (%)** | Percentage difference |
| **Remaining Budget** | Budget left if projection holds |
| **Status** | **Under Budget** / **On Track** / **Over Budget** badge |

The **All Statuses** filter above the table lets you narrow to only Over Budget rows when reviewing problem areas.

**Use Budget Analysis when** you want to monitor financial performance against allocated budgets, identify projects trending over budget before they breach, and review month-by-month variance for FinOps reporting.

![Budget Analysis with its summary cards](images/analysis-budget-analysis.png)

#### 6. Optimization Analysis

Identify cost optimization opportunities and track realized savings.

**Features:**

**Optimization Savings Summary Cards:**

| Card | Shows |
|------|-------|
| **Total Savings** | TRUE Savings plus remaining savings |
| **TRUE Savings** | Savings captured through automation |
| **Estimated Savings** | Savings available to capture |
| **Realization Rate** | The current rate against its target |

**Savings Opportunities by Service:** a grouped chart of the top 10 items, showing **Estimated Savings**, **TRUE Savings** and **Remaining Opportunity**.

**Breakdown table:** the same three figures for each item, which you can export to CSV.

![Optimization Analysis summary](images/analysis-optimization-analysis.png)

#### 7. Preset Analysis

Preset Analysis lets you open a pre-configured report dashboard rather than starting from scratch. CloudPi ships with several built-in system preset views for common use cases (e.g., "Monthly cost by service", "Top spending accounts last 30 days"), and any custom views you save also appear here.

**What's on the page:**

- A list of available presets — system presets first, then your custom saved views
- Each preset shows the analysis type, primary grouping, and date range it was saved with
- Selecting a preset loads its full configuration (filters, chart, dimensions) instantly

**Notes:**

- System presets are read-only. To keep your own copy, change the filters and use **Save as View** — see [Managing Billing Views](#managing-billing-views).
- You can delete custom views on the [Billing Views](#billing-views) page.

**Use Preset Analysis when** you want to start from a known good configuration without setting filters by hand, or when your team has a standard set of reports you want everyone to use.

#### 8. Savings Analysis

Savings Analysis reports **TRUE Savings** — money not spent because a schedule or a workflow actually stopped, resized or removed something. Each figure is verified against the resource's baseline rate rather than estimated, so this is a record of realised savings, not an opportunity list.

For potential savings you have not acted on yet, use [Optimization Analysis](#6-optimization-analysis) instead.

**Summary cards** across the top:

| Card | Shows |
|------|-------|
| **TRUE Savings** | Total verified savings across all sources |
| **Scheduler TRUE Savings** | The portion produced by schedule actions |
| **Workflow TRUE Savings** | The portion produced by workflow automations |

**Trend chart** — savings accrued over the selected date range, so you can see when automation started paying off.

**Detail table** — resource-level records behind the totals. The table is sortable (newest savings date first by default) and paged. Which columns appear follows your **Group By** selection; change Group By and the column set resets to the default for that grouping.

**Notes:**

- Savings Analysis needs a project scope — it does not appear at organisation level.
- If you select more than one project, the page reports on the first one and shows a banner saying so.
- There is no Cost Type control here; savings always total on your workspace's configured cost type.

**Use Savings Analysis when** you need to show what automation has actually saved — a monthly savings report, or evidence that a scheduling policy is worth keeping.

### Cost Assignment Dimensions

Choose **Group By → Dimensions** to group costs by the elements of one of your Cost Assignment dimensions, and drill from there into sub-dimensions.

### Drilling into the Data

Filters narrow what you are looking at. **Drill-down** lets you move through it — start from a high-level total and step inward until you reach the specific resource, account, or tag behind a cost.

Drill-down is available on **Cost**, **Anomaly**, **Trend**, and **Comparative** analysis, and behaves the same way in each.

#### Starting a Drill

Click a row in the results table to drill into it. A hint beside the table title — **↳ Click a row to drill down** — marks the table as interactive.

You choose the column to break the row down by at the moment you drill — there is no drill path to set up in advance:

- Clicking a row opens a **Drill by** menu. Search it (*Search columns and tags…*) or pick a column, and the chart and table regroup the clicked item by that column.
- Rows also carry a **⋯** button (**Drill options**) that opens the same menu.
- When you are walking a Cost Assignment Dimension and a row has a sub-dimension beneath it, the row shows **Drill ›** followed by the sub-dimension's name instead of the **⋯**; clicking the row steps into that sub-dimension.

Each drill narrows the chart and the table together, so both always describe the same slice of spend. Your Quick Filters stay applied throughout.

#### Following Your Path

Once you drill in, a breadcrumb strip appears above the chart showing the path you have taken. It is hidden at the top level, so its presence tells you at a glance that you are viewing a subset rather than the full total.

Use the breadcrumbs to move back:

- Click any earlier step to return to that level, discarding the steps after it.
- Click the **home** icon at the start of the trail to return to the top level.
- Use the **undo** control to step back one level at a time.

#### When a Level Has No Data

If you drill into something with no matching spend, CloudPi shows a short message in place of the chart explaining that the level is empty, rather than an empty chart. Step back and choose a different path.

#### Sharing and the Browser Back Button

On **Cost Analysis**, your drill path is reflected in the page address. This means the browser **Back** button retraces your drill steps, and copying the address shares the exact view you are looking at, drill path included.

Other analysis types keep your drill position for the session but do not put it in the address, so **Back** leaves the page instead of stepping back a level. Use the breadcrumbs to navigate in those views.

### Managing Billing Views

A **billing view** is a saved configuration — analysis type, filters, projects, and grouping — that you can reload in one click. View actions are in the **⋮** (**View actions**) menu next to the **Select a billing view** dropdown. Which actions you see depends on your permissions.

#### Save as View

1. Configure your filters and load the results.
2. Open the **⋮** menu and click **Save as View**.
3. Enter a name and click **Save**.

The view name is required. You don't have to select a project.

#### Select a Billing View

1. Click the **Select a billing view** dropdown.
2. Choose a view. Its saved filters are applied.

#### Update a View

1. Load your view.
2. Open the **⋮** menu and click **Edit View**.
3. Make your changes and click **Update**.

If you change the filters of a loaded view without using **Edit View**, **Save as View** creates a new view and leaves the original as it was.

#### Share or Schedule a View

With a saved view loaded and unchanged, the **⋮** menu also offers **Share**, **Schedule** and **Manage all schedules**.

!!! note "Views with inaccessible projects"
    If a saved view references a project you no longer have access to (e.g., your role was changed), the view loads with only the projects you can still see, and a warning notes which projects were excluded.

### Understanding the Interface

**Chart Interactions:**

**Legend Toggle** - Click on items in the legend to show/hide specific data series

**Hover** - Hover over chart elements to see detailed values

**Pagination** - Use pagination controls in tables (Rows per page, Page navigation)

**Data Export:**

- Click the download icon in the Detailed Data section to export table data

---

## Shared Costs

The separate Shared Costs page has been removed. To split a cost across projects, create a **Shared Allocation** rule under **Cost Assignment → Rules** — see [Split shared cost across projects](CostAssignment.md#split-shared-cost-across-projects-shared-allocation).

---

## Billing Views

The **Billing Views** page (**Analysis → Billing Views**) lists your saved billing views.

| Column | Description |
|--------|-------------|
| **Billing View name** | Click it to open the view in Billing Analysis |
| **Analysis Type** | The analysis type the view was saved with |
| **Status** | Current status of the view |
| **Actions** | **Delete**, if your role allows it |

To delete a view, click the **Delete** icon on its row and confirm.
