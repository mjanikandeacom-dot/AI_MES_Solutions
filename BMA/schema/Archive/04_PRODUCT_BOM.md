# Cluster 04 — Product & BOM
_Column detail: see **cols_04_PRODUCT_BOM.md** (auto-generated)._

_Populate column sections by running Query 2 and Query 3 from apriso_schema_extract_queries.sql_
_Status: INDEX only — columns TBD_

## Tables in this cluster
PRODUCT, PRODUCT_FACILITY, PRODUCT_PROCESS, PRODUCT_PROCESS_FACILITY,
PRODUCT_COMPONENT, PRODUCT_GROUP, PRODUCT_HOLD, PRODUCT_UOM, PRODUCT_UOM_CONVERSION,
COMPONENT, COMPONENT_ISSUE_TYPE, COMPONENT_USAGE_TYPE, COMPONENT_SUBSTITUTE,
UOM, UOM_CONVERSION, RECIPE, RECIPE_COMPONENT, RECIPE_STATUS

---

## PRODUCT
**Description:** All valid products for a Company.
BMA: LotTrackingCode=4 (Lot-tracked), LotTrackingCode=0 (Bulk). Serial tracking NOT used in BMA.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PRODUCT]_ | | | | |

**Key FK targets:** UOM
**BMA note:** LotTrackingCode drives whether LotNo is populated in WIP_CONTENT_DETAIL and consumption records.

---

## PRODUCT_PROCESS
**Description:** Product to Process Plan mapping. Facility=NULL = global (applies to all facilities).
Facility-specific match takes precedence over global in BMA.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for PRODUCT_PROCESS]_ | | | | |

**Key FK targets:** PRODUCT, PROCESS, FACILITY (nullable)
**BMA note:** PROCESS_FACILITY has no ProductID — PRODUCT_PROCESS is the correct mapping table.

---

## COMPONENT
**Description:** Base Component information shared by PRODUCT_COMPONENT, WIP_COMPONENT, PROCESS_COMPONENT, RECIPE_COMPONENT, RESOURCE_COMPONENT.
Contains Quantity, UOMCode, IssueType, UsageType, Facility, Warehouse, WarehouseLocationID, StdScrapPercent.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for COMPONENT]_ | | | | |

**Key FK targets:** PRODUCT (via ComponentProductID), UOM, WAREHOUSE, WAREHOUSE_LOCATION

---

## COMPONENT_ISSUE_TYPE
**Description:** Types of Component Issues: 1=Consume (manual actual), 2=Produce, 3=Backflush (auto at production report).
**BMA note:** IssueType=3 (Backflush) must be inserted as one-time setup — it does not exist in standard Apriso.

| Value | Description | BMA note |
|---|---|---|
| 1 | Consume | Manual actual consumption |
| 2 | Produce | Outbound direction |
| 3 | Backflush | Auto-calculated at production reporting — NEW, must be inserted |

---

## COMPONENT_USAGE_TYPE
**Description:** Use type of component in BOM.

| Value | Description | Scaling |
|---|---|---|
| 1 | Regular | Proportional to order qty |
| 2 | Active Ingredient | Proportional |
| 3 | Compensating Ingredient | Proportional |
| 4 | Non-Compensating Ingredient | Proportional |
| 5 | Constant Ingredient | Fixed — does NOT scale |
| 6 | Variable By-Product | Output direction |
| 7 | Constant By-Product | Output direction |
| 8 | Variable Co-Product | Output direction |
| 9 | Constant Co-Product | Output direction |
| 10 | Incidental | Proportional |

**BMA note:** UsageType=5 (Constant): quantity NOT scaled. All other UsageTypes: Required Qty = (OrderQty ÷ Plan base qty) × COMPONENT.Quantity × (1 + StdScrapPercent/100).

---

## UOM
**Description:** Standard UOM codes.
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for UOM]_ | | | | |

---

## UOM_CONVERSION
**Description:** Conversion factor between UOM codes (not product-specific).
**Primary Key:** _[run Query 3]_

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| _[run Query 2 for UOM_CONVERSION]_ | | | | |

---
_Populate remaining tables in this cluster from Query 2 results and paste below._
