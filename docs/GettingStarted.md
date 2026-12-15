# Getting Started

Use this guide to get access to CloudPi, connect your first cloud account, and confirm that data is flowing correctly. Each step links to the page that covers it in detail.

---

## Before You Begin

- A CloudPi user account, invited to the right workspace
- A role that can onboard or administer — **Workspace Admin** for onboarding and integration setup, or **Project Admin** if you only manage your own projects. See [Role-Based Access Control](rbac.md)
- Provider-side access to create the credentials CloudPi needs: an IAM role for AWS, an app registration for Azure, a service account for GCP or Databricks
- The billing export for the provider you are connecting, or permission to create it

For licensing or a new installation, contact **contact@cloudpi.ai**. For support on an existing deployment, contact **support@cloudpi.ai**.

---

## Step 1: Sign In and Select the Right Workspace

1. Sign in to CloudPi
2. If you can access more than one workspace, choose the one you are working in. The choice is recorded in **Activity Logs → Login Audit Trail**
3. Confirm the projects and project groups visible to you are the ones you expect

If the menus or projects look wrong, the cause is almost always the role and its scope — [RBAC](rbac.md) and [User Management](UserManagement.md) explain both.

---

## Step 2: Connect a Billing Source

CloudPi collects cost from billing exports, so every onboarding starts with an export in the provider. Pick the one you are connecting:

| Source | What CloudPi collects | Guide |
|--------|----------------------|-------|
| **AWS** | Cost and usage data from a Data Exports export | [AWS onboarding](CloudOnboarding.md#aws-cloud-onboarding) · [Connect AWS](ConnectAWS.md) |
| **Azure** | Cost data from a billing export in a storage account | [Azure onboarding](CloudOnboarding.md#azure-cloud-onboarding) · [Connect Azure](ConnectAzure.md) |
| **GCP** | Billing data from a BigQuery billing export | [GCP onboarding](CloudOnboarding.md#gcp-cloud-onboarding) · [Connect GCP](ConnectGCP.md) |
| **Databricks** | Databricks cost, mapped to the underlying cloud | [Databricks onboarding](CloudOnboarding.md#databricks-cloud-onboarding) |
| **Anthropic** | Claude API cost from Anthropic's usage export | [Anthropic onboarding](CloudOnboarding.md#anthropic-onboarding) |
| **OpenAI** | OpenAI API cost from its usage export | [OpenAI onboarding](CloudOnboarding.md#openai-onboarding) |

The wizard is the same shape for all of them: **Organization → Connection → Months → Import**. [Cloud Onboarding](CloudOnboarding.md) walks through each step, and [Provider Connections](ProviderConnections.md) explains what each connection covers once it exists.

---

## Step 3: Validate Billing and Resource Ingestion

Confirm the platform is collecting and showing data:

- [Analysis → Billing Analysis](MultiCloudBillingHub.md) — the ingested cost, by service, account and tag
- [Cost Assignment](CostAssignment.md) — whether spend lands on the projects you expect, and what stays *unassigned*
- [Tag Governance](TagGovernance.md) — the tags CloudPi sees and the compliance rules you can put on them

If a collection run failed, **Admin Settings → Activity Logs → Data Collection** shows the run, the provider and the error from the failing step.

---

## Step 4: Review the Workspace Experience

Once ingestion is complete, look at the pages you will use most:

- [Landing Page](homepage.md) — the Home page widgets, including spend, alerts and shortcuts
- [Dashboards](Dashboards.md) — the executive summary and the reports you can generate from it
- [Recommendations](CloudPiOptimisations.md) — savings found by the policies running against your resources
- [Financials](Financials.md) — [Budgets](Budgeting.md) and [Forecasts](Forecast.md)

---

## Step 5: Configure Core Administration

Depending on your role, continue with:

| Area | Page in CloudPi | Guide |
|------|-----------------|-------|
| Users, roles and scope | **Admin Settings → User Management**, **Roles & Permissions** | [rbac.md](rbac.md) |
| Integrations — ticket provider, SSO, email, Slack | **Admin Settings → Integration** | [Integrations](Integrations.md) |
| Single sign-on for your team | **Admin Settings → Integration → SSO** | [SSO Setup](SSOSetup.md) |
| What happened in the workspace | **Admin Settings → Activity Logs** | [Activity Logs](AuditLogging.md) |
| How alerts reach your team | see [Alerts & Notifications](AlertsNotifications.md) | [Alerts & Notifications](AlertsNotifications.md) |

---

## Validation Checklist

You are ready to move on when:

- You can sign in and land in the correct workspace
- At least one billing source is connected and showing as **Connected** under **Admin Settings → Integration**
- Cost appears in **Analysis → Billing Analysis** with the services you expect
- Projects and tags are visible, and the cost that is still unassigned is understood
- The people who need access have the right role and scope

---

## Next Steps

- Budgets and forecasting: [Budgeting](Budgeting.md), [Forecast](Forecast.md)
- Governance and automation: [Policies & Workflows](AutomationPolicies.md), [Scheduler](AutomationVMScheduler.md)
- Savings and remediation: [Recommendations](CloudPiOptimisations.md), [Ticketing](Ticketing.md)
- When something does not work: [Troubleshooting](Troubleshooting.md)
