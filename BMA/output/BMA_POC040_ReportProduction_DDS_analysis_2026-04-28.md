# DDS Analysis — Batch Manufacturing Accelerator – Process Order Console – Report Production block

**Date:** 2026-04-28
**Analyst:** Claude (dds-analysis skill)
**Module type:** Production & Reconciliation (operator-facing)
**Client:** BMA (Batch Manufacturing Accelerator)
**Schema version:** Apriso 2025
**Source DDS:** `Batch Manufacturing Accelerator - DDS - PRD - Process Order Console - 0.2.md` (last modified 2026-04-28; converted from `0.2.docx` last modified 2026-04-20)

**Scope of this analysis:** The Report Production block only. This includes:

- POC040 header — Batch dropdown (active-lot context)
- POC040.10 / POC050.01 — Report Production popup
- SUBP.50 — Report Production (orchestrator)
- SUBP.51 — Validate Report Production
- SUBP.52 — Record Production at Op N
- SUBP.53 — Allocate Quantity to Op N+1
- SUBP.54 — Send ERP Outbound Messages

Upstream dependencies considered: SUBP.07 (`BATCH_SPLITTING_MODE` session value), Setup Tab DDS (Setup-step completion gate), Components Tab DDS (consumption recording semantics).

---

## 1. Document Inventory (Report Production block only)

| Section | Type | Status |
|---|---|---|
| POC040 Header → Batch dropdown | Screen element | Present |
| POC050.01 / POC040.10 | Popup | Present, content table complete |
| SUBP.50 | Orchestrator | Present, 4 child calls + 1 test (TEST.50.A) |
| SUBP.51 | Validation | Present, 3 tests (C, D, E) — A and B not present in numbering |
| SUBP.52 | Op N production write | Present, 3 procs + 1 test |
| SUBP.53 | Op N+1 allocation | Present, 3 procs + 2 tests, splits by Mode 1/2/3 |
| SUBP.54 | ERP outbound | Present, 3 procs + 2 tests |

**Tables touched by this block:**
WIP_ORDER, WIP_OPERATION, WIP_OPERATION_SEQUENCE, WIP_ORDER_LOT, WIP_CONTENT, WIP_CONTENT_DETAIL, WIP_LOT_NO_STATUS, WIP_LOT_NO_STATUS_HISTORY, WIP_COMPONENT, COMPONENT, PRODUCT, PRODUCT_UOM, GENEALOGY, GENEALOGY_DETAIL, LOT_NO, SEQUENCE, REASON_CODE, NOTE, WAREHOUSE, LITE_LABOR, TRANSACTION_HISTORY_WIP

**Business components referenced:**
UpdateWipContent, ReportProduct_v3, UpdateWipLotNoStatus, AddGenealogy_v2, CreateLotNumber, ConvertUOM

**ERP outbound interfaces referenced:**
ERP.OUT.10 (Operation Confirmation), ERP.OUT.30 (Goods Issue), ERP.OUT.40 (Goods Receipt) — all with separate `Batch Manufacturing Accelerator – DDS – INT – …` interface DDSes

---

## 2. Data Model Analysis

### Standard Apriso tables — all validated against Apriso 2025 schema

