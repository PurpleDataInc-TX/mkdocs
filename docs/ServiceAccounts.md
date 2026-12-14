# Service Accounts

Service Accounts in CloudPi enable secure connectivity between CloudPi and your cloud providers (AWS, Azure, GCP, Databricks, Anthropic and OpenAI). They store the credentials required for data collection, billing analysis, metrics gathering, and automated remediation actions.

---

## Overview

CloudPi uses a two-tier credential management system:

**Master Service Account (MSA)** - Organization-level credentials that can be shared across multiple projects within an organization

**Project Service Account (PSA)** - Project-level credentials that can either use their own dedicated credentials or inherit from an MSA

This architecture provides flexibility in managing cloud credentials while maintaining security and reducing credential sprawl.

---

## Navigating to Service Accounts

1. Go to **Admin Settings** from your CloudPi dashboard
2. Expand the **Service Accounts** dropdown in the left navigation
3. Select either **Master Accounts** or **Project Accounts**

Both pages have the same layout: a **Search by name...** field, provider and status filters, a **Refresh** action, and a **Create MSA** / **Create PSA** button.

---

## Master Service Accounts (MSA)

Master Service Accounts are organization-level cloud provider credentials used for data collection across the organization. MSAs provide centralized credential management and can be shared with multiple Project Service Accounts.

![Master Service Accounts page with its columns and filters](images/serviceaccounts-msa-list.png)

### MSA Overview Page

The Master Service Accounts page lists every configured MSA with the following columns:

| Column | What it shows |
|--------|---------------|
| **Name** | The MSA identifier |
| **Provider** | Cloud provider badge (AWS, Azure, GCP, Databricks, Anthropic, OpenAI) |
| **Status** | **Active** or **Deactivated** |
| **Service Types** | The operations this MSA is configured for, or *No types assigned* |
| **Organization** | The organization the MSA belongs to |
| **Attached PSAs** | How many Project Service Accounts use this MSA's credentials |
| **Created** | Creation date |
| **Actions** | **Edit** and **Delete** |

### Filtering MSAs

Use the filters at the top of the page to find specific MSAs:

**Search by name...** - Enter an MSA name to search

**All Providers** - Filter by cloud provider (AWS, Azure, GCP, Databricks, Anthropic, OpenAI)

**All Statuses** - Filter by status (**Active**, **Deactivated**)

### Creating a Master Service Account

Select **Create MSA** to open the Create Master Service Account dialog.

![Create Master Service Account - Basic Info step](images/serviceaccounts-msa-create.png)

#### Step 1: Basic Info

**MSA Name** - Enter a unique name for identification (e.g., Production AWS Account)

**Provider** - Select the cloud platform: **AWS**, **Azure**, **GCP**, **Databricks**, **Anthropic**, or **OpenAI**. Cannot change after creation.

**Service Types** - *Select the operations this MSA can perform. Remediation allows write operations.*

| Service type | What it allows | Access |
|--------------|----------------|--------|
| **Collector** | Resource discovery and inventory | Read-only |
| **Billing Collector** | Cost and usage data collection | Read-only |
| **Metrics Collector** | Performance metrics collection | Read-only |
| **Remediation** | Execute actions (start/stop, resize) | Read-write |

A service type that is already assigned elsewhere is reported as a **Service type conflict**.

Select **Next** to proceed to credentials.

#### Step 2: Credentials

Provide the cloud provider credentials based on the selected provider:

**For AWS:**
- **AWS Authentication** - **Access keys (IAM)** (default) or **Instance profile (keyless)**, where the EC2 instance profile on the collector VM supplies the base credentials and the fields below become optional
- **Access Key ID**, **Secret Access Key**, and **Region** - required
- **Target Account ID**, **Role ARN** (format `arn:aws:iam::{account-id}:role/{role-name}`), and **External ID** - optional, for cross-account access

**For Azure:**
- **Tenant ID**, **Client ID**, and **Client Secret**
- **Subscription ID** - Optional, for subscription scoping

**For GCP:**
- Enter **Project ID**, **Client Email**, **Private Key**, **Private Key ID**, **Client ID**, and the optional **Impersonation target**
- Copy these values from the service account's JSON key file. Download it from: Google Cloud Console → IAM & Admin → Service Accounts → Keys

**For Databricks:**
- The **underlying cloud** (AWS, Azure, or GCP) whose credentials are used, and the **connection type**: **Storage (File Export)** or **Direct SQL (Service Principal)**

**For Anthropic and OpenAI:**
- The storage credentials of the cloud holding the AI cost export

Use **Test Connection** to validate the credentials (*Testing Connection...* while it runs) - on success the dialog reports **Connection successful!** with the provider details it found.

![Create Master Service Account - Credentials step for AWS](images/serviceaccounts-msa-credentials.png)

**Create MSA** becomes available after a successful connection test. Select it to complete the setup.

### Managing MSAs

**Edit MSA** - Select the Edit icon to modify MSA settings

![Edit Master Service Account dialog](images/serviceaccounts-msa-edit.png)

The Edit Master Service Account dialog allows you to modify:

