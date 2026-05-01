# DDS Analysis — Batch Manufacturing Accelerator: Process Order Console

**Date:** 2026-04-29
**Analyst:** Claude (dds-analysis skill)
**Module type:** Production & Reconciliation — Operator Execution Console
**Client:** Andea Solutions / LPRX
**DDS version analysed:** 0.2 (2026-04-28)
**Schema version:** Apriso 2025

---

## 1. Document Inventory

### Structure

| Section | Present | Notes |
|---|---|---|
| Introduction — Description, Prerequisites, Assumptions | ✅ | Complete and detailed |
| Configuration | ✅ | 4 items: Work Center Machines, Employee Role, ASP\_LABOR\_TRACKING\_MODE, BATCH\_SPLITTING\_MODE |
| Section 2.3 AD\_POC040\_TABS\_CFG | ⚠️ | Listed in Table of Contents but body section is missing from document |
| Workflow — Screen descriptions (POC010, POC030, POC040) | ✅ | All three screens present |
| Sub-Processes (SUBP.05–SUBP.80) | ✅ | 16 sub-processes documented |
| Test cases (standalone register) | ❌ | No dedicated test case section; TEST steps are embedded in sub-processes only |
| Open Points table | ✅ (empty) | Table structure present; no entries logged |
| References | ⚠️ | Placeholder only — no real document references populated |
| Diagrams | ⚠️ | All figures removed by MD conversion; cannot validate from file |

### Procedures and Sub-Processes

16 sub-processes total:

| Sub-Process | Title |
|---|---|
| SUBP.05 | Initialize POC010 — Read Labor Tracking configuration |
| SUBP.06 | Filter Work Centers for Selected Department |
| SUBP.07 | Initialize POC040 — Batch Splitting Mode + IsFirstOperation flag |
| SUBP.10 | Assign Machine |
| SUBP.20 | Start Operation |
| SUBP.30 | Hold Operation |
| SUBP.40 | Resume Operation |
| SUBP.50 | Report Production (orchestrator) |
| SUBP.51 | Validate Report Production |
| SUBP.52 | Record Production at Op N |
| SUBP.53 | Allocate Quantity to Op N+1 |
| SUBP.54 | Send ERP Outbound Messages |
| SUBP.60 | Validate Labor Tracking |
| SUBP.65 | Labor Tracking Control |
| SUBP.70 | Validate Order Operation Status |
| SUBP.80 | Complete Operation |

### Screens and Popups

| ID | Type | Notes |
|---|---|---|
| POC010 | Main screen | Department + Work Center selection |
| POC030 | Main screen | Process Operation List |
| POC040 | Main screen | Process Order Execution |
| POC030.01 | Popup | Assign Machine |
| POC050.01 | Popup | Report Production (section name conflicts with in-text reference POC040.10 — see gap) |

---

## 2. Data Model Analysis

### Validation Approach

Tables validated against the Apriso 2025 schema index (00\_INDEX.md) and cluster files (01\_WIP.md, 02\_PROCESS.md, 05\_RESOURCE.md, 06\_LABOR.md, 12\_INVENTORY.md) available in the local knowledge base. The full `columns.txt` file (55 MB) was not loaded in full; column-level validation was performed against cluster detail descriptions and the BMA Data Model document (v1.1).

---

### Table-by-Table Validation

