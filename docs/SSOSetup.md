# SSO Setup

CloudPi supports Single Sign-On over **OpenID Connect (OIDC)** only. CloudPi is the OIDC client: your identity provider authenticates the user and returns tokens to CloudPi. There is no SAML configuration to set up.

---

## Supported Providers

| Provider Type | Notes |
|---------------|-------|
| **Azure AD / Microsoft Entra ID** | Issuer URL is your tenant's OIDC endpoint |
| **Okta** | Uses the Okta org authorization server |
| **Google Workspace** | Issuer URL is `https://accounts.google.com` |
| **Keycloak** | Uses your realm's issuer URL |
| **Auth0** | Configured as a standard OIDC provider |

---

## Before You Begin

- **Admin access in CloudPi** — SSO is configured from **Admin Settings → Integration** and needs write access there
- **An application registered with your identity provider**, with the redirect URI your provider requires for CloudPi. CloudPi's SSO page reminds you to set it, but the URI itself is configured on the provider side
- **The issuer URL** for your provider, the one its discovery document (`/.well-known/openid-configuration`) sits under
- **The Client ID and Client Secret** issued for that application
- **Scopes** — the list must include `openid`
- **Your users invited to CloudPi** — a user can authenticate with OIDC only after they have been invited to the workspace. Invite them first; see [User Management](UserManagement.md)

---

## Configuration Steps

**1. Open the SSO page**

- In the left navigation, open **Admin Settings → Integration**
- On the **SSO** card, click **Connect SSO** (or **Manage** if a provider is already connected)
- The page opens with **Single Sign-On Configuration**

If nothing is configured yet, the page shows a note listing the supported provider types. If a provider is already in place, CloudPi says so and offers **Edit Configuration** and **Remove SSO Configuration**.

**2. Fill in Basic Configuration and Provider Settings**

| Field | What to enter |
|-------|---------------|
| **Provider Type** | Azure AD / Microsoft Entra ID, Okta, Google Workspace, Keycloak, or Auth0 (under **Basic Configuration**) |
| **Issuer URL** (under **Provider Settings**) | Your provider's issuer, for example `https://accounts.google.com` |
| **Client ID** | The client (application) ID from your provider |
| **Client Secret** | The client secret issued for that application |
| **Scopes** | A space-separated list of scopes that must include `openid` |

**3. Test the configuration**

- Click **Test Configuration** before saving. The button needs a non-empty **Client Secret**. CloudPi checks the issuer and the client details against your provider and reports the result, naming the step that failed when it fails
- **Save** stays disabled until that test succeeds, so an unverified configuration cannot be stored

**4. Save**

- Click **Save** to create the configuration, or **Update** if you are changing one that exists. **Cancel** discards your changes
- A success message confirms the SSO integration is configured

**5. Pilot before rollout**

Test with a single user before you rely on SSO for everyone.

---

## Managing the Configuration

| Action | How |
|--------|-----|
| **Edit** | Click **Edit Configuration** (pencil). The fields reopen. You can leave **Client Secret** blank to keep the current secret when you change only other settings, such as scopes, but you cannot run **Test Configuration** without a secret |
| **Update** | Once you have changed the configuration, **Update** stays disabled until **Test Configuration** succeeds. To change the issuer URL or client ID, re-enter the **Client Secret**, run the test, then click **Update** |
| **Remove** | Click **Remove SSO Configuration** (bin), confirm with **Remove Configuration** in the **Remove SSO Configuration** dialog, and SSO is deleted for the workspace. Users then sign in with their CloudPi password again |

---

## Troubleshooting

- **Issuer unreachable or client rejected** — re-run **Test Configuration**; the alert names the step that failed. Check the issuer URL points at the provider's OIDC endpoint and that the client ID and secret match the application
- **The user is authenticated but cannot get in** — the user must already be invited to CloudPi, and their email at the provider must match the invited account
- **Wrong menus or no data after sign-in** — authentication is separate from permissions. Check the user's role and scope in [Role-Based Access Control](rbac.md)
- **Removing SSO** — removing the configuration does not remove users; they keep their accounts and fall back to password sign-in

For assistance, contact **support@cloudpi.ai**.

---

## Related

- [Integrations](Integrations.md#sso-single-sign-on-integration) — the Integrations hub
- [User Management](UserManagement.md) — inviting users before they sign in with SSO
- [Role-Based Access Control](rbac.md) — what each user can see once they are in
