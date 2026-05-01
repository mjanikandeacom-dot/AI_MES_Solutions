# Cluster 10 — Quality
_Column detail: see **cols_10_QUALITY.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
CHARACTERISTIC, CHARACTERISTIC_REVISION, CHARACTERISTIC_TYPE, CHARACTERISTIC_CLASS,
CHARACTERISTIC_REV_ATTRIBUTE, CHARACTERISTIC_SEVERITY,
QUALITY_DEFECT, QUALITY_DEFECT_STATUS, QUALITY_DEFECT_TYPE, QUALITY_DEFECT_STATUS_HISTORY,
QUALITY_DEFECT_VISUAL, QUALITY_DEFECT_VISUAL_DETAIL, QUALITY_GATE, QUALITY_GATE_SEQUENCE,
SPC_CHART, SPC_CHART_ALERT_RULE, SPC_CHART_DATA, SPC_CHART_CALCULATION,
SPECIFICATION, SPECIFICATION_CHARACTERISTIC, SPECIFICATION_FACILITY,
SAMPLE, SAMPLE_PLAN, SAMPLE_RULE, SAMPLING_PROCEDURE, SAMPLING_SCHEME,
CAPA, CAPA_FLOW, CAPA_STEP, CAPA_STATUS, CAPA_SEVERITY,
CONTAINMENT, CONTAINMENT_STATUS,
DEFECT_SEVERITY,
PRODUCT_CHARACTERISTIC

---

## CHARACTERISTIC
**Description:** Available Characteristics for quality tracking or custom entity attributes.
CharacteristicType drives input type in BMA POC040 Setup Tab (Variable=numeric, Attribute=dropdown).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for CHARACTERISTIC]_ | | | | |

---

## CHARACTERISTIC_REVISION
**Description:** Versioned revisions of Characteristics for quality tracking or custom attributes.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for CHARACTERISTIC_REVISION]_ | | | | |

---

## QUALITY_DEFECT
**Description:** Main table for Quality Defects with references to entities against which the defect was created.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for QUALITY_DEFECT]_ | | | | |

---

## SPC_CHART
**Description:** SPC chart configuration for a particular characteristic and process. May link to Machine Integrator.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for SPC_CHART]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
