# Alerts and Notifications

CloudPi raises alerts for the things that need a person's attention: cost and budget movements on your projects, compliance findings from your policies, credential or data-collection failures on your cloud accounts, and workflow or schedule runs that failed. Alerts reach you inside CloudPi, and CloudPi can also notify your team by email, Slack or a ticket in your workflow tool.

---

## Where Alerts Appear

| Location | What it shows |
|----------|---------------|
| **Notification bell** in the header | Your unread alerts, with an unread count on the bell. Open it to read them; **Mark all as read** appears while anything is unread and clears the count. Gives each alert a title, a body and the details of what it concerns |
| **Alerts** card on the Home page | The business alerts — cost, budget and compliance — for the projects you follow. The card's menu links to **Tasks** and **Tickets**, each shown only if you have read permission for it |

The **Alerts** card is one of the Home page widgets: show or hide it, like any other card, from the Home page's widget controls (see [Landing Page](homepage.md)).

Alerts come from CloudPi itself — there is nothing to switch on before you can receive them. What a workspace produces follows from what it has: budgets and forecasts set up, policies running, accounts connected. How they are delivered is what you configure — see [Notification Channels](#notification-channels).

---

## Alert Types

- **Cost and budget alerts** — spend moving outside its expected pattern, and budgets approaching or crossing their thresholds, appear on the Home **Alerts** card
- **Compliance and governance alerts** — findings from the policies running against your resources, including tag compliance and configuration checks
- **Data collection and credential alerts** — a cloud account whose credentials expired or whose collection failed. These appear in the notification bell
- **Workflow and schedule alerts** — a failed run is recorded in [Activity Logs](AuditLogging.md) with its failing step and error, and a workflow can carry Slack, email or ticket actions to tell people in the same run

---

## Notification Channels

| Channel | How it is delivered | Where it is configured |
|---------|---------------------|------------------------|
| **In-app** | Notification bell and the Home **Alerts** card | Always on |
| **Email** | Email from your own mail server | **Admin Settings → Integration → SMTP** |
| **Slack** | A message posted into your connected channel by the workflow action **Send Slack Message** | **Admin Settings → Integration → Slack**, then add the action to the workflow |
| **Ticketing** | A ticket created in Jira, Azure DevOps or ServiceNow | **Admin Settings → Integration → Ticket Providers**, with project routing |

Policies themselves also decide whether they may act or only notify: a policy set to **Ticket (notification only)** runs its notification actions and skips the rest. See [Policy and Workflow](AutomationPolicies.md).

---

## Reviewing What Happened

- **Activity Logs** (**Admin Settings → Activity Logs**) — the record of every schedule, workflow and data collection run, with the failing step and its error message
- **Tickets** (**Tasks & Tickets → Tickets**) — the tickets raised from findings
- **Tasks** (**Tasks & Tickets → Tasks**) — the tasks assigned to your team

---

## Best Practices

- Send email alerts to a distribution list rather than to individuals, so they survive staff changes
- Use a dedicated Slack channel for cost and compliance notifications
- Route high-severity findings to your ticketing tool so they are tracked to closure
- Review which workflows notify where when a team or channel changes

---

## Related

- [Activity Logs](AuditLogging.md) — the run history behind workflow and data collection alerts
- [Integrations](Integrations.md) — connecting SMTP, Slack and ticket providers
- [Policy and Workflow](AutomationPolicies.md) — the notification actions a workflow can run
- [Landing Page](homepage.md) — the Home page widgets, including **Alerts**
