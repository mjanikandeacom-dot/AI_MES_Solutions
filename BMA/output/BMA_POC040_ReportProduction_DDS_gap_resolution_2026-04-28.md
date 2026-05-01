# DDS Gap Resolution — Batch Manufacturing Accelerator – Process Order Console – Report Production block

**Date:** 2026-04-28
**Analyst:** Claude (dds-analysis skill)
**Companion to:** `BMA_POC040_ReportProduction_DDS_analysis_2026-04-28.md`
**Source DDS:** `Batch Manufacturing Accelerator - DDS - PRD - Process Order Console - 0.2.md`

---

## How to read this document

Each gap is addressed in three parts:

1. **Gap statement** — the issue carried over from the analysis file.
2. **Reasoning** — how I reached the proposed resolution. References to the BMA Conceptual Design v1.1, BMA Data Model v1.1, Setup Tab DDS v1.0, ERP.OUT.10 / .30 / .40 interface DDSes, the LPRX prior art, and the Apriso 2025 schema are pulled in here so the reasoning is auditable.
3. **Proposed resolution** — concrete text or code change to apply to the DDS, written in LPRX voice.

Where I cannot resolve a gap with the available evidence, the resolution attempt is marked **Open Point** and lifted into the dedicated section at the end of the file rather than guessed.

The gaps are addressed in the same priority order as the analysis file — **Critical → Advisory → Minor**. Cross-reference labels match the analysis file exactly.

---

# Critical gaps

## C-1. SUBP.51 Setup-completion validation is missing

**Gap statement.** SUBP.51 description says it "Validates Setup completion (when applicable)" but no test in SUBP.51 actually validates Setup completion. Without this gate, an operator can skip Setup and report production directly.

**Reasoning.**
- The Setup Tab DDS v1.0 confirms that pressing "Complete Setup" closes the Setup step (`WIP_OPERATION_STEP.StepName = "Setup"`, `SequenceNo = 10`) by writing `ProgressStatus = Completed` and `ActualCompletionDate`. While the Setup step is `In Progress`, the Setup Tab is editable; once Completed, the Setup Parameters panel becomes read-only and the Running step (`SequenceNo = 20`) becomes active.
- The current DDS PROC.20.40 (Start Operation) creates the two `WIP_OPERATION_STEP` records when the Setup Tab is configured: SequenceNo = 10 (Setup) is created at `ProgressStatus = 21 (In Progress)`, SequenceNo = 20 (Running) at `ProgressStatus = 33 (Not Started)`.
- "When applicable" in SUBP.51 description must mean: only when the Setup Tab is configured for the Work Centre (i.e. the Setup step exists). When the Setup Tab is not configured, PROC.20.50 creates only a single Running step at status 21 — no Setup gate is needed in that case.
- The Apriso `PROGRESS_STATUS` class for WIP Operation Step uses the same numeric class-scoped values as the Operation: 21 (In Progress), 36 (Completed). The Setup Tab DDS uses the textual "Completed" value but the Apriso-class numeric equivalent is 36.

**Proposed resolution.** Add a new test as the first test in SUBP.51 (before TEST.51.C; numbering aligned with the renumbering in A-1 below). Insert this text at the top of SUBP.51's Workflow section:

```
TEST.51.A – Setup step completed (when applicable)?

The system reads WIP_OPERATION_STEP for the current operation
(WipOrderNo, WipOrderType, OprSequenceNo) where StepName = "Setup"
(equivalently, SequenceNo = 10).

- If no Setup step record exists, the Setup Tab is not configured for
  this Work Centre — proceed to TEST.51.B (Component consumption recorded).
- If a Setup step record exists and ProgressStatus = 36 (Completed),
  proceed to TEST.51.B.
- If a Setup step record exists and ProgressStatus is any other value,
  the system returns error: "Error! Production cannot be reported.
  Setup must be completed before production can be reported. Press Complete
  Setup on the Setup Tab to finish setup."
```

---

## C-2. TEST.51.E sums wrong column (`QuantityAllocated` → `TotalProcessed`)

**Gap statement.** TEST.51.E reads `WIP_CONTENT_DETAIL` for component consumption and "sums QuantityAllocated to calculate the total consumed component quantity." The correct column for actual consumed quantity is `TotalProcessed`.

**Reasoning.**
- The BMA Data Model v1.1 defines `WIP_CONTENT_DETAIL.TotalProcessed` explicitly as: "Actual consumed quantity = InputBalance − OutputBalance. NULL at Consume time. Populated at Complete Operation for ERP Goods Issue." `QuantityAllocated` is the planned consumption, not actual.
- The Apriso 2025 schema confirms `QuantityAllocated` carries the planned/allocated quantity ("The quantity of progress allocated to the Operation, product, or lot") whereas `TotalProcessed` carries the cumulative actual consumed quantity at the detail-row level.
- The Setup Tab DDS v1.0 SUBP.20 (Consume Setup Component) writes consumption to `WIP_CONTENT` and `WIP_CONTENT_DETAIL` — populating `InputBalance` (the recorded quantity at consume time). The TotalProcessed column is settled at Complete Operation per the Data Model. **However**, for the SUBP.51 validation purpose, the relevant question is: "has the operator recorded a consumption transaction at all for this component?" That can be determined by `InputBalance > 0` (consumption recorded) rather than `TotalProcessed > 0` (which is only set at Complete Operation).
- Sub-conclusion: `QuantityAllocated` is unambiguously wrong. The right column depends on **what the validation is actually asking**:
  - "Has consumption been recorded?" → `InputBalance > 0` (or equivalently, a non-zero detail row exists)
  - "Reported quantity does not exceed actual consumed?" → `TotalProcessed` is what the Data Model documents — but at Report Production time, `TotalProcessed` may still be NULL per the Data Model semantics.
- The cleanest reading of TEST.51.C and TEST.51.E together is:
  - TEST.51.C is asking "has consumption been recorded?" — use `InputBalance > 0` (or `WIP_CONTENT_DETAIL` row exists with a non-null `LotNo` for lot-tracked, or any row for bulk).
  - TEST.51.E is asking "is the reported good+scrap ≤ actual consumed?" — use `InputBalance` (the recorded consumed amount), since `TotalProcessed` may not be settled yet at that moment. The Data Model note that `TotalProcessed` is "Populated at Complete Operation" supports this.

**Proposed resolution.** In TEST.51.E, replace `QuantityAllocated` with `InputBalance`. In TEST.51.C, leave the existence check as-is but tighten the wording to refer to `WIP_CONTENT_DETAIL` rows with a non-null `InputBalance`.

Replacement for TEST.51.E:

