# Akboria manufacturing: who clicks what, from sales order to central store

A role-by-role guide to the manufacturing flow on the staging server (`https://staging.akboriaerp.com`). Every menu, button and message below was taken from staging on 5 Dec 2026, logged in as each test user. Screenshots come from the QA run of the same day.

**Jump to:** [Logins](#test-logins-and-what-each-role-sees) · [Administrator](#-administrator-admin) · [Sales Manager](#-sales-manager-r04-qa_sales) · [Production User](#-production-user-r11-qa_production) · [Factory Manager](#-factory-manager-r12-qa_manager) · [QC Inspector](#-qc-inspector-r13-qa_qc) · [Document states](#document-states) · [Known issues](#known-issues-that-change-these-flows)

## The whole flow, one lane per role

```mermaid
flowchart TB
  subgraph S["Sales Manager (R04, qa_sales)"]
    direction LR
    S1["Sales Order<br/><b>Save</b>"] --> S2["Manufacturing Shortages<br/><b>Create Manufacturing Demand</b>"]
  end
  subgraph P["Production User (R11, qa_production)"]
    direction LR
    P1["Demand<br/><b>Confirm</b>"] --> P2["Batch Plan<br/><b>Plan</b>"] --> P3["Semi product<br/><b>Create Semi Product MO</b>, produce"] --> P4["Batch Plan<br/><b>Generate Manufacturing Orders</b>"] --> P5["Manufacturing Order<br/><b>Produce All</b>"] --> P6["Packaging<br/><b>Complete</b>"] --> P7["Send to Central Store<br/><b>Send for Approval</b>"]
  end
  subgraph M["Factory Manager (R12, qa_manager)"]
    direction LR
    M1["Recipe<br/><b>Approve Recipe</b> (if pending)"]
    M2["FG Transfer<br/><b>Approve & Complete Transfer</b>"] --> M3["<b>Print Challan</b> / <b>Print Gate Pass</b>"]
  end
  subgraph Q["QC Inspector (R13, qa_qc)"]
    direction LR
    Q1["QC Inspection<br/><b>Confirm Decision</b>"]
  end
  S2 --> P1
  M1 -. "only when Recipe Approval Required is on" .-> P1
  P7 --> M2
  P5 -- "Done order" --> Q1
  P2 -. "raw material short" .-> R["Material Requisition<br/>to the store"]
  classDef sales fill:#fde2e1,stroke:#e6261f,color:#111
  classDef prod fill:#dfe9ff,stroke:#0a5cff,color:#111
  classDef mgr fill:#fff1cc,stroke:#e0a000,color:#111
  classDef qc fill:#d9f3e6,stroke:#00a05a,color:#111
  class S1,S2 sales
  class P1,P2,P3,P4,P5,P6,P7,R prod
  class M1,M2,M3 mgr
  class Q1 qc
```

Each lane is one role; each box is a screen where that role presses the button in bold. Dotted arrows are optional steps.

## Test logins and what each role sees

Log in at `https://staging.akboriaerp.com/web/login`: type the login in **Email**, the password in **Password**, press **Log in**, then open an app from the home screen. Passwords are shared separately, not in this manual.

| Role | Login | Company and warehouses | Apps after login |
|---|---|---|---|
| ⚫ Administrator | `admin` | All companies | All apps, including Settings, Access, Inventory, Sales, Manufacturing |
| 🔴 R04 Sales Manager | `qa_sales` | Akboria Limited, 4 warehouses including QA Factory | Sales, Inventory (Products only), Contacts, Management, Calendar, To-do |
| 🔵 R11 Production User | `qa_production`, `qa_production2` | Akboria Limited, 4 warehouses including QA Factory | Manufacturing (Operations, Products, Reporting), Access (My access), Dashboards, Employees |
| 🟡 R12 Factory Manager | `qa_manager` | Akboria Limited, 4 warehouses including QA Factory | Same as Production User plus Manufacturing > Configuration (Factories, Packaging BOMs, Worker Teams) |
| 🟢 R13 QC Inspector | `qa_qc` | Akboria Limited, QA Factory | Manufacturing (Operations, Products, Reporting), Access, Dashboards, Employees |
| 🔵 R11 Production User, other company | `qa_brand2` | Akboria Flour Mill only | Same as Production User |

> [!NOTE]
> The test data lives in company **Akboria Limited**, factory **QA Factory** (stock location `QAF/Stock`, finished goods `QAF/Finished Goods`), central store **QA Central Store** (`QACS/Stock`). Test products start with **QA2**, for example QA2 Chanachur 350 gm.

---

## ⚫ Administrator (admin)

Sets up the company, gives roles to users and switches the manufacturing options on or off. The rest of the flow does not depend on the Administrator once this is done.

### Give a user a role

```mermaid
flowchart LR
  A["Log in as admin"] --> B["Access app"] --> C["Assignments > <b>New</b>"] --> D["Fill User, Role, Brands,<br/>Warehouses, Reason"] --> E["<b>Save</b>"] --> F["Assignment Active"]
```

| Step | What to do |
|---|---|
| Login | Log in as `admin`. |
| App | Open the **Access** app. |
| Menu | **Assignments** > **New**. |
| Fill | **User**, **Role** (for example R13 QC Inspector), **Brands** (company), **Warehouses, depots, factories**, **Reason**. |
| Button | **Save**. |
| Result | The assignment is **Active** and the user gets the role's apps at next login. To take it away, open it and press **End access**. |

> [!NOTE]
> A user holds only one main role. Saving a second one is refused: "QA Production User already holds the main role R11 Production User; end it first."

<img src="img/assignment.jpg" width="720" alt="Access > Assignments: R13 QC Inspector given to qa_qc">

*Access > Assignments: R13 QC Inspector given to qa_qc, with End access at the top left*

### Switch manufacturing options

| Step | What to do |
|---|---|
| App | **Manufacturing** > **Configuration** > **Settings**. |
| Fill | Tick or untick the options listed below. |
| Button | **Save** at the top left (or **Discard**). |

- **Recipe Approval Required**: new or changed recipes wait for a Factory Manager's approval.
- **Hold Demand on Pending Recipe**: a demand for a product with a pending recipe waits in state Pending Recipe.
- **Plan Confirmation by Factory Manager**: only the Factory Manager can plan and generate orders.
- **Manufacturing Demand from Sales Shortage** and **Collect Sales Shortages in a List**: sales shortages go to the Manufacturing Shortages list.
- **Actual Output Required**: an order cannot be produced until Actual Yield is entered.
- **Packaging from Actual Output**: packaging uses the order's Actual Yield as its source quantity.

<img src="img/settings.jpg" width="720" alt="Manufacturing > Configuration > Settings">

*Manufacturing > Configuration > Settings*

### Set up products and recipes

| Menu | What to do |
|---|---|
| **Manufacturing** > **Products** > **Products** | Open the product, tab **Manufacturing Information** (Fast Moving, Safety Stock, pack sizes). |
| **Products** > **Bills of Materials** > **New** | Product, Quantity, Batch Size, Expected Yield, components > **Save**. |
| **Configuration** > **Akboria Configuration** | **Packaging BOMs** for wrappers and cartons; **Factories** for factory, warehouse and capacity. |

---

## 🔴 Sales Manager (R04, qa_sales)

Takes the customer's order. When the factory has no free stock, the order line becomes a manufacturing shortage, and the Sales Manager turns shortages into a Manufacturing Demand.

```mermaid
flowchart LR
  A["Log in as qa_sales"] --> B["Sales > Orders > Orders > <b>New</b>"] --> C["Customer, Warehouse,<br/>product lines"] --> D["<b>Save</b>"] --> E["Orders > Manufacturing Shortages"] --> F["Tick lines"] --> G["<b>Create Manufacturing Demand</b>"] --> H["Demand MD/2026/xxxx<br/>Received"]
```

### Enter a sales order

| Step | What to do |
|---|---|
| Login | Log in as `qa_sales`, open the **Sales** app. |
| Menu | **Orders** > **Orders** > **New**. |
| Fill | Customer, Warehouse (for example QA Factory), product lines with quantity. |
| Button | **Save**, then **Confirm** if the order is still a quotation. |
| Result | **Order in state Sales Order.** Lines that free stock cannot cover appear as Pending in Manufacturing Shortages. |

> [!WARNING]
> **On staging today:** saving already confirms the order and posts an invoice ([#2364](https://github.com/businessbrainorg/project-erp/issues/2364)), and qa_sales is refused when adding order lines ([#2368](https://github.com/businessbrainorg/project-erp/issues/2368)). In the QA run, orders were entered as Administrator.

### Turn shortages into a Manufacturing Demand

| Step | What to do |
|---|---|
| Menu | **Orders** > **Manufacturing Shortages**. The Pending filter is on. |
| Search | Search by **Product** to find the lines. |
| Select | Tick the lines to make together. |
| Button | **Create Manufacturing Demand**. |
| Result | **Demand MD/2026/xxxx in state Received.** The lines change to Demand Created. |

> [!NOTE]
> Searching by Sales Order finds nothing for qa_sales ([#2369](https://github.com/businessbrainorg/project-erp/issues/2369)); search by Product.

<img src="img/shortages.jpg" width="720" alt="Manufacturing Shortages with two lines ticked">

*Sales > Orders > Manufacturing Shortages: two lines ticked, Create Manufacturing Demand at the top*

---

## 🔵 Production User (R11, qa_production)

Runs the factory floor: confirms demands, plans batches, produces the orders, packs the goods and sends them to the central store for approval.

```mermaid
flowchart LR
  A["Demand<br/><b>Confirm</b> > Ok"] --> B["Batch Plan<br/><b>Plan</b>"]
  B -- "semi product short" --> C["<b>Create Semi Product MO</b><br/>and produce it"] --> D
  B -- "raw material short" --> R["<b>Create Material Requisition</b>"]
  B --> D["<b>Generate Manufacturing Orders</b>"] --> E["MO<br/><b>Produce All</b>"] --> F["<b>Open Packaging</b>"] --> G["Packs per size<br/><b>Complete</b>"] --> H["Send to Central Store<br/><b>Send for Approval</b>"] --> I["FG Transfer<br/>Waiting for Approval"]
```

### 1. Confirm the demand

| Step | What to do |
|---|---|
| Login | Log in as `qa_production`, open **Manufacturing**. |
| Menu | **Operations** > **Manufacturing Demands**, open the demand in state Received. |
| Button | **Confirm**. |
| Dialog | "One Batch Plan is created for each product line, and the demand can no longer be changed. Continue?" > **Ok**. |
| Result | **A Batch Plan per product**, opened from the **Batch Plans** button on the demand. |

> [!NOTE]
> If the product's recipe is still pending and Hold Demand on Pending Recipe is on, the demand goes to **Pending Recipe** and the Factory Managers are notified.

<img src="img/demand-confirm.jpg" width="720" alt="Demand Confirm: the Continue? dialog">

*Demand Confirm: the "Continue?" dialog*

### 2. Plan the batch

| Step | What to do |
|---|---|
| Menu | **Operations** > **Batch Plans**, open the plan in Draft. |
| Check | Production Quantity, Needed By, tab **Material Requirement**. |
| Button | **Plan**. |
| Result | **Capacity check Passed**: state Planned, Feasibility Note "Feasible: Required …". If it fails, the plan stays Draft with "Capacity check failed" and the reason. |
| Button | Semi product short: **Create Semi Product MO**, then produce that order (step 3). |
| Button | Raw material short: **Create Material Requisition** (step 6). |
| Button | **Generate Manufacturing Orders** (shown once Planned, Passed and no semi product short). |
| Result | **Capacity is checked again**; orders are created and the plan is Confirmed. If the deadline has passed, the plan goes back to Draft as Failed. |

<img src="img/plan.jpg" width="720" alt="Batch Plan after Plan">

*Batch Plan after Plan: Feasibility Note and Material Requirement*

### 3. Produce the order

| Step | What to do |
|---|---|
| Menu | **Operations** > **Manufacturing Orders**, open the order (Confirmed). |
| Fill | **Actual Yield**, required when Actual Output Required is on. |
| Button | **Produce All** (or **Produce** once Actual Yield is entered). |
| Result | **Order Done.** Materials are used, output goes to factory stock. A shortage stops it: "Raw material shortage. Produce All cannot continue: …" |

<img src="img/semi-mo.jpg" width="720" alt="Manufacturing Order with Produce All">

*Manufacturing Order with Produce All*

### 4. Pack the goods

| Step | What to do |
|---|---|
| Button | On the Done order: **Open Packaging**. |
| Page | Packaging operation PKG/2026/xxxx in Draft, with a Pack Sizes table. |
| Fill | Packs for each pack size. |
| Button | **Complete**. |
| Result | **State Packaged**, and the **Send to Central Store** window opens. |

> [!WARNING]
> **On staging today:** a Production User gets an Access Error opening a packaging operation ([#2363](https://github.com/businessbrainorg/project-erp/issues/2363)). In the QA run packaging was done as Administrator. If wrappers or cartons are short, Complete says to bring them with a Material Requisition.

<img src="img/mo-done.jpg" width="720" alt="Done order with Open Packaging">

*Done order with Open Packaging*

<img src="img/packaging.jpg" width="720" alt="Packaging operation with Complete">

*Packaging operation with Complete*

### 5. Send to the central store

| Step | What to do |
|---|---|
| Dialog | **Send to Central Store**: Send To (QACS/Stock), quantity to send per product. |
| Button | **Send for Approval** (or **Skip** to send later). |
| Result | **FG Transfer FGT/2026/xxxx, Waiting for Approval.** Stock moves only when the Factory Manager approves. |
| Menu | To send later: **Operations** > **FG Transfers to Central Store** > **New** > **Send for Approval**. |

> [!NOTE]
> The Production User can cancel their own waiting transfer but cannot approve it.

<img src="img/send-window.jpg" width="720" alt="Send to Central Store window">

*Send to Central Store window*

### 6. Material Requisition to the store

| Step | What to do |
|---|---|
| Menu | **Operations** > **Material Requisitions (Store)**, or the button on the Batch Plan. |
| Button | **Submit to Store** (state Waiting Approval). |
| Button | Store side: **Approve** or **Reject**, then **Issue Material**. |
| Button | Factory side: **Confirm Receipt**; leftovers with **Return to Store**. |

> [!NOTE]
> These buttons are taken from the staging form. The store roles were not part of this QA run, so who presses Approve and Issue was not checked.

---

## 🟡 Factory Manager (R12, qa_manager)

Has everything the Production User has, plus approvals: recipes, plans when the manager-confirmation option is on, and transfers to the central store.

```mermaid
flowchart LR
  A["Log in as qa_manager"] --> B["FG Transfers to Central Store"] --> C["Open transfer<br/>Waiting for Approval"] --> D["<b>Approve & Complete Transfer</b>"] --> E["Approved & Transferred"] --> F["<b>Print Challan</b> / <b>Print Gate Pass</b>"]
  C -. "refuse" .-> G["<b>Cancel</b>: goods stay in the factory"]
```

### Approve a recipe

| Step | What to do |
|---|---|
| Login | Log in as `qa_manager`, open **Manufacturing**. |
| Menu | **Products** > **Bills of Materials**, open the recipe with "This recipe is pending approval…". |
| Button | **Approve Recipe**. |
| Result | **Recipe approved**, with Approved By and On filled. It can now be used for planning and production. |

> [!NOTE]
> The Production User does not see Approve Recipe and is refused: "Only a Factory Manager (Manufacturing Administrator) can approve a recipe."

<img src="img/recipe-pending.jpg" width="720" alt="Recipe pending approval">

*Recipe pending approval*

### Plan when manager confirmation is on

| Step | What to do |
|---|---|
| Menu | **Operations** > **Batch Plans**, open the plan. |
| Button | **Plan**, then **Generate Manufacturing Orders**. |

> [!NOTE]
> With Plan Confirmation by Factory Manager on, the Production User's Plan leaves the plan in Draft: "Only a Factory Manager can plan, generate or confirm batch plan …"

### Approve the transfer to the central store

| Step | What to do |
|---|---|
| Menu | **Operations** > **FG Transfers to Central Store**, open the transfer Waiting for Approval. |
| Button | **Approve & Complete Transfer**. |
| Result | **Approved & Transferred.** Packs leave QAF/Finished Goods and arrive in QACS/Stock. |
| Button | **Print Challan** and **Print Gate Pass**. |
| Button | To refuse it: **Cancel**. The goods stay in the factory. |

<img src="img/transfer-waiting.jpg" width="720" alt="Transfer waiting for approval">

*Transfer waiting, with Approve & Complete Transfer*

<img src="img/transfer-approved.jpg" width="720" alt="Approved transfer">

*Approved transfer, with Print Challan and Print Gate Pass*

---

## 🟢 QC Inspector (R13, qa_qc)

Checks finished orders and records Pass or Reject.

```mermaid
flowchart LR
  A["Log in as qa_qc"] --> B["Operations > QC Inspections > <b>New</b><br/>(or <b>QC Inspection</b> on a Done order)"] --> C["Order, Inspected / Accepted /<br/>Rejected qty, Decision"] --> D["<b>Confirm Decision</b>"] --> E["Inspection Confirmed"]
```

| Step | What to do |
|---|---|
| Login | Log in as `qa_qc`, open **Manufacturing**. |
| Menu | **Operations** > **QC Inspections** > **New**, or **QC Inspection** on a Done order. |
| Fill | Manufacturing Order (Done orders only), Inspected, Accepted and Rejected quantities, Decision, Note. |
| Button | **Confirm Decision**. |
| Result | **Inspection Confirmed.** |

> [!WARNING]
> **On staging today:** the Manufacturing Order list in a new inspection is empty for qa_qc, and the role sees most production menus, not only QC Inspections ([#2366](https://github.com/businessbrainorg/project-erp/issues/2366)). No screenshot: the inspection could not be completed on staging.

---

## Document states

The status bar at the top right of each form shows where a document is. These are the states on staging.

| Document | Menu | States, in order | Also |
|---|---|---|---|
| Manufacturing Shortage | Sales > Orders > Manufacturing Shortages | Pending → Demand Created | Covered by Stock, Cancelled |
| Manufacturing Demand | Manufacturing > Operations > Manufacturing Demands | Received → Pending Recipe → Planned → Confirmed → Closed | Cancelled, then Reset |
| Batch Plan | Operations > Batch Plans | Draft → Planned → Confirmed | Cancelled, then Reset to Draft |
| Manufacturing Order | Operations > Manufacturing Orders | Draft → Confirmed → In Progress → To Close → Done | Cancelled |
| Packaging Operation | Done order > Open Packaging | Draft → Packaged | Cancelled |
| FG Transfer | Operations > FG Transfers to Central Store | Draft → Waiting for Approval → Approved & Transferred | Cancelled |
| Material Requisition | Operations > Material Requisitions (Store) | Draft → Waiting Approval → Outstanding → Partially Issued → Completed | Rejected, Cancelled |
| QC Inspection | Operations > QC Inspections | Draft → Confirmed | Cancelled, then Set to Draft |
| Role assignment | Access > Assignments | Active → Ended | |

## Known issues that change these flows

Open in GitHub (businessbrainorg/project-erp) from the QA run of 5 Dec 2026. Until they are fixed, the flows above behave as noted.

| Issue | Severity | Effect on the flow |
|---|---|---|
| [#2367](https://github.com/businessbrainorg/project-erp/issues/2367) | High | A Production User of another company (Akboria Flour Mill) can read every Akboria Limited Batch Plan. |
| [#2363](https://github.com/businessbrainorg/project-erp/issues/2363) | High | A Production User cannot open a packaging operation (Access Error); packaging needs Administrator for now. |
| [#2366](https://github.com/businessbrainorg/project-erp/issues/2366) | Medium | QC Inspector sees most production menus, and a new inspection offers no order to pick. |
| [#2364](https://github.com/businessbrainorg/project-erp/issues/2364) | Medium | Saving a quotation confirms the sales order at once and posts an invoice. |
| [#2368](https://github.com/businessbrainorg/project-erp/issues/2368) | Low | Sales Manager cannot add order lines. |
| [#2369](https://github.com/businessbrainorg/project-erp/issues/2369) | Low | Manufacturing Shortages: search by Sales Order finds nothing for the Sales Manager. |
| [#2360](https://github.com/businessbrainorg/project-erp/issues/2360) | Low | Create RM Requisitions shows on a Confirmed plan with nothing short. |
| [#2361](https://github.com/businessbrainorg/project-erp/issues/2361) | Low | Cartons are counted per packaging operation, not per demand. |
| [#2362](https://github.com/businessbrainorg/project-erp/issues/2362) | Low | Packaging stock moves have no PKG reference. |
| [#2365](https://github.com/businessbrainorg/project-erp/issues/2365) | Low | Safety Stock of a Fast Moving pack is left out of the shortage line. |

---

The same manual as a single HTML page, with the coloured route map, is [index.html](index.html): download it and open it in a browser.
