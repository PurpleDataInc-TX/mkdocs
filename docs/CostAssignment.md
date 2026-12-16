# Cost Assignment

Cloud billing data arrives as a single undivided total. Without Cost Assignment, you cannot tell which team, product, or client is responsible for which part of that spend — making chargeback, budgeting, and accountability impossible.

CloudPi Cost Assignment solves this with a hierarchy of ownership:

- **Rules** match cloud cost rows against criteria you define — then claim that cost for a project, split it across several projects, or hide it from every view
- **Projects** own costs — each rule is linked to exactly one project, and a project rolls its rule costs into a single total
- **Groups** organize projects for visibility — a group's cost is the sum of all projects inside it
- **Dimensions** name the levels you slice cost by — a business unit, an environment — with the elements inside each level, and they can be attached to one another into a hierarchy ([Dimensions and Elements](Dimensions.md))

This hierarchy gives you a clean path from raw cloud spend all the way up to a client organization total.

```text
Cloud Billing Data (AWS / Azure / GCP)
         │
         ▼
    [ Rules ]  ←── match by account, tag, or attribute
         │
         ▼
   [ Projects ]  ←── own the matched costs; linked to a Client Org
         │
         ▼
  [ Project Groups ]  ←── organize projects; sum child costs for display
         │
         ▼
  [ Client Organization ]  ←── top-level billing entity
```


## Understanding Key Concepts

### Rules

A rule is a saved filter definition that tells CloudPi which cloud cost rows belong to which project. You build it from **matching conditions** — a field, an operator and one or more values — and the Rules page walks you through it in three steps: **Billing Context**, **Workspace Cost Overview** and **Build cost rules**.

Rules are workspace-wide. The page says so plainly: *"Rules apply to the whole workspace, so only workspace admins create or change them. You can view the rules below."* Everyone else sees the same page with the create and edit controls removed.

#### Rule kinds

The **Rule kind** toggle at the top of Build cost rules decides what the rule does with the cost it matches:

| Kind | What it does | Approval |
|------|--------------|----------|
| **Cost assignment** (default) | Claims the matched cost for the project the rule is linked to | Applies as soon as you create it |
| **Shared Allocation** | *"Splits the cost the conditions match across the target projects."* You choose the target projects and how the split is calculated | **Waits for approval** before it is applied |

A Shared Allocation rule exists in versions: changing one adds a new version (`Save as new version`), which again waits for approval, and the table shows `Shared Allocation · v<n>` beside the rule name.

#### Matching conditions

A condition is one **field** (the source), one **operator**, and one or more **values**. Add more with **Add condition**, and combine them with **AND** or **OR**.

| Operator | Matches |
|----------|---------|
| `equals` | This exact value |
| `is any of` | Any value in your list |
| `not equal` | Everything except this value |
| `is none of` | Everything except every value in your list |
| `contains` | The text appears anywhere in the value |
| `does not contain` | Excludes any value that contains this text |
| `starts with` | The value begins with this text |
| `ends with` | The value ends with this text |
| `matches regex` | A regular expression. Workspace admins only |

Fields you can match on in a **Cost assignment** rule (labels follow the provider, for example *Subscription* on Azure):

| Field | Example value |
|-------|---------------|
| Sub-account ID | `111111111111` |
| Region | `US-East-1` |
| Service name | `AmazonEC2` |
| Service category | `Compute` |
| Charge category | `Usage` |
| Resource type | `EC2 Instance` |
| Commitment discount | `Reserved`, `Savings Plan` |
| Resource group (not for AWS) | `my-rg` |
| Tags | `env`, `owner` |

**Shared Allocation** rules offer a wider list of fields. The cloud provider and organization are chosen in **Billing Context**, not as conditions.

Values are sampled from your own billing data — pick from the list or type a value and press Enter. To match a pattern, use `contains`, `starts with`, `ends with` or `matches regex` — *"Only WS Admin can create rules that use the regex operator."*