```
Table: WIP_ORDER
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, WorkOrderStatus, ProgressStatus,
                      ActualStartDate, ActualCompletionDate, OrderQuantity,
                      CompletedQuantity, UomCode, ReleasedFacility, ProductID
  Column gaps: None identified
  Notes: CompletedQuantity increment in PROC.52.20 Step 4 is explicitly scoped
         to END operation only — correct per ERP.OUT.40 contract. Well-handled.

Table: WIP_OPERATION
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, OperationStatus,
                      ProgressStatus, ActualStartDate, ActualCompletionDate,
                      WorkCenter, ScheduledStartDate, ScheduledCompletionDate,
                      PreviousSequenceNo, NextSequenceNo
  Column gaps: None identified
  Notes: PreviousSequenceNo/NextSequenceNo correctly noted in schema as NULL = 
         first/last operation — consistent with BMA data model.

Table: WIP_OPERATION_SEQUENCE
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, SequenceType
                      (FIRST/END/NEXT/PREVIOUS), DestinationOprSequenceNo,
                      DestinationWipOrderNo, DestinationWipOrderType,
                      SequencingGroup
  Column gaps: None identified
  Notes: Usage throughout SUBP.07, SUBP.20, SUBP.50–SUBP.54, SUBP.80 is
         consistent with the interface DDS definition.

Table: WIP_OPERATION_STEP
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, SequenceNo,
                      StepName, OperationActivityType, ProgressStatus,
                      ActualStartDate
  Column gaps: None identified
  Notes: Used in PROC.20.40 / PROC.20.50 to create Setup and Running step
         records. Correctly scoped to Setup Tab configuration flag.

Table: WIP_CONTENT
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, WipContentStatus,
                      WipContentClass, ProductID, UomCode, WipComponentID,
                      QuantityAllocated, TotalProcessed, OutputBalance,
                      ReasonCode, NoteID
  Column gaps: None identified
  Notes: Three-way split (Good/Scrapped/Component) handled correctly.
         PROC.52.10 scrap ledger decrement logic is well specified.

Table: WIP_CONTENT_DETAIL
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipContentID, ProductID, LotNo, UOMCode, TotalProcessed,
                      OutputBalance, Active
  Column gaps: None identified
  Notes: Per-lot detail correctly distinguished from header-level aggregates.

Table: WIP_LOT_NO_STATUS
  Schema status: ✅ Validated — Cluster 01_WIP (inferred)
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, StepSequenceNo,
                      LotNo, ProductID, ProgressStatus
  Column gaps: None identified
  Notes: StepSequenceNo IS NULL scoping (PROC.52.20 Step 5) explicitly prevents
         matching step-level rows — correct defensive pattern.

Table: WIP_LOT_NO_STATUS_HISTORY
  Schema status: ⚠️ USAGE WARNING — not found in Cluster 01_WIP table listing
  Columns referenced: FromProgressStatus, ToProgressStatus, ChangedOn, ChangedBy,
                      DurationInSeconds
  Column gaps: Entire table unconfirmed in schema index
  Notes: Referenced in PROC.52.20 Step 5 as required write alongside
         WIP_LOT_NO_STATUS update. If this table does not exist in Apriso 2025,
         the standard BC UpdateWipLotNoStatus should be used instead (it handles
         history internally). Recommend confirming table existence before
         implementing as a raw write.

Table: WIP_ORDER_LOT
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, LotNo, ProductID, OrderQuantity,
                      PrimaryLotNo
  Column gaps: None identified
  Notes: PrimaryLotNo = 0 for child lots (Mode 2) — consistent with schema note
         PrimaryLotNo=1 = original lot.

Table: WIP_REQ_RESOURCE
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, ResourceName,
                      ResourceType, ResourceID
  Column gaps: None identified
  Notes: Merge (upsert) pattern in PROC.10 is correct for machine assignment.

Table: WIP_COMPONENT
  Schema status: ✅ Validated — Cluster 01_WIP
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, ComponentID,
                      IssuedQuantity, UOMCode
  Column gaps: None identified
  Notes: Used for backflush calculation in SUBP.54. Bulk detection via
         PRODUCT.LotTrackingCode = 0 is correctly sourced through COMPONENT join.

Table: LITE_LABOR
  Schema status: ❌ NOT FOUND in schema — [SCHEMA GAP]
  Columns referenced: EmployeeID, WipOrderNo, WipOrderType, OprSequenceNo,
                      WorkCenter, ResourceName, ResourceType, Facility,
                      StartTime, EndTime, LaborStatus, DurationInSeconds
  Column gaps: Entire table unconfirmed — not listed in Cluster 06_LABOR
               (which contains: LABOR, LABOR_DETAIL, LABOR_HOURS, etc.)
  Notes: LITE_LABOR is used as a lightweight operation-level labor interval
         table throughout SUBP.20, SUBP.30, SUBP.40, SUBP.54, SUBP.80.
         The standard LABOR table has a different schema (requires LaborType,
         StartTimeLocal, TimeZoneID, Shift, WorkPeriod — per Clock-In-Out DDS).
         LITE_LABOR appears to be a project-specific custom table.
         CRITICAL: If custom, it must be defined in AT_CUSTOM.md and included
         in the DDS Data Model section. Currently absent from both.

Table: LABOR
  Schema status: ✅ Validated — Cluster 06_LABOR
  Columns referenced: LaborStatus, WorkCenter, EmployeeID, WipOrderNo,
                      WipOrderType, OprSequenceNo, Facility, StartTime, EndTime
  Column gaps: None identified
  Notes: Used in SUBP.60 (TEST.60.B) and SUBP.65 for clock-in validation.
         The Clock-In-Out DDS confirms LABOR requires additional fields
         (LaborType, StartTimeLocal, TimeZoneID, Shift, WorkPeriod) not
         referenced in SUBP.65 PROC.65.10. This is a partial write — acceptable
         if LABOR allows nullable columns for those fields, but should be
         explicitly noted.

Table: GENEALOGY
  Schema status: ❌ NOT FOUND in schema index — [SCHEMA GAP]
  Columns referenced: ParentProductID, ParentLotNo, ProductID, LotNo,
                      Quantity, UomCode, Active
  Column gaps: Entire table unconfirmed — not listed in any cluster
  Notes: Used extensively in SUBP.52 (PROC.52.30) and SUBP.53 (PROC.53.31).
         Likely a standard Apriso table but not appearing in the available
         cluster index. Validate against live schema before implementing
         as raw writes. The BC route (AddGenealogy_v2) is recommended in
         the DDS and would bypass the need for direct table validation.

Table: GENEALOGY_DETAIL
  Schema status: ❌ NOT FOUND in schema index — [SCHEMA GAP]
  Columns referenced: GenealogyID, Quantity, UomCode, WipOrderNo, WipOrderType,
                      OprSequenceNo, WorkCenter, WipComponentID, ReasonCode
  Column gaps: Entire table unconfirmed
  Notes: Same as GENEALOGY above. BC route strongly recommended.

Table: LOT_NO
  Schema status: ✅ Validated — Cluster 12_INVENTORY
  Columns referenced: LotNo, ProductID, Active
  Column gaps: None identified
  Notes: CreateLotNumber BC is the recommended route in PROC.53.30. BC route
         is preferred — avoids needing to manage the SEQUENCE table directly.

Table: WAREHOUSE
  Schema status: ✅ Validated — Cluster 12_INVENTORY
  Columns referenced: Facility, WarehouseType, SAPWarehouse
  Column gaps: SAPWarehouse — [USAGE WARNING] non-standard column name.
               Standard Apriso column is typically Warehouse or WarehouseCode.
               Confirm exact column name in live schema before use in PROC.54.20
               and PROC.54.30.
  Notes: WarehouseType = 8 (Production Warehouse) — validate this enumeration
         value in the WAREHOUSE_TYPE or equivalent lookup.

Table: REASON_CODE
  Schema status: ✅ Validated — Cluster 08_SYSTEM (inferred)
  Columns referenced: ReasonCode, ReasonType
  Column gaps: None identified
  Notes: ReasonType = 13 (Scrap) — validate this enumeration value against
         live system configuration.

Table: WORK_CENTER
  Schema status: ✅ Validated — Cluster 05_RESOURCE
  Columns referenced: WorkCenter, WorkCenterName (SUBP.06)
  Column gaps: WorkCenterName — [USAGE WARNING] SUBP.06 PROC.06.10 references
               WORK_CENTER.WorkCenterName as the tile display value with
               WORK_CENTER.WorkCenter as fallback. Standard Apriso schema uses
               WorkCenter as the code field; a separate description/name field
               may be WorkCenterDesc or accessed via TEXT_TRANSLATION. Confirm
               column name.
  Notes: POC010 and POC030 correctly use TEXT_TRANSLATION (medium translation)
         as the primary display with WORK_CENTER.WorkCenter as fallback.
         SUBP.06 uses WorkCenterName directly — inconsistent with screen spec.

Table: EQUIPMENT
  Schema status: ✅ Validated — Cluster 05_RESOURCE
  Columns referenced: Equipment, EquipmentType, ResourceID
  Column gaps: None identified
  Notes: EquipmentType = 2 (Machine) consistently applied throughout.

Table: EMPLOYEE, EMPLOYEE_ROLE, EMPLOYEE_WORK_CENTER
  Schema status: ✅ Validated — Cluster 05_RESOURCE
  Columns referenced: EmployeeID, Department, Facility, Role
  Column gaps: None identified

Table: SYSTEM_PARAMETER_VALUE
  Schema status: ✅ Validated — Cluster 08_SYSTEM (inferred)
  Columns referenced: ParameterName, ParameterValue
  Column gaps: None identified

Table: PRODUCT
  Schema status: ✅ Validated — standard
  Columns referenced: ProductNo, ProductRevision, LotTrackingCode,
                      DefaultUomCode, TextID
  Column gaps: None identified

Table: NOTE
  Schema status: ⚠️ USAGE WARNING
  Columns referenced: NoteID (referenced as FK in WIP_CONTENT)
  Notes: NOTE table is referenced implicitly via WIP_CONTENT.NoteID in
         PROC.52.10, but no explicit insert specification is given for the
         NOTE table itself. The DDS says "inserts a new NOTE row" but does
         not specify NOTE table columns, required fields, or the insert
         procedure. [FORMAT GAP — see Section 3]

Table: TRANSACTION_HISTORY_WIP
  Schema status: ⚠️ USAGE WARNING
  Columns referenced: Not specified
  Notes: Referenced as a requirement for raw-write implementations in
         PROC.52.20 implementation note. No columns, insert logic, or
         specification provided. If raw writes are used, this table write
         must be fully specified.
```

