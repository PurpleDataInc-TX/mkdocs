# Cloud Onboarding

Cloud Onboarding in CloudPi allows you to connect your cloud and AI provider accounts (AWS, Azure, GCP, Databricks, Anthropic and OpenAI) to enable data collection, billing analysis, metrics gathering, and automated remediation actions.

---

## Overview

The onboarding process follows a guided 4-step wizard:

1. **Organization** - Name the billing entity and select its account, access and cloud options
2. **Connection** - Select features, point CloudPi at the billing export, and provide the credentials
3. **Months** - Validate the export and pick the billing period and the files to import
4. **Import** - Collect and process the selected billing data

---

## AWS Cloud Onboarding

Connect your AWS organization to CloudPi and configure billing data collection with the guided wizard.

!!! note "Prerequisites"
    - **AWS Billing Access** – Permission to create IAM roles and manage AWS Data Exports (CUR)
    - **Data Export Configuration** – An AWS Data Exports (CUR) export writing Parquet billing files to an S3 bucket
    - **Cost Allocation Tags** – Tags activated in AWS for cost categorization

    For detailed setup, see [Provider Connections - AWS](ProviderConnections.md#connect-aws).

### Open the wizard

In CloudPi, go to **Admin Settings → Integration** and select **Connect AWS** on the **AWS** card (**Manage** once connected). On an empty page, select **Onboard Your AWS Organization**.

![AWS Billing Entities page](images/aws-billing-entities-page.png)

The **AWS Billing Entities** page (*View and manage AWS organizations from the list below.*) lists the organizations you have connected, with their account type, access type and status. Select **Add AWS Billing Entity** - or **Onboard Your AWS Organization** while the list is still empty - to open the **Connect AWS** dialog (*Connect an AWS organization and configure billing data collection, step by step.*), which walks through four steps:

| Step | What you do |
|------|-------------|
| **1. Organization** | Name the billing entity and select the account and access types |
| **2. Connection** | Select features, point CloudPi at the billing export, and choose the credentials |
| **3. Months** | Pick the billing period and the files to import |
| **4. Import** | Collect and process the selected billing data |

### Step 1: Organization

**Organization name** - How this billing entity appears across CloudPi. Must be 5-30 characters: letters, numbers and underscores, with at least one letter.

**Account type** - Select the type of account for onboarding:

- **Organization account** - Manage multiple AWS accounts centrally under a single organization
- **Management account** - Manage AWS services independently within a standalone account

**Access type** - Select the access type that matches your use case:

- **Cross account** - Enable access across multiple AWS accounts via a central account
- **Standard account** - Manage resources within a single AWS account

Select **Continue** to move to the Connection step.

![AWS onboarding - step 1 Organization](images/aws-onboarding-step-1-organization.png)

### Step 2: Connection

**Features** - Choose one or more features to enable specific functionalities for your AWS account:

- **Billing** - Enable billing-related features & integrations. Always enabled for AWS onboarding.
- **Recommendations** - Enable optimization recommendations
- **Automation** - Enable automated cloud cost governance

**Billing configuration** - Where AWS Data Exports writes your billing data:

- **S3 bucket name** - The name of the AWS S3 bucket where billing data is stored
- **S3 bucket location** - The AWS region where your S3 bucket is located
- **Folder path** - The export folder AWS Data Exports created in your bucket, the one containing `data/` and `metadata/`. Leave it empty when `data/` and `metadata/` are at the bucket root.
- **CUR version** - The version of the AWS Cost and Usage Report (CUR) format to use: **FOCUS 1.0**, **FOCUS 1.2** or **CUR 2.0**

**Recommendation configuration** - Shown when **Recommendations** is selected. Download the **CloudPi Read Role (Terraform Module)** (`cloudpi-aws-readonly.zip`) to create a CloudPi IAM role for generating cost optimization recommendations.

**Automation configuration** - Shown when **Automation** is selected. Download the **CloudPi Write Role (Terraform Module)** (`cloudpi-aws-write.zip`) to create a CloudPi IAM role for automated resource management.

**Credentials** - Select an existing **Master Service Account (MSA)** with read access to your AWS billing data, or select **New service account** to create one. A new MSA stores the credentials for reuse across organizations:

- **AWS Authentication** - Select the authentication method:
    - **Access keys (IAM)** - Programmatic credentials for the AWS account
    - **Instance profile (keyless)** - The EC2 instance profile (IAM role) attached to the collector VM supplies the base credentials, so the fields below are optional (for example a region, or a role to assume cross-account)
- **Access Key ID** and **Secret Access Key** - Programmatic credentials for the AWS account
- **Region** - The region the credentials belong to
- **Target Account ID** - The account CloudPi accesses, for cross-account onboarding
- **Role ARN** - Required for cross-account access. Format: `arn:aws:iam::{account-id}:role/{role-name}`
- **External ID** - Required when the role's trust policy uses one

**Test the connection** - Select **Run test** to confirm CloudPi can read the billing export in your S3 bucket with the selected service account. On success the panel shows **Connected** and the toast *Cost and billing Parquet file is accessible, structure and data are valid.* Select **Save & continue** to trigger account discovery and move to the Months step.

![AWS onboarding - step 2 features and billing configuration](images/aws-onboarding-step-2-features.png)

![AWS onboarding - step 2 credentials and connection test](images/aws-onboarding-step-2-credentials.png)

### Step 3: Months

**1. Select Billing Period** - The last 3 months are selected by default; adjust the date range if needed (**Default: Last 3 months | Max: 12 months back**). The export is scanned automatically the first time; select **Scan for Files** to scan again after changing the period. CloudPi then lists the months with data available.

**2. Select Files to Import** - Choose the billing files to import:

- The counters show how many files are **Imported** and how many are **Pending**
- Use **Select All** / **Deselect All** to change the selection in one click
- Each row shows the file name, its size and the billing period it belongs to, with a per-file status

Select **Import Now** to start importing the selected files.

![AWS onboarding - step 3 billing period](images/aws-onboarding-step-3-billing-period.png)

![AWS onboarding - step 3 files to import](images/aws-onboarding-step-3-files.png)

### Step 4: Import

The last step reports the collection progress:

- **Billing Files in sync from S3 Bucket** with *Please wait while we collect and process your AWS Billing data.* and an overall completion percentage
- **Files Being Processed** - each selected file with its status (**Processing**, **Completed**)
- On completion, **Billing Data Collection from S3 sync Complete!**, or **Billing Data Collection Completed with Errors**

**Exit** is available while the files are loading. When the collection finishes, select **Close**, or **Create Project** (shown once rules are ready) to continue into Cost Assignment. The organization is then listed on the **AWS Billing Entities** page, where each row offers **View**, **Sync**, **Edit** and **Delete** actions (see [Managing Billing Entities](#managing-billing-entities)).

![AWS onboarding - step 4 data collection](images/aws-onboarding-step-4-data-collection.png)

### AWS IAM Requirements

To complete AWS onboarding, you need an IAM role or user with the following:

**For Cross-Account Access:**

- Create an IAM role with a trust policy allowing CloudPi to assume the role
- Provide the Role ARN of a role CloudPi can assume
- Use an external ID for secure cross-account access

**For Standard Account:**

- Create an IAM user with programmatic access
- Generate an access key and secret key
- Store the credentials in the MSA

**Permissions** - Based on the enabled features:

- Cost Explorer and CUR / Data Exports access for Billing
- Read-only access for Recommendations (the CloudPi Read Role Terraform module)
- Write permissions for Automation (the CloudPi Write Role Terraform module)

See [AWS Permissions](AWSPermissions.md) for the exact actions.

### Next Steps

After the import completes, group the ingested cost into **Rules** and **Projects** from Cost Assignment - see [Cost Assignment](CostAssignment.md).

---

## Azure Cloud Onboarding

Connect your Azure subscriptions to CloudPi for unified cloud management across your Azure environment.

![Azure Billing Entities page](images/azure-billing-entities-page.png)

!!! note "Prerequisites"
    - **Azure Billing Access** – Permission to create app registrations and service principals
    - **Cost Management Exports** – Ability to create or manage exports and storage access
    - **Billing Account Type** – Identify your billing type (CSP, EA, MCA, or standard)

    For detailed setup, see [Provider Connections - Azure](ProviderConnections.md#connect-azure).

### Open the wizard

In CloudPi, go to **Admin Settings → Integration** and select **Connect Azure** on the **Azure** card (**Manage** once connected). The **Azure Billing Entities** page opens (*View and manage Azure organizations from the list below.*). While no tenant is connected the page shows the **Get Started with Azure** card and its three-step summary - **Account & access**, **Connect & test**, **Import** - with the action **Onboard Your Azure Tenant Account**; once tenants exist, the page lists them and the action is **Add Azure Billing Entity**. Either button opens the **Connect Azure** dialog (*Connect an Azure subscription and configure billing data collection, step by step.*), which walks through four steps:

| Step | What you do |
|------|-------------|
| **1. Organization** | Name the tenant and select the access type |
| **2. Connection** | Select features, point CloudPi at the billing export, and provide the credentials |
| **3. Months** | Pick the billing period and the files to import |
| **4. Import** | Collect and process the selected billing data |

### Step 1: Organization

**Organization name** - The name this Azure tenant is shown under in CloudPi. Must be 5-30 characters: letters, numbers and underscores, with at least one letter.

**Access type** - Select the type of Azure account for onboarding:

- **Single tenant account** - Manage Azure services with a service principal in the same tenant
- **Multi tenant account** - Shown but disabled; it can't be selected yet

Select **Continue** to move to the Connection step.

![Azure onboarding - step 1 Organization](images/azure-onboarding-step-1-organization.png)

### Step 2: Connection

**Features** - Choose one or more features to enable specific functionalities for your Azure account:

- **Billing** - Enable billing-related features & integrations. Always enabled for Azure onboarding.
- **Recommendations** - Enable optimization recommendations
- **Automation** - Enable automated cloud cost governance

**Billing configuration** - Where your Azure cost export is stored and how it is written:

- **Container name** - The name of the Azure Blob Storage container where your billing data is stored
- **Storage account name** - The name of the Azure Storage Account that contains your billing container
- **Directory** - The directory path inside the container where the billing files are located
- **Export type** - The type of export for your Azure billing data (for example **FOCUS 1.0**)
- **File format** - The file format for the exported billing data (for example **CSV**)

**Recommendation configuration** - Shown when **Recommendations** is selected. Download the **CloudPi Read Role (Terraform Module)** (`cloudpi-azure-readonly-spn.zip`) to create a CloudPi Read Role for generating cost optimization recommendations.

**Automation configuration** - Shown when **Automation** is selected. Download the **CloudPi Write Role (Terraform Module)** (`cloudpi-azure-write-spn.zip`) to create a CloudPi Write Role for automated resource management.

**Credentials** - Select or create a **Master Service Account (MSA)** to provide credentials for your Azure account. Select an existing one, or, if none exist yet, select **New service account** and fill in the **Create Master Service Account** dialog:

- **Tenant ID**, **Client ID** and **Client Secret** - The identifiers and secret of the app registration
- **Subscription ID** - Optional
- Select **Test Connection** to validate the credentials, then **Create MSA**

**Test the connection** - Select **Run test** to confirm CloudPi can read the billing export with the selected service account. On success the panel shows **Connected**; select **Save & continue** to trigger account discovery and move to the Months step.

![Azure onboarding - step 2 features and billing configuration](images/azure-onboarding-step-2-features.png)

![Azure onboarding - step 2 credentials](images/azure-onboarding-step-2-credentials.png)

### Step 3: Months

**1. Select Billing Period** - The last 3 months are selected by default; adjust the date range if needed (**Default: Last 3 months | Max: 12 months back**). Select **Scan for Files** to query the export for that period - on a first-time onboarding CloudPi starts the scan by itself. CloudPi then lists the months with data available.

**2. Select Files to Import** - Choose the billing files to import:

- The counters show how many files are **Imported** and how many are **Pending**
- Use **Select All** / **Deselect All** to change the selection in one click
- Each row shows the file name, its size and the billing period it belongs to, with a per-file status

Select **Import Now** to start importing the selected files.

### Step 4: Import

The last step reports the collection progress. Wait for **Data Collection Complete!** - if it ends with *Data Collection Completed with Errors*, check the files that failed - then select **Close**, or **Create Project** (shown once rules are ready) to continue into Cost Assignment. The tenant is then listed on the **Azure Billing Entities** page, where each row offers **View**, **Sync**, **Edit** and **Delete** actions (see [Managing Billing Entities](#managing-billing-entities)).

### Azure App Registration Requirements

To complete Azure onboarding, you need to register an application in Azure AD:

**App Registration** - Create a new app registration in Azure Active Directory

**For Single Tenant:**

- Register the app in the same Azure AD tenant
- Generate the client ID and client secret
- Note the tenant ID

**API Permissions** - Grant the following permissions based on the enabled features:

- Storage Blob Data Reader, Cost Management Reader and Billing Account Reader for Billing
- Reader and Monitoring Reader for Recommendations
- Service-specific Contributor roles for Automation

**Client Secret** - Generate a client secret for authentication.

See [Azure Permissions](AzurePermissions.md) for the full list.

### Next Steps

After the import completes, group the ingested cost into **Rules** and **Projects** from Cost Assignment - see [Cost Assignment](CostAssignment.md).

---

## GCP Cloud Onboarding

Connect your Google Cloud Platform projects to CloudPi for comprehensive GCP management.

![GCP Billing Entities page](images/gcp-billing-entities-page.png)

!!! note "Prerequisites"
    - **BigQuery Billing Export** – Billing export enabled to a BigQuery dataset
    - **IAM Permissions** – Ability to create service accounts, assign IAM roles, and grant BigQuery access
    - **GCP Service Account** – Service account with the required roles and a JSON key

    For detailed setup, see [Provider Connections - GCP](ProviderConnections.md#connect-gcp).

### Open the wizard

In CloudPi, go to **Admin Settings → Integration** and select **Connect GCP** on the **GCP** card (**Manage** once connected). The **GCP Billing Entities** page opens (*View and manage GCP billing entities from the list below.*) - while no project is connected the action is **Onboard Your GCP Account**, and once entities exist it is **Add GCP Billing Entity**. Either button opens the **Connect GCP** dialog (*Connect a GCP project and configure billing data collection, step by step.*), which walks through four steps:

| Step | What you do |
|------|-------------|
| **1. Organization** | Name the organization and select the account and access types |
| **2. Connection** | Select features, point CloudPi at the BigQuery billing export, and choose the credentials |
| **3. Months** | Pick the billing period and the files to import |
| **4. Import** | Collect and process the selected billing data |

### Step 1: Organization

**Organization name** - The name this GCP organization is shown under in CloudPi. Must be 5-30 characters: letters, numbers and underscores, with at least one letter.

**Account type** - Select the type of account for onboarding:

- **Organization account** - Manage multiple GCP accounts centrally under a single organization
- **Management account** - Manage GCP services independently within a standalone account

**Access type** - Select the access type that matches your use case:

- **Standard account** - Manage resources within a single GCP account

Select **Continue** to move to the Connection step.

![GCP onboarding - step 1 Organization](images/gcp-onboarding-step-1-organization.png)

### Step 2: Connection

**Features** - Choose one or more features to enable specific functionalities for your GCP account:

- **Billing** - Enable billing-related features & integrations. Always enabled for GCP onboarding.
- **Recommendations** - Enable optimization recommendations
- **Automation** - Enable automated cloud cost governance

**Billing configuration** - Where CloudPi reads your GCP billing data:

- **File type** - The billing data source type: **Big Query** to read the BigQuery billing export, or **Paraquet File** to read Parquet files from a bucket
- **Big Query**: **GCP project ID**, **Dataset ID** and **Table ID** - where the billing details live in BigQuery
- **Paraquet File**: **Bucket name**, **Bucket location** and **Folder path** - where the Parquet export lives, plus a **CUR version** select (**CUR 2.0**)

**Recommendation configuration** - Shown when **Recommendations** is selected. Download the **CloudPi Read Role (Terraform Module)** (`cloudpi-gcp-readonly.zip`) to create a CloudPi Read Role for generating cost optimization recommendations.

**Automation configuration** - Shown when **Automation** is selected. Download the **CloudPi Write Role (Terraform Module)** (`cloudpi-gcp-write.zip`) to create a CloudPi Write Role for automated resource management.

**Credentials** - Select or create a **Master Service Account (MSA)** with read access to your GCP billing data. The selector lists the MSAs available for GCP, marking the ones that carry the automation service type as **Automation Enabled**; **New service account** stores the service account key instead: copy the Project ID, Client Email, Private Key, Private Key ID and Client ID from the JSON key file into the fields.

**Test the connection** - Select **Run test** to validate the billing connection. On success the panel shows **Connected** with *All credentials and configurations are valid.* and the toast *Validation successful. All credentials and configurations are valid.* Select **Save & continue** to move to the Months step.

![GCP onboarding - step 2 features and billing configuration](images/gcp-onboarding-step-2-features.png)

![GCP onboarding - step 2 credentials and connection test](images/gcp-onboarding-step-2-credentials.png)

### Step 3: Months

**1. Select Billing Period** - The last 3 months are selected by default; adjust the date range if needed (**Default: Last 3 months | Max: 12 months back**). The export is scanned automatically the first time; select **Scan for Files** to scan again after changing the period. CloudPi then lists the months with data available (*Data available: 2026-09, 2026-10, 2026-11, 2026-12*).

**2. Select Files to Import** - Choose the billing files to import:

- The counters show how many files are **Imported** and how many are **Pending**
- Use **Select All** / **Deselect All** to change the selection in one click
- Each row shows the file name, its size and the billing period it belongs to, with a per-file status

Select **Import Now** to start importing the selected files.

![GCP onboarding - step 3 files to import](images/gcp-onboarding-step-3-files.png)

### Step 4: Import

The last step collects and processes the selected files. Wait for **Data Collection Complete!** - if it reports *Data Collection Completed with Errors*, check the files that failed - then select **Close**, or **Create Project** (shown once rules are ready) to continue into Cost Assignment. The project is then listed on the **GCP Billing Entities** page, where each row offers **View**, **Sync**, **Edit** and **Delete** actions (see [Managing Billing Entities](#managing-billing-entities)).

### GCP Service Account Requirements

To complete GCP onboarding, you need to create a service account:

**Service Account** - Create a service account in your GCP project

**IAM Roles** - Assign the following roles based on the enabled features:

- BigQuery Data Viewer and BigQuery Job User for Billing
- Compute Viewer and Monitoring Viewer for Recommendations
- Service-specific admin roles for Automation

See [GCP Permissions](GCPPermissions.md) for the full list.

**Key File** - Generate and download a JSON key file containing:

- Service account email
- Private key
- Project ID

**BigQuery Setup** - For billing data:

- Enable BigQuery Billing Export
- Create a dataset for the billing data
- Grant the service account access to the dataset

### Next Steps

After the import completes, group the ingested cost into **Rules** and **Projects** from Cost Assignment - see [Cost Assignment](CostAssignment.md).

## Databricks Cloud Onboarding

Connect your Databricks workspaces to CloudPi to collect their billing data and manage the associated cost.

![Databricks Billing Entities page](images/dbx-billing-entities-page.png)

!!! note "Prerequisites"
    - **Billing Data** – Databricks billing available where CloudPi reads it: system tables for the Direct SQL method, or billing export files in cloud storage for the File Export method
    - **Underlying Cloud** – The cloud your Databricks workspaces run on: **AWS** or **Azure**
    - **Access** – Read access to the export bucket or container, or access to the SQL warehouse that serves the system tables

Databricks onboarding uses the same wizard as the cloud providers: **Admin Settings → Integration → Manage** on the **Databricks** card opens the **Databricks Billing Entities** page (*View and manage Databricks organizations from the list below.*), whose action is **Onboard Your Databricks Account** while nothing is connected and **Add Databricks Entity** once entities exist. Either button opens the **Connect Databricks** dialog (*Connect a Databricks workspace and configure billing data collection, step by step.*):

| Step | What you do |
|------|-------------|
| **1. Organization** | Name the organization and select the underlying cloud |
| **2. Connection** | Select features, choose the collection method, and provide the credentials |
| **3. Months** | Validate the exports, pick the billing period and the files |
| **4. Import** | Collect and process the selected billing data |

### Step 1: Organization

**Organization name** - The name this Databricks organization is shown under in CloudPi. Must be 5-30 characters: letters, numbers and underscores, with at least one letter.

**Underlying cloud** - Select the cloud your Databricks workspaces run on:

- **AWS** - AWS Databricks workspaces
- **Azure** - Azure Databricks workspaces
- **GCP** - Listed but disabled in this version (*GCP (coming soon)*, *Not supported in v1*)

Select **Continue** to move to the Connection step.

### Step 2: Connection

**Features** - Choose one or more features to enable specific functionalities for your Databricks account:

- **Billing** - Enable billing-related features & integrations. Always enabled for Databricks onboarding.
- **Recommendations** - Enable optimization recommendations
- **Automation** - Enable automated cloud cost governance

**Collection method** - How CloudPi reads your Databricks billing data:

- **From Bucket (File Export)** - Read the billing export files from cloud storage.
- **From System Table (Direct SQL)** - Query the `system.billing` tables through a SQL Warehouse.

**Billing configuration** (File Export) - Where your Databricks billing export is stored:

- **S3 bucket name** (AWS) or **Storage account name** and **Container name** (Azure) - Where the export files live
- **Folder path** - The Hive-style path to your system tables exports (for example `org=<org>/cloud=aws/source=system_tables`)
- **File format** - The format of your billing export files (for example **Parquet (recommended)**)

**SQL warehouse** (Direct SQL) - **SQL Warehouse ID** - The SQL warehouse that serves the `system.billing` tables.

**Credentials** - Select or create a **Master Service Account (MSA)** for your Databricks account, then select **New service account** to store new credentials. The **Create Master Service Account** dialog's Basic Info step takes the MSA name, the Databricks connection - **Storage (File Export)** or **Direct SQL (Service Principal)** - and the service types it should serve; the connection type cannot be changed after creation, and its Credentials step takes what that type needs before **Test Connection** and **Create MSA**: **Storage (File Export)** reuses the underlying cloud's storage credentials (*Reuse an underlying cloud's storage credentials (system-tables export)*), while **Direct SQL (Service Principal)** takes the Databricks **workspace URL**, **Client ID** and **Client Secret** (*Direct SQL: enter the Databricks Service Principal (workspace URL, Client ID, and Client Secret). No underlying storage cloud is used - CloudPi queries the SQL warehouse directly.*). See [Service Accounts](ServiceAccounts.md#creating-a-master-service-account).

**Test the connection** - Select **Run test** to validate the connection. On success the panel shows **Connected**; select **Save & continue** to save the organization and move to the Months step.

![Databricks onboarding - step 2 features, collection method and configuration](images/dbx-onboarding-step-2-features.png)

![Databricks onboarding - step 2 with the Direct SQL collection method](images/dbx-onboarding-step-2-direct-sql.png)

### Step 3: Months

For the **From Bucket (File Export)** method the step is titled **File Selection** and validates your storage exports first (*Running pre-flight validation...*); for the **From System Table (Direct SQL)** method CloudPi reads the billing period before the files.

**1. Select Billing Period** - The last 3 months are selected by default; adjust the date range if needed (**Default: Last 3 months | Max: 12 months back**).

**2. Select Files to Import** - Choose the billing files to import:

- The counters show how many files are **Imported** and how many are **Pending**
- Use **Select All** / **Deselect All** to change the selection in one click
- Each row shows the file name, its size and the billing period it belongs to, with a per-file status

Select **Import Now (N)** to import the selected files.

![Databricks onboarding - step 3 file selection and pre-flight validation](images/dbx-onboarding-step-3-preflight.png)

### Step 4: Import

The last step reports the collection. The progress panel reads **Billing Files in sync from Storage** (*Please wait while we collect and process your Databricks billing data.*) for the File Export method, or **Collecting Billing Data from System Tables** (*Please wait while we query your Databricks system tables and process billing data.*) for Direct SQL. It finishes on **Data Collection Complete!** with the number of processed files (*All N files imported successfully!*), the per-file **Imported** status, and **Rules ready**. Select **Create Project** to continue into Cost Assignment, or **Close** to go back to the **Databricks Billing Entities** page. Both pages list the organization with the same **View**, **Sync**, **Edit** and **Delete** actions (see [Managing Billing Entities](#managing-billing-entities)).

![Databricks onboarding - step 4 data collection](images/dbx-onboarding-step-4-data-collection.png)

### Databricks Connection Requirements

**From Bucket (File Export)** - CloudPi reads the Databricks billing export files from your cloud storage; the storage account, container and folder path you enter on the Connection step must point at the export. Give the credentials in the MSA read access to that location.

**From System Table (Direct SQL)** - CloudPi queries the Databricks `system.billing` tables through the SQL warehouse you name on the Connection step. The service principal in the MSA needs access to that warehouse and to the system tables.

**Permissions** - Based on the enabled features on the Connection step:

- Billing data read access for Billing
- Read-only access to the workspace for Recommendations
- Write access for the actions you want Automation to perform

### Next Steps

After the import completes, group the ingested cost into **Rules** and **Projects** from Cost Assignment - see [Cost Assignment](CostAssignment.md).

## Anthropic Onboarding

Connect your Anthropic cost export to CloudPi: CloudPi reads the export from your own cloud storage and shows Anthropic spend next to your cloud spend.

![Anthropic Billing Entities page](images/anthropic-billing-entities-page.png)

!!! note "Prerequisites"
    - **Cost export** – The Anthropic cost export, written by your exporter in **FOCUS 1.5 with a manifest**, to storage you control (an S3 bucket, an Azure Blob container or a GCS bucket)
    - **Export folder** – The folder the export is written to (for example `ai-billing`); you enter it on the Connection step
    - **Storage access** – A Master Service Account with read access to the export location

### Open the wizard

In CloudPi, go to **Admin Settings → Integration** and select **Connect Anthropic** on the **Anthropic** card (**Manage** once connected). The **Anthropic Billing Entities** page opens (*View and manage the Anthropic cost exports CloudPi reads, one organization per export folder.*) with the action **Onboard Your Anthropic Organization** while nothing is connected, and **Add Anthropic Organization** once organizations exist. Either button opens the **Connect Anthropic** dialog (*Connect your Anthropic organization's cost export and configure billing data collection.*), which walks through four steps:

| Step | What you do |
|------|-------------|
| **1. Organization** | Name the organization and say where the export is stored |
| **2. Connection** | Point CloudPi at the export folder and choose the credentials |
| **3. Months** | Validate the export and pick the billing months |
| **4. Import** | Collect and process the selected months |

The entity list carries a **Stored in** column naming the storage (**S3 bucket**, **Azure Blob** or **GCS bucket**), and the page shows a **Costs before credits** chip because Anthropic reports totals before credits.

### Step 1: Organization

**Organization name** - How this billing entity appears across CloudPi. Must be 5-30 characters: letters, numbers and underscores, with at least one letter.

**Where is the export stored?** - Select the storage your exporter writes to:

- **S3 bucket** - Amazon S3 on AWS
- **Azure Blob** - Blob Storage on Azure
- **GCS bucket** - Cloud Storage on GCP

Select **Continue** to move to the Connection step.

### Step 2: Connection

**Features** - **Billing** is enabled for Anthropic; **Recommendations** and **Automation** are not available for it yet.

**Export location** - Where the exporter writes, with the fields for the storage you chose on step 1:

- **S3 bucket name** (AWS, the bucket name only, without `s3://`), **Storage account name** and **Container** (Azure), or **GCS bucket name** (GCP, without `gs://`)
- **Folder path** - The folder that holds the export, the one with `source=ai_focus` directly inside it. The step's own help text asks for the path down to the export's `org=<id>` folder, so include that part where the exporter writes one (for example `ai-billing/org=<id>`, with your organization's own id); where it does not, the bucket folder alone (`ai-billing`) is the right value
- **File format** - Always **FOCUS 1.5 (with manifest)**

Under the fields CloudPi shows the location it will read (*Reads from s3://...*).

**Credentials** - Select a Master Service Account with read access to the location above, or select **New service account**. Select **Run test**, then **Save & continue** to save the organization and move to the Months step.

![Anthropic onboarding - step 2 export location and credentials](images/anthropic-onboarding-step-2-connection.png)

### Step 3: Months

**Validation** - CloudPi checks the export before you pick months: **Storage access** (*Read with AWS credentials*), **Provider folder** (*provider=anthropic*), **Manifests** (*N month(s) with manifest.json*) **Export freshness** (*Last run <date>*) and **Requester mode** (*Full*, or *Hashed: per-key split limited*). It reports **Passed**, or *Passed with warnings* when the export has not run for more than two days.

**Billing months** - Pick the months to import from the grid: **Selected**, **Imported**, or **No data in export**. The last 3 months are selected by default; **Select all available** (or **Clear selection**) changes the selection in one click. Older history comes from the exporter's backfill.

Select **Import now** to import them, or **Schedule** to register the selected months for the next collection.

![Anthropic onboarding - step 3 validation and billing months](images/anthropic-onboarding-step-3-months.png)

### Step 4: Import

The last step reports the collection: **Data Collection Complete!** with the processed files, their period and size and an **Imported** status, then **Rules ready** with **Close** and **Create Project**. The organization is then listed on the **Anthropic Billing Entities** page, where the row offers **View**, **Sync**, **Edit** and **Delete** actions (see [Managing Billing Entities](#managing-billing-entities)).

![Anthropic onboarding - step 4 data collection](images/anthropic-onboarding-step-4-import.png)

### Next Steps

After the import completes, group the ingested cost into **Rules** and **Projects** from Cost Assignment - see [Cost Assignment](CostAssignment.md).

## OpenAI Onboarding

Connect your OpenAI cost export to CloudPi: CloudPi reads the export from your own cloud storage and shows OpenAI spend next to your cloud spend.

!!! note "Prerequisites"
    - **Cost export** – The OpenAI cost export, written by your exporter in **FOCUS 1.5 with a manifest**, to storage you control (an S3 bucket, an Azure Blob container or a GCS bucket)
    - **Export folder** – The folder the export is written to (for example `ai-billing`); you enter it on the Connection step
    - **Storage access** – A Master Service Account with read access to the export location

!!! note "Page names"
    OpenAI onboarding uses its own billing-entities page and dialog: **OpenAI Billing Entities** (*View and manage the OpenAI cost exports CloudPi reads, one organization per export folder.*), the actions **Onboard Your OpenAI Organization** and **Add OpenAI Organization**, and the **Connect OpenAI** dialog (*Connect your OpenAI organization's cost export and configure billing data collection.*). The steps and fields are the same as [Anthropic onboarding](#anthropic-onboarding).

### Open the wizard

In CloudPi, go to **Admin Settings → Integration** and select **Connect OpenAI** on the **OpenAI** card (**Manage** once connected), then select **Onboard Your OpenAI Organization** (or **Add OpenAI Organization** once organizations exist) to open the **Connect OpenAI** dialog, which walks through four steps:

| Step | What you do |
|------|-------------|
| **1. Organization** | Name the organization and say where the export is stored |
| **2. Connection** | Point CloudPi at the export folder and choose the credentials |
| **3. Months** | Validate the export and pick the billing months |
| **4. Import** | Collect and process the selected months |

The entity list carries a **Stored in** column naming the storage (**S3 bucket**, **Azure Blob** or **GCS bucket**), and the page shows a **Costs before credits** chip because OpenAI reports totals before credits.

### Step 1: Organization

**Organization name** - How this billing entity appears across CloudPi. Must be 5-30 characters: letters, numbers and underscores, with at least one letter.

**Where is the export stored?** - Select the storage your exporter writes to:

- **S3 bucket** - Amazon S3 on AWS
- **Azure Blob** - Blob Storage on Azure
- **GCS bucket** - Cloud Storage on GCP

Select **Continue** to move to the Connection step.

### Step 2: Connection

**Features** - **Billing** is enabled for OpenAI; **Recommendations** and **Automation** are not available for it yet.

**Export location** - Where the exporter writes, with the fields for the storage you chose on step 1:

- **S3 bucket name** (AWS, the bucket name only, without `s3://`), **Storage account name** and **Container** (Azure), or **GCS bucket name** (GCP, without `gs://`)
- **Folder path** - The folder that holds the export, the one with `source=ai_focus` directly inside it. The step's own help text asks for the path down to the export's `org=<id>` folder, so include that part where the exporter writes one (for example `ai-billing/org=<id>`, with your organization's own id); where it does not, the bucket folder alone (`ai-billing`) is the right value
- **File format** - Always **FOCUS 1.5 (with manifest)**

Under the fields CloudPi shows the location it will read (*Reads from s3://...*).

**Credentials** - Select a Master Service Account with read access to the location above, or select **New service account**. Select **Run test**, then **Save & continue** to save the organization and move to the Months step.

![OpenAI onboarding - step 2 export location and credentials](images/openai-onboarding-step-2-connection.png)

### Step 3: Months

**Validation** - CloudPi checks the export before you pick months: **Storage access** (*Read with AWS credentials*), **Provider folder** (*provider=openai*), **Manifests** (*N month(s) with manifest.json*) **Export freshness** (*Last run <date>*) and **Requester mode** (*Full*, or *Hashed: per-key split limited*). It reports **Passed**, or *Passed with warnings* when the export has not run for more than two days.

**Billing months** - Pick the months to import from the grid: **Selected**, **Imported**, or **No data in export**. The last 3 months are selected by default; **Select all available** (or **Clear selection**) changes the selection in one click. Older history comes from the exporter's backfill.

Select **Import now** to import them, or **Schedule** to register the selected months for the next collection.

### Step 4: Import

The last step reports the collection: **Data Collection Complete!** with the processed files, their period and size and an **Imported** status, then **Close** and **Create Project**. The organization is then listed on the **OpenAI Billing Entities** page, where the row offers **View**, **Sync**, **Edit** and **Delete** actions (see [Managing Billing Entities](#managing-billing-entities)).

![OpenAI onboarding - step 4 data collection](images/openai-onboarding-step-4-import.png)

### Next Steps

After the import completes, group the ingested cost into **Rules** and **Projects** from Cost Assignment - see [Cost Assignment](CostAssignment.md).

## Managing Billing Entities

Every provider's billing-entities page (`<Provider> Billing Entities`) works the same way once an organization is onboarded.

**Tabs and search** - The page opens on **All**, with **Active** and **Need attention** beside it and a search box (*Search N entities*, where N is the number of entities). **Need attention** groups the entities whose onboarding was started but never finished, and the AI cost exports that have stopped being refreshed.

**Row actions** - Each row offers four actions:

- **View** expands the row into its details. For AWS, Azure and GCP these are **Organization Details** (such as status, where the billing data is read from and the enabled features) and an **Accounts** tab listing what CloudPi discovered. Databricks has a **Workspaces** tab instead, and Anthropic and OpenAI show their export details.
- **Sync** imports additional billing files for that entity - it reopens the wizard on the file-selection step. Needs permission to update integrations.
- **Edit** reopens the wizard on the Connection step. Nothing is saved unless you save, and the primary button then reads **Update & continue**. Needs permission to update integrations.
- **Delete** asks for confirmation before removing the entity. Needs permission to delete integrations.

**Status** - An entity shows one of **Initiated**, **Doing**, **Active**, **Hold**, **Review** or **Cancelled**; anything else is shown as **Unknown**.

**Locked entities** - While cost assignment is running for a billing entity you cannot sync, edit, or delete it (*Cost assignment is in progress for this billing entity. You cannot edit or delete it until the process is completed.*).

---