```
TEST.51.E – Reported quantity within consumed quantity?

The system reads WIP_CONTENT for this operation (WipOrderNo, WipOrderType,
OprSequenceNo) where WipContentStatus = 1 (Components) to identify component
content records.

For each such record, the system reads the corresponding WIP_CONTENT_DETAIL
entries for the active lot and sums InputBalance to calculate the total
consumed component quantity for this lot. Finished-goods records
(WipContentStatus = 2) are excluded.

- If the sum of good quantity and scrap quantity entered by the operator
  exceeds the total consumed component quantity, the system returns error:
  "Error! Reported quantity cannot exceed the total consumed component
  quantity for this lot."
- If the sum is less than or equal, SUBP.51 concludes with validation pass.
```

Replacement for TEST.51.C (clarifying language only — column choice unchanged):

```
TEST.51.B – Component consumption recorded?

The system reads WIP_CONTENT for this operation (WipOrderNo, WipOrderType,
OprSequenceNo) where WipContentStatus = 1 (Components) to identify component
content records.

For each such record, the system reads WIP_CONTENT_DETAIL to determine whether
any consumption row exists with InputBalance > 0 for the active lot.

- If no such row exists, the system returns error: "Error! Production
  cannot be reported. No component consumption has been recorded for this
  lot. Record component consumption on the Components Tab before reporting
  production."
- If at least one row exists, proceed to TEST.51.D.
```

---

## C-3. SUBP.50 does not validate Operation/Order state before firing

**Gap statement.** SUBP.50 will fire even if the operation is paused/held or the order is on hold. SUBP.54 will then send ERP messages on a held order.

**Reasoning.**
- The current DDS already has a shared validation procedure SUBP.70 (Validate Order Operation Status) that handles the START/PAUSE/RESUME/COMPLETE cases. There is no entry for REPORT_PRODUCTION in TEST.70.A's allowed action list. The cleanest approach is to extend SUBP.70 rather than duplicate logic in SUBP.50.
- Per the Conceptual Design v1.1, "Production reporting" requires the operator to have already started the operation; this maps to `WIP_OPERATION.OperationStatus = 4 (Started)` and `ProgressStatus = 21 (In Progress)`.
- Per the v0.2 DDS PROC.30.30 / PROC.40.30, the order's hold lifecycle is `WIP_ORDER.ProgressStatus = 22 (Held)` (at Pause) ↔ `21 (In Progress)` (at Resume). Report Production should be blocked when `WIP_ORDER.ProgressStatus = 22`.

**Proposed resolution.** Two-part change:

**Part A — Extend SUBP.70 to recognise REPORT_PRODUCTION.** In TEST.70.A's allowed actions list, add `REPORT_PRODUCTION`. In TEST.70.B (Order in valid state), add:

```
- Action = REPORT_PRODUCTION
  - Order WorkOrderStatus must be 2 (Started)
  - Order ProgressStatus must be 21 (In Progress) — i.e. not on hold
```

In TEST.70.C (Operation in valid state), add:

```
- Action = REPORT_PRODUCTION
  - Operation OperationStatus must be 4 (Started)
  - Operation ProgressStatus must be 21 (In Progress)
```

**Part B — Call SUBP.70 from SUBP.50.** Add a new TEST.50.0 at the very start of SUBP.50, before SUBP.51:

```
TEST.50.0 – Validate Operation and Order status

The system calls SUBP.70 (Validate Order Operation Status) with
Action = REPORT_PRODUCTION.

- If SUBP.70 returns an error, the error is propagated to the operator
  and SUBP.50 stops. SUBP.51, SUBP.52, SUBP.53, and SUBP.54 are not called.
- If SUBP.70 passes, proceed to SUBP.51.
```

---

## C-4. WAREHOUSE.SAPWarehouse undocumented in BMA data-model

**Gap statement.** `SAPWarehouse` is referenced in PROC.54.20 Step 4 and PROC.54.30 Step 2, and consistently in ERP.OUT.30 / ERP.OUT.40 interface DDSes, but is not declared in `AT_CUSTOM.md` or in the BMA Data Model v1.1.

**Reasoning.**
- The standard Apriso `WAREHOUSE` table does not have an `SAPWarehouse` column. Confirmed via the Apriso 2025 schema.
- BMA project rule (`AI_MES_Solutions/BMA/CLAUDE.md`): "Never add custom columns to standard Apriso tables — use AT_ or UNIT_CHARACTERISTIC instead."
- Two design options exist that satisfy the rule:
  - **Option 1**: an `AT_WAREHOUSE` extension table keyed on `WAREHOUSE.Facility, WAREHOUSE.Warehouse` carrying the `SAPWarehouse` column. Pattern matches LPX precedent.
  - **Option 2**: a `UNIT_CHARACTERISTIC` value `SAP_WAREHOUSE` stored against the WAREHOUSE unit. Lighter weight; aligned with how `BATCH_SPLITTING_MODE` is configured in this DDS.
- Both interface DDSes (ERP.OUT.30 and ERP.OUT.40) source `WIP_ORDER.ReleasedFacility > WAREHOUSE.SAPWarehouse` — i.e. they assume a single `SAPWarehouse` value per facility's Production Warehouse. That fits both options. AT_WAREHOUSE is more explicit and queryable; UNIT_CHARACTERISTIC fits the BMA convention.
- Recommend AT_WAREHOUSE for typed access and indexing — but Option 2 is also defensible. **This is a design decision** that needs a project-level call.

**Proposed resolution.** Add a new entry to `AI_MES_Solutions/BMA/schema/AT_CUSTOM.md` declaring the column. Recommended Option 1 form:

```markdown
### AT_WAREHOUSE
**Project:** BMA
**Description:** Project-specific extension to the standard WAREHOUSE table.
Carries the SAP-side warehouse identifier used by ERP outbound interfaces
(ERP.OUT.30 Goods Issue, ERP.OUT.40 Goods Receipt).
**Primary Key:** Facility, Warehouse
**Related standard table:** WAREHOUSE

| Column | Type | Nullable | PK | Description |
|---|---|---|---|---|
| Facility | NVARCHAR(40) | No | ✓ | FK to WAREHOUSE.Facility |
| Warehouse | NVARCHAR(40) | No | ✓ | FK to WAREHOUSE.Warehouse |
| SAPWarehouse | NVARCHAR(40) | Yes | | SAP-side warehouse identifier. Populated at facility configuration time. NULL is permitted; ERP outbound messages will carry an empty Warehouse field per the ERP.OUT.30 / .40 contract. |
```

In the DDS, update the SAPWarehouse references in PROC.54.20 Step 4 and PROC.54.30 Step 2 to read `WAREHOUSE → AT_WAREHOUSE.SAPWarehouse for the warehouse record where WarehouseType = 8 (Production Warehouse) and Facility = WIP_ORDER.ReleasedFacility`.