Rules match the raw values. Transforms and value maps are available only in **Dimensions**, not in rules — see [Dimensions and Elements](Dimensions.md).

#### Rule options

| Field | Description | Default |
|-------|-------------|---------|
| Rule Name | Label for this rule; optional — auto-generated when left blank, and unique in the workspace | Auto-generated |
| Description | Optional description shown under the rule's name in the table | Empty |
| Priority | 1–100, *"Higher priority rules are evaluated first (1-100)."* | 1 |
| Exclusivity | `Exclusive` — *"cost assigned to one rule only"*; `Shared` — *"cost can be split"* | Exclusive |

#### Exclude rules

The **Exclude rule** switch hides cost instead of assigning it: *"Hide matched cost from all views — the rows are not assigned to any project."* Exclusivity does not apply to them — the matched cost is hidden, never assigned — and the Rules table marks them with an `EXCLUDE` chip. Excluded cost is reported on its own in the Workspace Cost Overview.

#### Rule status

| Status | Meaning |
|--------|---------|
| **Active** | Applied to the workspace |
| **Draft** | Saved but not yet applied |
| **Pending approval** | A Shared Allocation version waiting for a decision |
| **Expired** | Superseded, or no longer applied |

### Projects

A project is the unit of cost ownership in CloudPi. It represents a logical workload, team, or product line. All costs matched by a project's rules roll up into a single project total.

Key project properties:

| Property | Description |
|----------|-------------|
| Project Name | 5–30 characters — letters, numbers and underscores only — and unique in the workspace |
| Custom Project ID (Optional) | Your own reference — lowercase letters, numbers and hyphens — locked after creation |
| Cloud Provider | Amazon Web Services, Microsoft Azure, Google Cloud Platform or Databricks — locked after creation |
| Organization Name | The client org this project belongs to — locked after creation |
| Description | What the project covers — *"Mention key objectives or goals."* |
| Project Group | The group this project is organized under; one group per project |
| Rules | The cost rules attributing cost to this project |
| Self Rule | Auto-assigns any resource tagged with this project's ID, without a separately defined rule |
| Recommendations | Cost optimization suggestions for this project |
| Auto-remediate | Automated remediation actions; when off they are skipped, while recommendations are still generated |
| Sync Type | Sync project data now or later |
| Team members | Project Admin or Project User, invited as a Local Auth User or an SSO User, or an existing user |

**Status** is one of **Active**, **In Progress** or **Decommissioned** — anything else reads **Unknown**. Recommendations and auto-remediation are gated by permissions and by the organization's own settings: recommendations can be disabled at the organization level, and remediation cannot be enabled until recommendations are on.

A project's cost = the sum of all costs matched by all rules attached to that project.

Costs not matched by any rule appear as **Unassigned** at the organization level.

### Project Groups

A project group is an organizational container for projects. It has no cost logic of its own — its total is simply the sum of costs from all projects inside it.

Groups exist to let you mirror your internal org structure. For example, you might have a group called `Platform` containing projects for your infrastructure, monitoring, and shared services.

| Property | Description |
|----------|-------------|
| Project Group Name | Unique within workspace; alphanumeric and underscores only |
| Projects | One or more projects assigned to this group |
| Group cost | Calculated as the sum of all child project costs |

Every project must belong to a group. A group can be created from the Projects page before you create a project, or inline from the project form with **Create Project Group**.


### Client Organization

A client organization is the top-level billing entity — the AWS billing account, Azure tenant, or GCP organization that CloudPi is connected to. Projects are always linked to a specific client org, and all cost reporting flows up to this level.

**Cost rollup summary:**

```text
Rule A  ─┐
Rule B  ──┼─→  Project X  ─┐
Rule C  ─┘                  │
                             ├─→  Group "Platform"  ─┐
Rule D  ─┐                  │                        │
Rule E  ──┼─→  Project Y  ─┘                        ├─→  Client Org Total
Rule F  ─┘                                           │
                                                      │
Rule G  ──→  Project Z  ──→  Group "Data"  ──────────┘
```

