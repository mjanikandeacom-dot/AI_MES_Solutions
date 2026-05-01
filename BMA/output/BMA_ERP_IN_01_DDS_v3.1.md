---
project:      BMA
dds_title:    Process Order Download and Explosion
function_id:  ERP.IN.01
dds_type:     Interface
brief_ref:    BMA_ERP_IN_01_Canvas_v0.10.md
author:       Andea Solutions
---

# 1 File History

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2026-04-03 | 3.1 | Full regeneration from Canvas v0.2. All TEST step descriptions rewritten in Format B: lead sentence states what is read and from which source; each outcome is an If/Then sentence. Applies to TEST.10, TEST.14, TEST.41, TEST.42 in the action flow and all TEST steps in SUBP.10, SUBP.30, SUBP.52, SUBP.53, SUBP.54, SUBP.57, SUBP.60. | Andea Solutions |
| 2026-04-02 | 3.0 | Full regeneration from Canvas v0.1. Canvas Stage B corrected: error message tokens updated to {curly braces}, reject language standardised. SUBP.60 formally added. Closed OP notes removed from step descriptions. | Andea Solutions |
| 2026-04-02 | 2.3 | Error message notation updated throughout: {curly braces} replace [square brackets] for all dynamic tokens. | Andea Solutions |
| 2026-04-01 | 2.2 | SUBP.51 and SUBP.52 split into two-pass operation. PROC.57.30 removed — ERP informed via synchronous response only. | Andea Solutions |
| 2026-04-01 | 2.0 | Full re-generation from Canvas v0.1. TEST.52.05 added. | Andea Solutions |
| 2026-03-31 | 1.0 | Initial DDS generated from Canvas v0.1. | Andea Solutions |

# 2 Introduction

## 2.1 Description

Process Order Download and Explosion is the mechanism by which a Process Order created in ERP is received by MES and converted into an executable production structure. ERP posts a JSON message to a REST endpoint exposed by MES; one message may contain one or more Process Orders, each of which is processed independently.

On receipt of a New status message, MES validates the header fields and confirms that the Product, Facility, and Unit of Measure exist. It then creates or replaces the WIP_ORDER header, and explodes the order into WIP_OPERATION records with a routing graph in WIP_OPERATION_SEQUENCE, WIP_COMPONENT records for all BOM lines, WIP_OPERATION_WORK_INSTR links, DISPOSITION hierarchy records for process parameters, a WIP Batch lot number, and auto-dispatch WIP_REQ_RESOURCE records for single-machine Work Centres.

On receipt of a Cancelled status message, MES validates that no operation is in Started status, cancels the order and all non-completed operations, cancels all associated DISPOSITION and DISPOSITION_LINE records, and returns a success acknowledgement in the synchronous JSON response.

## 2.2 Prerequisites

- MES is connected to ERP via the REST integration layer and the ERP.IN.01 endpoint is deployed and reachable.
- Product master data is loaded in MES before any Process Order messages arrive. Finished Goods must have LotTrackingCode = 4. Component products must have LotTrackingCode = 4 or 0.
- Facilities are configured in MES and their codes match those used in ERP.
- Work Centres and their associated machines (Equipment) are configured in MES. Every Work Centre used in production must have at least one Machine linked to it.
- For Process Plan explosion mode: the BMA Process Plan module is deployed. Active Process Plans are defined for all products and revisions. All BOM components must be assigned to a specific operation (PROCESS_COMPONENT.ProcessOperationID IS NOT NULL). Order-level components are not valid in BMA.
- For Decoupled explosion mode: all Work Centre codes in the Operations array must exist in MES. Work Instructions must be configured via the Work Instruction Usage Contexts screen in the Apriso Desktop client (Section 3.3).
- All system parameters in Section 3.1 must be set before go-live.
- The Backflush consumption type must be added before go-live if Backflush components are used: navigate to Master Data > Lookups > COMPONENT_ISSUE_TYPE and add Type = 3, Description = Backflush.

## 2.3 Assumptions

- ERP is the master system for Process Order creation, change, and cancellation. MES does not create or cancel Process Orders independently.
- All products, facilities, and units of measure referenced in messages exist and are active in MES before messages arrive.
- Each Process Order in a multi-order message is processed independently. Failure of one order does not prevent processing of the others.
- The explosion mode (ProcessPlan vs Decoupled) is a per-Facility configuration set once at implementation. It does not vary per order or product within a deployment.
- In Process Plan mode, every BOM component is assigned to a specific operation (ProcessOperationID IS NOT NULL). Order-level components are not used.
- A Cancelled Process Order is terminal in MES. The same order number cannot be re-downloaded as New after cancellation.
- Cancellation is blocked only when at least one operation is in Started status. Completed operations do not block cancellation.
- When a Process Order is cancelled, all associated DISPOSITION and DISPOSITION_LINE records are also set to Cancelled status. No outbound ERP notification is sent; ERP is informed via the synchronous JSON response only.
- WIP_OPERATION_SEQUENCE records are always created in a separate pass after all WIP_OPERATION records for the order exist, to satisfy the FK constraint on DestinationOprSequenceNo.
- Process Orders are tracked to Operation level only. Step-level tracking is not used.
- Every Work Centre has at least one Machine (Equipment) linked to it.
- Finished Goods are always Lot-Tracked. Component products may be Lot-Tracked or Bulk-Tracked.

# 3 Configuration

## 3.1 System Parameters

| Parameter | Scope | Valid Values | Purpose |
|-----------|-------|--------------|---------|
| ASP_BMA_ERP_ENDPOINT_URL | Global | REST URL string | Inbound REST endpoint URL published to ERP. |
| ASP_BMA_ERP_AUTH_TYPE | Global | Basic / BearerToken / ApiKey | Authentication type for inbound REST requests. |
| ASP_BMA_ERP_AUTH_TOKEN | Global | Credential string (encrypted) | Authentication credential for the inbound endpoint. |
| ASP_BMA_EXPLOSION_MODE | Per-Facility | ProcessPlan / Decoupled | ProcessPlan: derive operations and BOM from the MES Process Plan. Decoupled: use the Operations array sent by ERP in the message. |
| ASP_BMA_LOT_NUMBER_RULE | Per-Facility | Apriso numbering rule name | Numbering rule for WIP Batch lot number generation at download time. |

## 3.2 Process Plan Configuration

Required only when ASP_BMA_EXPLOSION_MODE = ProcessPlan for at least one Facility. Active Process Plans must be defined in MES for all products and revisions that will be manufactured. All BOM components in every Process Plan must be assigned to a specific operation (PROCESS_COMPONENT.ProcessOperationID IS NOT NULL). Order-level BOM components are not a valid BMA configuration and are ignored during explosion. Refer to the Process Plan Deployment Documentation and the Process List screen in the Apriso web UI for setup steps.

## 3.3 Work Instruction Usage Contexts

Required only when ASP_BMA_EXPLOSION_MODE = Decoupled for at least one Facility and Work Instructions must be shown during execution. Each active WI revision is registered to a scoping context (Work Centre, Product, Facility, Department) via the UNIT_USAGE table, configured through the Work Instruction Usage Contexts screen in the Apriso Desktop client. Specificity rules at download time: Work Centre + Product beats Work Centre only, which beats Product only, which beats no filter.

# 4 Workflow

ERP triggers ERP.IN.01 by posting a JSON message to the MES REST endpoint. The message wraps one or more Process Orders in a ProcessOrders array; each is processed independently. For each New status order, MES validates the message, creates or replaces the WIP_ORDER header, and runs the explosion sequence: operations and routing, BOM components, Work Instruction links, process parameter records, WIP Batch lot number, and auto-dispatch for single-machine Work Centres. For each Cancelled status order, MES validates that no operations are running and cancels the order, its open operations, and its process parameter records. For every order in the message, MES returns an individual success or error result in the synchronous JSON response.

# 5 Interface Specification

## 5.1 Description

## 5.2 Communication Protocol

