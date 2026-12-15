# Provider Connections

Before onboarding your cloud accounts to CloudPi, you must complete the provider-specific connection setup. This ensures the necessary permissions, billing exports, and credentials are properly configured in your cloud environment.

---

## Overview

Each cloud provider requires specific configurations to enable CloudPi to access billing data, metrics, and resources. Complete the relevant provider connection setup before proceeding with cloud onboarding.

| Provider | Key Requirements | Setup Guide |
|----------|-----------------|-------------|
| AWS | IAM Role, Data Exports (CUR), Cost Allocation Tags | [Connect AWS](#connect-aws) |
| Azure | App Registration, Cost Export, Storage Access | [Connect Azure](#connect-azure) |
| GCP | Service Account, BigQuery Export, IAM Roles | [Connect GCP](#connect-gcp) |

---

## Connect AWS

Connect AWS to CloudPi to ingest AWS Data Exports (CUR) billing data and enable detailed cost reporting, allocation, and optimization.

### Prerequisites

Before starting AWS onboarding, ensure you have the following:

- **AWS Billing Access** - Permission to create IAM roles, create Data Exports, and manage S3 buckets
- **Data Export Configuration** - An AWS Data Exports (CUR) export delivered to an S3 bucket in Parquet
- **Cost Allocation Tags** - Tags activated in AWS for proper cost categorization

### Configuration Workflow

1. Create the AWS Data Exports export
2. Activate cost allocation tags
3. Create the CloudPi IAM roles
4. Grant CloudPi access to the export bucket
5. Add the AWS details in CloudPi
6. Validate the connection and the imported data

### Step 1 - Create the AWS Data Exports Export

1. Open **Billing and Cost Management** in the AWS console and choose **Data Exports** in the navigation pane
2. Choose **Create export** and, under **Export type**, select **Standard data export**
3. Select the export type that matches the **CUR version** you will choose in CloudPi:
   - **CUR 2.0** or **FOCUS 1.2 with AWS columns** - support the table settings below
   - **FOCUS 1.0 with AWS columns** - has no table configurations, so it cannot include resource IDs or be set to hourly
4. Under **Data table configurations**, select **Include resource IDs** and set **Time granularity** to **Hourly**
5. For **Compression type and file format**, select **Parquet**
6. Under **Data export storage settings**, deliver the export to the S3 bucket of **This account** and configure the bucket (an existing one, or create a new one). Note its name and Region
7. For **S3 path prefix**, enter the directory that will hold the export - for example `cloudpi-cur`
8. Choose **Create**, then let the first delivery complete

Keep these values - CloudPi asks for them in the wizard's **Connection** step:

| CloudPi field | Value to enter |
|---------------|----------------|
| **S3 bucket name** | The bucket the export is delivered to |
| **S3 bucket location** | The Region of that bucket |
| **Folder path** | `<S3 path prefix>/<export name>`, the folder that holds `data/` and `metadata/`. Leave it empty when they sit at the bucket root |
| **CUR version** | The export type you selected in step 3 - **FOCUS 1.0**, **FOCUS 1.2**, or **CUR 2.0** |

### Step 2 - Activate Cost Allocation Tags

1. In AWS, navigate to **Cost Allocation Tags**
2. Activate the tags required for reporting and cost assignment

Tags that are not activated are not delivered in the export, so activate them before the first import if you intend to group cost by them.

### Step 3 - Create the CloudPi IAM Roles

Download the role modules from the onboarding wizard. They are offered only when **Recommendations** or **Automation** is selected; for billing only, create the role or user yourself.

1. In CloudPi, start the AWS onboarding and complete the **Organization** step
2. In the **Connection** step, download the module you need:
   - **CloudPi Read Role (Terraform Module)** (`cloudpi-aws-readonly.zip`) - read-only access, for generating cost optimization recommendations
   - **CloudPi Write Role (Terraform Module)** (`cloudpi-aws-write.zip`) - write access, used by Automation
3. Apply the module in the AWS account that owns the billing data; for cross-account access, apply it in the central account
4. Record the **Role ARN** of the role CloudPi should assume, and the **External ID** if your trust policy uses one

### Step 4 - Grant CloudPi Access to the Export Bucket

1. Update the S3 bucket policy to allow the CloudPi role to read the export files
2. Grant access to the whole export folder - both `data/` and `metadata/` - not just the Parquet files
3. Confirm the bucket and the role are in the Regions you will enter as **S3 bucket location**

### Step 5 - Connect in CloudPi

1. In CloudPi, go to **Admin Settings → Integration** and select **Connect AWS** on the **AWS** card (**Manage** once connected)
2. Complete the four wizard steps:

| Step | What you provide |
|------|------------------|
| **1. Organization** | The organization name (5-30 characters: letters, numbers, and underscores, with at least one letter) plus the account type and access type |
| **2. Connection** | The features to enable, the billing configuration (**S3 bucket name**, **S3 bucket location**, **Folder path**, **CUR version**), and the credentials |
| **3. Months** | The billing period (the last 3 months by default, up to 12 months back) and the files to import |
| **4. Import** | No input - CloudPi collects and processes the selected files |

3. Under **Credentials**, select an existing **Master Service Account (MSA)** with read access to the billing data, or select **New service account**. In the MSA dialog, choose the **AWS Authentication** method:
   - **Access keys (IAM)** - Provide the **Access Key ID**, **Secret Access Key**, and **Region**; add the **Target Account ID**, **Role ARN**, and the **External ID** if your trust policy uses one, for cross-account access
   - **Instance profile (keyless)** - The EC2 instance profile attached to the collector VM supplies the base credentials, and the fields above become optional
4. Select **Run test** to confirm CloudPi can read the export in the bucket before you continue
5. Select **Import Now** in the **Months** step to start the import

### Step 6 - Validate

- The organization is listed on the **AWS Billing Entities** page, with its current state in the **Status** column
- Use **Sync** on a row to check for newly delivered billing files, and the **Need attention** tab to filter the entities that need a look
- Confirm the ingested cost in **Analysis → Billing Analysis**, then group it into rules and projects in **Cost Assignment**

For the full walkthrough with screenshots, see [Cloud Onboarding - AWS](CloudOnboarding.md#aws-cloud-onboarding). The service account details are in [Service Accounts](ServiceAccounts.md).

For detailed AWS-side instructions, see [Connect AWS](ConnectAWS.md).

---

## Connect Azure

Connect Azure to CloudPi to ingest cost exports and enable detailed billing analysis and reporting.

### Prerequisites

Before starting Azure onboarding, ensure you have the following:

- **Azure Billing Access** - Permission to create app registrations and service principals
- **Cost Management Exports** - Ability to create or manage Cost Management exports and storage access
- **Billing Account Type** - Identify your billing account type (CSP, EA, MCA, or standard)

### Configuration Workflow

1. Create a service principal (app registration)
2. Assign the Azure roles for the features you enable
3. Create a Cost Management export
4. Grant CloudPi read-only access to the export storage
5. Add Azure credentials and export details in CloudPi
6. Validate ingestion and backfill if needed

### Step 1 - Create a Service Principal

1. Create an **App Registration** in Microsoft Entra ID
2. Generate a **Client Secret**
3. Record **Tenant ID** and **Client ID**

### Step 2 - Assign Azure Roles

Assign the roles to the service principal for the features you enable in CloudPi.

| Feature | Roles |
|---------|-------|
| **Billing** (always on) | **Storage Blob Data Reader** on the export container, **Cost Management Reader** and **Billing Account Reader** |
| **Recommendations** | The Billing roles, plus **Reader** and **Monitoring Reader** |
| **Automation** | The roles above, plus the Contributor roles for the services you want to remediate |

See [Azure Permissions](AzurePermissions.md) for scopes, the Contributor roles and the Terraform modules.

### Step 3 - Create the Billing Export

1. Open **Cost Management > Exports**
2. Create a new export to a storage account
3. Confirm export frequency and format meet CloudPi requirements

### Step 4 - Grant Storage Access

Grant the service principal **read-only** access to the storage container holding the export data.

### Step 5 - Connect in CloudPi

1. In CloudPi, go to **Admin Settings → Integration** and select **Connect Azure** on the **Azure** card (**Manage** once connected)
2. Complete the four wizard steps:

| Step | What you provide |
|------|------------------|
| **1. Organization** | The organization name (5-30 characters: letters, numbers and underscores, with at least one letter) and the access type (single tenant; multi tenant is not yet available) |
| **2. Connection** | The features to enable, the billing configuration (**Storage account name**, **Container name**, **Directory**, **Export type**, **File format**), and the credentials |
| **3. Months** | The billing period (the last 3 months by default, up to 12 months back) and the files to import |
| **4. Import** | No input - CloudPi collects and processes the selected files |

3. Under **Credentials**, select an existing **Master Service Account (MSA)** or select **New service account** and enter the **Tenant ID**, **Client ID** and **Client Secret** (**Subscription ID** is optional)
4. Select **Run test** to confirm CloudPi can read the billing data, then **Save & continue**
5. Select **Import Now** in the **Months** step to start the import

### Step 6 - Validate

- The entity is listed on the **Azure Billing Entities** page, with its current state in the **Status** column
- Use **Sync** on a row to import additional billing files, and the **Need attention** tab to filter the entities that need a look
- Confirm the ingested cost in **Analysis → Billing Analysis**, then group it into rules and projects in **Cost Assignment**

For the full walkthrough with screenshots, see [Cloud Onboarding - Azure](CloudOnboarding.md#azure-cloud-onboarding). The service account details are in [Service Accounts](ServiceAccounts.md).

For detailed Azure-side instructions, see [Connect Azure](ConnectAzure.md).

---

## Connect GCP

Connect Google Cloud to CloudPi to ingest BigQuery billing exports and enable cost analysis and reporting.

### Prerequisites

Before starting GCP onboarding, ensure you have the following:

**BigQuery Billing Export Enabled**

GCP billing export must be enabled to a BigQuery dataset containing detailed billing data.

**IAM Permissions to Configure Access**

Permissions to:

- Create a service account
- Assign IAM roles on the billing project
- Grant access to the BigQuery billing dataset

**GCP Service Account with Credentials**

- A customer-created GCP service account with the required IAM roles assigned
- A service account key file (credentials.json) generated from this account, which will be provided to CloudPi for authentication

### Configuration Workflow

1. Enable BigQuery billing export
2. Grant CloudPi access to the billing project
3. Grant CloudPi access to the BigQuery dataset
4. (Optional) Grant viewer access for active resources
5. Add GCP details in CloudPi
6. Validate ingestion and backfill if needed

### Step 1 - Enable BigQuery Billing Export

1. Open **Billing** in GCP
2. Enable detailed billing export to a BigQuery dataset
3. Confirm dataset and project IDs

### Step 2 - Grant Project-Level Access

Grant the CloudPi service account **BigQuery Job User** on the billing project.

### Step 3 - Grant Dataset Access

Grant the CloudPi service account **BigQuery Data Viewer** on the billing dataset.

### Step 4 - Optional: Active Resource Access

If you want active resource visibility, grant **Compute Viewer** and **Monitoring Viewer** on the relevant projects.

### Step 5 - Connect in CloudPi

1. In CloudPi, go to **Admin Settings → Integration** and select **Connect GCP** on the **GCP** card (**Manage** once connected)
2. Complete the four wizard steps:

| Step | What you provide |
|------|------------------|
| **1. Organization** | The organization name (5-30 characters: letters, numbers and underscores, with at least one letter), the account type and the access type |
| **2. Connection** | The features to enable, the billing configuration (**File type**: **Big Query** needs **GCP project ID**, **Dataset ID** and **Table ID**; **Paraquet File** needs **Bucket name**, **Bucket location**, **Folder path** and **CUR version**), and the credentials |
| **3. Months** | The billing period (the last 3 months by default, up to 12 months back) and the files to import |
| **4. Import** | No input - CloudPi collects and processes the selected files |

3. Under **Credentials**, select an existing **Master Service Account (MSA)** with read access to the billing data, or select **New service account** and enter the service account key details
4. Select **Run test** to confirm CloudPi can read the billing data, then **Save & continue**
5. Select **Import Now** in the **Months** step to start the import

### Step 6 - Validate

- The entity is listed on the **GCP Billing Entities** page, with its current state in the **Status** column
- Use **Sync** on a row to import additional billing files, and the **Need attention** tab to filter the entities that need a look
- Confirm the ingested cost in **Analysis → Billing Analysis**, then group it into rules and projects in **Cost Assignment**

For the full walkthrough with screenshots, see [Cloud Onboarding - GCP](CloudOnboarding.md#gcp-cloud-onboarding). The service account details are in [Service Accounts](ServiceAccounts.md).

For detailed GCP-side instructions, see [Connect GCP](ConnectGCP.md).

---

## Troubleshooting

If data does not appear after completing the connection setup:

**AWS:**
- Verify Data Exports delivery to S3
- Confirm tag activation
- Recheck IAM role trust and bucket policies

**Azure:**
- Verify the export is running and storage access is correct
- Confirm the Azure roles are assigned at the correct scope

**GCP:**
- Verify billing export is active
- Confirm dataset permissions for the CloudPi service account

For assistance, contact **support@cloudpi.ai**.

---
