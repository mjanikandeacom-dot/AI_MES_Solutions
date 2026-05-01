# Andea Solutions -- DDS Canvas | Interface / Integration
_Canvas v0.10 | BMA -- Batch Manufacturing Accelerator | ERP.IN.01 -- Process Order Download and Explosion_

---

## Metadata

| Field | Value |
|-------|-------|
| Project Name | BMA -- Batch Manufacturing Accelerator |
| DDS Title | Process Order Download and Explosion |
| DDS Type | Interface |
| Function ID | ERP.IN.01 |
| Canvas Version | 0.10 |
| DDS Target Version | 1.0 |
| Author | Andea Solutions |
| Date | 2026-04-06 |

---

---

# STAGE A -- Requirements

**Stage A completion:** [x] All sections below are filled. Ready to start design session with Tofifi.

---

## A.1 Scope

| Function ID | Name | Type | Entry Point |
|-------------|------|------|-------------|
| ERP.IN.01 | Process Order Download and Explosion | Interface | HTTP POST message from ERP (e.g. SAP) to MES REST endpoint, triggered when a Process Order is released or updated in ERP |

---

## A.2 Business Requirements

### Main flow

When a Process Order is released in ERP, ERP sends a message to MES containing the Process Order header data. MES receives the message and validates the mandatory fields. If validation passes, MES checks whether the Process Order already exists.

If the Process Order does not yet exist in MES, MES creates it. If it already exists and has not been started, MES deletes it and re-creates it from scratch using the data in the current message. If it already exists and has been started, MES rejects the message and returns an error to ERP.

After creating the Process Order, MES explodes it to produce the full production structure. The explosion creates: operations and their routing sequence against the Process Order; Work Centre assignments for each operation; scheduled start and end times per operation (taken directly from the message or calculated from operation durations and the order-level scheduled dates); components to be consumed per operation (product/revision, required quantity, consumption type -- actual or backflush); WIP content allocation records per operation; Work Instructions attached to operations (optional, only when defined); Process Parameters attached to operations (optional, only when defined).

The explosion data comes from the Process Plan already defined in MES for the product and revision being manufactured. This is referred to as Process Plan explosion mode. The mapping between product, revision, and facility to the applicable Process Plan is resolved through the ADET_ProductProcessPlan Advanced Determination.

Once the Process Order and its full production structure are created, MES returns a success acknowledgement to ERP.

### Alternative paths

**Decoupled explosion mode:** For projects where ERP sends the operation routing and component data directly in the message (rather than deriving it from a Process Plan in MES), MES maps the received operation and component data to the standard operation structure and stores it against the Process Order. Components are always specified per operation in the message -- no order-level component assignment. Work Instructions are sourced from MES using the Work Instruction Usage Contexts configuration (three-pass UNIT_USAGE lookup by Work Centre, by Product, and by Work Centre and Product combined -- all additive). Process Parameters are sourced from MES Inspection Plans in the same way as Process Plan mode. This mode is optional and is configured per project. Every Work Centre referenced in the Operations array must exist in MES -- if any Work Centre is not found, the entire Process Order is rejected. Decoupled mode routing supports sequential and parallel flows only.

**Order update (not yet started):** If ERP sends a changed Process Order (e.g. revised quantity, revised dates) and the order has not been started in MES, MES deletes the existing order and re-creates it using the updated message data. The explosion runs again from scratch.

**Cancellation:** If ERP sends a cancellation message, MES marks the Process Order as cancelled and does not execute it. Cancellation is only blocked when at least one operation is in Started status. Operations that are already Completed do not block cancellation. If the order does not exist in MES, MES returns an error. If the order is already Cancelled in MES, MES also returns an error. On successful cancellation, MES cancels all process parameter records and returns a success acknowledgement to ERP in the synchronous JSON response.

**Re-send after cancellation:** A Cancelled Process Order is terminal in MES. If ERP re-sends the same order number with status "New" after it has been cancelled, MES rejects it with an error.

### Error cases

- **Missing mandatory field:** MES rejects the order and returns error: "Required field {FieldName} is missing in the Process Order message."
- **Unknown product:** MES rejects the order and returns error: "Product {Product} was not found in MES. Process order {OrderNo} was not processed."
- **Unknown facility:** MES rejects the order and returns error: "Facility {Facility} was not found in MES. Process order {OrderNo} was not processed."
- **Unknown Unit of Measure:** MES rejects the order and returns error: "Unit of measure {UomCode} was not found in MES. Process order {OrderNo} was not processed."
- **Process Order already started -- update rejected:** MES rejects the order and returns error: "Process order {OrderNo} is currently in Started status in MES. Update was not processed."
- **Invalid Status value:** MES rejects the order and returns error: "Status value {Status} is not recognised by MES. Valid values are: New, Cancelled. Process order {OrderNo} was not processed."
- **No active Process Plan found (Process Plan mode):** MES rejects the order and returns error: "No active Process Plan was found for product {Product} at facility {Facility}. Process order {OrderNo} was not processed."
- **Cancellation -- order not found in MES:** MES rejects and returns error: "Process order {OrderNo} was not found in MES. Cancellation was not processed."
- **Cancellation -- order already cancelled:** MES rejects and returns error: "Process order {OrderNo} is already in Cancelled status in MES. Cancellation was not processed."
- **Cancellation -- running operations:** MES rejects and returns error: "Process order {OrderNo} has one or more operations in Started status in MES. Complete or put on hold all running operations before cancellation can be processed."
- **Unknown Work Centre (Decoupled mode):** MES rejects the entire order and returns error: "Work centre {WorkCenter} was not found in MES. Process order {OrderNo} was not processed."
- **Re-send of a Cancelled order as New:** MES rejects. A cancelled order number cannot be re-used.

### Business rules

- An order that has been started in MES cannot be replaced or cancelled through this interface.
- MES is not the master system for Process Order creation; ERP is. MES creates the order only upon receiving a valid released message from ERP.
- A single interface message may contain one or more Process Orders. Each Process Order in the message is processed independently.
- The explosion data (operations, components, work instructions, process parameters) must come from an active Process Plan in MES (Process Plan mode) or from the inbound message itself (Decoupled mode). Mixing sources within a single order is not supported by the Accelerator.
- In Process Plan mode, the applicable Process Plan is resolved by evaluating ADET_ProductProcessPlan with the ordered product, revision, and facility. If no Process Plan is returned, the order is rejected.
- Component quantities in the Process Plan are expressed relative to the plan's base quantity. At explosion time MES scales each component: Required Quantity = (Process Order Quantity / Base Plan Quantity) x Component Quantity. A special constant component type exists where the quantity is fixed regardless of order quantity.
- In Process Plan mode, every component in the BOM must be assigned to a specific operation. Components defined at order level (not tied to any operation) are not a valid BMA configuration and will be silently ignored during explosion.
- Scheduled start and end times per operation may be provided directly in the message (Decoupled mode) or calculated by cascading from the order-level dates and operation durations. In Process Plan mode, dates are always calculated (the Operations section is absent from the message). In Decoupled mode, absent operation dates are calculated by cascading from the previous operation's completion date and the ScheduledDurationSeconds field.
- Work Instructions in Process Plan mode are sourced from the Process Plan definition. In Decoupled mode, Work Instructions are determined by a three-pass UNIT_USAGE lookup: first by Work Centre, then by Product, then by Work Centre and Product combined. All matching Work Instructions from all three passes are linked additively.
- Work Instructions and Process Parameters are optional in the explosion. If no Work Instructions or Process Parameters are defined for an operation, MES creates the operation without them.
- A Cancelled Process Order is terminal. The same order number cannot be re-downloaded as New after cancellation.
- Cancellation is blocked only when at least one operation is in Started status. Operations in Completed status do not block cancellation.
- When a Process Order is successfully cancelled, MES returns a success acknowledgement to ERP in the synchronous JSON response. No separate outbound ERP.OUT notification is sent.
- When a Process Order is cancelled, all associated process parameter records (DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST) created at download time are also set to Cancelled status.
- The routing sequence of operations is stored in WIP_OPERATION_SEQUENCE at download time. Each row carries a SequenceType (FIRST, NEXT, PREVIOUS, or END) indicating its role in the routing graph. WipContentClass on routing sequence rows reflects the content flow type: NULL for FIRST and END entry/exit records; 1 (Good) for standard production path NEXT and PREVIOUS links. In Process Plan mode this is derived from PROCESS_SEQUENCE; in Decoupled mode it is derived from the PreviousOperationSequenceNo values in the Operations array.
- WIP_OPERATION.PreviousSequenceNo is set to "FIRST" for the first operation in the routing and to NULL for all other operations. It does not store the actual predecessor's SequenceNo.
- MES generates a WIP Batch lot number at the time of Process Order download using a configurable numbering rule (system parameter ASP_BMA_LOT_NUMBER_RULE).
- One WIP_CONTENT record and one WIP_CONTENT_DETAIL record are created per operation at download time to allocate the order quantity to the routing. The first operation receives the full order quantity as QuantityAllocated; all subsequent operations receive NULL. WIP_CONTENT_DETAIL.WipContentClass = 1 (Good) for all records created at download time.
- Process Parameters are created by looking up active, released Inspection Plans configured for the product and facility. One DISPOSITION record is created per matching Inspection Plan. One DISPOSITION_LINE record is created per operation per matching INSPECTION_LINE (matched by Work Centre). One DISPOSITION_TEST record is created per INSPECTION_CHARACTERISTIC under each DISPOSITION_LINE.
- If a Work Centre linked to a Process Order operation has exactly one Machine (Equipment), MES automatically creates a WIP_REQ_RESOURCE record dispatching the operation to that machine at download time. If more than one machine is linked, or if no machine is linked, WIP_REQ_RESOURCE is not created at download time -- the Supervisor assigns the machine manually on the Dispatching Board screen, which creates the WIP_REQ_RESOURCE record at that point.
- Process Orders are tracked to Operation level only. Step-level tracking is not used.

---

## A.3 Assumptions

