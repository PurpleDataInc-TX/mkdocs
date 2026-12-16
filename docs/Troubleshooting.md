# Troubleshooting

Start here when something in CloudPi does not look right. Most problems fall into one of the cases below, and each one names the page in CloudPi where you can confirm what happened.

---

## A provider shows as not connected

**Admin Settings → Integration** shows every integration with its own status. A card reading **Not configured** means nothing has been saved for it yet.

- Check the onboarding or configuration actually finished — a wizard left on its last step saves nothing
- For a cloud account, check the credentials CloudPi was given are still valid in the provider: the IAM role for AWS, the app registration and service principal for Azure, the service account for GCP
- For AWS, both the data export and the roles that read it have to exist; see [Connect AWS](ConnectAWS.md)
- Reopen the card and run its test step again — **Test Connection** for a ticket provider, **Test Configuration** for SSO, **Send test message** for Slack (in the Slack **Edit** dialog)

---

## No data after onboarding

- Confirm the billing export is active in the provider and still being written
- Confirm CloudPi can read the export location — an expired credential stops collection silently
- Open **Activity Logs** (**Admin Settings → Activity Logs**) and use the **Data Collection** tab: each run lists the billing entity and provider, and a failed run opens with the error from the step that failed
- Allow time for the first ingestion; a new connection normally shows data after the first successful collection run, not immediately

See [Cloud Onboarding](CloudOnboarding.md) for the per-provider requirements, and [Provider Connections](ProviderConnections.md) for what each connection covers.

---

## Data is there but costs look wrong

- **Unassigned cost** — spend that no cost assignment rule has matched. Check the rules under **Cost Assignment → Rules**, and the projects they point at
- **Tags missing from reports** — activate the cost allocation tags in the cloud provider first; CloudPi can only report on tags the provider delivers
- **A dimension is empty** — **Cost Assignment → Dimensions** shows each dimension as *Materialized* only after its elements are resolved; a draft dimension has no cost yet

See [Cost Assignment](CostAssignment.md) and [Tag Governance](TagGovernance.md).

---

## A policy found nothing, or a workflow did not run

- **Automation → Policy and Workflow** lists each policy with its type, frequency and status; a policy that is not active does not run
- A policy set to **Ticket (notification only)** runs only its notification actions and skips remediation
- Open **Activity Logs → Workflows** to see the run. A failed run opens with the failing step and the error message from it
- For a schedule, **Activity Logs → Schedules** shows each run with its execution history, and the instance each step acted on

See [Policy and Workflow](AutomationPolicies.md) and [Scheduler](AutomationVMScheduler.md).

---

## Tickets are not being created

- A ticket provider must be connected under **Admin Settings → Integration → Ticket Providers** and marked active; only one provider can be active at a time
- A **Project Routing** row is optional: without one, tickets for that project are created in the tool's **default** project. Add a row when a project's tickets should land somewhere else
- A ticket that came back rejected shows **View Rejected Details** in the Actions column on **Tasks & Tickets → Tickets**, with the reason the tool returned
- **Activity Logs → System** lists ticket status sync events

See [Integrations](Integrations.md) and [Tickets](Ticketing.md).

---

## SSO sign-in issues

CloudPi uses OpenID Connect (OIDC) only — there is no SAML configuration, and no certificate to upload.

- **Issuer unreachable or client rejected** — reopen the SSO configuration and run **Test Configuration** again; the alert names the step that failed. **Save** stays disabled until that test succeeds
- Check the **Issuer URL** points at your provider's discovery document, and that the **Client ID** and **Client Secret** belong to the application registered for CloudPi
- **Scopes** must include `openid`
- **The user authenticates at the provider but cannot get in** — the user must already be invited to CloudPi, and their email at the provider must match the invited account
- **Wrong menus or no data after sign-in** — authentication is separate from permissions; check the user's role and scope in [Role-Based Access Control](rbac.md)
- **Users locked out** — **Remove SSO Configuration** does not delete users, but SSO users cannot fall back to a CloudPi password: password sign-in is refused for anyone who signs in through SSO. Confirm a password-based administrator still has access before you remove the configuration, and plan how the SSO users get back in

See [SSO Setup](SSOSetup.md) for the full configuration walk-through.

---

## Alerts and emails are not arriving

There is nothing to switch on: CloudPi generates alerts itself. What you configure is how they are delivered.

- **In app** — the notification bell in the header shows every alert for you with an unread count, and the Home **Alerts** card shows business alerts for your projects
- **Email** — configure **Admin Settings → Integration → SMTP**; without it CloudPi has no mail server to send through
- **Slack** — connect the channel on the Slack card, then add a **Send Slack Message** action to the workflow that should post; a disconnected webhook stops delivery immediately
- **Tickets** — a ticket provider connected with project routing, as above

If a run failed and nobody was told, check **Activity Logs → Workflows** for the run: the notification action is one of its steps, and a failed step is reported there with its error.

See [Alerts & Notifications](AlertsNotifications.md).

---

## Where to Check

| Symptom | Page |
|---------|------|
| An integration is not connected or shows an error | **Admin Settings → Integration** |
| A run failed, or a step inside it failed | **Admin Settings → Activity Logs** |
| Cost data is missing or unallocated | **Analysis → Billing Analysis** and **Cost Assignment → Rules** |
| A user cannot see a page or a project | **Admin Settings → User Management** and [RBAC](rbac.md) |

---

## Support

- New installations and licensing: **contact@cloudpi.ai**
- Existing customer support: **support@cloudpi.ai**

---

## Related

- [Getting Started](GettingStarted.md) — first sign-in and provider setup
- [Integrations](Integrations.md) — connecting ticket providers, SSO, SMTP and Slack
- [Activity Logs](AuditLogging.md) — the run history behind most answers here
- [Glossary](Glossary.md) — CloudPi terminology
