# Cluster 08 — System & Configuration
_Column detail: see **cols_08_SYSTEM.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
SYSTEM_PARAMETER, SYSTEM_PARAMETER_VALUE, SYSTEM_PARAMETER_STAGING_SET, SYSTEM_PARAMETER_STAGING_SET_VALUE,
UNIT_CHARACTERISTIC, UNIT_CHARACTERISTIC_D,
REASON_CODE, REASON_CODE_GROUP, REASON_TYPE, REASON_CLASS,
SEQUENCE_,
ROLE, PRIVILEGE,
CLASSIFICATION, CLASSIFICATION_GRADE, CLASSIFICATION_ITEM,
CUSTOM_ATTRIBUTE, CUSTOM_ATTRIBUTE_VALUE

---

## SYSTEM_PARAMETER
**Description:** System parameter definition (name, description, data type, default value, scope).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for SYSTEM_PARAMETER]_ | | | | |

---

## SYSTEM_PARAMETER_VALUE
**Description:** Runtime values of system parameters. Facility column enables per-facility scope (NULL = global).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for SYSTEM_PARAMETER_VALUE]_ | | | | |

**Key FK targets:** SYSTEM_PARAMETER, FACILITY (nullable)

**BMA system parameters:**

| Parameter | Scope | Valid Values |
|---|---|---|
| ASP_BMA_ERP_ENDPOINT_URL | Global | REST endpoint URL |
| ASP_BMA_ERP_AUTH_TYPE | Global | Basic / BearerToken / ApiKey |
| ASP_BMA_ERP_AUTH_TOKEN | Global | Credential (encrypted) |
| ASP_BMA_EXPLOSION_MODE | Per-Facility | ProcessPlan / Decoupled |
| ASP_BMA_LOT_NUMBER_RULE | Per-Facility | Apriso numbering rule name |

---

## UNIT_CHARACTERISTIC
**Description:** Links a Characteristic to a UNIT entity, enabling custom attributes on Facility, WC, Resource, Equipment, etc.
This is the PREFERRED mechanism for config attributes on UnitID entities (preferred over AT_ tables).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for UNIT_CHARACTERISTIC]_ | | | | |

**Key FK targets:** UNIT (links to specific entity via UnitID), CHARACTERISTIC_REVISION

---

## REASON_CODE
**Description:** Reason Codes used in the system. BMA uses SETUP and REFILL.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for REASON_CODE]_ | | | | |

**BMA reason codes:**
- SETUP — used for all Setup Tab consumption (WIP_CONTENT.ReasonCode)
- REFILL — used for ad-hoc component additions (WIP_CONTENT.ReasonCode)

---

## SEQUENCE_
**Description:** Sequences used in Apriso. Defined by name and facility with prefix, suffix, next, min, max, increment, format, cache size.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for SEQUENCE_]_ | | | | |

**BMA note:** ASP_BMA_LOT_NUMBER_RULE references a SEQUENCE_ name for lot number generation.

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