- ERP is the master system for Process Order creation, change, and cancellation. MES does not create or cancel Process Orders independently.
- All products and product revisions referenced in the message already exist and are active in the MES product catalogue before the message arrives.
- The facility code in the message always corresponds to a known and active facility in MES.
- Work Centres referenced in the Process Plan or in the inbound message (Decoupled mode) already exist in MES. In Decoupled mode, a missing Work Centre causes the entire Process Order to be rejected.
- ADET_ProductProcessPlan is configured in MES for every product/revision/facility combination that will be received in Process Plan mode. If the determination does not return a ProcessID, the order is rejected.
- In Process Plan mode, every BOM component in the Process Plan is assigned to a specific operation (ProcessOperationID IS NOT NULL). Order-level BOM components (ProcessOperationID IS NULL) are not a valid BMA configuration.
- The interface is real-time (near real-time): ERP sends the message at the point of order release or change; MES processes it immediately.
- ERP may send one or more Process Orders in a single message, wrapped in a ProcessOrders array. Each order is processed independently regardless of how many are in the message.
- The explosion mode (Process Plan vs Decoupled) is a project-level configuration decision, set once at implementation. It does not vary per order or per product within a single project deployment.
- If one or more Process Orders in a multi-order message fail validation or processing, MES must not fail the entire message. Each order is processed independently. For each order that fails, MES records the failure and returns the relevant error detail in the response. Orders that pass are created or updated normally.
- The solution is configured for centralised architecture -- users see data for their default Facility only.
- Process Orders are tracked to Operation level only. No Step-level tracking is used.
- Work Centres used in production may have zero, one, or multiple Machines (Equipment) linked to them. Only Work Centres with exactly one Machine trigger auto-dispatch at download time.
- Finished Goods products are always Lot-Tracked. Component products may be either Lot-Tracked or Bulk-Tracked.
- A Cancelled Process Order is terminal in MES. If ERP re-sends the same order number with status "New", MES rejects it.
- Only one product is produced per Process Order. Co-products and by-products are not supported.
- Component quantities in the message (Decoupled mode) represent the required quantity for the full order quantity.
- In Decoupled mode, operation routing supports sequential and parallel flows only.
- All date and time values in the message (ScheduledStartDate, ScheduledCompletionDate) are provided by ERP in UTC format.

---

## A.4 Prerequisites

> Network connectivity, REST endpoint registration, authentication, and general integration infrastructure prerequisites are covered in BMA -- DDS -- INT -- ERP Integration v1.0 (A.7 Ref 2). This section documents only the function-specific prerequisites for ERP.IN.01.

- Product master data (products and revisions) is loaded and current in MES before any Process Order messages arrive. Finished Goods products must be defined with Lot Tracking enabled. Component products must be defined with either Lot Tracking or Bulk Tracking.
- Facilities are configured in MES and their codes match those used in ERP.
- Work Centres are set up in MES. Machines (Equipment) may optionally be linked to Work Centres. Auto-dispatch at download time applies only when a Work Centre has exactly one Machine linked to it.
- Facility, Department, Work Centre, and Equipment master data is available in MES.
- For Process Plan explosion mode: the ADET_ProductProcessPlan Advanced Determination is configured for all product/revision/facility combinations that will be manufactured. Active Process Plans (Type = Discrete Production, Status = Active, Default Revision enabled) are defined in MES and linked via this determination.
- For Decoupled explosion mode: the mapping between ERP operation data and the MES standard operations structure is agreed and configured. All Work Centre codes that will appear in Decoupled Operations arrays must exist as active Work Centres in MES before processing. Work Instructions to be shown during execution must be configured via the Work Instruction Usage Contexts screen in the Apriso Desktop client, linking each active WI revision to a scoping context via UNIT_USAGE.
- For Process Plan explosion mode: all BOM components in every Process Plan used for production must be assigned to a specific operation (ProcessOperationID IS NOT NULL). Order-level BOM components (ProcessOperationID IS NULL) are not a valid BMA configuration.
- Released Inspection Plans (Class = 2 Production, Status = 2 Released) must be configured in MES for every product that will receive process parameters at download time.
- Users are assigned the appropriate MES security role before using any related screens.

---

## A.5 Configuration

### System Parameters

| Parameter | Scope | Valid Values | Purpose |
|-----------|-------|-------------|---------|
| ASP_BMA_EXPLOSION_MODE | Per-Facility | ProcessPlan / Decoupled | ProcessPlan = derive operations and BOM from the MES Process Plan. Decoupled = use operation data sent by ERP in the message. |
| ASP_BMA_LOT_NUMBER_RULE | Per-Facility | Apriso numbering rule name | Numbering rule used to generate the WIP Batch lot number at download time. |

### Lookup Value Setup

| What | Where to configure | Why needed |
|------|-------------------|------------|
| Backflush consumption type | Master Data > Lookups > COMPONENT_ISSUE_TYPE | Required for Backflush components to be identified at explosion time. Add Type = 3, Description = Backflush. Must be added manually before go-live. |

### Desktop Client Configuration

| What | Screen / Location | Purpose |
|------|------------------|--------|
| Web Service endpoint registration | DELMIA Apriso Web Services tab -- Desktop client | The ERP.IN.01 inbound endpoint must be registered and active. Authentication (Basic Auth) for the inbound endpoint is configured directly in the Web Service definition. For full endpoint registration details see BMA -- DDS -- INT -- ERP Integration v1.0 (A.7 Ref 2). |
| ADET_ProductProcessPlan Advanced Determination | Determinations screen -- DELMIA Apriso Desktop client | Required for Process Plan mode only. For each product, revision, and facility combination, configure the determination to return the ProcessID of the applicable active Process Plan. Must be configured before go-live for all products in scope. If the determination does not return a ProcessID, the Process Order is rejected. |
| Work Instruction Usage Contexts | Work Instructions Manager > Work Instruction Usage Contexts -- Desktop client | Required for Decoupled mode only. Links active WI revisions to a scoping context (Work Centre, Product, Facility, etc.) so MES can assign WIs to operations at download time using the three-pass UNIT_USAGE approach. |
| Process Plan setup | Process Management > Process List -- DELMIA Apriso web UI | Required for Process Plan mode only. BMA Process Plan module must be deployed. For full step-by-step UI instructions see Andea -- Process Management -- Configuration Guide v1.00 (A.7 Ref 3). BMA-specific constraints: (1) Type must be set to Discrete Production. (2) Status must be Active and Default Revision must be enabled on the revision referenced by ADET_ProductProcessPlan -- plans in any other status are not resolved at explosion time. (3) All component quantities are expressed relative to the Process Plan base quantity and scaled proportionally at explosion time: Required Quantity = (Process Order Quantity / Base Plan Quantity) x Component Quantity. (4) All BOM components must be assigned at operation level (ProcessOperationID IS NOT NULL) -- order-level components are silently ignored during explosion. (5) Standard Run Hours (plus Standard Setup Hours, Standard Move Hours, and Standard Queue Hours) per operation must be accurately configured -- these are the sole source for per-operation scheduled date calculation in Process Plan mode (ERP sends no operation-level dates). (6) Each operation must have exactly one Work Centre assigned -- this drives auto-dispatch at download time, Process Parameter matching via Inspection Line Work Centre, and Work Instruction assignment. (7) Process Parameters are not configured on the Process Plan; they are managed through the Inspection Plan module linked by INSPECTION_DETERMINATION for the product and facility. |

---

## A.6 Message Fields

### Inbound message fields (ERP -> MES)

#### Header fields (all modes)

| Field Name | What it means | Required? | Notes |
|------------|--------------|-----------|-------|
| Order Number | Unique identifier of the Process Order in ERP. | Yes | Must be unique. |
| Status | Whether ERP considers the order New or Cancelled. | Yes | Valid values: "New" or "Cancelled". Any other value is rejected with an error. |
| Product Code | The product to be manufactured. | Yes | Must match an existing product in MES. |
| Product Revision | The revision of the product to be manufactured. | No | May be blank if the product is not revision-tracked. |
| Planned Quantity | How many units are to be produced. | Yes | Used for proportional component quantity calculation in Process Plan mode. |
| Unit of Measure | The unit in which the planned quantity is expressed (e.g. KG, L, PC). | Yes | Must match an existing UOM in MES. |
| Facility | The plant or facility where the order will be executed. | Yes | Must match an existing MES facility. |
| Scheduled Start Date | The planned start date and time of the Process Order (UTC). | No | Used as the anchor for operation date cascade when operation-level dates are absent. Format: YYYY-MM-DD HH:MM:SS. |
| Scheduled End Date | The planned completion date and time of the Process Order (UTC). | No | Same usage. Format: YYYY-MM-DD HH:MM:SS. |

#### Operation fields (Decoupled mode only)

| Field Name | What it means | Required? | Notes |
|------------|--------------|-----------|-------|
| Sequence Number | The operation's position in the routing sequence. | Yes | |
| Work Centre | The Work Centre where this operation is executed. | Yes | Must match an existing MES Work Centre. |
| Scheduled Start Date | The planned start date and time for this operation (UTC). | No | If absent, calculated by cascading from the previous operation's completion date. |
| Scheduled End Date | The planned end date and time for this operation (UTC). | No | If absent, calculated as ScheduledStartDate + ScheduledDurationSeconds. |
| Scheduled Duration (seconds) | The planned duration of the operation in seconds. | No | Used for date cascade when ScheduledCompletionDate is absent. |
| Previous Operation Sequence No | The sequence number of the preceding operation, or "FIRST" if this is the first in the routing. | Yes | "FIRST" identifies the first operation in the routing. |

#### Component fields (Decoupled mode only)

| Field Name | What it means | Required? | Notes |
|------------|--------------|-----------|-------|
| Component Name | The product code of the component to be consumed. | Yes | Must match an existing product in MES. |
| Component Revision | The revision of the component product. | No | May be blank if not revision-tracked. |
| Quantity | The quantity of this component required for the full order. | Yes | |
| Unit of Measure | The unit in which the component quantity is expressed. | Yes | |
| Consumption Type | How the component is consumed: "Direct" (actual issue) or "Backflush" (automatic at operation completion). | Yes | |

### Outbound / response fields (MES -> ERP)

| Field Name | What it means | Notes |
|------------|--------------|-------|
| Results array | One result entry per Process Order received in the message. | HTTP 200 in all cases where the message is parseable. Individual failures reported inside the results array. |
| Order Number | The order number from the inbound message, echoed back. | Present in every result entry. |
| Result | Success or error for this individual Process Order. | Per-order field. |
| Error code | Machine-readable code identifying the type of error. | Only present if result is error. |
| Error message | Human-readable description of what went wrong. | Only present if result is error. |

### Message example (Decoupled mode -- single order, two operations)

