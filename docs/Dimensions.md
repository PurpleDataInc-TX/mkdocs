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

Dimensions are built once and used everywhere: the same definition backs the rules that assign cost, the drill paths in Billing Analysis, and the reports that group by it.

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
| **Materialized 0 of 4 · pre-computed for faster Billing Analysis** | How many of your dimensions are pre-computed for Billing Analysis, against the workspace's materialization limit. Materializing is a choice, not a requirement |

### Dimension table

| Column | What it shows |
|--------|---------------|
| **Dimension** | The dimension's name, with its description |
| **Type** | **Root** or **Sub-dimension** |
| **Status** | **Draft**, **Active** or **Archived** |
| **Materialized** | The toggle that pre-computes the dimension for Billing Analysis |
| **Rules** | How many rules the dimension carries |
| **Effective Cost · month to date** | The cost currently attributed through the dimension, so far this month |
| **Actions** | Edit and delete the dimension |

When nothing has been built yet the table reads *No dimensions yet — click "Add dimension"*.

---

## Element Status

| Status | Meaning |
|--------|---------|
| **Draft** | Built but not live. A draft element attributes nothing and does not appear in Billing Analysis |
| **Active** | Live: it attributes cost, and reports can group and drill by it |
| **Archived** | Retired. It keeps its history but is no longer applied |

Status only moves forward: a draft can be activated or archived, an active element can be archived, and an archived one stays archived.

---

## Creating a Dimension

Click **Add Dimension**. The wizard has three steps, and nothing is written until the last one.

### Step 1 — Details

| Field | What to enter |
|-------|---------------|
| **Dimension name** | Required. What the level is called, e.g. `Business Unit` |
| **Description** | Optional — what the dimension groups by |
| **Attach to** | Optional. The elements this dimension breaks down, which is what makes it a sub-dimension. Leave it empty to build the dimension independent and attach it later. Editing an attached dimension updates every place it is attached |
| **Data source** | **Cloud Cost** by default, or **Databricks Usage** for a dimension built on Databricks usage data |

### Step 2 — Rules

The elements and the rules that fill them. **Rules run top-down**, so the order in the list is the order cost is matched.

Three kinds of rule, each filling the elements differently:

| Rule type | What it fills |
|-----------|---------------|
| **Group** | One element with a name you choose — several values can be mapped into it, for example the cost-centre codes that belong to *Platform* |
| **Group-by** | One element per value in the data, so the level fills itself from the field or tag you point it at |
| **Metadata** | One element per keyword found inside a value |

Each rule has a **Definition** (its source and conditions), and a **cutoff** that keeps long tails out of the elements — the leftover goes to **Others**, which is why *Remaining cost will be segregated as Others* appears at the bottom of the list. Elements can be reordered, since order is precedence.

Elements themselves carry a name (*e.g. Production*), an optional description, and a **source** and **values**; a **Dry run** shows what a rule would match before you commit to it.

### Step 3 — Review & activate

The last step shows the dimension as it will be created: the **Bucket** and **Others** behaviour, the elements in their order, and the name and order you can still change. Then choose how it lands:

| Option | Effect |
|--------|--------|
| **Keep as drafts** | Creates everything as a draft — *Created but not attributing cost. Activate individually after review* |
| **Activate all** | Creates it live — *All elements go live immediately* |

**Keep as drafts** is the safe path: build the whole dimension, look at the effective cost it would attribute, and switch it on when it is right.

---

## Working Inside a Dimension

Select a dimension in the rail to open it. It shows the dimension's own details and two tabs:

| Tab | What it holds |
|-----|---------------|
| **Rules (n)** | Every rule in scope, with **#**, **Type**, **Rule**, **Definition** and the eligibility and **Status** columns |
| **Elements** | The elements in scope |

From the elements side you can **Add element** to a dimension or to a sub-dimension, **Edit** an element, and **Delete** it. Activating asks for confirmation naming what will change — *Activate this element?*, *Activate this rule?* or *Activate 3 elements?* — and the same applies to archiving.

Sub-dimensions listed under a dimension carry their own columns — **Sub-dimension**, **Cost**, **Elements** and **Actions** — so a hierarchy can be read level by level.

---

## Where Dimensions Are Used

- **[Cost Assignment → Rules](CostAssignment.md)** — the rules that assign spend, which can target the elements a dimension defines
- **[Analysis → Billing Analysis](MultiCloudBillingHub.md)** — grouping, drilling and columns; a **Draft** element is absent here by design
- **Reports and views** — anything that groups cost by a dimension

---

## Related

- [Cost Assignment](CostAssignment.md) — the rules, projects and dimensions side by side
- [Analysis](MultiCloudBillingHub.md) — where dimension cost is reported
- [Tag Governance](TagGovernance.md) — the tag side of the same problem: which tags exist and whether resources comply
- [Glossary](Glossary.md) — Dimensions, elements and the other terms used here
