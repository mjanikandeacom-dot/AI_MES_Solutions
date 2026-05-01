# DDS Analysis — Batch Manufacturing Accelerator — Supervisor Console

**Date:** 2026-04-29
**Analyst:** Claude (dds-analysis skill)
**Module type:** Production & Reconciliation (PRD)
**Client:** Andea / LPRX (BMA project)
**Schema version:** Apriso 2025
**DDS version:** 0.1
**Source file:** Batch Manufacturing Accelerator - DDS - PRD - Supervisor Console - 0.1.md

---

## 1. Document Inventory

### Structure

| Element | Present? |
|---|---|
| Introduction / scope | ✅ |
| Modular architecture description | ✅ |
| Prerequisites | ✅ (partial — role name inconsistency) |
| Assumptions | ✅ |
| Configuration section | ✅ |
| Workflow diagram (high-level) | ❌ IMAGE REMOVED — not evaluable |
| Screen specification section | ✅ |
| Screen workflow diagram | ❌ IMAGE REMOVED — not evaluable |
| Screen mockup | ❌ IMAGE REMOVED — not evaluable |
| Grid element table | ✅ |
| Grid configuration table | ✅ |
| Other elements table | ✅ |
| Business logic (pop-ups + procedures) | ✅ (partial) |
| Pop-up mockup figures | ❌ IMAGE REMOVED — not evaluable |
| Data Model section | ❌ Absent |
| Test Cases section | ❌ Absent |
| Open Points table | ✅ (empty) |
| References | ✅ (2 entries) |

Sections expected but absent: Data Model, Test Cases.
All 5 diagrams and mockups were dropped during DOCX→MD conversion and are not evaluable from this source.

### Data Model Inventory (tables referenced)

WIP_ORDER, WIP_OPERATION, WIP_REQ_RESOURCE, RESOURCE_, EQUIPMENT, WIP_CONTENT, WIP_CONTENT_DETAIL, PRODUCT, EMPLOYEE, REASON_CODE, TEXT, TEXT_TRANSLATION, WIP_ORDER_HOLD

### Procedures and Sub-Procedures

SCO010.10 (Hold pop-up), TEST.05 (Reason Code check), TEST.10 (Status Valid – Hold), PROC.10 (Hold Process Order), SCO010.20 (Release pop-up), TEST.20 (Status Valid – Release), PROC.20 (Release Process Order), DPB (Dispatching Board open)

### Test Cases

None — absent from document.

---

## 2. Data Model Analysis

```
Table: WIP_ORDER
  Schema status: ✅ Validated
  Columns referenced: WipOrderNo, WipOrderType, WorkOrderStatus, OrderQuantity,
                      CompletedQuantity, ScheduledStartDate, ScheduledCompletionDate
  Column gaps:
    - CompletedQuantity — confirmed in Apriso 2025 schema: DECIMAL(28,10), nullable,
      default 0.0. Exact column name correct. Updated by ReportOrder_v92 BC. ✅ RESOLVED
      Note: division-by-zero risk when OrderQuantity = 0 remains (see Screen Elements).
  Notes: WorkOrderStatus enumeration (1 New, 2 Started, 3 Completed, 4 Held,
         5 Cancelled) consistent with all other BMA DDS documents.
```

```
Table: WIP_OPERATION
  Schema status: ✅ Validated
  Columns referenced: WipOrderNo, WipOrderType, OprSequenceNo, OperationStatus,
                      WorkCenter, LastUpdatedBy
  Column gaps:
    - LastUpdatedBy used as source for Operator column (→ EMPLOYEE.EmployeeNo).
      LastUpdatedBy may store login string rather than EmployeeNo — join type
      compatibility must be confirmed. [USAGE WARNING]
  Notes: OperationStatus = 4 (Started) used for Active Operation filter — consistent
         with BMA DDS conventions.
```

```
Table: WIP_REQ_RESOURCE
  Schema status: ✅ Validated
  Columns referenced: ResourceID, WipOrderNo, WipOrderType, OprSequenceNo
  Column gaps: None identified.
  Notes: Used for Machine column source and Assign Machine enablement condition.
         Enablement scope ambiguity noted — see Logic Gaps.
```

