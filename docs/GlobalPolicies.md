# Policy Settings

**Policy Settings** is where the policies CloudPi ships are listed for the whole workspace, and where you decide which of them every project must run. It is reached from **Admin Settings → Policy Settings**.

![Policy Settings](images/policysettings.png)

Each row is a policy definition: what it checks, the cloud it applies to, and whether it is **Mandatory** or **Optional** across the workspace.

---

## Access

**Admin Settings → Policy Settings**

Changing anything here needs write permission on this page — the page decides what every project in the workspace runs, so it sits with the other workspace-wide settings. See [RBAC](rbac.md) for the role model.

---

## Filters

| Filter | What it does |
|--------|--------------|
| **Filter By Cloud Providers** | Shows only the policies for the providers you pick |
| **Filter By Policy Groups** | Narrows the list to a policy group |
| **Filter By Resources** | Narrows the list to the resource types a policy targets |

---

## Columns

| Column | What it shows |
|--------|---------------|
| **Name** | The policy's identifier, for example `idle-instances-ec2`, `unattached-volumes-ebs`, `overprovisioned-dynamodb-table` |
| **Description** | What the policy inspects and what it looks for |
| **Cloud Provider** | The provider the policy applies to |
| **Status** | **Mandatory** or **Optional** (see below), with the toggle that changes it |
| **Actions** | The view icon, which opens the policy's details inline — see [Viewing a policy](#viewing-a-policy) |

The policies you see are the catalogue CloudPi ships, and they are the same definitions a project's **Policy and Workflow** page lists. Where a workspace syncs its policies from a repository, that repository is the source for this catalogue — see [Policy YAML Sync](PolicyYAMLSync.md).

---

## Mandatory and Optional

The **Status** column is the whole point of this page: it decides how a policy behaves in every project of the workspace.

| Status | What it means |
|--------|---------------|
| **Mandatory** | The policy is enforced across the workspace. It arrives in every project's Policy and Workflow page already active, and project-level users cannot turn it off |
| **Optional** | The policy is available to every project but not enforced. It arrives **Active**, and a Project Admin can switch it off for their own projects |

### What lands in a project

**Mandatory**

- The policy appears on every project's **Policy and Workflow** page
- It is **Active** there and cannot be disabled at project level
- A workflow can still be configured at project level, to decide what happens when it fires

**Optional**

- The policy also appears on every project's **Policy and Workflow** page
- It arrives **Active**, like a Mandatory policy
- A Project Admin can switch it **off** for their own projects, independently of other projects

### Changing the status

1. Find the policy in the list
2. Use the toggle in the **Status** column (tooltip **Toggle to mark policy as Mandatory or Optional**); it appears only if you have write permission
3. The chip changes between **Mandatory** and **Optional**

Changing a policy to **Mandatory** only changes the flag: a project that had it switched off stays off, and its switch is then locked, so nobody at project level can turn it back on. **Activate the policy in those projects first**, then set it to Mandatory. Changing it back to **Optional** leaves the decision to each project again.

**Which way to go:** leave security, compliance and required-tagging policies **Mandatory**, because exceptions there undermine the reason for having them. Leave optimization policies such as idle-instance or unattached-volume detection **Optional**, so a team can adopt them when the workload fits. Review the list when governance changes, and tell project teams when a policy's status changes, since that is what turns it on or off for them.

---

## Viewing a Policy

The **Actions** column carries a single view icon.

1. Click the icon, or the row itself, to expand the policy inline, under its row
2. The panel opens on **Policy Details** and offers a second tab, **Policy JSON**
3. Click the icon again (**Close View**) to collapse it

| Tab | What it shows |
|-----|---------------|
| **Policy Details** | The policy's configuration in readable form — its description, the provider and service it targets, and the conditions it evaluates |
| **Policy JSON** | The same policy as stored, in raw JSON, which is the form that travels to and from a repository during [Policy YAML Sync](PolicyYAMLSync.md) |

The panel is read-only: it shows exactly what the policy will evaluate, including the filter conditions and the trigger, which is useful when a finding appears that you did not expect.

---

## Related

- [Policy and Workflow](AutomationPolicies.md) — the project-level view of the same policies, and the workflows attached to them
- [Policy YAML Sync](PolicyYAMLSync.md) — syncing the catalogue from a repository
- [Recommendations](CloudPiOptimisations.md) — the findings these policies produce
- [RBAC](rbac.md) — who can change workspace-wide settings
