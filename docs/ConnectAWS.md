# Connect AWS

## Overview

Connect AWS to CloudPi to ingest AWS Data Exports (CUR) billing data and enable detailed cost reporting, allocation, and optimization.

The steps below are the provider-side setup in AWS. For the CloudPi side - the wizard fields and screenshots - see [Cloud Onboarding - AWS](CloudOnboarding.md#aws-cloud-onboarding). For the combined reference, see [Provider Connections](ProviderConnections.md#connect-aws).

## Prerequisites

- AWS billing access, plus permission to create IAM roles, create Data Exports, and manage S3 buckets.
- An AWS Data Exports (CUR) export delivering Parquet files to an S3 bucket, with resource IDs included and hourly granularity.
- Cost allocation tags activated in AWS.

## Configuration Workflow

1. Create the AWS Data Exports export.
2. Activate cost allocation tags.
3. Create the CloudPi IAM roles.
4. Grant CloudPi access to the export bucket.
5. Add the AWS details in CloudPi.
6. Validate the connection and the imported data.

## Step 1 - Create the AWS Data Exports Export

1. Open **Billing and Cost Management** in the AWS console and choose **Data Exports** in the navigation pane.
2. Choose **Create export**, and under **Export type** select **Standard data export**.
3. Select the export type that matches the **CUR version** you will choose in CloudPi - **CUR 2.0** or **FOCUS 1.2 with AWS columns** (both support the table settings below). **FOCUS 1.0 with AWS columns** has no table configurations, so it cannot include resource IDs or be set to hourly.
4. Under **Data table configurations**, select **Include resource IDs** and set **Time granularity** to **Hourly**.
5. For **Compression type and file format**, select **Parquet**.
6. Under **Data export storage settings**, deliver the export to the S3 bucket of **This account** (an existing bucket, or create one). Note the bucket name and its Region.
7. For **S3 path prefix**, enter the directory that will hold the export - for example `cloudpi-cur`.
8. Choose **Create**, then let the first delivery complete.

## Step 2 - Activate Cost Allocation Tags

1. In AWS, navigate to **Cost Allocation Tags**.
2. Activate the tags required for reporting and cost assignment.

Tags that are not activated are not delivered in the export, so activate them before the first import if you intend to group cost by them.

## Step 3 - Create the CloudPi IAM Roles

Download the role modules from the onboarding wizard. They are offered only when **Recommendations** or **Automation** is selected; for billing only, create the role or user yourself.

1. In CloudPi, start the AWS onboarding and complete the **Organization** step
2. In the **Connection** step, download the module you need:
   - **CloudPi Read Role (Terraform Module)** (`cloudpi-aws-readonly.zip`) - read-only access, for generating cost optimization recommendations.
   - **CloudPi Write Role (Terraform Module)** (`cloudpi-aws-write.zip`) - write access, used by Automation.
3. Apply the module in the AWS account that owns the billing data; for cross-account access, apply it in the central account.
4. Record the **Role ARN** of the role CloudPi should assume, and the **External ID** if your trust policy uses one - CloudPi asks for the same value.

For the exact permissions these roles grant - read-only and write/remediation - see
[AWS Permissions](AWSPermissions.md).

## Step 4 - Grant CloudPi Access to the Export Bucket

1. Update the S3 bucket policy to allow the CloudPi role to read the export files.
2. Grant access to the whole export folder - both `data/` and `metadata/` - not just the Parquet files.
3. Confirm the bucket and the role are in the Regions you will enter as **S3 bucket location**.

## Step 5 - Connect in CloudPi

1. In CloudPi, go to **Admin Settings → Integration** and select **Connect AWS** on the **AWS** card (**Manage** once connected).
2. In the **Connection** step, enter the billing configuration:
   - **S3 bucket name** and **S3 bucket location** - the bucket the export is delivered to, and its Region.
   - **Folder path** - the folder holding `data/` and `metadata/`, that is `<S3 path prefix>/<export name>`. Leave it empty when they sit at the bucket root.
   - **CUR version** - the export type you selected in Step 1.
3. Under **Credentials**, select an existing **Master Service Account (MSA)** with read access, or select **New service account**, and choose the **AWS Authentication** method:
   - **Access keys (IAM)** - **Access Key ID**, **Secret Access Key**, and **Region**; add the **Target Account ID**, **Role ARN**, and **External ID** to have CloudPi assume a role for cross-account access.
   - **Instance profile (keyless)** - the EC2 instance profile on the collector VM supplies the base credentials, so the fields above are optional.
4. Select **Run test** to confirm CloudPi can read the export in the bucket, then continue through the **Months** and **Import** steps.

See [AWS Permissions](AWSPermissions.md) for the authentication methods.

## Step 6 - Validate

- The organization appears on the **AWS Billing Entities** page - check its **Status** column.
- Use **Sync** on a row to check for newly delivered billing files, and the **Need attention** tab to filter the entities that need a look.
- Validate the ingested cost in **Analysis → Billing Analysis** and **Cost Assignment**.

## Multi-Account Guidance

Connect the AWS management account first to capture organization-wide costs. Add member accounts only if needed for specific scopes.

## Troubleshooting

If data does not appear:
- Verify Data Exports delivery to S3 - the export folder contains both `data/` and `metadata/`.
- Confirm tag activation.
- Recheck the IAM role trust policy and the S3 bucket policy.
- Confirm the **CUR version** in CloudPi matches the export type created in AWS.

For assistance, contact **support@cloudpi.ai**.