| Table | Status | Columns referenced | Notes |
|---|---|---|---|
| `WIP_ORDER` | Validated | WipOrderNo, WipOrderType, ProductID, OrderQuantity, CompletedQuantity, UomCode, ReleasedFacility, ProgressStatus, WorkOrderStatus | All exist; see ProgressStatus usage warning below |
| `WIP_ORDER_LOT` | Validated | WipOrderNo, WipOrderType, LotNo, ProductID, OrderQuantity, PrimaryLotNo | All exist |
| `WIP_OPERATION` | Validated | WipOrderNo, WipOrderType, OprSequenceNo, WorkCenter, OperationStatus, ProgressStatus, ActualDurationSeconds | All exist |
| `WIP_OPERATION_SEQUENCE` | Validated | WipOrderNo, WipOrderType, OprSequenceNo, SequenceType, DestinationOprSequenceNo | All exist |
| `WIP_CONTENT` | Validated | ID, WipOrderNo, WipOrderType, OprSequenceNo, ProductID, WipContentStatus, WipContentClass, ReasonCode, UomCode, WipComponentID, QuantityAllocated, TotalProcessed, OutputBalance, NoteID | All exist |
| `WIP_CONTENT_DETAIL` | Validated | WipContentID, ProductID, LotNo, UOMCode, TotalProcessed, OutputBalance, InputBalance, Active | All exist. **[USAGE WARNING]** Schema casing is `UOMCode`; rest of DDS uses `UomCode`. Inconsistent within the document. |
| `WIP_LOT_NO_STATUS` | Validated | WipOrderNo, WipOrderType, OprSequenceNo, StepSequenceNo, LotNo, ProductID, ProgressStatus | All exist. UK confirmed: (WipOrderNo, WipOrderType, OprSequenceNo, **StepSequenceNo**, ProductID, LotNo). DDS correctly scopes operation-level rows by `StepSequenceNo IS NULL`. |
| `WIP_LOT_NO_STATUS_HISTORY` | Validated | (referenced in PROC.52.20 Step 5) | Schema columns include FromProgressStatusName, ToProgressStatusName, FromProgressStatusClassName, ToProgressStatusClassName, ChangedOn, ChangedBy, EmployeeNo, DurationInSeconds. DDS does not specify the column values — see **[FORMAT GAP]** below. |
| `WIP_COMPONENT` | Validated | ID, WipOrderNo, WipOrderType, OprSequenceNo, ComponentID, IssuedQuantity, UOMCode | All exist |
| `COMPONENT` | Validated | ProductID | Standard linkage |
| `PRODUCT` | Validated | ID, ProductNo, ProductRevision, DefaultUomCode, LotTrackingCode | All exist |
| `PRODUCT_UOM` | Validated | (UOM conversion lookup) | Referenced as fallback to ConvertUOM BC |
| `GENEALOGY` | Validated | ID, ParentProductID, ParentLotNo, ProductID, LotNo, Quantity, UomCode, Active | All exist |
| `GENEALOGY_DETAIL` | Validated | GenealogyID, Quantity, UomCode, WipOrderNo, WipOrderType, OprSequenceNo, WorkCenter, ReasonCode, WipComponentID | All exist |
| `LOT_NO` | Validated | LotNo, ProductID, Active | All exist |
| `SEQUENCE` | Validated | (used for LOT_NO sequence) | Standard usage |
| `REASON_CODE` | Validated | ReasonCode, ReasonType | All exist (popup uses ReasonType = 13 — Scrap) |
| `NOTE` | Validated | (referenced via NoteID FK on WIP_CONTENT) | All exist |
| `WAREHOUSE` | Validated | Facility, WarehouseType, **SAPWarehouse** | `SAPWarehouse` is consistent with both BMA interface DDSes (ERP.OUT.30 v0.1, ERP.OUT.40 v0.1) which both source `WIP_ORDER.ReleasedFacility > WAREHOUSE.SAPWarehouse`. **However**, `SAPWarehouse` is not declared in `AT_CUSTOM.md` or in the BMA Data Model document — see **[CUSTOM]** below. |

### Custom and non-standard columns

| Column | Table | Status | Notes |
|---|---|---|---|
| `SAPWarehouse` | `WAREHOUSE` | **[CUSTOM — undocumented in BMA data-model]** | Used in PROC.54.20 Step 4 and PROC.54.30 Step 2, and consistently in ERP.OUT.30 / ERP.OUT.40 interface DDSes. Must be declared explicitly in `AT_CUSTOM.md` as an `AT_WAREHOUSE` extension or as a `UNIT_CHARACTERISTIC`. |

### Status-code usage warnings