### Dimensions

A **dimension** is a level you slice cost by — *Business Unit*, *Environment*, *Product* — and it is made of **elements**, the values inside that level. Dimensions are not part of the ownership chain above; they are the vocabulary your rules, reports and drills share, so that a tag value with three spellings becomes one element.

- Each level inherits its parent's filter, so dimensions attach into a hierarchy and drilling narrows the cost rather than replacing it
- **Group**, **Group-by** and **Metadata** rules fill the elements, and anything unmatched lands in **Others**
- An element stays in **Draft** until you activate it, and a draft attributes nothing — it is absent from Billing Analysis by design
- **Effective Cost · month to date** on the page shows what each dimension is attributing right now

The full walk-through, the wizard and the status rules are on the [Dimensions and Elements](Dimensions.md) page.

### Assigned, Unassigned and Excluded Costs

The **Workspace Cost Overview** — the builder's second step, and the panel that stays beside it — shows four numbers for the selected organization and billed period:

| Card | What it counts |
|------|----------------|
| **Total Cost** | All cloud charges for the selected org and billed period |
| **Assigned Cost** | The portion captured by at least one rule |
| **Unassigned Cost** | The remainder not yet matched by any rule |
| **Excluded Cost** | The portion hidden by Exclude rules |

A coverage donut and a **Cost by Organization** table (first column **Organization**) break the same figures down per organization, and the matched-cost preview beside the builder follows the conditions you are working on.

Your goal is to drive Unassigned Cost toward zero. A high unassigned amount usually means some accounts, tags, or resource types are not yet covered by a rule.


## How To

### Prerequisites

- **Rules**: RULES menu access (Read to view, Write to create/edit) — creating and changing rules themselves is limited to workspace admins
- **Projects**: PROJECTS menu access (Read to view, Write to create/edit)
- At least one cloud organization connected to your workspace
- Billing data available for the months you want to analyze

### Step 1 — Open Cost Assignment

From the left navigation menu, go to **Cost Assignment → Rules**.

![Cost Assignment Rules page](images/cost-assignment-rules-page.png)

The page is one rule builder over the workspace's active rules. It opens on **Billing Context**; below it sit **Workspace Cost Overview** and **Build cost rules**, with the rules table under the builder.

### Step 2 — Set the billing context

Fill the **Billing Context** step first — every other step and the preview follow it:

| Field | Description |
|-------|-------------|
| Cloud Service Provider | The providers your workspace has billing entities for — AWS, Azure and GCP, plus Databricks and the AI providers (Anthropic, OpenAI) |
| Organization | The connected billing entity the rule reads from |
| Billed Month | Read-only, fixed at **Last 30 Days** — *"No billing data available in the last 30 days"* appears when that window holds no data |

### Step 3 — Read the workspace cost overview

The **Workspace Cost Overview** step shows Total, Assigned, Unassigned and Excluded cost for the selected organization over the last 30 days, with a coverage donut and the per-organization breakdown. This is the number a new rule moves: cost that a rule claims stops being unassigned.

### Step 4 — Build the matching conditions

In **Build cost rules**, pick the **Rule kind** (`Cost assignment` or `Shared Allocation`), then build the conditions under **MATCHING CONDITIONS**:

1. Click **+ Add condition**
2. Pick the **field** (source) — the value list loads from your billing data
3. Choose the **operator** (see the table above)
4. Select or type the **values**

Use `AND` / `OR` to choose how the conditions combine.

![Building a cost rule](images/cost-assignment-build-rule.png)

The **Condition Cost Distribution Preview** panel on the right shows what the current conditions match, broken down by account, while you work.

### Step 5 — Set the rule options