```
Table: RESOURCE_
  Schema status: ✅ Validated
  Columns referenced: ResourceID (FK target from EQUIPMENT)
  Column gaps: None.
  Notes: Trailing underscore convention consistent with project standards.
```

```
Table: EQUIPMENT
  Schema status: ✅ Validated
  Columns referenced: ResourceID, Equipment (display column)
  Column gaps: None.
```

```
Table: WIP_CONTENT
  Schema status: ✅ Validated
  Columns referenced: WipContentStatus (= 2 Finished Goods), WipContentClass (= 1 Good)
  Column gaps:
    - WipContentStatus = 2 (Finished Goods) — confirmed in Apriso 2025 standard schema
      prime data: WIP_CONTENT_STATUS enumeration: 1 = Components, 2 = Finished Goods. ✅ RESOLVED
```

```
Table: WIP_CONTENT_DETAIL
  Schema status: ✅ Validated
  Columns referenced: WipContentID, LotNo
  Column gaps: None.
```

```
Table: PRODUCT
  Schema status: ✅ Validated
  Columns referenced: ID (FK target), ProductNo (display)
  Column gaps: None.
```

```
Table: EMPLOYEE
  Schema status: ✅ Validated
  Columns referenced: EmployeeNo, Name, FamilyName, GivenName
  Column gaps:
    - EMPLOYEE.Name — column confirmed in Apriso 2025 schema: NVARCHAR(100), nullable,
      default empty. ISNULL(Name, ...) fallback is schema-valid. However, Name is nullable
      and may not be populated in this installation — confirm with live environment.
      Separately: concatenation fallback GivenName + FamilyName is missing a separator;
      produces "SmithJohn" — add space or comma. [ADVISORY — schema resolved; confirm
      population + fix separator]
```

```
Table: REASON_CODE
  Schema status: ✅ Validated (table confirmed)
  Columns referenced: ReasonType (= 7 for Hold), TEXT_TRANSLATION.Medium (display)
  Column gaps:
    - ReasonType = 7 (Hold) — confirmed in Apriso 2025 standard schema prime data:
      REASON_TYPE enumeration: 7 = Hold. ✅ RESOLVED
```

```
Table: TEXT
  Schema status: ✅ Validated
  Columns referenced: Type ("HoldReasonCode"), FUID, ID
  Column gaps:
    - "HoldReasonCode" type value: DDS states "System Parameter should be used" but
      does not name the System Parameter key. [ADVISORY — specify System Parameter name]
    - GenerateFUID Business Component referenced — correct Apriso pattern. ✅
```

```
Table: TEXT_TRANSLATION
  Schema status: ✅ Validated
  Columns referenced: TextID, LanguageID, Medium
  Column gaps:
    - Typo in DDS: "TEXT_TRANSALTION" in PROC.10 description — no implementation
      impact but should be corrected. [MINOR]
  Notes: LanguageID from session variable — correct Apriso pattern.
```

```
Table: WIP_ORDER_HOLD
  Schema status: ✅ Validated
  Columns confirmed via AndeaIQ 2026-04-29: ID (PK, INT), WipOrderNo, WipOrderType,
    ReasonCode, ContainmentID, UnitID, TextID.
  WipOrderType is part of FK to WIP_ORDER — must be included in all predicates.
  No unique constraint on WipOrderNo + WipOrderType — table is multi-hold capable.
  WipOrderHolder BC supports AllowMultipleHolds = TRUE.
  Gaps:
    - PROC.10 insert: DDS does not specify ContainmentID or UnitID handling
      (both nullable — acceptable to omit, but should be stated). [ADVISORY]
    - PROC.20 delete: predicate using WipOrderNo alone would remove ALL holds for
      the order. Must target WipOrderNo + WipOrderType + ReasonCode (or ID).
      DDS does not address this. [LOGIC GAP — see Section 4]
```

---

## 3. Document Format

### Missing Sections

- **Data Model section** — entirely absent. All 13 tables used by this DDS are not formally declared. Required for all PRD DDS documents. **[FORMAT GAP]**
- **Test Cases section** — entirely absent. No test cases defined for Hold, Release, or any validation path. **[FORMAT GAP]**

