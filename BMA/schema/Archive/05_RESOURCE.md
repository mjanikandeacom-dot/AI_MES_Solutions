# Cluster 05 — Resources, Equipment, Work Centres, Facilities, Employees
_Column detail: see **cols_05_RESOURCE.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
RESOURCE_, RESOURCE_CLASS, RESOURCE_GROUP, RESOURCE_TYPE,
EQUIPMENT, EQUIPMENT_CLASS, EQUIPMENT_TYPE,
WORK_CENTER, WORK_CENTER_CLASS, WORK_CENTER_GROUP, WORK_CENTER_REQ_RESOURCE,
FACILITY, FACILITY_ADDRESS,
DEPARTMENT,
EMPLOYEE, EMPLOYEE_FACILITY, EMPLOYEE_ROLE, EMPLOYEE_SKILL, EMPLOYEE_TYPE, EMPLOYEE_WORK_CENTER,
RESOURCE_LABOR, RESOURCE_LABOR_DETAIL,
CERTIFICATION, CERTIFICATION_CLASS,
SKILL, SKILL_EXPERIENCE_LEVEL,
ROLE, DB_WORKSPACE, DB_RESOURCE, DB_ACTIVITY

---

## RESOURCE_
**Description:** Resources used in the system. Parent table of EMPLOYEE and EQUIPMENT.
Has ResourceType column which differentiates Machine from other resource types.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for RESOURCE_]_ | | | | |

**Key FK targets:** RESOURCE_TYPE, RESOURCE_CLASS, WORK_CENTER, FACILITY
**Open Point:** OP-06 — ResourceType integer value for Machine. Run Query 8 (SELECT DISTINCT ResourceType FROM RESOURCE_) to resolve.

---

## EQUIPMENT
**Description:** Equipment within the company. Linked to RESOURCE_ via ResourceID.
Used in BMA auto-dispatch: count of EQUIPMENT linked to WorkCenter via RESOURCE_ where ResourceType = Machine.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for EQUIPMENT]_ | | | | |

**Key FK targets:** RESOURCE_ (via ResourceID or similar), WORK_CENTER, EQUIPMENT_CLASS

---

## WORK_CENTER
**Description:** Work Centres in the system. Linked to RESOURCE_ via WorkCenter key.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for WORK_CENTER]_ | | | | |

**Key FK targets:** FACILITY, DEPARTMENT, WORK_CENTER_CLASS

---

## FACILITY
**Description:** Main structure entity — usually a physical building. FK target for many tables throughout Apriso.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for FACILITY]_ | | | | |

---

## DEPARTMENT
**Description:** Valid Departments — groups of people or part of an organization.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for DEPARTMENT]_ | | | | |

---

## EMPLOYEE
**Description:** Employee information; specialization of RESOURCE_.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for EMPLOYEE]_ | | | | |

**Key FK targets:** RESOURCE_ (Employee IS a Resource), EMPLOYEE_CLASS, EMPLOYEE_TYPE

---

## EMPLOYEE_FACILITY
**Description:** Link between EMPLOYEE and FACILITY with facility-specific attributes (default Facility for BMA).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for EMPLOYEE_FACILITY]_ | | | | |

---

## RESOURCE_LABOR
**Description:** Resource labor — start/end time, employee, resource name/type, status, entity links.
Resource labor can be started for WIP Operations, product/lot, span, state, defect.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for RESOURCE_LABOR]_ | | | | |

---

## RESOURCE_LABOR_DETAIL
**Description:** Reporting against WIP operation, product or lot — employee, time of reporting, quantity.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for RESOURCE_LABOR_DETAIL]_ | | | | |

---

## RESOURCE_TYPE
**Description:** List of resource types (do not modify). Contains Machine type used in BMA auto-dispatch logic.
**Open Point:** OP-06 — integer value for Machine type. Run: SELECT * FROM RESOURCE_TYPE ORDER BY 1.

| Value | Description |
|---|---|
| _[run Query 8]_ | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