| Field | What to enter |
|-------|---------------|
| Rule Name | A label, or leave it blank for an auto-generated name |
| Description | Optional — shown under the name in the Rules table |
| Priority | 1–100, default 1; higher wins when exclusive rules overlap |
| Exclusivity | `Exclusive` (one rule claims the cost) or `Shared` (the cost can be split) |

Turn on **Exclude rule** instead when the cost these conditions match should be hidden rather than assigned.

### Step 6 — Dry run and create the rule

Click **Dry Run** to check the rule against existing cost without saving it. The page reports **Dry-run validation required** before you run it, then **Overlap detected — review before creating** or **Validation passed**. **Create Rule** stays disabled until the rule has a complete condition and a scope (tooltip: *"Add a complete condition and select scope to create"*), and then until you have run **Dry Run** (tooltip: *"Run Check Overlap before creating"*).

If another exclusive rule already claims the same cost, a **Rule Overlap Detected** dialog lists the clashes and you can **Cancel** or **Create Anyway**. Creating a rule reports *"Rule created successfully — it will claim new and currently unassigned costs."* While the change is applied across the workspace the page shows *"Applying rule changes…"*, with a partial-result notice until it finishes.

### Split shared cost across projects (Shared Allocation)

Switch **Rule kind** to **Shared Allocation** and the form changes shape:

| Field | Description |
|-------|-------------|
| Rule name | Unique in the workspace; a new version keeps the name of its rule |
| Effective from | *"The first day of cost the rule splits."* Only the months Cost Refresh rebuilds are re-split; older cost stays as it is |
| How to split the cost | `Fixed percentages`, `Even split` or `Proportional to direct spend` |
| Projects that share this cost | One or more targets, added with **Add target** |
| Percent of cost | Per target — *"The percent of the shared cost this project pays, up to 4 decimals."* The percentages must add up to exactly 100% |
| Tag key / Tag value | Optional tags written to each project's share of the cost |

| Split method | How it divides the cost |
|--------------|-------------------------|
| **Fixed percentages** | *"You decide exactly how much each project pays."* — 60% to one project and 40% to another, for example |
| **Even split** | *"Every project pays the same amount."* — four projects each pay 25% |
| **Proportional to direct spend** | *"Projects that spend more on their own pay a bigger part."* — a project with $300 of its own spend beside one with $100 pays 75% |

Shared Allocation rules wait for approval, and *"Overlap with other Shared Allocation rules is checked when the rule is saved and again when it is approved."* Saving reports *"Shared Allocation rule created; it waits for approval"* (or *"New version added; it waits for approval"*), and the rule sits at **Pending approval** until someone with **Full** access to Rules uses **Approve version** or **Reject version** in the Rules table. Approving reports how the split reaches existing cost — recent months are re-split by a Cost Refresh, older months are left as they are.

### Monitor rules in the Rules table

The table under the builder lists every rule in the workspace:

| Column | Description |
|--------|-------------|
| Rule Detail | Rule name and description, with `Shared Allocation · v<n>` on an allocation version and `EXCLUDE` on an exclude rule |
| Project | The project the rule attributes cost to |
| Logic Summary | The conditions in words — e.g. *"Account is any of 111111111111, 222222222222"* |
| Priority | Evaluation order |
| Exclusivity | `Exclusive` or `Shared` |
| Status | Active, Draft, Pending approval or Expired |
| Actions | **Approve version** / **Reject version** on a pending allocation version, **Edit Rule** (on an allocation rule it is labelled **Change rule (adds a new version)**), **Delete rule** |

![Rules table](images/cost-assignment-rules-list.png)

### Create a Project Group

You need at least one group before creating a project — or you can create one inline while filling the project form.

1. Go to **Cost Assignment → Projects**
2. Click **+ Create New Project**
3. In the **Project Group** field, click **Create Project Group**
4. Enter a **Project Group Name** — alphanumeric and underscores only
5. Save the group — it is now available in the dropdown

### Create a Project

1. Go to **Cost Assignment → Projects** and click **+ Create New Project**
2. Fill in the required fields:

| Field | Notes |
|-------|-------|
| Project Name | 5–30 characters, letters, numbers and underscores, with at least one letter |
| Project Group | Select an existing group or create one inline |
| Cloud Provider | Amazon Web Services, Microsoft Azure, Google Cloud Platform or Databricks — locked after creation |
| Organization Name | Select from connected orgs — locked after creation |
| Description | What the project covers, 16–255 characters |
| Rules | Select one or more rules from the org (only the rules available to this project are shown) |
| Custom Project ID (Optional) | Lowercase letters, numbers and hyphens — locked after creation |
| Sync Type | Sync project data immediately or later |

3. Optionally configure, under **Rules & automation**:

   - **Recommendations** — cost optimization suggestions (can be disabled at the organization level)
   - **Auto-remediate** — automated remediation; needs Recommendations on
   - **Self Rule** — auto-assigns any resource tagged with this project's ID

4. Under **Team members**, optionally invite users (Project Admin or Project User) and select a project icon
5. Click **Create Project**

![Create New Project dialog](images/cost-assignment-create-project.png)

When the project is created, CloudPi offers to connect it to a cloud account — **Add Connection Now** continues into the provider connection, **Skip for Now** leaves it for later, and *"Don't show this prompt again for new projects"* turns the offer off. The project then appears under its group with its cost total.

### View cost rollup by group

1. Go to **Cost Assignment → Projects**
2. Leave the view on **Grouped** — each group is a section holding its projects; **Flat list** shows the projects without the grouping
3. Each group header shows its name, project count and total cost (the sum of its projects, month to date)
4. Expand a group to see the individual project rows

![Projects page with grouped projects](images/cost-assignment-project-groups.png)

Above the list are a **Search groups or projects...** box and the **All status** and **All providers** filters.

### View a project's cost rules

A project row shows its spend, its movement against last month, and how many rules attribute to it (`N cost rules`, or *"No rules configured for this project."*). Open the project — or use **View project details** — to see the rules behind the number.

### Edit a Rule

1. Find the rule in the Rules table and click **Edit Rule**
2. Adjust the conditions, name, priority or exclusivity
3. Click **Update Rule** — *"Rule updated successfully — changes apply to new and unassigned costs; existing assignments are preserved."*
4. On a Shared Allocation rule this adds a version instead (`Save as new version`), which waits for approval

> Cloud Service Provider and Organization cannot be changed when editing a Cost assignment rule.


### Edit a Project

1. Find the project in the Projects list and click **Edit project** (shown on **Active** projects)
2. Update the description, rules, group, recommendations, auto-remediation or team members
3. Click **Update Project**

![Update Project dialog](images/cost-assignment-edit-project.png)

> Cloud Provider and Organization cannot be changed after project creation.

### Delete a Rule or Project

**Delete a rule**: click **Delete rule** in the Rules table and confirm. The rule's matched costs return to Unassigned. Deletion is refused while cost assignment is running for that organization — *"Cost assignment is in progress. Cannot delete rule at this time."*

**Delete a project**: click **Delete project** on the row of an **Active** project and confirm. The dialog warns that this permanently deletes the associated billing views and recommendations.

## FAQ

**Q: What is the difference between a Rule, a Project, and a Group?**

A rule defines the conditions that match cloud cost rows (which costs belong here). A project owns those costs — it is the destination rules flow into, and it is linked to a client organization. A group organizes projects for display and sums their costs; it has no cost logic of its own. The full chain is: Rules → Project → Group → Client Org.

---

**Q: What is the difference between a Cost assignment rule and a Shared Allocation rule?**

A **Cost assignment** rule claims the cost its conditions match for one project, and applies as soon as it is created. A **Shared Allocation** rule splits that cost across several projects — by fixed percentages, in equal shares, or in proportion to what each project already spends — and it stays in **Pending approval** until someone with **Full** access to Rules approves the version.

---