### Present but Incomplete

- Section 3 "Workflow" — contains template placeholder text ("High-level diagram that shows UI navigation...") not replaced with project-specific content. **[FORMAT GAP]**
- Section 4.1 "Workflow" — references Figure 2 "Example Screen Workflow". **Confirmed project-specific content** (verified from source DOCX 2026-04-29): diagram shows full SCO010 navigation including DPB, SCO010.10/SCO010.20 pop-ups, TEST.05/TEST.10/TEST.20, PROC.10/PROC.20, and POC030 cross-navigation. Caption is a generic template heading — content is correct. No gap. ✅
  - Minor observation: "View Details" arrow targets "POC030 Process Operation Selection" in the diagram; DDS text references POC030 without the full screen name. Align for consistency. **[MINOR]**

### Naming Conventions

- Screen alias SCO010 used consistently throughout. ✅
- Procedure naming (SCO010.10, SCO010.20, TEST.05, TEST.10, TEST.20, PROC.10, PROC.20) consistent with LPRX convention. ✅
- Figure labels use "SCO_10_10" / "SCO_10_20" (underscored, abbreviated) while section headers use "SCO010" — minor labelling inconsistency. **[MINOR]**

### Role Name Inconsistency

- Section 1.2 Prerequisites: `"MES_Supervisor"` (underscore, no space)
- Section 2.2 Employee Role: `"MES_ Supervisor"` (underscore + space before "Supervisor")

These must be identical — one is incorrect. **[FORMAT GAP — confirm correct role name string]**

---

## 4. Business Logic and Functionalities

### What This Module Does

The Supervisor Console (SCO010) provides supervisors with a grid-based view of all Process Orders in their assigned Facility. From this screen they can:
- Hold a Process Order (mandatory reason code, optional comment)
- Release a held Process Order
- Assign a Machine to an operation (button present; action flow undefined in this document)
- Navigate to the Process Order Console (POC030 — cross-reference to separate DDS)
- Open the Dispatching Board (DPB — external Apriso screen, new browser tab)

### Trigger

Manual — screen launched as a FlexPart (Name: Supervisor Console, Alias: SCO010, Type: Screen).

### Logic Gaps

**PROC.20 — Status restoration branch missing:**
The release logic correctly checks all operation statuses but the condition "OperationStatus = 2 (Started) or 3 (Completed) for at least one operation → WorkOrderStatus = 2 (Started)" is incorrect for the all-completed case. If all operations are Completed, the order should revert to Completed (3), not Started (2). A third branch is required:
- All operations OperationStatus = 3 (Completed) → WIP_ORDER.WorkOrderStatus → 3 (Completed) **[LOGIC GAP]**

**Assign Machine — cross-reference missing:**
The Assign Machine button is listed in Table 3 with an enablement condition and
action trigger ("System opens Assign Machine pop-up"). The pop-up and procedure
are defined in the Process Order Console or Process Order Download DDS, not in
this document. A cross-reference to the covering document must be added here.
**[FORMAT GAP — add cross-reference; not a missing definition]**

**WipOrderType resolution — session variable pattern, not documented:**
WipOrderType is retrieved from WIP_ORDER when the operator selects a row on the
Supervisor Console grid, and passed to PROC.10 / PROC.20 via an Apriso session
variable. This is the standard Apriso pattern — the value does not need to be
displayed as a grid column. However, the DDS must explicitly state: (a) which
session variable carries WipOrderType, (b) that it is populated on row selection,
and (c) how PROC.10 / PROC.20 reference it. Currently absent. **[FORMAT GAP]**

**WIP_ORDER_HOLD — multi-hold capable, delete predicate insufficient:**
Confirmed via AndeaIQ: WIP_ORDER_HOLD uses a surrogate PK (ID, INT) with no unique
constraint on WipOrderNo + WipOrderType. The WipOrderHolder BC explicitly supports
AllowMultipleHolds = TRUE, meaning multiple concurrent hold records per order are
by design. PROC.20 delete predicate must target the specific hold record — using
WipOrderNo + WipOrderType alone would delete ALL active holds for the order.
The predicate must include ReasonCode (or record ID). DDS does not address this.
**[LOGIC GAP]**