| Reference | Code used | Schema/standard | Verdict |
|---|---|---|---|
| WIP_OPERATION.ProgressStatus = 21 (In Progress) | 21 | Apriso standard PROGRESS_STATUS class "WIP Operation": class-scoped numeric codes 21/29/33/36 | Correct |
| WIP_OPERATION.ProgressStatus = 29 (Paused) | 29 | matches schema | Correct |
| WIP_LOT_NO_STATUS.ProgressStatus = 33 (New) | 33 | matches schema | Correct |
| WIP_LOT_NO_STATUS.ProgressStatus = 36 (Completed) | 36 | matches schema | Correct |
| WIP_OPERATION.OperationStatus = 1/4/5 | OK | WIP_OPERATION_STATUS standard codes | Correct |
| WIP_CONTENT.WipContentClass = 1/3 | OK | Standard | Correct |
| WIP_CONTENT.WipContentStatus = 1/2 | OK | Standard | Correct |
| WIP_ORDER.ProgressStatus = 22 (Held) | 22 | LPX v0.97 reference data model uses 1000-series for WIP_ORDER (1004 = Held). The exact BMA-configured PROGRESS_STATUS values for the WIP Order class have not been confirmed in the BMA data-model document. | **[USAGE WARNING]** — does not affect Report Production directly (SUBP.50–54 do not check WIP_ORDER.ProgressStatus), but flagged for cross-DDS consistency. |

---

## 3. Document Format

| Item | Status | Note |
|---|---|---|
| Section structure (description / triggers / workflow / tests / procs) | Consistent across SUBP.50–54 | |
| Procedure naming (PROC.xx.yy / TEST.xx.y) | Mixed | See gaps below |
| Inputs declared explicitly | Missing | None of SUBP.51–54 declare formal inputs (good qty, scrap qty, reason code, comment, active lot, current operation context) at the top of the section. Inputs are inferred from procedure body. |
| Outputs declared explicitly | Missing | None of SUBP.51–54 declare what they write or return |
| Error handling | Partial | Errors declared inline in tests but not enumerated up-front |
| Cross-references | Mostly correct | Two issues — popup naming, SUBP.51 numbering |
| Test cases linked to procedures | Absent | No test cases defined anywhere in the DDS for any procedure |

**[FORMAT GAP — SUBP.51 numbering]** Tests are labeled `TEST.51.C`, `TEST.51.D`, `TEST.51.E`. There are no `TEST.51.A` or `TEST.51.B`. Either renumber to A/B/C or document why C/D/E are used.

**[FORMAT GAP — popup name]** The popup is called both `POC040.10` (in SUBP.50 description, TEST.51.D, TEST.52.A) and `POC050.01` (in section heading "POC050.01 – Report Production"). Pick one.

**[FORMAT GAP — column casing]** `UOMCode` (schema) vs `UomCode` (most of DDS) appears inconsistently. PROC.52.10, PROC.52.20, PROC.53.21, PROC.53.30 mix both.

**[FORMAT GAP — SUBP.53 PROC.53.31 Step 1 syntax]** `UomCode = WIP_ORDER.ProductID -> PRODUCT.DefaultUomCode` — `WIP_ORDER.ProductID` is a column reference, not a navigation. Same issue in PROC.53.31 Step 2 and PROC.54.30 Step 2.

**[FORMAT GAP — implementation notes mid-procedure]** PROC.52.20, PROC.52.30, PROC.53.31 contain "Implementation note" paragraphs mixing design intent with build guidance. Should sit in a separate Implementation Notes sub-section per LPRX style.

**[FORMAT GAP — Open Points table]** Table 4 ("Open Points") on page 44 is empty. SUBP.50–54 contain at least 5 unresolved or ambiguous areas that belong in Open Points.

---

## 4. Business Logic and Functionalities

### Core flow

1. Operator on POC040 selects a Batch from the header dropdown (active lot). Clicks Report Production from a tab or popup.
2. POC040.10 popup opens — operator enters Good Quantity, Scrap Quantity (optional), Reason Code (required if scrap > 0), Comment (optional).
3. On Confirm, SUBP.50 fires.
4. **SUBP.51 validates** (component consumption recorded, good qty > 0, sum ≤ consumed). On any failure, error and stop.
5. **SUBP.52 records production at Op N** — scrap WIP_CONTENT (if needed), updates good WIP_CONTENT/CONTENT_DETAIL, increments WIP_ORDER.CompletedQuantity (only at END operation), transitions WIP_LOT_NO_STATUS to Completed when QuantityAllocated = 0, writes component GENEALOGY.
6. **TEST.50.A** — is this the END operation?
   - YES → skip SUBP.53, go to SUBP.54
   - NO → SUBP.53
