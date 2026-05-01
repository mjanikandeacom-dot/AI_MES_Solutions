# Andea Solutions -- DDS Canvas | Screen / Tab
_Canvas for Screen and Tab DDS | Two-sided: fill Stage A yourself, complete Stage B and C with Tofifi_

> **Status of this Canvas:**
> Stage A populated by Tofifi from the uploaded draft DDS v0.2 and the BMA Conceptual Design v1.1.
> Stage B pre-populated from the uploaded draft DDS v0.2 with all rows initially marked OPEN or DISCUSSING by user request.
> Challenge loop in progress. Resolution log:
> - **OP-01 resolved 2026-04-27** -- Pause terminology adopted; `WIP_OPERATION.ProgressStatus = 29 (Paused)` consistently across the DDS.
> - **OP-02 / OP-10 resolved 2026-04-27** -- Two separate POC040 footer buttons. Report Production -> `SUBP.50` chain. Complete -> `SUBP.80`.
> - **OP-03 resolved 2026-04-27 (Option A)** -- Report Issue is out of scope of this DDS. Button stays visible and always enabled on POC040 footer. Behaviour defined in the Issue Management DDS (A.7 Ref 12 -- TBD).
> - **OP-04 resolved 2026-04-27 (Option A1)** -- SCO010 (Supervisor Console) "View Details" passes `WipOrderNo` + `WipOrderType` to POC030. `SUBP.05 TEST.05.05` checks both: if present and non-null → Supervisor mode; if absent → Standard mode. SCO010 screen code confirmed from BMA Supervisor Console DDS v0.1 (A.7 Ref 13).
> - **OP-05 resolved 2026-04-27 (Interim)** -- WIP Batch Splitting characteristic named `"AC_WipBatchSplittingMode"`, partially following the TIMET Development Guidelines pattern (`AC_` prefix kept, entity portion dropped because the characteristic attaches to both Facility and Work Centre). Subject to revision; Franek follow-ups recorded.
> - **OP-06 resolved 2026-04-27** -- POC040 header: 11 elements confirmed (Process Order No, Operation No, Work Centre, Machine, Product No, Product Description, UOM, Batch dropdown, Quantity Allocated, Completed Quantity, Operation Status, Progress Status). Batch dropdown refreshes Qty Allocated and Completed Qty on change. Machine Status dropped -- no OEE in scope.
> - **OP-07 resolved 2026-04-27 (Option A)** -- TEST.10 split into TEST.10.A (Work Centre selected?) + TEST.10.B (Work Centre exists in WORK_CENTER for current Facility?). TEST.20 split into TEST.20.A (operation row selected?) + TEST.20.B (Machine assigned?). Each TEST now evaluates one condition per Format B.
> - **OP-08 resolved 2026-04-27** -- Single Labor Tracking gate at `SUBP.60` (validate clock-in + write/close operation-level `LABOR`). `SUBP.65` removed. Caller checks `@LaborTrackingMode` and skips the call when `DISABLED`.
> Stage C left as empty scaffolding. Open Points seeded in C.3 from issues observed in the draft.

---

## Metadata

| Field | Value |
|-------|-------|
| Project Name | Batch Manufacturing Accelerator |
| DDS Title | Process Order Console -- Main (POC010, POC030, POC040 frame) |
| DDS Type | Screen |
| Screen ID | POC.MAIN (covering POC010, POC030, POC040) |
| Canvas Version | 0.1 |
| DDS Target Version | 1.0 |
| Author | Andea Solutions |
| Date | 2026-04-27 |

---

---

# STAGE A -- Requirements

**Stage A completion:** [x] All sections below are filled. Ready to start design session with Tofifi.

> Stage A populated by Tofifi from the uploaded draft DDS v0.2.
> Tab content (Work Instructions, Setup, Parameters, Components, Genealogy, Labor, Data Collects)
> is OUT OF SCOPE of this Canvas and will be covered by dedicated Tab DDS documents
> (to be linked in A.7 once the Architect provides them).

---

## A.1 Scope

| Screen ID | Name | Entry Point |
|-----------|------|-------------|
| POC010 | Process Order Console -- Department and Work Centre Selection | Single FlexPart entry point launched from the operator menu |
| POC030 | Process Order Console -- Process Operation List | Reached from POC010 by clicking Continue after selecting a Work Centre |
| POC040 | Process Order Console -- Process Operation Execution | Reached from POC030 by selecting one operation and clicking Continue |

---

## A.2 Business Requirements

### What the Operator sees on arrival

The Process Order Console is a three-screen flow that the Operator uses on a desktop client to navigate from their Work Centre down to a single operation on a single Process Order, and then to execute that operation.

When the Operator opens POC010, they see two panels stacked vertically. The top panel shows tiles, one per Department configured under the Operator's Facility. The bottom panel shows tiles, one per Work Centre under the visible Departments. A footer bar at the bottom holds Back and Continue buttons.

When the Operator selects a Department tile, the bottom panel filters to show only Work Centres belonging to that Department. When the Operator selects a Work Centre tile and clicks Continue, the system navigates to POC030.

POC030 shows a header (Work Centre name, Machine selector dropdown), a grid of Process Operations available at the selected Work Centre, and a footer with Back and Continue. In Supervisor mode the grid additionally exposes an Assign Machine button. When the Operator selects exactly one operation and clicks Continue, the system navigates to POC040.

POC040 shows a header for the selected operation, a horizontal tab strip whose visible tabs depend on the selected Work Centre (controlled by an Advanced Determination), and a footer bar with the execution actions. Each tab's body is a separate screen with its own DDS and is OUT OF SCOPE of this Canvas.

### What the Operator can do

**On POC010:**
- Select a Department tile to filter the visible Work Centres.
- Re-click the selected Department tile to clear the filter.
- Select one Work Centre tile.
- Click Continue to proceed to POC030, or Back to leave the console.

**On POC030:**
- Choose a Machine from the dropdown to refilter the grid.
- Sort and filter the grid columns.
- Select exactly one operation row.
- (Supervisor only) Click Assign Machine to open a popup and assign a Machine to the selected operation.
- Click Continue to proceed to POC040, or Back to return to POC010.

**On POC040:**
- View the selected operation in the tab strip.
- Switch between tabs (each tab DDS is documented separately).
- Click Start to begin work on a New operation.
- Click Pause to suspend work on an In Progress operation.
- Click Resume to continue work on a Paused operation.
- Click Report Production to declare produced and scrap quantities for the active lot. Opens the Report Production popup (POC040.01). The Operator may report production multiple times during the operation.
- Click Complete to finalise the operation once all lot quantities have been declared. Opens a Complete Operation confirmation dialog.
- Click Report Issue to raise an issue against the current operation. The button is always visible on the POC040 footer; its full behaviour (popup, validation, target sub-process, target tables, escalation) is defined in the Issue Management DDS and is out of scope of POC.MAIN.

### Conditions and rules

- The Operator's data visibility is restricted to their default Facility. Operations and Process Orders from other Facilities are not visible.
- POC010 only displays Work Centres that have at least one Machine of `EquipmentType = 2 (Machine)` linked to them.
- If the Operator has a Department assigned on their Employee record, only that Department is shown on POC010.
- If the Operator has Work Centres assigned via `EMPLOYEE_WORK_CENTER`, only those Work Centres are shown.
- POC030 in Standard mode filters operations by `WIP_ORDER.WorkOrderStatus IN (1 (New), 2 (Started))`, `WIP_OPERATION.OperationStatus IN (1 (New), 4 (Started))`, and `WIP_CONTENT.AllocatedQuantity > 0`.
- POC030 in Supervisor mode shows all operations of a given Process Order regardless of status. POC030 receives `WipOrderNo` and `WipOrderType` as optional external FlexPart parameters from SCO010 (Supervisor Console) when opened via the View Details button. `SUBP.05 TEST.05.05` checks both on screen initialisation: if present and non-null → `@ScreenMode = SUPERVISOR`; if absent → `@ScreenMode = STANDARD`.
- An operation cannot be navigated to in POC040 in Standard mode unless a Machine is assigned. If multiple Machines exist at the Work Centre, the Supervisor must assign one before the Operator proceeds.
- POC040 tab visibility is controlled by Advanced Determination `AD_POC040_TABS_CFG` per Work Centre. If no criteria rows match a Work Centre, all tabs are visible by default.
- WIP Batch Splitting behaviour is controlled by unit characteristic `"AC_WipBatchSplittingMode"` at Facility level, with Work Centre level overriding when present. If unset at both levels, mode defaults to `1 (Full Production Only)`.
- Labor Tracking behaviour is controlled by system parameter `"ASP_LABOR_TRACKING_MODE"` at Facility level. When `DISABLED`, no clock-in is required for any execution action. When `ENABLED`, at least one Operator must be clocked in at the Work Centre before any execution action can run.
- Genealogy records are written automatically by the system during Report Production. The Operator does not enter Genealogy data manually.
- All dropdown elements support typeahead.
- All screens support multi-language configuration through Apriso translations.

### Error cases

- POC010 Continue with no Work Centre selected: `"Error! Please select a Work Centre."`
- POC010 Continue with a Work Centre that does not exist for the current Facility: `"Error! Work Centre does not exist within the current Facility."`
- POC030 Continue with no row selected: `"Error! Please select a valid operation."`
- POC030 Continue (Standard mode) with no Machine assigned to the selected operation: `"Error! Work cannot be started because the operation has no Machine assigned. Please reach out to your Supervisor."`
- POC030 Continue (Supervisor mode) with no Machine assigned: `"Error! Please assign a Machine to the operation before proceeding."`
- POC030 Assign Machine popup with no Machine selected: `"Error! A Machine has not been selected."`
- POC030 Assign Machine attempted by a user without the `MES_Supervisor` role: `"Error! Current user does not have sufficient access to perform this action."`
- POC040 Start when operation is not in `OperationStatus = 1 (New)`: `"Error! Operation cannot be started. The operation is not in New status."`
- POC040 Start when the Process Order is on hold: `"Error! Operation cannot be started. The Process Order is currently on hold. Resume the held operation before starting another."`
- POC040 Pause when operation is not In Progress: `"Error! Operation cannot be paused. The operation is not in In-Progress status."`
- POC040 Resume when operation is not Paused: `"Error! Operation cannot be resumed. The operation is not in Paused status."`
- POC040 Complete with not all lots fully declared: `"Error! Operation cannot be completed. Not all lot quantities have been declared. Report production for all remaining lots before completing."`
- POC040 Complete with upstream operations not yet completed: `"Error! Operation cannot be completed. One or more upstream operations have not been completed."`
- POC040 Report Production with no component consumption recorded: `"Error! Production cannot be reported. No component consumption has been recorded for this lot. Record component consumption on the Components Tab before reporting production."`
- POC040 Report Production with good quantity zero or negative: `"Error! Good quantity must be greater than zero."`
- POC040 Report Production with reported quantity exceeding consumed component quantity: `"Error! Reported quantity cannot exceed the total consumed component quantity for this lot."`
- POC040 any execution action when Labor Tracking is enabled and no Operator is clocked in at the Work Centre: `"Error! Action cannot be performed. No Operator is currently clocked in at this Work Centre. At least one Operator must be clocked in before any execution action can be performed."`
- POC040 invalid action token routed through the common validation gate: `"Error! Invalid operation status change action provided."`

---

## A.3 Assumptions

