# Policies & Workflows

Manage project-level policies and workflows to ensure compliance and streamlined cloud governance. The Policy and Workflow page provides a centralized location to monitor, configure, and automate responses to cloud events within your projects.

## Overview

In CloudPi, Policies and Workflows work together to help you monitor your cloud environment and automate responses to events.

**Policy** — A Policy defines the conditions and thresholds you want to monitor, such as resource usage, cost limits, security compliance, or specific service-level events.

**Workflow** — When a Policy condition is met, a Workflow is automatically triggered. A workflow is a set of automated actions configured to respond to the policy event. These actions can include sending email alerts, creating backups, generating snapshots, creating tickets, or executing other predefined tasks to manage the situation.

By combining Policies and Workflows, CloudPi enables proactive monitoring and automation, helping you maintain complete control over your cloud infrastructure with minimal manual intervention.

## Prerequisites

- Project Admin or Workspace Admin role (see [RBAC](rbac.md))
- Access to at least one project
- For external workflow actions: configured integrations (see [Integrations](Integrations.md))

## Accessing Policies & Workflows

1. Select a project from the project selector.
2. Navigate to **Automation** from the main menu.
3. Select **Policy and Workflow**.
4. The page lists every policy available for the selected project.

![Policy and Workflow page](images/policy.png)

A hint above the table shows what each row icon does:

| Icon | Tooltip | What it does |
|------|---------|--------------|
| **Policy** (gear) | View & Edit Policy | Opens the [workflow builder](#the-workflow-builder) with the policy card preselected (see [Viewing Policy Details](#viewing-policy-details)) |
| **Workflow** | Create Workflow | Opens the [workflow builder](#the-workflow-builder) in Edit mode for this policy |
| **Workflow** (green) | View Workflow Summary | Opens the workflow in the [workflow builder](#the-workflow-builder) |

The policies you see include both Mandatory policies (enforced workspace-wide) and Optional policies (enabled at the project level). To configure workspace-wide settings, see [Policy Settings](GlobalPolicies.md).

## Understanding Policy Types

### Mandatory Policies
Mandatory policies are set at the workspace level by Workspace Admins and automatically apply to all projects. These policies:

- Cannot be disabled at the project level
- Appear with an Active status that cannot be toggled off
- Require workflows to be configured for automated actions

### Optional Policies
Optional policies can be enabled or disabled by Project Admins for their specific projects. These policies:

- Are inactive by default
- Can be toggled on or off based on project needs
- Allow project-level customization of governance rules

To learn more about how policies are configured workspace-wide, see [Policy Settings](GlobalPolicies.md).

## Policy Page Layout

### Header

| Element | Description |
|---------|-------------|
| **Total No of policies** | Count of all policies in the project (e.g., *Total No of policies: 30*) |
| **Search** | Search by name or type |
| **All Categories** | Filter by category — Optimization, Security, Governance and the other categories the policies carry |
| **All Policies** | Filter by workflow — **Linked to Workflow** or **Workflow Pending** |
| **All Status** | Filter by status — Active or Inactive |
| **Projects** | Selector for the project whose policies are listed |
| **Sync** | Pull the project's policies in from the YAML file in cloud storage. Disabled until a project is selected and **Policy Management** is connected (tooltips *Policy Management is not configured* / *No project selected*) — see [Policy YAML Sync](PolicyYAMLSync.md) |
| **Download** | Download the project's policy YAML file. Disabled under the same conditions, with the same tooltips |
| **No sync info** | The sync status chip: the outcome and time of the last sync, or *No sync info* when none has been recorded |

The **Actions** column also carries the table toolbar — export the list, share it, or change which columns are visible.

### Policy List Columns

| Column | Description |
|--------|-------------|
| **Name** | Policy identifier (e.g., `idle-instances-vm`, `unused-public-ips`, `azure-tag-compliance-checker`) |
| **Description** | Brief summary of what the policy detects or enforces |
| **Type** | Category — Optimization, Billing, Backup, Financial, Security, Governance |
| **Frequency** | Execution schedule for the policy (e.g., *Daily*, *Weekly Monday*, *Monthly 1st*, *Quarterly*). Click the cell to open the [Schedule Frequency popover](#configuring-policy-frequency) and change it |
| **Status** | Active (green badge) or Inactive. Users with create permission also see a switch here to enable or disable optional policies; for Mandatory policies it is disabled (tooltip *Cannot change status of Mandatory Policy*) |
| **Workflow Status** | *No Workflow* when the policy has no workflow, otherwise the workflow's state — **Active** or **Inactive** |
| **Actions** | Two icons per row — **Policy** (gear) and **Workflow** (network diagram), always shown |

### Available Actions per Row

The Workflow icon's colour reflects whether a workflow already exists for that policy:

- **Default colour** — no workflow has been set up (tooltip *Create Workflow*). Click to open the builder in Edit mode.
- **Green** — a workflow exists (tooltip *View Workflow Summary*). Click to open it in the builder.

The Policy icon has the tooltip *View & Edit Policy*. The Workflow icon is shown only to users with update permission on Policy and Workflow. For a policy with no workflow it is disabled when:

- The policy itself is inactive (tooltip: *Activate policy first to create workflow*)
- The project's automation is off (tooltip: *Enable Recommendations and Remediation for this project to create a workflow*)

### Disabling a Policy

Switching a policy off asks for confirmation: *Disabling this policy will deactivate the associated workflow, and you will be unable to reactivate it for the next 4 hours.*

## Configuring Policy Frequency

Each policy runs on a schedule shown in the **Frequency** column (the default is *Daily*). Click the Frequency cell on any policy row to open the **Schedule Frequency** popover and pick a different schedule.

![Schedule Frequency popover with Daily, Weekly Monday, Monthly 1st, and Quarterly presets](images/policy-frequency-popover.png)

The popover offers four preset options:

| Preset | Runs |
|--------|------|
| **Daily** (default) | Every day |
| **Weekly Monday** | Every Monday |
| **Monthly 1st** | On the 1st of every month |
| **Quarterly** | Once every quarter |

Click a preset to select it (highlighted in purple), then **Save** to apply or **Cancel** to discard.

## Viewing Policy Details

Click the **Policy** (gear) icon on any row to open the policy details, which has three tabs: **Details**, **Criteria** and **JSON**. With the workflow builder on (the default), this opens the [builder](#the-workflow-builder) with the policy card preselected, and the tabs appear in its side panel. With the builder off, they appear in a drawer.

![Policy details — Details tab](images/policy1.png)

### Details Tab

| Field | Description |
|-------|-------------|
| **Name** | Display name of the policy (e.g., *Unused Public Ips*) |
| **Cloud Provider** | Cloud platform the policy applies to (e.g., Azure) |
| **Description** | Full description of what the policy detects or enforces |
| **Allowed Actions** | List of actions available when configuring a workflow for this policy. The builder offers Send Email, Resize App Service Plan, Delete App Service Plan, Create Ticket, Create Task, Trigger Webhook and Create PR |

### Criteria Tab

![Policy details — Criteria tab](images/policy2.png)

The Criteria tab shows the conditions that determine when the policy fires. Click **Edit** to modify them. Each criterion has three parts:

- **Parameter** — the field being evaluated
- **Operator** — the comparison (e.g., Equal, Not Equal)
- **Value** — the value to compare against

The editor enforces different rules for tag-based and non-tag parameters.

**Tag-prefixed parameters** (parameter starts with `tag:` or `tags.`):

- The `tag:` or `tags.` prefix is locked — you can edit the text after the prefix but cannot delete the prefix itself.
- The text after the prefix is required; saving with no tag name shows *"Tag name required"*.
- The **Value** field can be left empty (matches resources with the tag regardless of its value).

**Non-tag parameters:**

- The **Parameter** field is read-only — only the **Value** can be edited.
- A non-empty **Value** is required; saving with an empty value shows *"Required"*.

### JSON Tab

![Policy details — JSON tab](images/policy3.png)

The JSON tab shows the complete policy configuration in raw JSON, including:

- **name** — policy identifier
- **action** — default action type
- **active** — policy status
- **filter** — conditions with `"and"` logic
- **trigger** — event-based or scheduled
- **cloud_id** — cloud provider identifier
- **eventType** — type of event monitored
- **description** — full policy description
- **service_name** — target cloud service
- **classification** — policy category
- **recommendation_format** — template for recommendation messages

This view is read-only and useful for confirming exactly how the policy is stored.

## Workflows

A workflow is the set of automated actions that run when a policy fires. Each workflow contains one or more rules; each rule applies to a service and runs a sequence of actions.

### The workflow builder

Clicking a policy row's **Workflow** icon opens the workflow in the **builder** (the default; see [legacy editor](#legacy-editor-builder-off) for when it is turned off) — a full-page canvas with a **View / Edit** toggle.

| Mode | What it does |
|------|--------------|
| **View** | The canvas pans and zooms and nodes can be selected to read their configuration, but nothing can be changed |
| **Edit** | Adds the action palette on the left, the + handles for inserting nodes, and the configuration panel for the selected node. Undo and redo (**Ctrl/Cmd+Z**, **Ctrl/Cmd+Shift+Z**) work here only |

A policy with no workflow yet opens straight in Edit — there is nothing to view — and the toggle appears once the workflow has been saved for the first time.

**The canvas** reads left to right, one node per stage:

| Node | What it holds |
|------|---------------|
| **Scope** | What the workflow acts on: the service, and the **Inclusions** and **Exclusions** tags that narrow it |
| **Policy** | The policy the workflow is attached to |
| **Action** | One node per action, showing the parameters configured on it. Insert further actions with the + handle or from the palette |
| **Stop** | Where the flow ends — the target of an action set to stop the workflow |

**Add a step.** The palette, or a + handle, opens **Add a step**: pick the action, and set a **Delay** in days and hours if it should wait (leave both at 0 to run immediately).

**Actions available**

| Action | Fields |
|--------|--------|
| **Send Email** | Notification email |
| **Resize App Service Plan** | Due date (optional) |
| **Delete App Service Plan** | Due date (optional), and a confirmation field where you type `DELETE` |
| **Create Ticket** | Ticket provider (Jira, ServiceNow, Azure DevOps), Summary, Priority, Assignee (email) |
| **Create Task** | Task title, Assignee (email), Due date |
| **Trigger Webhook** | Webhook URL, HTTP method, Headers (JSON), Payload (JSON) |
| **Create PR** | GitHub token, Repository (owner/repo), Base branch, Additional info |

**On failure.** Each action carries what happens if it fails: **Stop Workflow**, **Continue to next action**, or **Retry (max 3)**.

**Intelligent workflow.** The toggle beside the canvas: once a workflow has had more than 10 successful runs, its ticket step is approved automatically instead of waiting for someone. Hovering the toggle shows the threshold and how many successful runs it has had so far.

**Saving.** The button reads **Create workflow** the first time and **Save workflow** afterwards, and stays disabled until the workflow is ready to run — the scope needs its service, and time-based or billing policies need their schedule or billing details. A checklist above the canvas lists what is still outstanding. Unsaved changes are kept as a local draft for the session, and CloudPi warns you before navigating away from them.

### Creating and editing a workflow

In the builder, click the (default-colour) **Workflow** icon to create a workflow, or the green icon to open an existing one. A new workflow opens in Edit mode: set the **Scope** (service, **Inclusions** and **Exclusions**), then add steps. Click **Create workflow** to save it the first time, and **Save workflow** after that. Click a node to edit its fields in the configuration panel; the workflow name and description are set there too.

When a step is added, the **Add a step** modal asks for the action and an optional **Delay before next action** in days and hours. The action's **On failure** setting is **Stop Workflow**, **Continue to next action** or **Retry (max 3)**. Workflow execution history is recorded in the **Workflow Logs**, which list every action that ran with its queued time, executed time and result.

### Legacy editor (builder off)

The sections below describe the older drawer-based editor. They apply only when the workflow builder is turned off (`VITE_WORKFLOW_BUILDER_V2` set to false; the builder is on by default). In that mode the **Workflow** icon opens the Create Workflow drawer or the Workflow Detail Page instead of the builder, and the policy details open in a drawer.

#### Workflow Detail Page

Click the green **Workflow** icon on a policy row to open the workflow detail page.

![Workflow detail page — KPI cards, Workflow Rules, Workflow Logs](images/workflow-detail-page.jpeg)

The page has three sections — KPI cards at the top, the Workflow Rules editor in the middle, and the Workflow Logs at the bottom.

**KPI Cards.** Four cards summarize recent activity:

- **Policy** — name and current status (Active / Inactive)
- **Trigger** — how the workflow runs (`event` or `time`) plus the **Last Run** timestamp
- **Total Executions** — total runs, broken down into Successful and Failed counts
- **Total Recommendations** — how many recommendations the workflow has produced

**Workflow Rules.** Lists each rule with two view modes:

- **Rules View** — flat list of rules with their services, inclusions/exclusions, and configured actions
- **Flowchart View** — visual diagram of the action chain

Each rule shows the matched **Services**, any inclusions or exclusions (or *"No inclusions or exclusions tag is attached to this rule"* when none), the **Actions to be executed** in order, a **Continue on Fail** badge on each action whose on-failure mode is *Continue Next*, and an **Updated by [user] on [date]** timestamp.

Click **Edit Workflow** in the top-right of the section to modify rules and actions.

**Workflow Logs.** Lists each execution of the workflow grouped by recommendation. For every recommendation the workflow processed, you'll see:

- **RecId** — unique recommendation identifier (clickable; opens the full record)
- **Resource** — name, type, and region (e.g., *shutsown04 · Azure Virtual Machine · westus*)
- **Success counter** — e.g., *"3 Success"* when all actions completed successfully
- A list of every action that ran, each with:
    - **Initialized at** — when the action was queued
    - **Executed at** — when the action actually ran
    - A status badge — **SUCCESSFUL**, **FAILED**, or **PENDING**
    - A short result message (e.g., *"Email sent successfully for resource shutsown04"*, *"Tags `{'test': 'Testing'}` applied to VM shutsown04"*)

Workflow Logs help confirm remediation actually completed, troubleshoot failures, and provide an audit trail for FinOps reporting.

#### Creating a Workflow (drawer)

To create a workflow for a policy that doesn't have one yet, click the (default-colour) **Workflow** icon on the policy row. The Create Workflow drawer opens.

![Create Workflow drawer](images/workflow-create-panel.png)

The basic details are:

| Field | Description |
|-------|-------------|
| **Workflow name** | A clear name (e.g., `unused-unattached-disks`) |
| **Description** | Optional — what the workflow does |

#### Editing a Workflow (drawer)

To edit an existing workflow, open its detail page and click **Edit Workflow** in the top-right of the Workflow Rules section.

![Edit Workflow drawer](images/workflow-edit-panel.png)

The drawer has the same structure as Create Workflow, pre-populated with existing values. Each rule can be deleted with the trash icon.

#### Set Up Workflow Rules

Each rule narrows down which resources the workflow acts on and defines what to do.

| Field | Description |
|-------|-------------|
| **Select Services** | Choose the cloud service this rule applies to (e.g., Azure Virtual Machine) |
| **Inclusions (Optional)** | Click **+ Add Inclusion** to limit the rule to specific resources or tags |
| **Exclusions (Optional)** | Click **+ Add Exclusion** to skip specific resources or tags |

To add another rule to the same workflow, click **+ Add Rule**.

#### Configure Actions

Inside each rule, configure the actions that should run when the rule matches. Each action is a numbered **Step**.

| Field | Description |
|-------|-------------|
| **Add delay** | Optional delay before the action runs, expressed in *days* and *hours*. Set both to `0` to run immediately |
| **Step** | Auto-numbered position in the action chain (Step 1, Step 2, …) |
| **Select action** | Choose the action from the dropdown — e.g., Send Email, Create Task, Attach Tag, Create Ticket, Trigger Webhook, Send Slack Message |
| **On failure** | What to do if this action fails — **Continue Next** (run the next action anyway) or **Stop Workflow** (abort the entire workflow). New actions default to *Stop Workflow*; switch to *Continue Next* for non-critical steps such as notifications |
| **Action parameters** | Fields specific to the chosen action — for example *Notification email* for Send Email; *Title*, *Description*, *Assigned to*, *Due Date* for Create Task; *Tag key* and *Tag value* for Attach Tag |

Click **+ Add Action** to chain another step inside the same rule.

#### Sending a Slack Message

The **Send Slack Message** action posts to your team's Slack channel when a policy fires, so the people who need to act on a cost event see it where they already work.

**Legacy editor only.** The builder's seven actions do not include Send Slack Message.

**Before you begin** — connect Slack for your workspace, and confirm the connection using **Send Test Message**. See [Slack Integration](Integrations.md#slack-integration). You connect the channel once; you never enter a webhook URL while building a workflow.

**To add the action:**

1. Go to **Automation** → **Policy and Workflow**, and open or create a workflow on the policy you want.
2. Inside a rule, click **+ Add Action**.
3. From **Select action**, choose **Send Slack Message**.
4. Click **Save Changes**.

The action has no fields to fill in.

#### What the message contains

CloudPi writes the message for you from the resource that triggered the policy — the same details a Send Email action sends:

- A one-line summary of the recommendation, ending *Find resource details below.*
- **Service**, **Priority**, **Region**, **Resource ID**, **Account ID** and **Cost Savings** (per month)
- Any extra details the policy attaches, such as **Annual Savings**
- **Generated at** — when the event was generated

Details with no value are left out.

#### Where it can be used

Send Slack Message is available on every policy that offers Trigger Webhook, which in practice means any workflow you can build. It fires whenever the policy attached to that workflow is met — the action has no separate trigger of its own.

Common examples include idle instance policies such as `idle-instances-vm`, tag compliance policies such as `untagged-instances`, and budget threshold policies such as `budget-upper-bound-alert-azure`. See [Common Policy Examples](#common-policy-examples) for how these are set up.

Because notifications are rarely the critical step in a chain, consider setting **On failure** to *Continue Next* so a Slack delivery problem does not stop the rest of the workflow.

#### If the message does not arrive

If Slack has not been connected for the workspace — or was disconnected — the action reports that no Slack integration is configured. Reconnect the channel from the Integrations hub and run the workflow again.

Delivery results are recorded like any other action. Open the workflow's detail page and check the **Workflow Logs** to see whether the step succeeded, along with when it was queued and when it ran.

#### Save the Workflow (drawer)

Once rules and actions are configured:

- Click **Save Changes** to finalize the workflow
- Click **Cancel** to discard your changes

After saving, return to the workflow detail page to see the new rules and the next execution result in the Workflow Logs.

## Common Policy Examples

This section provides real-world examples of commonly used policies and workflows to help you get started quickly.

### Billing View Report Delivery Policy

Billing view delivery policy is a built-in policy that automates the process of generating invoices every month based on data usage. This ensures timely billing and reduces the need for manual intervention.

**Use case:** Managed service providers or IT departments that need to bill customers or internal teams monthly based on cloud usage.

**How to set up a time-based workflow for auto invoicing:**

1. **Workflow Name** — Give your workflow a name that clearly indicates its purpose, such as `auto-invoicing`.
2. **Description (Optional)** — Add a short description to explain what the workflow does (e.g., "Automatically generates invoices based on usage every month").
3. **Schedule:**
    - **Start Date** — Date when the workflow should begin
    - **Frequency** — How often the workflow runs (e.g., Monthly)
4. **Billing Details:**
    - **Billing View** — The billing view that contains usage data
    - **Customer** — The customer who should be billed
    - Click **Add Billing** to add multiple billing configurations
5. **Actions:** In the Actions section, select **Schedule Auto Invoicing** from the dropdown.
6. **Save** — Click **Create workflow** to activate it (**Save Changes** in the legacy drawer editor).

### Idle Instance Detection

**Use case:** Automatically identify and alert on virtual machines with low CPU utilization to reduce waste.

**How to configure:**

1. Enable the `idle-instances-vm` or `idle-instances-ec2` policy.
2. Configure a workflow with the action **Send Email** to notify the resource owner.
3. Optionally add **Create Task** or **Create Ticket** to track remediation.

### Untagged Resource Compliance

**Use case:** Enforce tagging standards by identifying resources missing required tags.

**How to configure:**

1. Enable the `untagged-instances` or `azure-untagged-resources` policy.
2. Configure a workflow with the action **Attach Tag** (legacy editor) to automatically apply default tags.
3. Add **Send Email** to notify the resource owner about tagging requirements.

### Cost Anomaly Alerts

**Use case:** Get notified when a project's spend suddenly spikes or drops compared with its recent baseline.

**How to configure:**

1. Enable the cost anomaly spike detection policy and review its parameters: lookback period (default 3 days), detection method (Sigma, Percentage or Both; default Both), sigma multiplier, percentage threshold, minimum daily cost, direction and scope levels.
2. Configure a workflow with **Send Email** and **Create Ticket** actions.
3. See [Cost Anomaly Detection](CostAnomalyDetection.md) for how detection works and how to triage anomalies on the Anomalies page.