7. **SUBP.53 allocates to Op N+1** — branches on `BATCH_SPLITTING_MODE`:
   - Mode 1 (full only) / Mode 3 (partial same batch) — upsert WIP_CONTENT and WIP_LOT_NO_STATUS at Op N+1 for the parent lot
   - Mode 2 (partial new batch) — generate child lot, link via WIP_ORDER_LOT, allocate to Op N+1, write split GENEALOGY
8. **SUBP.54 ERP messages** — always sends ERP.OUT.10 (Operation Confirmation), conditionally sends ERP.OUT.30 (Goods Issue for bulk components) and ERP.OUT.40 (Goods Receipt at END operation when all lots declared).

The logic is internally coherent for the happy path. The decision points are well-defined. Branching is explicit.

### Logic gaps

**[LOGIC GAP — TEST.51.E uses wrong column]** The procedure says: *"the system reads the corresponding WIP_CONTENT_DETAIL entries for the active lot and sums **QuantityAllocated** to calculate the total consumed component quantity"*. The BMA Data Model v1.1 explicitly defines `WIP_CONTENT_DETAIL.TotalProcessed` as "Actual consumed quantity = InputBalance − OutputBalance. Populated at Complete Operation for ERP Goods Issue." `QuantityAllocated` is the planned consumption, not the actual. **This is a critical correctness issue — the validation is summing the wrong column.**

**[LOGIC GAP — TEST.51.E active-lot scoping for components]** Components consumed at this operation are recorded via the Components Tab against the operation, with linkage to the produced lot via genealogy. The phrase "for the active lot" in the components context is ambiguous — clarify whether the validation sums (a) all consumption at this operation regardless of produced lot, or (b) only consumption tied to the active produced lot via some explicit linkage.

**[LOGIC GAP — Setup-completion validation absent]** SUBP.51 description says "Validates Setup completion (when applicable)" but no test in SUBP.51 actually validates Setup completion. The Setup Tab DDS (v1.0) confirms a "Complete Setup" button transitions `WIP_OPERATION_STEP.ProgressStatus` for the Setup step (SequenceNo = 10) to Completed. **Without a Setup-completion gate in SUBP.51, an operator can skip Setup and report production directly.** Critical.

**[LOGIC GAP — PROC.52.10 NOTE "append" pattern undefined]** *"If a Comment was entered and NoteID is already populated, the system appends the new Comment to the existing NOTE."* "Append" is not a standard Apriso operation. Either insert a new NOTE row and update FK, or string-concat with a separator — specify which.

**[LOGIC GAP — PROC.54.20 Step 2 silent skip on OrderQuantity = 0/NULL]** Skipping a component during a Goods Issue is silent data loss to ERP. Should be a hard error, not a log warning.

**[LOGIC GAP — PROC.54.30 quantity source vs interface contract]** PROC.54.30 sources `Quantity = WIP_CONTENT_DETAIL.TotalProcessed` per lot at the END operation. The ERP.OUT.40 v0.1 interface contract says `Quantity = WIP_ORDER.CompletedQuantity` (a single column on WIP_ORDER, not per-lot). These conflict. The Conceptual Design v1.1 says GR is "Triggered upon reporting production on the last Operation for **each produced Batch**" — supporting per-lot semantics. The interface contract column source is likely wrong or assumes single-lot orders.

**[LOGIC GAP — PROC.54.10 RunningTime source vs interface contract]** PROC.54.10 sources `RunningTime` from a sum of `LITE_LABOR.DurationInSeconds`. The ERP.OUT.10 v0.1 interface contract says `RunningTime = WIP_OPERATION.ActualDurationSeconds`. These are different sources for the same field. Reconcile.

**[LOGIC GAP — PROC.54.10 missing ProductionList]** PROC.54.10 sends scalar `GoodQuantity` and `ScrapQuantity`. The ERP.OUT.10 v0.1 contract requires a `ProductionList[]` array per produced product (supporting co-products). The DDS message construction does not match the interface schema.

**[LOGIC GAP — SUBP.50 missing pre-state checks]** SUBP.50 does not validate `WIP_OPERATION.ProgressStatus = 21 (In Progress)` or that `WIP_ORDER` is not on hold before firing. If a Pause/Resume cycle leaves the op in any other state, or if a supervisor holds the order mid-execution, SUBP.50 will still fire and SUBP.54 will send ERP messages on a held order.