**Basic Information:**
- **MSA Name** - Update the unique identifier
- **Cloud Provider** - Displayed but *Cannot change after creation*
- **Service Types** - Add or remove service types

**Update Credentials (Optional):**
- Secrets are hidden for security; non-secret identifiers are shown for reference
- Leave all fields empty to keep the existing credentials
- Fill in new values to replace them

Select **Update MSA** to save changes.

**Delete MSA** - Select the Delete icon to remove an MSA

The **Delete Master Service Account** dialog asks you to confirm. If the MSA is attached to an organization or has PSAs, you must also acknowledge the impact:

- Select the confirmation **I understand the impact and want to proceed with deletion**, if shown
- Select **Delete** to confirm removal
- Select **Cancel** to keep the MSA

**Note:** If PSAs are attached to this MSA, they become **Orphaned** after deletion.

---

## Project Service Accounts (PSA)

Project Service Accounts are project-level credentials that enable cloud connectivity for specific projects. PSAs can either maintain their own credentials or inherit them from a Master Service Account. They can be created for **AWS**, **Azure**, **GCP**, and **Databricks**; an existing Anthropic or OpenAI PSA keeps its provider when edited.

![Project Service Accounts page](images/serviceaccounts-psa-page.png)

### PSA Overview Page

The Project Service Accounts page lists every configured PSA with the following columns:

| Column | What it shows |
|--------|---------------|
| **Name** | The PSA identifier |
| **Provider** | Cloud provider badge |
| **Credential Source** | How the PSA authenticates - **Own Credentials**, **Inherited from MSA**, or **Orphaned (MSA deleted)** |
| **Service Types** | The operations this PSA is configured for, or *No types assigned* |
| **Project** | The CloudPi project this PSA belongs to |
| **Status** | **Active** or **Deactivated** |
| **Created** | Creation date |
| **Actions** | **Edit** and **Delete** |

### Credential Modes

**Own** - The PSA stores its own credentials. Shown as a green (success) chip.

**Inherited** - The PSA reuses credentials from a linked MSA. Shown as a blue (info) chip labelled **Inherited from MSA**.

**Orphaned** - The PSA was inherited, but the MSA was deleted. Shown as an amber (warning) chip labelled **Orphaned (MSA deleted)**, and requires either providing own credentials or linking to another MSA.

### Filtering PSAs

**Search by name...** - Enter a PSA name to search

**All Credential Modes** - Filter by mode (**All Modes**, **Own Credentials**, **Inherited from MSA**, **Orphaned (MSA deleted)**)

**All Providers** - Filter by cloud provider

**Status** - Filter by status (**Active**, **Deactivated**)

### Creating a Project Service Account

Select **Create PSA** to open the Create Project Service Account dialog.

![Create Project Service Account - Basic Info step](images/serviceaccounts-psa-create.png)

#### Step 1: Basic Info

**PSA Name** - Enter a unique name for identification (e.g., Production Data Collector)

**Cloud Provider** - Select the cloud platform. Cannot change after creation.

**Project** - Select a cloud provider first to see matching projects. Cannot change after creation.

Select **Next** to proceed to credential source.

#### Step 2: Credential Source

*How will this PSA authenticate?*

**Own Credentials** - This PSA will have its own dedicated credentials for authentication
- Requires providing the full credential details in the next step

**Inherit from MSA** - Use credentials from an existing Master Service Account
- The PSA uses the linked MSA's credentials

**Credential mode cannot be changed after creation.**

Select **Next** to proceed to configuration.

#### Step 3: Configuration

If inheriting, select the MSA in **Master Service Account**. If using own credentials, enter them as described in [Step 2: Credentials](#step-2-credentials) and test the connection. In both cases, choose the **Service Types**.

!!! note "Databricks"
    The PSA dialog currently shows no credential fields for a Databricks PSA with its own credentials. Use **Inherit from MSA**.

Select **Create PSA** to complete the setup.

### Managing PSAs

**Edit PSA** - Select the Edit icon to modify PSA settings

The Edit Project Service Account dialog shows:

**Basic Information:**
- **PSA Name** - Update the identifier
- **Cloud Provider** - Displayed but *Cannot change after creation*
- **Project** - Displayed but *Cannot change after creation*

**Credential Source:**
- **Own Credentials** - This PSA will have its own dedicated credentials for authentication
- **Inherit from MSA** - Use credentials from an existing Master Service Account

Note: Credential mode cannot be changed after creation.

**Master Service Account** - Shown for an inherited PSA; it can't be changed after creation

**Service Types** - Update service types as needed

Select **Update PSA** to save changes.

**Delete PSA** - Select the Delete icon to remove a PSA from the project

The **Delete Project Service Account** dialog confirms the action - when the PSA holds its own credentials it also warns *This PSA has its own credentials that will be permanently deleted*. Select **Delete** to confirm.

### Credential Mode States

**Own** - The PSA has dedicated credentials stored in CloudPi

**Inherited** - The PSA uses credentials from a linked Master Service Account. The MSA name is displayed (e.g., "Inherited from MSA")

**Orphaned** - The PSA previously inherited credentials but the linked MSA was deleted. Displays as "Orphaned (MSA deleted)". The linked MSA can't be changed by editing, so create a new PSA.

---
