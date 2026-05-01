# Andea Solutions -- DDS Canvas | Screen / Tab
_Canvas for Screen and Tab DDS | Two-sided: fill Stage A yourself, complete Stage B and C with Tofifi_

> **How to use this Canvas:**
> Work through the three stages in order. Each stage has a completion checkbox.
> Do not start Stage B until Stage A is marked complete.
> Do not start Stage C until Stage B is marked complete.
>
> **Stage A** -- fill yourself before any session with Tofifi. Plain language only.
> No Apriso logic, no table names, no procedure IDs.
>
> **Stage B** -- filled during the design session with Tofifi.
> Tofifi reads Stage A first, then drives Stage B through the challenge loop.
>
> **Stage C** -- filled at the end of the session, once Stage B is locked.
> Only then is it known which tables are touched and which columns matter.

> **Solution isolation note (Franek, 2026-04-26):**
> The Stage A content below was sourced from a paste that originally referenced
> Batch Manufacturing Accelerator (BMA) documents. Per Solution isolation rule
> (`Framework/skills/skill-canvas.md`), the following cross-Solution references
> were stripped or generalised:
>
> - "Batch Manufacturing Accelerator -- DDS -- INT -- Process Order Download (ERP.IN.01)" -- removed from the Related DDS documents block (entire block dropped).
> - "Batch Manufacturing Accelerator -- DDS -- PRD -- Process Order Console -- Main" -- removed from the Related DDS documents block.
> - "Batch Manufacturing Accelerator -- DDS -- PRD -- Dispatching Board" -- removed from the Related DDS documents block.
> - "Batch Manufacturing Accelerator -- DDS -- PRD -- Genealogy" -- removed from the Related DDS documents block.
> - "Batch Manufacturing Accelerator -- DDS -- INT -- Master Data and Configurations" -- removed from A.7 References (was reference #3).
> - "Andea -- Conceptual Design -- Batch Manufacturing v1.1" -- replaced in A.7 References with "Andea -- Conceptual Design -- [XYZ — name TBD]".
> - One Overview sentence "...screen in the Batch Manufacturing Accelerator" -- generalised by dropping the Solution name.
>
> Function codes (SCO010, POC010, POC030, POC040, ERP.IN.01) are NOT Solution-specific
> and have been retained. If XYZ has its own equivalents of the BMA documents removed
> above, list them in A.7 References as XYZ documents. If XYZ does not yet have those
> equivalents, the dependencies remain implicit and Tofifi will surface them as Open
> Points during the Stage B challenge loop.

---

## Metadata

| Field | Value |
|-------|-------|
| Project Name | XYZ -- [Full Solution Name TBD] |
| DDS Title | Supervisor Console |
| DDS Type | Screen |
| Screen ID | SCO010 |
| Canvas Version | 0.1 |
| DDS Target Version | 1.0 |
| Author | Andea Solutions |
| Date | 2026-04-26 |

---

---

# STAGE A -- Requirements

> Source of truth: XYZ Conceptual Design [name and version TBD] only.
> Do not use existing DDS documents from other Solutions as design input.

**Stage A completion:** [ ] All sections below are filled. Ready to start design session with Tofifi.

---

## A.1 Scope

| Screen ID | Name | Entry Point |
|-----------|------|-------------|
| SCO010 | Supervisor Console | Supervisor opens the Supervisor Console from the menu. Visible only to users with the Supervisor role. |
| SCO010.10 | Hold Process Order (popup) | Supervisor selects a Process Order on SCO010 and clicks the Hold button in the action footer. |
| SCO010.20 | Release Process Order (popup) | Supervisor selects a Process Order on SCO010 and clicks the Release button in the action footer. |
| SCO010.30 | Cancel Process Order (popup) | Supervisor selects a Process Order on SCO010 and clicks the Cancel button in the action footer. |

---

## A.2 Business Requirements

### Overview

The Supervisor Console is the primary supervisor-facing administrative screen. It provides the Supervisor with full visibility of Process Orders across their assigned Facility and allows them to perform administrative actions that are not available to the Operator on the Process Order Console.

The Supervisor Console is focused exclusively on Process Order administration. Supervisor functions that involve scheduling visualisation (Gantt / Dispatching Board) or read-only drill-down into operations, WIP Batches, and genealogy are delivered through separate dedicated screens, each accessed from the Supervisor's menu and described in its own DDS document within this Solution.

The console is built as a FlexPart screen and operates within the Supervisor's assigned Facility. Data visibility is restricted to Process Orders belonging to that Facility.

### In scope and out of scope

This DDS covers:
- The SCO010 main screen: Process Order grid, filtering, and action launcher footer.
- The three confirmation popups SCO010.10 (Hold), SCO010.20 (Release), and SCO010.30 (Cancel), each with reason code capture.
- The validation logic for each action: which Process Order statuses allow which action, and the status transitions that result.

This DDS does not cover:
- Process Order and Operation prioritisation (re-scheduling). Delivered through the dedicated Dispatching Board DDS within this Solution.
- Read-only drill-down into operations, WIP Batches, or genealogy. Delivered through the dedicated Genealogy DDS within this Solution.
- The Operator-level Hold / Resume actions performed from POC040. Described in the Process Order Console -- Main DDS within this Solution.
- The Supervisor role definition itself. The role and its screen assignment are part of the Master Data and Configurations DDS within this Solution.

### SCO010 -- What the Supervisor sees on arrival

When the Supervisor opens the Supervisor Console, the screen displays a list of Process Orders belonging to their assigned Facility. Unlike the Operator view, this list is not filtered by Work Centre or Machine -- the Supervisor has full visibility across the Facility.

Each row in the grid shows: Process Order number, Product, Ordered Quantity, Unit of Measure, Scheduled Start Date, Scheduled Completion Date, current Process Order Status, and the count of operations by status (e.g. 2 of 5 operations completed).

The grid shows Process Orders in all statuses by default: New, Started, Held, Completed, and Cancelled. The Supervisor can filter the grid by status, by date range, by Product, and by Process Order number.

A footer action bar displays three action buttons: **Hold**, **Release**, and **Cancel**. Each button is enabled only when exactly one Process Order is selected in the grid and when the selected Process Order is in a status that permits the action.

### SCO010 -- Action button availability

| Button | Enabled when a Process Order is selected in status... |
|--------|-------------------------------------------------------|
| Hold | New, Started |
| Release | Held |
| Cancel | New |

If no row is selected, all three buttons are disabled. If multiple rows are selected, all three buttons are disabled. Bulk actions are out of scope.

### SCO010.10 -- Hold Process Order

The Supervisor selects a Process Order in New or Started status and clicks **Hold**. The SCO010.10 popup opens.

**The popup displays:**
- Process Order number (read-only, carried over from the grid selection)
- Warning message: *"Are you sure you would like to hold Process Order [number]?"*
- **Reason Code dropdown** (required) -- pre-populated with the configured Hold reason codes
- **Comment** free-text field (optional, multi-line)
- Two buttons: **Confirm** (primary) and **Cancel** (tertiary)

On Confirm, the system re-checks the Process Order status (it may have been changed by another user since the grid was loaded):
- If the Process Order is already Held, Completed, or Cancelled, the system shows an error and does not proceed. The Supervisor can only close the popup.
- If the Process Order is in New or Started status, the system places the Process Order in Held status and records the reason code, the comment, the acting Supervisor, and the timestamp.

The popup closes and the Supervisor Console grid refreshes to reflect the new status.

On Cancel, the popup closes without any change.

**Error cases:**
- *"Process Order is already in hold status."* -- displayed if the Process Order is already Held at the point of confirmation.
- *"Process Order was already completed."* -- displayed if the Process Order is Completed.
- *"Process Order was already cancelled."* -- displayed if the Process Order is Cancelled.
- *"A reason code is required to place the Process Order on hold."* -- displayed if the Supervisor clicks Confirm without selecting a reason code.

### SCO010.20 -- Release Process Order

The Supervisor selects a Process Order in Held status and clicks **Release**. The SCO010.20 popup opens.

**The popup displays:**
- Process Order number (read-only, carried over from the grid selection)
- Warning message: *"Are you sure you would like to release Process Order [number]?"*
- **Reason Code dropdown** (required) -- pre-populated with the configured Release reason codes
- **Comment** free-text field (optional, multi-line)
- Two buttons: **Confirm** (primary) and **Cancel** (tertiary)

On Confirm, the system re-checks the Process Order status:
- If the Process Order is no longer Held, the system shows an error and does not proceed.
- If the Process Order is Held, the system releases it. The target status depends on the progress of the underlying operations:
  - If all operations are still in New status, the Process Order returns to **New** status.
  - If any operation has been Started or Completed, the Process Order returns to **Started** status.

The system records the reason code, the comment, the acting Supervisor, and the timestamp. The popup closes and the grid refreshes.

On Cancel, the popup closes without any change.

**Error cases:**
- *"Only Process Orders on hold can be released."* -- displayed if the Process Order is no longer in Held status at the point of confirmation.
- *"A reason code is required to release the Process Order."* -- displayed if the Supervisor clicks Confirm without selecting a reason code.

### SCO010.30 -- Cancel Process Order

The Supervisor selects a Process Order in New status and clicks **Cancel**. The SCO010.30 popup opens.

**The popup displays:**
- Process Order number (read-only, carried over from the grid selection)
- Warning message: *"Are you sure you would like to cancel Process Order [number]? This action cannot be undone."*
- **Reason Code dropdown** (required) -- pre-populated with the configured Cancel reason codes
- **Comment** free-text field (optional, multi-line)
- Two buttons: **Confirm** (primary) and **Cancel** (tertiary, labelled "Go Back" to avoid confusion with the destructive action)

On Confirm, the system re-checks the Process Order status:
- If the Process Order has progressed beyond New (i.e. Started, Held, Completed, or already Cancelled), the system shows an error and does not proceed.
- If the Process Order is still New, the system cancels the Process Order. All operations belonging to the Process Order are also cancelled.

The system records the reason code, the comment, the acting Supervisor, and the timestamp. The popup closes and the grid refreshes.

On Go Back, the popup closes without any change.

**Error cases:**
- *"Only Process Orders not yet started can be cancelled."* -- displayed if the Process Order has progressed beyond New status.
- *"Process Order was already cancelled."* -- displayed if the Process Order is already in Cancelled status.
- *"A reason code is required to cancel the Process Order."* -- displayed if the Supervisor clicks Confirm without selecting a reason code.

### Conditions and rules

- The Supervisor Console is only available to users with the Supervisor role.
- The grid displays only Process Orders belonging to the Supervisor's Default Facility.
- Hold, Release, and Cancel are exclusively Process-Order-level actions. Operation-level Hold / Resume (from POC040) remains the Operator's responsibility and is out of scope.
- Hold is permitted from New or Started status only.
- Release is permitted from Held status only.
- Cancel is permitted from New status only (not-yet-started rule, consistent with the inbound Process Order interface cancellation constraint within this Solution).
- A reason code is mandatory for Hold, Release, and Cancel. The list of valid reason codes is different for each action and is maintained as configuration.
- A free-text comment is optional for all three actions.
- All three actions record who performed the action and when, for audit purposes.
- Status change actions are atomic: either the full status transition (including operations, in the case of Cancel) succeeds, or the Process Order is left unchanged.

---

## A.3 Assumptions

- The Supervisor role is defined in the system and is assigned to users via the Role M&M screen, as described in the Master Data and Configurations DDS within this Solution.
- Every user has a Default Facility assigned to their Employee account. The Supervisor Console restricts visibility to that Facility.
- Process Orders reach the system through the Process Order Download interface (ERP.IN.01) and are stored in Apriso with the statuses defined by that DDS within this Solution.
- The Process Order status model used by this screen is: New (1), Started (2), Completed (3), Held (4), Cancelled (5) -- matching the values used across the Solution.
- The "not yet started" rule for Cancel matches the constraint defined in the Process Order Download interface for inbound cancellation. A Process Order that has progressed beyond New cannot be cancelled from this screen.
- When a Process Order is cancelled, its operations are also cancelled. This is consistent with the Process Order Download cancellation behaviour. It is assumed that no WIP Batch quantity has been consumed or produced at any operation, because the Process Order is still in New status.
- No outbound ERP message is sent when the Supervisor performs Hold, Release, or Cancel. The Conceptual Design does not list a dedicated outbound interface for these events. [TO CONFIRM during Stage B -- this is a significant business-process assumption and may need to be challenged.]
- Reason codes for Hold, Release, and Cancel are maintained as three independent lookup lists, so that each action can have its own context-appropriate reasons.
- Bulk actions (selecting multiple Process Orders and applying Hold/Release/Cancel to all of them at once) are not in scope for v1.0. Each action operates on exactly one selected Process Order.
- The Supervisor Console does not provide scheduling, prioritisation, or read-only drill-down into operations, WIP Batches, or genealogy. Those capabilities are delivered through separate dedicated screens (Dispatching Board and Genealogy), each accessed from the Supervisor's menu as independent FlexParts within this Solution.

---

## A.4 Prerequisites

- Supervisor role is configured in the Role M&M screen and assigned to at least one user.
- The user has a Default Facility assigned to their Employee account.
- At least one Process Order exists in the Facility. Process Orders are loaded via the Process Order Download interface (ERP.IN.01).
- The Supervisor Console FlexPart is deployed and assigned to the Supervisor role via the menu configuration.
- Reason code lookup values for Hold, Release, and Cancel are populated in the system.

---

## A.5 Configuration

### System Parameters

| Parameter | Scope | Purpose |
|-----------|-------|---------|
| Default Process Order status filter | Global | Defines which statuses are pre-selected in the grid filter when the Supervisor first opens the screen. Candidate default: New, Started, Held. [TO CONFIRM in Stage B.] |
| Grid page size | Global | Number of Process Orders shown per page before the Supervisor must page. Candidate default: 50. [TO CONFIRM in Stage B.] |

### Lookup Value Setup

> Manual data entries that must exist before go-live. One row per item.

| What | Where to configure | Why needed |
|------|-------------------|------------|
| Hold Reason Codes | Lookup list maintenance | Populates the Reason Code dropdown on SCO010.10. Required for every Hold action. |
| Release Reason Codes | Lookup list maintenance | Populates the Reason Code dropdown on SCO010.20. Required for every Release action. |
| Cancel Reason Codes | Lookup list maintenance | Populates the Reason Code dropdown on SCO010.30. Required for every Cancel action. |

### Desktop Client Configuration

> One-time configuration performed in the Apriso Desktop client before go-live.

| What | Screen / Location | Purpose |
|------|------------------|---------|
| Supervisor Console FlexPart | Flex Part Maintenance | Registers the SCO010 screen and its popups as a FlexPart and assigns them a screen name. |
| Menu entry for Supervisor Console | Menu Maintenance | Adds the Supervisor Console entry to the Supervisor role menu. |
| Security / role assignment | Security Roles Maintenance | Restricts access to the Supervisor Console to users with the Supervisor role. |

---

## A.6 Screen Layout and Panels

### Mockup

[INSERT MOCKUP IMAGE -- paste or drag-and-drop here]

### SCO010 layout

The screen has a single main panel with three horizontal regions stacked vertically:

- **Header filter bar (top):** filter controls for status (multi-select), date range (scheduled start / completion), Product (type-ahead), and Process Order number (free-text search). A Refresh button re-runs the query.
- **Process Order grid (centre, scrollable):** one row per Process Order. Single-row selection. Columns listed below.
- **Action footer (bottom):** three buttons -- Hold, Release, Cancel -- each enabled according to the selection and the status rules defined in A.2.

### SCO010 grid columns

| Column | Description |
|--------|-------------|
| Process Order | Process Order number (primary identifier in the row) |
| Product | Finished Product code / name |
| Ordered Qty | Ordered quantity from the Process Order |
| UoM | Unit of Measure |
| Scheduled Start | Scheduled start date of the Process Order |
| Scheduled End | Scheduled completion date of the Process Order |
| Status | Current Process Order status: New, Started, Held, Completed, Cancelled |
| Operations Progress | Summary of operations by status (e.g. "3 / 8 complete") |

### SCO010.10, SCO010.20, SCO010.30 layout (all three popups)

Each popup is a modal dialog centred on top of SCO010, with the grid greyed out behind it. The popup has:

- **Header:** Action name (Hold / Release / Cancel) and the Process Order number.
- **Warning message area:** translatable confirmation text.
- **Reason Code dropdown:** required, populated from the corresponding reason code lookup list.
- **Comment field:** optional, multi-line free text.
- **Button row at bottom:** Confirm (primary) and Cancel (tertiary) -- except on SCO010.30 where the tertiary button is labelled "Go Back".

### Panel descriptions

| Panel name | What the Supervisor sees | What the Supervisor can do |
|------------|--------------------------|---------------------------|
| Header filter bar | Status filter, date range, product search, PO number search, Refresh button | Filter the grid down to the Process Orders of interest |
| Process Order grid | List of Process Orders in the Facility with key attributes and status | Select a single Process Order to act on |
| Action footer | Three action buttons, enabled per status rules | Click Hold, Release, or Cancel to open the corresponding popup |
| SCO010.10 / .20 / .30 popup | Confirmation text, reason code dropdown, comment field, Confirm / Cancel buttons | Select a reason code, optionally add a comment, confirm or cancel the action |

---

## A.7 References

| Ref | Document | Version |
|-----|----------|---------|
| 1 | Andea -- Conceptual Design -- [XYZ -- name TBD] | [TBD] |
| 2 | XYZ -- DDS -- INT -- Process Order Download (ERP.IN.01) | [TBD if exists in XYZ] |
| 3 | XYZ -- DDS -- PRD -- Process Order Console -- Main (POC010 / POC030 / POC040) | [TBD if exists in XYZ] |

---

---

# STAGE B -- Design

> Filled during the design session with Tofifi.
> Tofifi reads Stage A in full before starting this stage.
> Do not fill Stage B yourself -- it is produced through the challenge loop with Tofifi.

**Stage B completion:** [ ] Action flow locked. Sub-processes defined and stepped. Ready for Stage C.

---

## B.1 Workflow Description

> 1-3 sentences describing the overall trigger and navigation flow.
> Written by Tofifi and confirmed by the user.

---

## B.2 Configuration

> Parameters and setup items required before the screen can work.

| Parameter / Config Item | Scope | Valid Values | Purpose | Status |
|-------------------------|-------|--------------|---------|--------|
| | | | | |

---

## B.3 Action Flow

> Decision points only. TEST.xx rows only.
> Each TEST evaluates one condition and names the outcome routes (Yes/No or domain labels).
> No PROC.xx or SUBP.xx rows here.

| Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|-----------|-----------|-------------|---------------|--------|
| | | TEST | | | |

---

## B.4 Sub-Process Definitions

> One row per sub-process. Every SUBP referenced in B.3 must have a row here.

| SUBP ID | Name | Description | Triggers | Inputs | Outputs | Status |
|---------|------|-------------|----------|--------|---------|--------|
| | | | | | | |

---

## B.5 Sub-Process Steps

> One row per internal TEST or PROC step.
> SUBP ID must match B.4 exactly. Step IDs: PROC.20.A, TEST.20.B etc.

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| | | | | | | |

---

## B.6 Screen Configuration

### FlexPart Configuration

| Property | Value |
|----------|-------|
| FlexPart Name | |
| Alias | |
| Security Roles | |
| External Parameters | |
| Clock-In Required | |

### Tracking Type Behaviour

| Tracking Type | Behaviour on this screen | Status |
|---------------|--------------------------|--------|
| Lot-Tracked (LotTrackingCode = 4) | | |
| Bulk (LotTrackingCode = 0) | | |

### Status and Reason Codes

| Table.Column | Value | Applied When | Status |
|--------------|-------|--------------|--------|
| | | | |

### ERP Interface Trigger Points

| Interface Message | Trigger Event | Notes | Status |
|-------------------|---------------|-------|--------|
| | | | |

---

---

# STAGE C -- Data Model

> Filled at the end of the design session, once Stage B is fully locked.
> The Entity Map is built by reviewing every DM Reference in B.3 and B.5.
> Only columns actually used in the logic are listed here.

**Stage C completion:** [ ] All tables listed. Key columns confirmed. Open Points raised for unknowns.

---

## C.1 Entity Map

> One row per Apriso table used in this DDS.
> Purpose = one sentence: why does this DDS touch this table?

| Table | Purpose | Status |
|-------|---------|--------|
| | | |

---

## C.2 Key Columns

> One section per table. List only columns referenced in the action flow or sub-process steps.
> Format: `ColumnName (type) -- description`, comma-separated.
> Write [TO CONFIRM] for any value not yet known -- it becomes an Open Point.

### [TABLE NAME]

Used for: [one sentence]

| Column | Type | Description | Status |
|--------|------|-------------|--------|
| | | | |

---

## C.3 Open Points

> Unresolved items from any stage.
> Any [TO CONFIRM] from C.2 becomes an Open Point here.

| ID | Question | Responsible | Status |
|----|----------|-------------|---------|
| OP-01 | | | Open |

---

---

# GLOSSARY

> Add any term that needs a plain-language definition for a first-time reader of this DDS.
> Terms may be added at any stage (A, B, or C) as they emerge.
> This section feeds directly into DDS Section 9 Glossary during generation.

| Term | Definition |
|------|------------|
| | |
