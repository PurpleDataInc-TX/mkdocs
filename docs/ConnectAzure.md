# Connect Azure

## Overview

Connect Azure to CloudPi to ingest Azure cost exports and enable detailed billing analysis and reporting.

The steps below are the provider-side setup in Azure. For the CloudPi side - the wizard fields and screenshots - see [Cloud Onboarding - Azure](CloudOnboarding.md#azure-cloud-onboarding). For the combined reference, see [Provider Connections](ProviderConnections.md#connect-azure).

## Prerequisites

- Azure billing access, plus permission to create app registrations and service principals.
- Ability to create or manage Cost Management exports and storage access.
- Your billing account type identified (CSP, EA, MCA, or standard).

## Configuration Workflow

1. Create a service principal (app registration).
2. Grant billing permissions.
3. Create a Cost Management export.
4. Grant CloudPi read-only access to the export storage.
5. Add the Azure credentials and export details in CloudPi.
6. Validate the connection and the imported data.

## Step 1 - Create a Service Principal

1. Create an **App Registration** in Microsoft Entra ID.
2. Generate a **Client Secret**.
3. Record the **Tenant ID** and **Client ID**.

## Step 2 - Grant Billing Permissions

Assign **Storage Blob Data Reader** (on the export storage), **Cost Management Reader**, and **Billing Account Reader** to the service principal.

For the full set of roles to assign - read-only and write/remediation - see
[Azure Permissions](AzurePermissions.md).

## Step 3 - Create the Billing Export

1. Open **Cost Management > Exports**.
2. Create a new export to a storage account, and note the storage account name, the container name, and the directory the files are written to.
3. Set the export up to match what you will select in CloudPi:
   - **Export type** - **FOCUS 1.0** or **Actual Cost**
   - **File format** - **CSV**, **CSV Compressed (GZIP)**, or **Parquet (Snappy)**

## Step 4 - Grant Storage Access

Grant the service principal **read-only** access to the container holding the export data.

## Step 5 - Connect in CloudPi

1. In CloudPi, go to **Admin Settings → Integration** and select **Connect Azure** on the **Azure** card (**Manage** once connected).
2. In the **Connection** step, enter the billing configuration - this is how CloudPi locates and reads the export:
   - **Storage account name** - the Azure Storage Account that contains your billing container.
   - **Container name** - the Blob Storage container where the billing data is stored.
   - **Directory** - the directory inside the container where the billing files are located.
   - **Export type** - **FOCUS 1.0** or **Actual Cost**, matching the export you created.
   - **File format** - **CSV**, **CSV Compressed (GZIP)**, or **Parquet (Snappy)**, matching the files in the container.
3. Under **Credentials**, select an existing **Master Service Account (MSA)** with read access, or select **New service account**, and enter:
   - **Tenant ID**, **Client ID**, and **Client Secret** from the app registration.
   - **Subscription ID** - optional, for subscription scoping.
4. Select **Run test** to confirm CloudPi can read the export in the storage container, then continue through the **Months** and **Import** steps.

When **Recommendations** or **Automation** is enabled, the **Connection** step also offers the CloudPi role modules for those features - the **CloudPi Read Role (Terraform Module)** (`cloudpi-azure-readonly-spn.zip`) for generating cost optimization recommendations, and the **CloudPi Write Role (Terraform Module)** (`cloudpi-azure-write-spn.zip`) for automated resource management.

## Step 6 - Validate

- The tenant appears on the **Azure Billing Entities** page - check its **Status** column.
- Use **Sync** on a row to check for newly written export files, and the **Need attention** tab to filter the entities that need a look.
- Validate the ingested cost in **Analysis → Billing Analysis** and **Cost Assignment**.

## Azure Account Types

If you use CSP, EA, or MCA billing accounts, follow the account-type specific instructions in your Azure billing portal before completing Step 5.

## Troubleshooting

If data does not appear:
- Verify the export is running and that storage access is correct.
- Confirm the reader roles are applied at the correct scope.
- Confirm the **Storage account name**, **Container name**, and **Directory** match the export destination, and that the **File format** matches the files in the container.

For assistance, contact **support@cloudpi.ai**.
