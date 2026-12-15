# Security

CloudPi connects to your cloud accounts to collect billing and inventory data, and — where you enable it — to act on the resources those findings point at. This page sets out exactly what access CloudPi needs, how it is granted, and how you can see what it did.

---

## What CloudPi Can Reach

Access is granted per provider connection, and each connection is split into three features. You choose which of them you enable during onboarding:

| Feature | What it is for | Access it needs |
|---------|----------------|-----------------|
| **Billing** | Cost and usage data, forecasts | Read-only |
| **Recommendations** | Inventory, metrics and the findings they produce | Read-only |
| **Automation** | Remediation — start/stop, resize, delete, tag and the other actions a workflow can run | **Write**, for the specific actions you grant |

So a connection that only collects data is read-only. A connection you have enabled **Automation** on carries write permissions, because the actions documented for that feature (stopping an idle instance, deleting an unattached volume, applying a tag) cannot be performed with read access alone.

Two things keep that scope deliberate:

- **You grant the actions, not CloudPi.** Each provider module lets you keep only the permission groups whose remediations you intend to use — EC2 rightsizing without network cleanup, for instance. CloudPi degrades gracefully when a permission is missing and reports which one it needed.
- **Nothing runs unreviewed.** Remediation actions are run by a workflow, from a recommendation that has been raised and, in the default setup, approved. A connection with Automation enabled and no workflow configured does nothing on its own.

The permission lists themselves are on the provider pages, group by group:

- [AWS Permissions](AWSPermissions.md) — the read-only role, and the remediation groups
- [Azure Permissions](AzurePermissions.md)
- [GCP Permissions](GCPPermissions.md)

---

## Access Within CloudPi

Who can see and do what inside CloudPi is decided by role and scope, not by the provider connection:

- Every user is invited to a workspace with a role — **Workspace Administrator**, **Project Administrator**, **CloudPi Administrator**, **Workspace User**, **Project User**, or a custom role you create
- Roles carry a scope, so two users with the same role can see different projects
- **CloudPi Administrators** are platform operators: they configure workspaces and are not meant to work with customer cost, budget or recommendation data

See [Role-Based Access Control](rbac.md) and [User Management](UserManagement.md).

---

## Credentials

CloudPi reaches your providers through a service account:

- A **Project Service Account (PSA)** covers one project; a **Master Service Account (MSA)** covers the organization
- Each connection can be created with **access keys**, or **keyless** where the provider supports an instance profile
- Secrets are hidden after they are saved — a stored access key, secret or password is never returned to the browser in full. To replace one, you enter the new value rather than editing the old
- Where CloudPi assumes a role, use an **External ID** and restrict the role to the bucket or scope it needs

Service accounts are managed in **Admin Settings → Service Accounts**; see [Service Accounts](ServiceAccounts.md).

---

## What CloudPi Did, and When

Nothing CloudPi does is invisible. Every run is recorded:

| Where | What it holds |
|-------|---------------|
| **Admin Settings → Activity Logs** | Every schedule run, workflow run, data collection run and system event, with the step that failed and the error it returned |
| **Workflow logs**, on a recommendation | Each action the workflow ran for that recommendation, when it was queued, when it executed and the result |
| **Schedule logs**, on the Scheduler | Every start, stop or resize a schedule performed, with the instances involved |
| **Login Audit Trail**, in Activity Logs | Sign-ins, failed sign-ins and workspace selection |

Use [Activity Logs](AuditLogging.md) to confirm that a collection run succeeded or to find out why one failed, and the per-resource logs to see what was changed on a specific instance or budget.

---

## Reporting a Concern

If you have a question about CloudPi's access to your environment, the fastest route is the provider permissions page above, which lists every permission by name and what it is used for.

For anything else:

- New installations and licensing: **contact@cloudpi.ai**
- Existing customer support: **support@cloudpi.ai**

---

## Related

- [AWS Permissions](AWSPermissions.md), [Azure Permissions](AzurePermissions.md), [GCP Permissions](GCPPermissions.md) — the exact permissions, by feature
- [Cloud Onboarding](CloudOnboarding.md) — where the Billing, Recommendations and Automation features are selected
- [Role-Based Access Control](rbac.md) — who can see and do what inside CloudPi
- [Activity Logs](AuditLogging.md) — the record of what ran
