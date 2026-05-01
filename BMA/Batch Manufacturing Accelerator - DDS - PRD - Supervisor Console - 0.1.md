<!-- dds_to_md.py output | source: Batch Manufacturing Accelerator - DDS - PRD - Supervisor Console - 0.1.docx | date: 2026-04-29 -->

> **[CONVERSION REMARKS]**
>
> - mammoth warning: An unrecognised element was ignored: w:fldSimple
> - mammoth warning: An unrecognised element was ignored: v:fill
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
> - mammoth warning: Unrecognised paragraph style: List Bullet (Style ID: ListBullet)
> - mammoth warning: Unrecognised paragraph style: Figure (Style ID: Figure)
> - mammoth warning: Unrecognised paragraph style: caption (Style ID: Caption)
> - mammoth warning: Unrecognised paragraph style: List Bullet 2 (Style ID: ListBullet2)
> - mammoth warning: Unrecognised paragraph style: Bibliography (Style ID: Bibliography)
> - Embedded images detected in source document. mammoth cannot convert images -- they have been dropped. Review the original document for any diagrams or screenshots.
> - Merged table cells in the source document are flattened by mammoth. Verify complex tables (e.g. action flow, data model) against the original docx to ensure no data was lost.

---
- Batch Manufacturing Accelerator

Supervisor Console

[IMAGE REMOVED]

*Document Version:*

*Last Modified:*

*0\.1*

*2026\-04\-29*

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

2026\-02\-20

0\.1

Initial version

Szymon Turek

2026\-04\-20

0\.1

Document reviewed; comments and improvement suggestions added\.

Magdalena Janik

Contents