```json
{
  "ProcessOrders": {
    "ProcessOrder": [
      {
        "Header": {
          "OrderNo": "123",
          "Product": "Ring1",
          "ProductRevision": "1.0",
          "OrderQuantity": "15",
          "UomCode": "PCS",
          "ScheduledStartDate": "2001-12-17 09:30:47",
          "ScheduledCompletionDate": "2001-12-17 09:30:47",
          "Status": "New",
          "Facility": "F1"
        },
        "Operations": {
          "Operation": [
            {
              "SequenceNo": "10",
              "WorkCenter": "W1",
              "ScheduledStartDate": "2001-12-17 09:30:47",
              "ScheduledCompletionDate": "2001-12-17 09:30:47",
              "ScheduledDurationSeconds": "256468",
              "PreviousOperations": {
                "PreviousOperationSequenceNo": "FIRST"
              },
              "Components": {
                "Component": {
                  "Name": "Comp1",
                  "Revision": "1.0",
                  "Quantity": "5",
                  "UomCode": "KG",
                  "ConsumptionType": "Direct"
                }
              }
            },
            {
              "SequenceNo": "20",
              "WorkCenter": "W1",
              "ScheduledStartDate": "2001-12-17 09:30:47",
              "ScheduledCompletionDate": "2001-12-17 09:30:47",
              "ScheduledDurationSeconds": "456468",
              "PreviousOperations": {
                "PreviousOperationSequenceNo": "10"
              },
              "Components": {
                "Component": {
                  "Name": "Comp2",
                  "Revision": "1.0",
                  "Quantity": "10",
                  "UomCode": "KG",
                  "ConsumptionType": "Direct"
                }
              }
            }
          ]
        }
      }
    ]
  }
}
```

---

## A.7 References

| Ref | Document | Version |
|-----|----------|---------|
| 1 | Andea -- Conceptual Design -- Batch Manufacturing | v1.1 |
| 2 | Batch Manufacturing Accelerator -- DDS -- INT -- ERP Integration | v1.0 |
| 3 | Andea -- Process Management -- Configuration Guide | v1.00 |

---

---

# STAGE B -- Design

**Stage B completion:** [x] Action flow locked. Sub-processes defined and stepped. Ready for Stage C.

---

## B.1 Workflow Description

The ERP.IN.01 interface receives an HTTP POST JSON message containing one or more Process Orders. The system processes each Process Order independently, regardless of how many are present in the message. For each Process Order, the system first runs inbound message validation (SUBP.10). If validation passes, the system evaluates the Status field to determine the processing path: New orders proceed through existence checks and explosion; Cancelled orders proceed through the cancellation path. The HTTP response is always 200; per-order outcomes (success or error) are reported in the Results array. For communication protocol, authentication, and endpoint configuration details, see BMA -- DDS -- INT -- ERP Integration v1.0 (A.7 Ref 2).

---

## B.2 Configuration -- System Parameters

| Parameter | Scope | Valid Values | Purpose | Status |
|-----------|-------|--------------|---------|--------|
| ASP_BMA_EXPLOSION_MODE | Per-Facility | ProcessPlan / Decoupled | Determines whether operations and BOM are sourced from the MES Process Plan or from the ERP message. | CONFIRMED |
| ASP_BMA_LOT_NUMBER_RULE | Per-Facility | Apriso numbering rule name | Numbering rule used to generate the WIP Batch lot number at download time. | CONFIRMED |

---

## B.3 Action Flow

> Entry point: HTTP POST received. For each Process Order in ProcessOrders array, the system executes SUBP.10 (Validate Inbound Message) first. If SUBP.10 fails, the system records the error for that Process Order and stops processing it. If SUBP.10 passes, the system continues to TEST.10.

| Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|-----------|-----------|-------------|---------------|--------|
| TEST.10 | Check Status Value | TEST | The system reads the Status field from the inbound message Header. If Status = "New": TEST.20. If Status = "Cancelled": SUBP.57. If Status is any other value: system returns error -- "Status value {Status} is not recognised by MES. Valid values are: New, Cancelled. Process order {OrderNo} was not processed." Processing stops for this Process Order. | | CONFIRMED |
| TEST.20 | Check Process Order Exists | TEST | The system checks whether a WIP_ORDER record exists in MES with WipOrderNo = {ProcessOrders/ProcessOrder/Header/OrderNo} and WipOrderType = 1 (Production Order). If no record is found: TEST.30. If a record is found: TEST.25. | WIP_ORDER | CONFIRMED |
| TEST.25 | Check Status of Existing Process Order | TEST | The system reads WIP_ORDER.WorkOrderStatus for the existing Process Order. If WorkOrderStatus = 1 (New): SUBP.20, then TEST.30. If WorkOrderStatus = 5 (Cancelled): system returns error -- "Process order {OrderNo} was cancelled. A cancelled order number cannot be re-used." Processing stops. If WorkOrderStatus = 2 (Started), 3 (Completed), or 4 (Held): system returns error -- "Process order {OrderNo} is currently in Started status in MES. Update was not processed." Processing stops. | WIP_ORDER | CONFIRMED |
| TEST.30 | Read Explosion Mode | TEST | The system reads the value of system parameter "ASP_BMA_EXPLOSION_MODE" from SYSTEM_PARAMETER_VALUE for the Facility identified in {ProcessOrders/ProcessOrder/Header/Facility}. If value = "ProcessPlan": SUBP.30. If value = "Decoupled": SUBP.40. | SYSTEM_PARAMETER_VALUE | CONFIRMED |

---

## B.4 Sub-Process Definitions

| SUBP ID | Name | Description | Triggers | Inputs | Outputs | Status |
|---------|------|-------------|----------|--------|---------|--------|
| SUBP.10 | Validate Inbound Message | Validates all mandatory header fields, checks product, facility, and UOM existence in MES. If any check fails, returns an error for this Process Order and stops processing. | Entry point -- runs before TEST.10 for every Process Order | Message Header fields | Pass (continue to TEST.10) or error result | CONFIRMED |
| SUBP.20 | Delete Existing Process Order | Physically deletes the existing WIP_ORDER and all child records for the Process Order, including DISPOSITION_TEST, DISPOSITION_LINE, DISPOSITION, WIP_CONTENT_DETAIL, WIP_CONTENT, WIP_OPERATION_WORK_INSTR, WIP_COMPONENT, COMPONENT (Decoupled mode -- unique records only), WIP_REQ_RESOURCE, WIP_OPERATION_SEQUENCE, WIP_OPERATION, WIP_ORDER_LOT, LOT_NO, and WIP_ORDER. | TEST.25 (WorkOrderStatus = 1) | WipOrderNo, WipOrderType = 1 | All records removed | CONFIRMED |
| SUBP.30 | Process Plan Explosion | Evaluates ADET_ProductProcessPlan to resolve the active Process Plan, then uses CreateWipOrder_v97 BC (ExplodeOrder = True) to create WIP_ORDER, WIP_OPERATION (with PreviousSequenceNo), WIP_OPERATION_SEQUENCE (FIRST/NEXT/PREVIOUS/END with WipContentClass values), WIP_COMPONENT, WIP_CONTENT, and WIP_CONTENT_DETAIL (WipContentClass = 1 Good). Then conditionally creates WIP_REQ_RESOURCE (auto-dispatch if exactly one Machine per Work Centre), links Work Instructions from the plan, and creates process parameters. | TEST.30 (ASP_BMA_EXPLOSION_MODE = ProcessPlan) | Validated message Header, ProductID, FacilityID | WIP_ORDER + full explosion structure written | CONFIRMED |
| SUBP.40 | Decoupled Explosion | Validates all Work Centres, then creates the full production structure from the inbound message: COMPONENT records, WIP_ORDER, lot, operations with date cascade and PreviousSequenceNo, routing sequence (FIRST/NEXT/PREVIOUS/END with WipContentClass), WIP_COMPONENT, WIP content allocation (WipContentClass = 1 Good on WIP_CONTENT_DETAIL), work instructions (three-pass additive UNIT_USAGE), conditionally WIP_REQ_RESOURCE (auto-dispatch if exactly one Machine per Work Centre), and process parameters. | TEST.30 (ASP_BMA_EXPLOSION_MODE = Decoupled) | Validated message Header + Operations + Components arrays | WIP_ORDER + full explosion structure written | CONFIRMED |
| SUBP.55 | Create Process Parameters | Looks up active released Inspection Plans for the product and facility via INSPECTION_DETERMINATION. For each matching Inspection Plan creates one DISPOSITION record. For each INSPECTION_LINE matching an operation's Work Centre creates one DISPOSITION_LINE. For each INSPECTION_CHARACTERISTIC under each DISPOSITION_LINE creates one DISPOSITION_TEST. If no Inspection Plans are found, no process parameter records are created. | Called from SUBP.30 and SUBP.40 after operation structure is written | WipOrderNo, WipOrderType, ProductID, FacilityID, operation list with WorkCenter per operation | DISPOSITION + DISPOSITION_LINE + DISPOSITION_TEST records written (if applicable) | CONFIRMED |
| SUBP.57 | Cancel Process Order | Validates that the order exists, is not already Cancelled, and has no operations in Started status. If all checks pass, sets the Process Order, all operations, and all process parameter records (DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST) to Cancelled status and returns success. | TEST.10 (Status = Cancelled) | {ProcessOrders/ProcessOrder/Header/OrderNo} | WIP_ORDER and WIP_OPERATION cancelled; DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST cancelled; success response | CONFIRMED |

---

## B.5 Sub-Process Steps

### SUBP.10 -- Validate Inbound Message

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.10 | TEST.10.A | Validate Mandatory Header Fields | TEST | The system checks that the following fields are present and non-empty in the inbound message Header: OrderNo, Status, Product, OrderQuantity, UomCode, Facility. If all fields are present: TEST.10.B. If any field is absent or empty: system returns error -- "Required field {FieldName} is missing in the Process Order message." Processing stops. | | CONFIRMED |
| SUBP.10 | TEST.10.B | Check Product Exists | TEST | The system checks whether a PRODUCT record exists in MES using {ProcessOrders/ProcessOrder/Header/Product} and {ProcessOrders/ProcessOrder/Header/ProductRevision} as the lookup key. If found: TEST.10.C. If not found: system returns error -- "Product {Product} was not found in MES. Process order {OrderNo} was not processed." Processing stops. | PRODUCT | CONFIRMED |
| SUBP.10 | TEST.10.C | Check Facility Exists | TEST | The system checks whether a FACILITY record exists in MES using {ProcessOrders/ProcessOrder/Header/Facility} as the lookup key. If found: TEST.10.D. If not found: system returns error -- "Facility {Facility} was not found in MES. Process order {OrderNo} was not processed." Processing stops. | FACILITY | CONFIRMED |
| SUBP.10 | TEST.10.D | Check UOM Exists | TEST | The system checks whether a UOM record exists in MES using {ProcessOrders/ProcessOrder/Header/UomCode} as the lookup key. If found: SUBP.10 passes; continue to TEST.10. If not found: system returns error -- "Unit of measure {UomCode} was not found in MES. Process order {OrderNo} was not processed." Processing stops. | UOM | CONFIRMED |