---

## 3. Document Format

### Assessment Against DDS Standards

**Required sections — verdict:**

| Section | Expected | Present | Verdict |
|---|---|---|---|
| Document header (version, date, authors) | Yes | Yes | ✅ |
| Introduction / Description | Yes | Yes | ✅ |
| Prerequisites | Yes | Yes | ✅ |
| Assumptions | Yes | Yes | ✅ |
| Configuration | Yes | Yes | ✅ |
| Screen descriptions with mockups | Yes | Yes (images removed in conversion) | ⚠️ |
| Screen action flows | Yes | Partially — defined for POC010, POC030; POC040 action flow references SUBP.60 but is not fully written out | ⚠️ |
| Data Model section | **No** | **Missing entirely** | ❌ [FORMAT GAP] |
| Sub-process definitions | Yes | Yes — 16 sub-processes | ✅ |
| Test case register | Yes | **Absent** — TEST steps embedded in sub-processes only | ❌ [FORMAT GAP] |
| Open Points | Yes | Present (empty) | ✅ |
| References | Yes | Placeholder only | ⚠️ [FORMAT GAP] |

### Specific Format Gaps

**[FORMAT GAP-01] Data Model section absent.**
The DDS contains no dedicated Data Model section documenting the tables, columns, relationships, and custom objects used by the solution. This is a mandatory DDS section for any Production module. All table usage is scattered across sub-process descriptions and screen specifications with no consolidated reference. A developer cannot build without a structured data model view.

**[FORMAT GAP-02] Test case register absent.**
TEST steps are embedded inside sub-process descriptions, which is acceptable for developer reference, but there is no standalone test case register that maps each TEST step to a test scenario, expected outcome, and pass/fail criteria. Required for QA and UAT execution.

**[FORMAT GAP-03] Section 2.3 AD\_POC040\_TABS\_CFG missing from body.**
The Table of Contents references Section 2.3 "AD\_POC040\_TABS\_CFG" but the section body does not appear in the document. The Advanced Determination is referenced in PROC.07.20 and TEST.20.D but is never fully specified: its inputs, outputs, and evaluation logic are absent. This blocks implementation of the Setup Tab visibility logic.