[1	Introduction	5](#_Toc228373975)

[1\.1	Modular Architecture	5](#_Toc228373976)

[1\.2	Prerequisites	5](#_Toc228373977)

[1\.3	Assumptions	5](#_Toc228373978)

[2	Configuration	6](#_Toc228373979)

[2\.1	FlexPart configuration	6](#_Toc228373980)

[2\.2	Employee Role	6](#_Toc228373981)

[2\.3	Employee default Facility	6](#_Toc228373982)

[3	Workflow	6](#_Toc228373983)

[4	Screen Specification	7](#_Toc228373984)

[4\.1	Workflow	7](#_Toc228373985)

[4\.2	SCO010 Supervisor Console	7](#_Toc228373986)

[5	Business Logic	11](#_Toc228373987)

[5\.1	SCO010\.10 – Hold Process Order	11](#_Toc228373988)

[5\.2	TEST\.05 Reason Code provided?	12](#_Toc228373989)

[5\.3	TEST\.10 Status Valid?	12](#_Toc228373990)

[5\.4	PROC\.10 – Hold Process Order	12](#_Toc228373991)

[5\.5	SCO010\.20 – Release Process Order	13](#_Toc228373992)

[5\.6	TEST\.20 Status Valid?	14](#_Toc228373993)

[5\.7	PROC\.20 – Release Process Order	14](#_Toc228373994)

[5\.8	DPB Dispatching Board	14](#_Toc228373995)

[6	Open Points	14](#_Toc228373996)

[7	References	14](#_Toc228373997)

Figures

[Figure 1 Supervisor Console Workflow	7](#_Toc228373998)

[Figure 2 Example Screen Workflow	7](#_Toc228373999)

[Figure 3 SCO\_10 Supervisor Console	8](#_Toc228374000)

[Figure 4 SCO\_10\_10	12](#_Toc228374001)

[Figure 5 SCO\_10\_20	13](#_Toc228374002)

Tables

[Table 1 SCO010 Supervisor Console \- Grid	10](#_Toc228374003)

[Table 2 SCO010 \- Supervisor Console \- Grid Configuration	10](#_Toc228374004)

[Table 3 SCO010 Supervisor Console \- Other elements	11](#_Toc228374005)

[Table 4 Open Points	14](#_Toc228374006)

	

	

# <a id="_Toc228373975"></a>Introduction

Functionality described in this document is built mainly for users having Supervisor role to have visibility of all Process Order available in the system, as well to manage them\. Supervisors will have ability to execute multiple administration tasks against process orders in the solution\. During production, responsible personnel will be able to monitor progress and maintain production to ensure that the process runs smoothly and without disturbances\. Supervisors will have ability to:

- Prioritize Process Orders
- Change the Start Time & Completion Time of an Operation
- Changing the duration of the Operation
- Hold/Release Process Order
- Assigning Operation to the Machine

## <a id="_Toc228373976"></a>Modular Architecture

The console follows a __modular design__\. Each tab, header, and footer is an independent unit — with its own View, Operations, and Action Flows — that can be hosted by any screen that requires it\.

### Common Design Principles

All modules within the console conform to a shared set of design standards:

- Self\-contained Views, Operations, and Action Flows
- A standard set of External Variables: WorkCenter, WipOrderNo, WipOrderType, OprSequenceNo, StepNo, EmployeeID
- A common data model
- Common CSS class names

## <a id="_Toc228373977"></a>Prerequisites

- User has “MES\_Supervisor” role\. 
- User have a default Facility assigned\.

## <a id="_Toc228373978"></a>Assumptions

- All screens implement standard Andea styles\.
- All screen elements can be translated and support multi\-language setup\.
- One work center can have multiple machines\.
- This functionality will be used on regular PCs \(only desktop version\)\.

# <a id="_Toc228373979"></a>Configuration

## <a id="_Toc228373980"></a><a id="_Toc227756162"></a>FlexPart configuration

### Configuration Steps/Instructions

- Screen should be configured as Flex Part:
- Name: Supervisor Console
- Alias: SCO010
- Type: Screen
- Screen name: SCO010

## <a id="_Toc228373981"></a>Employee Role

In order to access the screen, operator should have the “MES\_ Supervisor” role assigned\. 

### Configuration Steps/Instructions

- Configurable through the Employee Maintenance M&M screen:
	- Chose desired employee and go to employee properties\.
	- Navigate to the Assignments tab\.
	- Select ‘Employee Roles’\.
	- Click the ‘Link’ Option\.
	- Find and select the “MES\_ Supervisor” role\.

## <a id="_Toc228373982"></a>Employee default Facility

Each employee must have configured default Facility\.

### Configuration Steps/Instructions

- Configurable through the Employee Maintenance M&M screen:
	- Chose desired employee and go to employee properties\.
	- Navigate to the Assignments tab\.
	- Click the ‘Link’ Option near Facility drop\-down\.
	- Find and select the Facility\.

# <a id="_Toc228373983"></a>Workflow

High\-level diagram that shows UI navigation between screens and popups\. It should not include processes, validations and subprocesses\. The purpose of the diagram is to provide overview of the system\. Start routing path has to include information about possible entry points: flexpart, other screen\. If multiple routings are possible from one element, for example multiple actions from one screen, each path from the element should include “Action Trigger” name\.

[IMAGE REMOVED]

<a id="_Toc228373998"></a>Figure 1 Supervisor Console Workflow

# <a id="_Toc228373984"></a>Screen Specification

## <a id="_Toc228373985"></a>Workflow

[IMAGE REMOVED]

<a id="_Toc228373999"></a>Figure 2 Example Screen Workflow

## <a id="_Toc228373986"></a>SCO010 Supervisor Console

This is the main screen and the entry point to the Supervisor Console functionality\. Screen will display list of Process Orders available in the Facility to which the supervisor belongs\.

### Mockup

[IMAGE REMOVED]

<a id="_Toc228374000"></a>Figure 3 SCO\_10 Supervisor Console

#### Grid

Element

Type

Details

OrderNo

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Multiple

- Data source: WIP\_ORDER\.WipOrderNo

Product

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Multiple

- Data source:  WIP\_ORDER\.ProductID \-> PRODUCT\.ID
- Display: PRODUCT\.ProductNo

Active Operation

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Single

- Data source: WIP\_OPERATION\.OprSequenceNo WHERE WIP\_OPERATION\.OperationStatus = 4 \(Started\)
- Display: Comma separated list\.

Work Center

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Multiple

- Data source: WIP\_OPERATION\.WorkCenter

Machine

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Multiple

- Data source: WIP\_REQ\_RESOURCE\.ResourceID \-> RESOURCE\_\.ID \-> EQUIPMENT\.ResourceID
- Display: Comma separated list of: EQUIPMENT\.Equipment

Batch

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Single

- Data source: WIP\_CONTENT \(WHERE WipContentStatus = 2 \- Finished Goods AND WipContentClass = 1 \-Good\) \-> WIP\_CONTENT\_DETAIL\.WipContentID
- Display: Comma separated list of: WIP\_CONTENT\_DETAIL\.LotNo

Qty\. Ordered

- Element Type: 
- Grid Column
- Data Type: 
- decimal
- Grid properties:
- Sortable
- Filter type: Range

- Data source: WIP\_ORDER\.OrderQuantity

Status

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Multiple

- Data source: WIP\_ORDER\.WorkOrderStatus
- Display: Medium translation

Operator

- Element Type: 
- Grid Column
- Data Type: 
- char
- Grid properties:
- Sortable
- Filter type: Single

- Data source: WIP\_OPERATION\.LastUpdatedBy \-> EMPLOYEE\.EmployeeNo
- Display: ISNULL\(EMPLOYEE\.Name, EMPLOYEE\.FamilyName \+ EMPLOYEE\.GivenName

Scheduled Start

- Element Type: 
- Grid Column
- Data Type: 
- Local Date time
- Grid properties:
- Sortable
- Filter type: Range

- Data source: WIP\_ORDER\.ScheduledStartDate

Scheduled End

- Element Type: 
- Grid Column
- Data Type: 
- Local Date time
- Grid properties:
- Sortable
- Filter type: Range

- Data source: WIP\_ORDER\.ScheduledCompletionDate

Progress

- Element Type: 
- Grid Column
- Data Type: 
- int
- Grid properties:
- Sortable
- Filter type: Range

- Data source: WIP\_ORDER 
- Display: CompletedQuantity/OrderQuantity in percentage

<a id="_Toc228374003"></a>Table 1 SCO010 Supervisor Console \- Grid

__Table 1 Supervisor Console Grid__

#### ____Grid Configuration____

__Description of the non\-column related configuration\. It should include following __

__Property__

__Value__

__Initial Sorting__

WIP\_ORDER\.ScheduledStartDate DESC

__Sorting Mode__

__Multiple__

__Selection Mode__

__Single__

__Single Click Action__

__ row selection__

__Double Click Action__

__None__

__Export Configuration__

__No__

__Automatic Refresh__

__No__

__Any Additional Configuration__

__No__

<a id="_Toc228374004"></a>Table 2 SCO010 \- Supervisor Console \- Grid Configuration

#### Other  elements

Element

Type

Details

Dispatching Board

- Element Type:
- Button

- Behavior:
- Enable: Always

Action triggers: 

- System opens DPB screen

Hold

- Element Type:
- Button

- Behavior:
- Enable: One row selected AND WIP\_ORDER\.WorkOrderStatus NOT IN \(3 – Completed, 4\- Held, 5\-Cancelled\)
- Action triggers: 
- System opens Hold Order pop\-up

Release

- Element Type:
- Button

- Behavior:
- Enable: One row selected AND WIP\_ORDER\.WorkOrderStatus = 4 \(Held\)
- Action triggers:
- System opens Release Order pop\-up

Assign Machine

- Element Type:
- Button

- Behavior:
- Enable: One row selected AND no records in WIP\_REQ\_RESOURCE AND WIP\_ORDER\.WorkOrderStatus NOT IN \(3 – Completed, 5, Cancelled\)
- Action triggers:
- System opens Assign Machine pop\-up

View Details

- Element Type:
- Button

- Behavior:
- Enable: One row selected
- Action triggers:
- System opens POC030 screen, described in: “Batch Manufacturing Accelerator \- DDS \- PRD \- Process Order Console” document 

<a id="_Toc228374005"></a>Table 3 SCO010 Supervisor Console \- Other elements

# <a id="_Toc228373987"></a>Business Logic

## <a id="_Toc228373988"></a>SCO010\.10 – Hold Process Order

This is a confirmation window, which will be displayed when user wants to put Process Order on hold\. Following elements will be visible on the pop\-up:

- Warning message – translatable text displayed for user convenience: “Are you sure you would like to hold Process Order: <Selected process order>?”\.
- <Selected process order> should be replaced with number of the Process Order selected in the previous step\.
- Reason Code 
- Drop\-down
- Initial value: empty
- Data Source: REASON\_CODE where ReasonType = 7 \(Hold\)
- Display: TEXT\_TRANSLATION\.Medium
- Comment:
- Text\-area
- Control buttons:
- Cancel \(tertiary\) – to cancel the action\.
- Confirm \(primary\) – confirms putting Process Order on hold\. System will execute TEST\.05

[IMAGE REMOVED]

<a id="_Toc228374001"></a>Figure 4 SCO\_10\_10

## <a id="_Toc228373989"></a>TEST\.05 Reason Code provided? 

System will check if any Reason Code was selected on the drop\-down list\. 

- If yes, then system navigates to TEST\.10 \(“Yes” routing\)\.
- Otherwise system raises an error: “Error\! Hold Reason Code must be selected”\.

## <a id="_Toc228373990"></a>TEST\.10 Status Valid?

System will check Process Order status \(WIP\_ORDER\.WorkOrderStatus\)\. It might be changed by someone else in the same time\.

- If WorkOrderStatus = 4 \(Held\), system raises an error: “Error\! Process Order is already in hold status\.”
- If WorkOrderStatus = 3 \(Completed\), system raises an error: “Error\! Process Order was already completed\.”
- If WorkOrderStatus = 5 \(Cancelled\), system raises an error: “Error\! Process Order was already cancelled\.”
- Otherwise system navigates to PROC\.10 \(“Yes” routing\)\.

## <a id="_Toc228373991"></a>PROC\.10 – Hold Process Order

System updates following column for the record selected previously on the grid:

- WIP\_ORDER\. WorkOrderStatus \-> 4 \(Held\)

Then, system creates a new record in the TEXT and TEXT\_TRANSLATION tables:

- TEXT
- Type – “HoldReasonCode” – System Parameter should be used
- FUID – new FUID \(“GenerateFUID” Business Component might be used\)
- TEXT\_TRANSALTION
- TextID – ID of the record created above
- LanguageID – session variable
- Medium – value from comment text\-box

Next, system creates a new record in the WIP\_ORDER\_HOLD table:

- WipOrderNo – selected Process Order number
- WipOrderType – selected Process Order type
- ReasonCode – Reason Code selected on the drop\-down
- TextID – TEXT\.ID created above 

## <a id="_Toc228373992"></a>SCO010\.20 – Release Process Order

This is a confirmation window, which will be displayed when user wants to release Process Order\. Following elements will be visible on the pop\-up:

- Warning message – translatable text displayed for user convenience: “Are you sure you would like to release Process Order: <Selected process order>?”\.
- <Selected process order> should be replaced with number of the Process Order selected in the previous step\.
- Control buttons:
- Cancel \(tertiary\) – to cancel the action\.
- Confirm \(primary\) – confirms release Process Order\. System will execute TEST\.20

[IMAGE REMOVED]

<a id="_Toc228374002"></a>Figure 5 SCO\_10\_20

## <a id="_Toc228373993"></a>TEST\.20 Status Valid?

System will check Process Order status \(WIP\_ORDER\.WorkOrderStatus\)\. It might be changed by someone else in the same time\.

- If WorkOrderStatus \!= 4 \(Held\), system raises an error: “Error\! Only Process Orders being on hold can be released\.”
- Otherwise system navigates to PROC\.20 \(“Yes” routing\)\.

## <a id="_Toc228373994"></a>PROC\.20 – Release Process Order 

For the record selected previously on the grid \(WipOrderNo\), system:

- Removes record from WIP\_ORDER\_HOLD table
- Updates WIP\_ORDER\.WorkOrderStatus:
- If WIP\_OPERATION\.OperationStatus is equal to 1 \(New\) for all operations belongs to the Process Order:
- WIP\_ORDER\.WorkOrderStatus \-> 1 \(New\)
- If WIP\_OPERATION\.OperationStatus is equal to 2 \(Started\) or 3 \(Completed for at least one operation belongs to Process Oreder:
- WIP\_ORDER\.WorkOrderStatus \-> 2 \(Started\)

## <a id="_Toc228373995"></a>DPB Dispatching Board

System open Dispatching Board \(DPB screen\) in the new tab of the browser\. Details about the screen are described  in the Apriso Documentation: “[__Dispatching __Board Guide](https://krkapr2025snd01.andea.com/apriso/Downloads/Documents/2025_Guide_DispatchingBoard.pdf)”

# <a id="_Toc228373996"></a>Open Points

ID

Open Point Description

Responsible

Due Date

Status

<a id="_Toc228374006"></a>Table 4 Open Points

# <a id="_Toc228373997"></a>References

1. Andea \- Data Model \- Batch Manufacturing v1\.0\.docx – Data Model, Andea
2. Andea Batch Manufacturing \- DDS \- PRD \- Production Console v0\.1\.docx \- DDS, Andea

Signature Block

Document:

Version:

Modified:

2026\-04\-29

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

www\.andea\.com

Andea Solutions Sp\. z o\.o\.

ul\. Kapelanka 26, 30\-347 Kraków, tel\. \+48 12 266 33 55

NIP 676\-245\-53\-86, KRS 0000419451, kapitał zakładowy 212 750 zł

