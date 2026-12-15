---
hide:
  - toc
---

<section class="cp-hero" markdown>
<p class="cp-eyebrow">CloudPi Product Documentation</p>

# Operate Cloud Cost Governance With Less Guesswork

<p class="cp-hero__lead">Connect cloud accounts, validate billing, manage access, and automate cost controls from one documentation hub built for operators, FinOps teams, and administrators.</p>

<div class="cp-hero__actions">
  <a class="md-button" href="Introduction/">Introduction</a>
  <a class="md-button md-button--primary" href="GettingStarted/">Get Started</a>
  <a class="md-button" href="AutomationPolicies/">Explore Policies</a>
  <a class="md-button" href="AutomationOverview/">Explore Automation</a>
</div>
</section>

## Start With a Clear Path

<p class="cp-section-intro">Use the route that matches what you are trying to accomplish right now.</p>

<div class="grid cards" markdown>

-   :material-information-outline: __Read the Introduction__

    ---

    Understand CloudPi concepts, supported providers, integrations, and how to get access.

    [Open introduction](Introduction.md)

-   :material-rocket-launch: __Get access and onboard__

    ---

    Start with account access, workspace validation, provider connection, and billing ingestion.

    [Open getting started](GettingStarted.md)

-   :material-cloud-sync-outline: __Connect your first cloud__

    ---

    Set up AWS, Azure, GCP, Databricks, Anthropic or OpenAI and validate that CloudPi is collecting the right data.

    [Open onboarding](CloudOnboarding.md)

-   :material-chart-box-outline: __Review cost and reporting__

    ---

    Move from raw billing data into billing analysis, billing views, budgets and forecasts.

    [Open analysis](MultiCloudBillingHub.md)

-   :material-robot-outline: __Set up governance and automation__

    ---

    Configure policies, workflows, and the scheduler to turn cloud controls into repeatable actions.

    [Open automation](AutomationOverview.md)

</div>

## Product Areas

<div class="grid cards" markdown>

-   __Cloud Integration__

    ---

    Provider onboarding, provider connections, and the permissions each one needs.

    [Provider connections](ProviderConnections.md)

-   __Analysis__

    ---

    Billing analysis, billing views, and cost anomalies.

    [Analysis](MultiCloudBillingHub.md)

-   __Cost Assignment__

    ---

    Rules, projects, and dimensions — how spend is attributed.

    [Cost assignment](CostAssignment.md)

-   __Financials__

    ---

    Budgets and forecasts.

    [Financials](Financials.md)

-   __Recommendations__

    ---

    The savings CloudPi finds, and the remediation each one proposes.

    [Recommendations](CloudPiOptimisations.md)

-   __Tag Governance__

    ---

    Virtual tags and discovery, and the compliance dashboard that tracks them.

    [Tag governance](TagGovernance.md)

-   __Automation__

    ---

    The scheduler, and the policies and workflows that act on findings.

    [Automation overview](AutomationOverview.md)

-   __Tasks & Tickets__

    ---

    Tasks assigned in CloudPi, and tickets raised into Jira, Azure DevOps or ServiceNow.

    [Tasks](TaskManagement.md), [Tickets](Ticketing.md)

-   __Admin & Security__

    ---

    Users, roles and permissions, service accounts, and activity logs.

    [Admin settings](AdminSetting.md)

-   __Integrations__

    ---

    Ticket providers, single sign-on, email, Slack, policy storage.

    [Integrations](Integrations.md)

</div>

## Common Journeys

### Onboard a New Cloud Provider

1. Open [Getting Started](GettingStarted.md)
2. Review [Provider Connections](ProviderConnections.md)
3. Follow [Cloud Onboarding](CloudOnboarding.md) for AWS, Azure, GCP, Databricks, Anthropic or OpenAI
4. Validate ingestion in **Analysis → Billing Analysis**

### Roll Out Governance and Automation

1. Review [Automation Overview](AutomationOverview.md)
2. Configure [Policies & Workflows](AutomationPolicies.md)
3. Set up [Policy YAML Sync](PolicyYAMLSync.md) if your team keeps policies in a repository
4. Review the [Scheduler](AutomationVMScheduler.md) for run windows and schedules

### Configure Access and Security

1. Review [RBAC](rbac.md)
2. Configure [User Management](UserManagement.md)
3. Set up [Service Accounts](ServiceAccounts.md)
4. Review [Security](security.md) and [Activity Logs](AuditLogging.md)

<div class="cp-note" markdown>
**Need definitions first?** Open [Glossary](Glossary.md) for key CloudPi terms such as workspace, project, policy, workflow, and billing view.
</div>