**[FORMAT GAP-04] POC040 Screen Action Flow incomplete.**
The POC040 section references "SUBP.60" in its action flow figure caption but the action flow itself is an image (removed in conversion). Unlike POC010 and POC030, there is no textual specification of the POC040 action flow sequence — which sub-processes are triggered in which order for each footer button. The orchestration logic must be reconstructed from individual sub-process descriptions.

**[FORMAT GAP-05] References section unpopulated.**
References lists only a placeholder. At minimum, this section should reference: ERP.IN.01 (Process Order download), ERP.OUT.10 / ERP.OUT.20 / ERP.OUT.30 / ERP.OUT.40 (outbound interfaces), Clock-In-Out DDS, Work Instructions DDS, Setup Tab DDS, Parameters DDS, and the BMA Data Model document.

**[FORMAT GAP-06] LITE_LABOR not declared as custom table.**
LITE_LABOR is used throughout the document as if it were a known table, but it does not appear in the Apriso 2025 schema. It is not declared in AT\_CUSTOM.md nor documented in any DDS data model section. If it is a project-specific table, it must be formally declared.

**[FORMAT GAP-07] NOTE table write not specified.**
PROC.52.10 states "the system inserts a new NOTE row" but does not specify the NOTE table structure, required fields, or the exact insert statement. A developer cannot implement this without a full specification.

**[FORMAT GAP-08] Naming inconsistency — Report Production popup.**
The popup is named "POC050.01" in the section header within SUBP.50, but is referenced as "POC040.10" in the footer specification of POC040 and in the action trigger descriptions. One of these names is wrong. The popup logically belongs to POC040 and should be named accordingly.

---

## 4. Business Logic and Functionalities

### What this module does

The Process Order Console is the operator's primary execution interface for batch manufacturing operations. It provides a guided three-screen navigation flow: Work Centre selection (POC010) → operation selection (POC030) → operation execution (POC040). The console manages the full lifecycle of a single WIP operation: start, hold, resume, production reporting, and complete.

Production reporting is the most complex flow, orchestrated by SUBP.50 across four child sub-processes: validation (SUBP.51), production recording at the current operation (SUBP.52), forward quantity allocation with optional lot generation (SUBP.53), and ERP outbound messaging (SUBP.54).

### Key decision points and branching conditions

| Decision | Condition | Branch outcome |
|---|---|---|
| Labor Tracking mode | ASP\_LABOR\_TRACKING\_MODE = ENABLED / DISABLED | Gate all lifecycle actions vs. allow without clock-in |
| First operation flag | IsFirstOperation = YES / NO | Update WIP\_ORDER to Started + send ERP.OUT.20 STARTED vs. skip |
| Setup Tab configured | AD\_POC040\_TABS\_CFG includes Setup Tab | Create Setup + Running steps vs. Running step only |
| Last operation | WIP\_OPERATION\_SEQUENCE SequenceType = END | Skip SUBP.53 forward allocation; trigger GR conditions |
| Batch Splitting Mode | Mode 1 / 2 / 3 | Full vs. partial + new lot vs. partial + same lot allocation |
| Scrap quantity > 0 | Operator input | Create scrap WIP\_CONTENT + decrement good QuantityAllocated |
| All lots declared | All WIP\_CONTENT QuantityAllocated = 0 | Trigger Goods Receipt (ERP.OUT.40) |
| Backflush components | PRODUCT.LotTrackingCode = 0 | Send Goods Issue (ERP.OUT.30) |
| All operations complete | All WIP\_OPERATION.OperationStatus = 5 | Complete Process Order + send ERP.OUT.20 COMPLETED |

### Execution trigger

Manual — operator navigates to POC040 via POC010 → POC030. All lifecycle actions are operator-initiated via footer buttons.

### Outputs and downstream effects

- WIP\_ORDER, WIP\_OPERATION status transitions
- WIP\_CONTENT / WIP\_CONTENT\_DETAIL updated at each Report Production event
- WIP\_LOT\_NO\_STATUS transitions per lot per operation
- LITE\_LABOR intervals opened/closed for operation tracking
- LABOR records opened/closed for work centre clock-in validation
- GENEALOGY + GENEALOGY\_DETAIL written for component and lot-split traceability
- ERP outbound: ERP.OUT.10 (Op Confirmation), ERP.OUT.20 (Order Status), ERP.OUT.30 (Goods Issue), ERP.OUT.40 (Goods Receipt)

### Logic gaps

**[LOGIC GAP-01] SUBP.60 vs. SUBP.65 — duplicate responsibility, unclear orchestration.**
Both SUBP.60 and SUBP.65 validate that an operator is clocked in at the work centre (identical TEST logic: LABOR.LaborStatus = 1, LABOR.WorkCenter = current). SUBP.60 is described as a pure validation gate (exits on pass); SUBP.65 additionally creates or closes LABOR records. The triggers section of SUBP.60 and SUBP.65 both claim to be called from the same actions (Start, Hold, Resume, Complete via POC040). The actual orchestration sequence — whether SUBP.60 is called first and then SUBP.65, or whether SUBP.65 replaces SUBP.60, or whether each button calls one or the other — is never explicitly defined. The POC040 action flow diagram would resolve this but is unavailable. This ambiguity will cause inconsistent implementation.