This change should be coordinated with the ERP.OUT.30 v0.1 and ERP.OUT.40 v0.1 interface DDSes — both reference `SAPWarehouse` directly on the WAREHOUSE table and need the same correction.

> **See Open Point OP-1** for the unresolved choice between AT_WAREHOUSE and UNIT_CHARACTERISTIC.

---

## C-5. POC040.10 Good/Scrap Quantity data type is Integer

**Gap statement.** Good Quantity and Scrap Quantity are typed `Integer`, but `WIP_CONTENT.TotalProcessed` and `WIP_CONTENT_DETAIL.TotalProcessed` are `DECIMAL(28,10)` per Apriso schema. Decimal precision will be lost.

**Reasoning.**
- Conceptual Design v1.1 example uses 100 kg of Chocolate Ice Cream — a process that requires non-integer quantities is the design's stated use case. Integer typing breaks this immediately.
- BMA Data Model v1.1 confirms `WIP_CONTENT_DETAIL.TotalProcessed` precision is `decimal(28,10)`.
- LPRX prior art (Adjust Consumption v1.2) types similar UI fields as `Decimal (28, 3)`.
- The choice of UI display precision should match what the operator expects. For batch chemistry, three decimal places is a reasonable default. Four to five decimal places is warranted in pharma. The Conceptual Design does not specify operator-facing precision; the LPRX precedent of three decimals is the closest analogous prior art.

**Proposed resolution.** In the POC040.10 popup Content table, replace the `Data Type: Integer` and `Behavior: Does not accept or allow negative integers` lines for Good Quantity and Scrap Quantity with:

```
Element Type: Input
Data Type: Decimal(28, 3)
Behavior:
- Accepts non-negative decimal values up to 3 decimal places of precision.
- The Confirm button is disabled until Good Quantity is greater than zero.
- Trailing-zero display is suppressed (e.g. "100" not "100.000")
  unless the operator types decimals.
```

> **See Open Point OP-2** for confirmation of the operator-facing decimal precision (3 vs 4 vs facility-configurable).

---

## C-6. POC040.10 Confirm button references `{CODE}` placeholder

**Gap statement.** Confirm button action triggers say `Triggers {CODE} business logic validating inputs and reporting production`. `{CODE}` is unfilled.

**Reasoning.**
- SUBP.50 is the orchestrator. Its description says exactly: "Triggers: Operator confirms the POC040.10 Report Production popup." The popup's Confirm button is the trigger.
- The form of the trigger description across the rest of the DDS is "Triggers SUBP.NN" — e.g. SUBP.20 trigger for Start, SUBP.30 for Pause.

**Proposed resolution.** Replace `Triggers {CODE} business logic validating inputs and reporting production` with `Triggers SUBP.50 (Report Production) which validates inputs and records production`.

---

## C-7. PROC.54.20 Step 2 silent skip on OrderQuantity = 0/NULL

**Gap statement.** Skipping a component during a Goods Issue is silent data loss to ERP and incorrect inventory in SAP. Should be a hard error, not a logged warning.

**Reasoning.**
- A released Process Order with `OrderQuantity = 0 or NULL` is an upstream data error (ERP.IN.01 explosion either rejected the record or accepted an invalid one). The right place to catch it is during Process Order download, not at Report Production time.
- However, defensive handling at Report Production is still required — by that point production has already been reported and downstream allocation is happening. A hard error here means the Report Production transaction must roll back; otherwise WIP and ERP go out of sync.
- The Conceptual Design v1.1 lists "Decoupled Process Order Explosion" as a design intent — implying ERP.IN.01 is expected to validate. If it does, this defensive check fires only on data corruption. If it doesn't, the check fires legitimately and the right action is to fail the operator's transaction loudly so the data is fixed before more reports compound the problem.

**Proposed resolution.** Replace the current PROC.54.20 Step 2 paragraph:

```
If WIP_ORDER.OrderQuantity = 0 or NULL, the procedure skips this component
and writes a warning to the application log. (Order quantity should never
be zero for a released order, but defensive handling avoids a divide-by-zero
exception.)
```

with:

```
If WIP_ORDER.OrderQuantity = 0 or NULL, the procedure aborts the entire
Goods Issue send and returns the error: "Error! Goods Issue cannot be sent.
Process Order {WipOrderNo} has an invalid OrderQuantity ({OrderQuantity}).
Contact your supervisor to correct the order in ERP and re-explode."

The Report Production transaction (SUBP.52, SUBP.53 writes already committed
in this cycle) is not rolled back automatically — the writes have settled and
the operator will see them on the screen. SUBP.54 PROC.54.10 (Operation
Confirmation) has already fired in normal sequence; only the bulk Goods
Issue is blocked. The supervisor must manually correct the order in ERP and
trigger reconciliation.
```

> **See Open Point OP-3** for confirmation of whether SUBP.54 should be wrapped in a transaction so all ERP messages either fire or none do, vs the current per-message commit pattern.

---

## C-8. PROC.54.10 missing ProductionList[]

**Gap statement.** PROC.54.10 sends scalar `GoodQuantity` and `ScrapQuantity`. The ERP.OUT.10 v0.1 contract requires a `ProductionList[]` array per produced product (supporting co-products).

**Reasoning.**
- The ERP.OUT.10 v0.1 message contract is unambiguous: ProductionList is an array, each element carrying `ProductNo`, `ProductRevision`, `UOM`, `Good`, `Scrap`. A scalar value cannot satisfy this schema.
- The Conceptual Design v1.1 lists "Co-Products" in the COMPONENT_USAGE_TYPE enumeration (values 8, 9), confirming co-products are a supported pattern in BMA.
- The list construction logic must read from the database (the WIP_CONTENT/WIP_CONTENT_DETAIL records written by SUBP.52) rather than from the popup-input variables, because:
  - Co-product quantities may have been written via separate consumption/production paths.
  - The popup-input scalar Good/Scrap describe **the active lot's primary product** only.
- This change makes PROC.54.10 read-from-database (the canonical pattern) rather than parameter-passed-from-popup.

**Proposed resolution.** Replace the current PROC.54.10 procedure body with the construction logic from the ERP.OUT.10 v0.1 contract:

```
PROC.54.10 – Send Operation Confirmation

Step 1: Calculate RunningTime.

The system reads WIP_OPERATION.ActualDurationSeconds for the current
operation. (See cross-reference C-9 for the rationale on this column source.)

Step 2: Build the per-product ProductionList[] array.

The system reads WIP_CONTENT for the current operation (WipOrderNo,
WipOrderType, OprSequenceNo) where:
  - WipContentStatus = 2 (Finished Goods)
  - WipContentClass IN (1, 3) — Good and Scrapped

For each distinct ProductID returned, the system creates one ProductionList
entry:

  - ProductNo = WIP_CONTENT.ProductID → PRODUCT.ProductNo
  - ProductRevision = WIP_CONTENT.ProductID → PRODUCT.ProductRevision
  - UOM = WIP_CONTENT.ProductID → PRODUCT.DefaultUomCode
  - Good = SUM(WIP_CONTENT_DETAIL.TotalProcessed) across detail rows whose
    parent WIP_CONTENT has WipContentClass = 1 and matches this ProductID
  - Scrap = SUM(WIP_CONTENT_DETAIL.TotalProcessed) across detail rows whose
    parent WIP_CONTENT has WipContentClass = 3 and matches this ProductID

Step 3: Resolve top-level message fields and invoke ERP.OUT.10.

  - Facility = WIP_ORDER.ReleasedFacility
  - ProcessOrder = WIP_ORDER.WipOrderNo
  - Operation = WIP_OPERATION.OprSequenceNo
  - WorkCenter = WIP_OPERATION.WorkCenter
  - RunningTime = value from Step 1
  - ProductionList = array from Step 2

The system executes ERP.OUT.10 in asynchronous mode with these fields.

Proceeds to TEST.54.A.
```

---

## C-9. PROC.54.10 RunningTime source mismatch with ERP.OUT.10 contract

**Gap statement.** PROC.54.10 sources `RunningTime` from a sum of `LITE_LABOR.DurationInSeconds`. The ERP.OUT.10 v0.1 contract says `RunningTime = WIP_OPERATION.ActualDurationSeconds`.

**Reasoning.**
- Two sources for the same field are present in two different DDS documents. Pick one.
- `WIP_OPERATION.ActualDurationSeconds` is the standard Apriso column (Apriso 2025 schema confirmed). It is updated by the standard Apriso labor BCs (StartLabor, StopLabor, etc.) and is the column SAP-side mappings expect.
- The DDS's LITE_LABOR sum would only differ from `ActualDurationSeconds` if the BMA solution writes LITE_LABOR records but does not update `WIP_OPERATION.ActualDurationSeconds`. This DDS uses LITE_LABOR directly (PROC.20.21, PROC.30.20, PROC.40.20) without specifying that `ActualDurationSeconds` is also updated. **If `ActualDurationSeconds` is never written, the interface contract's column source returns NULL.**
- Two paths to resolve:
  - **Path A**: source from `WIP_OPERATION.ActualDurationSeconds` per the contract — but require SUBP.30 (Hold) and SUBP.40 (Resume) to additionally update `ActualDurationSeconds`.
  - **Path B**: source from LITE_LABOR sum per the current DDS — but update the ERP.OUT.10 v0.1 contract column-source column accordingly.
- Path A is the more standard pattern. Recommend Path A.

**Proposed resolution (Path A).** In SUBP.30 PROC.30.20 (Close Active Operation Labor), add:

```
After closing the LITE_LABOR record, the system updates WIP_OPERATION:
  - ActualDurationSeconds = ActualDurationSeconds (existing value, or 0
    if NULL) + DurationInSeconds (just computed for the closed interval)
```

Apply the same addition to SUBP.80 PROC.80.20 (Close Active Operation Labor at Complete).

In PROC.54.10 Step 1 (per the C-8 replacement above), read `RunningTime = WIP_OPERATION.ActualDurationSeconds`. This now matches the ERP.OUT.10 v0.1 contract.

> **See Open Point OP-4** for the cross-DDS sign-off on Path A vs Path B with the ERP.OUT.10 v0.1 author.

---

## C-10. PROC.54.30 Quantity source mismatch with ERP.OUT.40 contract

**Gap statement.** PROC.54.30 sources `Quantity = WIP_CONTENT_DETAIL.TotalProcessed` per lot at the END operation. The ERP.OUT.40 v0.1 contract says `Quantity = WIP_ORDER.CompletedQuantity` (a single column, not per-lot).

**Reasoning.**
- The Conceptual Design v1.1 says Goods Receipt is "Triggered upon reporting production on the last Operation **for each produced Batch**" — supporting per-lot semantics.
- The ERP.OUT.40 v0.1 contract uses `LotNo = WIP_ORDER_LOT.LotNo` (per-lot, supporting Mode 2 child lots) but pairs it with `Quantity = WIP_ORDER.CompletedQuantity` (a single order-level scalar). These two field sources are **internally inconsistent in the contract** — `WIP_ORDER.CompletedQuantity` is a single value but `LotNo` varies per message.
- The DDS's per-lot `WIP_CONTENT_DETAIL.TotalProcessed` source is internally consistent: each ERP.OUT.40 message carries one lot's quantity.
- The contract column source is wrong, or it was written assuming single-lot orders (Mode 1 with `OrderQuantity = LotQuantity`). For Mode 2 with multiple child lots, `WIP_ORDER.CompletedQuantity` would always equal the same total across multiple messages — Goods Receipt for Lot A and Lot B would both report the order total, double-counting in SAP.
- Recommendation: keep the DDS's per-lot source. Update the contract.

**Proposed resolution.** Keep PROC.54.30 Step 2 source unchanged (`Quantity = WIP_CONTENT_DETAIL.TotalProcessed for the lot at the END operation`).

Coordinate with the ERP.OUT.40 v0.1 author to update the contract's Quantity field source from `WIP_ORDER.CompletedQuantity` to `WIP_CONTENT_DETAIL.TotalProcessed (per lot, at the END operation, where WIP_CONTENT.WipContentStatus = 2 and WipContentClass = 1)`.

> **See Open Point OP-5** for the cross-DDS sign-off with the ERP.OUT.40 v0.1 author.

---

# Advisory gaps

## A-1. SUBP.51 numbering jumps from start to TEST.51.C

**Gap statement.** Tests labeled `TEST.51.C/D/E`. There are no `TEST.51.A` or `TEST.51.B`.

**Reasoning.**
- After resolving C-1 (Setup gate is added) and revisiting TEST.51.C language (per C-2), the natural ordering is:
  - TEST.51.A — Setup completed (new, from C-1)
  - TEST.51.B — Component consumption recorded (was TEST.51.C)
  - TEST.51.C — Good quantity > 0 (was TEST.51.D)
  - TEST.51.D — Reported within consumed (was TEST.51.E)
- This is a clean four-test sequence with no gaps.

**Proposed resolution.** Renumber per the ordering above. Update all internal cross-references and the diagram (Figure 15) accordingly.

---

## A-2. Popup name conflict — POC040.10 vs POC050.01