- The Operator's data visibility is restricted to their default Facility.
- Finished Goods are always Lot-Tracked (`PRODUCT.LotTrackingCode = 4`).
- Component products may be Lot-Tracked (`= 4`) or Bulk-Tracked (`= 0`). Serial tracking does not apply.
- All screens are implemented as FlexParts in DELMIA Apriso and support multi-language configuration.
- The console is used on desktop clients only.
- The screens are designed for 1920x1080 resolution.
- Operation tracking is at operation level only. No step-level tracking applies to these screens.
- Labor Tracking is controlled at Facility level by system parameter `"ASP_LABOR_TRACKING_MODE"`. When `DISABLED`, no clock-in is required for any execution action.
- Genealogy records are created automatically by the system when production is reported. The Operator does not enter Genealogy data.
- Process Orders have already been downloaded and exploded before the Operator accesses POC030.
- A Work Centre may have multiple Machines linked to it.
- WIP Batch Splitting may be configured at Work Centre level, which overrides the Facility-level value.
- All dropdown elements support typeahead.

---

## A.4 Prerequisites

- Organisational master data is configured: Facility, Department, Work Centre, Machine (Equipment).
- Each Work Centre has at least one Machine linked with `EquipmentType = 2 (Machine)`. Work Centres without Machines do not appear on POC010.
- Each Operator has a default Facility assigned to their Employee record.
- Each Operator has the `MES_Operator` or `MES_Supervisor` role assigned.
- Process Orders have been downloaded from ERP and exploded in MES (`WIP_OPERATION` records exist with `OperationStatus = 1 (New)` or `OperationStatus = 4 (Started)`).
- WIP Content quantity has been allocated to at least one operation before the Operator can access POC030.
- WIP Batch Splitting configuration has been prepared at Facility level as a minimum.
- For Work Centres that have more than one Machine, the Supervisor has assigned the operation to a Machine from the Supervisor Console before the Operator navigates to POC040.

---

## A.5 Configuration

### System Parameters

| Parameter | Scope | Purpose |
|-----------|-------|--------|
| `"ASP_LABOR_TRACKING_MODE"` | Facility-wide system parameter | Controls whether Labor Tracking is enforced. When `ENABLED`, clock-in is required at the Work Centre before any execution action runs. When `DISABLED` (or not configured), no clock-in is required. |

### Lookup Value Setup

| What | Where to configure | Why needed |
|------|-------------------|------------|
| `AD_POC040_TABS_CFG` -- Advanced Determination criteria rows per Work Centre per TabCode | Apriso Desktop -- Determinations -- AD_POC040_TABS_CFG | Controls which tabs are visible on POC040 for each Work Centre. Permissive default: when no criteria rows exist for a Work Centre, all tabs are shown. Tab codes referenced in the draft: `WORK_INST`, `SETUP`, `PARAM`, `COMP`, `GEN`, `LABOR`. |
| `MES_Operator` and `MES_Supervisor` security roles | Apriso Desktop -- Roles | Required for access to POC010 and POC030, and for Supervisor-only actions on POC030. |

### Desktop Client Configuration

| What | Screen / Location | Purpose |
|------|------------------|--------|
| `"AC_WipBatchSplittingMode"` unit characteristic at Facility level | Facility M&M -- Links -- Unit Characteristics | Default partial-production behaviour. Values: 1 (Report Full Production Only), 2 (Partial with New Batch), 3 (Partial with No Batch Splitting). Defaults to 1 when unset. |
| `"AC_WipBatchSplittingMode"` unit characteristic at Work Centre level (optional) | Work Centre M&M -- Links -- Unit Characteristics | Optional override of the Facility-level value. Work Centre value takes precedence when present. |
| Work Centre M&M setup | Apriso Desktop -- Work Centre M&M | Standard creation of Work Centres under each Department. |
| Equipment / Machine M&M setup | Apriso Desktop -- Equipment M&M | Standard creation of Machines with `EquipmentType = 2 (Machine)` and linkage to a Work Centre. |
| Employee Role assignment | Apriso Desktop -- Employee Maintenance -- Assignments -- Employee Roles | Assign `MES_Operator` (and / or `MES_Supervisor`) to the relevant Employee records. |

---

## A.6 Screen Layout and Panels

### Mockup

[INSERT MOCKUP IMAGE -- Architect to attach POC010, POC030, POC040 mockups, or reference Figures 2, 4, and POC040 mockup placeholder from the uploaded draft DDS v0.2]

### POC010 -- Department and Work Centre Selection

| Panel | What the Operator sees | What the Operator can do |
|-------|------------------------|--------------------------|
| Header | Console title and screen identifier. | (Read-only.) |
| Department Panel | Tiles, one per active Department in the Operator's Facility, or only the assigned Department if one is configured on the Employee. Tiles wrap; vertical scroll on overflow. | Click a Department tile to select or deselect it. Selecting filters the Work Centre Panel; deselecting clears the filter. |
| Work Centre Panel | Tiles, one per active Work Centre under the visible Department(s), filtered to those with at least one Machine. If the Operator has Work Centres assigned via `EMPLOYEE_WORK_CENTER`, only those tiles appear. Tiles wrap; vertical scroll on overflow. | Click a Work Centre tile to select or deselect it. Only one Work Centre tile is selected at a time. |
| Footer | Back and Continue buttons. | Back: navigate away from the console. Continue: enabled only when a Work Centre is selected; triggers the navigation TEST and proceeds to POC030. |

### POC030 -- Process Operation List

| Panel | What the Operator sees | What the Operator can do |
|-------|------------------------|--------------------------|
| Header | Work Centre description label. Machine dropdown (typeahead). | Choose a Machine from the dropdown to refilter the grid. |
| Process Operations Grid | One row per available operation. Columns: Order No, Operation No, Work Centre, Machine, Product No, Product Description, Batch (lot list), Quantity Allocated, Completed Quantity, UOM, Scheduled Start, Scheduled Completion, Status, Progress (progress bar). Title varies by mode. | Sort and filter columns. Select one row. Single-click and double-click both Select. |
| Grid Buttons | Assign Machine button (Supervisor mode only). | Open the Assign Machine popup for the selected operation. |
| Footer | Back and Continue buttons. | Back: return to POC010. Continue: enabled only when one row is selected; triggers the navigation TEST and proceeds to POC040. |

### POC030 Assign Machine Popup

| Element | Purpose |
|---------|--------|
| Title `Assign Machine` | Popup heading. |
| Machine dropdown (typeahead) | Lists Machines assigned to the current Work Centre with `EquipmentType = 2 (Machine)`. |
| Confirm button | Always enabled. Triggers the Supervisor role and Machine-selected validations and assigns the selected Machine to the selected operation. On success: closes popup and refreshes the grid. |
| Cancel button | Always enabled. Closes the popup without refreshing. |

### POC040 -- Process Operation Execution

| Panel | What the Operator sees | What the Operator can do |
|-------|------------------------|--------------------------|
| Header | Process Order No (`WIP_ORDER.WipOrderNo`), Operation No (`WIP_OPERATION.OprSequenceNo`), Work Centre (medium translation, fallback `WORK_CENTER.WorkCenter`), Machine (`WIP_REQ_RESOURCE → RESOURCE_.ResourceName`), Product No (`WIP_ORDER.ProductID`), Product Description (`PRODUCT → TEXT_TRANSLATION.Medium`), UOM (`WIP_ORDER.UomCode`), Batch dropdown (active lot from `WIP_LOT_NO_STATUS` at this operation where `ProgressStatus IN (21 (In Progress), 33 (New))`), Quantity Allocated (`WIP_CONTENT.QuantityAllocated` for selected lot, `WipContentStatus = 2, WipContentClass = 1`), Completed Quantity (`WIP_CONTENT.TotalProcessed` same filter), Operation Status (`WIP_OPERATION.OperationStatus` translated), Progress Status (`WIP_OPERATION.ProgressStatus` translated). Quantity Allocated and Completed Quantity refresh on Batch dropdown change. Operation Status and Progress Status refresh after each footer action. | Switch the active lot via the Batch dropdown. All other elements are read-only. |
| Tab strip | Tabs whose visibility is controlled by `AD_POC040_TABS_CFG` per Work Centre. Tabs referenced: Work Instructions, Setup, Parameters, Components, Genealogy, Labor, Data Collects. Each tab's body is OUT OF SCOPE of this Canvas. | Switch tab. |
| Footer (common across tabs) | Back, Report Issue, Start, Pause, Resume, Report Production, Complete. Visibility and enablement vary by Operation status and Labor Tracking session value. | Back: navigate to POC030. Report Issue: always visible and always enabled; behaviour defined in the Issue Management DDS (see A.7 Ref 12). Start: triggers `SUBP.20`. Pause: triggers `SUBP.30`. Resume: triggers `SUBP.40`. Report Production: opens the Report Production popup (`POC040.01`); on confirm triggers the `SUBP.50` orchestrator. Complete: opens the Complete Operation confirmation dialog; on confirm triggers `SUBP.80`. |
| Report Production Popup (POC040.01) | Title `Report Production -- Batch: {LotNo}`. Inputs: Good Quantity (integer, non-negative), Production Complete (checkbox; default depends on `"AC_WipBatchSplittingMode"`), Scrap Quantity (integer, non-negative), Reason Code (dropdown, required if Scrap > 0), Comment (text area, optional, only if Scrap > 0). | Confirm to validate and report production. Cancel to close without action. |

---

## A.7 References

| Ref | Document | Version | Source |
|-----|----------|---------|--------|
| 1 | Andea -- Conceptual Design -- Batch Manufacturing | v1.1 (modified 2026-02-02) | AndeaIQ -- /Andea Services Accelerators / Batch Manufacturing |
| 2 | Andea -- Data Model -- Batch Manufacturing | v1.0 (modified 2026-03-25) | AndeaIQ -- /Andea Services Accelerators / Batch Manufacturing -- for Stage C only |
| 3 | Process Order Console DDS draft (input) | v0.2 (modified 2026-04-23) | User upload -- `Batch_Manufacturing_Accelerator_-_DDS_-_PRD_-_Process_Order_Console_-_0_2.docx` |
| 4 | Setup Tab DDS | TBD | To be linked once Architect provides the document. |
| 5 | Work Instruction Tab DDS | TBD | To be linked once Architect provides the document. |
| 6 | Parameters Tab DDS | TBD | To be linked once Architect provides the document. |
| 7 | Components Tab DDS | TBD | To be linked once Architect provides the document. |
| 8 | Genealogy Tab DDS | TBD | To be linked once Architect provides the document. |
| 9 | Labor Tab DDS (Clock-In / Clock-Out) | TBD | To be linked once Architect provides the document. |
| 10 | Data Collects Tab DDS | TBD | To be linked once Architect provides the document. |
| 11 | ERP.IN.01 -- Process Order Download & Explosion DDS | v3.1 | `Solutions/BMA/output/BMA_ERP_IN_01_DDS_v3.1.md` -- upstream context for `WIP_ORDER`, `WIP_OPERATION`, `WIP_CONTENT`, `WIP_LOT_NO_STATUS` initial state. |
| 12 | Issue Management DDS | TBD | To be linked once the Issue Management DDS is authored. Defines the behaviour, target sub-process, and data writes for the Report Issue button on the POC040 footer. |
| 13 | BMA Supervisor Console DDS | v0.1 (2026-04-14) | `Batch_Manufacturing_Accelerator_-_DDS_-_PRD_-_Supervisor_Console_-_0_1.docx` -- defines SCO010 (FlexPart alias: SCO010). The View Details button on SCO010 navigates to POC030 passing `WipOrderNo` and `WipOrderType`, triggering Supervisor mode. |

---

---

# STAGE B -- Design