### SUBP.20 -- Delete Existing Process Order

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.20 | PROC.20.10 | Delete Disposition Tests | PROC | The system deletes all DISPOSITION_TEST records linked to DISPOSITION_LINE records belonging to DISPOSITION records linked to the Process Order (WipOrderNo, WipOrderType = 1). | DISPOSITION_TEST | CONFIRMED |
| SUBP.20 | PROC.20.20 | Delete Disposition Lines | PROC | The system deletes all DISPOSITION_LINE records linked to DISPOSITION records for the Process Order. | DISPOSITION_LINE | CONFIRMED |
| SUBP.20 | PROC.20.30 | Delete Dispositions | PROC | The system deletes all DISPOSITION records where WipOrderNo = current order and WipOrderType = 1 (Production Order). | DISPOSITION | CONFIRMED |
| SUBP.20 | PROC.20.40 | Delete WIP Content Detail | PROC | The system deletes all WIP_CONTENT_DETAIL records linked to WIP_CONTENT records for the Process Order. | WIP_CONTENT_DETAIL | CONFIRMED |
| SUBP.20 | PROC.20.50 | Delete WIP Content | PROC | The system deletes all WIP_CONTENT records for the Process Order (WipOrderNo, WipOrderType = 1). | WIP_CONTENT | CONFIRMED |
| SUBP.20 | PROC.20.60 | Delete Work Instructions | PROC | The system deletes all WIP_OPERATION_WORK_INSTR records for all operations of the Process Order. | WIP_OPERATION_WORK_INSTR | CONFIRMED |
| SUBP.20 | PROC.20.70 | Delete WIP Components | PROC | The system deletes all WIP_COMPONENT records linked to the Process Order (WipOrderNo, WipOrderType = 1). | WIP_COMPONENT | CONFIRMED |
| SUBP.20 | PROC.20.75 | Delete Component Records (Decoupled mode) | PROC | For orders originally created in Decoupled mode only. For each COMPONENT record that was referenced by the WIP_COMPONENT records deleted in PROC.20.70, the system checks whether that COMPONENT record is still referenced by WIP_COMPONENT records belonging to any other Process Order. If no other WIP_COMPONENT references exist: the system deletes the COMPONENT record (it is unique to this order). If other WIP_COMPONENT references exist: the COMPONENT record is left intact (it is shared with other orders). This step is skipped for orders created in Process Plan mode (whose WIP_COMPONENT records reference pre-existing plan BOM COMPONENT records). | COMPONENT | CONFIRMED |
| SUBP.20 | PROC.20.80 | Delete Resource Requirements | PROC | The system deletes all WIP_REQ_RESOURCE records for all operations of the Process Order. | WIP_REQ_RESOURCE | CONFIRMED |
| SUBP.20 | PROC.20.90 | Delete Routing Sequence | PROC | The system deletes all WIP_OPERATION_SEQUENCE records for the Process Order. | WIP_OPERATION_SEQUENCE | CONFIRMED |
| SUBP.20 | PROC.20.100 | Delete Operations | PROC | The system deletes all WIP_OPERATION records for the Process Order (WipOrderNo, WipOrderType = 1). | WIP_OPERATION | CONFIRMED |
| SUBP.20 | PROC.20.110 | Delete Lot Link and Lot | PROC | The system deletes all WIP_ORDER_LOT records for the Process Order. The system then deletes the corresponding LOT_NO record (LotNo, ProductID) that was created at download time. | WIP_ORDER_LOT, LOT_NO | CONFIRMED |
| SUBP.20 | PROC.20.120 | Delete WIP Order | PROC | The system deletes the WIP_ORDER record where WipOrderNo = {ProcessOrders/ProcessOrder/Header/OrderNo} and WipOrderType = 1 (Production Order). | WIP_ORDER | CONFIRMED |

### SUBP.30 -- Process Plan Explosion

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.30 | TEST.30.A | Check Active Process Plan Exists | TEST | The system evaluates the Advanced Determination ADET_ProductProcessPlan with the following inputs: Facility = {ProcessOrders/ProcessOrder/Header/Facility}, ProductNo = {ProcessOrders/ProcessOrder/Header/Product}, ProductRevision = {ProcessOrders/ProcessOrder/Header/ProductRevision}. If the determination returns a ProcessID: PROC.30.10. If no ProcessID is returned: system returns error -- "No active Process Plan was found for product {Product} at facility {Facility}. Process order {OrderNo} was not processed." Processing stops. | ADET_ProductProcessPlan | CONFIRMED |
| SUBP.30 | PROC.30.10 | Create and Explode WIP Order via BC | PROC | The system calls Business Component CreateWipOrder_v97 with ExplodeOrder = True. BC inputs: WipOrderNo = {ProcessOrders/ProcessOrder/Header/OrderNo}. WipOrderType = 1 (Production Order). ProductID: resolved from PRODUCT using {Product} and {ProductRevision}. OrderQuantity = {ProcessOrders/ProcessOrder/Header/OrderQuantity} converted to PRODUCT.DefaultUomCode. UomCode = PRODUCT.DefaultUomCode. ScheduledStartDate = {ProcessOrders/ProcessOrder/Header/ScheduledStartDate}. ScheduledCompletionDate = {ProcessOrders/ProcessOrder/Header/ScheduledCompletionDate}. WorkOrderStatus = 1 (New). ReleasedFacility: resolved from FACILITY using {Facility}. ProcessID = value returned by ADET_ProductProcessPlan in TEST.30.A. The BC creates the following records from the Process Plan: WIP_ORDER; WIP_OPERATION (with PreviousSequenceNo = "FIRST" for first operation and NULL for others, and per-operation scheduled dates cascaded from the order-level dates using Standard Run Hours per PROCESS_OPERATION); WIP_OPERATION_SEQUENCE (SequenceType FIRST/NEXT/PREVIOUS/END; WipContentClass = NULL for FIRST and END rows, 1 (Good) for NEXT and PREVIOUS rows on the standard production path); WIP_COMPONENT (component quantities proportionally scaled from Process Plan base quantity); WIP_CONTENT and WIP_CONTENT_DETAIL (WipContentClass = 1 (Good) on all WIP_CONTENT_DETAIL records; QuantityAllocated set on first operation only). | WIP_ORDER, WIP_OPERATION, WIP_OPERATION_SEQUENCE, WIP_COMPONENT, WIP_CONTENT, WIP_CONTENT_DETAIL | CONFIRMED |
| SUBP.30 | PROC.30.20 | Create WIP Batch Lot | PROC | The system generates a lot number using the numbering sequence defined in system parameter "ASP_BMA_LOT_NUMBER_RULE" for the Facility. The system creates one LOT_NO record with the generated LotNo and ProductID resolved from PRODUCT. The system creates one WIP_ORDER_LOT record: WipOrderNo = current order, WipOrderType = 1 (Production Order), LotNo = generated lot number, ProductID = resolved ProductID, PrimaryLotNo = 1 (original lot). Business Component "CreateLot_V94" could be used for lot creation. | LOT_NO, WIP_ORDER_LOT | CONFIRMED |
| SUBP.30 | PROC.30.70 | Link Work Instructions from Process Plan | PROC | For each WIP_OPERATION, the system reads all PROCESS_OPERATION_WORK_INSTR records for the corresponding PROCESS_OPERATION. For each record found, the system creates one WIP_OPERATION_WORK_INSTR record linking the WIP_OPERATION to the WORK_INSTR_REVISION (WorkInstructionID = WORK_INSTR_REVISION.WorkInstructionID, WorkInstructionRevisionId = WORK_INSTR_REVISION.ID). If no PROCESS_OPERATION_WORK_INSTR records exist for an operation, no WIP_OPERATION_WORK_INSTR records are created for that operation. | WIP_OPERATION_WORK_INSTR, PROCESS_OPERATION_WORK_INSTR | CONFIRMED |
| SUBP.30 | PROC.30.80 | Create Resource Requirement and Auto-Dispatch | PROC | For each WIP_OPERATION, the system checks the number of Machine (Equipment) resources linked to the Work Centre assigned to that operation. If exactly one Machine is linked: the system creates one WIP_REQ_RESOURCE record for that operation with ResourceID set to that machine (auto-dispatch). If more than one Machine is linked, or if no Machine is linked: no WIP_REQ_RESOURCE record is created at download time -- the Supervisor will assign the machine on the Dispatching Board screen, which creates the WIP_REQ_RESOURCE record at that point. | WIP_REQ_RESOURCE | CONFIRMED |
| SUBP.30 | SUBP.55 | Create Process Parameters | PROC | The system calls SUBP.55 to create DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST records for the Process Order. | DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST | CONFIRMED |