| Property | Value |
|----------|-------|
| Protocol | HTTPS REST |
| Method | POST |
| Content-Type | application/json |
| Authentication | Configured via ASP_BMA_ERP_AUTH_TYPE / ASP_BMA_ERP_AUTH_TOKEN (Basic, BearerToken, or ApiKey) |
| Endpoint | Configured via ASP_BMA_ERP_ENDPOINT_URL |
| Response | Synchronous JSON — one result object per Process Order in the request |

## 5.3 Error Handling

| Condition | Response Status | Message Text |
|-----------|-----------------|--------------|
| Required field missing | Error | "Required field {FieldName} is missing in the Process Order message." |
| Product not found | Error | "Product {Product} was not found in MES. Process order {OrderNo} was not processed." |
| Facility not found | Error | "Facility {Facility} was not found in MES. Process order {OrderNo} was not processed." |
| Unit of measure not found | Error | "Unit of measure {UomCode} was not found in MES. Process order {OrderNo} was not processed." |
| Process Order already started — update rejected | Error | "Process order {OrderNo} is currently in Started status in MES. Update was not processed." |
| Process Order already cancelled — re-download rejected | Error | "Process order {OrderNo} is already in Cancelled status in MES. Re-download was not processed." |
| Invalid Status value | Error | "Status value {Status} is not recognised by MES. Valid values are: New, Cancelled. Process order {OrderNo} was not processed." |
| No active Process Plan found (Process Plan mode) | Error | "No active Process Plan was found for product {Product} at facility {Facility}. Process order {OrderNo} was not processed." |
| Operations array missing or empty (Decoupled mode) | Error | "Operations array is missing or empty for process order {OrderNo}. Process order was not processed." |
| Work Centre not found (Decoupled mode) | Error | "Work centre {WorkCenter} was not found in MES. Process order {OrderNo} was not processed." |
| Cancellation — Process Order not found | Error | "Process order {OrderNo} was not found in MES. Cancellation was not processed." |
| Cancellation — Process Order already cancelled | Error | "Process order {OrderNo} is already in Cancelled status in MES. Cancellation was not processed." |
| Cancellation — running operations | Error | "Process order {OrderNo} has one or more operations in Started status in MES. Complete or put on hold all running operations before cancellation can be processed." |

## 5.4 Trigger Event

ERP.IN.01 is triggered when ERP posts a Process Order creation, update, or cancellation message to the MES REST endpoint. The message is processed synchronously; ERP waits for the response before continuing. A single message may contain one or more Process Orders wrapped in a ProcessOrders array, each processed independently.

## 5.5 Message Structure

| Path | Field | Description | Type | Required |
|------|-------|-------------|------|----------|
| Header | OrderNo | ERP process order number. | string(40) | Yes |
| Header | Status | Order lifecycle status. Valid values: New, Cancelled. | string(20) | Yes |
| Header | Product | Product code to be manufactured. | string(40) | Yes |
| Header | ProductRevision | Product revision. May be absent if not revision-tracked. | string(20) | No |
| Header | OrderQuantity | Planned production quantity. | decimal | Yes |
| Header | UomCode | Unit of measure for OrderQuantity. | string(10) | Yes |
| Header | Facility | Target facility code. | string(20) | Yes |
| Header | ScheduledStartDate | Planned start date and time. Format: YYYY-MM-DD HH:MM:SS. | datetime | No |
| Header | ScheduledCompletionDate | Planned end date and time. Format: YYYY-MM-DD HH:MM:SS. | datetime | No |
| Operations[].Operation | SequenceNo | Operation sequence number within the routing. | int | Yes (Decoupled) |
| Operations[].Operation | WorkCenter | Work Centre where this operation is executed. | string(40) | Yes (Decoupled) |
| Operations[].Operation | ScheduledStartDate | Planned start for this operation. | datetime | No |
| Operations[].Operation | ScheduledCompletionDate | Planned end for this operation. | datetime | No |
| Operations[].Operation | ScheduledDurationSeconds | Planned duration in seconds. | int | No |
| Operations[].Operation.PreviousOperations | PreviousOperationSequenceNo | Sequence number of the preceding operation, or FIRST for the first operation. | string | Yes (Decoupled) |
| Operations[].Operation.Components[].Component | Name | Component product code. | string(40) | Yes (Decoupled) |
| Operations[].Operation.Components[].Component | Revision | Component product revision. | string(20) | No |
| Operations[].Operation.Components[].Component | Quantity | Required component quantity for the full order. | decimal | Yes (Decoupled) |
| Operations[].Operation.Components[].Component | UomCode | Unit of measure for the component quantity. | string(10) | Yes (Decoupled) |
| Operations[].Operation.Components[].Component | ConsumptionType | How the component is consumed. Valid values: Direct, Backflush. | string(20) | Yes (Decoupled) |

## 5.6 Database Mapping

| External Path | External Field | DB Field | Notes |
|---------------|----------------|----------|-------|
| Header | OrderNo | WIP_ORDER.WipOrderNo | Direct map |
| Header | Product + ProductRevision | WIP_ORDER.ProductID | Resolved from PRODUCT via ProductNo + ProductRevision |
| Header | OrderQuantity | WIP_ORDER.OrderQuantity | Direct map |
| Header | UomCode | WIP_ORDER.UomCode | Direct map |
| Header | Facility | WIP_ORDER.ReleasedFacility | Direct map |
| Header | ScheduledStartDate | WIP_ORDER.ScheduledStartDate | May be NULL if absent |
| Header | ScheduledCompletionDate | WIP_ORDER.ScheduledCompletionDate | May be NULL if absent |
| Operations[].Operation | SequenceNo | WIP_OPERATION.OprSequenceNo | Decoupled mode only |
| Operations[].Operation | WorkCenter | WIP_OPERATION.WorkCenter | Decoupled mode only |
| Operations[].Operation | ScheduledStartDate | WIP_OPERATION.ScheduledStartDate | Decoupled mode; may be NULL |
| Operations[].Operation | ScheduledCompletionDate | WIP_OPERATION.ScheduledCompletionDate | Decoupled mode; may be NULL |
| Operations[].Operation | ScheduledDurationSeconds | WIP_OPERATION.ScheduledDurationSeconds | Decoupled mode; may be NULL |
| Components[].Component | Name + Revision | WIP_COMPONENT.ProductID | Resolved from PRODUCT; Decoupled mode |
| Components[].Component | Quantity | WIP_COMPONENT.RequiredQuantity | Decoupled mode; direct map |
| Components[].Component | UomCode | WIP_COMPONENT.UOMCode | Decoupled mode; direct map |
| Components[].Component | ConsumptionType | WIP_COMPONENT.IssueType | Direct = 1 (Consume); Backflush = 3 |

