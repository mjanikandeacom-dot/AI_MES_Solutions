<!-- dds_to_md.py output | source: Batch Manufacturing Accelerator - DDS - PRD - Process Order Console - 0.2.docx | date: 2026-04-28 -->

> **[CONVERSION REMARKS]**
>
> - mammoth warning: An unrecognised element was ignored: w:fldSimple
> - mammoth warning: An unrecognised element was ignored: v:line
> - mammoth warning: Image of type image/x-emf is unlikely to display in web browsers
> - mammoth warning: An unrecognised element was ignored: {urn:schemas-microsoft-com:office:office}OLEObject
> - mammoth warning: Unrecognised run style: Title Char (Style ID: TitleChar)
> - mammoth warning: Unrecognised paragraph style: Subtitle (Style ID: Subtitle)
> - mammoth warning: Unrecognised paragraph style: TOC Heading Small (Style ID: TOCHeadingSmall)
> - mammoth warning: Unrecognised paragraph style: Body Text (Style ID: BodyText)
> - mammoth warning: Unrecognised paragraph style: TOC Heading (Style ID: TOCHeading)
> - mammoth warning: Unrecognised paragraph style: toc 1 (Style ID: TOC1)
> - mammoth warning: Unrecognised paragraph style: toc 2 (Style ID: TOC2)
> - mammoth warning: Unrecognised paragraph style: table of figures (Style ID: TableofFigures)
> - mammoth warning: Unrecognised paragraph style: Figure (Style ID: Figure)
> - mammoth warning: Unrecognised paragraph style: caption (Style ID: Caption)
> - mammoth warning: Unrecognised run style: Subtle Emphasis (Style ID: SubtleEmphasis)
> - mammoth warning: Unrecognised paragraph style: List Bullet (Style ID: ListBullet)
> - mammoth warning: Unrecognised paragraph style: Bullet list (Style ID: Bulletlist)
> - mammoth warning: Unrecognised paragraph style: Important Info (Style ID: ImportantInfo)
> - Embedded images detected in source document. mammoth cannot convert images -- they have been dropped. Review the original document for any diagrams or screenshots.
> - Merged table cells in the source document are flattened by mammoth. Verify complex tables (e.g. action flow, data model) against the original docx to ensure no data was lost.

---
    Batch Manufacturing Accelerator

Process Order Console

[IMAGE REMOVED]

*Document Version:*

*Last Modified:*

*0\.2*

*2026\-04\-28*

[IMAGE REMOVED]

Confidentiality Notice

The information in this document is confidential and it must not be disclosed to any person other than an employee or advisor of  and its affiliates\.  It may not be reproduced in whole, or in part, nor may any of the information contained therein be disclosed without the prior consent of Andea Solutions sp\. z o\.o\.

The contents of this document represent the views and opinions of Andea Solutions sp\. z o\.o\., and has not been independently verified to be comprehensive and complete\. No statement made of information given herein amounts to a commitment, representation or warranty by Andea Solutions sp\. z o\.o\.

Any form of reproduction, dissemination, copying, disclosure, modification, distribution and or publication of this material is strictly prohibited\.

	

	

File History

Date

Version

Description

Author

2026\-03\-06

0\.1

Initial version

Jacob Rapmund, Michał Słowikowski

2026\-04\-13

0\.2

Preparing workflow diagrams for sub processes

Magdalena Janik

Contents

