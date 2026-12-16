# Integrations

The Integrations hub is where you connect CloudPi to the rest of your stack: your cloud accounts and AI providers, your ticketing tool, single sign-on, email and Slack notifications, Terraform and policy storage. Each card shows whether that integration is connected, and every one of them is managed from the same page.

---

## The Integrations Hub

**Admin Settings → Integration**

At the top of the page CloudPi summarises the hub: how many integrations are connected out of the total, how many cloud accounts are linked, and how many are still not configured.

Cards are grouped by what they connect:

| Group | Cards |
|-------|-------|
| **Cloud accounts** | AWS, Azure, GCP, Databricks |
| **AI providers** | Anthropic, OpenAI |
| **Ticketing & workflow** | Ticket Providers |
| **Authentication** | SSO |
| **Notifications** | SMTP, Slack |
| **Automation & governance** | Terraform, Policy Management |

Use the search box and the **All**, **Connected** and **Not configured** filters to narrow the list. Each card carries its own status and a **Connect {name}** button (for example **Connect SMTP**), or **Manage** once it is connected. The **Policy Management** card is hidden unless you have Admin Policy read permission. **Terraform** is listed but not yet connectable from this page, so its button stays disabled.

A connected card lists only the facts CloudPi actually measures — accounts linked, the underlying cloud for Databricks, the connected instance, the Slack channel label, the number of active SSO providers. Where CloudPi has no measured value, the fact is left off rather than shown blank.

Cloud accounts and AI providers are connected by onboarding, not from this page: their cards open the onboarding pages. See [Cloud Onboarding](CloudOnboarding.md) for the steps, and [Provider Connections](ProviderConnections.md) for what each provider connection covers.

---

## Ticket Provider Integration

Configure your ticket management tool to create and track tickets from CloudPi recommendations. This integration facilitates handling incidents, work items, and IT operations efficiently.

### Available Providers

**Jira** - Atlassian Jira Cloud for issue tracking

**Azure DevOps** - Microsoft Azure DevOps for work item management

**ServiceNow** - ServiceNow for incident management

### Steps to Configure

**1. Open Ticket Provider Integration**

- Navigate to **Admin Settings** → **Integration**
- On the **Ticket Providers** card, click **Connect Ticket Providers** (or **Manage** if a provider is already connected)
- The page opens with **Ticket Provider Integration** and the list of supported providers

**2. Choose a provider and enter its credentials**

The wizard is titled **Configure {provider}** and has four steps: **Enter Credentials**, **Test Connection**, **Save Configuration**, **Complete**. The fields depend on the provider you pick:

| Provider | Fields |
|----------|--------|
| **Jira** | **Jira URL** (`https://your-domain.atlassian.net`), **Email**, **API Token**, **Default Project Key** (`PROJ`) |
| **Azure DevOps** | **Azure DevOps URL** (`https://dev.azure.com/your-org`), **Tenant ID** (Microsoft Entra ID tenant), **Client ID** (service principal application ID), **Client Secret** (service principal secret value) |
| **ServiceNow** | **ServiceNow URL** (`https://your-instance.service-now.com`), **API Username**, **API Password**, **OAuth Client ID**, **OAuth Client Secret**, **Default Assignment Group** |

**3. Test the connection**

- Click **Test Connection**. CloudPi checks the credentials against the provider before anything is saved
- Azure DevOps asks you to pick the **Default Project** from a dropdown after the test succeeds; the other providers take their default project (or assignment group) as a field

**4. Save**

- Click **Save Configuration** to store the connection; the final step reads **{provider} Configured Successfully!**
- The page then shows a banner, **{displayName} is connected and active**, with **Connected to: {url}** and a **Configure** button to reopen the wizard

If the test fails, CloudPi reports the reason the provider returned — invalid credentials, insufficient permissions, a service URL that could not be found, or a configuration conflict when a provider is already set up.

### Connection Status

| Status | Meaning |
|--------|---------|
| **Active** | The connected provider, marked on its card |
| **Connected** | Provider is linked to CloudPi |
| **Not Connected** | Provider still needs to be configured |

