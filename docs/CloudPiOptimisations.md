# Recommendations

The **Recommendations** page (menu: **Recommendation**) collects everything the policies running against your resources have found, with the saving each finding represents and the remediation it proposes. Use it to see how much is on the table, sort out what still needs a decision, and open a single finding to act on it.

![Recommendations page](images/recommendations-page.png)

---

## Summary Cards

Five cards across the top of the page summarise the current selection:

| Card | What it counts | Sub-line |
|------|----------------|----------|
| **TOTAL RECOMMENDATIONS** | Every recommendation in the selection | *Across all cloud providers* |
| **ESTIMATED SAVINGS** | What the recommendations are worth if they are all implemented | *If all recommendations implemented* |
| **TRUE SAVINGS** | Savings that completed remediation has actually delivered, with the share of the estimated total it represents | *N% completed* |
| **NOT REMEDIATED** | Recommendations still waiting for action | *Requiring attention* |
| **IN PROGRESS** | Recommendations currently being worked on | *Currently being addressed* |

The cards share the same filters as the list below, so narrowing the page to a project, a time period or a policy also narrows the totals.

---

## Filters

Two selectors sit above the cards:

- **Time Period** — the window the recommendations are counted over (default **Last 30 Days**)
- **ProjectGroups/Projects** — which projects the page covers

The filter bar above the list adds:

| Filter | What it does |
|--------|--------------|
| **Group By** | Groups the list — by default by **Policy**, with an option to show every recommendation as a row |
| **Policy Name** | Limits the list to one policy |
| **Category** | Limits by category, such as *governance* or *optimization* |
| **Account ID** | Limits to one cloud account |
| **Region** | Limits by the region of the resource |
| **Service** | Limits by cloud service |
| **Status** | Limits by the recommendation's status |
| **Priority** | Limits by priority |

Filters apply immediately, and the page remembers them when you come back to it.

---

## How the Findings Are Shown

### Grouped by policy

The default view groups findings by the policy that produced them. Each row carries the policy name, its description with the resources it matched and the action it recommends, the number of findings with a **Total Violations** label, and the policy's category tag.

Expand a row to work through the individual findings underneath it. Rows with many findings — an untagged-resources policy on a large estate, for instance — are the ones to start with.

### As a list

Switch **Group By** to see one row per recommendation. The table carries:

| Column | What it shows |
|--------|---------------|
| **Policy Name** | The policy that produced the finding |
| **Recommendation** | The finding itself — which resource, what was detected, and what to do |
| **Service** | Cloud service involved |
| **Resource Name** | The affected resource |
| **Est. Savings/mo** | The estimated saving per month, or *N/A* when the policy does not model one |
| **Status** | Where the finding stands |
| **Resource ID** | The resource's identifier |
| **Priority** | High, Medium or Low |
| **Tag** | A tag attached to the resource, where one applies |
| **Region** | The resource's region |
| **Account ID** | The cloud account the resource belongs to |
| **Cloud ID** | The cloud provider |
| **Rec Date** | When the finding was raised |
| **Updated At** | When it was last changed |
| **Actions** | Per-row actions — see below |

The table toolbar exports the list, shares it, and changes which columns are visible.

### Status values

| Status | Meaning |
|--------|---------|
| **Initiated** | The finding has been raised and is waiting to be picked up |
| **In Progress** | Remediation is running |
| **Completed** | Remediation succeeded |
| **Not Remediated** | No action has been taken yet |
| **Ignored** | Someone dismissed it |
| **Snoozed** | It has been postponed |

---

## Acting on Recommendations

### Bulk actions

Select rows with the checkboxes to reveal the bulk actions: **Ignore** and **Snooze** apply to everything selected.

### Per-row actions

Each row carries two icons in **Actions**:

| Icon | What it does |
|------|--------------|
| **View** (eye) | Opens the recommendation's detail page — **View Recommendation Detail Page** |
| **Workflow** (wrench / network diagram) | Opens the workflow for the policy behind the finding, or starts creating one when none exists |

The workflow icon's colour tells you which of the two it will do:

- **Green** — a workflow exists for this policy. Hovering shows *View Workflow*; clicking opens it so you can review or trigger remediation.
- **Grey or default** — no workflow yet. Hovering shows *Create Workflow*; clicking takes you to the policy on **Automation → Policy and Workflow**, where the workflow is built.

Both are unchanged by the state of the finding itself: a policy with a workflow keeps its green icon for every recommendation it produces.

---

## Recommendation Detail

The eye icon opens the recommendation as its own page (`/workspace/recommendations/<id>`), not a panel. Close it to return to the list.

![Recommendation detail](images/recommendation-details.png)

### Header and metric cards

The header carries the policy name, the resource, the remediation status as a badge, and quick actions (**Snooze** and **Ignore**).

Under it, the metric cards summarise the finding:

| Card | What it shows |
|------|---------------|
| **TRUE Savings** | Savings confirmed by billing data, with the estimate shown underneath as *Est. Annual* |
| **SAVINGS (ANNUAL)** | The estimated saving per year, or *N/A* when the policy does not model one |
| **UTILIZATION** | The resource's utilisation, where the policy measures it |
| **PRIORITY** | The priority level |

### Sections

| Section | What it contains |
|---------|------------------|
| **Recommended Action Steps** | The remediation, step by step |
| **Why This Recommendation?** | The reason the policy fired for this resource |
| **Resource Details** | The resource's key facts — service, region, account, and the values the policy evaluated, such as instance type, encryption or public access |
| **Recommendation History** | What has happened to the recommendation so far, and when |
| **Workflow Status** | The workflow behind the policy: its actions, or **No Workflow Configured** with a link to create one |

### Workflow Status

When a workflow exists for the policy, this section shows its description and the actions configured on it, and — once it has run — the **Workflow Logs** for this recommendation: each execution with the recommendation ID, the resource name, type and region, a success tally, and every action that ran with the time it was queued, the time it executed and its result. Use it to confirm remediation actually happened, and to find the step that failed when it did not.

When no workflow exists, the section says **No Workflow Configured** and links to the policy so you can build one.

---

## Related

- [Policies & Workflows](AutomationPolicies.md) — the policies behind the findings, and the workflows that remediate them
- [Cost Anomaly Detection](CostAnomalyDetection.md) — the anomaly findings, triaged separately
- [Ticketing](Ticketing.md) — tickets raised from recommendations
- [Scheduler](AutomationVMScheduler.md) — start/stop and resize schedules, the other place savings come from