## 5.7 Message Example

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
            }
          ]
        }
      }
    ]
  }
}
```

## 5.8 Business Logic

| Step ID | Step Name | Step Type | Description | DM References |
|---------|-----------|-----------|-------------|---------------|
| TEST.10 | Validate Inbound Message | TEST | The system checks whether the inbound message passes the full two-step validation in SUBP.10: first that all mandatory header fields are present, then that the Product, Facility, and UomCode values each exist as active records in MES. If both checks pass: TEST.14. If either check fails: SUBP.10 returns the appropriate rejection error and PO processing stops. | |
| TEST.14 | Check ERP Status Value | TEST | The system reads the Status field from the inbound message Header to determine the processing path for this Process Order. If Status = "New": SUBP.30 (create or replace the Process Order). If Status = "Cancelled": SUBP.57 (cancel the Process Order). If Status is any other value: system returns error — "Status value {Status} is not recognised by MES. Valid values are: New, Cancelled. Process order {OrderNo} was not processed." PO processing stops. | |
| TEST.41 | Determine Explosion Mode | TEST | The system reads the value of system parameter ASP_BMA_EXPLOSION_MODE from SYSTEM_PARAMETER_VALUE for the Process Order's ReleasedFacility. This step is reached after SUBP.30 has successfully created the WIP_ORDER header. If the value is PROCESS_PLAN: TEST.42 (find the matching Process Plan). If the value is DECOUPLED: SUBP.52 (create operations from the ERP message Operations array). | SYSTEM_PARAMETER_VALUE |
| TEST.42 | Process Plan Found? | TEST | The system checks whether an active Process Plan exists in PRODUCT_PROCESS for the combination of the Process Order's ProductID and ReleasedFacility. A plan is considered active when its linked PROCESS record has RevisionStatusID = 1 with the latest EffectiveDate on or before today. A Facility-specific row (non-NULL Facility) takes precedence over a global row (Facility IS NULL). If a matching active plan is found: SUBP.51 (explode operations from the plan). If no matching active plan is found: system returns error — "No active Process Plan was found for product {Product} at facility {Facility}. Process order {OrderNo} was not processed." | PRODUCT_PROCESS, PROCESS |

# 6 Sub-Processes

## 6.1 SUBP.10 - Validate Inbound Message

**Description:** Performs the two-step inbound message validation: first checks all mandatory header fields are present, then checks that Product, Facility, and UomCode each exist in MES. Returns the appropriate rejection error if either check fails.

**Triggers:** TEST.10 — called on every inbound Process Order.

**Inputs:** Inbound message header fields.

**Outputs:** Validation pass (processing continues to TEST.14) or rejection with specific error message.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.10 | TEST.10.10 | Validate Required Fields | TEST | The system checks whether all six mandatory fields are present and non-blank in the inbound message Header: OrderNo, Product, OrderQuantity, UomCode, Facility, and Status. If all six fields are present: TEST.10.20. If any field is absent or blank: system returns error — "Required field {FieldName} is missing in the Process Order message." PO processing stops. | |
| SUBP.10 | TEST.10.20 | Validate Mandatory Master Data | TEST | The system checks whether the three master data values from the inbound message Header each exist as active records in MES: the product from Header.Product and Header.ProductRevision is looked up in the PRODUCT table; the facility from Header.Facility is looked up in the FACILITY table; the unit of measure from Header.UomCode is looked up in the UOM table. If all three are found: validation passes and the system returns to the main flow (TEST.14). If any one is not found: system returns the relevant per-field error (e.g. "Product {Product} was not found in MES. Process order {OrderNo} was not processed."). PO processing stops. | PRODUCT, FACILITY, UOM |

## 6.2 SUBP.20 - Delete Existing Process Order

**Description:** Deletes all child records of an existing WIP_ORDER in dependency order, then deletes the WIP_ORDER header. Called before re-creating a Process Order that exists but has not been started.

**Triggers:** SUBP.30 TEST.30.20 — PO exists and WIP_ORDER.WorkOrderStatus = 1 (New).

**Inputs:** WipOrderNo, WipOrderType.

**Outputs:** All WIP_ORDER child records deleted; WIP_ORDER header deleted.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.20 | PROC.20.10 | Delete DISPOSITION_TEST Records | PROC | The system deletes all DISPOSITION_TEST records linked via their parent DISPOSITION records to the WipOrderNo and WipOrderType. | DISPOSITION_TEST |
| SUBP.20 | PROC.20.20 | Delete DISPOSITION_LINE Records | PROC | The system deletes all DISPOSITION_LINE records linked via their parent DISPOSITION records to the WipOrderNo and WipOrderType. | DISPOSITION_LINE |
| SUBP.20 | PROC.20.30 | Delete DISPOSITION Records | PROC | The system deletes all DISPOSITION records where DISPOSITION.WipOrderNo matches the input WipOrderNo and DISPOSITION.WiporderType matches WipOrderType. | DISPOSITION |
| SUBP.20 | PROC.20.40 | Delete WIP_COMPONENT Records | PROC | The system deletes all WIP_COMPONENT records for the WipOrderNo and WipOrderType. | WIP_COMPONENT |
| SUBP.20 | PROC.20.50 | Delete WIP_OPERATION_WORK_INSTR Records | PROC | The system deletes all WIP_OPERATION_WORK_INSTR records for the WipOrderNo and WipOrderType. | WIP_OPERATION_WORK_INSTR |
| SUBP.20 | PROC.20.60 | Delete WIP_ORDER_LOT Records | PROC | The system deletes all WIP_ORDER_LOT records for the WipOrderNo and WipOrderType. | WIP_ORDER_LOT |
| SUBP.20 | PROC.20.70 | Delete WIP_REQ_RESOURCE Records | PROC | The system deletes all WIP_REQ_RESOURCE records for the WipOrderNo and WipOrderType. | WIP_REQ_RESOURCE |
| SUBP.20 | PROC.20.75 | Delete WIP_OPERATION_SEQUENCE Records | PROC | The system deletes all WIP_OPERATION_SEQUENCE records for the WipOrderNo and WipOrderType. This step must run before PROC.20.80 to avoid FK violations. | WIP_OPERATION_SEQUENCE |
| SUBP.20 | PROC.20.80 | Delete WIP_OPERATION Records | PROC | The system deletes all WIP_OPERATION records for the WipOrderNo and WipOrderType. | WIP_OPERATION |
| SUBP.20 | PROC.20.90 | Delete WIP_ORDER Header | PROC | The system deletes the WIP_ORDER record for the WipOrderNo and WipOrderType. | WIP_ORDER |

## 6.3 SUBP.30 - Resolve Process Order (Create or Replace)

**Description:** Checks whether the Process Order already exists in MES and what its current status is, then either creates it directly (not found) or deletes and re-creates it (found but not started). Rejects if the order is already started or already cancelled. On success, creates the WIP_ORDER header and returns control to the main flow for explosion (TEST.41).

**Triggers:** TEST.14 Status = NEW branch.

**Inputs:** Inbound message header fields.

**Outputs:** WIP_ORDER header created with WorkOrderStatus = 1 (New); or rejection error.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.30 | TEST.30.10 | PO Exists? | TEST | The system checks whether a WIP_ORDER record already exists in MES by looking up WIP_ORDER using the order number received in the inbound message Header.OrderNo. If no matching WIP_ORDER is found: PROC.30.10 (create the Process Order directly). If a matching WIP_ORDER is found: TEST.30.20 (check its current status). | WIP_ORDER |
| SUBP.30 | TEST.30.20 | PO Status Check | TEST | The system reads WIP_ORDER.WorkOrderStatus for the existing Process Order identified in TEST.30.10. If WorkOrderStatus = 5 (Cancelled): system returns error — "Process order {OrderNo} is already in Cancelled status in MES. Re-download was not processed." PO processing stops. If WorkOrderStatus >= 2 and not 5 (Started or above, excluding Cancelled): system returns error — "Process order {OrderNo} is currently in Started status in MES. Update was not processed." PO processing stops. If WorkOrderStatus = 1 (New, not yet started): SUBP.20 (delete the existing record), then PROC.30.10 (re-create it). | WIP_ORDER |
| SUBP.30 | PROC.30.10 | Create WIP_ORDER | PROC | The system creates a new WIP_ORDER record. Set WIP_ORDER.WipOrderNo from message Header.OrderNo. Set WIP_ORDER.WipOrderType = 1 (Process Order). Resolve WIP_ORDER.ProductID from message Header.Product + Header.ProductRevision against PRODUCT. Set WIP_ORDER.OrderQuantity, WIP_ORDER.UomCode, WIP_ORDER.ReleasedFacility, WIP_ORDER.ScheduledStartDate, WIP_ORDER.ScheduledCompletionDate from message Header fields (ScheduledStartDate and ScheduledCompletionDate may be NULL if absent). Set WIP_ORDER.WorkOrderStatus = 1 (New). | WIP_ORDER |

## 6.4 SUBP.51 - Explode Operations - Process Plan Path

**Description:** Creates WIP_OPERATION and WIP_OPERATION_SEQUENCE records from the active Process Plan routing. Two-pass: WIP_OPERATION records are created first (PROC.51.20), then WIP_OPERATION_SEQUENCE records (PROC.51.30) once all operations exist, as required by the FK constraint on DestinationOprSequenceNo.

**Triggers:** TEST.42 FOUND branch (Process Plan mode).

**Inputs:** WipOrderNo, WipOrderType, ProcessID resolved by TEST.42.

**Outputs:** WIP_OPERATION records; WIP_OPERATION_SEQUENCE records.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.51 | PROC.51.10 | Read Process Plan Operations and Routing | PROC | The system reads all PROCESS_OPERATION records for the ProcessID, ordered by OprSequenceNo. It also reads all PROCESS_SEQUENCE records for the ProcessID to obtain the routing graph. | PROCESS_OPERATION, PROCESS_SEQUENCE |
| SUBP.51 | PROC.51.20 | Create WIP_OPERATION Records | PROC | For each PROCESS_OPERATION record, the system creates one WIP_OPERATION. Set WIP_OPERATION.WipOrderNo, WIP_OPERATION.WipOrderType, WIP_OPERATION.OprSequenceNo, WIP_OPERATION.WorkCenter, WIP_OPERATION.ProcessID, WIP_OPERATION.ProcessOperationID from the plan record. Set WIP_OPERATION.ScheduledStartDate and WIP_OPERATION.ScheduledCompletionDate: use ERP message operation-level dates if provided; otherwise calculate from PROCESS_OPERATION.SetupHours + RuntimeHours anchored to WIP_ORDER.ScheduledStartDate; otherwise default to WIP_ORDER.ScheduledStartDate and WIP_ORDER.ScheduledCompletionDate. Set WIP_OPERATION.OperationStatus = 1 (New). All WIP_OPERATION records for this order must be fully inserted before PROC.51.30 runs. | WIP_OPERATION, PROCESS_OPERATION |
| SUBP.51 | PROC.51.30 | Create WIP_OPERATION_SEQUENCE Records | PROC | For each PROCESS_SEQUENCE record for the ProcessID, the system creates one WIP_OPERATION_SEQUENCE record. Set WIP_OPERATION_SEQUENCE.WipOrderNo, WIP_OPERATION_SEQUENCE.WipOrderType, WIP_OPERATION_SEQUENCE.OprSequenceNo, WIP_OPERATION_SEQUENCE.SequenceType (FIRST / NEXT / END), WIP_OPERATION_SEQUENCE.DestinationWipOrderNo, WIP_OPERATION_SEQUENCE.DestinationWipOrderType, and WIP_OPERATION_SEQUENCE.DestinationOprSequenceNo from the plan routing graph. This step must run after PROC.51.20 — all destination OprSequenceNo values must already exist in WIP_OPERATION to satisfy the FK constraint. | PROCESS_SEQUENCE, WIP_OPERATION_SEQUENCE |

## 6.5 SUBP.52 - Explode Operations - Decoupled Path

**Description:** Creates WIP_OPERATION and WIP_OPERATION_SEQUENCE records from the Operations array in the ERP message. Validates the array before processing. Two-pass: WIP_OPERATION records are created first (PROC.52.10), then WIP_OPERATION_SEQUENCE records (PROC.52.20) once all operations exist.

**Triggers:** TEST.41 DECOUPLED branch.

**Inputs:** WipOrderNo, WipOrderType, Operations array from ERP message.

**Outputs:** WIP_OPERATION records; WIP_OPERATION_SEQUENCE records.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.52 | TEST.52.05 | Validate Operations Array Present and Non-Empty | TEST | The system checks whether the Operations array is present in the inbound message and contains at least one Operation object. This step applies only in Decoupled explosion mode. If the Operations array is present and contains at least one Operation: TEST.52.10. If the Operations array is absent from the message or contains no Operation objects: system returns error — "Operations array is missing or empty for process order {OrderNo}. Process order was not processed." PO processing stops. | |
| SUBP.52 | TEST.52.10 | Validate Operations Array — Required Fields | TEST | The system checks whether each Operation object in the inbound message Operations array contains the required fields SequenceNo and WorkCenter, both present and non-blank. If all Operation objects have both required fields: TEST.52.20. If any Operation object is missing SequenceNo or WorkCenter: system returns error — "Required field {FieldName} is missing in the Process Order message." PO processing stops. | |
| SUBP.52 | TEST.52.20 | Validate Work Centre Exists | TEST | The system checks whether each WorkCenter value in the inbound message Operations array exists as an active Work Centre record in MES, by looking up each value in the WORK_CENTER table. If all Work Centre values are found: PROC.52.10. If any Work Centre value is not found in WORK_CENTER: system returns error — "Work centre {WorkCenter} was not found in MES. Process order {OrderNo} was not processed." PO processing stops. | WORK_CENTER |
| SUBP.52 | PROC.52.10 | Create WIP_OPERATION Records | PROC | For each Operation in the array, the system creates one WIP_OPERATION. Set WIP_OPERATION.OprSequenceNo, WIP_OPERATION.WorkCenter from message. Set WIP_OPERATION.ScheduledStartDate, WIP_OPERATION.ScheduledCompletionDate, WIP_OPERATION.ScheduledDurationSeconds from message operation fields (may be NULL if absent). Set WIP_OPERATION.OperationStatus = 1 (New). All WIP_OPERATION records for this order must be fully inserted before PROC.52.20 runs. | WIP_OPERATION |
| SUBP.52 | PROC.52.20 | Create WIP_OPERATION_SEQUENCE Records | PROC | For each predecessor/successor pair derived from the PreviousOperationSequenceNo values in the Operations array, the system creates one WIP_OPERATION_SEQUENCE record. Set WIP_OPERATION_SEQUENCE.WipOrderNo, WIP_OPERATION_SEQUENCE.WipOrderType, WIP_OPERATION_SEQUENCE.OprSequenceNo, WIP_OPERATION_SEQUENCE.SequenceType (FIRST / NEXT / END), WIP_OPERATION_SEQUENCE.DestinationWipOrderNo, WIP_OPERATION_SEQUENCE.DestinationWipOrderType, and WIP_OPERATION_SEQUENCE.DestinationOprSequenceNo. PreviousOperationSequenceNo = FIRST is stored as NULL predecessor. This step must run after PROC.52.10. | WIP_OPERATION_SEQUENCE |

## 6.6 SUBP.53 - Explode Components

**Description:** Creates WIP_COMPONENT records for all WIP_OPERATION records. Behaviour differs by explosion mode.

**Triggers:** SUBP.51 after PROC.51.20 completes; SUBP.52 after PROC.52.10 completes.

**Inputs:** WipOrderNo, WipOrderType, ProcessID and OrderQuantity (Process Plan mode) or Components array (Decoupled mode).

**Outputs:** WIP_COMPONENT records.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.53 | TEST.53.10 | Determine Component Source | TEST | The system reads the explosion mode for the Process Order's ReleasedFacility from SYSTEM_PARAMETER_VALUE (parameter ASP_BMA_EXPLOSION_MODE), as already evaluated at TEST.41. If the mode is PROCESS_PLAN: PROC.53.20 (create component records from the Process Plan BOM). If the mode is DECOUPLED: PROC.53.30 (create component records from the ERP message Operations array). | SYSTEM_PARAMETER_VALUE |
| SUBP.53 | PROC.53.20 | Create WIP_COMPONENT Records (Process Plan) | PROC | The system reads PROCESS_COMPONENT records for the ProcessID where ProcessOperationID IS NOT NULL. Order-level components (ProcessOperationID IS NULL) are not a valid BMA configuration and are skipped. For each component, the system joins to COMPONENT to obtain Quantity, UomCode, IssueType, and UsageType. Required quantity calculation: if COMPONENT.UsageType = 5 (Constant), WIP_COMPONENT.RequiredQuantity = COMPONENT.Quantity (fixed, no scaling); for all other UsageTypes, WIP_COMPONENT.RequiredQuantity = WIP_ORDER.OrderQuantity x COMPONENT.Quantity. The system creates one WIP_COMPONENT per component, linked to the OprSequenceNo of its parent PROCESS_OPERATION. | PROCESS_COMPONENT, COMPONENT, WIP_COMPONENT |
| SUBP.53 | PROC.53.30 | Create WIP_COMPONENT Records (Decoupled) | PROC | For each Component object in the Operations array, the system creates one WIP_COMPONENT. Set WIP_COMPONENT.ProductID by resolving Component.Name against PRODUCT. Set WIP_COMPONENT.RequiredQuantity from message Component.Quantity (direct map). Set WIP_COMPONENT.UOMCode from message Component.UomCode. Set WIP_COMPONENT.IssueType: ConsumptionType = Direct maps to IssueType = 1 (Consume); ConsumptionType = Backflush maps to IssueType = 3. | WIP_COMPONENT |

## 6.7 SUBP.54 - Link Work Instructions

**Description:** Creates WIP_OPERATION_WORK_INSTR records for each operation. Source differs by explosion mode.

**Triggers:** SUBP.51 after PROC.51.20 completes; SUBP.52 after PROC.52.10 completes.

**Inputs:** WipOrderNo, WipOrderType, ProcessOperationID per operation (Process Plan mode) or WorkCenter + ProductID (Decoupled mode).

**Outputs:** WIP_OPERATION_WORK_INSTR records (none created if no WIs are configured for an operation — not an error).

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.54 | TEST.54.10 | Determine WI Source | TEST | The system reads the explosion mode for the Process Order's ReleasedFacility from SYSTEM_PARAMETER_VALUE (parameter ASP_BMA_EXPLOSION_MODE), as already evaluated at TEST.41. If the mode is PROCESS_PLAN: PROC.54.20 (link Work Instructions from the Process Plan operation definitions). If the mode is DECOUPLED: PROC.54.30 (link Work Instructions by querying UNIT_USAGE for the operation's Work Centre and Product). | SYSTEM_PARAMETER_VALUE |
| SUBP.54 | PROC.54.20 | Link Work Instructions (Process Plan) | PROC | For each WIP_OPERATION, the system reads PROCESS_OPERATION_WORK_INSTR records for the ProcessOperationID. For each WI found, the system creates one WIP_OPERATION_WORK_INSTR record. Set WIP_OPERATION_WORK_INSTR.WorkInstructionRevisionID and WIP_OPERATION_WORK_INSTR.Sequence. If no WI records exist for an operation, no records are created — this is not an error. | PROCESS_OPERATION_WORK_INSTR, WIP_OPERATION_WORK_INSTR |
| SUBP.54 | PROC.54.30 | Link Work Instructions (Decoupled) | PROC | For each WIP_OPERATION, the system reads UNIT_USAGE records joined to WORK_INSTR_REVISION via WORK_INSTR_REVISION.UnitID = UNIT_USAGE.UnitID. The system filters by WorkCenter = operation.WorkCenter and ProductID = order ProductID. Specificity rules: WorkCenter + Product beats WorkCenter-only, which beats Product-only, which beats no filter. For each active WORK_INSTR_REVISION (Status = Active, within EffectiveDateStart/EffectiveDateEnd): the system creates one WIP_OPERATION_WORK_INSTR record. If no matching context is found, no records are created — this is not an error. | UNIT_USAGE, WORK_INSTR_REVISION, WIP_OPERATION_WORK_INSTR |

## 6.8 SUBP.55 - Explode Process Parameters

**Description:** Creates DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST records for each operation using active Inspection Plans at the relevant Facility and Work Centre.

**Triggers:** SUBP.51 after PROC.51.20 completes; SUBP.52 after PROC.52.10 completes.

**Inputs:** WipOrderNo, WipOrderType, WorkCenter per operation, ProductID, Facility.

**Outputs:** DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST records.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.55 | PROC.55.10 | Read Active Inspection Plans | PROC | For each WIP_OPERATION, the system reads INSPECTION_DETERMINATION records for the operation's Facility and WorkCenter where INSPECTION_DETERMINATION.Status = 2 (Released), INSPECTION_DETERMINATION.EffectiveDate <= today, and INSPECTION_DETERMINATION.DiscontinueDate IS NULL or > today. The system matches ProductID-specific records first; if none found, falls back to records where ProductID IS NULL. If no Inspection Determination is found for an operation, no process parameter records are created — this is not an error. | INSPECTION_DETERMINATION |
| SUBP.55 | PROC.55.20 | Read Inspection Lines | PROC | For each matching INSPECTION_DETERMINATION, the system reads INSPECTION_LINE records filtered by WorkCenter. | INSPECTION_LINE |
| SUBP.55 | PROC.55.30 | Create DISPOSITION, DISPOSITION_LINE, and DISPOSITION_TEST Records | PROC | For each INSPECTION_LINE, the system reads INSPECTION_CHARACTERISTIC records. For each operation with a matching Inspection Determination: the system creates one DISPOSITION record (header, linked to WipOrderNo + OprSequenceNo). For each INSPECTION_LINE under the matched plan: the system creates one DISPOSITION_LINE record linked to DISPOSITION. For each INSPECTION_CHARACTERISTIC under that line: the system creates one DISPOSITION_TEST record. Set DISPOSITION_TEST.Characteristic, DISPOSITION_TEST.CharacteristicRevision, DISPOSITION_TEST.UpperSpecificationLimit, DISPOSITION_TEST.LowerSpecificationLimit, DISPOSITION_TEST.UomCode, DISPOSITION_TEST.RecordingType, and DISPOSITION_TEST.Required from INSPECTION_CHARACTERISTIC. | INSPECTION_CHARACTERISTIC, DISPOSITION, DISPOSITION_LINE, DISPOSITION_TEST |

## 6.9 SUBP.56 - Create WIP Batch

**Description:** Creates the WIP_ORDER_LOT primary lot record at download time using the configured numbering rule.

**Triggers:** After SUBP.53, SUBP.54, and SUBP.55 all complete.

**Inputs:** WipOrderNo, WipOrderType, OrderQuantity, ProductID, ReleasedFacility.

**Outputs:** WIP_ORDER_LOT record with PrimaryLotNo = 1.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.56 | PROC.56.10 | Generate Lot Number | PROC | The system reads ASP_BMA_LOT_NUMBER_RULE from SYSTEM_PARAMETER_VALUE for the ReleasedFacility (Facility-specific row; falls back to global if no per-Facility row exists). The system applies the named Apriso numbering rule to generate a unique LotNo for this Process Order. | SYSTEM_PARAMETER_VALUE |
| SUBP.56 | PROC.56.20 | Create WIP_ORDER_LOT | PROC | The system creates one WIP_ORDER_LOT record. Set WIP_ORDER_LOT.WipOrderNo, WIP_ORDER_LOT.WipOrderType from the current Process Order. Set WIP_ORDER_LOT.LotNo from PROC.56.10. Set WIP_ORDER_LOT.ProductID from WIP_ORDER.ProductID. Set WIP_ORDER_LOT.PrimaryLotNo = 1. Set WIP_ORDER_LOT.Quantity = WIP_ORDER.OrderQuantity. | WIP_ORDER_LOT |

## 6.10 SUBP.57 - Cancel Process Order

**Description:** Validates the Process Order exists and no operations are currently running, then cancels the order, all non-completed operations, and all associated process parameter records.

**Triggers:** TEST.14 Status = CANCELLED branch.

**Inputs:** WipOrderNo (from message), WipOrderType.

**Outputs:** WIP_ORDER.WorkOrderStatus = 5 (Cancelled); non-completed WIP_OPERATION.OperationStatus = 6 (Cancelled); DISPOSITION and DISPOSITION_LINE status set to Cancelled.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.57 | TEST.57.10 | PO Exists (Cancellation)? | TEST | The system checks whether a WIP_ORDER record exists in MES for the order number received in the inbound cancellation message Header.OrderNo. If no WIP_ORDER is found: system returns error — "Process order {OrderNo} was not found in MES. Cancellation was not processed." PO processing stops. If a WIP_ORDER is found with WIP_ORDER.WorkOrderStatus = 5 (Cancelled): system returns error — "Process order {OrderNo} is already in Cancelled status in MES. Cancellation was not processed." PO processing stops. If a WIP_ORDER is found and it is not Cancelled: TEST.57.20. | WIP_ORDER |
| SUBP.57 | TEST.57.20 | Running Operations Check | TEST | The system reads all WIP_OPERATION records for the Process Order being cancelled and checks whether any have WIP_OPERATION.OperationStatus = 4 (Started). If at least one WIP_OPERATION has OperationStatus = 4 (Started): system returns error — "Process order {OrderNo} has one or more operations in Started status in MES. Complete or put on hold all running operations before cancellation can be processed." PO processing stops. If no WIP_OPERATION has OperationStatus = 4 (Started): PROC.57.10. | WIP_OPERATION |
| SUBP.57 | PROC.57.10 | Cancel WIP_ORDER | PROC | The system sets WIP_ORDER.WorkOrderStatus = 5 (Cancelled) for the WipOrderNo and WipOrderType. | WIP_ORDER |
| SUBP.57 | PROC.57.20 | Cancel Non-Completed Operations | PROC | For all WIP_OPERATION records for the WipOrderNo where WIP_OPERATION.OperationStatus is not 5 (Completed): the system sets WIP_OPERATION.OperationStatus = 6 (Cancelled). Operations with OperationStatus = 5 (Completed) are left unchanged. | WIP_OPERATION |
| SUBP.57 | PROC.57.25 | Cancel Process Parameter Records | PROC | For all DISPOSITION records linked to the WipOrderNo and WipOrderType: the system sets DISPOSITION.Status to Cancelled. For all DISPOSITION_LINE records linked to those DISPOSITION records: the system sets DISPOSITION_LINE.Status to Cancelled. If no DISPOSITION records exist for the order, this step is a no-op. | DISPOSITION, DISPOSITION_LINE |

## 6.11 SUBP.60 - Auto-Dispatch Single-Machine Work Centres

**Description:** For each WIP_OPERATION created during explosion, evaluates the number of machines linked to the operation's Work Centre. If exactly one Machine (Equipment) is linked, creates a WIP_REQ_RESOURCE dispatch record automatically. If more than one Machine is linked, no dispatch record is created and the Supervisor assigns the machine manually via the Dispatching Board.

**Triggers:** Called after SUBP.56 completes, once per WIP_OPERATION.

**Inputs:** WipOrderNo, WipOrderType, OprSequenceNo per operation, WorkCenter per operation.

**Outputs:** WIP_REQ_RESOURCE record for each single-machine Work Centre operation.

### Steps

| SUBP ID | Step ID | Step Name | Step Type | Description | DM References |
|---------|---------|-----------|-----------|-------------|---------------|
| SUBP.60 | TEST.60.10 | Count Machines for Work Centre | TEST | The system counts the number of RESOURCE_ records where RESOURCE_.ResourceType = 6 (Equipment) and RESOURCE_.WorkCenter matches the current WIP_OPERATION's WorkCenter value. If exactly one machine is found (count = 1): PROC.60.20 (create auto-dispatch record for this operation). If more than one machine is found (count > 1): no dispatch record is created; the Supervisor assigns the machine manually via the Dispatching Board. Per BMA architecture assumption, count = 0 cannot occur. | RESOURCE_ |
| SUBP.60 | PROC.60.20 | Create Auto-Dispatch Record | PROC | The system creates one WIP_REQ_RESOURCE record. Set WIP_REQ_RESOURCE.WipOrderNo, WIP_REQ_RESOURCE.WipOrderType, WIP_REQ_RESOURCE.OprSequenceNo from the current operation. Set WIP_REQ_RESOURCE.ResourceType = 6 (Equipment). Set WIP_REQ_RESOURCE.ResourceName and WIP_REQ_RESOURCE.ResourceID from the single RESOURCE_ record identified in TEST.60.10. | WIP_REQ_RESOURCE |

# 7 Data Model

## 7.1 WIP_ORDER

Used for: Process Order header — created by PROC.30.10, deleted by SUBP.20, cancelled by PROC.57.10.

| Column | Type | Description |
|--------|------|-------------|
| WipOrderNo | nvarchar(40) | PK. ERP order number from message Header.OrderNo. |
| WipOrderType | smallint | PK. Always 1 for Process Orders. |
| ProductID | nvarchar(40) | Product being manufactured. Resolved from Product + ProductRevision. |
| OrderQuantity | decimal | Planned production quantity from message Header.OrderQuantity. |
| UomCode | nvarchar(10) | Unit of measure from message Header.UomCode. |
| ReleasedFacility | nvarchar(20) | Target facility from message Header.Facility. |
| ScheduledStartDate | datetime | From message Header.ScheduledStartDate; may be NULL. |
| ScheduledCompletionDate | datetime | From message Header.ScheduledCompletionDate; may be NULL. |
| WorkOrderStatus | int | 1 = New; 2 = Started threshold; 5 = Cancelled. |

## 7.2 WIP_OPERATION

Used for: Operations created during explosion; cancelled by PROC.57.20; checked in TEST.57.20.

| Column | Type | Description |
|--------|------|-------------|
| WipOrderNo | nvarchar(40) | PK + FK to WIP_ORDER. |
| WipOrderType | smallint | PK. |
| OprSequenceNo | nvarchar(20) | PK. Operation sequence number. |
| WorkCenter | nvarchar(40) | Work Centre name. |
| ProcessID | int | FK to PROCESS. Process Plan mode only; NULL in Decoupled mode. |
| ProcessOperationID | int | FK to PROCESS_OPERATION. Process Plan mode only; NULL in Decoupled mode. |
| ScheduledStartDate | datetime | From message or calculated from Process Plan durations or defaulted to WIP_ORDER dates. |
| ScheduledCompletionDate | datetime | Same derivation as ScheduledStartDate. |
| ScheduledDurationSeconds | int | From message (Decoupled) or derived from PROCESS_OPERATION.SetupHours + RuntimeHours. |
| OperationStatus | int | 1 = New; 4 = Started; 5 = Completed; 6 = Cancelled. Set to 1 on creation; set to 6 by PROC.57.20. |

## 7.3 WIP_COMPONENT

Used for: BOM component records created per operation during explosion; deleted by PROC.20.40.

| Column | Type | Description |
|--------|------|-------------|
| WipOrderNo | nvarchar(40) | PK + FK to WIP_ORDER. |
| WipOrderType | smallint | PK. |
| OprSequenceNo | nvarchar(20) | PK. Links to parent WIP_OPERATION. |
| ProductID | nvarchar(40) | Component product identifier. |
| RequiredQuantity | decimal | Calculated: UsageType = 5 (Constant) uses COMPONENT.Quantity fixed; all others use OrderQuantity x COMPONENT.Quantity. |
| UOMCode | nvarchar(10) | Unit of measure for the component. |
| IssueType | int | 1 = Consume (Direct); 3 = Backflush. |

## 7.4 WIP_ORDER_LOT

Used for: Primary WIP Batch lot record created at download time; deleted by PROC.20.60.

| Column | Type | Description |
|--------|------|-------------|
| WipOrderNo | nvarchar(40) | PK + FK to WIP_ORDER. |
| WipOrderType | smallint | PK. |
| LotNo | nvarchar(40) | PK. MES-generated lot number via ASP_BMA_LOT_NUMBER_RULE. |
| ProductID | nvarchar(40) | PK. Finished Good product identifier. |
| PrimaryLotNo | int | 1 = primary lot created at download; 0 = child lots created at execution time. |
| Quantity | decimal | Lot quantity; equals WIP_ORDER.OrderQuantity for primary lot. |

## 7.5 WIP_OPERATION_WORK_INSTR

Used for: Work Instruction links created per operation during explosion; deleted by PROC.20.50.

| Column | Type | Description |
|--------|------|-------------|
| WipOrderNo | nvarchar(40) | PK + FK to WIP_ORDER. |
| WipOrderType | int | PK. |
| OprSequenceNo | nvarchar(20) | PK. Links to parent WIP_OPERATION. |
| WorkInstructionRevisionID | int | FK to WORK_INSTR_REVISION. The specific WI revision to display. |
| Sequence | int | Display order when multiple WIs exist on one operation. |

## 7.6 WIP_REQ_RESOURCE

Used for: Auto-dispatch resource assignment created for single-machine Work Centres; deleted by PROC.20.70.

| Column | Type | Description |
|--------|------|-------------|
| WipOrderNo | nvarchar(40) | PK + FK to WIP_ORDER. |
| WipOrderType | smallint | PK. |
| OprSequenceNo | nvarchar(20) | PK. Links to parent WIP_OPERATION. |
| ResourceType | smallint | Always 6 (Equipment) for machine auto-dispatch. |
| ResourceName | nvarchar(80) | Name of the single machine linked to the Work Centre. |
| ResourceID | int | PK of the RESOURCE_ record for the machine. |

## 7.7 WIP_OPERATION_SEQUENCE

Used for: Runtime routing graph created by PROC.51.30 (Process Plan mode) and PROC.52.20 (Decoupled mode); deleted by PROC.20.75.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| WipOrderNo | nvarchar(40) | FK to WIP_ORDER. |
| WipOrderType | smallint | FK to WIP_ORDER. |
| OprSequenceNo | nvarchar(20) | The operation this sequence record belongs to. FK to WIP_OPERATION. |
| SequenceType | nvarchar(40) | FIRST / NEXT / END. |
| DestinationWipOrderNo | nvarchar(40) | WIP Order of next operation (equals WipOrderNo for intra-order routing). |
| DestinationWipOrderType | smallint | WIP Order type of the destination. |
| DestinationOprSequenceNo | nvarchar(20) | OprSequenceNo of the next operation. NULL for the final operation (END). |

## 7.8 PROCESS

Used for: Process Plan header — validated in TEST.42; ProcessID resolved here is passed to SUBP.51 and SUBP.53.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. Resolved ProcessID. |
| Process | nvarchar(40) | Process Plan name. |
| RevisionStatusID | int | Must equal 1 (Active) to be selected. |
| OwnerFacility | nvarchar(20) | Facility scope; NULL = global. |
| EffectiveDate | datetime | Latest EffectiveDate on or before today wins when multiple active plans exist. |
| DiscontinueDate | datetime | Must be NULL or in the future for the plan to be eligible. |

## 7.9 PRODUCT_PROCESS

Used for: Maps Product to active Process Plan; read in TEST.42.

| Column | Type | Description |
|--------|------|-------------|
| Facility | nvarchar(20) | Facility scope; NULL = global. Facility-specific row beats global row. |
| ProductID | nvarchar(40) | Product being manufactured. |
| ProcessID | int | FK to PROCESS. |

## 7.10 PROCESS_OPERATION

Used for: Operations in the Process Plan — read in PROC.51.10, used in PROC.51.20.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. Stored as WIP_OPERATION.ProcessOperationID. |
| ProcessID | int | FK to PROCESS. |
| OprSequenceNo | nvarchar(20) | Operation sequence within the plan. |
| WorkCenter | nvarchar(40) | Assigned Work Centre. |
| SetupHours | decimal | Used to calculate scheduled start date when not provided in message. |
| RuntimeHours | decimal | Used to calculate scheduled completion date when not provided in message. |

## 7.11 PROCESS_SEQUENCE

Used for: Plan-level routing graph — read in PROC.51.10 to derive the predecessor/successor chain for WIP_OPERATION_SEQUENCE creation.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| ProcessID | int | FK to PROCESS. |
| OprSequenceNo | nvarchar(20) | The operation this routing record belongs to. |
| SequenceType | nvarchar(40) | FIRST / NEXT / END. |
| DestinationOprSequenceNo | nvarchar(20) | The next operation in the plan routing. NULL for the last operation. |

## 7.12 PROCESS_COMPONENT

Used for: BOM lines in the Process Plan — read in PROC.53.20.

| Column | Type | Description |
|--------|------|-------------|
| ProcessID | int | FK to PROCESS. |
| ProcessOperationID | int | FK to PROCESS_OPERATION. Must be NOT NULL in BMA (order-level components are not supported). |
| ComponentID | int | FK to COMPONENT. |

## 7.13 COMPONENT

Used for: BOM component detail — read in PROC.53.20 for quantity, unit of measure, IssueType, and UsageType.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. Referenced as PROCESS_COMPONENT.ComponentID. |
| ProductID | nvarchar(40) | Component product identifier. |
| Quantity | decimal | Base quantity per plan base quantity. Scaled by OrderQuantity unless UsageType = 5. |
| UOMCode | nvarchar(10) | Unit of measure. |
| IssueType | int | 1 = Consume; 3 = Backflush. |
| UsageType | int | 5 = Constant (no scaling); all others scaled proportionally. |

## 7.14 PROCESS_OPERATION_WORK_INSTR

Used for: Work Instruction links on Process Plan operations — read in PROC.54.20.

| Column | Type | Description |
|--------|------|-------------|
| ProcessOperationID | int | PK + FK to PROCESS_OPERATION. |
| WorkInstructionRevisionID | int | PK. FK to WORK_INSTR_REVISION. |
| Sequence | int | Display order. |

## 7.15 INSPECTION_DETERMINATION

Used for: Determines which Inspection Plan applies per Facility + WorkCenter + ProductID — read in PROC.55.10.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| Facility | nvarchar(20) | Scoping facility. |
| WorkCenter | nvarchar(40) | Scoping Work Centre. |
| ProductID | nvarchar(40) | Scoping product; NULL = applies to all products at this Facility + WorkCenter. |
| Status | int | 2 = Released (active). Only Released records are used. |
| EffectiveDate | datetime | Must be <= today. |
| DiscontinueDate | datetime | Must be NULL or in the future. |

## 7.16 INSPECTION_LINE

Used for: Lines within an Inspection Plan — read in PROC.55.20, filtered by WorkCenter.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| InspectionPlanID | int | FK to INSPECTION_DETERMINATION. |
| SequenceNo | int | Line sequence. |
| WorkCenter | nvarchar(40) | Scoping Work Centre for this line. |

## 7.17 INSPECTION_CHARACTERISTIC

Used for: Characteristic specification per inspection line — read in PROC.55.30 to populate DISPOSITION_TEST.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| InspectionLineID | int | FK to INSPECTION_LINE. |
| TargetValue | decimal | Target value for variable characteristics. |
| UpperSpecificationLimit | decimal | USL. |
| LowerSpecificationLimit | decimal | LSL. |
| UomCode | nvarchar(10) | Unit of measure for the characteristic. |
| RecordingType | int | Controls how the result is recorded. |

## 7.18 DISPOSITION

Used for: Process parameter header record created per operation during explosion; cancelled by PROC.57.25; deleted by PROC.20.30.

| Column | Type | Description |
|--------|------|-------------|
| Facility | nvarchar(40) | PK. Facility that owns the Quality Inspection. |
| Disposition | nvarchar(40) | PK. MES-generated identifier unique within the Facility. |
| WipOrderNo | nvarchar(40) | The Process Order to which this Disposition belongs. |
| WiporderType | smallint | WIP Order type. Always 1 for Process Orders. |
| OprSequenceNo | nvarchar(20) | The WIP Operation to which this Disposition belongs. |
| Status | smallint | System status. Set to Cancelled by PROC.57.25. |
| InspectionPlanID | int | Link to the Inspection Plan on which this Disposition was based. |

## 7.19 DISPOSITION_LINE

Used for: Inspection line record per INSPECTION_LINE under the matched plan; cancelled by PROC.57.25; deleted by PROC.20.20.

| Column | Type | Description |
|--------|------|-------------|
| Facility | nvarchar(40) | PK + FK to DISPOSITION. |
| Disposition | nvarchar(40) | PK + FK to DISPOSITION. |
| LineSequenceNo | int | PK. Unique sequence within the Disposition. |
| Status | smallint | NOT NULL. Set to Cancelled by PROC.57.25. |
| OprSequenceNo | nvarchar(20) | WIP Operation reference. |
| WorkCenter | nvarchar(40) | Work Centre scoping this line. |

## 7.20 DISPOSITION_TEST

Used for: Individual parameter test record per INSPECTION_CHARACTERISTIC; deleted by PROC.20.10.

| Column | Type | Description |
|--------|------|-------------|
| ID | bigint | PK. |
| Facility | nvarchar(40) | FK to DISPOSITION. |
| Disposition | nvarchar(40) | FK to DISPOSITION. |
| LineSequenceNo | int | FK to DISPOSITION_LINE. |
| SequenceNo | int | Sequential number of the test within the Disposition Line. |
| Characteristic | nvarchar(40) | Characteristic name from INSPECTION_CHARACTERISTIC. |
| CharacteristicRevision | nvarchar(40) | Characteristic revision. |
| UpperSpecificationLimit | decimal(28,10) | USL from INSPECTION_CHARACTERISTIC. |
| LowerSpecificationLimit | decimal(28,10) | LSL from INSPECTION_CHARACTERISTIC. |
| UpperControlLimit | decimal(28,10) | UCL from INSPECTION_CHARACTERISTIC. |
| LowerControlLimit | decimal(28,10) | LCL from INSPECTION_CHARACTERISTIC. |
| UomCode | nvarchar(10) | Unit of measure for the test value. |
| RecordingType | smallint | Recording type from INSPECTION_CHARACTERISTIC. |
| Required | bit | NOT NULL. Mandatory or optional test. |
| Status | smallint | NOT NULL. System status. |

## 7.21 SYSTEM_PARAMETER_VALUE

Used for: Stores ASP_BMA_EXPLOSION_MODE and ASP_BMA_LOT_NUMBER_RULE; read at TEST.41, TEST.53.10, TEST.54.10, and PROC.56.10.

| Column | Type | Description |
|--------|------|-------------|
| ParameterName | nvarchar(100) | PK. Parameter identifier. |
| Value_ | nvarchar(200) | Parameter value. |
| Facility | nvarchar(20) | Facility scope; NULL = global. Facility-specific row used if present. |

## 7.22 PRODUCT

Used for: Validated in TEST.10.20 to confirm the product exists in MES.

| Column | Type | Description |
|--------|------|-------------|
| ProductID | nvarchar(40) | PK. Must exist before any Process Order for this product can be downloaded. |
| LotTrackingCode | int | 4 = Lot-Tracked; 0 = Bulk. Finished Goods always 4; Components may be 0 or 4. |

## 7.23 FACILITY

Used for: Validated in TEST.10.20 to confirm the facility exists in MES.

| Column | Type | Description |
|--------|------|-------------|
| Facility | nvarchar(20) | PK. Must match message Header.Facility. |

## 7.24 UOM

Used for: Validated in TEST.10.20 to confirm the unit of measure exists in MES.

| Column | Type | Description |
|--------|------|-------------|
| UOMCode | nvarchar(10) | PK. Must match message Header.UomCode. |

## 7.25 RESOURCE_

Used for: Machine count per Work Centre in TEST.60.10 and PROC.60.20 (auto-dispatch).

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. Stored as WIP_REQ_RESOURCE.ResourceID. |
| ResourceName | nvarchar(80) | Stored as WIP_REQ_RESOURCE.ResourceName. |
| ResourceType | smallint | 6 = Equipment. Only Equipment resources are counted for auto-dispatch. |
| WorkCenter | nvarchar(40) | Work Centre this machine belongs to. Used to count machines per Work Centre. |

## 7.26 WORK_CENTER

Used for: Work Centre existence validation in Decoupled mode (TEST.52.20).

| Column | Type | Description |
|--------|------|-------------|
| WorkCenter | nvarchar(40) | PK. Must match each Operation.WorkCenter value in the Decoupled Operations array. |

## 7.27 UNIT_USAGE

Used for: Work Instruction scoping context — queried in PROC.54.30 (Decoupled mode) to find active WI revisions for each operation by WorkCenter + ProductID.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| UnitID | int | Links to WORK_INSTR_REVISION.UnitID. Identifies the WI revision being scoped. |
| Facility | nvarchar(40) | Scoping facility; NULL = all facilities. |
| Department | nvarchar(40) | Scoping department; NULL = all. |
| WorkCenter | nvarchar(40) | Scoping Work Centre; NULL = all. |
| ProductNo | nvarchar(80) | Scoping product number; NULL = all products. |
| ProductID | int | FK to PRODUCT (internal integer key); NULL = all products. |

## 7.28 WORK_INSTR_REVISION

Used for: Active WI revision lookup in PROC.54.30 (Decoupled mode) — joined to UNIT_USAGE via UnitID.

| Column | Type | Description |
|--------|------|-------------|
| ID | int | PK. |
| WorkInstructionID | int | FK to WORK_INSTRUCTION. |
| Revision | nvarchar(40) | WI revision identifier. |
| Status | int | Only Active revisions are matched. |
| EffectiveDateStart | datetime | Start of validity period. |
| EffectiveDateEnd | datetime | End of validity period; NULL = no end date. |
| UnitID | int | Join key to UNIT_USAGE. |

# 8 Open Points

| ID | Open Point Description | Responsible | Due Date | Status |
|----|------------------------|-------------|----------|--------|

# 9 Glossary

| Term | Definition |
|------|------------|
| Batch Manufacturing Accelerator | Official name of this Andea MES accelerator solution. The abbreviation BMA is used informally in internal files and session shorthand but is not an officially registered trigram. Formal deliverables use the full name. |
| MES | Manufacturing Execution System. In this document, refers to DELMIA Apriso. |
| ERP | Enterprise Resource Planning system. The master system for Process Order creation, change, and cancellation. Communicates with MES via the REST interfaces described in this document. |
| Process Order | A manufacturing order originating in ERP that defines what product to make, in what quantity, and at which facility. MES receives Process Orders via ERP.IN.01 and converts them into an executable production structure. |
| Explosion | The act of converting a Process Order header into a full production structure: operations, routing, BOM components, Work Instructions, process parameters, and lot records. |
| Process Plan | An MES master data record that defines the standard routing, operations, BOM components, and Work Instructions for a product. Used as the source for explosion in Process Plan mode. |
| Process Plan Mode | Explosion mode where MES derives operations and BOM from an active Process Plan defined in MES. Configured per Facility via ASP_BMA_EXPLOSION_MODE = ProcessPlan. |
| Decoupled Mode | Explosion mode where ERP sends the full operation routing and BOM components in the inbound message. MES maps the received data to the standard production structure. Configured per Facility via ASP_BMA_EXPLOSION_MODE = Decoupled. |
| WIP | Work In Progress. Prefix used for MES runtime tables that hold production order execution data (e.g. WIP_ORDER, WIP_OPERATION). |
| Work Centre | A logical grouping of production resources (machines, people) in MES. Each WIP_OPERATION is assigned to one Work Centre. |
| Operation | A single step in the production routing. Represented in MES by a WIP_OPERATION record linked to a Work Centre. |
| SUBP | Sub-Process. A named, reusable block of logic within a DELMIA Apriso PROC that performs a discrete task. Referenced from the action flow by SUBP.XX identifiers. |
| PROC | In DELMIA Apriso, a Procedure is the server-side logic container. In this document, PROC.XX.YY identifiers refer to individual write or calculation steps within a sub-process. |
| TEST | In this document, TEST.XX identifiers denote decision steps in the action flow or sub-process that evaluate a condition and route to different outcomes. |

# 10 References

1. Andea - Detailed Design Template v0.5
2. Canvas: BMA_ERP_IN_01_Canvas_v0.10.md
3. Andea - Conceptual Design - Batch Manufacturing v1.1
4. Process Plan Deployment Documentation.docx
5. Batch Manufacturing Accelerator - DDS - INT - ERP Integration v1.0
