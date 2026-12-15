# Integrations Catalog

Everything CloudPi connects to is managed from one page: **Admin Settings → Integration**. This catalog lists what is there and where to read the detail, grouped the way the hub groups it.

Each card shows its own status — **Connected** or **Not configured** — and carries a **Connect {name}** button (for example **Connect SMTP**), or **Manage** once it is connected. The page is described in full in [Integrations](Integrations.md).

---

## Cloud Accounts

| Integration | What it brings in |
|-------------|-------------------|
| **AWS** | Cost and usage data, inventory, metrics |
| **Azure** | Cost data, subscriptions, inventory, metrics |
| **GCP** | Billing data, projects, inventory, metrics |
| **Databricks** | Databricks cost, mapped to the underlying cloud |

Cloud accounts are connected by onboarding rather than from the hub itself, because each one needs a billing export and credentials created in the provider. See [Cloud Onboarding](CloudOnboarding.md) and [Provider Connections](ProviderConnections.md).

## AI Providers

| Integration | What it brings in |
|-------------|-------------------|
| **Anthropic** | Claude API cost |
| **OpenAI** | OpenAI API cost |

Both are onboarded the same way as a cloud account, from the AI cost export.

## Ticketing & Workflow

| Integration | What it does |
|-------------|--------------|
| **Ticket Providers** — **Jira**, **Azure DevOps**, **ServiceNow** | Creates and tracks tickets raised from CloudPi findings, with per-project routing. One provider can be active at a time |

**Send Email**, **Resize App Service Plan**, **Delete App Service Plan**, **Create Ticket**, **Create Task**, **Trigger Webhook** and **Create PR** are workflow actions rather than integrations — see [Policies & Workflows](AutomationPolicies.md).

## Authentication

| Integration | What it does |
|-------------|--------------|
| **SSO** — **Okta**, **Azure AD / Microsoft Entra ID**, **Google Workspace**, **Keycloak** or **Auth0** | Signs your users in through your identity provider. CloudPi is the OIDC client; there is no SAML configuration |

See [SSO Setup](SSOSetup.md) for the identity-provider side.

## Notifications

| Integration | What it does |
|-------------|--------------|
| **SMTP** | Sends email notifications through your own mail server |
| **Slack** | Posts workflow and policy messages into one connected channel per workspace |

## Automation & Governance

| Integration | What it does |
|-------------|--------------|
| **Policy Management** | Holds your policy YAML in your own cloud storage, and syncs it with CloudPi |
| **Terraform** | Listed on the hub; not connectable from it yet, so its button stays disabled |

Policy Management is documented in [Policy YAML Sync](PolicyYAMLSync.md), including the credentials each storage provider needs.

---

## Worth Knowing

- **GitHub is not an integration card.** A GitHub token is entered on the **Create PR** workflow action, per workflow, not connected once for the workspace
- **Cloud accounts and AI providers are onboarded, not connected** — the hub links to their onboarding rather than asking for credentials there
- Most of the cards need **Admin Settings → Integration** write access, which is held by Workspace Administrators

---

## Related

- [Integrations](Integrations.md) — the hub, and each integration's setup steps
- [Cloud Onboarding](CloudOnboarding.md) — connecting a cloud or AI provider
- [SSO Setup](SSOSetup.md) — single sign-on
- [Policy YAML Sync](PolicyYAMLSync.md) — policy storage
