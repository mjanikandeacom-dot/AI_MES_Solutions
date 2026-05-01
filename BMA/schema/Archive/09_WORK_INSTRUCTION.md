# Cluster 09 — Work Instructions
_Column detail: see **cols_09_WORK_INSTRUCTION.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
WORK_INSTRUCTION, WORK_INSTRUCTION_CLASS,
WORK_INSTR_REVISION, WORK_INSTR_REVISION_DOCUMENT, WORK_INSTR_REVISION_PARAMS,
WORK_INSTR_REV_BUSINESS_OBJ,
WORK_INSTR_WORK_INSTR,
PROCESS_OPERATION_WORK_INSTR (→ also in 02_PROCESS.md),
WIP_OPERATION_WORK_INSTR (→ also in 01_WIP.md),
DOCUMENT, DOCUMENT_CLASS, DOCUMENT_STATUS, DOCUMENT_TRANSLATION, DOCUMENT_FORMAT

---

## WORK_INSTRUCTION
**Description:** Work Instruction definition (master record).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WORK_INSTRUCTION]_ | | | | |

---

## WORK_INSTR_REVISION
**Description:** Revisions of Work Instructions. This is the versioned entity linked from PROCESS_OPERATION_WORK_INSTR and WIP_OPERATION_WORK_INSTR.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WORK_INSTR_REVISION]_ | | | | |

**Key FK targets:** WORK_INSTRUCTION

---

## WORK_INSTR_REV_BUSINESS_OBJ
**Description:** FlexParts used in Work Instruction revision (standalone context — WORK_INSTR_REV_BUSINESS_OBJ).
**BMA note:** NOT used in BMA. BMA uses plan-embedded WIs via PROCESS_OPERATION_WORK_INSTR only.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WORK_INSTR_REV_BUSINESS_OBJ]_ | | | | |

---

## DOCUMENT
**Description:** Documents defined in Apriso displayed as part of a Process.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DOCUMENT]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