**[LOGIC GAP — SUBP.53 PROC.53.20 parallel routing]** PROC.53.20 reads `DestinationOprSequenceNo from WIP_OPERATION_SEQUENCE where OprSequenceNo = current and SequenceType = NEXT`. What if multiple NEXT rows exist (parallel routing)? Either declare out-of-scope (in section 1.3 Assumptions) or specify how parallel routing is handled.

**[LOGIC GAP — PROC.53.30 Step 1 CreateLotNumber BC parameters]** The BC is referenced but the LOT_NO sequence configuration (prefix, format) location is not specified. Reference the configuration in `AT_CUSTOM.md` or a Configuration section.

**[LOGIC GAP — SUBP.53 Mode 2 child-lot reuse semantics]** PROC.53.30 generates a new child lot on every Mode 2 partial report, but PROC.53.21 Step 1 uses an upsert pattern on the WIP_CONTENT header at Op N+1 ("If found, increment QuantityAllocated"). Clarify: is the WIP_CONTENT header at Op N+1 reused across Mode 2 child lots (multiple WIP_CONTENT_DETAIL rows per header)? Or does each Mode 2 child lot get its own header? Current text does the former but is confusing.

---

## 5. Procedures and Sub-Procedures — Data Dependency Check

### SUBP.50 — Report Production Orchestrator

**Inputs (inferred):** active lot (POC040 header), good qty, scrap qty, reason code, comment (popup), current operation context (WipOrderNo, WipOrderType, OprSequenceNo from session), `BATCH_SPLITTING_MODE` (session, from SUBP.07)

**Dependencies:**
- SUBP.07 must have run first (provides `BATCH_SPLITTING_MODE`)
- At least one production report already happened for components consumption (for SUBP.51 TEST.51.C)
- **[DEPENDENCY GAP]** No pre-check on operation/order state. See LOGIC GAP above.

### SUBP.51 — Validate Report Production

**Inputs (inferred):** good qty, scrap qty (popup), current operation context, active lot

**Dependencies:**
- Component WIP_CONTENT records exist (created by ERP.IN.01 explosion)
- Component WIP_CONTENT_DETAIL rows have been written by component consumption (Components Tab — separate DDS)
- **[DEPENDENCY GAP]** Setup-completion gate missing (see LOGIC GAP above)

### SUBP.52 — Record Production at Op N

**Inputs (inferred):** good qty, scrap qty, reason code, comment (popup), current operation context, active lot, current employee

**Dependencies:**
- Good WIP_CONTENT row at Op N exists (created by ERP.IN.01)
- **[DEPENDENCY GAP]** PROC.52.20 Step 1 reads the good WIP_CONTENT record by `(WipOrderNo, WipOrderType, OprSequenceNo, WipContentStatus=2, WipContentClass=1, ReasonCode IS NULL, ProductID = WIP_ORDER.ProductID)`. Multiple matches possible if a previous Mode 2 cycle created additional WIP_CONTENT headers at this operation. Add `WipComponentID IS NULL` to the predicate.

### SUBP.53 — Allocate Quantity to Op N+1

**Inputs (inferred):** `BATCH_SPLITTING_MODE` (session), good qty, current operation context

