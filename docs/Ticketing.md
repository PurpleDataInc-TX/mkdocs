# Ticketing

Track the tickets CloudPi raises for cost and governance findings, and follow them through to the work item in your workflow tool.

---

## Overview

Tickets carry cost and governance findings from CloudPi into your team's workflow tool. Use the **Tickets** page to:

- Create a ticket from a cost optimization finding
- Track incidents and service requests raised in CloudPi
- Follow every ticket's status and priority
- Open the linked work item in the tool it was raised in (Jira, Azure DevOps or ServiceNow)

---

## Accessing Tickets

1. In the left navigation, open **Tasks & Tickets → Tickets**
2. View the list of all tickets with their current status

![Tickets](images/tickets.png)

---

## Ticket List View

The ticket list displays all tickets with the following details:

- **Title** – Brief description of the issue or request
- **Description** – Ticket information, truncated in the table; hover to read more
- **Status** – Current state as a labelled chip
- **External Ticket** – Link to the item in your workflow tool, with its ticket number. The tool shown in front of the number is the provider the ticket was raised in. A status chip beside it shows the external item's state: **New**, **In Progress**, **Resolved** or **Closed**
- **Priority** – Urgency level (High, Medium, Low)
- **Created At** – When the ticket was created
- **Actions** – **View Ticket Details** (eye icon). Tickets cannot be edited or deleted from this page

Click a row, or the eye icon, to open the ticket details panel.

---

## Ticket Filtering

Use the filters at the top of the page to find specific tickets:

- **Select Status** – Filter by ticket status (see [Ticket Status](#ticket-status))
- **Select Priority** – Filter by priority level (High, Medium, Low)
- **ProjectGroups/Projects** – Filter tickets by project group or project

When no ticket matches, the page shows **No tickets available** — tickets appear once they are created or assigned. With write permission, the empty state also shows a **Create Ticket** button.

---

## Creating a New Ticket

Click **+ Create Ticket**. The form opens in a side panel.

![Create Ticket](images/createticket.png)

- **Title** – Enter a clear, concise issue summary
- **Description** – Provide a detailed issue description
- **Priority** – Select the urgency level (High, Medium, Low). A new ticket starts on **Medium**
- **Project** – Select the associated project from the dropdown

At the top of the panel, CloudPi shows the provider the ticket will be created in — for example **Provider: Azure DevOps**. If no ticket provider is connected yet, the panel says **No ticket provider configured** and links to **Admin Settings → Integration**, where an administrator connects one (see [Integrations](Integrations.md#ticket-provider-integration)).

Click **Create Ticket** to submit.

---

## Viewing Ticket Details

Click the view icon in the Actions column to open the details panel:

![Ticket Details](images/ticketdetails.png)

The **Ticket Details** panel includes:

- **Title** – The ticket subject
- **Status** – Current ticket status
- **Priority** – Urgency level badge
- **Project** – Associated project name
- **External Ticket** – Link to the work item in your workflow tool, with its ticket number
- **Workflow Tool** – The integrated system the ticket was raised in (for example `ado` for Azure DevOps)
- **Description** – Full ticket description
- **Created** – When the ticket was created
- **Updated** – When the ticket was last updated

---

## Ticket Status

| Status | Meaning |
|--------|---------|
| **Initiated** | Ticket has been registered and is waiting for its first update |
| **Pending** | Awaiting action or review |
| **Approved** | Ticket has been approved |
| **In Progress** | Being worked on |
| **Completed** | Work is finished |
| **Closed** | Closed without further action |
| **Cancelled** | Cancelled before completion |
| **Failed** | Could not be raised in the workflow tool |
| **Expired** | Past its window and no longer actionable |

A ticket raised in an external tool can also come back rejected; those tickets show an extra action in the Actions column to open the rejection details.

---

## Ticket Priority Levels

| Priority | Meaning |
|----------|---------|
| **High** | Critical issues requiring immediate attention |
| **Medium** | Important issues with reasonable timelines |
| **Low** | Non-urgent issues that can be addressed later |

---

## Workflow Tool Integration

When a ticket is created in CloudPi:

1. CloudPi creates a corresponding item in the connected workflow tool
2. The **External Ticket** column shows the tool's icon with the item number
3. Click the external ticket link to open the item in that tool
4. Status changes in the tool are synced back to CloudPi

**Required setup:** a ticket provider connected under **Admin Settings → Integration**, with project routing configured. See [Integrations](Integrations.md#ticket-provider-integration) for the setup steps.

---

## Related

- [Integrations](Integrations.md) — connecting Jira, Azure DevOps or ServiceNow
- [Task Management](TaskManagement.md)
- [CloudPi Recommendations](CloudPiOptimisations.md) — where tickets are raised from