**Gap statement.** The popup is called both `POC040.10` and `POC050.01`.

**Reasoning.**
- POC050.01 implies a parent screen POC050 — but no such screen exists in this DDS. Three screens exist: POC010, POC030, POC040.
- The popup is a child of POC040 (operator interaction surface for executing an operation). Naming convention `POCxxx.NN` for popups under POCxxx is consistent with `POC030.01 – Assign Machine` already used in the DDS.
- Recommend `POC040.10`.

**Proposed resolution.** Rename the section header `POC050.01 – Report Production` to `POC040.10 – Report Production`. Update all internal cross-references and Figure 14 caption.

---

## A-3. Column casing UOMCode vs UomCode inconsistent

**Gap statement.** Schema uses `UOMCode`. DDS mixes both.

**Reasoning.**
- Apriso 2025 schema is canonical. Verified: `WIP_CONTENT_DETAIL.UOMCode` (uppercase OM).
- LPRX prior art (Adjust Consumption v1.2) also uses `UOMCode`.
- WIP_CONTENT itself uses `UomCode` (lowercase om) — confirmed via the Apriso schema. This is a real inconsistency in the Apriso schema itself: parent table is `UomCode`, child detail table is `UOMCode`.

**Proposed resolution.** Match the schema exactly per table:
- `WIP_CONTENT.UomCode` (lowercase om — matches WIP_ORDER convention)
- `WIP_CONTENT_DETAIL.UOMCode` (uppercase OM — schema fact)
- `WIP_COMPONENT.UOMCode` (uppercase OM)

Apply find-and-replace across the DDS using these table-specific casings. Document the schema oddity in `AT_CUSTOM.md` so future DDS authors don't re-fix it the wrong way.

---

## A-4. PROC.53.31 Step 1/2 and PROC.54.30 Step 2 syntax `WIP_ORDER.ProductID -> PRODUCT.DefaultUomCode` is malformed

**Gap statement.** `WIP_ORDER.ProductID → PRODUCT.DefaultUomCode` reads as a navigation from a column rather than from a table.

**Reasoning.**
- The DDS uses `WIP_OPERATION.ProductID → PRODUCT.ProductNo` and similar elsewhere consistently as "join-by-FK" shorthand. The arrow follows from a column to the joined table's column.
- The malformed instances actually mean the same thing — the FK join from `WIP_ORDER` (on its `ProductID` column) to `PRODUCT.DefaultUomCode`. The reader can resolve it but the syntax is non-standard for this DDS.

**Proposed resolution.** Replace each occurrence with: `PRODUCT.DefaultUomCode (joined via WIP_ORDER.ProductID = PRODUCT.ID)`.

Specific lines:
- PROC.53.31 Step 1: `UomCode = PRODUCT.DefaultUomCode (joined via WIP_ORDER.ProductID = PRODUCT.ID)`
- PROC.53.31 Step 2: same
- PROC.54.30 Step 2 (`UOM` field): same

---

## A-5. PROC.52.10 NOTE "append" pattern undefined

**Gap statement.** PROC.52.10 says: "If a Comment was entered and NoteID is already populated, the system appends the new Comment to the existing NOTE."

**Reasoning.**
- `NOTE` rows in Apriso are immutable text records (the standard Apriso model). Mutation in place is not the standard pattern.
- LPRX prior art does not have a parallel example in the available knowledge base.
- Two reasonable design options:
  - **Option A**: Insert a new NOTE row and re-point `WIP_CONTENT.NoteID`. Loses the prior note unless preserved separately.
  - **Option B**: Insert a new NOTE row and link via a join table (e.g. `WIP_CONTENT_NOTE`). More work.
  - **Option C**: String-concat in place with a separator (e.g. newline + timestamp + employee). Pragmatic; not strictly Apriso-standard but commonly used.
- The use case matters: scrap reports for the same lot with the same Reason Code accumulate. Each event's comment is interesting context — losing it (Option A) is a bad outcome. Option C preserves history; Option B preserves history more cleanly but requires an extension table.

**Proposed resolution (Option C).** Replace the "append" sentence with:

```
If a Comment was entered and the existing record has NoteID populated, the
system updates the existing NOTE row, setting Note = (existing Note text) +
"\n[" + (current UTC datetime, ISO 8601) + " " + (current EmployeeID
resolved to PRODUCT — i.e. the Operator's EmployeeNo) + "] " + (new Comment).
```

> **See Open Point OP-6** for confirmation of Option B vs Option C with the design lead. Option B introduces a new extension table and may not be worth the effort for an audit-trail use case where Option C is acceptable.

---

## A-6. SUBP.53 PROC.53.20 parallel routing not addressed

**Gap statement.** PROC.53.20 reads a single `DestinationOprSequenceNo`. What if multiple NEXT rows exist (parallel routing)?

**Reasoning.**
- Conceptual Design v1.1 Glossary defines "Parallel Operations" as "Executing one Operation simultaneously on two or more machines of a single Work Center." This is **same-operation parallelism on multiple machines**, not branching to multiple downstream operations.
- The DDS Assumptions list (section 1.3) does not mention sequential-only routing as an assumption.
- Apriso's standard `WIP_OPERATION_SEQUENCE` table supports multiple NEXT rows per operation (the table allows multiple rows per source op with different destinations). Some Apriso solutions use this for routing diverges (one operation feeds multiple downstream operations).
- BMA's Conceptual Design talks about a linear routing through 6 operations in the partial-production examples (Op 10 → 20 → 30 → 40 → 50 → 60). No parallel routing example is shown.
- Conclusion: BMA Conceptual Design implicitly assumes linear (single NEXT) routing. This should be stated as an assumption.

**Proposed resolution.** Add to section 1.3 Assumptions:

```
Process Order routing is linear — each operation has at most one NEXT
operation (single WIP_OPERATION_SEQUENCE row with SequenceType = "NEXT").
Routing diverges and parallel downstream operations are out of scope for
this Accelerator.
```

In PROC.53.20, after the destination read, add:

```
If multiple WIP_OPERATION_SEQUENCE rows with SequenceType = "NEXT" are
returned (which the Accelerator does not support per the section 1.3
Assumption), the system returns error: "Error! Routing for Process Order
{WipOrderNo} contains parallel downstream operations at OprSequenceNo
{current}. The Accelerator does not support diverging routing."
```

---

## A-7. PROC.52.20 Step 1 multi-match risk

**Gap statement.** PROC.52.20 Step 1 reads the good WIP_CONTENT record by `(WipOrderNo, WipOrderType, OprSequenceNo, WipContentStatus=2, WipContentClass=1, ReasonCode IS NULL, ProductID = WIP_ORDER.ProductID)`. Multiple matches possible if a previous Mode 2 cycle created additional WIP_CONTENT headers.

