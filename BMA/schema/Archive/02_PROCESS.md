# Cluster 02 — Process Plan
_Column detail: see **cols_02_PROCESS.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
PROCESS, PROCESS_OPERATION, PROCESS_COMPONENT, PROCESS_OPERATION_WORK_INSTR, PROCESS_FACILITY,
PROCESS_SEQUENCE, PROCESS_SEQUENCE_TYPE, PROCESS_OPERATION_STEP, PROCESS_REQ_RESOURCE,
PROCESS_OPERATION_FACILITY, PROCESS_OPERATION_CHECK_LIST, DATA_COLLECT_TYPE,
PROCESS_DATA_COLLECT, PROCESS_DATA_COLLECT_PLAN, PROCESS_TYPE, PROCESS_CLASS,
OPERATION, OPERATION_COMPONENT, OPERATION_STEP, STEP_CHARACTERISTIC

---

## PROCESS
**Description:** Process Plan header. Stores Process, revision, RevisionStatusID, EffectiveDate, DiscontinueDate.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS]_ | | | | |

**Key FK targets:** FACILITY (OwnerFacility)
**BMA note:** RevisionStatusID=1 (Active) used for Process Plan lookup. EffectiveDate ≤ today; DiscontinueDate IS NULL or > today. Multiple matches → latest EffectiveDate wins.
**RevisionStatusID values:** 0=Design in Progress, 1=Active, 9=Production (project-specific)

---

## PROCESS_OPERATION
**Description:** Operations configured for a Process. Contains sequence, work centre, setup/runtime hours.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_OPERATION — also run Query 7 for routing columns]_ | | | | |

**Key FK targets:** PROCESS, WORK_CENTER, OPERATION
**Open Point:** OP-08 — does PROCESS_OPERATION carry predecessor/successor columns, or is there a separate PROCESS_ROUTING table? Run Query 7 to resolve.

---

## PROCESS_COMPONENT
**Description:** Bills of materials for Processes and Process Operations. ProcessOperationID nullable = order-level BOM.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_COMPONENT]_ | | | | |

**Key FK targets:** PROCESS, PROCESS_OPERATION (nullable), COMPONENT (via ComponentID)
**BMA note:** ProcessOperationID IS NULL = order-level component; NOT NULL = operation-level.

---

## PROCESS_OPERATION_WORK_INSTR
**Description:** Work Instructions linked to a Process Operation. BMA uses plan-embedded WIs only (this table).
One row per WI per operation. WORK_INSTR_REV_BUSINESS_OBJ NOT used in BMA.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_OPERATION_WORK_INSTR]_ | | | | |

**Key FK targets:** PROCESS_OPERATION, WORK_INSTR_REVISION
**BMA note:** Multiple WIs per operation supported.

---

## PROCESS_FACILITY
**Description:** Facility-specific process permissions.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_FACILITY]_ | | | | |

---

## PROCESS_SEQUENCE
**Description:** Dynamic routing of Operations at Plan level — predecessor/successor graph. Source for WIP_OPERATION_SEQUENCE population during explosion.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_SEQUENCE]_ | | | | |

**Note:** This is the Plan-level routing table. WIP_OPERATION_SEQUENCE (01_WIP.md) is the runtime copy created during explosion.

---

## PROCESS_OPERATION_STEP
**Description:** Steps configured for Process Operations.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_OPERATION_STEP]_ | | | | |

---

## PROCESS_REQ_RESOURCE
**Description:** Resource requirements for Process Operations and Steps.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PROCESS_REQ_RESOURCE]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