**Hold comment — optional; TEXT insert must be conditional:**
Comment is optional. WIP_ORDER_HOLD has no direct NVARCHAR comment column —
confirmed via AndeaIQ: full column set is ID, WipOrderNo, WipOrderType, ReasonCode,
ContainmentID, UnitID, TextID. The TextID FK to TEXT/TEXT_TRANSLATION is the
standard Apriso pattern for hold comments (confirmed in LPRX Process Order
Schedule DDS: WIP_ORDER_HOLD.TextID → TEXT_TRANSLATION.Medium).
PROC.10 must be updated to: if comment is blank, skip TEXT/TEXT_TRANSLATION
insert and leave WIP_ORDER_HOLD.TextID = NULL; if comment is provided, create
TEXT + TEXT_TRANSLATION records and write the resulting TextID. Currently the
DDS does not specify this conditional branch. **[FORMAT GAP]**

**Assign Machine enablement scope ambiguous:**
The condition "no records in WIP_REQ_RESOURCE" is not scoped. WIP_REQ_RESOURCE is keyed per operation (WipOrderNo + WipOrderType + OprSequenceNo). For multi-operation orders this condition may never be satisfied if any one operation already has a machine assigned. Clarify whether the check is per selected operation or per entire order. **[LOGIC GAP]**

---

## 5. Procedures and Sub-Procedures

### SCO010.10 – Hold Process Order (pop-up)
- Definition: ✅ Fields and buttons described.
- Dependency: REASON_CODE WHERE ReasonType = 7 — source confirmed; enumeration value needs live-env verification.
- Gap: No behaviour defined when REASON_CODE list returns empty (no Hold reason codes configured). **[ADVISORY]**

### TEST.05 – Reason Code provided?
- Definition: ✅ Clear binary check. Error message defined. ✅

### TEST.10 – Status Valid? (Hold)
- Definition: ✅ All three invalid statuses covered with individual error messages.
- Gap: Full WorkOrderStatus enumeration not confirmed. "Otherwise" branch should be verified against all possible statuses (e.g. Planned = 0, Released = 6 if they exist). **[ADVISORY]**

### PROC.10 – Hold Process Order
- Definition: ✅ Three-step write (WIP_ORDER update → TEXT/TEXT_TRANSLATION insert → WIP_ORDER_HOLD insert).
- Dependency gaps:
  - System Parameter key for TEXT.Type "HoldReasonCode" not named. **[ADVISORY]**
  - WIP_ORDER_HOLD required columns not fully confirmed. **[DEPENDENCY GAP]**
  - No transaction / rollback specification for three-step write. **[ADVISORY]**

### SCO010.20 – Release Process Order (pop-up)
- Definition: ✅ Simple confirmation, no data fields.
- Note: No audit trail for release (no reason code / comment). Acceptable if intentional — should be explicitly stated for regulated environments. **[ADVISORY]**

### TEST.20 – Status Valid? (Release)
- Definition: ✅ Single check (WorkOrderStatus = 4). Clean. ✅

### PROC.20 – Release Process Order
- Definition: Partially defined.
- Gap: Missing Completed→Completed branch (see Logic Gaps above). **[LOGIC GAP]**
- Gap: Delete predicate uses only WipOrderNo — WipOrderType must also be included. **[FORMAT GAP]**
- Gap: No mention of whether an outbound ERP status message should be sent (as is the case for Hold/Release in the Process Order Console DDS). **[ADVISORY]**

### DPB – Dispatching Board
- Definition: ✅ Opens DPB in new browser tab. Cross-reference to Apriso Documentation provided. ✅

---

## 6. Screen Elements

### Grid (Table 1)

All 11 columns defined with element type, data type, grid properties, and data source. Column-level gaps:

