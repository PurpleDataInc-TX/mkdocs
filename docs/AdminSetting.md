# Admin Settings

Admin Settings in CloudPi provides centralized configuration and management of your workspace, including user management, role-based access control, integrations, service accounts, billing & subscription, and activity logs.

---

## Overview

The Admin Settings section is opened from **Admin Settings** in the left navigation and includes the following modules:

- **User Management** - Manage users and their access
- **Roles & Permissions** - View role definitions and permissions
- **Integration** - Connect cloud accounts, AI providers, ticketing, SSO, notifications, and automation tools
- **Billing & Subscription** - View and manage your subscription
- **Policy Settings** - Mark governance policies as Mandatory or Optional
- **Service Accounts** - Manage cloud provider credentials (MSA & PSA)
- **Activity Logs** - Review events across the workspace

---

## User Management

The User Management module lets workspace administrators invite, view, edit, and delete users.

For the full lifecycle (invite → activate → edit → delete), the Invite User dialog, edit-permission rules, and the Local vs SSO authentication choice, see the dedicated **[User Management](UserManagement.md)** page.

---

## Roles & Permissions

The Roles & Permissions module lists the system and custom roles, with each role's scope and menu permissions.

For what each role can see and do, see **[Role-Based Access Control](rbac.md)**.

---

## Integration

The **Integrations** page shows how many integrations are connected, how many cloud accounts are linked, and what is not yet configured. Search by name, or filter by **All**, **Connected**, or **Not Configured**.

![Integrations page](images/admin-integrations.png)

For detailed integration documentation, see [Integration](Integrations.md).

### Available Integrations

| Group | Integrations |
|-------|--------------|
| **Cloud accounts** | AWS, Azure, GCP, Databricks |
| **AI providers** | Anthropic, OpenAI |
| **Ticketing & workflow** | Ticket Providers (Jira, Azure DevOps, ServiceNow) |
| **Authentication** | SSO |
| **Notifications** | SMTP, Slack |
| **Automation & governance** | Terraform, Policy Management |

### Integration Status

Each card shows **Connected** or **Not configured**. Use **Manage** on a connected integration, or **Connect** to set one up.

---

## Billing & Subscription

View and manage billing details, subscription plans, and payment history. Monitor usage, update payments.

### Navigating to Billing & Subscription

Navigate to **Admin Settings** > **Billing & Subscription** to access subscription management.

![Billing & Subscription](images/billingandsubscription.png)

### Account Subscription

**Active Subscription** - Displays the current status of your subscription

To manage your subscription, you can login to **subscription portal** where you can:

- View your current subscription
- Update your payment method
- Update your billing information
- Cancel your subscription

### Active Subscription Details

**Plan** - Your current subscription tier (e.g., Premium)

**Start date** - When your subscription period began (e.g., 2026-12-14)

**End date** - When your subscription period ends (e.g., 2026-12-29)

**Subscription Id** - Unique identifier for your subscription (e.g., SUB-123456789)

**Subscription Status** - Current status of the subscription (e.g., Active)

**Company Name** - The company name associated with the subscription (e.g., cloudpi.ai)

**Version** - The current CloudPi version (the build you are running)

**Database Version** - The database version in use (e.g., 1.491)

By effectively utilizing the Billing & Subscription features, you can ensure that your cloud cost optimization efforts are well supported by an appropriate and up-to-date subscription plan.

---

## Policy Settings

**Policy Settings** lists the cloud governance policies. Use the toggle in the **Status** column to mark a policy **Mandatory** or **Optional**, and filter by cloud provider, policy group, or resource.

![Policy Settings page](images/admin-policy-settings.png)

For more, see [Global Policy Settings](GlobalPolicies.md).

---

## Service Accounts

Service Accounts enable secure connectivity between CloudPi and your cloud and AI providers (AWS, Azure, GCP, Databricks, Anthropic, and OpenAI).

For detailed service account documentation, see [Service Accounts](ServiceAccounts.md).

### Account Types

**Master Service Account (MSA)** - Domain-level credentials shared across multiple projects within an organization

**Project Service Account (PSA)** - Project-level credentials with own credentials or inherited from an MSA

### Service Types

**Collector** - Standard data collection and resource inventory

**Billing Collector** - Billing and cost data collection

**Metrics Collector** - Performance metrics collection

**Remediation** - Write operations for automated actions

---

## Activity Logs

**Activity Logs** shows total events, an outcome breakdown, daily event volume, and the list of events. Filter with the tabs (**All**, **Schedules**, **Workflows**, **Generate Recommendations**, **Data Collection**, **System**, **Login Audit Trail**), the search box, **Status**, and **Date Range**. You can turn on **Live** updates or download the list.

![Activity Logs page](images/admin-activity-logs.png)

For more, see [Audit Logging](AuditLogging.md).

---

## Permissions Summary

Menu permissions of the system roles:

| Feature | Workspace Admin | Workspace User | Project Admin | Project User |
|---------|:---------------:|:--------------:|:-------------:|:------------:|
| User Management | FULL | WRITE | FULL | — |
| Roles & Permissions | FULL | READ | READ | — |
| Integration | FULL | READ | — | — |
| Billing & Subscription | FULL | READ | — | — |
| Policy Settings | FULL | READ | — | — |
| Service Accounts | FULL | READ | — | — |
| Activity Logs | FULL | FULL | FULL | — |

**—** means the menu is not available to the role.
