# Chart Builder

Chart Builder lets you create your own charts from your cost data and place them on your Home Page and dashboards, alongside the built-in [Dashboards](Dashboards.md).

!!! note "Availability"
    Chart Builder is enabled per deployment. If you don't see **Dashboard → Chart Builder**, it is not switched on for your environment. To build charts your role also needs permission to create them; otherwise you can only view them.

## Open Chart Builder

In the left navigation, click **Dashboard → Chart Builder**. The page lists your charts.

![Chart Builder list](images/chart-builder-list.png)

- **Created By Me** lists your charts. **Shared In Workspace** lists every chart shared with the workspace, including your own.
- The columns show each chart's **Title**, **Type**, **Data**, **Who sees it**, **Owner**, and **Last updated** date.

## Create a Chart

Click **Create Chart** (or **Add Chart** on a dashboard). Fill in **Chart settings** on the left; the **Preview** on the right updates as you go.

![New chart page with settings and preview](images/chart-builder-new.png)

### 1. Title and description

A title is required (up to 80 characters). The description is optional (up to 200).

### 2. Data

Pick the dataset, for example **Cost** or **AI cost**. The list depends on your workspace, and it decides which measures and fields you can use.

### 3. Chart type

| Type | Use it for |
|------|------------|
| **KPI** | A single headline number |
| **Bar** (default) | Comparing values |
| **Grouped Bar** / **Stacked Bar** | Comparing values split by a legend |
| **Line** / **Area** | Trends over time |
| **Table** | Rows and columns, including pivots |

### 4. Measure

Choose a **Measure** and an **Aggregation** (such as Sum, Average, Minimum, Maximum, or Count, depending on the field). A **Table** can have up to 10 measures using **Add measure**.

### 5. X-axis

Not used for KPI charts.

- **Date** axis: choose the **Time grain** (Day, Week, or Month).
- **Category** axis: show all values or the top N (1 to 50, default 10), choose the order, and optionally group the rest as **Others**.
- For long names, select **Horizontal bars**.

### 6. Legend, or KPI settings

The legend sets what each colour means. It is required for Grouped and Stacked Bar charts, and can show top values, values you choose, or all values (up to 20). Tables can also **Pivot** the X-axis or legend values into columns.

For a **KPI** chart, this step is **KPI settings**: show the total or the top item, compare with the previous period or the same period last year, and set an optional target.

### 7. Default date range

**Last 7 days**, **Last 30 days** (default), **Month to date**, **Previous month**, or the last **3**, **6**, or **12 months**.

### 8. Additional filters

Click **Add Filter** (up to 10), then pick a field, a condition (**Is any of**, **Is none of**, or **Equals**), and the values.

### 9. Where it appears

- **Who can see it**: **Only me** (default) or **Everyone in this workspace**. Only Workspace Admins and CloudPi Administrators can share; other users' charts are private.
- **Add it to**: your **Home** page and dashboards. Leave it as **Chart Builder only** to keep it off other pages. Project Admins and Project Users aren't offered Executive dashboards, and the Databricks dashboard is offered only when Databricks is connected.

Click **Save Chart**. Fix any settings marked in red first. Each user can have up to 200 charts.

## View a Chart

Click the eye icon. You can try another **Date range** without changing the saved chart.

![Viewing a saved table chart](images/chart-builder-view.png)

## Choose Where a Chart Appears

Click the **Where it appears** icon, select your Home page or dashboards, then click **Done**.

![Where it appears dialog](images/chart-builder-where.png)

On a Home page or dashboard, the chart card's menu also lets you edit the chart (if you own it), change where it appears, or remove it from that page. Removing it keeps the chart in Chart Builder.

## Edit, Duplicate, or Delete

- **Edit** (your own charts; Workspace Admins and CloudPi Administrators can also edit a shared chart by viewing it and clicking **Edit Chart**): **Save changes** updates the chart everywhere it appears. **Save as new** creates a copy that is not placed on any page.
- **Duplicate**: creates a copy named "Copy of …". For someone else's shared chart, use this to make your own editable version.
- **Delete**: removes the chart from every page it appears on. Workspace Admins and CloudPi Administrators can also delete shared charts.

![Delete chart confirmation](images/chart-builder-delete.png)

## Related Pages

- [Dashboards](Dashboards.md)
- [Role-Based Access Control](rbac.md)