- **Operator:** `ISNULL(EMPLOYEE.Name, EMPLOYEE.FamilyName + EMPLOYEE.GivenName)` — EMPLOYEE.Name unconfirmed (see Data Model). Concatenation missing separator: `FamilyName + GivenName` produces "SmithJohn". Add space or comma. **[SCREEN GAP]**
- **Batch:** Join direction from WIP_CONTENT to WIP_CONTENT_DETAIL should be made explicit: WIP_CONTENT_DETAIL WHERE WipContentID = WIP_CONTENT.ID. **[MINOR]**
- **Progress:** CompletedQuantity column name unconfirmed. No null/zero guard on division when OrderQuantity = 0. **[SCREEN GAP]**
- **Active Operation:** No truncation or max-length behaviour specified for comma-separated list with many simultaneous started operations. **[MINOR]**
- All other columns (OrderNo, Product, Work Center, Machine, Qty. Ordered, Status, Scheduled Start, Scheduled End): ✅ Well-defined.

### Grid Configuration (Table 2)

Initial sorting WIP_ORDER.ScheduledStartDate DESC, Multiple sorting mode, Single selection, Single Click = row selection, Double Click = None, Export = No, Auto Refresh = No. All clearly defined. ✅

### Other Elements (Table 3)

- **Dispatching Board button:** Enable Always. Action = open DPB. ✅
- **Hold button:** Enablement: one row selected AND WorkOrderStatus NOT IN (3, 4, 5). ✅
- **Release button:** Enablement: one row selected AND WorkOrderStatus = 4. ✅
- **Assign Machine button:** Enablement condition scope ambiguous (see Logic Gaps). Pop-up and procedure undefined. **[SCREEN GAP]**
- **View Details button:** Opens POC030. Cross-reference to separate DDS provided. ✅

---

## 7. Diagrams

All five referenced figures were dropped during DOCX→MD conversion and are not evaluable:

| Figure | Description | Status |
|---|---|---|
| Figure 1 | Supervisor Console Workflow | [DIAGRAM ABSENT] |
| Figure 2 | Example Screen Workflow | [DIAGRAM VALIDATED 2026-04-29 — project-specific SCO010 flow confirmed] |
| Figure 3 | SCO010 Supervisor Console (mockup) | [DIAGRAM ABSENT] |
| Figure 4 | SCO010.10 Hold pop-up (mockup) | [DIAGRAM ABSENT] |
| Figure 5 | SCO010.20 Release pop-up (mockup) | [DIAGRAM ABSENT] |

All five must be reviewed against the source DOCX to validate screen layout, column order, pop-up field completeness, and navigation paths.

---

## 8. Gap Summary

### Critical Gaps (block implementation)

- [FORMAT GAP] Data Model section entirely absent — 13 tables used by this DDS are not formally documented. Developers cannot confirm table/column intent without it.
- [FORMAT GAP] Test Cases section entirely absent — no test cases for Hold, Release, or any validation path. Required for developer handoff and client sign-off.
- [LOGIC GAP] PROC.10 — WIP_ORDER_HOLD insert columns not fully specified. Confirm nullability and required columns before implementation.
- [LOGIC GAP] PROC.20 — Missing branch: if ALL WIP_OPERATION records have OperationStatus = 3 (Completed), WIP_ORDER.WorkOrderStatus should revert to 3 (Completed), not 2 (Started). Current logic is incorrect for this case.
- [FORMAT GAP] Assign Machine — pop-up and procedure defined in Process Order Console / Process Order Download DDS. Add explicit cross-reference in this document.
- [FORMAT GAP] WipOrderType — passed via Apriso session variable on row selection (standard pattern). DDS must name the session variable, state it is set on row selection, and show how PROC.10 / PROC.20 reference it.

### Advisory Gaps (should resolve before build)