**Reasoning.**
- The good WIP_CONTENT record at Op N is the order's good production allocation header. Per ERP.IN.01 explosion, exactly one such row is created per (operation, finished-good product, good class, no reason code) combination.
- Mode 2 (PROC.53.30) creates a new child lot but does **not** create a new WIP_CONTENT header at Op N. The header at Op N is the same one. So at Op N, the matching tuple yields exactly one row.
- However, **co-products** (different ProductIDs at the same operation) would create multiple rows — but the predicate `ProductID = WIP_ORDER.ProductID` correctly scopes to the primary product.
- The remaining edge case: a `WipComponentID` value on a finished-good row is possible if a backflushed record is written somewhere. The `WipComponentID IS NULL` predicate adds a guard rail with no operational cost.

**Proposed resolution.** In PROC.52.20 Step 1, add `WipComponentID IS NULL` to the predicate. Updated text:

```
Step 1: The system reads the WIP_CONTENT record where:
  - WipOrderNo, WipOrderType, OprSequenceNo = current operation context
  - WipContentStatus = 2 (Finished Goods)
  - WipContentClass = 1 (Good)
  - ReasonCode IS NULL
  - WipComponentID IS NULL
  - ProductID = WIP_ORDER.ProductID

This record was created at Process Order explosion by ERP.IN.01 and
represents the order's good production allocation at this operation.
Exactly one row is expected; if zero or multiple rows are returned, the
system returns error: "Error! WIP_CONTENT integrity violation at operation
{OprSequenceNo}. Contact your supervisor."
```

---

## A-8. PROC.54.20 Step 3 ConvertUOM BC parameter mapping not specified

**Gap statement.** PROC.54.20 Step 3 uses the `ConvertUOM` BC with fallback to `PRODUCT_UOM`. BC parameter mapping not specified.

**Reasoning.**
- The standard Apriso `ConvertUOM` BC is documented with specific input parameters: `ProductID`, `FromUOMCode`, `ToUOMCode`, `Quantity`, plus an optional `ConversionFactorOverride`. Output is the converted Quantity.
- The DDS Step 3 has all the inputs in scope (`ComponentProductID`, `WipComponentUomCode`, `TargetUomCode`, `BackflushQty`).
- Just need to spell it out.

**Proposed resolution.** Replace the conversion paragraph with:

```
If WipComponentUomCode != TargetUomCode, the system invokes the standard
Apriso ConvertUOM Business Component with:
  - ProductID = ComponentProductID
  - FromUOMCode = WipComponentUomCode
  - ToUOMCode = TargetUomCode
  - Quantity = BackflushQty (from Step 2)

The BC returns the converted Quantity, which is used for the message.

If the BC raises an error (no conversion exists), the procedure aborts
the Goods Issue send and returns to the operator: "Error! Goods Issue
cannot be sent. UOM conversion missing for component {ProductNo} from
{WipComponentUomCode} to {TargetUomCode}. Configure PRODUCT_UOM for this
product before retrying production reporting."
```

---

## A-9. No transaction history writes specified for raw-write path

**Gap statement.** PROC.52.20/30, PROC.53.21–23, PROC.53.30/31 do not specify `TRANSACTION_HISTORY_WIP` writes for the raw-write implementation path. BC route handles automatically.

**Reasoning.**
- LPRX prior art (Adjust Consumption v1.2 and PRQ docs) is consistent: when raw writes are used, `TRANSACTION_HISTORY_WIP` is written explicitly by the procedure. The BC route is preferred.
- Spelling out the transaction history columns for every raw-write procedure would more than double the length of SUBP.52–53. The standard Apriso `TRANSACTION_HISTORY_WIP` schema has many columns (TransactionTypeID, ActivityTime, EmployeeID, etc.).
- The cleaner approach is to standardise on the BC route and remove the raw-write alternative — the BC is more robust, writes history correctly, and emits transaction events. The DDS already lists the BCs (UpdateWipContent, UpdateWipLotNoStatus, AddGenealogy_v2, ReportProduct_v3) as preferred per the Implementation notes.

**Proposed resolution.** Promote the BC route from "Implementation note" to authoritative. Add a single statement at the top of SUBP.52 (and again at SUBP.53):

```
Implementation choice (authoritative):

The procedures in this sub-process MUST be implemented via the standard
Apriso Business Components — UpdateWipContent (or ReportProduct_v3),
UpdateWipLotNoStatus, AddGenealogy_v2, CreateLotNumber. Direct table
writes are not permitted. The BC route writes TRANSACTION_HISTORY_WIP
and emits transaction events automatically; the raw-write alternative
would require explicit history writes that this DDS does not specify.
```

Remove the per-procedure "raw-write" alternatives and the standalone Implementation notes. This shortens SUBP.52/53 substantially and removes ambiguity.

---

## A-10. SUBP.51–54 do not declare formal Inputs/Outputs sections

**Gap statement.** Per LPRX style each SUBP should declare formal inputs and outputs at the top.

**Reasoning.**
- LPRX prior art: each SUBP starts with a Description, Triggers, Inputs, Outputs, Workflow. The Inputs section enumerates each parameter passed in (with type), the Outputs enumerates side effects.
- This DDS has Description and Triggers but no explicit Inputs/Outputs sections. Inputs are inferred from procedure body.
- This is a style gap not a logic gap — but it makes the DDS harder to consume.

**Proposed resolution.** Add to each of SUBP.50–54 (under Triggers, before Workflow) two sections:

```
### Inputs
- (parameter list with types and source)

### Outputs
- (table writes and ERP messages, listed)
```

Sample for SUBP.50:

```
### Inputs
- Active lot (string) — from POC040 header Batch dropdown
- ReportedGoodQty (decimal) — from POC040.10 Good Quantity input
- ReportedScrapQty (decimal) — from POC040.10 Scrap Quantity input
- ReasonCode (string, optional) — from POC040.10 Reason Code dropdown
- Comment (string, optional) — from POC040.10 Comment text area
- WipOrderNo, WipOrderType, OprSequenceNo (session) — current operation context
- BATCH_SPLITTING_MODE (session) — from SUBP.07

### Outputs
- WIP_CONTENT, WIP_CONTENT_DETAIL — written via SUBP.52 / SUBP.53
- WIP_LOT_NO_STATUS, WIP_LOT_NO_STATUS_HISTORY — written via SUBP.52 / SUBP.53
- WIP_ORDER_LOT — written for Mode 2 child lots via SUBP.53
- LOT_NO — created for Mode 2 child lots via SUBP.53
- GENEALOGY, GENEALOGY_DETAIL — written via SUBP.52 (component) and SUBP.53 (lot-split, Mode 2 only)
- ERP messages — ERP.OUT.10 always, ERP.OUT.30 conditional on bulk components, ERP.OUT.40 conditional on END operation
```

