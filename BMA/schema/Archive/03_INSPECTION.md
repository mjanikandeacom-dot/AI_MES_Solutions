# Cluster 03 — Inspection & Dispositions
_Column detail: see **cols_03_INSPECTION.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
INSPECTION_DETERMINATION, INSPECTION_LINE, INSPECTION_CHARACTERISTIC, INSPECTION_CHARACTERISTIC_ATTR,
INSPECTION_CHARACTERISTIC_RSN, INSPECTION_DET_CHARACTERISTIC, INSPECTION_DET_CHAR_ATTR,
INSPECTION_DET_INSPECTION_PLAN, INSPECTION_PLAN, INSPECTION_PLAN_CLASS, INSPECTION_PLAN_GROUP,
INSPECTION_PLAN_RESOURCE, INSPECTION_PLAN_SCHEDULE,
DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST, DISPOSITION_TEST_ATTRIBUTE, DISPOSITION_TEST_SAMPLE,
DISPOSITION_STATUS, DISPOSITION_LINE_STATUS, DISPOSITION_TEST_STATUS, DISPOSITION_USER_STATUS,
DISPOSITION_USER_STATUS_TRAN, DISPOSITION_CONTENT, DISPOSITION_TYPE, DISPOSITION_CLASS,
DISPOSITION_SEVERITY, DISPOSITION_STATUS_CONFIG, RECORDING_TYPE

---

## INSPECTION_DETERMINATION
**Description:** Determines which set of quality tests to perform on a product at a Facility/WorkCenter.
ProductID IS NULL = applies to all products at that Facility/WorkCenter (BMA standard).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for INSPECTION_DETERMINATION]_ | | | | |

**Key FK targets:** FACILITY, WORK_CENTER, PRODUCT (nullable)
**Open Point:** OP-05 — Status Active/Released integer value. Run Query 8 to resolve.
**BMA note:** BMA uses Standalone Inspection Plan path only. PROCESS_DATA_COLLECT NOT used.

---

## INSPECTION_LINE
**Description:** Inspection Line configuration — links a determination to characteristics via an Inspection Plan.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for INSPECTION_LINE]_ | | | | |

**Key FK targets:** INSPECTION_DETERMINATION or INSPECTION_PLAN, WORK_CENTER

---

## INSPECTION_CHARACTERISTIC
**Description:** Inspection Characteristic configuration. Stores TargetValue, UpperSpecificationLimit, LowerSpecificationLimit, UomCode, RecordingType.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for INSPECTION_CHARACTERISTIC]_ | | | | |

**Key FK targets:** INSPECTION_LINE, CHARACTERISTIC (via CharacteristicRevisionID)

---

## INSPECTION_CHARACTERISTIC_ATTR
**Description:** Inspection characteristic attributes (for Attribute-type characteristics). Used in POC040 Setup Tab dropdown.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for INSPECTION_CHARACTERISTIC_ATTR]_ | | | | |

---

## INSPECTION_PLAN
**Description:** Inspection Plan configuration — reusable collection of inspection lines.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for INSPECTION_PLAN]_ | | | | |

---

## DISPOSITION
**Description:** Master information about Quality Inspections (Dispositions) to be performed on a product quantity.
Created during PO explosion (SUBP.55). Contains status lifecycle: 9=New, 11=Started, 14=Completed (BMA).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION — this resolves OP-04 partially]_ | | | | |

**Key FK targets:** WIP_OPERATION, WORK_CENTER, PRODUCT, FACILITY
**Open Point:** OP-04 — DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST column schemas needed. Run Query 2.

---

## DISPOSITION_LINE
**Description:** Quality tests to be performed on a Disposition lot. One row per test characteristic.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION_LINE — this resolves OP-04 partially]_ | | | | |

**Key FK targets:** DISPOSITION, INSPECTION_LINE (or INSPECTION_CHARACTERISTIC)

---

## DISPOSITION_TEST
**Description:** Complete specification of a test. Stores actual test results: TestValue (decimal for Variable), TestAttribute (nvarchar for Attribute).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION_TEST — this resolves OP-04]_ | | | | |

**Key FK targets:** DISPOSITION_LINE, CHARACTERISTIC_REVISION
**BMA note:** TestValue for Variable characteristics; TestAttribute for Attribute characteristics. CharacteristicType drives UI input type.

---

## DISPOSITION_TEST_SAMPLE
**Description:** Actual test values for a single sample.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION_TEST_SAMPLE]_ | | | | |

---

## DISPOSITION_STATUS
**Description:** All system statuses of the Disposition. Do not modify.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION_STATUS]_ | | | | |

---

## DISPOSITION_LINE_STATUS
**Description:** All system statuses of the Disposition Line.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION_LINE_STATUS]_ | | | | |

---

## DISPOSITION_TEST_STATUS
**Description:** All system statuses of Disposition Test and Disposition Test Sample.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DISPOSITION_TEST_STATUS]_ | | | | |

---

## RECORDING_TYPE
**Description:** Types of test results recording for Disposition Test.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for RECORDING_TYPE]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