**[LOGIC GAP-02] TEST.70.B START validation conflicts with multi-operation order logic.**
SUBP.70 TEST.70.B states: Action = START → Order status must equal 1 (New). However, when a downstream operation is started (IsFirstOperation = NO), the Process Order is already in status 2 (Started) — set by a previous operation's PROC.20.10. The TEST.70.B check would therefore always fail for any operation that is not the first. This appears to be a logic error: for START on a non-first operation, Order status should be 2 (Started), not 1 (New).

**[LOGIC GAP-03] SUBP.30 references wrong procedure number.**
In SUBP.30 TEST.30.A: "If ProgressStatus = 21 (In Progress), then call PROC.40.10 to update operation progress to held." The reference is PROC.40.10 — which belongs to SUBP.40 (Resume). The correct reference should be PROC.30.10. This is either a copy-paste error or a structural mistake that would cause a developer to implement the wrong procedure.

**[LOGIC GAP-04] SUBP.65 PROC.65.10 does not populate required LABOR columns.**
Per the Clock-In-Out DDS, a LABOR record requires: LaborType, StartTimeLocal, TimeZoneID, Shift, and WorkPeriod in addition to the fields specified in PROC.65.10. PROC.65.10 only specifies EmployeeID, WorkCenter, WipOrderNo, WipOrderType, OprSequenceNo, Facility, StartTime, LaborStatus. If these additional columns are NOT NULL in the schema, the insert will fail.

**[LOGIC GAP-05] TEST.80.C references wrong status value.**
TEST.80.C checks whether all operations have OperationStatus = 3 (Completed) "following the update in PROC.80.40." However, PROC.80.10 sets OperationStatus = 5 (Completed), and throughout the document the Completed status is consistently coded as 5. OperationStatus = 3 does not appear to be a valid Completed status. This inconsistency appears in TEST.80.C only and is likely a typo.

**[LOGIC GAP-06] SUBP.51 — Setup completion validation (TEST.51.A / TEST.51.B) absent from document.**
SUBP.51 description states it "validates Setup completion (when applicable)" as the first validation step. However, the sub-process workflow jumps directly to TEST.51.C (Component consumption). There are no TEST.51.A or TEST.51.B steps defined. The Setup completion validation is referenced in the description but never specified. If Setup completion is a real validation requirement, this is a critical implementation gap.

**[LOGIC GAP-07] Report Production popup trigger not wired.**
In the POC040 footer, the "Complete" button is defined as triggering "SUBP.50 — Report Production." However, SUBP.50 is the Report Production orchestrator (called from the Report Production popup, not directly from Complete). The Complete operation flow should route through SUBP.80, not SUBP.50. This appears to be a copy-paste error. SUBP.80 is separately described as the Complete Operation sub-process. The "Confirm" button inside the Report Production popup (POC050.01/POC040.10) should trigger SUBP.50; the "Complete" footer button should trigger SUBP.80.

**[LOGIC GAP-08] PROC.65.20 closes LABOR by EmployeeID, but SUBP.60 validates by WorkCenter.**
PROC.65.20 looks up the LABOR record to close using EmployeeID + WipOrderNo + OprSequenceNo. SUBP.60 TEST.60.B validates that *any* operator is clocked in at the work centre (not specifically the current user). These two sub-processes are using different scoping logic for LABOR. It is possible for an operator to pass SUBP.60 (another operator is clocked in) but then fail PROC.65.20 (no LABOR record for the current user at this operation). The intended design — whether per-operator or per-workcentre labor tracking — needs to be clarified.

---

## 5. Procedures and Sub-Processes

### Completeness Assessment

| Sub-Process | Inputs Defined | Steps Defined | Error Handling | Data Dependency | Verdict |
|---|---|---|---|---|---|
| SUBP.05 | ✅ Implicit (Facility context) | ✅ | ✅ | ✅ | Complete |
| SUBP.06 | ✅ | ✅ | None specified | ✅ | ⚠️ No error if no work centres found |
| SUBP.07 | ✅ | ✅ | ✅ Default fallback defined | ✅ | Complete |
| SUBP.10 | ✅ | ✅ | ✅ | ✅ | Complete |
| SUBP.20 | ✅ | ✅ | ✅ | ✅ | Complete (minor: see LOGIC GAP-02) |
| SUBP.30 | ✅ | ✅ | ✅ | ✅ | ⚠️ PROC reference error (LOGIC GAP-03) |
| SUBP.40 | ✅ | ✅ | ✅ | ✅ | Complete |
| SUBP.50 | ✅ | ✅ | ✅ Stops on SUBP.51 error | ✅ | Complete as orchestrator |
| SUBP.51 | ✅ | ⚠️ TEST.51.A/B missing | Partial | ✅ | [DEPENDENCY GAP] — see below |
| SUBP.52 | ✅ | ✅ | ✅ | ✅ | Complete and detailed |
| SUBP.53 | ✅ | ✅ | Partial — no error for Mode 1 QuantityAllocated=0 scenario | ✅ | Largely complete |
| SUBP.54 | ✅ | ✅ | ✅ UOM conversion error handled | ✅ | Complete |
| SUBP.60 | ✅ | ✅ | ✅ | ✅ | Complete but overlaps SUBP.65 |
| SUBP.65 | ✅ | ✅ | ✅ | ⚠️ Missing LABOR columns | ⚠️ Partial LABOR write |
| SUBP.70 | ✅ | ✅ | ✅ | ✅ | ⚠️ TEST.70.B logic error (LOGIC GAP-02) |
| SUBP.80 | ✅ | ✅ | ✅ | ✅ | ⚠️ TEST.80.C status code error (LOGIC GAP-05) |

