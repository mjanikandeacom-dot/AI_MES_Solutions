# Cluster 01 — WIP Execution
_Column detail: see **cols_01_WIP.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
WIP_ORDER, WIP_OPERATION, WIP_OPERATION_SEQUENCE, WIP_ORDER_LOT, WIP_OPERATION_WORK_INSTR,
WIP_OPERATION_STEP, WIP_OPERATION_STEP_WORK_INSTR, WIP_OPERATION_STEP_CHAR, WIP_OPERATION_STEP_HISTORY,
WIP_OPERATION_HOLD, WIP_OPERATION_STATUS (→ see 07_LOOKUP.md), WIP_ORDER_STATUS (→ see 07_LOOKUP.md),
WIP_COMPONENT, WIP_CONTENT, WIP_CONTENT_DETAIL, WIP_CONTENT_STATUS, WIP_CONTENT_CLASS,
WIP_CONTENT_HOLD, WIP_ORDER_HOLD, WIP_ORDER_TYPE, WIP_ORDER_LOT, WIP_ORDER_SERIAL_NO,
WIP_REQ_RESOURCE, WIP_DATA_COLLECT, WIP_DATA_COLLECT_PLAN, WIP_DATA_COLLECT_READING,
WIP_SERIAL_NO, WIP_SERIAL_NO_STATUS, WIP_STEP_CONTENT, CHECK_LIST, CHECK_LIST_HISTORY,
CHECK_POINT, CHECK_POINT_HISTORY, GENEALOGY, GENEALOGY_DETAIL, DISPATCH_SEQUENCE,
NOTE, PROGRESS_STATUS, PROGRESS_STATUS_CLASS, PROGRESS_TRANSITION_RULES,
TASK, TASK_MATERIAL_USE, TASK_RESOURCE_USE, TASK_STEP, WORK_FLOW_STATUS

---

## WIP_ORDER
**Description:** WIP Order header — contains execution order data on assignment to Process/Recipe/SOP, Resource, product, status.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_ORDER]_ | | | | |

**Key FK targets:** PRODUCT, FACILITY, WIP_ORDER_STATUS, PROCESS

---

## WIP_OPERATION
**Description:** WIP Operations linked to WIP Orders. Contains routing, status, process, scheduled dates.
One row per operation per order.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_OPERATION]_ | | | | |

**Key FK targets:** WIP_ORDER, WORK_CENTER, WIP_OPERATION_STATUS, PROCESS, PROCESS_OPERATION
**Note (BMA):** PreviousSequenceNo IS NULL identifies the first operation at runtime. NextSequenceNo IS NULL identifies the last.

---

## WIP_OPERATION_SEQUENCE
**Description:** ★ Routing graph — stores predecessor/successor pairs for operations within a WIP Order.
Supports linear, parallel, fan-out, and overlap/partial-completion routing.
This is the table that controls which operations are eligible to start.
**Primary Key:** _[run Query 3 / Query 6 from extraction file]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 6 for WIP_OPERATION_SEQUENCE — this resolves OP-07]_ | | | | |

**Key FK targets:** WIP_OPERATION
**Open Point:** OP-07 — schema needed before PROC.51.25 can be written into the PO Download DDS.

---

## WIP_ORDER_LOT
**Description:** Links all lot numbers to a WIP order. PrimaryLotNo=1 for original lot; 0 for child lots.
**Primary Key:** WipOrderNo, WipOrderType, LotNo, ProductID (composite)

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_ORDER_LOT]_ | | | | |

**Key FK targets:** WIP_ORDER, PRODUCT

---

## WIP_OPERATION_WORK_INSTR
**Description:** Work Instructions linked to a WIP Operation. One row per WI per operation.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_OPERATION_WORK_INSTR]_ | | | | |

**Key FK targets:** WIP_OPERATION, WORK_INSTR_REVISION

---

## WIP_OPERATION_STEP
**Description:** Steps of a WIP Operation. Created by Explosion type 3 or when Work Instructions are overwritten (Explosion types 1 and 2).
BMA uses WIP_OPERATION_STEP for Setup (ProgressStatus=In Progress) and Running (not started) steps created on Operation Start.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_OPERATION_STEP]_ | | | | |

**Key FK targets:** WIP_OPERATION
**Note (BMA):** ProgressStatus drives Setup Tab editability. See BMA_CLAUDE.md for step lifecycle.

---

## WIP_COMPONENT
**Description:** Links Components to WIP Components (per WIP Order, WIP Operation, or WIP Operation Step).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_COMPONENT — this resolves OP-03]_ | | | | |

**Key FK targets:** WIP_ORDER or WIP_OPERATION, COMPONENT
**Open Point:** OP-03 — exact column mapping (write target for PROC.53.30) TBD.

---

## WIP_CONTENT
**Description:** Used to produce quantities for the final product and to consume Components for the WIP Order. Header record for each consumption/production event.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_CONTENT]_ | | | | |

**Key FK targets:** WIP_ORDER or WIP_OPERATION, REASON_CODE
**Note (BMA):** WipContentClass=1, WipContentStatus=1, ReasonCode='SETUP' for Setup Tab consumption.

---

## WIP_CONTENT_DETAIL
**Description:** Detailed WIP content: products, lots, quantities. Extension of WIP_CONTENT.
LotNo=NULL for Bulk products; populated for Lot-tracked products.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_CONTENT_DETAIL]_ | | | | |

**Key FK targets:** WIP_CONTENT, PRODUCT, LOT_NO

---

## WIP_ORDER_HOLD
**Description:** List of reason codes holding a WIP Order.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_ORDER_HOLD]_ | | | | |

---

## WIP_OPERATION_HOLD
**Description:** Reason codes holding a WIP Operation. Includes HoldBeforeRelease reason code set during explosion.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_OPERATION_HOLD]_ | | | | |

---

## WIP_REQ_RESOURCE
**Description:** Resource classes, names, Roles, and Skills authorised to work on an Operation. Populated by Explosion.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WIP_REQ_RESOURCE]_ | | | | |

---

## DISPATCH_SEQUENCE
**Description:** Additional constraints for dispatching orders, WIP Orders, Operations, and tasks not described in WIP_OPERATION_SEQUENCE.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPATCH_SEQUENCE]_ | | | | |

---

## PROGRESS_STATUS
**Description:** Various prime and custom progress statuses used in WIP Orders, Work Instructions, Change Management.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROGRESS_STATUS]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