Apply the same pattern to SUBP.51 (read-only — no Outputs section, just a "Returns: validation pass | error" line), SUBP.52, SUBP.53, SUBP.54.

---

## A-11. No test cases defined

**Gap statement.** No test cases anywhere in the DDS.

**Reasoning.**
- LPRX delivery pattern: test cases sit in a separate companion document (`* - Test Cases - vN.docx`) rather than inline in the DDS. The reasoning is that test cases evolve at a different cadence and have different reviewers (QA vs design lead).
- Inline test-case sections clutter the DDS and double the maintenance burden.

**Proposed resolution.** Create a separate document `Batch Manufacturing Accelerator - DDS - PRD - Process Order Console - Test Cases - v0.1.docx` with one test scenario per validation/procedure. Out of scope for this gap-resolution file but flagged here as the path forward.

> **See Open Point OP-7** for confirmation of inline vs separate test-case document with the design lead.

---

## A-12. SUBP.53 Mode 2 child-lot vs WIP_CONTENT header reuse semantics unclear

**Gap statement.** PROC.53.30 generates a new child lot per Mode 2 partial report. PROC.53.21 Step 1 upserts the WIP_CONTENT header at Op N+1. Are these consistent?

**Reasoning.**
- Trace through Mode 2 with two partial reports of 50kg each (Conceptual Design example):
  - **First partial report**: PROC.53.30 generates Child Lot A. PROC.53.30 Step 4 (which uses the same upsert pattern as PROC.53.21 Step 1) finds no existing WIP_CONTENT header at Op N+1 → creates one with `QuantityAllocated = 50`. PROC.53.30 Step 5 inserts `WIP_CONTENT_DETAIL` with `LotNo = Child Lot A`.
  - **Second partial report**: PROC.53.30 generates Child Lot B. PROC.53.30 Step 4 finds the existing WIP_CONTENT header → updates `QuantityAllocated = 50 + 50 = 100`. PROC.53.30 Step 5 inserts a new `WIP_CONTENT_DETAIL` with `LotNo = Child Lot B`.
- Result: one WIP_CONTENT header at Op N+1 with multiple WIP_CONTENT_DETAIL rows (one per child lot). This is internally consistent and matches the standard Apriso many-detail-rows-per-header pattern.
- The confusion in the current DDS text is not a logic error — it's a clarity gap. State the model explicitly.

**Proposed resolution.** Add to SUBP.53 Description:

```
Note on data shape at Op N+1 in Mode 2:

A single WIP_CONTENT header at Op N+1 carries the cumulative allocated
quantity across all child lots. Each child lot has its own WIP_CONTENT_DETAIL
row hanging off that single header. This allows the next operation to see
the total allocated quantity in one row and the per-lot breakdown in detail
rows, matching the standard Apriso model.
```

---

## A-13. PROC.53.30 Step 1 CreateLotNumber sequence config location not specified

**Gap statement.** The BC is referenced but the LOT_NO sequence configuration (prefix, format) location is not specified.

**Reasoning.**
- The standard Apriso `LOT_NO` sequence is configured in the `SEQUENCE` table — typically with a record keyed `LOT_NO` carrying a prefix, length, and current value.
- The Conceptual Design v1.1 does not specify the prefix. The DDS PROC.53.30 mentions "prefix configurable, default 'L'" but doesn't reference the configuration location.
- LPRX prior art keys this off `SEQUENCE.SequenceName = 'LOT_NO'` with the prefix in `SEQUENCE.Prefix` (or similar).

**Proposed resolution.** Add a Configuration sub-section in section 2 (after BATCH_SPLITTING_MODE):

```
### LOT_NO Sequence

The system uses the standard Apriso LOT_NO sequence to generate child lot
numbers in WIP Batch Splitting Mode 2 (see SUBP.53 PROC.53.30).

Configuration is in the SEQUENCE table:
  - SequenceName = "LOT_NO"
  - Prefix = "L" (default; configurable per facility)
  - NextValue = (auto-incremented)

Configuration steps:
  - Open the System Sequences M&M screen.
  - Locate or create the LOT_NO sequence.
  - Set the Prefix as required by the facility's lot-numbering convention.
  - Set the initial value if seeding from a known starting point.
```

> **See Open Point OP-8** for confirmation of the exact `SEQUENCE` column names with the BMA author. The standard names vary across Apriso versions.

---

## A-14. TEST.51.E active-lot scoping for components is ambiguous

**Gap statement.** "for the active lot" — is this scoped to all consumption at this operation, or only consumption tied to the active produced lot?

**Reasoning.**
- The Components Tab DDS is referenced but not yet available in the knowledge base. From the Setup Tab DDS v1.0 SUBP.20 (Consume Setup Component), consumption is recorded against the operation (`WipOrderNo, WipOrderType, OprSequenceNo`) without an explicit produced-lot linkage on the WIP_CONTENT_DETAIL row. The component lot is on `WIP_CONTENT_DETAIL.LotNo`; the produced-lot linkage is implicit through genealogy.
- The standard Apriso Components Tab pattern records consumption against the operation. The produced-lot scoping in TEST.51.E text is thus an over-narrow constraint — there is no per-produced-lot consumption record to scope to.
- The intent of TEST.51.E is to detect "did the operator try to report more produced quantity than they actually consumed?" Component consumption is operation-scoped, not produced-lot-scoped — so the validation should sum across the operation, not the active lot.
- This means **"for the active lot" in TEST.51.E refers to the produced (finished-good) lot context but the sum is over operation-scoped component consumption**. The text needs to disambiguate.

**Proposed resolution.** Already covered in C-2 — the TEST.51.D replacement text says "the system reads the corresponding WIP_CONTENT_DETAIL entries for the active lot and sums InputBalance to calculate the total consumed component quantity for this lot." That phrasing is still ambiguous. Tighten further:

```
TEST.51.D – Reported quantity within consumed quantity?

The system reads WIP_CONTENT for this operation (WipOrderNo, WipOrderType,
OprSequenceNo) where WipContentStatus = 1 (Components) to identify
component content records.

For each such record, the system reads the corresponding WIP_CONTENT_DETAIL
entries (all of them, regardless of produced-lot context — component
consumption is recorded operation-wide) and sums InputBalance to calculate
the total consumed component quantity at this operation.

[rest of test as in C-2]
```

This decouples component-consumption sums from the produced lot context. Genealogy linking the produced lot to consumed component lots is written separately by SUBP.52 PROC.52.30.