### Data Dependency Check — Key Findings

**[DEPENDENCY GAP-01] SUBP.51 Setup validation steps missing.**
SUBP.51 description states it validates Setup completion before component consumption and quantity checks. TEST.51.A and TEST.51.B are referenced by number but their content is absent from the document. A developer implementing SUBP.51 has no specification for what Setup validation should check, what table or field to query, or what error to raise. This gap means Setup completion can never be enforced as a production gate.

**[DEPENDENCY GAP-02] LITE\_LABOR not defined as a table.**
SUBP.20, SUBP.30, SUBP.40, SUBP.54, and SUBP.80 all read from or write to LITE\_LABOR. Since this table is not in the Apriso 2025 schema and is not declared in AT\_CUSTOM.md, there is no confirmed CREATE TABLE definition, no confirmed column names, and no confirmed indexes. Every procedure that touches LITE\_LABOR carries implementation risk until this is resolved.

**[DEPENDENCY GAP-03] AD\_POC040\_TABS\_CFG — inputs, outputs, and evaluation logic not specified.**
TEST.20.D (Setup Tab configured?) reads the tab visibility list produced by SUBP.07. SUBP.07 PROC.07.20 says it reads BATCH\_SPLITTING\_MODE then "proceeds to PROC.07.30", but the document never specifies how AD\_POC040\_TABS\_CFG is called, what inputs it receives, what it returns, or how the result is stored in session context. Section 2.3 (which should define this) is missing from the document body. Without this, TEST.20.D, PROC.20.40, and PROC.20.50 cannot be implemented.

**[DEPENDENCY GAP-04] Report Production popup — Confirm button trigger undefined.**
In the POC050.01 / POC040.10 popup, the Confirm button Action Trigger is specified as: "Triggers {CODE} business logic validating inputs and reporting production." The `{CODE}` placeholder was never replaced. A developer cannot wire the popup's Confirm button. The correct trigger should be SUBP.50.

**[DEPENDENCY GAP-05] SUBP.06 has no error path for empty work centre result.**
PROC.06.10 reads WORK\_CENTER for all records matching the selected Department and Facility, then renders the tile list. There is no defined behaviour when the result is empty — no error message, no fallback, no navigation instruction. An operator could be left on a blank screen with no guidance.

---

## 6. Screen Elements

### POC010 — Department and Work Center Selection

**Assessment:** Well specified. Department tile and Work Centre tile content, data sources, display formats, and interaction rules are defined clearly. The toggle behaviour on department tile click (deselect work centre, filter by department) is unambiguous.

**Gaps:**
- **[SCREEN GAP-01]** Work Centre tile "Data source" section lists three conditional sources (EMPLOYEE\_WORK\_CENTER, then via Department, then via Facility) but does not specify the evaluation order as an explicit priority chain. A developer could interpret these as OR conditions. The intent is a cascading priority; this should be stated explicitly.
- **[SCREEN GAP-02]** The footer "Back" button on POC010 navigates back, but there is no defined "back" destination — this is the entry point screen. Behaviour when Back is clicked on the first screen is undefined.
- **[SCREEN GAP-03]** Section 2.3 (AD\_POC040\_TABS\_CFG configuration) is missing. The Continue button triggers TEST.10, but TEST.10 does not reference this determination. However, SUBP.05 is the initialization trigger — the determination dependency flows there. Gap noted for completeness.

### POC030 — Process Operation List

**Assessment:** Comprehensive grid specification. All 13 columns are fully specified with data source, type, sort, and filter definitions. Supervisor mode vs. Standard mode switching is clear.

**Gaps:**
- **[SCREEN GAP-04]** Grid header "Machine" dropdown: Data source is `RESOURCE_.WorkCenter → EQUIPMENT`. The join path passes through RESOURCE\_ — the intermediate join condition (what column of RESOURCE\_ links to WorkCenter) is not specified. A developer may need to verify the exact FK path.
- **[SCREEN GAP-05]** Grid column "Batch" is defined as "Comma separated list of available lot numbers at this work centre for the process order." No data query is specified — no table join path, no filter condition, no definition of "available at this work centre." The WIP\_ORDER\_LOT join to WIP\_LOT\_NO\_STATUS (filtered by ProgressStatus and WorkCenter) is implied but not written.
- **[SCREEN GAP-06]** INIT.10 defines Standard Mode grid filters (WIP\_ORDER, WIP\_OPERATION, WIP\_CONTENT conditions) but does not specify how the Machine dropdown selection is applied as a grid filter. PROC.10 is referenced as the on-change action for the Machine dropdown, but PROC.10 belongs to SUBP.10 (Assign Machine). The correct reference appears to be a screen-level refresh procedure that should be named distinctly (e.g., INIT.30 or PROC.030.10).

### POC040 — Process Order Execution

**Assessment:** Header fields and footer buttons are well specified. Tab linkage to external DDS documents is appropriate for the modular architecture.

