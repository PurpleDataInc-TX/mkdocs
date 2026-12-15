# Landing Page

The landing page is your starting point after you sign in — a workspace launcher that lets you jump into the CloudPi areas you use most. From anywhere in CloudPi, click the logo in the upper-left, or the workspace name next to it, to return to this screen.

![Landing page tiles](images/landing-page.png)

## Tiles

The landing page greets you by name and shows tiles that open the corresponding CloudPi area. Click **Open** on a tile.

| Tile | Opens |
|------|-------|
| **Home Page** | The [Workspace Home Page](#workspace-home-page) dashboard |
| **My Reports** | Reporting dashboards and saved views — see [Dashboards](Dashboards.md) |
| **Onboarding** | Cloud onboarding and data-collection setup — see [Cloud Onboarding](CloudOnboarding.md) |
| **Cost Assignment** | Cost allocation rules and project setup — see [Cost Assignment](CostAssignment.md) |
| **Projects** | Your assigned projects (shown to Project Users in place of Cost Assignment) |
| **Billing Analysis** | Cost analysis views — see [Analysis](MultiCloudBillingHub.md) |
| **Admin Settings** | Workspace administration — see [Admin Settings](AdminSetting.md) |

Below the tiles, a separate row of **Learn Cards** links to the **User Guide** (this documentation), **Videos**, and **Blogs**. This row can be hidden.

!!! note "Tiles vary by role"
    The exact set of tiles you see is determined by your CloudPi role. For example, CloudPi Administrators see only platform tiles (Onboarding, Admin Settings) since they have no access to customer billing data, Project Admins do not see Onboarding, and Project Users see neither Onboarding nor Admin Settings.

    For a full breakdown of what each role sees, including screenshots of the landing page logged in as each role, refer to [What Each Role Sees](rbac.md#what-each-role-sees) in the RBAC documentation.

## Workspace Home Page
The workspace Home Page provides an overview of cloud cost, budget, and optimization signals.

### What You Can Do on the Home Page
- Monitor spend, budget health, and optimization savings
- Change the analysis period with **Select Period** (for example, `Current Month`)
- Identify items that need attention (for example, budget variance or forecast accuracy)
- Navigate to other modules using the left navigation

### Home Page Sections
The content can vary by role, data, and your widget settings.

#### Spend summary
The banner at the top shows **Total Cloud Spend** for the period and its providers, with **Projected Cost**, **Cost Vs Budget**, and **Change Vs Prev Month**.

#### Widgets

| Widget | What it shows |
|--------|---------------|
| **Spend at a Glance** | Total, assigned and unassigned spend for the period, with a breakdown by provider. Only your onboarded providers count towards the total, and AI spend is shown as a share of it rather than added to it |
| **Budget Health** | **Financial Health Score**, **Budget Variance %**, and **Forecast Accuracy** against their goals |
| **Optimization Savings** | **Total Savings Impact**, **Optimization Rate**, **Estimated Savings**, and **TRUE Savings** |
| **Cost By Projects** | Trend chart, as a line or bar |
| **Budget Summary** | Budget chart |
| **Cost By Category** | Spend and share for each service category |
| **Recommendations Summary** | Optimization opportunities to review |
| **Alerts** | Current alerts |

![Home Page with the spend summary, widgets, and Customize button](images/home-page-overview.png)

### Customizing the Home Page

The Home Page is fully customizable per user. Click **Customize** at the bottom-right corner of the page to open the **Widget Configuration** panel, where you decide which widgets appear on your Home Page, change their order, and pull charts in from other dashboards.

**What you can do from the Widget Configuration panel:**

- **Arrange Widgets** — drag widgets to change their position on the page
- **Add Report Chart** — pull a chart from a different dashboard so it shows up on your Home Page
- **Save Layout** — store your customized arrangement so it persists across sessions
- **View Details** — see how many widgets are currently visible (e.g., *8 visible*)

**Widget Visibility toggles** — turn individual widgets on or off. Toggles are grouped by category (scroll the panel to see them all):

| Category | Widgets in this group |
|----------|----------------------|
| **Cost KPIs** | Spend at a Glance |
| **FinOps KPIs** | Budget Health |
| **Optimization KPIs** | Optimization Savings |
| **Charts** | Cost By Projects, Budget Summary |
| **Lists** | Cost By Category, Recommendations Summary, Alerts |

![Widget Configuration panel with category groups and toggles](images/home-page-customize.png)

To revert all customizations, click **Reset to Default** at the bottom of the panel.

### Recommendations and Health Signals
When reviewing recommendations and health widgets:

- Select a recommendation to open details and next steps.
- Use the widget menu (three-line/ellipsis menu) for available actions such as filtering or viewing more detail.