Only one provider can be active at a time. To switch, click **Disconnect Provider** first and then connect the new one — CloudPi reports a configuration conflict if you try to save a second provider while one is active.

### Project Routing

Once a provider is connected, the same page shows **Project Routing**: it maps CloudPi projects to destinations in your ticketing tool, so tickets raised from recommendations are routed to the right place.

| Column | Meaning |
|--------|---------|
| **CloudPi Project** | The project in CloudPi |
| **External Project** | The matching project in Jira, Azure DevOps or ServiceNow |
| **Area Path** | Narrows routing further, where the tool supports it |
| **Work Item Type** | The type of item to create, such as Bug or Task |
| **Priority** | The priority new tickets are created with |
| **Actions** | Edit and delete a row |

Click **Add Routing** to add a row. The form labels are **CloudPi Project**, **External Project**, **Area Path / Component (Optional)**, **Work Item Type** and **Default Priority**. A **Default Routing** alert names the external project and work item type used for projects without explicit routing. With no rows, the table reads *No project routings configured. Tickets will use the default routing.*

### Disconnecting Provider

To disconnect the ticket provider, click **Disconnect Provider** in the top-right corner of the page. It acts immediately — there is no confirmation step. Tickets already raised stay in CloudPi and in the external tool.

---

## SSO (Single Sign-On) Integration

CloudPi supports Single Sign-On over **OpenID Connect (OIDC)** — CloudPi is the relying party and your identity provider issues the tokens. There is no SAML configuration.

### Steps to Configure

**1. Open the SSO page**

- Navigate to **Admin Settings** → **Integration**
- On the **SSO** card, click **Connect SSO** (or **Manage** if a provider is already connected)
- The page opens with **Single Sign-On Configuration**

**2. Pick your provider and enter its details**

- **Provider Type** — Azure AD / Microsoft Entra ID, Okta, Google Workspace, Keycloak, or Auth0
- **Issuer URL** — the issuer of your identity provider, for example `https://accounts.google.com`
- **Client ID** and **Client Secret** — from the application you registered with the provider
- **Scopes** — a space-separated list that must include `openid`

**3. Test and save**

- Use **Test Configuration** (it needs a non-empty **Client Secret**) to check the issuer and client details. **Save** stays disabled until the test succeeds, and **Update** is gated the same way once the configuration has changed
- Click **Save** to create the configuration, or **Update** if you are changing one that is already in place
- A success message confirms the SSO integration is configured

**4. Maintain it**

- **Edit Configuration** reopens the form. Re-enter the **Client Secret** to change the issuer URL or client ID, because the test cannot run without it
- **Remove SSO Configuration** deletes it; confirm with **Remove Configuration** in the **Remove SSO Configuration** dialog

See [SSO Setup](SSOSetup.md) for the full walk-through, including what to prepare at the identity provider.

### Error Handling

Alerts will display error messages if the configuration is invalid (for example an issuer URL that cannot be reached, or a client ID the provider rejects).

---

## SMTP Integration

Set up SMTP to enable email notifications from your environment. Configure the required settings to send alerts and notifications to users.

### Steps to Configure

**1. Open SMTP Integration Dialog**

- Navigate to **Admin Settings** → **Integration**
- On the **SMTP** card under **Notifications**, click **Connect SMTP** (or **Manage**)

**2. Choose the Auth Method and Provide Details**

Use the **AUTH METHOD** toggle to pick **Basic Auth** or **OAuth2**. Switching it clears any earlier test result.

For **Basic Auth**:

**SMTP Host** - Enter the hostname of your SMTP server (e.g., smtp.gmail.com)

**SMTP Port** - Specify the port number (e.g., 587 for secure connections)

**Email Address** - Provide the sender's email address

**Password** - Enter the password for the email account

For **OAuth2**, the password is not used. Enter:

**Token Endpoint URL** - The OAuth2 token endpoint of your mail provider

**Client ID** and **Client Secret** - The credentials for the OAuth2 client

**Scope** - The scope granting SMTP send permission (e.g., `https://outlook.office365.com/.default`)

The SMTP Host, SMTP Port and Email Address fields (shown in capitals in the form, as **SMTP HOST**, **SMTP PORT** and **EMAIL ADDRESS**) apply to both methods.

