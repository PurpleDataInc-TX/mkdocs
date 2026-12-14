# Connect GCP

## Overview

Connect Google Cloud to CloudPi to ingest billing exports and enable cost analysis and reporting.

The steps below are the provider-side setup in GCP. For the CloudPi side - the wizard fields and screenshots - see [Cloud Onboarding - GCP](CloudOnboarding.md#gcp-cloud-onboarding). For the combined reference, see [Provider Connections](ProviderConnections.md#connect-gcp).

## Prerequisites

**BigQuery Billing Export Enabled**

GCP billing export must be enabled to a BigQuery dataset containing detailed billing data.

**IAM Permissions to Configure Access**

Permissions to:

- Create a service account.
- Assign IAM roles on the billing project.
- Grant access to the billing dataset.

**GCP Service Account with Credentials**

- A customer-created GCP service account with the required IAM roles assigned.
- A service account key file (credentials.json) generated from this account, which will be provided to CloudPi for authentication.

## Configuration Workflow

1. Enable BigQuery billing export.
2. Grant CloudPi access to the billing project.
3. Grant CloudPi access to the BigQuery dataset.
4. (Optional) Grant viewer access for active resources.
5. Add the GCP details in CloudPi.
6. Validate the connection and the imported data.

## Step 1 - Enable BigQuery Billing Export

1. Open **Billing** in GCP.
2. Enable detailed billing export to a BigQuery dataset.
3. Confirm the dataset and project IDs.

## Step 2 - Grant Project-Level Access

Grant the CloudPi service account **BigQuery Job User** on the billing project.

## Step 3 - Grant Dataset Access

Grant the CloudPi service account **BigQuery Data Viewer** on the billing dataset.

## Step 4 - Optional: Active Resource Access

If you want active resource visibility (Recommendations), grant **Compute Viewer** and **Monitoring Viewer**.

For the full set of roles to assign - read-only and write/remediation - see
[GCP Permissions](GCPPermissions.md).

## Step 5 - Connect in CloudPi

1. In CloudPi, go to **Admin Settings → Integration** and select **Manage** on the **GCP** card.
2. In the **Connection** step, choose the **File type** and fill in the fields for it:
   - **Big Query** - **GCP project ID**, **Dataset ID**, and **Table ID** of the billing export.
   - **Paraquet File** - **Bucket name**, **Bucket location**, and **Folder path** where the export files are stored, plus the **CUR version** (CUR 2.0).
3. Under **Credentials**, select an existing **Master Service Account (MSA)** with read access, or select **New service account**. For GCP you can either:
   - Upload the service account key file (`.json`) - CloudPi confirms with *Service account file loaded successfully* - or
   - Enter the values from that key: **Project ID**, **Client Email**, **Private Key**, **Private Key ID**, and **Client ID**, plus the optional **Impersonation target** when CloudPi should act as another service account.
4. Select **Run test** to confirm CloudPi can read the billing data, then continue through the **Months** and **Import** steps.

When **Recommendations** or **Automation** is enabled, the **Connection** step also offers the CloudPi role modules for those features - the **CloudPi Read Role (Terraform Module)** (`cloudpi-gcp-readonly.zip`) for generating cost optimization recommendations, and the **CloudPi Write Role (Terraform Module)** (`cloudpi-gcp-write.zip`) for automated resource management.

## Step 6 - Validate

- The project appears on the **GCP Billing Entities** page - check its **Status** column.
- Use **Sync** on a row to check for newly written export files, and the **Need attention** tab to filter the entities that need a look.
- Validate the ingested cost in **Analysis → Billing Analysis** and **Dashboards**.

## Troubleshooting

If data does not appear:
- Verify the billing export is active.
- Confirm the dataset permissions for the CloudPi service account.
- Confirm the **File type** and its fields match the export - the BigQuery project, dataset and table, or the bucket folder and CUR version.

For assistance, contact **support@cloudpi.ai**.
