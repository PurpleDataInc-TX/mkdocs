# GCP Permissions

CloudPi connects to Google Cloud through a **service account** (JSON key) granted
org-level roles. This page lists the roles CloudPi needs, grouped by the onboarding
feature they power.

Grant only the roles for the features you enable during onboarding:

| Feature | Roles | Access type |
|---------|-------|-------------|
| **Billing** | Billing / Cost (BigQuery) | Read-only |
| **Recommendations** | Inventory + Metrics | Read-only |
| **Automation** | `write_roles` (remediation) | Write |

- **Read-Only role** = Billing + Recommendations (collection only).
- **Write / Remediation role** = the read-only roles plus **Automation**, the roles
  CloudPi uses to stop, delete, resize, and label Compute Engine, networking, and
  Cloud SQL resources.

**Billing** is always on and can't be cleared. Turning on **Automation** also
turns on **Recommendations**.

Roles live in `variables.tf` (`read_roles`, `write_roles`).

!!! note "Prerequisites"
    - Terraform >= 1.0 and org-level IAM permission to grant roles.
    - If you are not using Cloud Shell / ADC, an admin service account JSON.

!!! tip "Where to get the Terraform modules"
    In the GCP onboarding **Configuration** step, the **Recommendation configuration**
    section offers **CloudPi Read Role (Terraform Module)** (`cloudpi-gcp-readonly.zip`) and the
    **Automation configuration** section offers **CloudPi Write Role (Terraform Module)**
    (`cloudpi-gcp-write.zip`). Click **Download** on the one you need. Each section appears only
    when its feature is selected.

!!! tip "Setup"
    ```bash
    cp terraform.tfvars.example terraform.tfvars
    # set organization_id and service_account_project_id
    terraform init
    terraform apply
    terraform output -raw service_account_private_key > cloudpi-gcp.json
    ```
    In the onboarding **Credentials** step, create a Master Service Account and copy
    these values from the JSON key: **Project ID** (`project_id`), **Client Email**
    (`client_email`), **Private Key** (`private_key`), **Private Key ID**
    (`private_key_id`), and **Client ID** (`client_id`). **Impersonation target** is
    optional.

Roles are granted at the **organization** by default. To grant at a single
**project** instead, change `google_organization_iam_member` to
`google_project_iam_member` in `main.tf`.

---

## Read-Only role (Billing + Recommendations)

All roles below are read-only. Grant the groups for the features you enable.

### Billing / Cost — *Billing feature*

Required for cost data.

| Role | Used for |
|------|----------|
| `roles/bigquery.dataViewer` | Read the billing export table data (`bigquery.tables.getData`) |
| `roles/bigquery.jobUser` | **Run** the BigQuery query (`bigquery.jobs.create`) |

!!! info "Both BigQuery roles are required"
    `dataViewer` lets CloudPi read the billing export table; `jobUser` lets it run
    the query against that table. Read access alone can't run a query.

!!! note "Parquet files in a bucket"
    Under **Billing configuration → File type** you can choose **Big Query** or
    **Paraquet File**. **Paraquet File** reads CUR 2.0 Parquet files from a GCS bucket
    (**Bucket name**, **Bucket location**, **Folder path**). The roles above cover the
    BigQuery source only; the Terraform modules don't grant bucket read access.

### Inventory — *Recommendations feature*

Required to list resources for rightsizing.

| Role | Covers these services |
|------|-----------------------|
| `roles/compute.viewer` | Compute Engine, Disk, Snapshot, Image, Machine Image, External IP, VPC, Firewall, NAT Gateway, Load Balancer |

### Metrics — *Recommendations feature*

Required for utilization-based recommendations.

| Role | Used for |
|------|----------|
| `roles/monitoring.viewer` (`monitoring.timeSeries.list`) | CPU / network / disk and service metrics from Cloud Monitoring |

Metrics are collected for: Compute Engine instances.

### Org discovery *(optional)*

| Role | Used for |
|------|----------|
| `roles/resourcemanager.organizationViewer` | Org node read for onboarding |

For full org → folder → project traversal you also need folder/project list
(`roles/browser` at the org). Skip for single-project onboarding.

---

## Write / Remediation role (Automation)

The Write role is the Read-Only role above **plus** the roles below, which power the
**Automation** feature. CloudPi uses these **only after a recommendation is
approved** through your workflow rules.

| Role | CloudPi uses it to |
|------|--------------------|
| `roles/compute.instanceAdmin.v1` | Stop, delete, resize, and label Compute Engine instances; delete disks and snapshots; create disk snapshots and machine images; delete/label images; label disks and snapshots; apply quarantine network tags |
| `roles/compute.networkAdmin` | Delete firewall rules; release and label external IP addresses |
| `roles/cloudsql.admin` | Stop, delete, and label Cloud SQL instances |
| `roles/storage.admin` | Update Cloud Storage bucket lifecycle rules and labels |
| `roles/cloudfunctions.admin` | Delete and label Cloud Functions |

To run collection only, remove `write_roles` from the concatenation in `main.tf`
or set `write_roles = []` in `terraform.tfvars`.

---

## Tiers by feature

Grant grows with the features you enable. Each tier includes the ones above it.

| Features enabled | Grant | Access |
|------------------|-------|--------|
| **Billing** | `bigquery.dataViewer` + `bigquery.jobUser` | Read-only |
| **Billing + Recommendations** | + `compute.viewer` + `monitoring.viewer` | Read-only |
| **Billing + Recommendations + Automation** | + `write_roles` | Write |

**Org discovery** (`resourcemanager.organizationViewer`) is separate — add it for
multi-project, org-wide onboarding.

---

## Grant permission for only one service

Edit `read_roles` in `variables.tf` and keep only the role(s) for that service.

| Service | Role(s) to keep |
|---------|-----------------|
| **Compute Engine** (+ disk/snapshot/image/network) | `roles/compute.viewer` (+ `roles/monitoring.viewer` for metrics) |
| **Billing only** | `roles/bigquery.dataViewer` + `roles/bigquery.jobUser` |

Example — Compute only:

```hcl
read_roles = [
  "roles/compute.viewer",
  "roles/monitoring.viewer"
]
```

---

## Services CloudPi acts on

**Compute:** Compute Engine (start/stop/resize/label/quarantine, machine images)
**Storage (block):** Persistent Disk, Snapshot, Image (delete/snapshot/label)
**Network:** Firewall rules, External IP (delete/release/label)
**Database:** Cloud SQL (stop/delete/label)
**Storage (object):** Cloud Storage buckets (lifecycle/label)
**Serverless:** Cloud Functions (delete/label)

---

## Output & notes

`service_account_email` and `service_account_private_key` (JSON key) — copy its
fields into the onboarding **Credentials** step.

- Read roles are edited in `variables.tf` under `read_roles`; remediation roles
  under `write_roles`.
- The default `read_roles` grants only the roles CloudPi actually uses — one per
  capability (cost, inventory, metrics, onboarding).

Next: [Connect GCP](ConnectGCP.md) · [Cloud Onboarding](CloudOnboarding.md)