**Gaps:**
- **[SCREEN GAP-07]** Footer "Report Issue" button: both Behavior and Action Triggers are marked "???". This button is visible on screen with no specification whatsoever. A developer cannot implement it. Even a placeholder description ("not in scope for this DDS version") would be preferable to a question mark.
- **[SCREEN GAP-08]** Footer "Complete" button triggers SUBP.50 (Report Production). This is incorrect — the Complete action should trigger SUBP.80 (Complete Operation). SUBP.50 is the Report Production orchestrator invoked from the Report Production popup. This is a direct mis-wiring of the footer button action.
- **[SCREEN GAP-09]** The Batch dropdown initial value rule for Mode 2 states "the most recently generated child lot." There is no specification of what "most recently generated" means in query terms (last WIP\_ORDER\_LOT row by LotNo, by creation timestamp, or by sequence). A developer needs an unambiguous sort/filter condition.
- **[SCREEN GAP-10]** POC040 Screen Action Flow is an image (removed in conversion). Unlike POC010 and POC030, there is no textual fallback that describes the full button-to-sub-process wiring sequence. The complete button orchestration — including labor tracking gate sequencing — exists only in the diagram.

### POC030.01 — Assign Machine Popup

**Assessment:** Complete. All elements specified. Confirm and Cancel wiring is clear.

### POC050.01 / POC040.10 — Report Production Popup

**Assessment:** Mostly complete. Good Quantity, Scrap Quantity, Reason Code, and Comment fields are well specified.

**Gaps:**
- **[SCREEN GAP-11]** Confirm button trigger is `{CODE}` — a placeholder (see DEPENDENCY GAP-04).
- **[SCREEN GAP-12]** The popup name is inconsistent: "POC050.01" in the section header, "POC040.10" in action trigger references. One name must be chosen and applied consistently throughout.

---

## 7. Diagrams

All figures in this document were removed during the DOCX-to-Markdown conversion (mammoth conversion warning: images dropped). From the figure list in the Table of Contents, the following diagrams were present in the source document:

| Figure | Caption |
|---|---|
| Figure 1 | Process Order Console High-Level Screen Flow |
| Figure 2 | Screen Mockup — POC010 example |
| Figure 3 | Department and Work Center Selection Screen Workflow |
| Figure 4 | Process Operation List (POC030) Mockup |
| Figure 5 | Screen Action Flow — POC040 |
| Figure 6 | Workflow — SUBP.05 — Initialize POC010 |
| Figure 7 | Workflow — SUBP.06 — Filter Work Centers for Selected Department |
| Figure 8 | Workflow — SUBP.07 — Initialize POC040 |
| Figure 9 | Workflow — POC030.01 (Assign Machine) |
| Figure 10 | POC030.01 Mockup |
| Figure 11 | Workflow — SUBP.20 — Start Operation |
| Figure 12 | Workflow — SUBP.30 — Hold Operation |
| Figure 13 | Workflow — SUBP.50 — Report Production |
| Figure 14 | Report Production Popup Mockup |
| Figure 15 | Workflow — SUBP.51 — Validate Report Production |
| Figure 16 | Workflow — SUBP.52 — Record Production at Op N |
| Figure 17 | Workflow — SUBP.53 — Allocate Quantity to Op N+1 |
| Figure 18 | Workflow — SUBP.54 — Send ERP Outbound Messages |
| Figure 19 | Workflow — SUBP.60 — Validate Labor Tracking |
| Figure 20 | Workflow — SUBP.65 — Labor Tracking Gate |
| Figure 21 | Workflow — SUBP.70 — Validate Order Operation Status |
| Figure 22 | Workflow — SUBP.80 — Complete Operation |

**[DIAGRAM ABSENT — conversion artifact]** 22 diagrams were present in the source DOCX and are referenced throughout the document. They cannot be validated from this MD conversion. Analysis is based on textual content only. All workflow diagram findings are therefore marked as **[UNVALIDATED AGAINST DIAGRAM]** — the text may be consistent with the diagram, inconsistent, or the diagram may contain additional logic not captured in the text.

The most critical diagram gap is Figure 5 (POC040 Screen Action Flow), which has no textual equivalent and represents the full orchestration wiring for POC040 button actions.

---

## 8. Gap Summary

### Critical Gaps — block implementation

| ID | Type | Location | Description |
|---|---|---|---|
| C-01 | [FORMAT GAP-01] | Document structure | Data Model section absent — no consolidated table/column reference exists anywhere in the document |
| C-02 | [FORMAT GAP-03] | Section 2.3 | AD\_POC040\_TABS\_CFG configuration section missing from document body — inputs, outputs, evaluation logic undefined |
| C-03 | [DEPENDENCY GAP-01] | SUBP.51 | TEST.51.A and TEST.51.B (Setup completion validation) are referenced in description but have no content — Setup gate cannot be implemented |
| C-04 | [DEPENDENCY GAP-04] | POC050.01 Confirm button | Action trigger is `{CODE}` placeholder — Report Production popup cannot be wired |
| C-05 | [SCREEN GAP-08] | POC040 Complete button | Trigger is SUBP.50 (Report Production) — should be SUBP.80 (Complete Operation); direct mis-wiring |
| C-06 | [LOGIC GAP-02] | SUBP.70 TEST.70.B | START action validates Order status = 1 (New), which will always fail for non-first operations where the order is already status 2 (Started) |
| C-07 | [SCHEMA GAP] | LITE\_LABOR | Table not found in Apriso 2025 schema and not declared as a custom table — all five sub-processes that write to it are unimplementable until declared |
| C-08 | [DEPENDENCY GAP-03] | SUBP.07 / TEST.20.D | AD\_POC040\_TABS\_CFG call pattern, inputs, and session storage not specified — Setup Tab branch in SUBP.20 cannot be implemented |

