# Dimensions

**Dimensions & Elements** (menu: **Cost Assignment → Dimensions**) is where you define the levels cost is sliced by — a business unit, an environment, a product — and the **elements** inside each level. Reports, rules and Billing Analysis can then group and drill by those levels instead of by raw tag values.

![Dimensions & Elements](images/dimensions-page.png)

---

## What a Dimension Is

A dimension is one level of a hierarchy, made of **elements**:

- **Dimension** — the level itself, for example *Business Unit*. It carries the rules that decide which cost falls into which element
- **Element** — a value inside that level, for example *Platform*, *Payments*, *Data*
- **Sub-dimension** — a dimension attached beneath another one. Each level inherits its parent's filter, so drilling from *Business Unit → Environment* narrows the cost rather than replacing it
- **Others** — the bucket for cost that matches no element. It is always present, and it is where you look when the elements do not add up to the total

Dimensions are built once and used everywhere: the same definition backs the drill paths in Billing Analysis and the reports that group by it. Cost assignment rules are a separate mechanism — their conditions match billing columns and tags, not dimension elements.

---

## The Page

The page has a hierarchy rail on the left and the dimension table on the right.

### Hierarchy rail

| Control | What it does |
|---------|--------------|
| **Hierarchy** | The tree of dimensions and sub-dimensions, each level showing what it contains. The header counts them — for example *2 dimensions · 6 elements* |
| **Search** | *Search dimensions and elements…* — narrows the tree |
| **Add root dimension** (plus) | Starts a new dimension at the top level |
| **Expand all / Collapse all** | Opens or closes the whole tree |
| **Drafts only** | Shows only the elements still in **Draft**, with the count beside it. Draft elements never reach Billing Analysis, so this is how you find work that has not gone live |

### Dimension table

| Column | What it shows |
|--------|---------------|
| **Dimension** | The dimension's name, with its description |
| **Type** | **Root** or **Sub-dimension** |
| **Status** | **Draft** or **Active**, rolled up from the dimension's elements. **Archived** applies to elements only |
| **Materialized** | The toggle that pre-computes the dimension for Billing Analysis. Only root dimensions can be materialized; sub-dimensions show a dash |
| **Rules** | The dimension's rules counted by type, or a dash when it has none |
| **Effective Cost · month to date** | The cost currently attributed through the dimension, so far this month |
| **Actions** | **Edit** (tooltip *Edit dimension name*) and **Delete** |

Above the table, *Materialized n of 4 · pre-computed for faster Billing Analysis* shows how many root dimensions are pre-computed against the limit of 4. Materializing is a choice, not a requirement.

When nothing has been built yet the table reads *No dimensions yet — click "Add dimension"*.

---

## Element Status

| Status | Meaning |
|--------|---------|
| **Draft** | Built but not live. A draft element attributes nothing and does not appear in Billing Analysis |
| **Active** | Live: it attributes cost, and reports can group and drill by it |
| **Archived** | Retired. It keeps its history but is no longer applied |

An element can also be moved back: an **active** element or rule can be returned to **Draft**, from where it can be activated again or archived. An **archived** one stays archived.

---

## Creating a Dimension

Click **Add Dimension**. The wizard has three steps, and nothing is written until the last one.

### Step 1 — Details

| Field | What to enter |
|-------|---------------|
| **Dimension name** | Required. What the level is called, e.g. `Business Unit` |
| **Description** | Optional — what the dimension groups by |
| **Attach to** | Optional. The elements this dimension breaks down, which is what makes it a sub-dimension. Leave it empty to build the dimension independent and attach it later. Editing an attached dimension updates every place it is attached |
| **Data source** | Required: **Cloud Cost** or **Databricks Usage** for a dimension built on Databricks usage data. It is fixed once the dimension exists. Switching it before creation clears any conditions you have written |

### Step 2 — Rules

The elements and the rules that fill them. **Rules run top-down**, so the order in the list is the order cost is matched.

Three kinds of rule, each filling the elements differently:

| Rule type | What it fills |
|-----------|---------------|
| **Group** | One element with a name you choose — several values can be mapped into it, for example the cost-centre codes that belong to *Platform* |
| **Group-by** | One element per value in the data, so the level fills itself from the field or tag you point it at |
| **Metadata** | One element per keyword found inside a value |

Each rule has a **Definition** (its source and conditions), and **Group-by** rules also have a per-rule **Group-by cutoff** (maximum 100) that keeps long tails out of the elements. Cost that matches no element goes to **Others**. Elements can be reordered, since order is precedence.

Elements themselves carry a name (*e.g. Production*), an optional description, and a **source** and **values**.

### Step 3 — Review & activate

The last step shows the dimension as it will be created: the elements in their order, a **Bucket** row (only when the dimension has a bucket) and an **Others** row reading *Remaining cost will be segregated as Others*. Names and order are read-only here; go back to a previous step to change them. Then choose how it lands:

| Option | Effect |
|--------|--------|
| **Keep as drafts** | Creates everything as a draft — *Created but not attributing cost. Activate individually after review* |
| **Activate all** | Creates it live — *All elements go live immediately* |

**Keep as drafts** is the safe path for an independent dimension: build the whole dimension, look at the effective cost it would attribute, and switch it on when it is right. A dimension can only be attached once it has active elements, so when **Attach to** is set and the dimension has elements, **Keep as drafts** is disabled (*Clear Attach to to save as drafts*).

---

## Working Inside a Dimension

Select a dimension in the rail to open it. It shows the dimension's own details and two tabs:

| Tab | What it holds |
|-----|---------------|
| **Rules (n)** | Every rule in scope, with **#**, **Type**, **Rule**, **Definition**, **Elements**, **Status** and **Actions**. A rule's status is rolled up from its elements and reads *Syncing* when it has none |
| **Elements** | The elements in scope |

From the elements side you can **Add element** to a dimension or to a sub-dimension, **Edit** an element, and **Delete** it. Activating asks for confirmation naming what will change — *Activate this element?*, *Activate this rule?* or *Activate 3 elements?*. Elements themselves are created and edited in the wizard, not from a dialog on this page.

Sub-dimensions listed under a dimension carry their own columns — **Sub-dimension**, **Cost**, **Elements** and **Actions** (**Add element**, **Edit**, **Delete**) — so a hierarchy can be read level by level.

---

## Where Dimensions Are Used

- **[Cost Assignment → Rules](CostAssignment.md)** — the rules that assign spend to a cost type; their conditions match billing columns and tags, not dimension elements
- **[Analysis → Billing Analysis](MultiCloudBillingHub.md)** — grouping, drilling and columns; a **Draft** element is absent here by design
- **Reports and views** — anything that groups cost by a dimension

---

## Related

- [Cost Assignment](CostAssignment.md) — the rules, projects and dimensions side by side
- [Analysis](MultiCloudBillingHub.md) — where dimension cost is reported
- [Tag Governance](TagGovernance.md) — the tag side of the same problem: which tags exist and whether resources comply
- [Glossary](Glossary.md) — Dimensions, elements and the other terms used here