> **See Open Point OP-9** for confirmation against the Components Tab DDS once it becomes available — if Components Tab does scope consumption per produced lot, this resolution must be revisited.

---

# Minor / cosmetic gaps

## M-1. Implementation notes interleaved with procedure body

**Gap statement.** PROC.52.20, PROC.52.30, PROC.53.31 mix Implementation notes with procedure body.

**Resolution.** Resolved by A-9 above — promote BC route to authoritative, remove the Implementation note paragraphs.

---

## M-2. POC040 Batch dropdown refresh hook not specified

**Gap statement.** "Refreshes after each Report Production event in Mode 2" — but doesn't specify the event hook.

**Reasoning.**
- The dropdown's data source is queried on screen load (per the standard Apriso FlexPart pattern). For a refresh after SUBP.50 returns, an explicit action-flow trigger is needed.

**Proposed resolution.** In the POC040 Header table for the Batch dropdown, replace the current "Refreshes after each Report Production event in Mode 2..." text with:

```
Refresh behavior: On SUBP.50 success, the dropdown re-queries its data source
(WIP_ORDER_LOT joined to WIP_LOT_NO_STATUS for the current operation, scoped
to ProgressStatus IN (33, 21)). The currently-selected lot remains selected
unless it is no longer in the result set.

In Mode 2, this refresh causes newly-generated child lots to appear in the
dropdown, but the current selection (the parent lot, until exhausted) is
preserved. The operator manually switches to a different lot via the
dropdown if required.
```

---

## M-3. POC040 Batch dropdown initial-value rule on first Mode 2 report ambiguous

**Gap statement.** Mode 2 description says initial value is "the most recently generated child lot for Mode 2" but on first report (no child lot yet), the active lot is the parent.

**Reasoning.**
- `WIP_ORDER_LOT.PrimaryLotNo` = 1 marks the parent lot; child lots have `PrimaryLotNo = 0` per SUBP.53 PROC.53.30 Step 2.
- On screen open before any Mode 2 split has happened, only the parent lot exists in the result set; that becomes the initial value naturally.
- The current text just needs to be tightened to say so.

**Proposed resolution.** Replace the Initial value bullet with:

```
Initial value:
  - On screen open: the lot in the result set with the lowest LotNo
    alphabetically (Mode 1 / Mode 3) — typically the parent lot since
    no child lots have been generated. For Mode 2 specifically, this is
    always the parent lot (PrimaryLotNo = 1) because no child lots can
    exist before the first SUBP.50 cycle completes.
  - After each subsequent SUBP.50 success in Mode 2: the lot in the
    result set with the highest WIP_ORDER_LOT.ID (i.e. the most recently
    generated lot — typically the new child lot just created).
```

---

## M-4. POC040.10 Reason Code conditional-required validation hook unspecified

**Gap statement.** Reason Code is described as "Required input only if the scrap quantity input value is greater than 0." But no validation hook is specified.

**Resolution.** In the Reason Code row of the POC040.10 Content table, replace the description with:

```
Behavior:
  - Always visible.
  - Disabled when Scrap Quantity = 0; enabled when Scrap Quantity > 0.
  - Required when Scrap Quantity > 0; the Confirm button is disabled until
    a Reason Code is selected.
  - Inline validation message when required and empty: "Reason Code is
    required when Scrap Quantity is greater than zero."
```

---

## M-5. Diagrams dropped in conversion

**Gap statement.** All 6 SUBP.50–54 diagrams plus the popup mockup were dropped in conversion.

**Resolution.** Verify against the original `.docx` after each gap fix is incorporated. The diagrams will need to be re-rendered after the C-1 / C-3 / A-1 / A-9 changes above; recommended order is: apply text changes, regenerate diagrams from text, then re-render to docx. This is out of scope for this gap-resolution file.

---

## M-6. Open Points table empty

**Gap statement.** Table 4 (Open Points) on page 44 is empty despite multiple unresolved items.

**Resolution.** Populate Table 4 with the OP-1 through OP-9 items listed in the Open Points section of this file (below).

---

# Open Points

The following items could not be resolved with the available evidence. Each requires a project-level decision or input from a specific stakeholder.

| ID | Item | Owner | Source gap |
|---|---|---|---|
| **OP-1** | Choose between `AT_WAREHOUSE.SAPWarehouse` extension table vs `UNIT_CHARACTERISTIC` of the WAREHOUSE unit. Both are valid; `AT_WAREHOUSE` is more typed and queryable; `UNIT_CHARACTERISTIC` matches existing BMA convention (`BATCH_SPLITTING_MODE`). Decision affects ERP.OUT.30 and ERP.OUT.40 interface DDSes. | BMA design lead | C-4 |
| **OP-2** | Confirm operator-facing decimal precision for Good and Scrap Quantity in POC040.10. LPRX precedent is `Decimal(28, 3)`. Pharma may need 4-5 places. Should this be facility-configurable? | BMA design lead + first BMA project lead | C-5 |
| **OP-3** | Confirm SUBP.54 transaction model — should ERP.OUT.10/30/40 fire under a single transaction with rollback semantics, or are individual asynchronous sends acceptable per the current pattern? Affects how PROC.54.20 Step 2 (and other failure paths) propagate errors. | BMA design lead + ERP integration lead | C-7 |
| **OP-4** | Path A (update `WIP_OPERATION.ActualDurationSeconds` from SUBP.30/80) vs Path B (update ERP.OUT.10 contract column source) for `RunningTime`. Path A is recommended. Confirm with ERP.OUT.10 v0.1 author. | ERP.OUT.10 v0.1 author + BMA design lead | C-9 |
| **OP-5** | Confirm ERP.OUT.40 v0.1 contract column source for `Quantity`. Recommend `WIP_CONTENT_DETAIL.TotalProcessed` per lot at the END operation (matches DDS, matches Conceptual Design intent). | ERP.OUT.40 v0.1 author | C-10 |
| **OP-6** | NOTE comment-aggregation pattern. Option B (extension table) preserves history cleanest but adds schema. Option C (string-concat with timestamp) is pragmatic but non-standard. | BMA design lead | A-5 |
| **OP-7** | Test cases — inline in DDS (rare) vs separate companion document `* - Test Cases - vN.docx` (LPRX pattern). | BMA design lead + QA lead | A-11 |
| **OP-8** | Confirm exact `SEQUENCE` table column names for the `LOT_NO` sequence configuration in Apriso 2025 (column names vary across versions). | BMA author with dev-env access | A-13 |
| **OP-9** | Confirm Components Tab DDS once available: does it scope component consumption per produced lot, or operation-wide? If per-lot, the TEST.51.D resolution in C-2 / A-14 must be revised. | Components Tab DDS author | A-14 |

---

_End of gap resolution document._