### Advisory Gaps — resolve before build

| ID | Type | Location | Description |
|---|---|---|---|
| A-01 | [LOGIC GAP-01] | SUBP.60 / SUBP.65 | Duplicate labor validation — orchestration sequence between SUBP.60 and SUBP.65 per footer button is undefined; POC040 action flow diagram is required |
| A-02 | [LOGIC GAP-03] | SUBP.30 TEST.30.A | Cross-reference error: "call PROC.40.10" should be "call PROC.30.10" |
| A-03 | [LOGIC GAP-05] | SUBP.80 TEST.80.C | OperationStatus = 3 referenced as Completed — should be 5 throughout document |
| A-04 | [LOGIC GAP-07] | POC040 footer | Complete button description says SUBP.50 (also logged as C-05 above) and Report Production popup Confirm says `{CODE}` — cross-reference both |
| A-05 | [LOGIC GAP-04] | SUBP.65 PROC.65.10 | LABOR insert is missing required columns (LaborType, StartTimeLocal, TimeZoneID, Shift, WorkPeriod) per Clock-In-Out DDS — insert may fail depending on column nullability |
| A-06 | [SCHEMA GAP] | GENEALOGY / GENEALOGY\_DETAIL | Tables not found in schema index; BC route (AddGenealogy\_v2) strongly recommended to mitigate raw-write risk |
| A-07 | [SCHEMA GAP] | WIP\_LOT\_NO\_STATUS\_HISTORY | Table not found in schema index; BC route (UpdateWipLotNoStatus) recommended |
| A-08 | [USAGE WARNING] | WAREHOUSE.SAPWarehouse | Non-standard column name — confirm against live schema before use in PROC.54.20 / PROC.54.30 |
| A-09 | [USAGE WARNING] | WORK\_CENTER.WorkCenterName | Column used in SUBP.06 PROC.06.10 but not confirmed in schema; screen specs correctly use TEXT\_TRANSLATION — inconsistency should be resolved |
| A-10 | [FORMAT GAP-07] | PROC.52.10 | NOTE table insert not specified — columns, required fields, and insert procedure absent |
| A-11 | [FORMAT GAP-06] | LITE\_LABOR | Custom table not declared in AT\_CUSTOM.md (also C-07 above — confirm and declare) |
| A-12 | [SCREEN GAP-07] | POC040 Report Issue button | Behavior and Action Triggers both undefined ("???") |
| A-13 | [SCREEN GAP-05] | POC030 Batch column | Data source join path and availability filter not specified |
| A-14 | [SCREEN GAP-10] | POC040 Screen Action Flow | No textual fallback for the action flow diagram — orchestration wiring for all footer buttons must be reconstructed from individual sub-process descriptions |
| A-15 | [LOGIC GAP-08] | SUBP.60 vs SUBP.65 | SUBP.60 validates by WorkCenter (any operator); SUBP.65 PROC.65.20 closes by EmployeeID — scoping mismatch; an operator can pass the gate but fail the LABOR close |

### Minor / Cosmetic

| ID | Type | Location | Description |
|---|---|---|---|
| M-01 | [FORMAT GAP-05] | References section | Placeholder only — should list all referenced DDS documents and interface definitions |
| M-02 | [FORMAT GAP-02] | Document structure | No standalone test case register — TEST steps embedded in sub-processes are developer documentation, not UAT scripts |
| M-03 | [FORMAT GAP-04] | POC040 | Screen action flow has no textual description — noted here and as A-14 above |
| M-04 | [SCREEN GAP-12] | Report Production popup | Name inconsistency: POC050.01 vs POC040.10 — choose one and apply consistently |
| M-05 | [SCREEN GAP-02] | POC010 Back button | Back navigation destination undefined for entry-point screen |
| M-06 | [SCREEN GAP-06] | POC030 Machine dropdown | On-change procedure reference is PROC.10 (belongs to SUBP.10 Assign Machine) — should be a distinct screen refresh procedure |
| M-07 | [SCREEN GAP-01] | POC010 Work Centre tile | Cascading data source priority should be stated explicitly as a priority chain, not a list |
| M-08 | Informational | Open Points table | Table is empty — recommend logging at least the Report Issue button (A-12), AD\_POC040\_TABS\_CFG section (C-02), and LITE\_LABOR declaration (C-07) as tracked open points |
| M-09 | [DEPENDENCY GAP-05] | SUBP.06 | No error handling when work centre query returns empty result |

### Unvalidated Items — diagrams removed by conversion

All 22 workflow diagrams are absent from this analysis. The following findings may be resolved, confirmed, or contradicted by the source DOCX diagrams:

- C-05 (POC040 Complete button wiring) may be correct in the diagram even if wrong in text
- A-01 (SUBP.60 vs SUBP.65 orchestration) is likely resolved in Figure 5 (POC040 action flow)
- A-02 (PROC.40.10 vs PROC.30.10 reference) may be a diagram-only correct reference
- The full POC040 orchestration sequence (which sub-processes are chained for each footer button) can only be authoritatively read from Figure 5

---

*Analysis produced by Claude using the dds-analysis skill. All schema validation based on Apriso 2025 cluster files and BMA Data Model v1.1 available in the local knowledge base. Findings marked [UNVALIDATED AGAINST DIAGRAM] require cross-check against the source DOCX.*
