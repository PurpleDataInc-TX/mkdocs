# Policy YAML Sync

CloudPi can keep a project's policies in a YAML file in your own cloud storage, and keep the two in step. **Sync** pulls the file into CloudPi; **Download** takes a copy out. Both buttons sit on **Automation → Policy and Workflow**.

Managing policies this way suits teams that review policy changes in a pull request, or that keep a policy catalogue per project in version control.

---

## Before You Begin

- A bucket or container for the files, with credentials CloudPi can use — see [Configure Policy Management](#configure-policy-management)
- **Workspace Admin** to configure the integration; a project role that can change policies to run a sync
- A project selected on **Policy and Workflow** — both buttons work on the project you are in
- **Policy Management** connected for the workspace. Until it is, **Sync** and **Download** stay disabled

One YAML file covers one project: the policies, their rules and their actions all travel together in that file.

---

## Configure Policy Management

**1. Open the integration**

- Go to **Admin Settings → Integration**
- On the **Policy Management** card, click **Connect Policy Management** (or **Manage** if it is already connected)
- The page opens with **Policy Management Configuration**

**2. Choose where the files live**

Pick the provider that holds them, then fill in its fields:

| Provider | Fields |
|----------|--------|
| **Amazon Web Services (AWS)** | AWS ACCESS KEY, AWS SECRET KEY, ROLE ARN (OPTIONAL, for cross-account access), AWS REGION, S3 BUCKET NAME, FOLDER PATH (OPTIONAL) |
| **Microsoft Azure** | AZURE TENANT ID, AZURE CLIENT ID, AZURE CLIENT SECRET, STORAGE ACCOUNT NAME, AZURE CONTAINER NAME, FOLDER PATH (OPTIONAL) |
| **Google Cloud Platform (GCP)** | The service-account JSON — on the **Upload JSON File** or **Paste JSON Content** tab — plus GCP BUCKET NAME and FOLDER PATH (OPTIONAL) |

**3. Test and save**

- Click **Test Connection**. CloudPi checks its access to the bucket or container before anything is stored
- Click **Save** to store the configuration, or **Update** if you are changing one that exists. **Save** stays disabled until **Test Connection** succeeds

A connected card shows the configuration in place, with **Edit** (tooltip **Edit Configuration**) to reopen it, **Reconfigure** to set it up again, and **Unconfigure** to remove it. **Unconfigure** asks for confirmation in the **Unconfigure Policy Management** dialog.

![Policy Management Configuration](images/policy-yaml-config.png)

---

## Sync — Pull Policies Into CloudPi

Sync reads the project's YAML file and applies it to CloudPi.

1. Open **Automation → Policy and Workflow**
2. Select the project the YAML file belongs to
3. Click **Sync** — the button reads **Syncing** while the run is in progress

![Sync on the Policy and Workflow page](images/policy-yaml-sync.png)

**What happens**

- CloudPi reads the project's YAML file from your storage and compares it with what it has
- Workflows and rules present in the file but not in CloudPi are added; ones that differ are updated
- The result comes back as a message. When something changed it is spelled out — for example *2 new workflow(s) added, 1 workflow(s) updated* — and the list on the page reloads to match
- If the file cannot be applied, CloudPi reports the reason instead of failing silently; the message is shown as a warning and nothing is changed

**When the file does not exist yet**, CloudPi says *YAML file not found in cloud. Creating from database...* and writes the project's current policies **out** to your storage instead. That is how the first file for a project gets created.

!!! warning "CloudPi also writes to the file"
    Creating the file is not the only write. When workflow rules are changed **in CloudPi**, those changes are written back to the file as well. If your team manages the file by pull request, use the file as the source of record: CloudPi writes its version over the file (or adds a new version, depending on the storage), so reconcile before you merge rather than assuming the file is yours alone.

!!! note "CloudPi does not delete from a YAML file"
    A workflow missing from the file is reported rather than removed. Deleting a policy is a change to make deliberately, in CloudPi, not by omission from a file.

---

## Download — Take a Copy Out

1. Open **Automation → Policy and Workflow** and select the project
2. Click **Download**
3. The browser saves the YAML file, named after the project, for review, backup or a pull request

**Download** is disabled until a project is selected and Policy Management is configured for the workspace.

---

## Sync Status

Above the list, next to the buttons, CloudPi shows how the last sync went:

| Status | What it means |
|--------|---------------|
| **Success** | The last sync completed; the time it ran is shown as **Last synced** |
| **Partial Success** | The sync completed but reported problems — review them before relying on the result |
| **Failed** | The sync did not complete; the reason is in the details |
| **No sync info** | No sync has been recorded for this project yet |

The chip is clickable only when the last run has errors (**Failed**, **Partial Success** or validation errors). Clicking it opens **Policy Sync Status Details**, and a **View Errors** button appears next to it. The refresh icon (tooltip **Refresh status**) re-reads the status, and clicking the **No sync info** chip refreshes it too.

---

## Troubleshooting

**Sync is disabled**
: The project selector has no project selected, or Policy Management is not configured for the workspace. Select a project, or connect the integration under **Admin Settings → Integration**.

**"YAML file not found" when you press Sync**
: There is no file for this project in your storage yet. There is no prompt: an info toast says *YAML file not found in cloud. Creating from database...* and CloudPi retries automatically after writing the file from the project's current policies, which then appears in your bucket or container for future edits.

**The sync completes but the policy list looks unchanged**
: Compare the file with the policies on the page: a workflow that differs in content is updated, but one that only exists in CloudPi is reported rather than removed. Check the message from the run for what changed.

**Test Connection fails**
: The credentials cannot reach the location. Check the bucket or container name and region, that the key or service account still exists, and that it has read and write access to that path. CloudPi reports the reason the provider returned.

**A policy from the file never appears**
: The file was read but the policy could not be applied. Open the schema on the policy itself (**Admin Settings → Policy Settings → view icon → Policy JSON**) and compare it with what the file declares — the JSON tab and the YAML use the same field names.

**Finding out who synced**
: Every sync is recorded in **Admin Settings → Activity Logs**, with the user, the time and the outcome.

---

## Security Notes

- Credentials for the storage location are stored and never shown back in full — reopen the configuration to replace them
- Use an access key or service account scoped to that one bucket, container or prefix
- Users can only sync projects they have access to; a Workspace Admin can act across the workspace

---

## Related

- [Policy Settings](GlobalPolicies.md) — the workspace-wide policy catalogue and its JSON view
- [Policy and Workflow](AutomationPolicies.md) — the policies and workflows a sync writes to
- [Integrations](Integrations.md) — where Policy Management sits among the other integrations
- [Activity Logs](AuditLogging.md) — the record of every sync