**Q: What is an Exclude rule?**

A rule with the **Exclude rule** switch on hides the cost its conditions match from every view instead of assigning it. Those rows are not attributed to any project, and the amount is reported as **Excluded Cost** in the Workspace Cost Overview.

---

**Q: How is a Project Group's cost calculated?**

A group's cost is the sum of costs from all projects inside it, aggregated at display time. It is not stored separately. If you move a project to a different group, the cost moves with it immediately.

---

**Q: What is the difference between Billed Cost, Effective Cost, and List Cost?**

Billed Cost is what your cloud provider charged you for the period. Effective Cost applies amortized reserved instance or savings plan discounts. List Cost is the on-demand (MSRP) price before discounts. Your workspace administrator sets which type is active — it applies to all rules and cannot be changed per rule.

---

**Q: Can a rule be linked to more than one project?**

A **Cost assignment** rule is linked to exactly one project. To send the same cost to several projects, use a **Shared Allocation** rule, which takes a list of target projects and a share for each.

---

**Q: Can the same cost appear in two different projects?**

Only if both matching rules are set to **Shared** exclusivity. If both are **Exclusive**, only the higher-priority rule's project receives the cost. Use Shared deliberately — for example, shared infrastructure that legitimately belongs to multiple teams.

---

**Q: What happens to costs when I delete a rule or project?**

Deleting a rule returns its matched costs to Unassigned. Deleting a project is permanent: the confirmation warns that its associated billing views and recommendations are deleted too. A rule cannot be deleted while cost assignment is running for its organization.

---

**Q: Why can't I change the Cloud Provider or Organization on an existing rule or project?**

These fields define which billing data source the rule or project reads from. Changing them would silently re-scope all historical cost data, causing inconsistencies in reports. Create a new rule or project for a different provider or org.

---

**Q: What does "Unassigned" cost mean?**

Unassigned cost is the portion of your cloud billing data not captured by any rule. Check the per-organization breakdown and the condition preview to see which accounts, tags, or resource types are uncovered, then create rules for each. The goal is to drive Unassigned close to zero.


---

**Q: Why does the matched-cost preview show $0 for my conditions?**

- The last 30 days may not hold data yet — check the Workspace Cost Overview
- Tag conditions are case-sensitive — verify tag keys and values match your cloud tags exactly
- For sub-account conditions, confirm the sub-account belongs to the selected organization
- Change a condition or one of its values to refresh the preview — it does not reload on its own


---

**Q: What is rule Priority and when should I change it?**

Priority determines which **Exclusive** rule wins when two rules match the same cost. Higher numbers are evaluated first, and the default of 1 is the lowest, so raise a rule's priority to make it win. Set a specific rule high (say 90) and a broad catch-all rule low (say 30) so the specific rule always wins.

---

**Q: What is the Self Rule option on a project?**

Self Rule automatically assigns any cloud resource tagged with this project's ID to the project, without a separately defined rule. Useful when your team already tags resources with project identifiers at provisioning time.

---

**Q: Can I assign the same project to multiple groups?**

No. Each project belongs to exactly one group. Edit the project and select a different group from the dropdown to reorganize.

---

**Q: How often do cost totals refresh?**

Cost totals update each time CloudPi ingests new billing data from your cloud provider — typically daily. Intra-day changes are not reflected until the next ingestion cycle. Applying a rule change refreshes the affected costs in the background, and the page reports the progress until it finishes.

---

**Q: What are regex filters?**

A condition can match values exactly or partly (`starts with`, `contains`, `ends with`), or by regular expression with `matches regex` — and regex rules can only be created by a workspace admin.

---

**Q: I do not see the Create Rule or Create New Project button. Why?**

Rules apply to the whole workspace, so only workspace admins can create or change them — without that access the Rules page says so and shows the rules read-only. Projects need **Write** permission for the PROJECTS menu. Both also need at least one connected organization. Contact your workspace administrator to request access.