### SUBP.40 -- Decoupled Explosion

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.40 | TEST.40.A | Validate All Work Centres | TEST | The system checks each WorkCenter value in the Operations array against WORK_CENTER in MES. If all Work Centres are found: PROC.40.10. If any Work Centre is not found: system returns error -- "Work centre {WorkCenter} was not found in MES. Process order {OrderNo} was not processed." Processing stops for the entire Process Order. | WORK_CENTER | CONFIRMED |
| SUBP.40 | PROC.40.10 | Create WIP Order | PROC | The system creates one WIP_ORDER record. WipOrderNo = {ProcessOrders/ProcessOrder/Header/OrderNo}. WipOrderType = 1 (Production Order). ProductID: resolved from PRODUCT using {Product} and {ProductRevision} as the lookup key. OrderQuantity = {ProcessOrders/ProcessOrder/Header/OrderQuantity} converted to PRODUCT.DefaultUomCode. UomCode = PRODUCT.DefaultUomCode. ReleasedFacility: resolved from FACILITY using {Facility}. WorkOrderStatus = 1 (New). ScheduledStartDate = {ProcessOrders/ProcessOrder/Header/ScheduledStartDate}; set to NULL if absent. ScheduledCompletionDate = {ProcessOrders/ProcessOrder/Header/ScheduledCompletionDate}; set to NULL if absent. ProcessID = NULL. | WIP_ORDER | CONFIRMED |
| SUBP.40 | PROC.40.20 | Create WIP Batch Lot | PROC | The system creates the LOT_NO and WIP_ORDER_LOT records using the same logic as PROC.30.20. | LOT_NO, WIP_ORDER_LOT | CONFIRMED |
| SUBP.40 | PROC.40.30 | Create Operations from Message | PROC | For each Operation in the {Operations/Operation} array, the system creates one WIP_OPERATION record. WipOrderNo = current order. WipOrderType = 1 (Production Order). OprSequenceNo = {ProcessOrders/ProcessOrder/Operations/Operation/SequenceNo}. WorkCenter: resolved from WORK_CENTER using {Operation/WorkCenter} as the key. OperationStatus = 1 (New). ProcessID = NULL. ProcessOperationID = NULL. PreviousSequenceNo: if {Operation/PreviousOperations/PreviousOperationSequenceNo} = "FIRST" → PreviousSequenceNo = "FIRST"; otherwise → NULL. (Note: PreviousSequenceNo does not store the predecessor's SequenceNo -- it is "FIRST" for the first operation only and NULL for all others.) Scheduled date cascade: ScheduledStartDate -- if {Operation/ScheduledStartDate} is present, use it; if absent, for the first operation set to {ProcessOrders/ProcessOrder/Header/ScheduledStartDate}; for all other operations set to the ScheduledCompletionDate of the immediately preceding operation. ScheduledCompletionDate -- if {Operation/ScheduledCompletionDate} is present, use it; if absent, set to ScheduledStartDate + {Operation/ScheduledDurationSeconds} converted to a datetime offset. | WIP_OPERATION | CONFIRMED |
| SUBP.40 | PROC.40.40 | Create Routing Sequence | PROC | For each Operation in the array, the system creates WIP_OPERATION_SEQUENCE records using Business Component CreateWipOperationSequence. Column assignments per record: WipOrderNo = current order. WipOrderType = 1 (Production Order). OprSequenceNo = {ProcessOrders/ProcessOrder/Operations/Operation/SequenceNo} (plain SequenceNo from the message -- no @{ProcessOperationID} suffix). ProcessID = NULL. ProcessOperationID = NULL. SequenceType -- determined by the operation's position in the routing based on PreviousOperationSequenceNo values: "FIRST" for the first operation (PreviousOperationSequenceNo = "FIRST"); "NEXT" or "PREVIOUS" for intermediate operations; "END" for the last operation (the one that is not referenced as a predecessor by any other operation). WipContentClass: NULL for SequenceType = "FIRST" and "END"; 1 (Good) for SequenceType = "NEXT" and "PREVIOUS" on the standard production path (WIP_CONTENT_CLASS lookup: 1 = Good, 2 = Failed, 3 = Scrapped, 4 = Alternative). DestinationWipOrderNo: NULL if SequenceType = "FIRST" or "END"; current WipOrderNo if SequenceType = "NEXT" or "PREVIOUS". DestinationWipOrderType: NULL if SequenceType = "FIRST" or "END"; 1 (Production Order) if SequenceType = "NEXT" or "PREVIOUS". DestinationOprSequenceNo: NULL if SequenceType = "FIRST" or "END"; OprSequenceNo of the next or previous operation if SequenceType = "NEXT" or "PREVIOUS". SequencingGroup: NULL for standard sequential operations; an integer value starting from 1 for parallel operations within the same group. | WIP_OPERATION_SEQUENCE | CONFIRMED |
| SUBP.40 | PROC.40.45 | Create Component Records | PROC | For each Component in the {Operation/Components/Component} array, the system creates one COMPONENT record. ProductID: resolved from PRODUCT using {Component/Name} and {Component/Revision} as the key. Quantity = {Component/Quantity} converted to PRODUCT.DefaultUomCode. UOMCode = PRODUCT.DefaultUomCode. IssueType: if {Component/ConsumptionType} = "Direct", IssueType = 1 (Consume); if {Component/ConsumptionType} = "Backflush", IssueType = 3 (Backflush). UsageType = 1 (Regular). Facility = WIP_ORDER.ReleasedFacility. When this order is later replaced (SUBP.20), each COMPONENT record is deleted only if it has no WIP_COMPONENT references in other Process Orders (PROC.20.75). | COMPONENT | CONFIRMED |
| SUBP.40 | PROC.40.50 | Create WIP Component Records | PROC | For each Component in the {Operation/Components/Component} array, the system creates one WIP_COMPONENT record linked to the parent WIP_OPERATION. ComponentID: from the COMPONENT record created in PROC.40.45 for this component. OprSequenceNo = parent WIP_OPERATION.OprSequenceNo. WipOrderNo = current order. WipOrderType = 1 (Production Order). Facility = WIP_ORDER.ReleasedFacility. | WIP_COMPONENT | CONFIRMED |
| SUBP.40 | PROC.40.60 | Create WIP Content Allocation | PROC | For each WIP_OPERATION, the system creates one WIP_CONTENT record and one WIP_CONTENT_DETAIL record. WIP_CONTENT columns: WipOrderNo = current order. WipOrderType = 1 (Production Order). OprSequenceNo = WIP_OPERATION.OprSequenceNo. ProductID = WIP_ORDER.ProductID. UomCode = PRODUCT.DefaultUomCode. QuantityAllocated: for the first operation (WIP_OPERATION.PreviousSequenceNo = "FIRST"), set to WIP_ORDER.OrderQuantity converted to PRODUCT.DefaultUomCode; for all other operations, set to NULL. TotalReceived = NULL (nothing received at download time). WipContentClass = NULL (field present on WIP_CONTENT but unused at download time per DDS v0.1). WIP_CONTENT_DETAIL columns: WipContentID = FK to parent WIP_CONTENT.ID. ProductID = WIP_ORDER.ProductID. UomCode = PRODUCT.DefaultUomCode. QuantityAllocated: same value as parent WIP_CONTENT (order quantity for first operation; NULL for all others). TotalReceived = NULL. WipContentClass = 1 (Good). Note: WIP_CONTENT_DETAIL does not carry a LotNo reference. | WIP_CONTENT, WIP_CONTENT_DETAIL | CONFIRMED |
| SUBP.40 | PROC.40.70 | Link Work Instructions from Usage Contexts | PROC | For each WIP_OPERATION, the system executes three separate UNIT_USAGE queries, all additive (all matching Work Instructions from all three passes are linked to the operation). Pass 1 -- by Work Centre: query UNIT_USAGE WHERE Facility = WIP_ORDER.ReleasedFacility AND WorkCenter = WIP_OPERATION.WorkCenter → resolve WORK_INSTR_REVISION via UNIT_USAGE.UnitID. For each matching WI, create one WIP_OPERATION_WORK_INSTR record for that operation. Pass 2 -- by Product: query UNIT_USAGE WHERE Facility = WIP_ORDER.ReleasedFacility AND ProductID = WIP_ORDER.ProductID → resolve WORK_INSTR_REVISION. For each matching WI, create one WIP_OPERATION_WORK_INSTR record for every operation on the order. Pass 3 -- by Work Centre and Product: query UNIT_USAGE WHERE Facility = WIP_ORDER.ReleasedFacility AND ProductID = WIP_ORDER.ProductID AND WorkCenter = WIP_OPERATION.WorkCenter → resolve WORK_INSTR_REVISION. For each matching WI, create one WIP_OPERATION_WORK_INSTR record for that operation. WIP_OPERATION_WORK_INSTR columns: WipOrderNo, WipOrderType, OprSequenceNo, WorkInstructionID = WORK_INSTR_REVISION.WorkInstructionID, WorkInstructionRevisionId = WORK_INSTR_REVISION.ID. If no matching WIs are found across all three passes for an operation, no WIP_OPERATION_WORK_INSTR records are created for that operation. | WIP_OPERATION_WORK_INSTR, UNIT_USAGE, WORK_INSTR_REVISION | CONFIRMED |
| SUBP.40 | PROC.40.80 | Create Resource Requirement and Auto-Dispatch | PROC | For each WIP_OPERATION, the system checks the number of Machine (Equipment) resources linked to the Work Centre assigned to that operation. If exactly one Machine is linked: the system creates one WIP_REQ_RESOURCE record for that operation with ResourceID set to that machine (auto-dispatch). If more than one Machine is linked, or if no Machine is linked: no WIP_REQ_RESOURCE record is created at download time -- the Supervisor will assign the machine on the Dispatching Board screen, which creates the WIP_REQ_RESOURCE record at that point. | WIP_REQ_RESOURCE | CONFIRMED |
| SUBP.40 | SUBP.55 | Create Process Parameters | PROC | The system calls SUBP.55 to create DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST records for the Process Order. | DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST | CONFIRMED |

### SUBP.55 -- Create Process Parameters

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.55 | TEST.55.A | Check Inspection Determination Exists | TEST | The system looks up INSPECTION_DETERMINATION using Facility = WIP_ORDER.ReleasedFacility AND ProductID = WIP_ORDER.ProductID, filtered by INSPECTION_DETERMINATION.Status = 2 (Released) and INSPECTION_DETERMINATION.ClassID = 2 (Production). If one or more matching INSPECTION_DETERMINATION records are found: TEST.55.B. If none are found: SUBP.55 ends; no process parameter records are created for this Process Order. | INSPECTION_DETERMINATION | CONFIRMED |
| SUBP.55 | TEST.55.B | Check Inspection Plans Exist | TEST | For each INSPECTION_DETERMINATION found in TEST.55.A, the system looks up INSPECTION_DET_INSPECTION_PLAN to retrieve associated InspectionPlanIDs. The system then filters INSPECTION_PLAN where INSPECTION_PLAN.Class = 2 (Production) AND INSPECTION_PLAN.Status = 2 (Released). If at least one matching Inspection Plan is found: PROC.55.10. If none are found: SUBP.55 ends; no process parameter records are created. | INSPECTION_DET_INSPECTION_PLAN, INSPECTION_PLAN | CONFIRMED |
| SUBP.55 | PROC.55.10 | Create Disposition Header per Inspection Plan | PROC | For each matching INSPECTION_PLAN identified in TEST.55.B, the system creates one DISPOSITION record. Disposition = WIP_ORDER.WipOrderNo concatenated with INSPECTION_PLAN.InspectionPlan. Facility = WIP_ORDER.ReleasedFacility. DispositionType = 14 (Disposition created from Inspection Plan). DispositionClassID = 3 (Inspection Against WIP Order). ProductID = WIP_ORDER.ProductID. Status = 9 (New). WipOrderNo = WIP_ORDER.WipOrderNo. WipOrderType = 1 (Production Order). InspectionPlanID = INSPECTION_PLAN.ID. | DISPOSITION | CONFIRMED |
| SUBP.55 | PROC.55.20 | Create Disposition Lines per Matching Operation | PROC | For each DISPOSITION created in PROC.55.10, the system looks up INSPECTION_LINE records where INSPECTION_LINE is linked to the Inspection Plan AND INSPECTION_LINE.WorkCenter matches WIP_OPERATION.WorkCenter for any operation on the Process Order. For each matching combination (Inspection Plan + Operation), the system creates one DISPOSITION_LINE record. Facility = WIP_ORDER.ReleasedFacility. Disposition = DISPOSITION.Disposition from PROC.55.10. LineSequenceNo = INSPECTION_LINE.SequenceNo. ProductID = WIP_ORDER.ProductID. Status = 9 (New). WipOrderNo = WIP_OPERATION.WipOrderNo. WipOrderType = WIP_OPERATION.WipOrderType. WipOprSequenceNo = WIP_OPERATION.OprSequenceNo. WorkCenter = WIP_OPERATION.WorkCenter. | DISPOSITION_LINE, INSPECTION_LINE | CONFIRMED |
| SUBP.55 | PROC.55.30 | Create Disposition Tests per Characteristic | PROC | For each DISPOSITION_LINE created in PROC.55.20, the system looks up INSPECTION_CHARACTERISTIC records where INSPECTION_CHARACTERISTIC.InspectionLineID = the matched INSPECTION_LINE.ID. For each INSPECTION_CHARACTERISTIC found, the system creates one DISPOSITION_TEST record. SequenceNo = INSPECTION_CHARACTERISTIC.SequenceNo. Facility = WIP_ORDER.ReleasedFacility. Disposition = DISPOSITION_LINE.Disposition. LineSequenceNo = DISPOSITION_LINE.LineSequenceNo. Characteristic and CharacteristicRevision: resolved via INSPECTION_CHARACTERISTIC.CharacteristicRevisionID → CHARACTERISTIC_REVISION.Characteristic and CHARACTERISTIC_REVISION.Revision. Status = 9 (New). UomCode = INSPECTION_CHARACTERISTIC.UomCode. UpperSpecificationLimit, LowerSpecificationLimit, UpperControlLimit, LowerControlLimit, Required, ReadingValidation, RecordingType, LowerCoherenceLimit, UpperCoherenceLimit, TargetValue: all from CHARACTERISTIC_REVISION. | DISPOSITION_TEST, INSPECTION_CHARACTERISTIC, CHARACTERISTIC_REVISION | CONFIRMED |

### SUBP.57 -- Cancel Process Order

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References | Status |
|---------|---------|-----------|-----------|-------------|---------------|--------|
| SUBP.57 | TEST.57.A | Check Process Order Exists | TEST | The system checks whether a WIP_ORDER record exists in MES with WipOrderNo = {ProcessOrders/ProcessOrder/Header/OrderNo} and WipOrderType = 1 (Production Order). If found: TEST.57.B. If not found: system returns error -- "Process order {OrderNo} was not found in MES. Cancellation was not processed." Processing stops. | WIP_ORDER | CONFIRMED |
| SUBP.57 | TEST.57.B | Check Order Not Already Cancelled | TEST | The system reads WIP_ORDER.WorkOrderStatus for the Process Order found in TEST.57.A. If WorkOrderStatus = 5 (Cancelled): system returns error -- "Process order {OrderNo} is already in Cancelled status in MES. Cancellation was not processed." Processing stops. If WorkOrderStatus is any other value: TEST.57.C. | WIP_ORDER | CONFIRMED |
| SUBP.57 | TEST.57.C | Check No Operations in Started Status | TEST | The system checks whether any WIP_OPERATION record for the Process Order has OperationStatus = 4 (Started). If one or more operations are in Started status: system returns error -- "Process order {OrderNo} has one or more operations in Started status in MES. Complete or put on hold all running operations before cancellation can be processed." Processing stops. If no operations are in Started status: PROC.57.10. | WIP_OPERATION | CONFIRMED |
| SUBP.57 | PROC.57.10 | Cancel WIP Order | PROC | The system updates WIP_ORDER.WorkOrderStatus = 5 (Cancelled) for the Process Order. | WIP_ORDER | CONFIRMED |
| SUBP.57 | PROC.57.20 | Cancel Operations | PROC | The system updates WIP_OPERATION.OperationStatus = 6 (Cancelled) for all WIP_OPERATION records linked to the Process Order. | WIP_OPERATION | CONFIRMED |
| SUBP.57 | PROC.57.30 | Cancel Process Parameters | PROC | The system updates DISPOSITION_TEST.Status = 13 (Cancelled) for all DISPOSITION_TEST records linked to the Process Order. The system then updates DISPOSITION_LINE.Status = 13 (Cancelled) for all DISPOSITION_LINE records linked to the Process Order. The system then updates DISPOSITION.Status = 13 (Cancelled) for all DISPOSITION records where WipOrderNo = current order and WipOrderType = 1 (Production Order). | DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST | CONFIRMED |
| SUBP.57 | PROC.57.40 | Return Success Response | PROC | The system adds a success result entry to the response for this Process Order: Result = Success, OrderNo = {ProcessOrders/ProcessOrder/Header/OrderNo}. | | CONFIRMED |

---

## B.6 Error Handling and ERP Trigger Points

### Error Handling

> General error handling behaviour (synchronous response, source system retry responsibility) is covered in BMA -- DDS -- INT -- ERP Integration v1.0 (A.7 Ref 2). The table below documents the ERP.IN.01-specific error conditions and message texts.

| Condition | HTTP Status | Message Text | Status |
|-----------|-------------|--------------|--------|
| Missing mandatory field | 200 (per-order error) | "Required field {FieldName} is missing in the Process Order message." | CONFIRMED |
| Product not found | 200 (per-order error) | "Product {Product} was not found in MES. Process order {OrderNo} was not processed." | CONFIRMED |
| Facility not found | 200 (per-order error) | "Facility {Facility} was not found in MES. Process order {OrderNo} was not processed." | CONFIRMED |
| UOM not found | 200 (per-order error) | "Unit of measure {UomCode} was not found in MES. Process order {OrderNo} was not processed." | CONFIRMED |
| Invalid Status value | 200 (per-order error) | "Status value {Status} is not recognised by MES. Valid values are: New, Cancelled. Process order {OrderNo} was not processed." | CONFIRMED |
| Process Order already started -- update rejected | 200 (per-order error) | "Process order {OrderNo} is currently in Started status in MES. Update was not processed." | CONFIRMED |
| Re-send of Cancelled order as New | 200 (per-order error) | "Process order {OrderNo} was cancelled. A cancelled order number cannot be re-used." | CONFIRMED |
| No active Process Plan found | 200 (per-order error) | "No active Process Plan was found for product {Product} at facility {Facility}. Process order {OrderNo} was not processed." | CONFIRMED |
| Work Centre not found (Decoupled) | 200 (per-order error) | "Work centre {WorkCenter} was not found in MES. Process order {OrderNo} was not processed." | CONFIRMED |
| Cancellation -- order not found | 200 (per-order error) | "Process order {OrderNo} was not found in MES. Cancellation was not processed." | CONFIRMED |
| Cancellation -- order already Cancelled | 200 (per-order error) | "Process order {OrderNo} is already in Cancelled status in MES. Cancellation was not processed." | CONFIRMED |
| Cancellation -- Started operations present | 200 (per-order error) | "Process order {OrderNo} has one or more operations in Started status in MES. Complete or put on hold all running operations before cancellation can be processed." | CONFIRMED |

### ERP Trigger Points

| Interface Message | Trigger Event | Notes | Status |
|-------------------|---------------|-------|--------|
| None | The ERP.IN.01 interface is inbound only. No outbound ERP.OUT message is sent as a result of successful Process Order download or cancellation. The synchronous JSON response in the same HTTP call carries all outcomes. | No separate outbound notification. | CONFIRMED |

---

## B.7 Communication Protocol

> Full communication protocol details are covered in BMA -- DDS -- INT -- ERP Integration v1.0 (A.7 Ref 2). Note that outbound authentication system parameters (ASP_ERP_Production_WebService_BaseURL, ERP_WebServiceHeader_BasicAuthenticationKey) documented in Ref 2 apply to outbound interfaces only and are not used by ERP.IN.01.

Summary for this interface: HTTPS REST / POST / JSON. The ERP.IN.01 inbound endpoint is registered in the DELMIA Apriso Web Services tab. Basic Auth for the inbound endpoint is configured directly in the Web Service definition. The synchronous JSON response contains one result object per Process Order received.

---

**Stage B completion:** [x] Action flow locked. Sub-processes defined and stepped. Ready for Stage C.

---

---

# STAGE C -- Data Model

> Filled at the end of the design session, once Stage B is fully locked.

**Stage C completion:** [x] All tables listed. Key columns confirmed. All Open Points resolved.

---

## C.1 Entity Map

| Table | Purpose | Status |
|-------|---------|--------|
| WIP_ORDER | Stores the Process Order header created at download time. | CONFIRMED |
| WIP_OPERATION | Stores one record per operation on the Process Order; holds routing, Work Centre, status, and scheduled dates. PreviousSequenceNo = "FIRST" for first operation, NULL for all others. | CONFIRMED |
| WIP_OPERATION_SEQUENCE | Stores the routing graph for operations. SequenceType values per DDS v0.1: FIRST (routing entry, no predecessor), NEXT and PREVIOUS (intermediate links), END (routing exit, no successor). DestinationWipOrderNo/Type/OprSequenceNo = NULL for FIRST and END; set to current order and target operation for NEXT and PREVIOUS. WipContentClass: NULL for FIRST and END; 1 (Good) for NEXT and PREVIOUS on standard production path. OprSequenceNo in Process Plan mode is stored as {OprSequenceNo}@{ProcessOperationID}; in Decoupled mode it is the plain SequenceNo from the message. | CONFIRMED |
| WIP_COMPONENT | Stores components to be consumed per operation on the Process Order. | CONFIRMED |
| COMPONENT | Base component definition record. In Process Plan mode, pre-existing records are referenced. In Decoupled mode, records are created at download time (one per component per operation) and deleted on order replacement only if they have no references in other orders (PROC.20.75). | CONFIRMED |
| WIP_CONTENT | Stores one WIP content allocation record per operation at download time. Columns populated: WipOrderNo, WipOrderType, OprSequenceNo, ProductID (= WIP_ORDER.ProductID), UomCode (= PRODUCT.DefaultUomCode), QuantityAllocated (= order quantity for first operation identified by PreviousSequenceNo = "FIRST"; NULL for all others), TotalReceived (= NULL), WipContentClass (= NULL on WIP_CONTENT -- field present but unused at download time per DDS v0.1). | CONFIRMED |
| WIP_CONTENT_DETAIL | Stores one detail record per WIP_CONTENT at download time. Columns populated: WipContentID (FK to WIP_CONTENT.ID), ProductID (= WIP_ORDER.ProductID), UomCode (= PRODUCT.DefaultUomCode), QuantityAllocated (= order quantity for first operation; NULL for all others), TotalReceived (= NULL), WipContentClass (= 1 Good). No LotNo reference. | CONFIRMED |
| WIP_OPERATION_WORK_INSTR | Links Work Instruction revisions to WIP Operations. In Process Plan mode, sourced from PROCESS_OPERATION_WORK_INSTR. In Decoupled mode, sourced via three-pass additive UNIT_USAGE (by WorkCenter, by ProductID, by WorkCenter+ProductID). Columns: WipOrderNo, WipOrderType, OprSequenceNo, WorkInstructionID, WorkInstructionRevisionId. | CONFIRMED |
| WIP_REQ_RESOURCE | Records the resource (Work Centre and optionally Machine) authorised for each operation; populated at explosion time; used for auto-dispatch. | CONFIRMED |
| WIP_ORDER_LOT | Links the generated WIP Batch lot number to the Process Order. | CONFIRMED |
| LOT_NO | Stores the master lot record for the WIP Batch lot created at download time. | CONFIRMED |
| PRODUCT | Read at validation and explosion time to resolve ProductID from Product Code and Revision. | CONFIRMED |
| FACILITY | Read at validation time to confirm the Facility exists and to resolve FacilityID. | CONFIRMED |
| UOM | Read at validation time to confirm the Unit of Measure exists. | CONFIRMED |
| SYSTEM_PARAMETER_VALUE | Read at explosion time to determine ASP_BMA_EXPLOSION_MODE and ASP_BMA_LOT_NUMBER_RULE for the Facility. | CONFIRMED |
| ADET_ProductProcessPlan | Advanced Determination evaluated in Process Plan mode (inputs: Facility, ProductNo, ProductRevision) to return the ProcessID of the applicable active Process Plan. | CONFIRMED |
| PROCESS | Read via ADET_ProductProcessPlan result in Process Plan mode to retrieve plan details. | CONFIRMED |
| PROCESS_OPERATION | Read in Process Plan mode by CreateWipOrder_v97 BC to create WIP_OPERATION records from the plan routing. | CONFIRMED |
| PROCESS_SEQUENCE | Read in Process Plan mode by CreateWipOrder_v97 BC to create WIP_OPERATION_SEQUENCE from the plan routing graph. | CONFIRMED |
| PROCESS_COMPONENT | Read in Process Plan mode by CreateWipOrder_v97 BC to create WIP_COMPONENT records from the plan BOM. | CONFIRMED |
| PROCESS_OPERATION_WORK_INSTR | Read in Process Plan mode to link Work Instructions from the plan to WIP_OPERATION_WORK_INSTR. | CONFIRMED |
| WORK_CENTER | Read in Decoupled mode to validate Work Centres in the Operations array. | CONFIRMED |
| UNIT_USAGE | Read in Decoupled mode via three-pass additive lookup (WorkCenter, ProductID, WorkCenter+ProductID) to assign Work Instructions to operations. | CONFIRMED |
| WORK_INSTR_REVISION | Read via UNIT_USAGE in Decoupled mode to resolve active WI revisions for linking. | CONFIRMED |
| INSPECTION_DETERMINATION | Read in both modes to identify process parameter definitions by Facility and ProductID (Status = 2 Released, ClassID = 2 Production). | CONFIRMED |
| INSPECTION_DET_INSPECTION_PLAN | Read to resolve the link between INSPECTION_DETERMINATION and INSPECTION_PLAN. | CONFIRMED |
| INSPECTION_PLAN | Read to identify released Production Inspection Plans (Class = 2 Production, Status = 2 Released). | CONFIRMED |
| INSPECTION_LINE | Read per Inspection Plan, filtered by WorkCenter, to create DISPOSITION_LINE records. | CONFIRMED |
| INSPECTION_CHARACTERISTIC | Read per INSPECTION_LINE to create DISPOSITION_TEST records (one per characteristic). | CONFIRMED |
| CHARACTERISTIC_REVISION | Read via INSPECTION_CHARACTERISTIC.CharacteristicRevisionID to populate DISPOSITION_TEST column values. | CONFIRMED |
| DISPOSITION | Created once per matching Inspection Plan at explosion time; links to WIP_ORDER and INSPECTION_PLAN. | CONFIRMED |
| DISPOSITION_LINE | Created once per operation per matching INSPECTION_LINE (matched by Work Centre) at explosion time. | CONFIRMED |
| DISPOSITION_TEST | Created once per INSPECTION_CHARACTERISTIC per DISPOSITION_LINE at explosion time; holds quality test specification values. | CONFIRMED |

---

## C.2 Key Columns

### WIP_CONTENT_CLASS Lookup (WIP_OPERATION_SEQUENCE.WipContentClass and WIP_CONTENT_DETAIL.WipContentClass reference)

| WipContentClass | Description | Used in BMA ERP.IN.01 |
|-----------------|-------------|----------------------|
| NULL | No content class | YES -- WIP_OPERATION_SEQUENCE FIRST and END rows |
| 1 | Good | YES -- WIP_OPERATION_SEQUENCE NEXT/PREVIOUS; WIP_CONTENT_DETAIL (all download-time records) |
| 2 | Failed | No |
| 3 | Scrapped | No (scrap routing not in scope) |
| 4 | Alternative | No |

### WIP_CONTENT (columns populated at download time)

| Column | Type | Value at download |
|--------|------|-------------------|
| WipOrderNo | NVARCHAR(40) | {ProcessOrders/ProcessOrder/Header/OrderNo} |
| WipOrderType | Smallint | 1 (Production Order) |
| OprSequenceNo | NVARCHAR(20) | WIP_OPERATION.OprSequenceNo |
| ProductID | Int | WIP_ORDER.ProductID |
| UomCode | NVARCHAR(10) | PRODUCT.DefaultUomCode |
| QuantityAllocated | DECIMAL(28,10) | Order quantity (first operation); NULL (all others) |
| TotalReceived | DECIMAL(28,10) | NULL |
| WipContentClass | SMALLINT | NULL (unused at download time per DDS v0.1) |

### WIP_CONTENT_DETAIL (columns populated at download time)

| Column | Type | Value at download |
|--------|------|-------------------|
| WipContentID | Int | FK to parent WIP_CONTENT.ID |
| ProductID | Int | WIP_ORDER.ProductID |
| UomCode | NVARCHAR(10) | PRODUCT.DefaultUomCode |
| QuantityAllocated | DECIMAL(28,10) | Same as parent WIP_CONTENT (order quantity for first operation; NULL for all others) |
| TotalReceived | DECIMAL(28,10) | NULL |
| WipContentClass | SMALLINT | 1 (Good) |

Note: WIP_CONTENT_DETAIL does not carry a LotNo reference.

### DISPOSITION (columns populated at download time)

| Column | Type | Value at download |
|--------|------|-------------------|
| Facility | NVARCHAR(40) | WIP_ORDER.ReleasedFacility |
| Disposition | NVARCHAR(40) | WIP_ORDER.WipOrderNo concatenated with INSPECTION_PLAN.InspectionPlan |
| DispositionType | Smallint | 14 (Disposition created from Inspection Plan) |
| DispositionClassID | Int | 3 (Inspection Against WIP Order) |
| ProductID | Int | WIP_ORDER.ProductID |
| Status | Int | 9 (New); updated to 13 (Cancelled) on order cancellation |
| WipOrderNo | NVARCHAR(40) | WIP_ORDER.WipOrderNo |
| WipOrderType | Smallint | 1 (Production Order) |
| InspectionPlanID | Int | INSPECTION_PLAN.ID |

### DISPOSITION_LINE (columns populated at download time)

| Column | Type | Value at download |
|--------|------|-------------------|
| Facility | NVARCHAR(40) | WIP_ORDER.ReleasedFacility |
| Disposition | NVARCHAR(40) | FK to parent DISPOSITION.Disposition |
| LineSequenceNo | Smallint | INSPECTION_LINE.SequenceNo |
| ProductID | Int | WIP_ORDER.ProductID |
| Status | Int | 9 (New); updated to 13 (Cancelled) on order cancellation |
| WipOrderNo | NVARCHAR(40) | WIP_OPERATION.WipOrderNo |
| WipOrderType | Smallint | WIP_OPERATION.WipOrderType |
| WipOprSequenceNo | NVARCHAR(20) | WIP_OPERATION.OprSequenceNo |
| WorkCenter | NVARCHAR(40) | WIP_OPERATION.WorkCenter |

### DISPOSITION_TEST (columns populated at download time)

| Column | Type | Value at download |
|--------|------|-------------------|
| SequenceNo | Int | INSPECTION_CHARACTERISTIC.SequenceNo |
| Facility | NVARCHAR(40) | WIP_ORDER.ReleasedFacility |
| Disposition | NVARCHAR(40) | FK to DISPOSITION_LINE.Disposition |
| LineSequenceNo | Smallint | FK to DISPOSITION_LINE.LineSequenceNo |
| Characteristic | NVARCHAR(40) | CHARACTERISTIC_REVISION.Characteristic |
| CharacteristicRevision | NVARCHAR(40) | CHARACTERISTIC_REVISION.Revision |
| Status | NVARCHAR(40) | 9 (New); updated to 13 (Cancelled) on order cancellation |
| WipOrderType | Smallint | WIP_OPERATION.WipOrderType |
| WipOprSequenceNo | NVARCHAR(20) | WIP_OPERATION.OprSequenceNo |
| WorkCenter | NVARCHAR(40) | WIP_OPERATION.WorkCenter |
| UomCode | NVARCHAR | INSPECTION_CHARACTERISTIC.UomCode |
| UpperSpecificationLimit | DECIMAL(28,10) | CHARACTERISTIC_REVISION.UpperSpecificationLimit |
| LowerSpecificationLimit | DECIMAL(28,10) | CHARACTERISTIC_REVISION.LowerSpecificationLimit |
| UpperControlLimit | DECIMAL(28,10) | CHARACTERISTIC_REVISION.UpperControlLimit |
| LowerControlLimit | DECIMAL(28,10) | CHARACTERISTIC_REVISION.LowerControlLimit |
| Required | bit | CHARACTERISTIC_REVISION.Required |
| ReadingValidation | bit | CHARACTERISTIC_REVISION.ReadingValidation |
| RecordingType | bit | CHARACTERISTIC_REVISION.RecordingType |
| LowerCoherenceLimit | DECIMAL(28,10) | CHARACTERISTIC_REVISION.LowerCoherenceLimit |
| UpperCoherenceLimit | DECIMAL(28,10) | CHARACTERISTIC_REVISION.UpperCoherenceLimit |
| TargetValue | DECIMAL(28,10) | CHARACTERISTIC_REVISION.TargetValue |

---

## C.3 Open Points

| ID | Question | Responsible | Status |
|----|----------|-------------|--------|
| OP-01 | WIP_ORDER.WorkOrderStatus and WIP_OPERATION.OperationStatus integer values | Tofifi | RESOLVED -- WIP_ORDER: New=1, Started=2, Completed=3, Held=4, Cancelled=5. WIP_OPERATION: New=1, Arriving=2, Waiting=3, Started=4, Completed=5, Cancelled=6, Closed=7. |
| OP-02 | DISPOSITION.Status and DISPOSITION_LINE.Status integer values | Tofifi | RESOLVED -- Status = 9 (New) at creation; Status = 13 (Cancelled) on cancellation. Full platform lookup (DISPOSITION_STATUS / DISPOSITION_LINE_STATUS): 1=Not Started, 2=Sampling in Progress, 3=Sampling Complete, 4=Testing in Progress, 5=Testing Complete, 6=MRB in Progress, 7=Pass, 8=Fail, 9=New, 10=Released, 11=Started, 12=Skipped, 13=Cancelled, 14=Completed, 15=Evaluated. DispositionType = 14. DispositionClassID = 3. |
| OP-03 | Process Parameter mechanism -- INSPECTION_DETERMINATION by Facility + ProductID confirmed. | Tofifi | RESOLVED |
| OP-04 | Reference document version for Process Plan configuration documentation. | Solution Architect | RESOLVED -- Generic Apriso configuration guide confirmed: Andea -- Process Management -- Configuration Guide v1.00 (A.7 Ref 3). BMA-specific constraints (Type = Discrete Production, base quantity scaling, operation-level components only, Standard Run Hours, Work Centre requirement, Process Parameters via Inspection Plans) are embedded directly in A.5 and A.2. |
| OP-05 | DISPOSITION_TEST created at download time? | Solution Architect | RESOLVED -- YES. |
| OP-06 | INSPECTION_DETERMINATION lookup key: ProductID confirmed. | Solution Architect | RESOLVED -- YES. |
| OP-07 | WIP_CONTENT and WIP_CONTENT_DETAIL created at download time? | Solution Architect | RESOLVED -- YES, both. QuantityAllocated set on first operation (PreviousSequenceNo = "FIRST") only. |
| OP-08 | WIP_CONTENT_DETAIL column set at download time. Does it reference the LotNo? | Tofifi | RESOLVED -- Full column set per DDS v0.1: WipContentID (FK to WIP_CONTENT), ProductID (= WIP_ORDER.ProductID), UomCode (= PRODUCT.DefaultUomCode), QuantityAllocated (order quantity for first operation; NULL for others), TotalReceived (= NULL), WipContentClass (= 1 Good). No LotNo reference. WIP_CONTENT.WipContentClass = NULL at download time (unused per DDS v0.1). Documented in C.2. |
| OP-09 | WI sourcing in Decoupled mode -- three-pass additive UNIT_USAGE approach. | Tofifi | RESOLVED -- Three-pass additive approach per DDS v0.1 PROC.30: (1) by Facility + WorkCenter per operation; (2) by Facility + ProductID for all operations; (3) by Facility + ProductID + WorkCenter per operation. All three passes additive. Applied in PROC.40.70. |
| OP-10 | WIP_OPERATION.PreviousSequenceNo value for the first and subsequent operations. | Tofifi | RESOLVED -- Per DDS v0.1 PROC.20: PreviousSequenceNo = "FIRST" if PreviousOperationSequenceNo from message = "FIRST"; otherwise NULL. PreviousSequenceNo does not store the predecessor's SequenceNo for non-first operations -- it is NULL. Applied in PROC.40.30. In Process Plan mode, handled by CreateWipOrder_v97 BC. NextSequenceNo not populated at download time (not mentioned in DDS v0.1). |
| OP-11 | COMPONENT deletion in Decoupled mode on order replacement. | Solution Architect | RESOLVED -- Delete COMPONENT only if it has no WIP_COMPONENT references in other Process Orders. Leave intact if shared. Logic applied in PROC.20.75. |
| OP-12 | WIP_OPERATION_SEQUENCE.WipContentClass and WIP_CONTENT_DETAIL.WipContentClass values at download time. | Tofifi | RESOLVED -- WIP_OPERATION_SEQUENCE: FIRST and END rows = NULL; NEXT and PREVIOUS rows on standard production path = 1 (Good). WIP_CONTENT_DETAIL: all download-time records = 1 (Good). Confirmed from WIP_CONTENT_CLASS platform lookup table (1=Good, 2=Failed, 3=Scrapped, 4=Alternative). Applied in PROC.40.40, PROC.40.60, PROC.30.10, A.2, C.1, C.2, and Glossary. |
| OP-13 | WIP_OPERATION_SEQUENCE.OprSequenceNo format in Decoupled mode. | Tofifi | RESOLVED -- In Decoupled mode, OprSequenceNo = plain SequenceNo from the message ({ProcessOrders/ProcessOrder/Operations/Operation/SequenceNo}), with no @{ProcessOperationID} suffix. ProcessID and ProcessOperationID are NULL in Decoupled mode. |

---

---

# GLOSSARY

| Term | Definition |
|------|------------|
| BMA | Batch Manufacturing Accelerator -- the Andea product this DDS belongs to. Used informally; full name used in formal deliverables. |
| Process Order | A production order released in ERP (e.g. SAP) instructing MES to manufacture a specified quantity of a product. |
| Explosion | The act of deriving the full production structure (operations, components, WIP content, work instructions, process parameters) from a Process Plan or from inbound ERP message data and attaching it to the Process Order in MES. |
| Process Plan | An MES-side template that defines the full production structure for a finished good. In BMA context, synonymous with Recipe. Type must be Discrete Production. Drives the Process Order explosion executed by the ERP.IN.01 interface at download time. |
| Base Quantity | The quantity of Finished Good for which the Process Plan is defined. All component quantities in the Process Plan are expressed relative to this base quantity. At explosion time MES calculates: Required Quantity = (Process Order Quantity / Base Plan Quantity) x Component Quantity. |
| ADET_ProductProcessPlan | An Advanced Determination configured in the Apriso Desktop client. Evaluated at download time in Process Plan mode with inputs Facility, ProductNo, and ProductRevision. Returns the ProcessID of the applicable active Process Plan for the ordered product at the given facility. Resolves only plans in Active status with Default Revision enabled. |
| Process Plan mode | Explosion mode where operations and BOM are derived from the MES Process Plan resolved by ADET_ProductProcessPlan. The full explosion is performed by CreateWipOrder_v97 BC with ExplodeOrder = True. Configured via ASP_BMA_EXPLOSION_MODE = ProcessPlan. |
| Decoupled mode | Explosion mode where operations, components (including COMPONENT record creation), and BOM are sent by ERP in the inbound message. MES does not consult a Process Plan. Work Instructions are sourced via three-pass additive UNIT_USAGE lookup. Configured via ASP_BMA_EXPLOSION_MODE = Decoupled. |
| WIP Batch | The MES lot created at Process Order download time. Its lot number is generated using the rule defined in ASP_BMA_LOT_NUMBER_RULE and stored in LOT_NO, linked to the order via WIP_ORDER_LOT. |
| SequenceType | The role of a WIP_OPERATION_SEQUENCE record in the routing graph. Values per DDS v0.1: FIRST (routing entry, no predecessor -- WipContentClass = NULL, Destination columns = NULL); NEXT (forward link to the next operation -- WipContentClass = 1 Good); PREVIOUS (backward link to the previous operation -- WipContentClass = 1 Good); END (routing exit, no successor -- WipContentClass = NULL, Destination columns = NULL). |
| WipContentClass | Lookup column used on WIP_OPERATION_SEQUENCE and WIP_CONTENT_DETAIL to indicate the type of production flow. Platform lookup values: 1 = Good, 2 = Failed, 3 = Scrapped, 4 = Alternative. In BMA ERP.IN.01: WIP_OPERATION_SEQUENCE uses NULL for FIRST/END rows and 1 (Good) for NEXT/PREVIOUS rows; WIP_CONTENT_DETAIL records created at download time use 1 (Good). |
| PreviousSequenceNo | Column on WIP_OPERATION. Set to "FIRST" for the first operation in the routing (where the message PreviousOperationSequenceNo = "FIRST"). Set to NULL for all other operations. Does not store the actual predecessor's SequenceNo. |
| SequencingGroup | An integer column on WIP_OPERATION_SEQUENCE that groups parallel operations within the same routing branch. NULL for sequential operations; integer starting from 1 for parallel operations. |
| Three-pass WI sourcing | The UNIT_USAGE lookup mechanism used in Decoupled mode to assign Work Instructions. Pass 1: by Facility + WorkCenter (per operation). Pass 2: by Facility + ProductID (applies to all operations). Pass 3: by Facility + ProductID + WorkCenter (per operation). All three passes are additive -- all matching WIs from all passes are linked. |
| Work Instruction (WI) | A document or instruction linked to an operation in MES that guides the operator during execution. |
| Work Instruction Usage Context | An Apriso Desktop client configuration that links a WI revision to a scoping context (Work Centre, Product, Facility, etc.) for automatic WI assignment in Decoupled mode. Stored via UNIT_USAGE. |
| Process Parameter | A measurement or setup value associated with an operation. Stored as DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST records at download time, sourced from released Inspection Plans configured for the product and facility. In BMA, Process Parameters are NOT configured directly on the Process Plan -- they are managed through the Inspection Plan module. |
| Inspection Determination | An Apriso configuration record (INSPECTION_DETERMINATION) that links a product and facility to a set of quality tests via Inspection Plans. In BMA, looked up by Facility + ProductID (Status = 2 Released, ClassID = 2 Production). |
| Inspection Plan | An Apriso configuration record (INSPECTION_PLAN) containing INSPECTION_LINE records that define which quality tests apply at which Work Centres. One DISPOSITION is created per matching Inspection Plan at download time. |
| COMPONENT | Standard Apriso table holding base component definitions (ProductID, Quantity, IssueType, UsageType, UOMCode, Facility). In Process Plan mode, records pre-exist as part of the plan BOM. In Decoupled mode, records are created at download time from the inbound message component data and are deleted on order replacement only if they have no other WIP_COMPONENT references. |
| DISPOSITION | Apriso table holding one process parameter header record per matching Inspection Plan per Process Order. Created at download time. Named as WipOrderNo + InspectionPlan name. |
| DISPOSITION_LINE | Apriso table holding one line record per operation per INSPECTION_LINE matched by Work Centre. Created at download time under each DISPOSITION. |
| DISPOSITION_TEST | Apriso table holding one test record per INSPECTION_CHARACTERISTIC per DISPOSITION_LINE. Contains quality specification values (limits, target, recording type) copied from CHARACTERISTIC_REVISION at download time. |
| Backflush | A consumption type where a component is automatically issued to the order at operation completion, without a manual issue transaction. IssueType = 3 in COMPONENT_ISSUE_TYPE. Typically used for Bulk-Tracked components in BMA. |
| Auto-dispatch | The automatic creation of a WIP_REQ_RESOURCE record at Process Order download time, applied when the Work Centre assigned to an operation has exactly one Machine linked to it. If the Work Centre has zero or more than one Machine, no WIP_REQ_RESOURCE is created at download time -- the Supervisor assigns the machine on the Dispatching Board screen. |
| Lot-Tracked | Product tracking mode where each unit or batch is identified by a unique lot number stored in LOT_NO. Used for Finished Goods in BMA. |
| Bulk-Tracked | Product tracking mode where quantities are tracked without individual lot identification. Used for some components in BMA. |
| WipOrderType | An integer code identifying the type of WIP Order. BMA uses WipOrderType = 1 (Production Order) -- the standard Apriso platform value. |
