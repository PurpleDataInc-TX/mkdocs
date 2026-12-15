# Introduction

CloudPi is a multi-cloud cost management and governance platform by PurpleData Inc DBA CloudPi. It collects billing and usage data from your cloud accounts, attributes that spend to your organization's projects, and runs policies against the resources behind it — so cost, compliance and remediation live in one place.

This page introduces the concepts the rest of the guide assumes, and points to the pages that cover each area in detail.

---

## Who This Guide Is For

- **Cloud architects** designing and evolving cloud environments with cost and governance in mind
- **FinOps analysts** tracking spend, allocation, savings and reporting
- **Cloud and platform managers** overseeing operations, access and organizational standards
- **Workspace and CloudPi administrators** configuring access, integrations and platform settings

---

## What You Will Learn

- The organizational model CloudPi works on: workspaces, projects and project groups
- How billing data gets in, and how it is attributed to projects
- How access works: system roles, custom roles, and the scope each one carries
- How policies, workflows and recommendations turn findings into action
- Where each of those lives in the product menus

---

## Supported Cloud Providers

CloudPi collects cost from billing exports, one connection per provider:

| Source | What it covers |
|--------|----------------|
| **AWS** | Accounts and cost and usage data from a Data Exports export |
| **Azure** | Subscriptions and cost data from a billing export |
| **GCP** | Projects and billing data from a BigQuery billing export |
| **Databricks** | Databricks cost, mapped to the underlying cloud |
| **Anthropic** | Claude API cost |
| **OpenAI** | OpenAI API cost |

The four cloud providers carry the resource inventory and the rules that run against it. Anthropic and OpenAI contribute cost only. Each is onboarded the same way — see [Cloud Onboarding](CloudOnboarding.md).

---

## Supported Integrations

| Integration | What it does |
|-------------|--------------|
| **Ticket providers** — Jira, Azure DevOps, ServiceNow | Creates and tracks tickets from CloudPi findings, with per-project routing |
| **Single sign-on** — Okta, Microsoft Entra ID, Google Workspace, Keycloak, Auth0, or any custom OIDC provider | Signs users in through your identity provider. OIDC only; CloudPi has no SAML configuration |
| **SMTP** | Sends email notifications from your own mail server |
| **Slack** | Posts workflow and policy messages into one connected channel per workspace |
| **Policy Management** | Stores and syncs policy YAML from your own repository |
| **Terraform** | Listed on the Integrations hub; not yet connectable from it |

All of them are configured from **Admin Settings → Integration** — see [Integrations](Integrations.md), and [SSO Setup](SSOSetup.md) for the identity-provider side.

---

## Supported Browsers

CloudPi supports the latest stable version of **Chrome**.

---

## Access, Roles and Licensing

Access is granted per user, per workspace, and always carries a role that decides which menus and actions are available:

| Role | Scope |
|------|-------|
| **CloudPi Administrator** | Platform-wide configuration, with no access to customer data |
| **Workspace Admin** | Everything in one workspace |
| **Workspace User** | The project groups they are assigned |
| **Project Admin** | The projects they are assigned |
| **Project User** | The projects they are assigned, read access |
| Roles you create, such as **Viewer** | The scope chosen when the role is created |

[Role-Based Access Control](rbac.md) describes what each role can do; [User Management](UserManagement.md) shows how users are invited and scoped.

To get CloudPi access:

- Ask your CloudPi administrator to invite you to the workspace, with the role that matches your responsibilities
- Confirm licensing is assigned to the workspace and your account before first sign-in
- If you sign in through SSO, the email at your identity provider must match the invited account

For licensing and new installations, contact **contact@cloudpi.ai**. For support on an existing deployment, contact **support@cloudpi.ai**.

---

## Installation

CloudPi is a hosted platform — there is nothing to install for end users. For a private deployment, follow the guidance your CloudPi administrator provides.

---

## Quick Start