[1	Introduction	5](#_Toc227756156)

[1\.1	Description	5](#_Toc227756157)

[1\.2	Prerequisites	5](#_Toc227756158)

[1\.3	Assumptions	5](#_Toc227756159)

[2	Configuration	6](#_Toc227756160)

[2\.1	Work Center Machine\(s\)	6](#_Toc227756161)

[2\.2	Employee Role	6](#_Toc227756162)

[2\.3	AD\_POC040\_TABS\_CFG	6](#_Toc227756163)

[2\.4	ASP\_LABOR\_TRACKING\_MODE	7](#_Toc227756164)

[2\.5	BATCH\_SPLITTING\_MODE	7](#_Toc227756165)

[3	Workflow	8](#_Toc227756166)

[3\.1	Screen POC010	8](#_Toc227756167)

[3\.2	Screen POC030	11](#_Toc227756168)

[3\.3	Screen POC040	17](#_Toc227756169)

[4	Sub\-Processes	19](#_Toc227756170)

[4\.1	SUBP\.05 \- Initialize POC010	19](#_Toc227756171)

[4\.2	SUBP\.06 \- Filter Work Centers for Selected Department	20](#_Toc227756172)

[4\.3	SUBP\.07 \- Initialize POC040	20](#_Toc227756173)

[4\.4	SUBP\.10 – Assign Machine	21](#_Toc227756174)

[4\.5	SUBP\.20 – Start Operation	23](#_Toc227756175)

[4\.6	SUBP\.30 – Hold Operation	25](#_Toc227756176)

[4\.7	SUBP\.40 – Resume Operation	26](#_Toc227756177)

[4\.8	SUBP\.50 \- Report Production	27](#_Toc227756178)

[4\.9	SUBP\.51 \- Validate Report Production	30](#_Toc227756179)

[4\.10	SUBP\.52 \- Record Production at Op N	32](#_Toc227756180)

[4\.11	SUBP\.53 \- Allocate Quantity to Op N\+1	33](#_Toc227756181)

[4\.12	SUBP\.54 \- Send ERP Outbound Messages	36](#_Toc227756182)

[4\.13	SUBP\.60 – Validate Labor Tracking	39](#_Toc227756183)

[4\.14	SUBP\.65 \- Labor Tracking Control	40](#_Toc227756184)

[4\.15	SUBP\.70 – Validate Order Operation Status	41](#_Toc227756185)

[4\.16	SUBP\.80 – Complete Operation	43](#_Toc227756186)

[5	Open Points	44](#_Toc227756187)

[6	References	45](#_Toc227756188)

Figures

[Figure 1 – Process Order Console High\-Level Screen Flow	8](#_Toc226106303)

[Figure 2 Screen Mockup – Example	9](#_Toc226106304)

[Figure 3 \- Department and Work Center Selection Screen Work Flow	11](#_Toc226106305)

[Figure 4 \- Process Operation List \(POC030\) Mockup	12](#_Toc226106306)

[Figure 5	20](#_Toc226106307)

[Figure 6	20](#_Toc226106308)

[Figure 7 \- Report Production Popup	25](#_Toc226106309)

Tables

[Table 1 POC010 Content Controls	10](#_Toc226106310)

[Table 4 Open Points	29](#_Toc226106311)

# <a id="_Toc227756156"></a>Introduction

## <a id="_Toc227756157"></a>Description

The Process Order Console is the primary operator\-facing screen suite in the Batch Manufacturing Accelerator\. It provides a structured navigation flow from Work Centre selection through to the execution of individual operations on a Process Order\. The console is launched as a single FlexPart entry point \(POC010\) from the operator menu\.

The console is designed to align modular architecture\. Each tab, header, and footer within the operator console is specified as an independent unit — with its own View, Operations, and Action Flows\. A tab such as Parameters, Work Instructions, or Setup does not belong to a single screen; it is a self\-contained design component that can be hosted by any screen that requires it\. This means the DDS for each tab specifies only the View and its attached Operations and Action Flows\. The screen or tab that hosts it — and how it is surfaced to the operator — is outside the scope of that tab's DDS and is specified separately in the hosting screen's DDS\.

All modules within the console conform to a common set of design principles: a standard set of External Variables \(WorkCenter, WipOrderNo, WipOrderType, OprSequenceNo, StepNo, EmployeeID\), a common data model, common CSS class names, and self\-contained Views, Operations, and Action Flows\.

## <a id="_Toc227756158"></a>Prerequisites

- Organizational master data is configured in MES: Facility, Department, Work Centre, and Machine \(Equipment\)\.
- Each Work Centre has at least one Machine linked with Equipment Type = Machine\.
- Users have a default Facility assigned to their Employee record\.
- Users have the MES\_Operator or MES\_Supervisor role assigned\.
- Process Orders have been downloaded from ERP and exploded in MES \(WIP\_OPERATION records exist with OperationStatus = 1 \(New\) or 4 \(Started\) \)
- WIP Content quantity is allocated to at least one operation before the Operator can access POC030\.
- WIP Batch Splitting configuration has been prepared at Facility level as a minimum\.
- If multiple machines exist at a Work Centre, the Supervisor has assigned the operation to a machine from the Supervisor Console before the Operator navigates to POC040\.

## <a id="_Toc227756159"></a>Assumptions

- The Operator's data visibility is restricted to their default Facility\. Operations and Process Orders from other Facilities are not visible\.
- Finished Goods are always Lot\-Tracked \(PRODUCT\.LotTrackingCode = 4\)\.
- All screens are implemented as FlexParts in Apriso and support multi\-language configuration\.
- The solution is used on desktop only\.
- Screens should support 1920x1080 resolution\.
- Operation tracking is at operation level only\. No step\-level tracking applies to these screens\.
- Labor Tracking is controlled at Facility level by "ASP\_LABOR\_TRACKING\_MODE"\. When DISABLED, no clock\-in is required for any execution action\.
- Genealogy records are created by the system when production is reported\. No Operator input is required for genealogy\.
- Process Orders have already been downloaded and exploded before the Operator accesses POC030\.
- One work center can have multiple machines\.
- WIP Batch Splitting configuration can be setup as Work Center level\. It will override Facility level configuration\.
- Dropdown elements support typeahead functionality\.

# <a id="_Toc227756160"></a>Configuration

## <a id="_Toc227756161"></a>Work Center Machine\(s\)

Solution requires each work center to have at least one Machine of type: 2 – Machine\. System allows for assigning multiple machines to one work center\. This configuration is done to support a scenario where work can be dispatched to multiple machines on one work center\.

An important note, Work center’s without any machine assigned will not show up on the list of selectable work centers in the screen \(POC010\)\.

### Configuration Steps/Instructions

- Configuration of the work center can be done through the Work Center M&M screen \(follow standard process for creating work centers\)\.
- Configuration of machines can be done through the Equipment M&M screen \(follow standard process for creating equipment\)\.
	- Equipment Type must be: 2 – Machine\.
	- On the general tab, set the Work Center to the one created in the previous step, effectively assigning this machine to that work center\.

## <a id="_Toc227756162"></a>Employee Role

In order to access the screen, operator should have the ‘MES\_Operator’ role assigned\. 

### Configuration Steps/Instructions

- Configurable through the Employee Maintenance M&M screen:
	- Chose desired employee and go to employee properties\.
	- Navigate to the Assignments tab\.
	- Select ‘Employee Roles’\.
	- Click the ‘Link’ Option\.
	- Find and select the ‘MES\_Operator’ role\.

## <a id="_Toc227756164"></a>ASP\_LABOR\_TRACKING\_MODE

ASP\_LABOR\_TRACKING\_MODE is a system parameter that determines whether or not the system should be tracking labor during process order execution\. This enables the Clock In/Clock Out functionality tracking work center labor hours\. When enabled, it requires that an operator must be clocked in before performing any work at a work center/machine \(such as starting/completing an operation, reporting production, etc\.\)\. If not configured \(or improperly configured\), it will default to mode: “DISABLED” – No Labor Tracking\.

### Configuration Steps/Instructions

- Configurable from the System Parameters and Lists M&M screen:
	- Open the System Parameter properties for ASP\_LABOR\_TRACKING\_MODE\.
	- Set it to one of the available modes\.
- Modes:
	- “DISABLED” – No Labor Tracking
	- “ENABLED” – Labor Tracking

## <a id="_Toc227756165"></a>BATCH\_SPLITTING\_MODE

BATCH\_SPLITTING\_MODE is a unit characteristic that can be found on a Facility or a Work Center\. The Work Center value takes precedence over the Facility if configured\. This determines how the batch is handled during production reporting on the Process Operation Execution screen \(POC040\)\. If not configured at any level, the system will default to mode: 1 – Report Full Production Only\.

### Configuration Steps/Instructions

- Configurable from the Facility M&M screen at the Facility level:
	- Select desired Facility\.
	- Go to Links > Unit Characteristics\. 
	- Add the BATCH\_SPLITTING\_MODE unit characteristic and set the value to one of the available modes\.
- Configurable from the Work Center M&M screen at the Work Center level:
	- Select desired Work Center\.
	- Go to Links > Unit Characteristics\. 
	- Add the BATCH\_SPLITTING\_MODE unit characteristic and set the value to one of the available modes\.
- Modes:
	- 1 – Report Full Production Only
	- 2 – Report Partial Production with Batch Splitting \(New Batch for content supplied to downstream stations\)
	- 3 – Report Partial Production with No Batch Splitting

# <a id="_Toc227756166"></a>Workflow

[IMAGE REMOVED]

<a id="_Toc226106303"></a>Figure 1 – Process Order Console High\-Level Screen Flow

## <a id="_Toc227756167"></a>Screen POC010

### Screen Description

This screen acts as the entry point into the Process Order Console for the operator\. It will initially display a set of Departments as buttons configured under the operator’s facility, and upon selection of the department, it will display a set up Work Centers as buttons configured under the Department\. An operator will then be able to select a Work Center and press a continue button to proceed to the Process Operation Selection screen \(POC030\)\.

### Flexpart Configuration

__FlexPart Configuration Item__

__Value__

__Alias__

POC010

__Screen Name__

Process Order Console

__Security Roles__

MES\_Operator, MES\_Supervisor

__External Parameters__

None

### Mockup

[IMAGE REMOVED]

<a id="_Toc226106304"></a>Figure 2 Screen Mockup – Example

#### Department Panel Content

Container for the department tiles\. 

If there exists a department that is assigned to the employee, this department should be the only one visible\. In any other case, all departments that belong to the employee’s facility are displayed\.

Tiles are wrapped around, and vertical scrolling should be applied on overflow\.

__Element__

__Type__

__Details__

__Department tile__

- Element Type: 
- Button
- Data Type: 
- char

Displays operator’s configured department or each active Department in the operator's facility\.

Employee’s assigned department is selected by default; If no department assigned, no default department is selected\.

- Data source:
- DEPARTMENT 🡪 EMPLOYEE\.Department
- Or DEPARTMENT 🡪 EMPLOYEE\.Facility if employee department not configured
- Display Format:
- Medium Translation for Department 
- Or DEPARTMENT\.Department if translation not available
- Behavior:
- Always enabled
- UI changes based on selection state
- Only one tile can be selected at a time
- Action triggers:
- On click – First, deselect all selected Work Center tiles\. Then, if the currently selected Department tile is equal to this clicked tile, clear the selected Department tile and show all Work Center tiles; else, set the currently selected Department tile to this clicked tile and filter Work Center tiles based on the newly selected Department tile\.

<a id="_Toc226106310"></a>Table 1 POC010 Content Controls

#### Work Center Panel Content

Container for the work center tiles\. 

If there exists any work center that is assigned to the employee, these work centers should be the only tiles visible\. In any other case, only work centers that belong to one of the visible department tiles should be accessible, and they should be filtered by the currently selected department tile\.

Contents are wrapped around, and vertical scrolling should be applied on overflow\.

__Element__

__Type__

__Details__

__Work Center tile__

- Element Type: 
- Button
- Data Type: 
- char

Displays operator’s configured work center\(s\) or each active work center in the operator's facility and accessible department\(s\)\.

If employee has exactly one work center assigned, this work center tile should be selected by default; else no default work center is selected\.

Only work centers with at least one machine are displayed\. Equipment type: 2 – Machine\.

- Data source:
- WORK\_CENTER 🡪 EMPLOYEE\_WORK\_CENTER
- Or WORK\_CENTER 🡪 EMPLOYEE\.Department if employee department configured
- Or WORK\_CENTER 🡪 EMPLOYEE\.Facility AND work center is available in one of the selectable Department tiles if above points are not configured
- Display Format:
- Medium Translation for Work Center 
- Or WORK\_CENTER\.WorkCenter if translation not available
- Behavior:
- Always enabled
- UI changes based on selection state
- Only one tile can be selected at a time
- Action triggers:
- On click – If the currently selected Work Center tile is equal to this clicked tile, clear the selected Work Center tile; else, set the currently selected Work Center tile to this clicked tile\.

#### Footer Content

__Element__

__Type__

__Details__

__Back__

- Element Type: 
- Button

- Display Format:
- ‘Back’
- Behavior:
- Always enabled
- Action triggers:
- On click – Navigates back

__Continue__

- Element Type: 
- Button

- Display Format:
- ‘Continue’
- Behavior:
- Enabled only when a Work Center tile is selected
- Action triggers:
- On click – Triggers TEST\.10 business logic and navigates to the Process Operation List screen \(POC030\)

### Screen Action Flow

[IMAGE REMOVED]

<a id="_Toc226106305"></a>Figure 3 \- Department and Work Center Selection Screen Workflow

#### TEST\.10 – Continue Validation

- Validate that a work center tile was selected\.
	- If validation fails, throw the following error: “ERROR\! Please select a work center\.”\.
- Validate that the work center exists for the current facility context\.
	- If validation fails, throw the following error: “ERROR\! Work center does not exist within the current Facility\.”\.
- Navigate to the Process Operation List screen \(POC030\)\.

## <a id="_Toc227756168"></a>Screen POC030

### External Outputs

- WipOrderNo
- WipOrderType
- OprSequenceNo \(optional\)
- StepSequenceNo \(optional\)

### Screen Description

This screen lists process operations for the given user’s facility based on the context information provided from the previous screen \(e\.g\. Process Order or Work Center\)\. It will contain detailed information about each operation such as the current status, total progress, scheduled start date, scheduled completion date, etc\. Upon selecting an order, a user may then continue to either an active or preview mode of the Process Order Execution console \(POC040\) where operation work can be done or specifics can be reviewed\.

### Mockup

[IMAGE REMOVED]

<a id="_Toc226106306"></a>Figure 4 \- Process Operation List \(POC030\) Mockup

#### Header

__Element__

__Type__

__Details__

__Work Center Description__

- Element Type:
- Label

- Display Format:
- Medium translation for Work Center 
- Or WORK\_CENTER\.WorkCenter if translation not available

__Machine__

- Element Type:
- Dropdown \(Typeahead\)
- Data Type:
- char

- Data source:
- RESOURCE\_\.WorkCenter 🡪 EQUIPMENT
- EquipmentType = 2 – Machine
- Display format:
- Medium Translation for Equipment 
- Or EQUIPMENT\.Equipment if translation not available
- Behavior:
- Always available
- Action triggers:
- On change – Triggers PROC\.10 and refreshes the grid with new Machine context\.

#### Process Operations Grid

The content in this grid changes based on the available context is information \(i\.e\. Process Order context or Work Center/Machine context\)\. In the case of a Process Order context \(and the correct role configured on the user\), this screen will open in supervisor mode with all operations for a process order displayed regardless of operation status\. Otherwise, this screen will open in standard mode and display all available operations that can be worked on at the selected work center\. 

- Standard mode will have the following filtering constraints that should be set on screen initialization:
	- WIP\_ORDER\.WorkOrderStatus = \(1 – New or 2 – Started\)
	- WIP\_OPERATION\.OperationStatus = \(1 – New or 4 – Started\)
	- WIP\_CONTENT\.AllocatedQuantity > 0
- Additionally, grid data should be filtered by:
	- Process Order Context \(if available\)
	- Work Center Context \(if available\)
	- Selected Machine

#### __Grid Content__

__Element__

__Type__

__Details__

__Order No__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data source:
- WIP\_ORDER\.WipOrderNo

__Operation No__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data Source:
- WIP\_OPERATION\.OprSequenceNo

__Work Center__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data Source:
- WIP\_OPERATION 🡪 WORK\_CENTER 🡪 TEXT\_TRANSLATION
- Display format:
- Medium translation for Work Center
- Or WORK\_CENTER\.WorkCenter if translation not available

__Machine__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data source:
- WIP\_REQ\_RESOURCE 🡪 RESOURCE\_ 🡪 EQUIPMENT 🡪 TEXT\_TRANSLATION
- Display format:
- Medium translation for Equipment
- Or EQUIPMENT\.Equipment if translation not available

__Product No__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data source:
- WIP\_ORDER 🡪 PRODUCT\.ProductNo

__Product Desc__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data source:
- WIP\_ORDER 🡪 PRODUCT 🡪 TEXT\_TRANSLATION
- Display format:
- Medium Translation for Product 
- Or PRODUCT\.ProductNo if translation not available

__Batch__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Free Text

- Data source:
- WIP\_ORDER\_LOT\.LotNo
- Display format:
- Comma separated list of available lot numbers at this work center for the process order

__Quantity Allocated__

- Element Type:
- Grid Column
- Data Type:
- Decimal
- Grid Properties:
- Sortable: Yes
- Filter Type: Range

- Data Source:
- WIP\_CONTENT\.QuantityAllocated

__Completed Quantity__

- Element Type:
- Grid Column
- Data Type:
- Decimal
- Grid Properties:
- Sortable: Yes
- Filter Type: Range

- Data Source:
- WIP\_CONTENT\.CompletedQuantity

__UOM__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Dropdown

- Data Source:
- WIP\_ORDER 🡪 PRODUCT 🡪 UOM 🡪 TEXT\_TRANSLATION
- Display format:
- Medium Translation for UOM
- Or UOM\.UomCode if translation not available

__Scheduled Start__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Date Time Range

- Data source:
- WIP\_OPERATION\.ScheduledStartDate
- Display format:
- Standard Grid Date Time format

__Scheduled Completion__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Date Time Range

- Data source:
- WIP\_OPERATION\.ScheduledCompletionDate
- Display format:
- Standard Grid Date Time format

__Status__

- Element Type:
- Grid Column
- Data Type:
- Char
- Grid Properties:
- Sortable: Yes
- Filter Type: Dropdown

- Data source:
- WIP\_OPERATION 🡪 WIP\_OPERATION\_STATUS 🡪 TEXT\_TRANSLATION
- Display format:
- Medium translation for status

__Progress__

- Element Type:
- Grid Column
- Data Type:
- Decimal up to 2 decimal points precision
- Grid Properties:
- Sortable: Yes
- Filter Type: Range

- Data source:
- WIP\_OPERATION\.PercentageCompleted
- Display format:
- Progress bar graphic
- < 25% \- Red
- < 100% \- Yellow
- Else – Green

#### ____Grid Properties____

__Property__

__Value__

__Title__

- With Order Context \(Supervisor Mode\):
- “Process Order Operation List”
- With Work Center Context \(Standard Mode\):
- “Process Order List”

__Paging__

Yes

__Initial Sorting__

Scheduled Start ASC

__Show Records Count__

Yes

__Show Selected Records Count__

No

__Sorting Mode__

Multiple

__Selection Mode__

Single

__Single Click Action__

Select

__Double Click Action__

Select

__Width__

100 %

__Height__

100 %

#### Grid Buttons

__Element__

__Type__

__Details__

__Assign Machine__

- Element Type:
- Button

- Display Format:
- ‘Assign Machine’
- Behavior:
- Enabled only when exactly one record is selected
- Visible only in Supervisor mode
- Action Triggers:
- On click – Trigger ‘Assign Machine’ sub process \(SUBP\.10\)
- On success – Refresh the screen

#### Footer

__Element__

__Type__

__Details__

__Back__

- Element Type:
- Button

- Display Format:
- ‘Back’
- Behavior:
- Always Enabled
- Action Triggers:
- On click – Navigates Back

__Continue__

- Element Type:
- Button

- Display Format:
- ‘Continue’
- Behavior:
- Enabled only when exactly one record is selected
- Action Triggers:
- On click – Triggers TEST\.10 Business logic and navigates to the Process Operation Execution screen \(POC040\)

### Screen Action Flow

[IMAGE REMOVED]

#### INIT\.10 – Screen Initialization

- Determine which mode we are in based on available context information:
	- If Process Order context information is available open in Supervisor Mode
		- Set grid title to: “Process Order Operation List”
	- Else, open in Standard mode:
		- Set grid title to: “Process Order List”
		- Set additional grid filters to:
			- Wip order status should be in the 1 – New or 2 – Started state
			- Wip operation status should be in the 1 – New or 4 – Started state
			- Wip Content should have allocated quantity greater than 0

#### TEST\.10 – Continue Validation

- Validate that an order/operation has been selected\.
	- If validation fails, throw the following error: “ERROR\! Please select a valid operation\.”
- Validate that the order/operation has a Machine assigned to it\.
	- If validation fails and in Standard Mode:
		- Throw the following error: “ERROR\! Work cannot be started because the operation has no Machine assigned\. Please reach out to your supervisor\.”
	- If validation fails and in Supervisor Mode:
		- Throw the following error: “ERROR\! Please assign a machine to the operation before proceeding\.”
- Navigate to the Process Operation Execution screen \(POC040\)\.

## <a id="_Toc227756169"></a>Screen POC040

### Screen Description

This screen is the operator's primary execution surface for a Process Order operation\. It opens with the operation context selected on POC030 \(Process Order, operation sequence, and assigned machine\) and provides everything the operator needs to perform the operation: view work instructions, complete setup, record parameter readings, consume components, view genealogy, track labor time, and report production\.

The footer hosts the operator's lifecycle actions \(Start, Pause, Resume, Complete\) plus a Report Issue action for raising shop\-floor exceptions\. Footer button visibility is driven by the operation's current ProgressStatus, so only the actions valid at the current stage are presented\.

When labor tracking is enabled at the Facility \(via ASP\_LABOR\_TRACKING\_MODE\), the operator must be clocked in at the work center before any lifecycle action can be taken\. When labor tracking is disabled, the lifecycle actions are available without a clock\-in requirement\.

POC040 is the screen where the production reporting flow originates\. Reporting production opens the Report Production popup \(POC040\.01\), which captures good quantity, scrap quantity, and an optional reason code, and then triggers the SUBP\.50 orchestrator\. For Process Orders configured with WIP Batch Splitting, the Batch dropdown in the header reflects the current set of active lots and drives the "active lot" context used throughout production

### Mockup

[IMAGE REMOVED]

#### Header

The header presents the runtime context of the operation being executed\. All header fields are read\-only with the exception of the Batch dropdown, which the operator selects to switch the active lot context

Element

Type

Details

Process Order \#

Element Type: Label

- Data source: WIP\_ORDER\.WipOrderNo 
- Display format: WIP\_ORDER\.WipOrderNo 
- Behavior: Always visible

Operation No

Element Type: Label

- Data source: WIP\_OPERATION\.OprSequenceNo 
- Display format: WIP\_OPERATION\.OprSequenceNo 
- Behavior: Always visible

Operation Status

Element Type: Label

- Data source: WIP\_OPERATION\.OperationStatus → WIP\_OPERATION\_STATUS 
- Display format: Medium Translation for WIP\_OPERATION\_STATUS\.TextID, or WIP\_OPERATION\_STATUS\.OperationStatus if translation not available 
- Behavior: Always visible; refreshed after every lifecycle action

Progress Status

Element Type: Label

- Data source: WIP\_OPERATION\.ProgressStatus → PROGRESS\_STATUS 
- Display format: Medium Translation for PROGRESS\_STATUS\.TextID, or PROGRESS\_STATUS\.ProgressStatus if translation not available
- Behavior: Always visible; refreshed after every lifecycle action; drives footer button visibility

Work Centre

Element Type: Label

- Data source: WIP\_OPERATION\.WorkCenter → WORK\_CENTER
- Display format: Medium Translation for Work Center, or WORK\_CENTER\.WorkCenter if translation not available 
- Behavior: Always visible

Machine

Element Type: Label

- Data source: WIP\_REQ\_RESOURCE for the current operation where ResourceType = Equipment, joined to EQUIPMENT 
- Display format: Medium Translation for Equipment, or EQUIPMENT\.Equipment if translation not available 
- Behavior: Always visible\. The machine is selected on POC030 and is read\-only on POC040

Product No

Element Type: Label

- Data source: WIP\_ORDER\.ProductID → PRODUCT\.ProductNo
- Display format: PRODUCT\.ProductNo 
- Behavior: Always visible

Product Description

Element Type: Label

- Data source: WIP\_ORDER\.ProductID → PRODUCT\.TextID → TEXT\_TRANSLATION 
- Display format: Medium Translation, or PRODUCT\.ProductNo if translation not available 
- Behavior: Always visible

Order Quantity

Element Type: Label

- Data source: WIP\_ORDER\.OrderQuantity and WIP\_ORDER\.UomCode 
- Display format: WIP\_ORDER\.OrderQuantity followed by Short Translation for WIP\_ORDER\.UomCode 
- Behavior: Always visible

Completed Quantity

Element Type: Label

- Data source: WIP\_ORDER\.CompletedQuantity and WIP\_ORDER\.UomCode 
- Display format: WIP\_ORDER\.CompletedQuantity followed by Short Translation for WIP\_ORDER\.UomCode 
- Behavior: Always visible; refreshed after every Report Production event

Batch

Element Type: Dropdown \(Typeahead\)   

Data Type: char

- Data source: WIP\_ORDER\_LOT for the current Process Order, joined to WIP\_LOT\_NO\_STATUS for the current operation, where WIP\_LOT\_NO\_STATUS\.ProgressStatus IN \(33, 21\) \(New or In Progress\) 
- Display format: WIP\_ORDER\_LOT\.LotNo 
- Behavior: Always visible\. Initial value is the lot with the lowest WIP\_ORDER\_LOT\.LotNo \(alphabetical\) for Mode 1 / Mode 3, or the most recently generated child lot for Mode 2\. Refreshes after each Report Production event in Mode 2 to reflect newly generated child lots 
- Action triggers: On change \( updates the active lot context used by the Components, Genealogy, Labor tabs and by SUBP\.50 \(Report Production\) \)

#### Tabs

##### Work Instructions

To render the content of this tab, link the view developed for the “Batch Manufacturing Accelerator \- DDS \- PRD \- Process Order Console \- Work Instruction \- 0\.1\.docx”

##### Setup 

To render the content of this tab, link the view developed for the Batch Manufacturing Accelerator \- DDS \- PRD \- Process Order Console \- Setup Tab \- 1\.0\.docx

##### Data Collects

To render the content of this tab, link the view developed for the “Data Collect DD”

##### Parameters

To render the content of this tab, link the view developed for the Batch Manufacturing Accelerator \- DDS \- PRD \- Process Order Console \- Parameters \- 0\.1\.docx

##### Clock\-In\-Out

Batch Manufacturing Accelerator \- DDS \- PRD \- Process Order Console \- Clock\-In\-Out \- v0\.1\.docx

#### Footer

These are the common footer elements across all the tabs and hence must be developed as individual modular actions to linked here\.

Element

Type

Details

__Back__

- Element Type:
- Button

- Display Format:
- ‘Back’
- Behavior:
- Always Enabled
- Action Triggers:
- On click – Navigates Back

__Report Issue__

- Element Type:
- Button

\[Desc\]

- Display Format:
- ‘Report Issue’
- Behavior:
- ???
- Action Triggers:
- ???

__Start__

- Element Type:
- Button

The start button will initiate the start of work on an operation if it is in the new status\. This button should not be visible if the operation is in a status other than ‘New’\.

- Display Format:
- ‘Start’
- Behavior:
- Visible if Operation Progress Status = ‘New’
- Enabled if the following conditions are met:
- Labor tracking not enabled
- Labor tracking enabled and employee clocked in
- Action Trigger:
- On click – Trigger ‘Start Operation’ sub process \(SUBP\.20\)
- On success – Refresh screen

__Pause__

- Element Type:
- Button

The pause button will allow operators to pause the current work on an order\. This button should not be visible if the operation is in a status other than ‘In Progress’\.

- Display Format:
- ‘Pause’
- Behavior:
- Visible if Operation Progress Status = ‘In Progress’
- Enabled if the following conditions are met:
- Labor tracking not enabled
- Labor tracking enabled and employee clocked in
- Action Triggers:
- On click – Trigger ‘Pause Operation’ sub process \(SUBP\.30\)
- On success – Refresh screen

__Resume__

- Element Type:
- Button

The resume button will allow operators to continue the current work on an order\. This button should not be visible if the operation has a progress status other than ‘Paused’\.

- Display Format:
- ‘Resume’
- Behavior:
- Visible if Operation Progress Status = ‘Paused’
- Enabled if the following conditions are met:
- Labor tracking not enabled
- Labor tracking enabled and employee clocked in
- Action Triggers:
- On click – Trigger ‘Resume Operation’ sub process \(SUBP\.40\)
- On success – Refresh screen

__Complete__

- Element Type:
- Button

The complete button will allow operators to complete and report production of work on an order\. This button should not be visible if the operation has a progress status other than ‘In Progress’\.

- Display Format:
- ‘Complete’
- Behavior:
- Visible if Operation Progress Status = ‘In Progress’
- Enabled if the following conditions are met:
- Labor tracking not enabled
- Labor tracking enabled and employee clocked in
- Action Triggers:
- On click – Trigger ‘Complete Operation’ sub process \(SUBP\.50\)
- On success – Refresh screen

### Screen Action Flow

SUBP\.60

[IMAGE REMOVED]

Figure 5 Screen Action Flow \- POC040

## <a id="_Ref223361676"></a><a id="_Toc227756170"></a>Work Instruction Tab

This will be reusable module\. Link the modular view from work instruction DD\.

Please refer to the Work Instruction Design Document\.

# Sub\-Processes

## <a id="_Toc227066731"></a><a id="_Toc227756171"></a>SUBP\.05 \- Initialize POC010

### <a id="_Toc227066732"></a>Description

Reads "ASP\_LABOR\_TRACKING\_MODE" for the current Facility on POC010 initialization\. Session values remain fixed for the duration of the console session

### <a id="_Toc227066733"></a>Triggers

POC010 screen initialization \(TEST\.05\.10 only\) 

### <a id="_Toc227066735"></a>Workflow

[IMAGE REMOVED]

Figure 6 Workflow \- SUBP\.05 \- Initialize POC010

#### TEST\.05\.10 \- Read Labor Tracking configuration

Test the system reads SYSTEM\_PARAMETER\_VALUE where ParameterName = "ASP\_LABOR\_TRACKING\_MODE" for the current Facility

- If ParameterValue = ENABLED, the system sets @LaborTrackingMode = ENABLED
- If ParameterValue = DISABLED or the parameter is not configured, the system sets @LaborTrackingMode = DISABLED\. The session value remains fixed for the duration of the console session

## <a id="_Toc227756172"></a><a id="_Toc227066736"></a>SUBP\.06 \- Filter Work Centers for Selected Department

### Department

Filters and renders the work center tile list for the Department selected by the Operator on POC010\.

### Triggers

Operator taps a department tile on POC010\.

### Workflow

[IMAGE REMOVED]

Figure 7 Workflow \- SUBP\.06 \- Filter Work Centers for Selected Department

#### PROC\.06\.10 – Load Work Centers for Department

The system reads WORK\_CENTER for all records where Department = selected Department and Facility = current Facility\. 

The Work Centre tile list is rendered from the result set, replacing the Department tile view\. Each tile displays WORK\_CENTER\.WorkCenterName \(or WORK\_CENTER\.WorkCenter if WorkCenterName is not populated\)\. 

The Operator selects one Work Centre and clicks Continue to proceed to POC030\.

## <a id="_Toc227756173"></a>SUBP\.07 \- Initialize POC040

### <a id="_Toc227066737"></a>Description

Reads unit characteristic "BATCH\_SPLITTING\_MODE" for the current work center and stores the value in session context\. 

Reads WIP\_OPERATION for all operations on the current Process Order to determine whether this is the first operation to be started and stores the IsFirstOperation flag in session context\. 

All three values remain fixed for the duration of the console session\. If configuration changes, the operator must close and reopen the consol\.

### <a id="_Toc227066738"></a>Triggers

- POC040 screen initialization \(after navigation from POC030\)\.

### <a id="_Toc227066740"></a>Workflow

[IMAGE REMOVED]

Figure 8Workflow \- SUBP\.07 \- Initialize POC040

#### <a id="_Toc227756174"></a>PROC\.07\.20 \- Read WIP Batch Splitting mode

The system reads unit characteristic "BATCH\_SPLITTING\_MODE" for the current work center\.

- If not found at work center level, the system reads it for the current Facility\. 
- If not found at either level, the session value defaults to 1 \(Full Production Only\)\. Stores the value in session context\. The session value remains fixed for the duration of the process order console session\.

Proceeds to PROC\.07\.30\.

#### PROC\.07\.30 \- Determine first\-operation flag

The system determines whether the current operation is the first operation in the Process Order routing\. It reads WIP\_OPERATION\_SEQUENCE for the current operation \(WipOrderNo, WipOrderType, OprSequenceNo\)

- If a record exists with SequenceType = "FIRST", the IsFirstOperation session flag is set to YES
- If no such record exists, the IsFirstOperation session flag is set to NO\.

The session flag remains fixed for the duration of the console session\. 

## SUBP\.10 – Assign Machine

### Description

This section describes the sub process logic for assigning a machine to an operation\. It includes a single popup that would be used by a supervisor to allow for this behavior\. 

A common use case would be when a work center has more than one machine assigned to it at a time\. This would result in the requirement of manual machine assignment because the operation will not be assigned a default machine during process order download \(or during process order explosion\)\.

### Triggers

Triggered from the Process Operations List screen \(POC030\) – supervisor clicks on the Assign Machine button\.

### Workflow

[IMAGE REMOVED]

<a id="_Toc226106307"></a>Figure 9 Workflow POC030\.01

#### TEST\.10\.A – Machine Selected

- Validate that a machine has been selected\.
	- If no machine has been selected, throw the following error: “Error\! A machine has not been selected\.”\.

#### TEST\.10\.B – User is Supervisor

- Validate that the Supervisor role is assigned to the current user \(EMPLOYEE\_ROLE 🡪 ROLE\.Role = “MES\_Supervisor”\)\.
	- If the role is not assigned, throw the following error: “Error\! Current user does not have sufficient access to perform this action\.”\.

#### PROC\.10 – Assign Machine to Operation

- Merge into the WIP\_REQ\_RESOURCE table:
	- WipOrderNo \(Key\) = WIP\_ORDER\.WipOrderNo
	- WipOrderType \(Key\) = WIP\_ORDER\.WipOrderType
	- OprSequenceNo \(Key\) = WIP\_OPERATION\.OprSequenceNo
	- ResourceName  = EQUIPMENT 🡪 RESOURCE\_\.ResourceName of selected Machine
	- ResourceType = EQUIPMENT 🡪 RESOURCE\_\.ResourceType of selected Machine
	- ResourceID = EQUIPMENT\.ResourceID of selected Machine

### POC030\.01 – Assign Machine

#### Description

This section provides more information about the Assign Machine popup that can be used by supervisors to assign machines to operations\. It contains a mockup of the popup and details on the controls and elements within its UI\.

#### Mockup

[IMAGE REMOVED]

<a id="_Toc226106308"></a>Figure 10

#### Content

__Element__

__Type__

__Details__

__Assign Machine__

- Element Type:
- Label

Title of the popup\.

- Display Format:
- ‘Assign Machine’

__Machine__

- Element Type:
- Dropdown \(Typeahead\)
- Data Type:
- char

- Data source:
- RESOURCE\_\.WorkCenter 🡪 EQUIPMENT
- EquipmentType = 2 – Machine
- Display format:
- Medium Translation for Equipment 
- Or EQUIPMENT\.Equipment if translation not available

__Confirm__

- Element Type:
- Button

- Display Format:
- ‘Confirm’
- Behavior:
- Always enabled
- Action triggers:
- On click: Triggers TEST\.10\.A business logic and assigns selected machine to selected operation
- On success: Close popup and refresh screen

__Cancel__

- Element Type:
- Button

- Display Format:
- ‘Cancel’
- Behavior
- Always enabled
- Action triggers:
- On click: Close popup \(do not refresh screen\)

## <a id="_Toc227756175"></a>SUBP\.20 – Start Operation

### Description

Validates the operation is in New status and that the Process Order is not on hold\. If this is the first operation to be started \(IsFirstOperation session flag from SUBP\.07 = YES\), updates the Process Order to Started\. Updates the operation to Started and In Progress, opens a LITE\_LABOR interval, updates WIP\_LOT\_NO\_STATUS, and creates WIP\_OPERATION\_STEP records based on the Setup Tab configuration\. If IsFirstOperation = YES, sends ERP\.OUT\.20 STARTED after all operation\-level writes are complete\. 

### Triggers

- Triggered from the Process Operation Execution screen \(POC040\) – Operator clicks on the Start button\.

### Workflow

[IMAGE REMOVED]

Figure 11 Workflow \- SUBP\.20 \- Start Operation

#### TEST\.20\.A – Operation valid for Start

Test the system reads WIP\_OPERATION\.OperationStatus for the operation identified by WipOrderNo, WipOrderType, and OprSequenceNo

- If OperationStatus = 1 \(New\), proceed to TEST\.20\.B
- If OperationStatus is any other value, then system returns error: "Error\! Operation cannot be started\. The operation is not in New status\."

#### TEST\.20\.B – Process Order on hold?

The system reads WIP\_ORDER\.ProgressStatus for the Process Order identified by WipOrderNo and WipOrderType\. 

- If ProgressStatus = 29 \(Paused\), system returns error: "Error\! Operation cannot be started\. The Process Order is currently on hold\. Resume the held operation before starting another\." 
- If ProgressStatus is any other value, proceed to TEST\.20\.C\.

#### TEST\.20\.C – First operation for this Process Order?

Test the system reads the IsFirstOperation session flag determined during SUBP\.07 \(PROC\.07\.30\) at POC040 screen load\. No database query is performed, the flag was set by checking WIP\_OPERATION\_SEQUENCE for SequenceType = "FIRST" on the current operation during initialization

- If IsFirstOperation = YES, this is the routing's first operation, proceed to PROC\.20\.10, then PROC\.20\.20
- If IsFirstOperation = NO, the Process Order is already in progress \(or this is not the routing\-first operation\), proceed to PROC\.20\.20 directly

#### PROC\.20\.10 \- Update Process Order to Started

Rruns only when IsFirstOperation session flag = YES\. The system updates WIP\_ORDER for the record identified by WipOrderNo and WipOrderType: 

- WorkOrderStatus = 2 \(Started\)
- ProgressStatus = 21 \(In Progress\) 
- ActualStartDate = current UTC date and time\.

Proceeds to PROC\.20\.20

#### PROC\.20\.20 \- Update Operation to Started

The system updates WIP\_OPERATION for the record identified by WipOrderNo, WipOrderType, and OprSequenceNo: 

- OperationStatus = 4 \(Started\)
- ProgressStatus = 21 \(In Progress\)
- ActualStartDate = current UTC date and time\. 

Proceeds to PROC\.20\.21

#### PROC\.20\.21 – Record Operation Labor time

The system creates one LITE\_LABOR record: 

- EmployeeID = current user
- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- WorkCenter = current Work Centre
- ResourceName = assigned machine \(from WIP\_REQ\_RESOURCE\)
- ResourceType = Equipment type
- Facility = current Facility
- StartTime = current UTC date and time
- LaborStatus = 1 \(Active\)
- DurationInSeconds = NULL \(interval is open; set on close\)\. 

Proceeds to PROC\.20\.30

#### PROC\.20\.30 \- Update WIP\_LOT\_NO\_STATUS to In Progress

The system updates the existing WIP\_LOT\_NO\_STATUS record for the active lot at this operation \(WipOrderNo, WipOrderType, OprSequenceNo, LotNo = active lot, ProductID = WIP\_ORDER\.ProductID\), this record was created by ERP\.IN\.01 at ProgressStatus = 33 \(New\) during explosion: 

- ProgressStatus = 21 \(In Progress\)\.

Proceeds to TEST\.20\.D\.

#### TEST\.20\.D \- Setup Tab configured for this Work Center?

The system reads the tab visibility list produced by SUBP\.07 to determine whether the Setup Tab is included\. 

- If the Setup Tab is in the visible list, proceed to PROC\.20\.40\. 
- If the Setup Tab is not in the visible list, proceed to PROC\.20\.50\.

#### PROC\.20\.40 \- Create Setup and Running step records

Triggered when the Setup Tab is configured for this Work Centre\. The system creates two WIP\_OPERATION\_STEP records for the current operation\. 

First record \(Setup step\): 

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- SequenceNo = 10
- StepName = "Setup"
- OperationActivityType = 2 \(General Operation\)
- ProgressStatus = 21 \(In Progress\)
- ActualStartDate = current UTC date and time\. 

Second record \(Running step\): 

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- SequenceNo = 20
- StepName = "Running"
- OperationActivityType = 2 \(General Operation\)
- ProgressStatus = 33 \(Not Started\)\. 

Proceeds to TEST\.20\.E

#### PROC\.20\.50 \- Create Running step record

Triggered when the Setup Tab is not configured for this work center\. The system creates one WIP\_OPERATION\_STEP record for the current operation: 

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- StepName = "Running"
- SequenceNo = 10
- OperationActivityType  = 2 \(General Operation\)
- ProgressStatus =  21 \(In Progress\)
- ActualStartDate = current UTC date and time

Proceeds to TEST\.20\.E

#### TEST\.20\.E \- First operation flag set?

Test the system reads the IsFirstOperation session flag from SUBP\.07

- If IsFirstOperation = YES, proceed to PROC\.20\.60
- If IsFirstOperation = NO, the SUBP\.20 concludes

#### PROC\.20\.60 – Send Process Order Start Outbound Message

Runs only when IsFirstOperation session flag = YES\. The system executes the Process Order Status Update outbound interface \(ERP\.OUT\.20\) in asynchronous mode\.

- Facility = WIP\_ORDER\.ReleasedFacility
- ProcessOrder = WipOrderNo context
- Status = “STARTED”
- EventTime = Current UTC date time

## <a id="_Toc227756176"></a>SUBP\.30 – Hold Operation

### Description

Validates the operation is In Progress, updates WIP\_OPERATION\.ProgressStatus to Held, and closes the current LITE\_LABOR interval

### Triggers

Operator clicks Hold on the POC040 footer\. Called after SUBP\.60 passes when @LaborTrackingMode = ENABLED \(session\), or directly when @LaborTrackingMode  = DISABLED\.

### Workflow

[IMAGE REMOVED]

Figure 12 Workflow \- SUBP\.30 \- Hold Operation

#### TEST\.30\.A – Operation valid for Hold?

Test the system reads WIP\_OPERATION\.ProgressStatus for the operation identified by WipOrderNo, WipOrderType, and OprSequenceNo

- If ProgressStatus = 21 \(In Progress\), then call PROC\.40\.10 to update operation progress to held
- If ProgressStatus is any other value, system returns error: "Error\! Operation cannot be placed on hold\. The operation is not in In\-Progress status\."

#### PROC\.30\.10 \- Update Operation to Held

The system updates WIP\_OPERATION for the record identified by WipOrderNo, WipOrderType, and OprSequenceNo: 

- ProgressStatus = 29 \(Paused\)\. 

#### PROC\.30\.20 – Close Active Operation Labor

The system closes the current active LITE\_LABOR record for this operation \(identified by WipOrderNo, WipOrderType, OprSequenceNo, and LaborStatus = 1\):

- EndTime = current UTC date and time
- LaborStatus = 2 \(Inactive\)
- DurationInSeconds = EndTime minus StartTime in seconds\.

#### PROC\.30\.30 – Update Process Order to Held

The system updates WIP\_ORDER for the record identified by WipOrderNo and WipOrderType: 

- ProgressStatus = 22 \(Held\)\.

## <a id="_Toc227756177"></a>SUBP\.40 \- Resume Operation

### Description

Validates the operation is Paused, updates WIP\_OPERATION\.ProgressStatus to In Progress, and opens a new LITE\_LABOR interval

### Triggers

- Triggered from the Process Operation Execution screen \(POC040\) – Operator clicks on the Resume button\.

### Workflow

[IMAGE REMOVED]

#### TEST\.40\.05 \- Operation valid for Resume?

Test the system reads WIP\_OPERATION\.ProgressStatus for the operation identified by WipOrderNo, WipOrderType, and OprSequenceNo

- If ProgressStatus = 29 \(Paused\), call PROC\.40\.10
- If ProgressStatus is any other value, system returns error: "Error: Operation cannot be resumed\. The operation is not in Held status\."

#### PROC\.40\.10 \- Update Operation to In\-Progress

The system updates WIP\_OPERATION for the record identified by WipOrderNo, WipOrderType, and OprSequenceNo: 

- ProgressStatus = 21 \(In Progress\)\. 

Proceeds to PORC\.40\.20

#### PROC\.40\.20 – Record Operation Labor Time

The system creates one new LITE\_LABOR record: 

- EmployeeID = current user
- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- WorkCenter = current work center
- ResourceName = assigned machine
- ResourceType = Equipment type
- Facility = current Facility
- StartTime = current UTC date and time
- LaborStatus = 1 \(Active\)\. 

#### PROC\.40\.30 – Resume Order

The system updates WIP\_ORDER for the record identified by WipOrderNo and WipOrderType:

- ProgressStatus = 21 \(In Progress\)\.

## <a id="_Toc227248386"></a><a id="_Toc227756178"></a>SUBP\.50 \- Report Production

### <a id="_Toc227248387"></a>Description

Orchestrates the full Report Production flow by calling four child sub\-processes in sequence: validation \(SUBP\.51\), production recording at the current operation \(SUBP\.52\), forward quantity allocation and genealogy \(SUBP\.53\), and ERP outbound messaging \(SUBP\.54\)\. 

If SUBP\.51 raises an error, execution stops and the subsequent sub\-processes are not called\.

### <a id="_Toc227248388"></a>Triggers

Operator confirms the POC040\.10 Report Production popup\. 

### <a id="_Toc227248390"></a>Workflow

[IMAGE REMOVED]

Figure 13 Workflow \- SUBP\.50 \- Report Production

#### SUBP\.51 \- Validate Report Production

The sysyestem executes SUBP\.51\. Validates Setup completion \(when applicable\), component consumption, good quantity, and that the reported quantity does not exceed the total consumed quantity\. If any validation fails, an error is returned to the Operator and execution stops\. 

If all validations pass, proceeds to SUBP\.52\.

#### SUBP\.52 \- Record Production at Op N

The system executes SUBP\.52\. Creates the scrap record when scrap quantity > 0, updates WIP\_CONTENT and WIP\_LOT\_NO\_STATUS for the active lot at the current operation, and writes component Genealogy records linking the produced lot to all consumed component lots\. 

Proceeds to TEST\.50\.A\.

#### TEST\.50\.A \- Last operation in the routing?

Test the system reads WIP\_OPERATION\_SEQUENCE for the record where WipOrderNo, WipOrderType, and OprSequenceNo match the current operation

- If a record with SequenceType = "END" exists for this OprSequenceNo — this is the last operation in the routing — no forward allocation is needed\. Proceeds directly to SUBP\.54
- If no such record exists — this is not the last operation — quantity must be allocated to Op N\+1\. Proceeds to SUBP\.53

#### SUBP\.53 \- Allocate Quantity to Op N\+1

The system executes SUBP\.53\. Called only when this is not the last operation in the routing \(routed here from TEST\.50\.A NO path\)\. Routes by WIP Batch Splitting mode, allocates the produced quantity to Op N\+1 or generates a new child lot \(Mode 2\), and writes lot\-split Genealogy for Mode 2\. 

Proceeds to SUBP\.54\.

#### SUBP\.54 \- Send ERP Outbound Messages

The system executes SUBP\.54\. Sends Operation Confirmation \(ERP\.OUT\.10\), calculates and sends backflush Goods Issue \(ERP\.OUT\.30, conditional\), and sends Goods Receipt \(ERP\.OUT\.40, conditional on last operation with all lots declared\)\.

### POC050\.01 – Report Production

#### Description

This section provides more information about the Report Production popup that can be used by operators to report actual production upon completion of work\. It contains a mockup of the popup and details on the controls and elements within its UI\.

#### Mockup

[IMAGE REMOVED]

Figure 14 \- Report Production Popup

#### Content

__Element__

__Type__

__Details__

__Report Production – Batch: \{LotNo\}__

- Element Type:
- Label

Title of the popup\.

- Display Format:
- ‘Report Production – Batch: \{LotNo\}’
- \{LotNo\} = to Lot No context from POC040 Batch Dropdown\.

__Good Quantity__

- Element Type:
- Input 
- Data Type:
- Integer

- Behavior:
- Does not accept or allow negative integers

__Scrap Quantity__

- Element Type:
- Input
- Data Type:
- Integer

- Behavior:
- Does not accept or allow negative integers

__Reason Code__

- Element Type:
- Dropdown \(Typeahead\)
- Data Type:
- Char

Required input only if the scrap quantity input value is greater than 0\.

- Data Source:
- REASON\_CODE\.ReasonCode
- REASON\_CODE\.ReasonType = 13 – Scrap
- Display Format: 
- Medium Translation for Reason Code
- Or REASON\_CODE\.ReasonCode if translation not available

__Comment__

- Element Type:
- Text Area
- Data Type:
- Char

Optional input and only applicable if Scrap Quantity value is greater than 0\.

__Confirm__

- Element Type:
- Button

- Display Format:
- ‘Confirm’
- Behavior:
- Always Enabled
- Action triggers:
- On click: Triggers \{CODE\} business logic validating inputs and reporting production\.
- On success: Close popup and refresh screen 

__Cancel__

- Element Type:
- Button

- Display Format:
- ‘Cancel’
- Behavior:
- Always Enabled
- Action triggers:
- On click: Close popup \(do not refresh screen\)

## <a id="_Toc227248391"></a><a id="_Toc227756179"></a>SUBP\.51 \- Validate Report Production

### <a id="_Toc227248392"></a>Description

Performs four pre\-write validations in sequence before any production data is written\. No data is written by this sub\-process\. If any check fails, processing stops and the caller does not proceed to SUBP\.52\. 

### <a id="_Toc227248393"></a>Triggers

Called from SUBP\.50 as the first child sub\-process\.

### <a id="_Toc227248395"></a>Workflow

[IMAGE REMOVED]

Figure 15 Workflow \- SUBP\.51 \- Validate Report Production

#### TEST\.51\.C \- Component consumption recorded?

Test the system reads WIP\_CONTENT for this operation \(WipOrderNo, WipOrderType, OprSequenceNo\) where WipContentStatus = 1 \(Components\) to identify component content records\. 

For each such record, the system reads WIP\_CONTENT\_DETAIL to determine whether any consumption entry exists for the active lot

- If no component consumption record exists for the active lot, the system returns error: "Error\! Production cannot be reported\. No component consumption has been recorded for this lot\. Record component consumption on the Components Tab before reporting production\."
- If at least one component consumption record exists, proceed to TEST\.51\.D

#### TEST\.51\.D \- Good quantity greater than zero?

Test the system validates the good quantity entered by the Operator in the POC040\.10 popup

- If good quantity is zero or negative, the system returns error: "Error\! Good quantity must be greater than zero\."
- If good quantity is greater than zero, proceed to TEST\.51\.E

#### TEST\.51\.E \- Reported quantity within consumed quantity?

Test the system reads WIP\_CONTENT for this operation \(WipOrderNo, WipOrderType, OprSequenceNo\) where WipContentStatus = 1 \(Components\) to identify component content records\. 

For each such record, the system reads the corresponding WIP\_CONTENT\_DETAIL entries for the active lot and sums QuantityAllocated to calculate the total consumed component quantity\. Finished goods records \(WipContentStatus = 2\) are excluded from this calculation

- If the sum of good quantity and scrap quantity entered by the Operator exceeds the total consumed component quantity, the system returns error: "Error: Reported quantity cannot exceed the total consumed component quantity for this lot\."
- If the sum is less than or equal to the total consumed component quantity, proceeding to SUBP\.51 concludes with a validation pass

## <a id="_Toc227248396"></a><a id="_Toc227756180"></a>SUBP\.52 \- Record Production at Op N

### <a id="_Toc227248397"></a>Description

Records what was produced at the current operation\. Creates a scrap WIP\_CONTENT record when the Operator enters a scrap quantity, then always updates the Op N WIP\_CONTENT record \(TotalProcessed and QuantityAllocated\) and conditionally sets WIP\_LOT\_NO\_STATUS to Completed when all quantity at Op N is declared\. Writes component Genealogy records linking the produced lot to all consumed component lots\. 

These records are written regardless of whether this is the last operation or not\.

### <a id="_Toc227248398"></a>Triggers

Called from SUBP\.50 after SUBP\.51 passes\.

### <a id="_Toc227248400"></a>Workflow

[IMAGE REMOVED]

Figure 16 Workflow \- SUBP\.52 \- Record Production at Op N

#### TEST\.52\.A \- Scrap quantity greater than zero?

Test the system checks whether the scrap quantity entered by the Operator in the POC040\.10 popup is greater than zero

- If scrap quantity > 0, proceed to PROC\.52\.10, then PROC\.52\.20
- If scrap quantity = 0, proceed to PROC\.52\.20 directly

#### PROC\.52\.10 – Record Scrap

Triggered only when the reported scrap quantity is greater than zero\. The system records the scrap event in WIP\_CONTENT and WIP\_CONTENT\_DETAIL, capturing the operator\-supplied Reason Code and optional Comment\.

The system queries WIP\_CONTENT for an existing scrap record matching:

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context 
- ProductID = WIP\_ORDER\.ProductID 
- WipContentStatus = 2 \(Finished Goods\) 
- WipContentClass = 3 \(Scrapped\) 
- ReasonCode = the Reason Code selected in the Report Production popup 
- WipComponentID IS NULL

If no match is found, the system inserts a new WIP\_CONTENT record: 

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- ProductID = WIP\_ORDER\.ProductID
- WipContentStatus = 2 \(Finished Goods\)
- WipContentClass = 3 \(Scrapped\)
- ReasonCode = the Reason Code from the popup 
- UomCode = WIP\_ORDER\.UomCode
- WipComponentID = NULL
- QuantityAllocated = 0 \(scrap quantity is not allocated forward\)
- TotalProcessed = reported scrap quantity
- OutputBalance = reported scrap quantity
- NoteID = ID of a new NOTE row holding the optional Comment from the popup, or NULL if no Comment was entered

If a match is found, the system updates the existing record:

- TotalProcessed \+= reported scrap quantity
- OutputBalance \+= reported scrap quantity
- If a Comment was entered and the existing record has NoteID = NULL, the system inserts a new NOTE and sets NoteID accordingly\. If a Comment was entered and NoteID is already populated, the system appends the new Comment to the existing NOTE

The system inserts one row in WIP\_CONTENT\_DETAIL:

- WipContentID = ID retained from Step 1
- LotNo = active produced lot number from the POC040 header
- ProductID = WIP\_ORDER\.ProductID
- UOMCode = WIP\_ORDER\.UomCode
- TotalProcessed = reported scrap quantity
- OutputBalance = reported scrap quantity
- Active = 1

Detail rows are always inserted — multiple scrap reports at the same operation with the same Reason Code produce multiple WIP\_CONTENT\_DETAIL rows linked to the same WIP\_CONTENT header\.

The system updates the good WIP\_CONTENT record \(the one created at explosion or by the prior operation\):

- QuantityAllocated \-= reported scrap quantity

This keeps the order's allocated\-quantity ledger consistent: scrap consumes allocated good quantity but does not increment good TotalProcessed\. Without this decrement, the order would appear to have produced more total quantity than was originally allocated\.

Proceeds to PROC\.52\.20

#### PROC\.52\.20 \- Update WIP\_CONTENT and lot status at Op N

The system records the reported good quantity against the parent lot at the current operation, and transitions the parent lot's WIP\_LOT\_NO\_STATUS to Completed if no allocated quantity remains\.

Step 1: The system reads the WIP\_CONTENT record where:

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- WipContentStatus = 2 \(Finished Goods\)
- WipContentClass = 1 \(Good\)
- ReasonCode IS NULL
- ProductID = WIP\_ORDER\.ProductID

This record was created at Process Order explosion by ERP\.IN\.01 and represents the order's good production allocation at this operation\. It is independent of any specific lot\. 

Step 2: The system updates the located WIP\_CONTENT record:

- TotalProcessed = TotalProcessed \+ reported good quantity
- OutputBalance = OutputBalance \+ reported good quantity
- QuantityAllocated = QuantityAllocated − reported good quantity\. 

Step 3: The system queries WIP\_CONTENT\_DETAIL for an existing row matching:

- WipContentID = ID retained from Step 2
- ProductID = WIP\_ORDER\.ProductID
- LotNo = active produced lot from the POC040 header

If the row exists, the system updates it:

- TotalProcessed = TotalProcessed \+ reported good quantity
- OutputBalance = OutputBalance \+ reported good quantity

If the row does not exist \(which can occur when explosion did not pre\-create per\-lot detail rows for the planned production\), the system inserts:

- WipContentID = ID retained from Step 2
- ProductID = WIP\_ORDER\.ProductID
- LotNo = active produced lot
- UOMCode = WIP\_ORDER\.UomCode
- TotalProcessed = reported good quantity
- OutputBalance = reported good quantity
- Active = 1

Step 4: Update the order\-level completed\-quantity counter \(END operation only\)\. ⟵ CHANGE: was missing entirely; required by the ERP\.OUT\.40 interface contract which sources Quantity from WIP\_ORDER\.CompletedQuantity

The system reads WIP\_OPERATION\_SEQUENCE for the current operation:

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context\.

If a row exists with SequenceType = "END" for the current OprSequenceNo, the current operation is the routing's END operation — the system updates WIP\_ORDER:

- CompletedQuantity = CompletedQuantity \+ reported good quantity

If no SequenceType = "END" row exists for the current operation, this step is skipped — WIP\_ORDER\.CompletedQuantity is incremented only when production is reported at the routing's END operation\.

Step 5: The system inspects the resulting WIP\_CONTENT\.QuantityAllocated value from Step 2\.

- If QuantityAllocated > 0 after the update: the parent lot is still being processed at this operation — typical for Mode 3 partial reports where remaining quantity stays at Op N after each reporting event, and for Mode 2 partial reports where the parent has more quantity to split off\. The procedure proceeds directly to PROC\.52\.30 with no WIP\_LOT\_NO\_STATUS change\.
- If QuantityAllocated = 0 after the update: all planned good quantity at this operation has been reported\. The system updates the operation\-level WIP\_LOT\_NO\_STATUS row for the active lot:
- Identification: WipOrderNo, WipOrderType, OprSequenceNo = current operation context, LotNo = active produced lot, ProductID = WIP\_ORDER\.ProductID, StepSequenceNo IS NULL \(operation\-level row, not a step\-level row\) ⟵ CHANGE: explicitly scopes to the operation\-level row to avoid matching step\-level rows that share the same other key columns
- Update: ProgressStatus = 36 \(Completed\)

The system also inserts a corresponding row in WIP\_LOT\_NO\_STATUS\_HISTORY capturing the status transition \(FromProgressStatus, ToProgressStatus, ChangedOn, ChangedBy, DurationInSeconds since the last status change\)\.

Implementation note \(informational\):

This procedure can be implemented either as raw table writes against WIP\_CONTENT, WIP\_CONTENT\_DETAIL, WIP\_LOT\_NO\_STATUS, and WIP\_LOT\_NO\_STATUS\_HISTORY, or by calling the standard Apriso BCs UpdateWipContent \(or ReportProduct\_v3 with the appropriate parameters\), UpdateWipLotNoStatus, which encapsulate the upsert and history\-write semantics\. 

The BC route writes transaction history automatically; the raw\-write route requires explicit TRANSACTION\_HISTORY\_WIP records\.

Proceeds to PROC\.52\.30

#### PROC\.52\.30 \- Write component Genealogy

The system reads WIP\_CONTENT for this operation where WipContentStatus = 1 \(Components\), then reads WIP\_CONTENT\_DETAIL for each such record to identify all distinct component LotNo values consumed for this operation\. 

For each component lot identified in Step 1, the system checks whether a GENEALOGY record exists where:

- ParentProductID = WIP\_ORDER\.ProductID
- ParentLotNo = active produced lot number
- ProductID = WIP\_COMPONENT\.ProductID \(resolved via WIP\_CONTENT\.ProductID\)
- LotNo = component lot number from WIP\_CONTENT\_DETAIL

If the record exists, the system updates it:

- Quantity = CumulativeConsumedQty \(set to current cumulative, not incremented\)
- UomCode = ComponentUomCode

If the record does not exist, the system creates one:

- ParentProductID = WIP\_ORDER\.ProductID
- ParentLotNo = active produced lot number
- ProductID = ComponentProductID
- LotNo = ComponentLotNo
- Quantity = CumulativeConsumedQty
- UomCode = ComponentUomCode
- Active = 1

For each component lot, the system inserts one GENEALOGY\_DETAIL row capturing the per\-event context:

- GenealogyID = ID retained from Step 2
- Quantity = EventConsumedQty \(this report's delta, not cumulative\)
- UomCode = ComponentUomCode
- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- WorkCenter = current Work Centre
- WipComponentID = WipComponentID from Step 1
- ReasonCode = NULL
- GENEALOGY\_DETAIL is always appended — multiple reporting events against the same component lot create multiple detail rows linked to the same GENEALOGY header\.

This step has no dependency on Op N\+1 allocation and runs on every Report Production event including the last operation\. 

SUBP\.52 concludes\.

Implementation note:   
The above writes can be performed directly against the GENEALOGY and GENEALOGY\_DETAIL tables, or via the standard Apriso AddGenealogy\_v2 Business Component 

## <a id="_Toc227248401"></a><a id="_Toc227756181"></a>SUBP\.53 \- Allocate Quantity to Op N\+1

### <a id="_Toc227248402"></a>Description

Routes the produced quantity forward based on the WIP Batch Splitting mode\. Called only when this is not the last operation in the routing — the last\-operation check is performed by the SUBP\.50 orchestrator \(TEST\.50\.A\) before this sub\-process is invoked\. For Mode 1 and Mode 3, reads the destination sequence and creates or updates WIP\_CONTENT and WIP\_LOT\_NO\_STATUS at Op N\+1\. For Mode 2, generates a new child lot, allocates it to Op N\+1, and writes lot\-split Genealogy\. Component Genealogy is written by SUBP\.52 and is not repeated here\.

### <a id="_Toc227248403"></a>Triggers

- Called from SUBP\.50 after TEST\.50\.A confirms this is not the last operation\.

### <a id="_Toc227248405"></a>Workflow

[IMAGE REMOVED]

Figure 17 Workflow \- SUBP\.53 \- Allocate Quantity to Op N\+1

#### TEST\.53\.A \- WIP Batch Splitting mode?

Test the system reads BATCH\_SPLITTING\_MODE from session context\. This sub\-process is only called when the operation is not the last in the routing \(guaranteed by TEST\.50\.A in the orchestrator\)

- If @BatchSplittingMode session value = 1 \(Full Production Only\), proceed to PROC\.53\.20, then TEST\.53\.C
- If @BatchSplittingMode session value = 2 \(Partial with New WIP Batch\), proceed to PROC\.53\.30, then PROC\.53\.31
- If @BatchSplittingMode session value = 3 \(Partial with Same WIP Batch\), proceed to PROC\.53\.20, then TEST\.53\.C

#### PROC\.53\.20 \- Read destination operation sequence

Runs for Mode 1 and Mode 3 only \(routed here from TEST\.53\.A\)\. The system reads the destination operation sequence: 

- DestinationOprSequenceNo from WIP\_OPERATION\_SEQUENCE where OprSequenceNo = current and SequenceType = "NEXT"\. 

The system retains DestinationOprSequenceNo in session context for use by TEST\.53\.C, PROC\.53\.21, PROC\.53\.22, TEST\.53\.D, and PROC\.53\.23\.

Proceeds to TEST\.53\.C\.

#### TEST\.53\.C \- WIP\_CONTENT at Op N\+1 exists for this lot?

The system checks whether a WIP\_CONTENT record at Op N\+1 with a corresponding WIP\_CONTENT\_DETAIL row for the active lot already exists\. Identification:

- WIP\_CONTENT\.WipOrderNo, WipOrderType = current order context
- WIP\_CONTENT\.OprSequenceNo = DestinationOprSequenceNo \(from PROC\.53\.20\)
- WIP\_CONTENT\.WipContentStatus = 2 \(Finished Goods\)
- WIP\_CONTENT\.WipContentClass = 1 \(Good\)
- WIP\_CONTENT\.ReasonCode IS NULL
- WIP\_CONTENT\.ProductID = WIP\_ORDER\.ProductID

If a matching WIP\_CONTENT row exists, the system then checks whether a WIP\_CONTENT\_DETAIL row exists for the active produced lot under that header:

- WIP\_CONTENT\_DETAIL\.WipContentID = WIP\_CONTENT\.ID
- WIP\_CONTENT\_DETAIL\.LotNo = active produced lot
- WIP\_CONTENT\_DETAIL\.ProductID = WIP\_ORDER\.ProductID

Routing:

- If neither the WIP\_CONTENT header nor the WIP\_CONTENT\_DETAIL row exists — first allocation of any lot to Op N\+1, the system proceeds to PROC\.53\.21 \(full create\)\.
- If both the WIP\_CONTENT header and the WIP\_CONTENT\_DETAIL row exist for this lot — Mode 3 subsequent partial report, the system proceeds to PROC\.53\.22\.

#### PROC\.53\.21 \- Create WIP\_CONTENT at Op N\+1

Executed when no WIP\_CONTENT record exists for the active lot at Op N\+1 \(from TEST\.53\.C NO path\)\. Applies to Mode 1 \(always\) and Mode 3 first partial report\. 

Step 1: Locate or create the WIP\_CONTENT header\. 

If TEST\.53\.C found a WIP\_CONTENT header for Op N\+1 \(header exists, detail row missing for this lot\), the system uses that header's ID\. Otherwise, the system creates a new WIP\_CONTENT row:

- WipOrderNo, WipOrderType = current order context
- OprSequenceNo = DestinationOprSequenceNo
- WipContentStatus = 2 \(Finished Goods\)
- WipContentClass = 1 \(Good\)
- ReasonCode = NULL
- ProductID = WIP\_ORDER\.ProductID
- UomCode = WIP\_ORDER\.UomCode 
- WipComponentID = NULL \(finished\-good content; not tied to a BOM component\) 
- QuantityAllocated = reported good quantity
- TotalProcessed = 0 
- OutputBalance = 0 

If the header already existed \(reuse path\), the system updates it instead:

- QuantityAllocated = QuantityAllocated \+ reported good quantity

The system retains the resulting WIP\_CONTENT\.ID\.

Step 2: Create the WIP\_CONTENT\_DETAIL row for the active lot\. The system inserts:

- WipContentID = ID retained from Step 1
- ProductID = WIP\_ORDER\.ProductID
- LotNo = active produced lot
- UOMCode = WIP\_ORDER\.UomCode
- TotalProcessed = 0 \(no production at Op N\+1 yet; will be populated when Op N\+1 reports\)
- OutputBalance = 0
- Active = 1

Proceeds to TEST\.53\.D\.

#### PROC\.53\.22 \- Update WIP\_CONTENT at Op N\+1

Executed when a WIP\_CONTENT record already exists for the active lot at Op N\+1 \(from TEST\.53\.C YES path\)\. Applies to Mode 3 only — subsequent partial reports accumulate at Op N\+1 under the same lot \(merge behaviour\)\. 

The system updates the existing record: 

- QuantityAllocated = QuantityAllocated \+ reported good quantity\. 

The WIP\_CONTENT\_DETAIL row is not updated by this procedure — its TotalProcessed and OutputBalance are populated only when production is reported at Op N\+1 in a subsequent SUBP\.50 cycle

Proceeds to TEST\.53\.D\.

#### TEST\.53\.D \- WIP\_LOT\_NO\_STATUS at Op N\+1 exists for this lot?

The system checks whether a WIP\_LOT\_NO\_STATUS row exists for the active lot at Op N\+1:

- WipOrderNo, WipOrderType = current order context
- OprSequenceNo = DestinationOprSequenceNo
- LotNo = active produced lot
- ProductID = WIP\_ORDER\.ProductID
- StepSequenceNo IS NULL \(operation\-level row, not step\-level\) 

Routing:

- If no such record exists, the system proceeds to PROC\.53\.23\.
- If a record already exists \(Mode 3 subsequent report\), no write needed; SUBP\.53 concludes\.

#### PROC\.53\.23 \- Create WIP\_LOT\_NO\_STATUS at Op N\+1

Executed when no WIP\_LOT\_NO\_STATUS record exists for the active lot at Op N\+1 \(from TEST\.53\.D NO path\)\. The system creates one row:

- WipOrderNo = current WipOrderNo
- WipOrderType = current WipOrderType
- OprSequenceNo = DestinationOprSequenceNo
- StepSequenceNo = NULL
- LotNo = active lot
- ProductID = WIP\_ORDER\.ProductID
- ProgressStatus = 33 \(New\)\. 

SUBP\.53 concludes\.

#### PROC\.53\.30 \- Generate child lot and allocate to Op N\+1

Runs for Mode 2 only \(routed here from TEST\.53\.A\)\. Generates a new child lot, registers it with the Process Order, and allocates the reported good quantity to that lot at Op N\+1\.

Step 1: Generate the child lot number and create the LOT\_NO record\. The system invokes the standard Apriso CreateLotNumber Business Component with:

- ProductID = WIP\_ORDER\.ProductID
- GenerateLot = TRUE
- UsePartnerLot = FALSE
- LotNo = NULL \(let the BC generate using the LOT\_NO sequence\)

The BC creates a new LOT\_NO record using the configured LOT\_NO sequence \(prefix configurable, default "L"\) and returns the generated lot number as CreatedLotNo\. The system retains ChildLotNo = CreatedLotNo for use in subsequent steps\.

If the system is implemented with raw table writes instead of the BC, the LOT\_NO row must be created with the following columns:

- LotNo = ChildLotNo \(generated via the LOT\_NO sequence in the SEQUENCE table\)
- ProductID = WIP\_ORDER\.ProductID
- Active = 1

Step 2: Create the WIP\_ORDER\_LOT row linking the child lot to the Process Order\. The system inserts:

- WipOrderNo = current WipOrderNo
- WipOrderType = current WipOrderType
- LotNo = ChildLotNo
- ProductID = WIP\_ORDER\.ProductID
- OrderQuantity = reported good quantity
- PrimaryLotNo = 0 \(this is a child lot, not the primary order lot\)

The PK \(WipOrderNo, WipOrderType, LotNo, ProductID\) is satisfied by the four required columns\.

Step 3: Resolve DestinationOprSequenceNo\.

The system reads WIP\_OPERATION\_SEQUENCE\.DestinationOprSequenceNo for the current operation where SequenceType = "NEXT"\. The same single\-NEXT constraint and error\-handling described in PROC\.53\.20 apply here

Step 4: Locate or create WIP\_CONTENT header at Op N\+1\.

The same upsert pattern as PROC\.53\.21 Step 1 applies\. The system queries for an existing WIP\_CONTENT header at Op N\+1 with \(WipOrderNo, WipOrderType, OprSequenceNo, WipContentStatus = 2, WipContentClass = 1, ReasonCode IS NULL, ProductID = WIP\_ORDER\.ProductID\)\. 

- If found, increment QuantityAllocated; 
- if not, insert with
- QuantityAllocated = reported good quantity
- TotalProcessed = 0
- OutputBalance = 0
- UomCode = WIP\_ORDER\.UomCode
- WipComponentID = NULL\. 

Retain the resulting WIP\_CONTENT\.ID\.

Step 5: Create WIP\_CONTENT\_DETAIL for the child lot at Op N\+1\. The system inserts:

- WipContentID = ID retained from Step 4
- ProductID = WIP\_ORDER\.ProductID
- LotNo = ChildLotNo
- UOMCode = WIP\_ORDER\.UomCode
- TotalProcessed = 0
- OutputBalance = 0
- Active = 1

Step 6: Create WIP\_LOT\_NO\_STATUS for the child lot at Op N\+1\. The system inserts:

- WipOrderNo, WipOrderType = current order context 
- OprSequenceNo = DestinationOprSequenceNo
- StepSequenceNo = NULL 
- LotNo = ChildLotNo
- ProductID = WIP\_ORDER\.ProductID
- ProgressStatus = 33 \(New\)

Proceeds to PROC\.53\.31\.

#### PROC\.53\.31 \- Write lot\-split Genealogy

Runs for Mode 2 only \(routed here from PROC\.53\.30\)\. Records the parent\-to\-child lot relationship in GENEALOGY and the operation context in GENEALOGY\_DETAIL\. 

Step 1: Insert the GENEALOGY row\. The system inserts one GENEALOGY record:

- ParentProductID = WIP\_ORDER\.ProductID
- ParentLotNo = active \(parent\) lot number
- ProductID = WIP\_ORDER\.ProductID
- LotNo = ChildLotNo \(from PROC\.53\.30\)
- Quantity = reported good quantity
- UomCode = WIP\_ORDER\.ProductID \-> PRODUCT\.DefaultUomCode
- Active = 1

Each Mode 2 partial report produces a unique child lot, so the \(Parent, Child\) lot pair is always distinct — no upsert is needed for this insert\. The system retains the new GENEALOGY\.ID\.

Step 2: Insert the GENEALOGY\_DETAIL row\. The system inserts one GENEALOGY\_DETAIL row:

- GenealogyID = ID retained from Step 1
- Quantity = reported good quantity
- UomCode = WIP\_ORDER\.ProductID \-> PRODUCT\.DefaultUomCode
- WipOrderNo, WipOrderType, OprSequenceNo = current operation context \(this is Op N — where the lot split was executed, not Op N\+1\)
- WorkCenter = current work center
- ReasonCode = NULL
- WipComponentID = NULL

This step captures the operation context of the lot split — which operator at which Work Centre at which operation generated the child lot\. Without this row, the GENEALOGY header alone loses the per\-event context\.

Implementation note: The pair of writes can also be performed via the standard Apriso AddGenealogy\_v2 Business Component, which encapsulates the GENEALOGY \+ GENEALOGY\_DETAIL pattern and writes transaction history automatically\. Recommend the BC route for consistency with PROC\.52\.30 \(Component Genealogy\)\.

SUBP\.53 concludes\.

## <a id="_Toc227248406"></a><a id="_Toc227756182"></a>SUBP\.54 \- Send ERP Outbound Messages

### <a id="_Toc227248407"></a>Description

Fires all ERP outbound messages triggered by a Report Production event: Operation Confirmation \(always\), backflush Goods Issue \(conditional on bulk components\), and Goods Receipt \(conditional on last operation with all lots declared\)\.

### <a id="_Toc227248408"></a>Triggers

- Called from SUBP\.50 after SUBP\.53 completes\.

### <a id="_Toc227248410"></a>Workflow

[IMAGE REMOVED]

Figure 18 Workflow \- SUBP\.54 \- Send ERP Outbound Messages

#### PROC\.54\.10 \- Send Operation Confirmation

The system calculates RunningTime as the sum of LITE\_LABOR\.DurationInSeconds for all records where WipOrderNo, WipOrderType, and OprSequenceNo match the current operation and LaborStatus = 2 \(Inactive\)\. 

Step 1: Calculate RunningTime

The system calculates RunningTime as the sum of the durations of all LITE\_LABOR intervals tied to the current operation:

- Closed intervals: sum of LITE\_LABOR\.DurationInSeconds for all rows where WipOrderNo, WipOrderType, OprSequenceNo match the current operation and LaborStatus = 2 \(Inactive\)\.
- Active interval \(if one exists\): \(current UTC − LITE\_LABOR\.StartTime\) for the row where LaborStatus = 1 \(Active\) and the same key\.

RunningTime = sum of closed durations \+ active interval elapsed, expressed in seconds\.

Step 2: Build the per\-product ProductionList

The system reads WIP\_CONTENT for the current operation:

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context
- WipContentStatus = 2 \(Finished Goods\)
- WipContentClass IN \(1, 3\) \(Good and Scrapped\)

For each distinct ProductID returned, the system creates one ProductionList entry:

- ProductNo = WIP\_CONTENT\.ProductID → PRODUCT\.ProductNo
- ProductRevision = WIP\_CONTENT\.ProductID → PRODUCT\.ProductRevision
- UOM = WIP\_CONTENT\.ProductID → PRODUCT\.DefaultUomCode
- Good = sum of WIP\_CONTENT\_DETAIL\.TotalProcessed across detail rows whose parent WIP\_CONTENT has WipContentClass = 1 and matches this ProductID
- Scrap = sum of WIP\_CONTENT\_DETAIL\.TotalProcessed across detail rows whose parent WIP\_CONTENT has WipContentClass = 3 and matches this ProductID

Step 3: Resolve per\-message field values from the interface contract

The system resolves the top\-level message fields:

- Facility = WIP\_ORDER\.ReleasedFacility
- ProcessOrder = WIP\_ORDER\.WipOrderNo
- Operation = WIP\_OPERATION\.OprSequenceNo
- WorkCenter = WIP\_OPERATION\.WorkCenter
- RunningTime = value from Step 1
- ProductionList = array from Step 2

Step 4: Invoke ERP\.OUT\.10\.

The system executes ERP\.OUT\.10 in asynchronous mode with the field values from Step 3\.

Proceeds to TEST\.54\.A\.

#### TEST\.54\.A \- Backflush components exist?

Test the system reads WIP\_COMPONENT for all records linked to this operation\. For each record, reads PRODUCT via WIP\_COMPONENT\.ComponentID → COMPONENT\.ProductID → PRODUCT and checks PRODUCT\.LotTrackingCode

- If LotTrackingCode = 0 \(Bulk\) — backflush component, proceed to PROC\.54\.20, then TEST\.54\.B
- If no bulk components exist, proceed to TEST\.54\.B

#### PROC\.54\.20 \- Calculate and send backflush Goods Issue

For each bulk component at the current operation, the system calculates the backflushed consumption quantity proportional to this report event's output, and sends a single ERP\.OUT\.30 \(Goods Issue\) message to ERP carrying all bulk components in one consolidated ComponentList\[\]

Step 1: Build the bulk component list for the current operation\. The system reads WIP\_COMPONENT rows where:

- WipOrderNo, WipOrderType, OprSequenceNo = current operation context 
- The component product is bulk\-tracked: resolved via WIP\_COMPONENT\.ComponentID \-> COMPONENT\.ProductID \-> PRODUCT\.LotTrackingCode = 0

For each such row, the system retains:

- WipComponentID = WIP\_COMPONENT\.ID
- ComponentProductID = WIP\_COMPONENT\.ComponentID \-> COMPONENT\.ProductID
- IssuedQuantity = WIP\_COMPONENT\.IssuedQuantity 
- WipComponentUomCode = WIP\_COMPONENT\.UOMCode

If the resulting list is empty, PROC\.54\.20 concludes immediately and the orchestrator proceeds to TEST\.54\.B with no Goods Issue message sent\.

Step 2: Calculate BackflushQty per component for this report event\. For each bulk component from Step 1, the system calculates:

- BackflushQty = IssuedQuantity × \(reportedGoodQty \+ reportedScrapQty\) ÷ WIP\_ORDER\.OrderQuantity

If WIP\_ORDER\.OrderQuantity = 0 or NULL, the procedure skips this component and writes a warning to the application log\. \(Order quantity should never be zero for a released order, but defensive handling avoids a divide\-by\-zero exception\.\) 

Step 3: Resolve the per\-component target UOM and convert quantity if required\. For each bulk component, the system resolves:

- TargetUomCode = ComponentProductID \-> PRODUCT\.DefaultUomCode

If WipComponentUomCode = TargetUomCode, the system uses BackflushQty as\-is for the message\.

If WipComponentUomCode \!=  TargetUomCode, the system converts BackflushQty from the WIP\_COMPONENT UOM to the product's default UOM using the standard Apriso UOM conversion lookup \(PRODUCT\_UOM table, or the ConvertUOM Business Component\)\. The converted value is used for the message\.

If no conversion exists between the two UOMs, the procedure raises an error and aborts the Goods Issue send\. The error is propagated to the operator with the message: "Error\! Goods Issue cannot be sent\. UOM conversion missing for component \{ProductNo\} from \{WipComponentUomCode\} to \{TargetUomCode\}\."

Step 4: Resolve the top\-level message fields\. The system resolves the top\-level fields once for the consolidated message:

- Action = "CONSUMED" 
- Facility = WIP\_ORDER\.ReleasedFacility
- Warehouse = WAREHOUSE\.SAPWarehouse for the warehouse record where WAREHOUSE\.Facility = WIP\_ORDER\.ReleasedFacility and WarehouseType = 8 \(Production Warehouse\)\. If no matching warehouse is found, Warehouse = NULL\. 
- ProcessOrder = WIP\_ORDER\.WipOrderNo
- SequenceNo = WIP\_OPERATION\.OprSequenceNo 
- WorkCenter = WIP\_OPERATION\.WorkCenter 

Step 5:  Build the ComponentList\[\] payload\. For each bulk component from Step 1 \(with the BackflushQty from Step 2 and the converted quantity from Step 3\), the system builds one ComponentList entry:

- ProductNo = ComponentProductID \-> PRODUCT\.ProductNo
- ProductRevision = ComponentProductID \-> PRODUCT\.ProductRevision
- LotNo = NULL \(bulk components are not lot\-tracked; the interface contract permits LotNo to be empty for non\-lot\-tracked components\)
- UOM = TargetUomCode \(from Step 3\)
- Quantity = converted BackflushQty \(from Step 3\)

Step 6: Invoke ERP\.OUT\.30\. The system executes ERP\.OUT\.30 in asynchronous mode with the field values from Step 4 and the ComponentList\[\] from Step 5\. 

Proceeds to TEST\.54\.B

#### TEST\.54\.B \- Last operation in the routing with all lots Declared

Test the system reads WIP\_OPERATION\_SEQUENCE for SequenceType = "END" on the current OprSequenceNo

- If no last operation, SUBP\.54 concludes \(no Goods Receipt\)
- If such a record exists checks whether all WIP\_CONTENT records for this operation where WipContentStatus = 2 \(Finished Goods\) and WipContentClass = 1 \(Good\)  and checks  QuantityAllocated \. Component and scrap records are excluded
- If any QuantityAllocated > 0, SUBP\.54 concludes \(remaining lot qty still to declare\)
- If all = 0, proceed to PROC\.54\.30

#### PROC\.54\.30 \- Send Goods Receipt

For each produced lot of the Process Order, the system sends one ERP\.OUT\.40 \(Goods Receipt\) outbound message to ERP\. The full message contract is defined in Batch Manufacturing Accelerator – DDS – INT – Goods Receipt \(ERP\.OUT\.40\) v0\.1; this procedure prepares the inputs and invokes the interface\.

Step 1: Build the produced\-lot list\. The system reads WIP\_ORDER\_LOT for the current Process Order:

- WipOrderNo, WipOrderType = current order context\.

For each WIP\_ORDER\_LOT row, the system retrieves the per\-lot quantity produced at the END operation by joining to WIP\_CONTENT\_DETAIL via WIP\_CONTENT:

- WIP\_CONTENT\.WipOrderNo, WipOrderType = current order
- WIP\_CONTENT\.OprSequenceNo = the END operation \(from TEST\.54\.B context\)
- WIP\_CONTENT\.WipContentStatus = 2 \(Finished Goods\)
- WIP\_CONTENT\.WipContentClass = 1 \(Good\)
- WIP\_CONTENT\.ReasonCode IS NULL
- WIP\_CONTENT\_DETAIL\.LotNo = the lot from this WIP\_ORDER\_LOT row
- WIP\_CONTENT\_DETAIL\.ProductID = WIP\_ORDER\.ProductID
- LotProducedQuantity = WIP\_CONTENT\_DETAIL\.TotalProcessed

Lots where LotProducedQuantity = 0 or NULL are excluded \(these are lots that exist on the order but did not carry production through to the END operation\)\.

Step 2: Resolve per\-message field values from the interface contract\. For each lot from Step 1, the system resolves:

- Facility = WIP\_ORDER\.ReleasedFacility
- Warehouse = WAREHOUSE\.SAPWarehouse for the warehouse record where WAREHOUSE\.Facility = WIP\_ORDER\.ReleasedFacility and WarehouseType = 8 \(Production Warehouse\)\. If no matching warehouse is found, Warehouse = NULL\.
- ProcessOrder = WIP\_ORDER\.WipOrderNo
- ProducedProduct = WIP\_ORDER\.ProductID \-> PRODUCT\.ProductNo
- ProductRevision = WIP\_ORDER\.ProductID \-> PRODUCT\.ProductRevision
- LotNo = the lot from this WIP\_ORDER\_LOT row 
- UOM = WIP\_ORDER\.ProductID \-> PRODUCT\.DefaultUomCode
- Quantity = LotProducedQuantity from Step 1 \(per\-lot produced quantity at the END operation\)

Step 3: Invoke ERP\.OUT\.40 once per produced lot\.

For each lot from Step 1, the system executes ERP\.OUT\.40 in asynchronous mode with the field values from Step 2\.

- In Mode 1 and Mode 3, the produced\-lot list contains exactly one lot — the parent lot — and ERP\.OUT\.40 fires once\. 
- In Mode 2, the list contains every child lot that received production at the END operation, and ERP\.OUT\.40 fires once per child\. 

The parent lot is included in the list only if it itself carried produced quantity to the END operation \(rare in Mode 2, common in Mode 1 and Mode 3\)\.

SUBP\.54 concludes\.

## <a id="_Toc227756183"></a>SUBP\.60 – Validate Labor Tracking 

### Description

Validates that at least one Operator is clocked in at the current work center\. Called from the action flow only when LaborTrackingMode = ENABLED \(session context loaded at SUBP\.05\)\. 

### Assumptions

### Triggers

- Triggered by SUBP\.20 when an operator is attempting to start an operation\.
- Triggered by SUBP\.30 when an operator is attempting to pause an operation\.
- Triggered by SUBP\.40 when an operator is attempting to resume an operation\.
- Triggered by SUBP\.50 when an operator is attempting to complete an operation\.  

### Workflow

[IMAGE REMOVED]

Figure 19 Workflow \- SUBP\.60 \- Validate Labor Tracking

 

#### TEST\.60\.A \- Labor Tracking Enabled?

Test checks the session variable, which stores information on whether the  @LaborTrackingMode is enabled for the current facility 

- If Labor tracking is enabled, navigate to TEST\.60\.B for further labor tracking validation\.
- Else, exit processing\.

#### TEST\.60\.B \- Operator clocked in at Work Center?

Test the system reads LABOR for any record where LABOR\.LaborStatus = 1 \(Active\) and LABOR\.WorkCenter = current work center\.

- If no such record exists, throw the following error: "ERROR\! Action cannot be performed\. No Operator is currently clocked in at this Work Centre\. At least one Operator must be clocked in before any execution action can be performed\."
- If at least one such record exists, proceed SUBP\.60 exits with validation pass and the calling sub\-process proceeds

## <a id="_Toc227074602"></a><a id="_Toc227756184"></a>SUBP\.65 \- Labor Tracking Control

### <a id="_Toc227074603"></a>Description

Validates that at least one Operator is clocked in at the current Work Centre and, when validation passes, records or closes an operation\-level LABOR record depending on the action type received\. 

Called from the action flow only when @ = ENABLED \(session context loaded at SUBP\.05\)\. 

### <a id="_Toc227074604"></a>Triggers

- Called from the POC040 action flow when @LaborTrackingMode  session value = ENABLED\. Action type \(START, HOLD, RESUME, REPORT, COMPLETE\) is passed as an input parameter\.

### <a id="_Toc227074606"></a>Workflow

[IMAGE REMOVED]

Figure 20 Workflow \- SUBP\.65 \- Labor Tracking Gate

#### TEST\.65\.A \- Operator clocked in at Work Center?

Test the system reads LABOR for any record where LABOR\.LaborStatus = 1 \(Active\) and LABOR\.WorkCenter = current work center\. 

- If no such record exists, the system returns error: "Error\! Action cannot be performed\. No Operator is currently clocked in at this work center\. At least one Operator must be clocked in before any execution action can be performed\."
- If at least one such record exists — TEST\.65\.B

#### TEST\.65\.B \- Route by action type

Test the system reads the Action type input parameter

- If Action type = START or RESUME, then PROC\.65\.10
- If Action type = HOLD or COMPLETE, then PROC\.65\.20

#### PROC\.65\.10\- Create LABOR record for operation

Triggered on START and RESUME\. 

The system creates one LABOR record for the current operation:

- EmployeeID = current user
- WorkCenter = current work center
- WipOrderNo = current WipOrderNo
- WipOrderType = current WipOrderType
- OprSequenceNo = current OprSequenceNo
- Facility = current Facility
- StartTime = current UTC date and time
- LaborStatus = 1 \(Active\)

And exit SUBP\.65 with validation pass\.

#### PROC\.65\.20 \- Close active LABOR record for operation

Triggered on HOLD and COMPLETE\. 

The system reads LABOR for the record where:

- EmployeeID = current user
- WipOrderNo = current WipOrderNo
- WipOrderType = current WipOrderType
- OprSequenceNo = current OprSequenceNo
- LaborStatus = 1 \(Active\)\. 

The system updates that record: 

- EndTime = current UTC date and time
- LaborStatus = 2 \(Inactive\)

SUBP\.65 exits with a validation pass\.

## <a id="_Toc227756185"></a>SUBP\.70 – Validate Order Operation Status

### Description

A common set of validations for buttons on the Process Order Execution screen to ensure that the order and operation statuses are in a valid state based on attempted action\.

### Triggers

- Triggered by SUBP\.20 when an operator is attempting to start an operation\.
- Triggered by SUBP\.30 when an operator is attempting to pause an operation\.
- Triggered by SUBP\.40 when an operator is attempting to resume an operation\.
- Triggered by SUBP\.50 when an operator is attempting to complete an operation\.  

### Workflow

[IMAGE REMOVED]

Figure 21 Workflow \- SUBP\.70 \- Validate Order Operation Status

#### TEST\.70\.A – Action valid?

- Check that a valid action was provided\.
	- Valid actions include the following:
		- START
		- PAUSE
		- RESUME
		- COMPLETE
	- If the action provided is invalid, throw the following error: “ERROR\! Invalid operation status change action provided\.”

#### TEST\.70\.B – Order in valid state?

- Validate the current order status based on the provided action\.
	- Action = START
		- Order status must be equal to 1 – New 
	- Action = PAUSE
		- Order status must be equal to 2 – Started
	- Action = RESUME
		- Order status must be equal to 2 – Started
	- Action = COMPLETE
		- Order status must be equal to 2 – Started
	- If any of the above validations fail, throw the following error: “ERROR\! Order cannot be started because the order is in an invalid state\.”

#### TEST\.70\.C – Operation in valid state?

- Validate the current operation status and operation progress status based on the provided action\.
	- Action = START
		- Operation status must be equal to 1 – New 
	- Action = PAUSE
		- Operation status must be equal to 4 – Started
		- Operation progress status must be equal to 21 – In Progress
	- Action = RESUME
		- Operation status must be equal to 4 – Started
		- Operation progress status must be equal to 29 – Paused
	- Action = COMPLETE
		- Operation status must be equal to 4 – Started
		- Operation progress status must be equal to 21 – In Progress
	- If any of the above validations fail, throw the following error: “ERROR\! Operation cannot be started because it is in an invalid state\.”

## <a id="_Toc227756186"></a>SUBP\.80 – Complete Operation

### Description

Displays a confirmation dialog, validates that all lots are fully declared and all upstream operations are complete, marks the operation as Completed, closes the active LITE\_LABOR interval, updates WIP\_LOT\_NO\_STATUS, and completes the Process Order and sends ERP\.OUT\.20 COMPLETED if this is the last operation\.

### Triggers

Operator confirms the Complete Operation confirmation dialog on POC040\. Called after SUBP\.65 passes when LABOR\_TRACKING\_MODE = ENABLED \(session\), or directly when LABOR\_TRACKING\_MODE = DISABLED

### Workflow

[IMAGE REMOVED]

Figure 22 Workflow \- SUBP\.80 \- Complete Operation

#### TEST\.80\.A \- All lots fully declared?

Test the system reads WIP\_CONTENT for all records linked to this operation \(WipOrderNo, WipOrderType, OprSequenceNo\) where WipContentStatus = 2 \(Finished Goods\), and WipContentClass = 1 \(Good\)\. 

The system checks whether QuantityAllocated is greater than zero:

- If any record has QuantityAllocated > 0, system returns error: "Error: Operation cannot be completed\. Not all lot quantities have been declared\. Report production for all remaining lots before completing\."
- If all records have QuantityAllocated = 0, proceed to TEST\.80\.B

#### TEST\.80\.B \- All previous operations complete?

Test the system navigates the routing chain backwards from the current operation using WIP\_OPERATION\_SEQUENCE\. Starting from the current OprSequenceNo, the system follows PREVIOUS links \(SequenceType = "PREVIOUS"\) until reaching the first operation \(SequenceType = "FIRST"\)\. 

For each operation in the chain, the system reads WIP\_OPERATION\.OperationStatus:

- If any such operation has OperationStatus not equal to 5 \(Completed\), then system returns error: "Error\! Operation cannot be completed\. One or more upstream operations have not been completed\."
- If all preceding operations have OperationStatus = 5\(Completed\), proceed to PROC\.80\.10

#### PROC\.80\.10 \- Update Operation to Completed

The system updates WIP\_OPERATION for the record identified by WipOrderNo, WipOrderType, and OprSequenceNo: 

- OperationStatus =  5\(Completed\)
- ActualCompletionDate = current UTC date and time\. 

#### PROC\.80\.20 – Close Active Operation Labor 

The system closes the current active LITE\_LABOR record for this operation \(LaborStatus = 1\): 

- EndTime = current UTC date and time
- LaborStatus = 2 \(Inactive\)
- DurationInSeconds = EndTime \- StartTime in seconds\. 

#### PROC\.80\.30 – Update Lot Status to Completed

The system updates WIP\_LOT\_NO\_STATUS for all records at this operation \(WipOrderNo, WipOrderType, OprSequenceNo\) where ProgressStatus is not already 36 \(Completed\): 

- ProgressStatus = 36 \(Completed\)\.

#### TEST\.80\.C \- Last operation of the Process Order?

Test the system reads WIP\_OPERATION for all operations belonging to this Process Order and checks whether all records have OperationStatus = 3 \(Completed\) following the update in PROC\.80\.40

- If any operation has OperationStatus not equal to 5 \(Completed\), complete SUBP\.80 
- If all operations have OperationStatus = 5 \(Completed\), PROC\.80\.40

#### PROC\.80\.40 \- Update Process Order to Completed

The system updates WIP\_ORDER for the record identified by WipOrderNo and WipOrderType:

- WorkOrderStatus = 5 \(Completed\)
- ActualCompletionDate = current UTC date and time\.

#### PROC\.80\.50 \- Send Process Order Status Update

The system executes the Process Order Status Update outbound interface \(ERP\.OUT\.20\) in asynchronous mode: 

- Facility = WIP\_ORDER\.ReleasedFacility
- ProcessOrder = WipOrderNo \(context\)
- Status = "COMPLETED"
- EventTime = current UTC date and time\.

# <a id="_Toc227756187"></a>Open Points

ID

Open Point Description

Responsible

Due Date

Status

<a id="_Toc226106311"></a>Table 4 Open Points

# <a id="_Toc227756188"></a>References

1. Document Name\.docx – document description, Company

Signature Block

Document:

Version:

Modified:

2026\-04\-28

The document has been reviewed by:

Name

Company

Title / Role

Date / Signature

The document has been approved by:

Name

Company

Title / Role

Date / Signature

Changes to the document and its contents, made after the document has been approved, will be treated according to the Change Control procedure and needs to be accompanied by a Change Order Form\.

All Contents Copyright 2026 Andea Solutions\. All Rights Reserved\.

[IMAGE REMOVED]

__Andea Solutions  Sp\. z o\.o\.__

ul\. Kapelanka 42B, 30\-347 Krakow 

NIP 676\-245\-53\-86

www\.andea\.com

