# Cluster 07 — Lookup / Enumeration Tables
_Column detail: see **cols_07_LOOKUP.md** (auto-generated)._

_These tables contain platform-delivered integer codes. Do NOT reproduce the full value list in a DDS._
_Reference the table name only in body text. Exception: project-added values (e.g. COMPONENT_ISSUE_TYPE row 3) must be noted._
_Populate by running Query 8 from apriso_schema_extract_queries.sql_
_Status: PARTIALLY populated — BMA-confirmed values filled; run Query 8 for remainder_

---

## WIP_ORDER_STATUS
**Description:** Valid statuses for WIP orders. Do not modify.
**Open Point:** OP-01 — integer values for New and Started. Run Query 8.

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM WIP_ORDER_STATUS ORDER BY 1]_ | |

---

## WIP_OPERATION_STATUS
**Description:** Valid operation statuses. Status flow: New → Dispatched → Started → Completed. Can be Cancelled.
**Open Point:** OP-02 — integer values for New and Dispatched. Run Query 8.

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM WIP_OPERATION_STATUS ORDER BY 1]_ | |

---

## PROCESS.RevisionStatusID values
**Description:** Revision status of a Process Plan. Used in Process Plan version selection during explosion.

| Value | Description | BMA use |
|---|---|---|
| 0 | Design in Progress | Skip |
| 1 | Active | ← Use this for Process Plan lookup |
| 9 | Production | Project-specific (added 2024) |

---

## RESOURCE_TYPE
**Description:** System-defined resource types. Do not modify.
**Open Point:** OP-06 — integer value for Machine (used in PROC.60 auto-dispatch count).

| Value | Description |
|---|---|
| _[run Query 8: SELECT DISTINCT ResourceType FROM RESOURCE_ ORDER BY 1; or SELECT * FROM RESOURCE_TYPE]_ | |

---

## INSPECTION_DETERMINATION.Status (Active/Released)
**Open Point:** OP-05 — integer value for Active or Released status.

| Value | Description |
|---|---|
| _[run Query 8: SELECT DISTINCT Status FROM INSPECTION_DETERMINATION ORDER BY 1]_ | |

---

## WIP_CONTENT_STATUS
**Description:** All possible WIP content statuses.

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM WIP_CONTENT_STATUS ORDER BY 1]_ | |

**BMA note:** WipContentStatus=1 used for all Setup Tab consumption.

---

## WIP_CONTENT_CLASS
**Description:** WIP content classes (user-modifiable).

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM WIP_CONTENT_CLASS ORDER BY 1]_ | |

**BMA note:** WipContentClass=1 used for all Setup Tab consumption.

---

## DISPOSITION_STATUS
**Description:** System statuses of the Disposition. Do not modify.
**BMA note:** 9=New, 11=Started, 14=Completed (CONFIRM against actual values from Query 8).

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM DISPOSITION_STATUS ORDER BY 1]_ | |

---

## DISPOSITION_LINE_STATUS
**Description:** System statuses of the Disposition Line.

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM DISPOSITION_LINE_STATUS ORDER BY 1]_ | |

---

## DISPATCH_SEQUENCE_TYPE
**Description:** Valid types of DISPATCH_SEQUENCE. Do not modify.

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM DISPATCH_SEQUENCE_TYPE ORDER BY 1]_ | |

---

## WIP_ORDER_TYPE
**Description:** WIP order types (extendable list).

| Value | Description |
|---|---|
| _[run Query 8: SELECT * FROM WIP_ORDER_TYPE ORDER BY 1]_ | |

---

## COMPONENT_ISSUE_TYPE
**Description:** Types of Component Issues. **BMA adds IssueType=3 as one-time setup.**

| Value | Description | BMA |
|---|---|---|
| 1 | Consume | Standard — manual actual |
| 2 | Produce | Standard — outbound |
| 3 | Backflush | **NEW — must be inserted before BMA go-live** |

---

## COMPONENT_USAGE_TYPE
**Description:** Use type of component in BOM.

| Value | Description | Scaling |
|---|---|---|
| 1 | Regular | Proportional |
| 2 | Active Ingredient | Proportional |
| 3 | Compensating Ingredient | Proportional |
| 4 | Non-Compensating Ingredient | Proportional |
| 5 | Constant Ingredient | Fixed — does NOT scale |
| 6 | Variable By-Product | Output |
| 7 | Constant By-Product | Output |
| 8 | Variable Co-Product | Output |
| 9 | Constant Co-Product | Output |
| 10 | Incidental | Proportional |

---
_Add additional lookup tables below as needed._