**3. Save or Update**

- Click **Test** to check the settings. **Save** (or **Update**) stays disabled until the test succeeds, and changing the auth method clears a previous test
- If SMTP is not configured, click **Save** to set up the integration
- If SMTP is already configured, click the **Edit** pencil, update the fields, test again and click **Update** to apply changes. **Cancel** closes the dialog without saving

**4. Confirmation**

A success message confirms the SMTP integration is configured successfully.

### Error Handling

Error messages will indicate issues such as "Unable to connect to SMTP server" or "Invalid email credentials."

---

## Slack Integration

Connect a Slack channel to CloudPi so your cost policies and workflows can post messages straight into your team's workspace. You connect the channel once from the Integrations hub, and CloudPi handles the delivery details from then on.

### Prerequisites

- Admin access to Integrations
- A Slack incoming webhook URL for the channel you want CloudPi to post into. Create this in your own Slack workspace before you begin.

### Steps to Configure

**1. Open the Slack Integration**

- Navigate to **Admin Settings** → **Integration**
- On the **Slack** card, click **Connect Slack** (or **Manage** if Slack is already connected)

**2. Provide Required Details**

On the Slack page, click **Connect Slack** and complete the following:

| Field | Required | Description |
|-------|----------|-------------|
| **Webhook URL** | Yes | The incoming webhook URL from your Slack workspace, in the form `https://hooks.slack.com/services/…`. It is visible only while you type it and is masked everywhere after saving |
| **Channel label** | Yes | A display label only, shown on the Integrations hub card so your team can see where messages are going. It does not route anything — messages always go to the channel the webhook was created for in Slack |
| **Label** | No | A private note for your own reference. It is not shown on the Integrations hub card and is never sent to Slack |

![Connect Slack dialog](images/slack-connect-dialog.png)

**3. Send a Test Message**

Click **Send test message** to confirm the webhook is live. The button becomes available once the URL you have entered is a valid Slack webhook, and it works before you save, so you can verify the connection without committing to it. CloudPi reports the result in plain language, including the specific reason if the message could not be delivered.

**4. Save**

Click **Save**. Saving runs the same check as **Send test message**; if the webhook cannot deliver, CloudPi shows the reason and saves nothing.

Once saved, the Slack card on the Integrations hub shows the **Channel label**, and the Slack page shows the channel label, your label and a masked version of the webhook URL.

![Slack card on the Integrations hub, showing a connected channel](images/slack-integration-card.png)

### Editing the Connection

To change the connection, click **Manage** on the Slack card, then **Edit** (the dialog is titled **Edit Slack Webhook**), and click **Update** when you are done. You will need to paste the webhook URL again. CloudPi treats the URL as a credential and never displays it in full once saved, so it cannot be pre-filled for you.

### Disconnecting Slack

Disconnecting opens a **Disconnect Slack?** dialog; confirm with **Disconnect**, and CloudPi removes the connection from your workspace.

CloudPi looks up the webhook each time a message is sent, so disconnecting takes effect immediately: workflows and policies that post to Slack stop delivering until you reconnect.

### Things to Know

- **One channel per workspace.** CloudPi supports a single connected Slack webhook per workspace. The page notes: *One webhook per workspace — connecting a new one replaces the current channel for everyone.* Messages from every project are delivered to that one channel.
- **Rotating a webhook.** If you replace the webhook in Slack, update it in CloudPi as well. Workflows pick up the new webhook on their next message; there is nothing to change in the workflows themselves.

### Error Handling

If a test message fails, CloudPi reports the reason returned by Slack, such as a webhook that no longer exists, a channel that has been deleted, or a webhook that Slack has blocked from posting. Reconnect with a newly generated webhook URL to resolve these.

---

## Related

- [SSO Setup](SSOSetup.md)
- [Integrations Catalog](IntegrationsCatalog.md) — the list of supported tools
- [Cloud Onboarding](CloudOnboarding.md) — connecting AWS, Azure, GCP, Databricks and the AI providers
- [Admin Settings](AdminSetting.md)