**Dependencies:**
- `WIP_OPERATION_SEQUENCE` row with `SequenceType = "NEXT"` exists for current op (verified by TEST.50.A's NO path)
- **[DEPENDENCY GAP]** PROC.53.20 parallel routing not addressed (see LOGIC GAP)
- **[DEPENDENCY GAP]** PROC.53.30 Step 1 CreateLotNumber sequence config not specified (see LOGIC GAP)

### SUBP.54 — Send ERP Outbound Messages

**Inputs (inferred):** good qty, scrap qty (for proportional backflush), current operation context, current order context

**Dependencies:**
- **[DEPENDENCY GAP — UOM conversion]** PROC.54.20 Step 3 uses `ConvertUOM` BC with fallback to `PRODUCT_UOM` table. BC parameter mapping not specified.
- **[DEPENDENCY GAP — Warehouse NULL fallback]** PROC.54.20 Step 4 and PROC.54.30 Step 2 say `Warehouse = NULL` if no Production Warehouse is configured. ERP.OUT.30 and ERP.OUT.40 contracts both confirm NULL is acceptable when no matching warehouse is found ("Warehouse | NO" in the field-required column). Resolved against interface contracts.
- **[DEPENDENCY GAP — RunningTime cumulative semantics]** SUBP.54 sums LITE_LABOR cumulatively across all Pause/Resume cycles since operation start. ERP.OUT.10 confirms this is correct (it says `WIP_OPERATION.ActualDurationSeconds`, which is also cumulative). However the column source between DDS and contract differs (see LOGIC GAP).

---

## 6. Screen Elements

### POC040 Header — Batch dropdown

| Aspect | Status | Notes |
|---|---|---|
| Data source | Specified | WIP_ORDER_LOT joined to WIP_LOT_NO_STATUS, scoped to current operation, ProgressStatus IN (33, 21) |
| Display format | Specified | `WIP_ORDER_LOT.LotNo` |
| Initial value | Mode-dependent | Mode 1/3: lowest LotNo alphabetically; Mode 2: most recently generated child lot |
| Refresh behavior | Implicit | "Refreshes after each Report Production event in Mode 2" — but doesn't specify the event hook |

**[SCREEN GAP — refresh hook]** Mode 2 child lots are created in `SUBP.53 PROC.53.30`. The dropdown needs to refresh after `SUBP.50` returns. Specify the action-flow trigger.

**[SCREEN GAP — first Mode 2 report initial value]** Mode 2 description says initial value is "the most recently generated child lot for Mode 2", but on the first report (no child lot exists yet), the active lot is the parent lot from `WIP_ORDER_LOT.PrimaryLotNo = 1`. Make this explicit.

### POC040.10 / POC050.01 Popup

| Field | Status | Notes |
|---|---|---|
| Title | Specified | "Report Production – Batch: {LotNo}" |
| Good Quantity | Wrong type | Integer; should be Decimal — see SCREEN GAP |
| Scrap Quantity | Wrong type | Integer; should be Decimal — see SCREEN GAP |
| Reason Code | Conditional required | (if scrap > 0). Validation hook unspecified. |
| Comment | OK | Optional, only meaningful if scrap > 0 |
| Confirm button action | Placeholder | "Triggers {CODE} business logic" — `{CODE}` is unfilled |
| Cancel button | OK | |

**[SCREEN GAP — popup data type]** Good Quantity and Scrap Quantity are typed `Integer`. `WIP_CONTENT.TotalProcessed` and `WIP_CONTENT_DETAIL.TotalProcessed` are `DECIMAL(28,10)` per Apriso schema. Decimal quantities will be lost. Change popup data type to Decimal.

**[SCREEN GAP — Confirm button placeholder]** Replace `{CODE}` with `SUBP.50` (orchestrator).

**[SCREEN GAP — Reason Code conditional required]** Specify: "If Scrap Quantity > 0, Reason Code is required. The Confirm button is disabled until Reason Code is selected."

**[SCREEN GAP — popup naming]** Pick `POC040.10` or `POC050.01`. Recommend `POC040.10` since the popup is a child of POC040.

---

## 7. Diagrams

All diagrams in scope for Report Production were dropped during the docx-to-md conversion:

- Figure 13 — Workflow - SUBP.50 - Report Production
- Figure 14 — Report Production Popup
- Figure 15 — Workflow - SUBP.51 - Validate Report Production
- Figure 16 — Workflow - SUBP.52 - Record Production at Op N
- Figure 17 — Workflow - SUBP.53 - Allocate Quantity to Op N+1
- Figure 18 — Workflow - SUBP.54 - Send ERP Outbound Messages

**[DIAGRAM ABSENT]** All 6 diagrams unverifiable from the markdown. Recommendations:
1. Verify Figure 13 (SUBP.50) shows the orchestration sequence — TEST.50.A NO/YES branching to SUBP.53 vs straight to SUBP.54.
2. Verify Figure 17 (SUBP.53) shows three branches by `BATCH_SPLITTING_MODE` — Mode 1, 2, 3.
3. Verify Figure 18 (SUBP.54) shows the conditional fan-out — ERP.OUT.10 always, ERP.OUT.30 conditional on bulk, ERP.OUT.40 conditional on END + all lots declared.

---

## 8. Gap Summary

### Critical Gaps (block implementation)

- **[LOGIC GAP] SUBP.51 Setup completion validation is missing.** Description claims it but no test does.
- **[LOGIC GAP] TEST.51.E sums wrong column.** Uses `QuantityAllocated`; should use `TotalProcessed`.
- **[DEPENDENCY GAP] SUBP.50 does not validate Operation/Order state before firing.** Add pre-check.
- **[CUSTOM] WAREHOUSE.SAPWarehouse column undocumented in BMA data-model.** Used by SUBP.54 and both interface DDSes; declare in `AT_CUSTOM.md`.
- **[SCREEN GAP] POC040.10 Good/Scrap Quantity data type is Integer.** Decimal precision will be lost.
- **[FORMAT GAP] POC040.10 Confirm button references `{CODE}` placeholder.**
- **[LOGIC GAP] PROC.54.20 Step 2 silent skip on OrderQuantity = 0/NULL.** Should be hard error.
- **[LOGIC GAP] PROC.54.10 ProductionList missing.** ERP.OUT.10 contract requires array; DDS sends scalars.
- **[LOGIC GAP] PROC.54.10 RunningTime source mismatch with ERP.OUT.10 contract.** DDS uses LITE_LABOR sum; contract says WIP_OPERATION.ActualDurationSeconds.
- **[LOGIC GAP] PROC.54.30 Quantity source mismatch with ERP.OUT.40 contract.** DDS uses per-lot WIP_CONTENT_DETAIL.TotalProcessed; contract says WIP_ORDER.CompletedQuantity.

### Advisory Gaps (should resolve before build)

- **[FORMAT GAP] SUBP.51 numbering jumps from start to TEST.51.C.**
- **[FORMAT GAP] Popup name conflict — POC040.10 vs POC050.01.**
- **[FORMAT GAP] Column casing UOMCode vs UomCode inconsistent.**
- **[FORMAT GAP] PROC.53.31 Step 1/2 and PROC.54.30 Step 2 syntax `WIP_ORDER.ProductID -> PRODUCT.DefaultUomCode` is malformed.**
- **[LOGIC GAP] PROC.52.10 NOTE "append" pattern undefined.**
- **[LOGIC GAP] SUBP.53 PROC.53.20 parallel routing (multiple NEXT rows) not addressed.**
- **[DEPENDENCY GAP] PROC.52.20 Step 1 multi-match risk.** Add `WipComponentID IS NULL`.
- **[DEPENDENCY GAP] PROC.54.20 Step 3 ConvertUOM BC parameter mapping not specified.**
- **[FORMAT GAP] No transaction history writes specified in PROC.52.20/30, PROC.53.21–23, PROC.53.30/31** for raw-write path. BC route handles automatically; raw route does not.
- **[FORMAT GAP] SUBP.51–54 do not declare formal Inputs/Outputs sections.** Per LPRX style.
- **[FORMAT GAP] No test cases defined.** Required before build sign-off.
- **[LOGIC GAP] SUBP.53 Mode 2 child-lot vs WIP_CONTENT header reuse semantics unclear.**
- **[LOGIC GAP] PROC.53.30 Step 1 CreateLotNumber sequence config location not specified.**
- **[LOGIC GAP] TEST.51.E active-lot scoping for components is ambiguous.**

### Minor / Cosmetic

- **[FORMAT GAP] Implementation notes interleaved with procedure body** in PROC.52.20, PROC.52.30, PROC.53.31.
- **[SCREEN GAP] POC040 Batch dropdown refresh hook not specified.**
- **[SCREEN GAP] POC040 Batch dropdown initial-value rule on first Mode 2 report ambiguous.**
- **[SCREEN GAP] POC040.10 Reason Code conditional-required validation hook unspecified.**
- **[DIAGRAM ABSENT] All 6 SUBP.50–54 diagrams plus the popup mockup were dropped in conversion.** Verify against original docx.
- **[FORMAT GAP] Open Points table empty.**

### Unvalidated items

None — all referenced standard tables and columns were validated against Apriso 2025 schema via AndeaIQ.

---

_End of analysis. See companion file `BMA_POC040_ReportProduction_DDS_gap_resolution_2026-04-28.md` for proposed resolutions._
