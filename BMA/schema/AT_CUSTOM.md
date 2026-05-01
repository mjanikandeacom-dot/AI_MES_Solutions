# AT_ Custom Tables — Project Extensions
_This file covers project-specific AT_ custom tables created during implementation._
_Standard Apriso platform AT_ tables (AT_WIP_CONTENT, AT_WIP_ORDER, etc.) are documented in their respective cluster files._
_Status: Pre-populated with BMA confirmed extensions_

---

## BMA — Batch Manufacturing Accelerator

### ADET_ProductProcessPlan (Advanced Determination)
**Project:** BMA
**Type:** Advanced Determination (not AT_ table)
**Description:** Evaluated at Process Order download time (Process Plan mode only) to resolve which active Process Plan applies to a given product, revision, and facility combination. Returns a ProcessID that is used to drive the explosion in SUBP.30.
**Used in DDS:** ERP.IN.01 -- TEST.30.A
**Configured in:** Determinations screen -- DELMIA Apriso Desktop client

**Inputs:**

| Input | Source |
|-------|--------|
| Facility | {ProcessOrders/ProcessOrder/Header/Facility} |
| ProductNo | {ProcessOrders/ProcessOrder/Header/Product} |
| ProductRevision | {ProcessOrders/ProcessOrder/Header/ProductRevision} |

**Outputs:**

| Output | Description |
|--------|-------------|
| ProcessID | The ID of the active Process Plan applicable to the input combination. NULL if no matching plan is found (triggers error at TEST.30.A). |

**Configuration rules:**
- Must be configured for every product/revision/facility combination that will be received in Process Plan mode before go-live.
- If the determination returns no ProcessID, the system returns error: "No active Process Plan was found for product {Product} at facility {Facility}. Process order {OrderNo} was not processed."

---

### AT_WIP_COMPONENT_TEMP
**Project:** BMA
**Description:** Staging table for two-phase setup component consumption. Holds component data between Consume click and Complete Setup (when ERP Goods Issue is sent).
**Primary Key:** _[TBD — proposed extension, review required]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[columns TBD — insert after design approval]_ | | | | |

**Inbound FK (tables that reference this):** _[none yet]_
**Related standard tables:** WIP_COMPONENT, WIP_CONTENT

---

### AD_POC040_TABS_CFG (Advanced Determination)
**Project:** BMA
**Type:** Advanced Determination (not AT_ table)
**Description:** Controls tab visibility on POC040 Process Order Console. Evaluated on PROC.10 screen load.
**Max name length:** 25 chars
**Returns:** Tab visibility flags per Work Centre configuration

---

### AD_WC_TABS_CFG (Advanced Determination)
**Project:** BMA
**Type:** Advanced Determination (not AT_ table)
**Description:** Work centre tab configuration determination for POC040 Setup Tab visibility.

---

_Add further BMA or project-specific AT_ tables below as they are confirmed._

---

## How to document a new AT_ table

```markdown
### AT_[TABLE_NAME]
**Project:** [project code]
**Description:** [what this table does and why it exists]
**Primary Key:** [column names]
**Related standard table:** [the Apriso table this mirrors or extends]

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| [col] | [type] | YES/NO | ✓ | [description] |
```

**Rules:**
- AT_ tables must mirror a related standard Apriso table name where possible (e.g. AT_WIP_OPERATION_SETUP mirrors WIP_OPERATION)
- Never add custom columns to standard Apriso tables -- use AT_ or UNIT_CHARACTERISTIC instead
- Always include in DDS Data Model section using same format as standard entities