1. Sign in and pick the workspace you are working in
2. Connect your first billing source: [Cloud Onboarding](CloudOnboarding.md)
3. Confirm cost is arriving: **Analysis → Billing Analysis**
4. Review roles and security before inviting the rest of your team: [RBAC](rbac.md), [Security](security.md)
5. Put budgets and policies in place: [Budgeting](Budgeting.md), [Policies & Workflows](AutomationPolicies.md)

The step-by-step version, with a validation checklist, is [Getting Started](GettingStarted.md).

---

## Key Concepts

### Workspaces

A workspace separates data and access for an organization, business unit or client. Everything a user sees — projects, cost, policies, users — belongs to a workspace, and a user's role applies inside it. Managing users and their roles is covered in [User Management](UserManagement.md) and [rbac.md](rbac.md).

### Projects

A project is a logical grouping of cloud resources, built from a cloud provider account and/or tags. Projects are the unit costs, usage, inventory and recommendations are reported on.

Use projects when you want to:

- make a team accountable for the spend and optimization of one scope
- combine reporting across several accounts, subscriptions or resource groups under one initiative
- separate reporting by environment (`dev`, `test`, `prod`) or by product and customer

### Project Groups

Project groups collect projects to mirror your business structure — department, line of business or customer — and are used for roll-up reporting and for scoping **Workspace User** access.

### Cost Assignment Rules and Dimensions

Cost assignment rules decide which project a cost lands on, by account, region and tag criteria. Dimensions build the hierarchies and groupings those rules and reports use — for example a business unit rolled up from cost centres. See [Cost Assignment](CostAssignment.md).

### Policies

Policies define the governance and optimization rules that run against your cloud resources: what to check, the conditions or thresholds to evaluate, and the recommended or automated action. See [Policies & Workflows](AutomationPolicies.md).

### Workflows

Workflows connect policies, alerts, tasks and integrations into repeatable steps — routing a finding to a team, creating a ticket, notifying Slack, or remediating the resource. See [Automation Overview](AutomationOverview.md).

### Recommendations

Recommendations are what the policies find: the savings CloudPi estimates and the remediation each one proposes, grouped by policy. See [Recommendations](CloudPiOptimisations.md).

### Billing Views

Billing views are saved, filterable cost perspectives across workspaces, projects and accounts. Use them for chargeback and showback, trend tracking, and comparisons between environments or teams. See [Analysis](MultiCloudBillingHub.md).

### Tasks

Tasks capture actionable work items — from policies, recommendations or a person — with an owner, status, priority and due date. See [Task Management](TaskManagement.md).

### Tickets

Tickets are work items raised from CloudPi findings into Jira, Azure DevOps or ServiceNow, with status synced back. See [Ticketing](Ticketing.md).

### Forecast and Projection Costs

A forecast is the monthly figure your team enters for upcoming workloads. Projection cost is what CloudPi calculates from historical usage and spend trends. See [Forecast](Forecast.md).

### PSA and MSA

**PSA (Project Service Account)** gives cloud-provider access at project scope — for example, in AWS a service role with an access key and secret key tied to one CloudPi project.
**MSA (Master Service Account)** is the organization-level equivalent: access at organization scope, across all projects. See [Service Accounts](ServiceAccounts.md).

---

## Related Pages

- First login and provider setup: [Getting Started](GettingStarted.md)
- The landing page and Home widgets: [Landing Page](homepage.md)
- Access model: [RBAC](rbac.md); security posture: [Security](security.md)
- Administration: [Admin Settings](AdminSetting.md), [Activity Logs](AuditLogging.md), [Alerts & Notifications](AlertsNotifications.md)
- Integrations: [Integrations](Integrations.md), [SSO Setup](SSOSetup.md), [Integrations Catalog](IntegrationsCatalog.md)
- When something is wrong: [Troubleshooting](Troubleshooting.md), [Glossary](Glossary.md)