> **NOT a normal Stage B fill.** This stage has been pre-populated by Tofifi from the uploaded draft DDS v0.2
> by user request, with all rows marked OPEN or DISCUSSING. The challenge loop has not been run.
> All content here is provisional and must be revisited in a Stage B design session before any row is CONFIRMED.

**Stage B completion:** [ ] Action flow locked. Sub-processes defined and stepped. Ready for Stage C.

---

## B.1 Workflow Description

The Process Order Console is a three-screen flow on the Apriso desktop client. The Operator reaches POC010 from the operator menu, selects a Department and a Work Centre, and clicks Continue to reach POC030. On POC030 the Operator (or, in Supervisor mode, the Supervisor) selects one operation, optionally assigns a Machine, and clicks Continue to reach POC040. POC040 is the execution screen: it loads tabs based on `AD_POC040_TABS_CFG` and exposes Start, Pause, Resume, Complete, and Report Production actions in its footer, each invoking a dedicated sub-process. Status: DISCUSSING.

---

## B.2 Configuration

| Parameter / Config Item | Scope | Valid Values | Purpose | Status |
|-------------------------|-------|--------------|---------|--------|
| `"ASP_LABOR_TRACKING_MODE"` | Facility-wide System Parameter | `ENABLED`, `DISABLED` | Default when not configured: `DISABLED`. Controls whether Labor Tracking gate runs before any POC040 execution action. | DISCUSSING |
| `AD_POC040_TABS_CFG` | Advanced Determination, per Work Centre | One criterion row per (WorkCenter, TabCode, Active) combination. TabCode values: `WORK_INST`, `SETUP`, `PARAM`, `COMP`, `GEN`, `LABOR` | Default when no criteria rows exist for a Work Centre: all tabs visible. Returns the visible tab list for POC040. | DISCUSSING |
| `"AC_WipBatchSplittingMode"` (Unit Characteristic) | Facility level, optionally overridden at Work Centre level | `1` (Full Production Only), `2` (Partial with New WIP Batch), `3` (Partial with Same WIP Batch) | Default when unset at both levels: `1`. Drives the Mode 1 / 2 / 3 routing in `SUBP.53` and the default state of the Production Complete checkbox in the Report Production popup. | CONFIRMED |
| `MES_Operator` security role | Per Employee | (role assigned / not assigned) | Required for access to POC010, POC030, and POC040. | DISCUSSING |
| `MES_Supervisor` security role | Per Employee | (role assigned / not assigned) | Required for Supervisor-mode actions on POC030 (Assign Machine). | DISCUSSING |
| Equipment configuration | Per Work Centre | Each Work Centre has at least one Equipment record with `EquipmentType = 2 (Machine)` linked. | Work Centres without a linked Machine are not selectable on POC010. | DISCUSSING |

---

## B.3 Action Flow

> Top-level navigation TEST steps that route between screens.
> The execution actions on POC040 (Start, Pause, Resume, Complete, Report Production) trigger sub-processes
> directly; they are not modelled as top-level TEST rows. See B.4 / B.5 for the SUBP detail.

| Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|-----------|-----------|-------------|---------------|--------|
| TEST.10.A | POC010 Continue -- Work Centre Selected | TEST | The system reads the Work Centre tile selection state from the POC010 Work Centre Panel. If no Work Centre tile is selected: system returns error -- `"Error! Please select a Work Centre."`. If a Work Centre tile is selected: TEST.10.B. | (screen state) | CONFIRMED |
| TEST.10.B | POC010 Continue -- Work Centre Valid | TEST | The system reads `WORK_CENTER` for the record identified by the selected Work Centre code and `Facility` = current Facility. If no such record exists: system returns error -- `"Error! Work Centre does not exist within the current Facility."`. If a record exists: navigate to POC030. | `WORK_CENTER` | CONFIRMED |
| TEST.20.A | POC030 Continue -- Operation Selected | TEST | The system reads the operation row selection state from the POC030 Process Operations Grid. If no row is selected: system returns error -- `"Error! Please select a valid operation."`. If a row is selected: TEST.20.B. | (screen state) | CONFIRMED |
| TEST.20.B | POC030 Continue -- Machine Assigned | TEST | The system reads `WIP_REQ_RESOURCE` for the record identified by the selected operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`). If no record exists (no Machine assigned) and `@ScreenMode = STANDARD`: system returns error -- `"Error! Work cannot be started because the operation has no Machine assigned. Please reach out to your Supervisor."`. If no record exists and `@ScreenMode = SUPERVISOR`: system returns error -- `"Error! Please assign a Machine to the operation before proceeding."`. If a record exists: navigate to POC040. | `WIP_REQ_RESOURCE` | CONFIRMED |

---

## B.4 Sub-Process Definitions

| SUBP ID | Name | Description | Triggers | Inputs | Outputs | Status |
|---------|------|-------------|----------|--------|---------|--------|
| SUBP.05 | Initialise POC030 / POC010 (Screen Mode + Labor Tracking) | On POC030: checks external parameters `WipOrderNo` and `WipOrderType`; if both present and non-null → `@ScreenMode = SUPERVISOR`; if absent → `@ScreenMode = STANDARD`. On POC010 and POC030: reads `"ASP_LABOR_TRACKING_MODE"` and stores `@LaborTrackingMode` in session context. Both values remain fixed for the duration of the console session. | POC010 / POC030 screen initialisation. | Optional `WipOrderNo`, `WipOrderType` (POC030); current Facility. | `@ScreenMode`, `@LaborTrackingMode` session values. | DISCUSSING |
| SUBP.06 | Filter Work Centres for Selected Department | Filters and renders the Work Centre tile list for the Department selected by the Operator on POC010. | Operator selects a Department tile on POC010. | Selected Department, current Facility. | Work Centre tile list. | DISCUSSING |
| SUBP.07 | Initialise POC040 (Tabs, Batch Splitting, First Operation flag) | Evaluates `AD_POC040_TABS_CFG` for the current Work Centre and stores the visible-tab list in session context. Reads `"AC_WipBatchSplittingMode"` for the current Work Centre, falling back to Facility, and stores the value in session context. Determines whether the current operation is the first operation in the routing and stores `IsFirstOperation` flag. All three values remain fixed for the duration of the console session. | POC040 screen initialisation (after navigation from POC030). | Current Work Centre, current Facility, current operation context. | `@VisibleTabs`, `@BatchSplittingMode`, `@IsFirstOperation` session values. | DISCUSSING |
| SUBP.10 | Assign Machine | Assigns a Machine to an operation that has no `WIP_REQ_RESOURCE` record. Available only to users with the `MES_Supervisor` role. | POC030 grid -- Supervisor clicks Assign Machine on the popup. | Selected operation, selected Machine, current user role. | New / updated `WIP_REQ_RESOURCE` record. | DISCUSSING |
| SUBP.20 | Start Operation | Validates the operation is in New status and that the Process Order is not on hold. If this is the first operation to be started, updates the Process Order to Started and sends `ERP.OUT.20` STARTED. Updates the operation to Started / In Progress, opens a `LITE_LABOR` interval, updates `WIP_LOT_NO_STATUS`, and creates `WIP_OPERATION_STEP` records based on the Setup Tab configuration. | POC040 footer -- Operator clicks Start. Called after `SUBP.60` passes when `@LaborTrackingMode = ENABLED`, otherwise directly. | Current operation, current user, `@IsFirstOperation`, visible-tab list. | Updated `WIP_ORDER`, `WIP_OPERATION`, `LITE_LABOR`, `WIP_LOT_NO_STATUS`, `WIP_OPERATION_STEP`. Sent `ERP.OUT.20` (conditional). | DISCUSSING |
| SUBP.30 | Pause Operation | Validates the operation is In Progress, updates `WIP_OPERATION.ProgressStatus` to `29 (Paused)`, and closes the current `LITE_LABOR` interval. The optional Process Order ProgressStatus write is pending OP-14. | POC040 footer -- Operator clicks Pause. Called after `SUBP.60` passes when `@LaborTrackingMode = ENABLED`, otherwise directly. | Current operation, current user. | Updated `WIP_OPERATION`, `LITE_LABOR`, and possibly `WIP_ORDER` (pending OP-14). | DISCUSSING |
| SUBP.40 | Resume Operation | Validates the operation is Paused (`WIP_OPERATION.ProgressStatus = 29`), updates `WIP_OPERATION.ProgressStatus` to `21 (In Progress)`, and opens a new `LITE_LABOR` interval. The optional Process Order ProgressStatus write is pending OP-14. | POC040 footer -- Operator clicks Resume. Called after `SUBP.60` passes when `@LaborTrackingMode = ENABLED`, otherwise directly. | Current operation, current user. | Updated `WIP_OPERATION`, new `LITE_LABOR`, and possibly `WIP_ORDER` (pending OP-14). | DISCUSSING |
| SUBP.50 | Report Production (Orchestrator) | Orchestrates the full Report Production flow by calling four child sub-processes in sequence: validation (`SUBP.51`), production recording at the current operation (`SUBP.52`), forward quantity allocation and Genealogy (`SUBP.53`), and ERP outbound messaging (`SUBP.54`). Stops if `SUBP.51` raises an error. | POC040 footer -- Operator clicks Report Production, opening `POC040.01`. Operator confirms the popup. Called after `SUBP.60` passes when `@LaborTrackingMode = ENABLED`, otherwise directly. | Reported good and scrap quantities, reason code, comment, current operation, active lot. | All writes performed by `SUBP.52` and `SUBP.53`. ERP messages sent by `SUBP.54`. | DISCUSSING |
| SUBP.51 | Validate Report Production | Pre-write validation. Checks Setup completion (when Setup Tab configured), confirms at least one component consumption recorded for the active lot, validates good quantity > 0, validates reported quantity does not exceed total consumed component quantity. No writes. | Called from `SUBP.50` first. | Reported good and scrap quantities, current operation, active lot, visible-tab list. | Validation pass / fail. | DISCUSSING |
| SUBP.52 | Record Production at Op N | Creates a scrap `WIP_CONTENT` record when scrap > 0, updates `WIP_CONTENT` and `WIP_LOT_NO_STATUS` for the active lot at the current operation, and writes component Genealogy records linking the produced lot to all consumed component lots. Runs on every Report Production, including the last operation. | Called from `SUBP.50` after `SUBP.51` passes. | Reported quantities, current operation, active lot. | New / updated `WIP_CONTENT`, updated `WIP_LOT_NO_STATUS`, new `GENEALOGY`. | DISCUSSING |
| SUBP.53 | Allocate Quantity to Op N+1 | Routes the produced quantity forward based on the WIP Batch Splitting mode. Called only when the current operation is not the last in the routing (gate at `TEST.50.A`). Mode 1 and 3: read destination sequence and create / update `WIP_CONTENT` and `WIP_LOT_NO_STATUS` at Op N+1. Mode 2: generate a new child lot, allocate to Op N+1, and write lot-split Genealogy. | Called from `SUBP.50` after `TEST.50.A` confirms not last operation. | Reported good quantity, current operation, active lot, `@BatchSplittingMode`. | New / updated `WIP_CONTENT`, `WIP_LOT_NO_STATUS`, new `LOT_NO`, `WIP_ORDER_LOT`, `GENEALOGY`. | DISCUSSING |
| SUBP.54 | Send ERP Outbound Messages | Fires Operation Confirmation (`ERP.OUT.10`, always), backflush Goods Issue (`ERP.OUT.30`, conditional on bulk components), and Goods Receipt (`ERP.OUT.40`, conditional on last operation with all lots declared). | Called from `SUBP.50` after `SUBP.53` (or directly from `TEST.50.A` YES path). | Current operation, current Work Centre, reported quantities, Process Order. | Sent `ERP.OUT.10`, `ERP.OUT.30` (conditional), `ERP.OUT.40` (conditional). | DISCUSSING |
| SUBP.60 | Labor Tracking Gate | Validates that at least one Operator is clocked in at the current Work Centre and, on pass, creates or closes an operation-level `LABOR` record based on the Action type input parameter (START, RESUME, HOLD, COMPLETE; REPORT pending OP-18). The `@LaborTrackingMode = ENABLED` check is enforced by the caller; SUBP.60 is invoked only when Labor Tracking is enabled. | Called from `SUBP.20`, `SUBP.30`, `SUBP.40`, `SUBP.50`, `SUBP.80` when `@LaborTrackingMode = ENABLED`. Action type passed as input. | Current Work Centre, current user, current operation, Action type. | New / closed operation-level `LABOR` record. | DISCUSSING |
| SUBP.70 | Validate Order Operation Status | Common validation set for POC040 footer actions: checks the action token is valid and that `WIP_ORDER.WorkOrderStatus` and `WIP_OPERATION.OperationStatus` / `ProgressStatus` are in the expected state for the action. | Triggered by `SUBP.20`, `SUBP.30`, `SUBP.40`, `SUBP.50` per the draft. (See OP-09 -- exact placement in each SUBP's flow not stated in draft.) | Action token, current Process Order, current operation. | Validation pass / fail. | DISCUSSING |
| SUBP.80 | Complete Operation | Displays a confirmation dialog, validates that all lots are fully declared and all upstream operations are complete, marks the operation Completed, closes the active `LITE_LABOR` interval, updates `WIP_LOT_NO_STATUS` to Completed, and (if last operation) completes the Process Order and sends `ERP.OUT.20` COMPLETED. | POC040 footer -- Operator clicks Complete and confirms the Complete Operation dialog. Called after `SUBP.60` passes when `@LaborTrackingMode = ENABLED`, otherwise directly. | Current operation, current Process Order. | Updated `WIP_OPERATION`, `LITE_LABOR`, `WIP_LOT_NO_STATUS`, `WIP_ORDER`. Sent `ERP.OUT.20` (conditional). | DISCUSSING |

---

## B.5 Sub-Process Steps

> Transcribed verbatim from the uploaded draft DDS v0.2.
> All rows DISCUSSING -- challenge loop not yet run.
> Notation has been normalised to the Apriso conventions (status code form, error message prefix, table name casing).
> Numbering errors and inconsistencies are preserved and raised in C.3 Open Points (see OP-10 ... OP-14).

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.05 | TEST.05.05 | Determine screen mode (Standard vs Supervisor) | TEST | The system reads the external parameters `WipOrderNo` and `WipOrderType` on POC030 screen initialisation. If both are present and non-null (entry via SCO010 "View Details" button): `@ScreenMode` session value is set to `SUPERVISOR`. If either is absent or null (standard Operator entry via POC010): `@ScreenMode` session value is set to `STANDARD`. The session value remains fixed for the duration of the console session. Proceeds to TEST.05.10. | (external parameters) | DISCUSSING |
| SUBP.05 | TEST.05.10 | Read Labor Tracking configuration | TEST | The system reads system parameter `"ASP_LABOR_TRACKING_MODE"` for the current Facility. If `"ASP_LABOR_TRACKING_MODE" = ENABLED`: `@LaborTrackingMode` session value is set to `ENABLED`. If `"ASP_LABOR_TRACKING_MODE" = DISABLED` or the parameter is not configured: `@LaborTrackingMode` session value is set to `DISABLED`. The session value remains fixed for the duration of the console session. | `SYSTEM_PARAMETER_VALUE` | DISCUSSING |
| SUBP.06 | PROC.06.10 | Load Work Centres for Department | PROC | The system reads `WORK_CENTER` for all records where `Department` = selected Department and `Facility` = current Facility. The Work Centre tile list is rendered from the result set, replacing the Department tile view. Each tile displays `WORK_CENTER.WorkCenterName` (or `WORK_CENTER.WorkCenter` if `WorkCenterName` is not populated). The Operator selects one Work Centre and clicks Continue to proceed to POC030. | `WORK_CENTER` | DISCUSSING |
| SUBP.07 | PROC.07.10 | Evaluate tab visibility | PROC | The system evaluates `AD_POC040_TABS_CFG` for the current Work Centre and stores the resulting tab visibility list in session context. If no criteria rows exist for the Work Centre, all tabs are included in the visible list by default. Proceeds to PROC.07.20. | `AD_POC040_TABS_CFG` | DISCUSSING |
| SUBP.07 | PROC.07.20 | Read WIP Batch Splitting mode | PROC | The system reads unit characteristic `"AC_WipBatchSplittingMode"` for the current Work Centre. If not found at Work Centre level, the system reads it for the current Facility. If not found at either level, `@BatchSplittingMode` session value defaults to `1 (Full Production Only)`. The session value remains fixed for the duration of the console session. Proceeds to PROC.07.30. | `UNIT_CHARACTERISTIC_` | CONFIRMED |
| SUBP.07 | PROC.07.30 | Determine first-operation flag | PROC | The system determines whether the current operation is the first operation in the Process Order routing. It reads `WIP_OPERATION_SEQUENCE` for the current operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`). If a record exists with `SequenceType = "FIRST"`: `@IsFirstOperation` session flag is set to YES. If no such record exists: `@IsFirstOperation` is set to NO. The session flag remains fixed for the duration of the console session. | `WIP_OPERATION_SEQUENCE` | DISCUSSING |
| SUBP.10 | TEST.10.A | Machine selected | TEST | The system reads the Machine selection from the Assign Machine popup. If no Machine has been selected: system returns error -- `"Error! A Machine has not been selected."`. If a Machine has been selected: TEST.10.B. | (popup state) | DISCUSSING |
| SUBP.10 | TEST.10.B | User is Supervisor | TEST | The system reads `EMPLOYEE_ROLE -> ROLE.Role` for the current user and checks for `MES_Supervisor`. If `MES_Supervisor` is not assigned: system returns error -- `"Error! Current user does not have sufficient access to perform this action."`. If `MES_Supervisor` is assigned: PROC.10. | `EMPLOYEE_ROLE`, `ROLE` | DISCUSSING |
| SUBP.10 | PROC.10 | Assign Machine to Operation | PROC | The system merges into `WIP_REQ_RESOURCE`. `WipOrderNo` (key) = `WIP_ORDER.WipOrderNo`. `WipOrderType` (key) = `WIP_ORDER.WipOrderType`. `OprSequenceNo` (key) = `WIP_OPERATION.OprSequenceNo`. `ResourceName` resolved from `EQUIPMENT -> RESOURCE_.ResourceName` of the selected Machine. `ResourceType` resolved from `EQUIPMENT -> RESOURCE_.ResourceType` of the selected Machine. `ResourceID` resolved from `EQUIPMENT.ResourceID` of the selected Machine. (See OP-15 -- step ID is bare `PROC.10` without sub-numbering, deviating from convention `PROC.10.10`.) | `WIP_REQ_RESOURCE`, `EQUIPMENT`, `RESOURCE_` | DISCUSSING |
| SUBP.20 | TEST.20.A | Operation valid for Start | TEST | The system reads `WIP_OPERATION.OperationStatus` for the operation identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. If `OperationStatus = 1 (New)`: TEST.20.B. If `OperationStatus` is any other value: system returns error -- `"Error! Operation cannot be started. The operation is not in New status."`. | `WIP_OPERATION` | DISCUSSING |
| SUBP.20 | TEST.20.B | Process Order on hold | TEST | The system reads `WIP_ORDER.ProgressStatus` for the Process Order identified by `WipOrderNo`, `WipOrderType`. If `ProgressStatus = 22 (Held)`: system returns error -- `"Error! Operation cannot be started. The Process Order is currently on hold. Resume the held operation before starting another."`. If `ProgressStatus` is any other value: TEST.20.C. | `WIP_ORDER` | DISCUSSING |
| SUBP.20 | TEST.20.C | First operation for this Process Order | TEST | The system reads `@IsFirstOperation` session flag set during SUBP.07 (PROC.07.30). If `@IsFirstOperation = YES`: PROC.20.10, then PROC.20.20. If `@IsFirstOperation = NO`: PROC.20.20 directly. | (session) | DISCUSSING |
| SUBP.20 | PROC.20.10 | Update Process Order to Started | PROC | Runs only when `@IsFirstOperation = YES`. The system updates `WIP_ORDER` for the record identified by `WipOrderNo`, `WipOrderType`. `WorkOrderStatus = 2 (Started)`. `ActualStartDate` = current UTC date and time. Proceeds to PROC.20.20. | `WIP_ORDER` | DISCUSSING |
| SUBP.20 | PROC.20.20 | Update Operation to Started | PROC | The system updates `WIP_OPERATION` for the record identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. `OperationStatus = 4 (Started)`. `ProgressStatus = 21 (In Progress)`. `ActualStartDate` = current UTC date and time. Proceeds to PROC.20.21. | `WIP_OPERATION` | DISCUSSING |
| SUBP.20 | PROC.20.21 | Record Operation Labor time | PROC | The system creates one `LITE_LABOR` record. `EmployeeID` = current user. `WipOrderNo`, `WipOrderType`, `OprSequenceNo` = current operation context. `WorkCenter` = current Work Centre. `ResourceName` resolved from `WIP_REQ_RESOURCE` (assigned Machine). `ResourceType` resolved from `WIP_REQ_RESOURCE`. `Facility` = current Facility. `StartTime` = current UTC date and time. `LaborStatus = 1 (Active)`. `DurationInSeconds` = NULL (interval is open; set on close). | `LITE_LABOR`, `WIP_REQ_RESOURCE` | DISCUSSING |
| SUBP.20 | PROC.20.30 (a) | Update WIP_LOT_NO_STATUS to In Progress | PROC | The system updates the existing `WIP_LOT_NO_STATUS` record for the active lot at this operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`, `LotNo` = active lot, `ProductID = WIP_ORDER.ProductID`); this record was created by `ERP.IN.01` at `ProgressStatus = 33 (New)` during explosion. `ProgressStatus = 21 (In Progress)`. Proceeds to TEST.20.D. (See OP-11 -- step ID PROC.20.30 reused.) | `WIP_LOT_NO_STATUS` | DISCUSSING |
| SUBP.20 | PROC.20.30 (b) | Update Process Order to Started (duplicate) | PROC | Draft contains a second `PROC.20.30` titled "Update Progress Order to Started" with `WIP_ORDER.WorkOrderStatus = 2 (Started)` and `ActualStartDate` = current UTC. This duplicates `PROC.20.10`. (See OP-11.) | `WIP_ORDER` | OPEN |
| SUBP.20 | TEST.20.D | Setup Tab configured for this Work Centre | TEST | The system reads the `@VisibleTabs` list set by SUBP.07 to determine whether the Setup Tab is included. If the Setup Tab is in `@VisibleTabs`: PROC.20.40. If the Setup Tab is not in `@VisibleTabs`: PROC.20.50. | (session) | DISCUSSING |
| SUBP.20 | PROC.20.40 | Create Setup and Running step records | PROC | Triggered when the Setup Tab is configured for this Work Centre. The system creates two `WIP_OPERATION_STEP` records for the current operation. First record (Setup step): `WipOrderNo`, `WipOrderType`, `OprSequenceNo` = current operation context. `SequenceNo = 10`. `StepName = "Setup"`. `OperationActivityType = 2 (General Operation)`. `ProgressStatus = 21 (In Progress)`. `ActualStartDate` = current UTC. Second record (Running step): `WipOrderNo`, `WipOrderType`, `OprSequenceNo` = current operation context. `SequenceNo = 20`. `StepName = "Running"`. `OperationActivityType = 2 (General Operation)`. `ProgressStatus = 33 (Not Started)`. Proceeds to TEST.20.E. | `WIP_OPERATION_STEP` | DISCUSSING |
| SUBP.20 | PROC.20.50 | Create Running step record | PROC | Triggered when the Setup Tab is not configured for this Work Centre. The system creates one `WIP_OPERATION_STEP` record for the current operation. `WipOrderNo`, `WipOrderType`, `OprSequenceNo` = current operation context. `StepName = "Running"`. `SequenceNo` = previous SequenceNo + 10. `OperationActivityType = 2 (General Operation)`. `ProgressStatus = 33 (Not Started)`. `ActualStartDate` = current UTC. Proceeds to TEST.20.E. (See OP-12 -- "previous SequenceNo + 10" semantics unclear when no prior step exists.) | `WIP_OPERATION_STEP` | DISCUSSING |
| SUBP.20 | TEST.20.E | First operation flag set | TEST | The system reads `@IsFirstOperation` session flag from SUBP.07. If `@IsFirstOperation = YES`: PROC.20.60. If `@IsFirstOperation = NO`: SUBP.20 concludes. | (session) | DISCUSSING |
| SUBP.20 | PROC.20.60 | Send Process Order Start Outbound Message | PROC | Runs only when `@IsFirstOperation = YES`. The system executes `ERP.OUT.20` Process Order Status Update in asynchronous mode. `Facility = WIP_ORDER.ReleasedFacility`. `ProcessOrder = WipOrderNo`. `Status = "STARTED"`. `EventTime` = current UTC. | `WIP_ORDER`, `ERP.OUT.20` | DISCUSSING |
| SUBP.30 | TEST.30.A | Operation valid for Pause | TEST | The system reads `WIP_OPERATION.ProgressStatus` for the operation identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. If `ProgressStatus = 21 (In Progress)`: PROC.30.10. (Draft says "PROC.40.10" in error -- see OP-13.) If `ProgressStatus` is any other value: system returns error -- `"Error! Operation cannot be paused. The operation is not in In-Progress status."`. | `WIP_OPERATION` | DISCUSSING |
| SUBP.30 | PROC.30.10 | Update Operation to Paused | PROC | The system updates `WIP_OPERATION` for the record identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. `ProgressStatus = 29 (Paused)`. | `WIP_OPERATION` | CONFIRMED |
| SUBP.30 | PROC.30.20 | Close Active Operation Labor | PROC | The system closes the current active `LITE_LABOR` record for this operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`, `LaborStatus = 1 (Active)`). `EndTime` = current UTC. `LaborStatus = 2 (Inactive)`. `DurationInSeconds = EndTime - StartTime` in seconds. | `LITE_LABOR` | DISCUSSING |
| SUBP.30 | PROC.30.30 | Update Process Order ProgressStatus | PROC | If retained, the system updates `WIP_ORDER` for the record identified by `WipOrderNo`, `WipOrderType`. `ProgressStatus = 29 (Paused)` (value aligned with `WIP_OPERATION.ProgressStatus` per OP-01 resolution). Whether this step should exist at all -- given multi-operation orders -- is pending OP-14. | `WIP_ORDER` | OPEN |
| SUBP.40 | TEST.40.05 | Operation valid for Resume | TEST | The system reads `WIP_OPERATION.ProgressStatus` for the operation identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. If `ProgressStatus = 29 (Paused)`: PROC.40.10. (Draft says "PROC.50.10" in error -- see OP-13.) If `ProgressStatus` is any other value: system returns error -- `"Error! Operation cannot be resumed. The operation is not in Paused status."`. | `WIP_OPERATION` | DISCUSSING |
| SUBP.40 | PROC.40.10 | Update Operation to In Progress | PROC | The system updates `WIP_OPERATION` for the record identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. `ProgressStatus = 21 (In Progress)`. | `WIP_OPERATION` | DISCUSSING |
| SUBP.40 | PROC.40.20 | Record Operation Labor Time | PROC | The system creates one new `LITE_LABOR` record. `EmployeeID` = current user. `WipOrderNo`, `WipOrderType`, `OprSequenceNo` = current operation context. `WorkCenter` = current Work Centre. `ResourceName` = assigned Machine. `ResourceType` = Equipment type. `Facility` = current Facility. `StartTime` = current UTC. `LaborStatus = 1 (Active)`. | `LITE_LABOR` | DISCUSSING |
| SUBP.40 | PROC.40.30 | Resume Order | PROC | The system updates `WIP_ORDER` for the record identified by `WipOrderNo`, `WipOrderType`. `ProgressStatus = 21 (In Progress)`. | `WIP_ORDER` | DISCUSSING |
| SUBP.50 | (orchestration) | -- | PROC | SUBP.50 is an orchestrator. Steps are calls to child sub-processes: SUBP.51 -> SUBP.52 -> TEST.50.A -> (SUBP.53 if not last operation) -> SUBP.54. See SUBP.51 - SUBP.54 rows below. | (orchestration) | DISCUSSING |
| SUBP.50 | TEST.50.A | Last operation in the routing | TEST | The system reads `WIP_OPERATION_SEQUENCE` for the record where `WipOrderNo`, `WipOrderType`, `OprSequenceNo` match the current operation. If a record with `SequenceType = "END"` exists for this `OprSequenceNo` (this is the last operation in the routing): SUBP.54 (no forward allocation). If no such record exists (this is not the last operation): SUBP.53. | `WIP_OPERATION_SEQUENCE` | DISCUSSING |
| SUBP.51 | TEST.51.C | Component consumption recorded | TEST | The system reads `WIP_CONTENT` for this operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`) where `WipContentStatus = 1 (Components)`. For each such record, the system reads `WIP_CONTENT_DETAIL` to determine whether any consumption entry exists for the active lot. If no component consumption record exists for the active lot: system returns error -- `"Error! Production cannot be reported. No component consumption has been recorded for this lot. Record component consumption on the Components Tab before reporting production."`. If at least one consumption record exists: TEST.51.D. (See OP-17 -- the draft has TEST.51.C as the first step and does not include TEST.51.A or TEST.51.B; numbering gap.) | `WIP_CONTENT`, `WIP_CONTENT_DETAIL` | DISCUSSING |
| SUBP.51 | TEST.51.D | Good quantity greater than zero | TEST | The system reads the good quantity entered by the Operator in the POC040.01 popup. If good quantity is zero or negative: system returns error -- `"Error! Good quantity must be greater than zero."`. If good quantity > 0: TEST.51.E. | (popup input) | DISCUSSING |
| SUBP.51 | TEST.51.E | Reported quantity within consumed quantity | TEST | The system reads `WIP_CONTENT` for this operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`) where `WipContentStatus = 1 (Components)`. For each such record, the system reads `WIP_CONTENT_DETAIL` for the active lot and sums `QuantityAllocated` to calculate total consumed component quantity. Finished goods records (`WipContentStatus = 2`) are excluded. If `(good quantity + scrap quantity) > total consumed component quantity`: system returns error -- `"Error! Reported quantity cannot exceed the total consumed component quantity for this lot."`. If `(good quantity + scrap quantity) <= total consumed component quantity`: SUBP.51 concludes with validation pass. | `WIP_CONTENT`, `WIP_CONTENT_DETAIL` | DISCUSSING |
| SUBP.52 | TEST.52.A | Scrap quantity greater than zero | TEST | The system reads the scrap quantity entered by the Operator in the POC040.01 popup. If scrap quantity > 0: PROC.52.10, then PROC.52.20. If scrap quantity = 0: PROC.52.20 directly. | (popup input) | DISCUSSING |
| SUBP.52 | PROC.52.10 | Create scrap record | PROC | Conditional step. Runs only when scrap quantity > 0. The system creates one `WIP_CONTENT` record. `WipOrderNo`, `WipOrderType`, `OprSequenceNo` = current operation context. `LotNo` = active lot number (from POC040 header dropdown). `ProductID = WIP_ORDER.ProductID`. `WipContentStatus = 2 (Finished Goods)`. `WipContentClass = 3 (Scrapped)`. `QuantityAllocated = 0` (scrap is not allocated forward). `TotalProcessed` = scrap quantity entered by the Operator. | `WIP_CONTENT` | DISCUSSING |
| SUBP.52 | PROC.52.20 | Update WIP_CONTENT and lot status at Op N | PROC | The system updates `WIP_CONTENT` for the active lot at Op N for the record identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`, `LotNo`, `WipContentStatus = 2 (Finished Goods)`, `WipContentClass = 1 (Good)`. `TotalProcessed = TotalProcessed + reported good quantity`. `QuantityAllocated = QuantityAllocated - reported good quantity`. The system then checks the resulting `QuantityAllocated`. If `QuantityAllocated = 0` after the update: the system updates the existing `WIP_LOT_NO_STATUS` record for the active lot at Op N (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`, `LotNo`, `ProductID`). `ProgressStatus = 36 (Completed)`. If `QuantityAllocated > 0`: no `WIP_LOT_NO_STATUS` update (Mode 3 partial). Proceeds to PROC.52.30. | `WIP_CONTENT`, `WIP_LOT_NO_STATUS` | DISCUSSING |
| SUBP.52 | PROC.52.30 | Write component Genealogy | PROC | The system reads `WIP_CONTENT` for this operation where `WipContentStatus = 1 (Components)`. For each such record, the system reads `WIP_CONTENT_DETAIL` to identify all distinct component `LotNo` values consumed for this operation. For each distinct component `LotNo`, the system creates one `GENEALOGY` record. `ParentProductID = WIP_ORDER.ProductID`. `ParentLotNo` = active produced lot number. `ProductID` resolved from `WIP_COMPONENT.ProductID` via `WIP_CONTENT.ProductID`. `LotNo` = component lot number from `WIP_CONTENT_DETAIL`. `Quantity` = reported good quantity. `UomCode = WIP_ORDER.UomCode`. This step has no dependency on Op N+1 allocation and runs on every Report Production event including the last operation. SUBP.52 concludes. | `GENEALOGY`, `WIP_CONTENT`, `WIP_CONTENT_DETAIL`, `WIP_COMPONENT`, `WIP_ORDER` | DISCUSSING |
| SUBP.53 | TEST.53.A | WIP Batch Splitting mode | TEST | The system reads `@BatchSplittingMode` from session context. (SUBP.53 is invoked only when not the last operation, guaranteed by TEST.50.A.) If `@BatchSplittingMode = 1 (Full Production Only)`: PROC.53.20, then TEST.53.C. If `@BatchSplittingMode = 2 (Partial with New WIP Batch)`: PROC.53.30, then PROC.53.31. If `@BatchSplittingMode = 3 (Partial with Same WIP Batch)`: PROC.53.20, then TEST.53.C. | (session) | DISCUSSING |
| SUBP.53 | PROC.53.20 | Read destination operation sequence | PROC | Runs for Mode 1 and Mode 3 only. The system reads `WIP_OPERATION_SEQUENCE.DestinationOprSequenceNo` where `OprSequenceNo` = current and `SequenceType = "NEXT"`. No write performed. Proceeds to TEST.53.C. | `WIP_OPERATION_SEQUENCE` | DISCUSSING |
| SUBP.53 | TEST.53.C | WIP_CONTENT at Op N+1 exists for this lot | TEST | The system reads `WIP_CONTENT` identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo = DestinationOprSequenceNo`, `LotNo` = active lot, `WipContentStatus = 2 (Finished Goods)`, `WipContentClass = 1 (Good)`. If no such record exists (first report of this lot at Op N+1): PROC.53.21. If a record already exists (Mode 3 subsequent partial): PROC.53.22. | `WIP_CONTENT` | DISCUSSING |
| SUBP.53 | PROC.53.21 | Create WIP_CONTENT at Op N+1 | PROC | Runs from TEST.53.C NO path. Applies to Mode 1 (always) and Mode 3 first partial. The system creates one `WIP_CONTENT` record. `WipOrderNo`, `WipOrderType`, `OprSequenceNo = DestinationOprSequenceNo`. `LotNo` = active lot. `QuantityAllocated` = reported good quantity. `WipContentStatus = 2 (Finished Goods)`. `WipContentClass = 1 (Good)`. `ProductID = WIP_ORDER.ProductID`. Proceeds to TEST.53.D. | `WIP_CONTENT` | DISCUSSING |
| SUBP.53 | PROC.53.22 | Update WIP_CONTENT at Op N+1 | PROC | Runs from TEST.53.C YES path. Applies to Mode 3 only (subsequent partials accumulate at Op N+1 under the same lot, merge behaviour). The system updates the existing record. `QuantityAllocated = QuantityAllocated + reported good quantity`. Proceeds to TEST.53.D. | `WIP_CONTENT` | DISCUSSING |
| SUBP.53 | TEST.53.D | WIP_LOT_NO_STATUS at Op N+1 exists for this lot | TEST | The system reads `WIP_LOT_NO_STATUS` identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo = DestinationOprSequenceNo`, `LotNo`, `ProductID`. If no such record exists: PROC.53.23. If a record already exists: SUBP.53 concludes (Mode 3 subsequent report). | `WIP_LOT_NO_STATUS` | DISCUSSING |
| SUBP.53 | PROC.53.23 | Create WIP_LOT_NO_STATUS at Op N+1 | PROC | Runs from TEST.53.D NO path. The system creates one `WIP_LOT_NO_STATUS` record. `WipOrderNo` = current. `WipOrderType` = current. `OprSequenceNo = DestinationOprSequenceNo`. `LotNo` = active lot. `ProductID = WIP_ORDER.ProductID`. `ProgressStatus = 33 (New)`. SUBP.53 concludes. | `WIP_LOT_NO_STATUS` | DISCUSSING |
| SUBP.53 | PROC.53.30 | Generate child lot and allocate to Op N+1 | PROC | Runs for Mode 2 only. The system generates a new lot number via the Apriso `LOT_NO` system sequence (prefix `"L"`). Creates `LOT_NO` record. `LotNo` = generated lot number. `ProductID = WIP_ORDER.ProductID`. Creates `WIP_ORDER_LOT` record linking the child lot to the Process Order. Reads `DestinationOprSequenceNo` from `WIP_OPERATION_SEQUENCE` (`SequenceType = "NEXT"`). Creates `WIP_CONTENT` for the child lot at Op N+1. `WipOrderNo`, `WipOrderType`, `OprSequenceNo = DestinationOprSequenceNo`. `LotNo` = generated lot number. `QuantityAllocated` = reported good quantity. `WipContentStatus = 2 (Finished Goods)`. `WipContentClass = 1 (Good)`. `ProductID = WIP_ORDER.ProductID`. Creates `WIP_LOT_NO_STATUS` for the child lot at Op N+1. `OprSequenceNo = DestinationOprSequenceNo`. `LotNo` = generated lot number. `ProductID = WIP_ORDER.ProductID`. `ProgressStatus = 33 (New)`. Proceeds to PROC.53.31. | `LOT_NO`, `WIP_ORDER_LOT`, `WIP_OPERATION_SEQUENCE`, `WIP_CONTENT`, `WIP_LOT_NO_STATUS` | DISCUSSING |
| SUBP.53 | PROC.53.31 | Write lot-split Genealogy | PROC | Runs for Mode 2 only. The system creates one `GENEALOGY` record for the lot split. `ParentProductID = WIP_ORDER.ProductID`. `ParentLotNo` = active (parent) lot number. `ProductID = WIP_ORDER.ProductID`. `LotNo` = generated child lot number. `Quantity` = reported good quantity. `UomCode = WIP_ORDER.UomCode`. Component Genealogy is written in PROC.52.30 and not repeated here. SUBP.53 concludes. | `GENEALOGY` | DISCUSSING |
| SUBP.54 | PROC.54.10 | Send Operation Confirmation | PROC | The system calculates `RunningTime` as the sum of `LITE_LABOR.DurationInSeconds` for all records where `WipOrderNo`, `WipOrderType`, `OprSequenceNo` match the current operation and `LaborStatus = 2 (Inactive)`. The system executes `ERP.OUT.10` in asynchronous mode. `Facility = WIP_ORDER.ReleasedFacility`. `ProcessOrder = WipOrderNo`. `Operation = WIP_OPERATION.OperationCode`. `WorkCenter` = current Work Centre. `GoodQuantity` = reported good quantity. `ScrapQuantity` = reported scrap quantity. `RunningTime` = calculated sum in seconds. Proceeds to TEST.54.A. | `LITE_LABOR`, `WIP_ORDER`, `WIP_OPERATION`, `ERP.OUT.10` | DISCUSSING |
| SUBP.54 | TEST.54.A | Backflush components exist | TEST | The system reads `WIP_COMPONENT` for all records linked to this operation. For each record, reads `PRODUCT` via `WIP_COMPONENT.ComponentID -> COMPONENT.ProductID -> PRODUCT` and checks `PRODUCT.LotTrackingCode`. If `LotTrackingCode = 0 (Bulk)`: backflush component. If no bulk components exist: TEST.54.B. If at least one bulk component exists: PROC.54.20, then TEST.54.B. | `WIP_COMPONENT`, `COMPONENT`, `PRODUCT` | DISCUSSING |
| SUBP.54 | PROC.54.20 | Calculate and send backflush Goods Issue | PROC | For each bulk component: `BackflushQty = WIP_COMPONENT.IssuedQuantity x (reported good qty + reported scrap qty) / WIP_ORDER.OrderQuantity`. The system executes `ERP.OUT.30` in asynchronous mode for each bulk component, carrying `BackflushQty` and `WIP_COMPONENT.UOMCode`. | `WIP_COMPONENT`, `WIP_ORDER`, `ERP.OUT.30` | DISCUSSING |
| SUBP.54 | TEST.54.B | Last operation in the routing | TEST | The system reads `WIP_OPERATION_SEQUENCE` for `SequenceType = "END"` on the current `OprSequenceNo`. If no record exists: SUBP.54 concludes (no Goods Receipt). If such a record exists: the system checks whether all `WIP_CONTENT` records for this operation where `WipContentStatus = 2 (Finished Goods)` and `WipContentClass = 1 (Good)` have `QuantityAllocated = 0` (component and scrap records excluded). If any `QuantityAllocated > 0`: SUBP.54 concludes (remaining lot quantity still to declare). If all `QuantityAllocated = 0`: PROC.54.30. | `WIP_OPERATION_SEQUENCE`, `WIP_CONTENT` | DISCUSSING |
| SUBP.54 | PROC.54.30 | Send Goods Receipt | PROC | The system executes `ERP.OUT.40` in asynchronous mode. `Facility = WIP_ORDER.ReleasedFacility`. `ProcessOrder = WipOrderNo`. `ProducedProduct = WIP_ORDER.ProductID`. `ProducedQuantity` = reported good quantity. `ProducedBatch` = active lot number from the POC040 header dropdown. | `WIP_ORDER`, `ERP.OUT.40` | DISCUSSING |
| SUBP.60 | TEST.60.A | Operator clocked in at Work Centre | TEST | The system reads `LABOR` for any record where `LABOR.LaborStatus = 1 (Active)` and `LABOR.WorkCenter` = current Work Centre. If no such record exists: system returns error -- `"Error! Action cannot be performed. No Operator is currently clocked in at this Work Centre. At least one Operator must be clocked in before any execution action can be performed."`. If at least one such record exists: TEST.60.B. | `LABOR` | CONFIRMED |
| SUBP.60 | TEST.60.B | Route by action type | TEST | The system reads the `Action` input parameter. If `Action = START` or `Action = RESUME`: PROC.60.10. If `Action = HOLD` or `Action = COMPLETE`: PROC.60.20. (See OP-18 -- `REPORT` action handling pending.) | (input) | DISCUSSING |
| SUBP.60 | PROC.60.10 | Create LABOR record for operation | PROC | Triggered on START and RESUME. The system creates one `LABOR` record for the current operation. `EmployeeID` = current user. `WorkCenter` = current Work Centre. `WipOrderNo` = current `WipOrderNo`. `WipOrderType` = current `WipOrderType`. `OprSequenceNo` = current `OprSequenceNo`. `Facility` = current Facility. `StartTime` = current UTC. `LaborStatus = 1 (Active)`. SUBP.60 exits with validation pass. | `LABOR` | CONFIRMED |
| SUBP.60 | PROC.60.20 | Close active LABOR record for operation | PROC | Triggered on HOLD and COMPLETE. The system reads `LABOR` for the record where `EmployeeID` = current user, `WipOrderNo` = current, `WipOrderType` = current, `OprSequenceNo` = current, `LaborStatus = 1 (Active)`. The system updates that record. `EndTime` = current UTC. `LaborStatus = 2 (Inactive)`. SUBP.60 exits with validation pass. | `LABOR` | CONFIRMED |
| SUBP.70 | TEST.70.A | Action valid | TEST | The system reads the action token passed in. Valid actions: `START`, `PAUSE`, `RESUME`, `COMPLETE`. If the action is not in the valid list: system returns error -- `"Error! Invalid operation status change action provided."`. If the action is valid: TEST.70.B. | (input) | DISCUSSING |
| SUBP.70 | TEST.70.B | Order in valid state | TEST | The system reads `WIP_ORDER.WorkOrderStatus` for the current Process Order. Valid combinations: `Action = START` requires `WorkOrderStatus = 1 (New)`. `Action = PAUSE` requires `WorkOrderStatus = 2 (Started)`. `Action = RESUME` requires `WorkOrderStatus = 2 (Started)`. `Action = COMPLETE` requires `WorkOrderStatus = 2 (Started)`. If the combination is invalid: system returns error -- `"Error! Operation cannot be started because the order is in an invalid state."`. (See OP-19 -- error message says "started" for all four actions; should reflect the action being attempted.) | `WIP_ORDER` | DISCUSSING |
| SUBP.70 | TEST.70.C | Operation in valid state | TEST | The system reads `WIP_OPERATION.OperationStatus` and `WIP_OPERATION.ProgressStatus` for the current operation. Valid combinations: `Action = START` requires `OperationStatus = 1 (New)`. `Action = PAUSE` requires `OperationStatus = 4 (Started)` and `ProgressStatus = 21 (In Progress)`. `Action = RESUME` requires `OperationStatus = 4 (Started)` and `ProgressStatus = 29 (Paused)`. `Action = COMPLETE` requires `OperationStatus = 4 (Started)` and `ProgressStatus = 21 (In Progress)`. If the combination is invalid: system returns error -- `"Error! Operation cannot be started because it is in an invalid state."`. (See OP-19 -- error message phrasing.) | `WIP_OPERATION` | DISCUSSING |
| SUBP.80 | TEST.80.A | All lots fully declared | TEST | The system reads `WIP_CONTENT` for all records linked to this operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`) where `WipContentStatus = 2 (Finished Goods)` and `WipContentClass = 1 (Good)`. The system checks `QuantityAllocated`. If any record has `QuantityAllocated > 0`: system returns error -- `"Error! Operation cannot be completed. Not all lot quantities have been declared. Report production for all remaining lots before completing."`. If all records have `QuantityAllocated = 0`: TEST.80.B. | `WIP_CONTENT` | DISCUSSING |
| SUBP.80 | TEST.80.B | All previous operations complete | TEST | The system navigates the routing chain backwards from the current operation using `WIP_OPERATION_SEQUENCE`. Starting from the current `OprSequenceNo`, the system follows PREVIOUS links (`SequenceType = "PREVIOUS"`) until reaching the first operation (`SequenceType = "FIRST"`). For each operation in the chain, the system reads `WIP_OPERATION.OperationStatus`. If any has `OperationStatus != 3 (Completed)`: system returns error -- `"Error! Operation cannot be completed. One or more upstream operations have not been completed."`. If all upstream operations have `OperationStatus = 3 (Completed)`: PROC.80.10. | `WIP_OPERATION_SEQUENCE`, `WIP_OPERATION` | DISCUSSING |
| SUBP.80 | PROC.80.10 | Update Operation to Completed | PROC | The system updates `WIP_OPERATION` for the record identified by `WipOrderNo`, `WipOrderType`, `OprSequenceNo`. `OperationStatus = 3 (Completed)`. `ActualCompletionDate` = current UTC. | `WIP_OPERATION` | DISCUSSING |
| SUBP.80 | PROC.80.20 | Close Active Operation Labor | PROC | The system closes the current active `LITE_LABOR` record for this operation (`LaborStatus = 1`). `EndTime` = current UTC. `LaborStatus = 2 (Inactive)`. `DurationInSeconds = EndTime - StartTime` in seconds. | `LITE_LABOR` | DISCUSSING |
| SUBP.80 | PROC.80.30 | Update Lot Status to Completed | PROC | The system updates `WIP_LOT_NO_STATUS` for all records at this operation (`WipOrderNo`, `WipOrderType`, `OprSequenceNo`) where `ProgressStatus != 36 (Completed)`. `ProgressStatus = 36 (Completed)`. | `WIP_LOT_NO_STATUS` | DISCUSSING |
| SUBP.80 | TEST.80.C | Last operation of the Process Order | TEST | The system reads `WIP_OPERATION` for all operations belonging to this Process Order and checks whether all records have `OperationStatus = 3 (Completed)` following the update in PROC.80.10. If any operation has `OperationStatus != 3 (Completed)`: SUBP.80 concludes. If all operations have `OperationStatus = 3 (Completed)`: PROC.80.40. (Draft says "PROC.80.40 update following PROC.80.40" -- suspected typo, see OP-20.) | `WIP_OPERATION` | DISCUSSING |
| SUBP.80 | PROC.80.40 | Update Process Order to Completed | PROC | The system updates `WIP_ORDER` for the record identified by `WipOrderNo`, `WipOrderType`. `WorkOrderStatus = 3 (Completed)`. `ActualCompletionDate` = current UTC. | `WIP_ORDER` | DISCUSSING |
| SUBP.80 | PROC.80.50 | Send Process Order Status Update | PROC | The system executes `ERP.OUT.20` in asynchronous mode. `Facility = WIP_ORDER.ReleasedFacility`. `ProcessOrder = WipOrderNo`. `Status = "COMPLETED"`. `EventTime` = current UTC. | `WIP_ORDER`, `ERP.OUT.20` | DISCUSSING |

---

## B.6 Screen Configuration

### FlexPart Configuration

| Property | Value | Status |
|----------|-------|--------|
| FlexPart Name (POC010) | Process Order Console | DISCUSSING |
| Alias (POC010) | POC010 | DISCUSSING |
| Security Roles (POC010) | `MES_Operator`, `MES_Supervisor` | DISCUSSING |
| External Parameters (POC010) | None | DISCUSSING |
| Clock-In Required (POC010) | No (clock-in is enforced inside POC040 actions when `@LaborTrackingMode = ENABLED`) | DISCUSSING |
| FlexPart Name (POC030) | [INSERT DETAIL: not specified in the draft -- see OP-21] | OPEN |
| Alias (POC030) | POC030 | DISCUSSING |
| Security Roles (POC030) | [INSERT DETAIL: assumed to be `MES_Operator`, `MES_Supervisor` -- see OP-21] | OPEN |
| External Parameters (POC030) | `WipOrderNo` (char, optional) -- Process Order number passed from SCO010 in Supervisor mode; absent in Standard mode. `WipOrderType` (char, optional) -- Process Order type passed from SCO010 in Supervisor mode; absent in Standard mode. Work Centre context passed from POC010 in Standard mode. | DISCUSSING |
| FlexPart Name (POC040) | [INSERT DETAIL: not specified in the draft -- see OP-21] | OPEN |
| Alias (POC040) | POC040 | DISCUSSING |
| Security Roles (POC040) | [INSERT DETAIL: assumed to be `MES_Operator`, `MES_Supervisor` -- see OP-21] | OPEN |
| External Parameters (POC040) | Selected operation context from POC030 | DISCUSSING |

### Tracking Type Behaviour

| Tracking Type | Behaviour on this screen | Status |
|---------------|--------------------------|--------|
| Lot-Tracked (`LotTrackingCode = 4`) -- Finished Goods | Active lot is selected via the POC040 header Batch dropdown. Report Production records are written against the active lot. | DISCUSSING |
| Lot-Tracked (`LotTrackingCode = 4`) -- Components | Tab DDS (Components) responsible for lot selection during consumption. Out of scope of this Canvas. | DISCUSSING |
| Bulk (`LotTrackingCode = 0`) -- Components | Backflush via `ERP.OUT.30` in `PROC.54.20` based on reported good and scrap quantities. | DISCUSSING |

### Status and Reason Codes

| Table.Column | Value | Applied When | Status |
|--------------|-------|--------------|--------|
| `WIP_ORDER.WorkOrderStatus` | `1 (New)` | Initial state from `ERP.IN.01`. | DISCUSSING |
| `WIP_ORDER.WorkOrderStatus` | `2 (Started)` | First operation is started (`SUBP.20 PROC.20.10`). | DISCUSSING |
| `WIP_ORDER.WorkOrderStatus` | `3 (Completed)` | All operations Completed (`SUBP.80 PROC.80.40`). | DISCUSSING |
| `WIP_ORDER.ProgressStatus` | `21 (In Progress)` | Resume Operation (`SUBP.40 PROC.40.30`) -- pending OP-14. | OPEN |
| `WIP_ORDER.ProgressStatus` | `29 (Paused)` | Pause Operation (`SUBP.30 PROC.30.30`) -- pending OP-14. Value updated from `22 (Held)` to `29 (Paused)` for consistency under OP-01 resolution. | OPEN |
| `WIP_OPERATION.OperationStatus` | `1 (New)` | Initial state from `ERP.IN.01`. | DISCUSSING |
| `WIP_OPERATION.OperationStatus` | `4 (Started)` | Start Operation (`SUBP.20 PROC.20.20`). | DISCUSSING |
| `WIP_OPERATION.OperationStatus` | `3 (Completed)` | Complete Operation (`SUBP.80 PROC.80.10`). | DISCUSSING |
| `WIP_OPERATION.ProgressStatus` | `21 (In Progress)` | Start (`PROC.20.20`), Resume (`PROC.40.10`). | DISCUSSING |
| `WIP_OPERATION.ProgressStatus` | `29 (Paused)` | Pause Operation (`PROC.30.10`). Precondition for RESUME (`TEST.40.05`, `TEST.70.C`). | CONFIRMED |
| `WIP_LOT_NO_STATUS.ProgressStatus` | `21 (In Progress)` | Start (`PROC.20.30 (a)`). | DISCUSSING |
| `WIP_LOT_NO_STATUS.ProgressStatus` | `33 (New)` | New lot or new destination operation (`PROC.53.23`, `PROC.53.30`). | DISCUSSING |
| `WIP_LOT_NO_STATUS.ProgressStatus` | `36 (Completed)` | Lot fully declared at Op N (`PROC.52.20`); Operation completed (`PROC.80.30`). | DISCUSSING |
| `LITE_LABOR.LaborStatus` | `1 (Active)` | Open interval (Start `PROC.20.21`, Resume `PROC.40.20`). | DISCUSSING |
| `LITE_LABOR.LaborStatus` | `2 (Inactive)` | Close interval (Hold `PROC.30.20`, Complete `PROC.80.20`). | DISCUSSING |
| `LABOR.LaborStatus` | `1 (Active)` | Operation-level open (`SUBP.60 PROC.60.10`). | CONFIRMED |
| `LABOR.LaborStatus` | `2 (Inactive)` | Operation-level close (`SUBP.60 PROC.60.20`). | CONFIRMED |
| `WIP_CONTENT.WipContentStatus` | `1 (Components)`, `2 (Finished Goods)` | Components vs finished goods classification used in SUBP.51, SUBP.52, SUBP.53. | DISCUSSING |
| `WIP_CONTENT.WipContentClass` | `1 (Good)`, `3 (Scrapped)` | Good lot record vs scrap lot record (`PROC.52.10`, `PROC.52.20`). | DISCUSSING |
| `REASON_CODE.ReasonType` | `13 (Scrap)` | Reason code dropdown filter on the Report Production popup. | DISCUSSING |
| `WIP_OPERATION_STEP.OperationActivityType` | `2 (General Operation)` | Setup and Running step records (`PROC.20.40`, `PROC.20.50`). | DISCUSSING |
| `WIP_OPERATION_STEP.ProgressStatus` | `21 (In Progress)`, `33 (Not Started)` | Step status during operation execution (`PROC.20.40`, `PROC.20.50`). | DISCUSSING |
| `EQUIPMENT.EquipmentType` | `2 (Machine)` | POC010 Work Centre tile filter; Machine dropdown filter on POC030 and Assign Machine popup. | DISCUSSING |
| `RESOURCE_LABOR` -- N/A | -- | Not used by this screen (operator presence handled via `LABOR`). | DISCUSSING |

### ERP Interface Trigger Points

| Interface Message | Trigger Event | Notes | Status |
|-------------------|---------------|-------|--------|
| `ERP.OUT.20` STARTED | First operation started for a Process Order | Asynchronous. Sent in `SUBP.20 PROC.20.60` when `@IsFirstOperation = YES`. | DISCUSSING |
| `ERP.OUT.10` Operation Confirmation | Each successful Report Production | Asynchronous. Always sent. `SUBP.54 PROC.54.10`. | DISCUSSING |
| `ERP.OUT.30` Goods Issue (Backflush) | Each successful Report Production where bulk components exist | Asynchronous. One message per bulk component. `SUBP.54 PROC.54.20`. | DISCUSSING |
| `ERP.OUT.40` Goods Receipt | Last operation in routing with all `QuantityAllocated = 0` for finished goods records | Asynchronous. `SUBP.54 PROC.54.30`. | DISCUSSING |
| `ERP.OUT.20` COMPLETED | All operations in the Process Order Completed | Asynchronous. Sent in `SUBP.80 PROC.80.50`. | DISCUSSING |

---

---

# STAGE C -- Data Model

> Stage B is not locked. Stage C is therefore left as empty scaffolding.
> The Open Points seeded in C.3 are issues observed in the uploaded draft DDS v0.2 by Tofifi during transcription;
> they will become input to the Stage B challenge loop.

**Stage C completion:** [ ] All tables listed. Key columns confirmed. Open Points raised for unknowns.

---

## C.1 Entity Map

| Table | Purpose | Status |
|-------|---------|--------|
| | | |

---

## C.2 Key Columns

### [TABLE NAME]

Used for: [one sentence]

| Column | Type | Description | Status |
|--------|------|-------------|--------|
| | | | |

---

## C.3 Open Points

| ID | Question | Responsible | Status |
|----|----------|-------------|---------|
| OP-01 | Pause vs Hold terminology and status code. **Resolved 2026-04-27:** `WIP_OPERATION.ProgressStatus = 29 (Paused)` consistently across the DDS. POC040 footer button = "Pause". `SUBP.30` renamed to "Pause Operation". `TEST.30.A` renamed to "Operation valid for Pause". `PROC.30.10` renamed to "Update Operation to Paused". Error messages reworded to use "paused" / "Paused". `WIP_OPERATION.ProgressStatus = 22 (Held)` is no longer used in this DDS. The parallel question on `WIP_ORDER.ProgressStatus` is split out under OP-14. | Magda / Architect | Resolved |
| OP-02 | Complete button vs Report Production trigger. **Resolved 2026-04-27 (Option A):** POC040 footer has two separate buttons. Report Production opens `POC040.01` and on confirm triggers `SUBP.50`. Complete opens its own confirmation dialog and on confirm triggers `SUBP.80`. The draft footer table line `Complete -> SUBP.50` was an error and is corrected. The Operator may Report Production any number of times during the operation, then click Complete once all lot quantities are declared. | Magda / Architect | Resolved |
| OP-03 | Report Issue button behaviour. **Resolved 2026-04-27 (Option A):** Report Issue is out of scope of this DDS. The button stays visible on the POC040 footer at all times (always enabled). Its behaviour, target sub-process, and data writes are defined in the Issue Management DDS (A.7 Ref 12 -- TBD). The POC.MAIN DDS documents the button's presence and defers its specification. Same modular pattern as the seven tab DDS documents. | Magda / Architect | Resolved |
| OP-04 | Supervisor mode entry path on POC030. **Resolved 2026-04-27 (Option A1):** POC030 opens in Supervisor mode when navigated from SCO010 (Supervisor Console, A.7 Ref 13) via the View Details button. SCO010 passes `WipOrderNo` + `WipOrderType` as external FlexPart parameters. `SUBP.05 TEST.05.05` checks both on init: if present and non-null → `@ScreenMode = SUPERVISOR`; if absent → `@ScreenMode = STANDARD`. Screen code SCO010 confirmed from the BMA Supervisor Console DDS v0.1. | Magda / Architect | Resolved |
| OP-05 | Canonical name for the WIP Batch Splitting unit characteristic. **Resolved 2026-04-27 (Interim):** `"AC_WipBatchSplittingMode"` adopted, partially following the TIMET Development Guidelines v1.0 pattern. Adopted: `AC_` prefix (Andea Characteristic) + descriptive PascalCase parameter name. Dropped: entity portion of TIMET's `AC_<Entity>_<Parameter>` template, because the characteristic attaches to both Facility and Work Centre (the TIMET worked examples are all single-attachment intrinsic-property characteristics: `AC_Equipment_Diameter`, `AC_Equipment_Length`). Cross-project check: Loparex DDS documents on AndeaIQ use a mix of plain PascalCase (`OneShaftProduct`, `PercentSiH`) and project-prefixed UPPER_SNAKE (`LP_SUBSTRATE_FAMILY`); no Andea project found uses the TIMET `AC_` pattern in actual DDS implementation. Magda will do further research and may revise. **Franek follow-ups:** (a) `Framework/skills/skill-configuration.md` example still uses `MES_WipBatchSplittingMode` -- incorrect, must be corrected; (b) `skill-configuration.md` and `skill-style.md` need to be reconciled with the TIMET pattern, and the multi-entity-attachment case needs explicit guidance. | Magda / Architect | Resolved (Interim) |
| OP-06 | Full POC040 header element specification. **Resolved 2026-04-27:** 11 elements confirmed: Process Order No, Operation No, Work Centre (label, medium translation), Machine (label, from `WIP_REQ_RESOURCE`), Product No, Product Description, UOM (all static labels from `WIP_ORDER` / `PRODUCT`), Batch (dropdown, lots at this operation with `ProgressStatus IN (21, 33)`), Quantity Allocated and Completed Quantity (labels, refresh on Batch dropdown change from `WIP_CONTENT`), Operation Status and Progress Status (labels, refresh after each footer action from `WIP_OPERATION`). Machine Status dropped -- no OEE integration in scope. | Magda / Architect | Resolved |
| OP-07 | Multi-condition TEST steps. **Resolved 2026-04-27 (Option A):** Both multi-condition TESTs split per Format B. `TEST.10` replaced by `TEST.10.A` (Work Centre selected?) and `TEST.10.B` (Work Centre exists in `WORK_CENTER` for current Facility?). `TEST.20` replaced by `TEST.20.A` (operation row selected?) and `TEST.20.B` (Machine assigned via `WIP_REQ_RESOURCE`?). Both pairs marked CONFIRMED. | Magda / Architect | Resolved |
| OP-08 | SUBP.60 vs SUBP.65 overlap. **Resolved 2026-04-27 (Option B):** Single Labor Tracking gate. `SUBP.60` is renamed "Labor Tracking Gate" and absorbs the full validate + write behaviour. `SUBP.65` removed entirely. Number gap at 65 retained per `skill-action-flow.md`. The `@LaborTrackingMode = ENABLED` check stays in the caller (SUBP.20/30/40/50/80) -- single source of truth for the gate condition. | Magda / Architect | Resolved |
| OP-09 | SUBP.70 placement in Start / Hold / Resume / Complete flows. `SUBP.70` (Validate Order Operation Status) is described as "Triggered by `SUBP.20`, `SUBP.30`, `SUBP.40`, `SUBP.50`" but the individual SUBPs do not show a call to `SUBP.70` in their step lists. Where exactly does `SUBP.70` fit? Does it replace the per-action TEST steps (`TEST.20.A`, `TEST.30.A`, `TEST.40.05`)? | Magda / Architect | Open |
| OP-10 | Handling of `SUBP.50` "Complete" vs `SUBP.80`. **Resolved 2026-04-27** -- duplicate of OP-02. POC040 footer button mapping is: Report Production -> `SUBP.50`; Complete -> `SUBP.80`. | Magda / Architect | Resolved |
| OP-11 | `PROC.20.30` reused. Two PROC steps in `SUBP.20` are numbered `PROC.20.30`: one updates `WIP_LOT_NO_STATUS` to In Progress, the other updates `WIP_ORDER.WorkOrderStatus` to Started (and duplicates `PROC.20.10`). Renumber and remove the duplicate. | Magda / Architect | Open |
| OP-12 | `PROC.20.50` "previous SequenceNo + 10" semantics. When the Setup Tab is not configured, the draft creates a single Running step with `SequenceNo = previous SequenceNo + 10`. If no prior step exists, what is the starting SequenceNo? Is it always `10` in practice? | Magda / Architect | Open |
| OP-13 | Step-routing typos in draft. `TEST.30.A` says "call PROC.40.10" (should be PROC.30.10). `TEST.40.05` says "call PROC.50.10" (should be PROC.40.10). Confirm and correct. | Magda / Architect | Open |
| OP-14 | Process Order ProgressStatus on Pause / Resume. `PROC.30.30` and `PROC.40.30` write `WIP_ORDER.ProgressStatus`. Under OP-01 resolution the values would be `29 (Paused)` / `21 (In Progress)`. Two sub-questions: (a) Should `WIP_ORDER.ProgressStatus` follow an individual operation's Pause / Resume at all, given that a Process Order may have several operations in different states? (b) If yes, what is the order-level ProgressStatus when only one of N operations is paused? Probable answer: the Process Order ProgressStatus is independent of single-operation Pause / Resume, and `PROC.30.30` and `PROC.40.30` should be removed. | Magda / Architect | Open |
| OP-15 | `SUBP.10 PROC.10` numbering convention. `SUBP.10` Assign Machine has a single PROC step labelled `PROC.10` (without sub-numbering). Per `skill-action-flow.md` the convention is `PROC.10.10`. Renumber. | Magda / Architect | Open |
| OP-16 | Hold stops at `PROC.30.30` -- no `TEST.30.A -> PROC.30.10` numbering visible for chaining. Confirm `PROC.30.10 -> PROC.30.20 -> PROC.30.30` is the intended sequence with no further TESTs. | Magda / Architect | Open |
| OP-17 | `SUBP.51` numbering gap (TEST.51.A, TEST.51.B missing). Draft jumps directly to `TEST.51.C`. Were earlier TESTs removed, or is the Setup-completion check intentionally omitted? | Magda / Architect | Open |
| OP-18 | `SUBP.60 TEST.60.B` does not handle `Action = REPORT`. The original draft description listed action types as START, HOLD, RESUME, REPORT, COMPLETE, but the routing logic covers only START / RESUME / HOLD / COMPLETE. What happens on REPORT? Likely answer: REPORT does not pass through the Labor Tracking gate at all (Report Production does not start or end an operation-level interval), and `SUBP.50` should not call `SUBP.60`. Confirm or define explicit REPORT-specific handling. | Magda / Architect | Open |
| OP-19 | Error message phrasing in `SUBP.70`. `TEST.70.B` and `TEST.70.C` use `"Error! Operation cannot be started ..."` regardless of whether the action is START, PAUSE, RESUME, or COMPLETE. Tailor the message per action. | Magda / Architect | Open |
| OP-20 | `SUBP.80 TEST.80.C` references "PROC.80.40" before its own row but the chain is `PROC.80.10 / .20 / .30 -> TEST.80.C -> PROC.80.40 / .50`. Confirm the chain and remove the forward reference in `TEST.80.C` text. | Magda / Architect | Open |
| OP-21 | Missing FlexPart names and roles for POC030 and POC040. Draft only specifies POC010 FlexPart Configuration. POC030 and POC040 FlexPart Name and Security Roles are unspecified. | Magda / Architect | Open |
| OP-22 | Machine assignment on operation explosion. The draft assumes Process Orders may arrive with no Machine assigned in multi-Machine Work Centres, requiring Supervisor action. Is that confirmed against the `ERP.IN.01` design (DDS v3.1)? Specifically, does explosion ever assign a default Machine? | Magda / Architect | Open |
| OP-23 | `LABOR` vs `LITE_LABOR` separation of concerns. SUBP.20 / .30 / .40 / .80 write `LITE_LABOR` (machine intervals) regardless of mode. `SUBP.65` writes `LABOR` (operator presence) only when `@LaborTrackingMode = ENABLED`. Confirm this split is correct and matches the BMA Conceptual Design. | Magda / Architect | Open |
| OP-24 | `POC040.01` Report Production popup duplicated in draft. The popup section appears twice (once under SUBP.50, once under SUBP.54). Single canonical placement to be confirmed. | Magda / Architect | Open |
| OP-25 | Conceptual Design v1.1 cross-validation pending. AndeaIQ drill-down queries timed out during transcription. Once AndeaIQ is stable, every Stage A and Stage B item must be cross-checked against the Conceptual Design (Sections: Solution Overview, Core Functionalities, Workflow). Discrepancies become individual Open Points. | Tofifi / Magda | Open |

---

---

# GLOSSARY

| Term | Definition |
|------|------------|
| | |