- ~~[USAGE WARNING] WIP_ORDER.CompletedQuantity~~ — **RESOLVED** via AndeaIQ 2026-04-29. Column confirmed: DECIMAL(28,10), nullable, default 0.0. Exact name correct.
- [USAGE WARNING] WIP_OPERATION.LastUpdatedBy → EMPLOYEE.EmployeeNo — confirm data type compatibility; LastUpdatedBy may store login string, not EmployeeNo.
- [ADVISORY] EMPLOYEE.Name — column confirmed in schema (NVARCHAR(100), nullable). Confirm whether Name is populated in this installation. Fix concatenation separator in fallback: GivenName + ' ' + FamilyName.
- ~~[USAGE WARNING] REASON_CODE.ReasonType = 7 (Hold)~~ — **RESOLVED** via AndeaIQ 2026-04-29. Confirmed in Apriso 2025 REASON_TYPE prime data: 7 = Hold.
- ~~[USAGE WARNING] WIP_CONTENT.WipContentStatus = 2 (Finished Goods)~~ — **RESOLVED** via AndeaIQ 2026-04-29. Confirmed in Apriso 2025 WIP_CONTENT_STATUS prime data: 1 = Components, 2 = Finished Goods.
- [FORMAT GAP] PROC.10 — Hold comment is optional. WIP_ORDER_HOLD.TextID stores the comment via TEXT/TEXT_TRANSLATION (no direct comment column exists on the table). DDS must specify: if comment blank → skip TEXT insert, set TextID = NULL; if comment provided → insert TEXT + TEXT_TRANSLATION, write TextID.
- [LOGIC GAP] WIP_ORDER_HOLD — confirmed multi-hold capable (surrogate PK, no unique constraint on WipOrderNo + WipOrderType; WipOrderHolder BC supports AllowMultipleHolds). PROC.20 delete predicate must include WipOrderType + ReasonCode (or record ID) to avoid removing all holds. Specify in DDS.
- [LOGIC GAP] Assign Machine enablement — "no records in WIP_REQ_RESOURCE" scope is ambiguous (per selected operation vs. per entire order). Clarify intent.
- [FORMAT GAP] Role name inconsistency — "MES_Supervisor" (Section 1.2) vs. "MES_ Supervisor" (Section 2.2). Confirm correct string.
- [FORMAT GAP] Section 3 Workflow — contains template placeholder text. Replace with actual SCO010 navigation description.
- [FORMAT GAP] PROC.20 delete predicate — uses only WipOrderNo; WipOrderType must also be included as a key.
- [ADVISORY] TEXT.Type "HoldReasonCode" — System Parameter key not named. Specify the exact System Parameter name.
- [ADVISORY] PROC.10 — no transaction / rollback specification for three-step write (WIP_ORDER + TEXT + WIP_ORDER_HOLD). Specify whether writes are transactional.
- ~~[ADVISORY] Outbound ERP status message on Hold/Release~~ — **RESOLVED** 2026-04-29. No ERP message is sent on Hold or Release. ERP status updates are triggered on order Start and Complete only.
- [ADVISORY] Hold pop-up — no behaviour defined when REASON_CODE list is empty (no codes configured for ReasonType = 7).
- [ADVISORY] TEST.10 / TEST.20 — full WorkOrderStatus enumeration not confirmed. Verify that "Otherwise" branch safely covers all non-blocked statuses.
- [ADVISORY] Release — no audit trail (no reason code or comment). Confirm this is by design; note explicitly for regulated-environment sign-off.

### Minor / Cosmetic

- [MINOR] Typo in PROC.10: "TEXT_TRANSALTION" should be "TEXT_TRANSLATION".
- [MINOR] Figure labelling inconsistency: "SCO_10_10" / "SCO_10_20" vs. section convention "SCO010".
- [SCREEN GAP] Operator column: name concatenation missing separator — FamilyName + GivenName produces "SmithJohn"; add space or comma.
- [SCREEN GAP] Progress column: no null/zero guard on division when OrderQuantity = 0.
- [MINOR] Batch column: join direction from WIP_CONTENT to WIP_CONTENT_DETAIL should be explicit in data source description.
- [MINOR] Active Operation column: no truncation or max-length behaviour specified for comma-separated list.

### Unvalidated Items (all diagrams absent from MD conversion)

- Figure 1 — navigation paths and FlexPart entry point not validated.
- ~~Figure 2~~ — **VALIDATED** 2026-04-29. Project-specific SCO010 workflow confirmed. Caption is generic template heading; content is correct. Minor: POC030 screen name not stated in DDS text.
- Figure 3 — screen layout and column order not validated.
- Figure 4 — Hold pop-up fields not validated against Section 5.1.
- Figure 5 — Release pop-up fields not validated against Section 5.5.
