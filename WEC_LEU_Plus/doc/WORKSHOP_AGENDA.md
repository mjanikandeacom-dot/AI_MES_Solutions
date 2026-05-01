# WEC LEU+ MES Implementation — Requirements Gathering Workshop Agenda
**Project:** WEC LEU+ MES Implementation
**Client:** Westinghouse Electric Company (WEC)
**System Integrator:** Andea
**MES Platform:** DELMIA Apriso 2025
**Document status:** DRAFT — dates TBC
**Version:** 0.7.0 | 2026-05-01

> **Source rule:** Every session description and every topic bullet in this
> agenda is sourced from `CFFF-25-44_Revision_0.pdf` (Westinghouse, BMS #:
> CFFF-25-44, Revision 0.00, Effective Date OCT-28-2025). Operational
> questions added by Andea use SOW vocabulary as the anchor and ask WEC how
> they intend to operate LEU+. No content from Andea-internal documents
> appears here.
>
> **Workshop centre of gravity:** Operational learning first (how WEC
> intends to run LEU+), SOW scenario validation second.
>
> **Apriso modules in scope (SOW §2.1):** Production, Quality, Warehouse
> Management. All three are explicitly walked through on Day 2 afternoon.
>
> **Greenfield framing:** LEU+ is treated as greenfield; the workshop does
> not anchor on the existing adjacent plant.

---

## Purpose

The workshop is a **starting point** for Andea to collect the information
needed to write the Conceptual Design, Functional Design, and Detailed
Design Specifications. The SOW (CFFF-25-44 Rev 0) describes **what** MES
must do. The workshop captures **how WEC intends to operate** the new
plant — material flow, operator and supervisor workflow, lot identity,
exception handling, organisational decisions, regulatory drivers,
module-level configuration intent — so the design phase can produce
something WEC can actually run.

The workshop will:

1. Build a shared mental model of the LEU+ plant (Day 1)
2. Walk through front-of-plant Appendix B manufacturing process areas
   and the three Apriso modules in scope (Day 2)
3. Walk through downstream Appendix B manufacturing, every Appendix A
   cross-cutting business scenario, and the SOW §2.4 integration
   landscape (Day 3)
4. Confirm MVP scope, architecture, assumptions, deliverables (Day 4)

**Workshop output feeds the SOW deliverables (per §5):**
- Deliverable 1 — Functional and Technical Design Documents including
  Process and Data Flow Maps
- Deliverable 2 — Hardware Sizing Requirements and Recommendations
- Deliverable 3 — Configuration and Development approach with metrics

**Reference documents (per SOW §2.1):**
- Functional Requirements — `Functional Requirements Summary.xlsx`
- Business Requirements — `Business Requirements Complete.xlsx`
- SOW CFFF-25-44 Rev 0 Appendix A — End-to-End Business Scenarios
- SOW CFFF-25-44 Rev 0 Appendix B — Manufacturing Process Description

---

## Attendees

| Role | Name | Organisation | Days |
|---|---|---|---|
| Solution Architect (lead facilitator) | Marcin Janik | Andea | All |
| Solution Architect (co-facilitator / scribe) | TBC | Andea | All |
| MES Project Lead | TBC | WEC | All |
| Plant Manager | TBC | WEC | Day 1 (tour + decisions), Day 4 |
| Production SME | TBC | WEC | Day 1, 2, 3 |
| Quality / Lab SME | TBC | WEC | Day 2 (afternoon), 3 |
| Warehouse / Inventory SME | TBC | WEC | Day 2 (afternoon) |
| IT / Integration Lead | TBC | WEC | Day 3 |
| SAP Functional Lead | TBC | WEC | Day 3 |
| 3DExperience / PLM Lead | TBC | WEC | Day 3 |
| Maintenance / Calibration Lead | TBC | WEC | Day 2, 3 |
| Regulatory / Audit Lead | TBC | WEC | Day 1 (afternoon) |

> WEC is requested to confirm SME availability per day at least one week
> before workshop start. Andea PM does not attend workshops. PM-level
> commitments (timeline, deliverables, contractual matters) are confirmed
> offline by the Andea PM.

---

## Workshop Overview

| Day | Date | Theme | Location |
|---|---|---|---|
| Day 1 | TBC | Operational learning + Plan to Produce | TBC (on-site preferred for plant tour) |
| Day 2 | TBC | Front-of-plant manufacturing (App. B §1–§6, §8) + Apriso modules | TBC |
| Day 3 | TBC | Downstream manufacturing (App. B §7, §9, §10) + Business scenarios + Integrations | TBC |
| Day 4 | TBC | MVP, Architecture, Synthesis (half day) | TBC |

---

## How We Will Work

- One facilitator, one scribe — Andea has one SA leading each session and
  one capturing notes in real time
- Information gathering, not design — these sessions collect WEC's
  operational intent; design proposals come later
- Parking lot — items that cannot be resolved in session are logged
  immediately and reviewed at end of each day
- Daily summaries — open items, decisions, and follow-ups shared with
  WEC within 5 business days
- Day 4 is a working session — WEC decision-makers needed for MVP scope
  and architecture validation
- Day 3 captures interface scope only (WHAT each interface does, WHEN it
  triggers, WHO owns it on the WEC side); detailed message schemas, error
  handling, and retry logic are produced in design documents post-workshop

---
---

# DAY 1 — Operational Learning + Plan to Produce

**Theme:** Understand how production at LEU+ will operate before walking
through specific SOW scenarios. Build the foundation: physical layout,
material flow, operator and supervisor workflows, lot identity,
organisation, regulatory drivers. Plan to Produce sits here because it
is the orchestration backbone of every other scenario.

**SOW reference:** Appendix A §1 (Plan to Produce); §2.1 (UI / user roles);
§6 Assumptions A-11 (electronic sign-offs), A-14 (personas / IAM),
A-19 (24x7 continuous production).

| Time | Duration | Topic | Owner |
|---|---|---|---|
| 08:30 | 0:30 | Welcome, workshop objectives, ground rules | Andea SA |
| 09:00 | 1:30 | Plant Tour | WEC Plant Manager |
| 10:30 | 0:15 | Break | — |
| 10:45 | 0:45 | Session 1A — Plant orientation debrief | Andea SA |
| 11:30 | 1:00 | Session 1B — Operator's day-in-the-life | Andea SA |
| 12:30 | 1:00 | Lunch | — |
| 13:30 | 1:00 | Session 1C — Supervisor's day & shift management | Andea SA |
| 14:30 | 1:00 | Session 1D — Plan to Produce end-to-end (SOW App. A §1) | Andea SA |
| 15:30 | 0:15 | Break | — |
| 15:45 | 0:45 | Session 1E — Material flow, lot identity & genealogy approach | Andea SA |
| 16:30 | 0:30 | Session 1F — Organisation, roles, regulatory drivers | Andea SA |
| 17:00 | 0:15 | Day 1 wrap-up, parking lot review | Andea SA |
| 17:15 | — | End of Day 1 | — |

---

## Plant Tour (1.5h)

**Objective:** Walk the LEU+ facility (or its construction state /
mock-up) following material flow from receipt to dispatch. Andea
observes and captures questions; WEC Plant Manager narrates.

**What Andea wants to see:**
- Where UF6 cylinders arrive and how they are received
- The conversion area
- Powder blending and pellet manufacturing line
- Pellet/powder storage location
- Rod manufacturing: tube prep, rod loading, rod inspection
- Magazine loading area
- Fuel assembly, packing, shipping area
- Sampling stations and the lab
- Operator stations, terminals, HMIs (where they will be)
- Storage areas with enrichment-zoning constraints
- AGV / AMR pathways (where planned)
- Control rooms / supervisor areas

---

## Session 1A — Plant orientation debrief

**Objective:** Convert the plant tour into shared understanding. Andea
checks its mental model of physical layout, material flow, and visible
system touch-points against what WEC intends. This anchors every later
session because we will refer back to "where does this happen."

### Topics

- Physical layout: where each Appendix B process area sits in the plant
- Material flow path: how material physically moves between areas
  (operator-carried, AGV/AMR, conveyor, manual transport)
- Crossing points where multiple production lines or product variants
  converge or diverge
- Storage areas observed: pellet/powder storage, rod storage, magazine
  staging, finished assembly storage
- Operator-presence vs. operator-free areas (radiation, automation)
- Visible HMIs, terminals, label printers, scanning stations — what is
  already specified vs. still to be designed
- Per SOW Assumption A-15: which equipment will be smart (controllable)
  and connected to the Plant control system and/or Apriso Machine
  integrator — visible during tour vs. still to be specified

---

## Session 1B — Operator's day-in-the-life

**Objective:** Walk through one operator's shift from clock-in to
clock-out for one chosen product type. This grounds Day 2's process-area
sessions in real workflow.

### Topics

- Shift start: where the operator clocks in, where they receive their
  work assignment, what tells them what to do today
- Per SOW Assumption A-17: any user interaction in Apriso implies a
  check against ETAP and SSO for access privileges and certification —
  what does this look like at shift start operationally
- First operation: how the operator knows which order/batch to start;
  how they verify they have the right material and the right equipment;
  what they record before they begin
- During execution: what process parameters they record, how often, by
  what means (manual entry, scan, machine-fed)
- Quality checkpoints: when the operator decides "good vs. scrap";
  when they call a supervisor; when they trigger a sample
- Operation completion: what they declare; where the material goes next;
  how the next operator picks it up
- Per SOW Assumption A-11: which operator-level steps require electronic
  sign-off — what makes a sign-off valid in WEC's framework
- Exception cases: machine stops, missing material, equipment fault —
  what does the operator do, what does MES need to support
- Shift end: handover, partial-batch handling, overnight in-progress
  work
- Per SOW Assumption A-19: 24x7 continuous production flow — what does
  shift continuity look like for in-progress batches

---

## Session 1C — Supervisor's day & shift management

**Objective:** Understand the supervisor's view — how schedules arrive,
how priorities shift, how exceptions escalate. The supervisor is the
primary user of the orchestration layer of MES.

### Topics

- How the production schedule reaches the supervisor (today's plan,
  tomorrow's plan, week ahead) — paper, email, system, dashboard
- Decisions the supervisor makes daily: order release, priority
  changes, overtime, equipment swaps
- Exception handling: what happens when a sample fails, when equipment
  goes into PM, when an operator is short-staffed, when an order is
  rushed
- Out-of-schedule order start: who authorises, what is recorded
- Per SOW Assumption A-11: supervisor approval steps that require
  electronic sign-off — what evidence is captured
- Out-of-qualification exceptions: when an operator without the required
  certification needs to perform a step, who approves and how
- Shift handover: what information must transfer between shifts, what
  is recorded, what is verbal today vs. needs to be captured in MES
- 24x7 operation: continuity of in-progress work, partial batches
  across shifts
- Supervisor's reporting needs: what they look at to know "are we on
  track today"

---

## Session 1D — Plan to Produce end-to-end (SOW Appendix A §1)

**Objective:** Walk through the Plan to Produce business scenario from
demand planning through finished goods, with WEC describing how each
step will work operationally in LEU+.

**SOW reference:** Appendix A §1 (Plan to Produce).

> **SOW quote:** *"'Plan to Produce' refers to the process that begins
> with demand planning and production scheduling and ends with
> production of finished goods to meet customer, inventory, and quality
> requirements."*

**Systems named in the SOW Application Matrix for Plan to Produce:**
APRISO (MES), SAP ECC (ERP), SAP ECC (Supplier), L2L (CMMS), SIMIO
(Scheduling), Power BI (Analytics), Calibration.

### Topics

- **MES (APRISO) role per SOW row:** execution, scheduling, inspection,
  traceability, equipment interface, automation, Daily Shop Schedule
- **ERP (SAP ECC) inbound to MES:** what production order data, master
  data, BOM information will arrive from SAP, at what trigger
  (release, change, cancellation), in what format
- **Daily Shop Schedule:** SOW names "Daily Shop Schedule" as part of
  the APRISO role. How does the daily schedule reach the floor in WEC's
  intended operation? Is it generated in MES, in SAP, in SIMIO, or
  combined?
- **Scheduling (SIMIO):** what data does MES send to SIMIO; what does
  MES receive back; SOW row says "Capacity Models" — what does that
  mean operationally
- **Supplier interaction (SAP ECC):** SOW row says "Procurement,
  supplier notifications" — what touch-points does MES have with
  supplier-facing processes
- **CMMS (L2L) — Fuel Assembly Part Numbers:** SOW row reads "Fuel
  Assembly Part Numbers" against L2L. **Open question (OQ-03):** what
  does this mean in WEC's intended operation?
- **Analytics (Power BI):** SOW row says "KPI dashboards, predictive
  insights" — which KPIs at the planning stage
- **Calibration (Plan to Produce row):** SOW Application Matrix row for
  Calibration in Plan to Produce has no Application or Role text in the
  PDF. **Open question (OQ-02):** what role does Calibration play at
  the planning stage?
- **Per SOW Assumption A-07:** one SAP instance with a plant code that
  identifies the LEU+ plant — confirm
- **Per SOW Assumption A-06:** concurrent SAP and equipment development
  will occur and may require simulated data — what does this mean for
  workshop validation timing

---

## Session 1E — Material flow, lot identity & genealogy approach

**Objective:** Establish how WEC intends to identify and track material
at every stage. This is foundational to MES design — every screen,
every interface, every report depends on it. SOW Appendix B repeatedly
states "MES must track…", "generate lot IDs", "support traceability";
this session captures WEC's intent for the identifier schemes and
hierarchy that make those statements concrete.

**SOW reference:** Appendix B §1 ("MES must track the source cylinder"),
§2 ("link output lots to feed materials"), §5 ("generate new blended
lot identifiers with full backward traceability"), §6.1 ("generate
pellet lot IDs and support traceability"), §6.4 ("track container IDs"),
§7.2 ("serialize each rod for complete material traceability"),
§9 ("validate serial numbers, document rod placement").

### Topics

- **Lot/batch identifier scheme** at each stage:
  - UF6 cylinder identifier
  - Conversion output lot identifier
  - Blended powder lot identifier
  - Pellet lot identifier (per SOW §6.1)
  - Rod serial number (per SOW §7.2)
  - Magazine identifier (per SOW §9)
  - Fuel assembly identifier (per SOW §10)
  - Container identifiers — boats, totes, pallets, magazines
  - Waste / URRS container identifiers (per SOW §6.4)
- **Identifier generation responsibility:** which system generates each
  identifier (SAP, MES, supplier-provided, manual)
- **Carrier of identity:** barcode label, RFID tag, etched serial,
  paper ticket
- **Identifier hierarchy:** parent/child relationships
  - Powder lot(s) → blended powder lot
  - Blended powder lot → pellet lot(s)
  - Pellet lots → rod
  - Rods → magazine
  - Magazines → fuel assembly
- **Identity transitions:** when material changes form, what happens to
  the parent identifier; under what conditions does the child carry
  the parent's identity vs. a new one
- **Backward genealogy:** when a defect is found in a finished
  assembly, what does WEC need to be able to answer
- **Forward impact analysis:** when a powder lot is found defective
  post-issue, what must WEC be able to identify downstream
- **Genealogy across the URRS waste stream:** per SOW §6.4, MES
  classifies waste and records source process and batch — how does
  WEC want this represented in genealogy

---

## Session 1F — Organisation, roles & regulatory drivers

**Objective:** Map WEC's organisational reality onto MES user roles and
approval workflows; capture the regulatory and audit drivers that
shape MES design choices. SOW §2.1 requires user roles in the design.

**SOW reference:** §2.1 (design documents shall identify user
interfaces with general layouts and user roles); §6 Assumption A-11
(all sign-offs and approvals are electronic); A-12 (all notifications
are electronic); A-14 (personas and permissions cover the IAM
requirements); A-17 (any user interaction in Apriso implies a check
against ETAP and SSO).

### Topics

**Organisation and roles**
- Plant organisational structure: facility → departments → production
  lines → work centres
- User roles WEC anticipates on MES screens — confirm full list
  (operator, supervisor, quality inspector, lab technician, planner,
  warehouse operator, shipping clerk, plant manager, others?)
- **Open question (OQ-01):** which user roles does WEC expect on MES
  screens? SOW §2.1 requires the design to specify them but does not
  name them
- Approval workflows: which decisions require electronic sign-off,
  by whom, with what evidence (per SOW Assumption A-11)
- Multi-level approvals: which decisions require supervisor + plant
  manager + QA, etc.
- Per SOW Assumption A-14: confirm that personas and permissions
  cover the IAM requirements — does this map cleanly to WEC's intended
  structure?

**Regulatory and audit drivers**
- NRC reporting obligations that touch MES data directly
- DOE reporting obligations
- Internal audit expectations: what evidence must be preserved
- Records retention: how long, where (Apriso, PRIME, both)
- Electronic signatures: what makes a signature valid in WEC's framework
- Genealogy depth: regulatory minimum vs. WEC's operational standard
- Hold management: regulatory holds vs. operational holds

---
---

# DAY 2 — Front-of-plant Manufacturing (App. B §1–§6, §8) + Apriso Modules

**Theme:** Sequential walk through front-of-plant manufacturing process
areas (UF6 receipt through pellet manufacturing and intermediate
storage), then dedicated module-level sessions for each of the three
Apriso modules in scope. The afternoon module sessions are anchored on
what we walked in the morning — WEC describes how the modules support
manufacturing execution.

**SOW reference:** Appendix B §1, §2, §3, §4, §5, §6.1, §6.2, §6.3,
§6.4, §8; SOW §2.1 (Production, Quality, Warehouse Management modules);
Appendix A §6 (Calibration Equipment Lifecycle thread).

| Time | Duration | Topic | Owner |
|---|---|---|---|
| 08:30 | 0:15 | Day 2 opening + Apriso modules framing | Andea SA |
| 08:45 | 1:00 | Session 2A — UF6 feed handling, Conversion, Product withdrawal | Andea SA |
| 09:45 | 0:45 | Session 2B — Sampling and Quality Control | Andea SA |
| 10:30 | 0:15 | Break | — |
| 10:45 | 1:00 | Session 2C — Powder Blending & Pellet Manufacturing | Andea SA |
| 11:45 | 0:30 | Session 2D — Pellet & Powder Storage | Andea SA |
| 12:15 | 1:00 | Lunch | — |
| 13:15 | 1:00 | Session 2E — Production module (SOW §2.1) | Andea SA |
| 14:15 | 1:00 | Session 2F — Quality module (SOW §2.1) | Andea SA |
| 15:15 | 0:15 | Break | — |
| 15:30 | 1:00 | Session 2G — Warehouse Management module (SOW §2.1) | Andea SA |
| 16:30 | 0:30 | Day 2 wrap-up — open items, parking lot review | Andea SA |
| 17:00 | — | End of Day 2 | — |

> **Apriso modules framing (08:30–08:45):** Brief intro to set up the
> afternoon — SOW §2.1 names three modules in scope (Production,
> Quality, Warehouse Management); this morning we walk the front-of-plant
> manufacturing reality, this afternoon we capture how WEC intends each
> module to support that reality.
>
> **Calibration thread (Appendix A §6) — woven through morning sessions:**
> at each process area we ask "what measurement, inspection, or
> monitoring devices are used here, and what calibration enforcement
> does WEC need?" Per SOW: dimension gauges, radiation detectors,
> press/flow sensors, non-destructive testing equipment, etc. The thread
> continues on Day 3 sessions covering rod, magazine, and assembly.

---

## Session 2A — UF6 feed handling, Conversion, Product withdrawal

**Objective:** Walk through the front-end of the conversion plant —
receipt of UF6 cylinders, conversion, and product withdrawal of
enriched UF6 into approved containers — capturing how WEC intends to
operate each step.

**SOW reference:** Appendix B §1 UF6 feed handling; §2 Conversion;
§3 Product withdrawal.

### Topics

**UF6 feed handling (SOW Appendix B §1)**

> *"Receipt of uranium hexafluoride (UF6) into the facility. It involves
> handling incoming UF6 cylinders, validating material identity and
> ensuring feed readiness and safe transfer of material into the
> system. MES must track the source cylinder, ensure process readiness,
> and log transfer events for traceability and compliance."*

- How will UF6 cylinders arrive at LEU+? Who unloads them, where, when
- How will material identity be validated at receipt
- What feed readiness checks does WEC require
- How will safe transfer into the system be controlled and recorded
- How will MES track the source cylinder — confirm cylinder ID approach
  from Session 1E
- What transfer events must MES log; what is the format and frequency

**Conversion (SOW Appendix B §2)**

> *"Uranium conversion changes form of the product MES must interface
> with the control system to monitor and log conversion operations,
> record operating parameters, validate recipe adherence, and link
> output lots to their corresponding feed materials."*

- Which control system runs conversion in LEU+
- What operating parameters does WEC want MES to monitor and log; at
  what frequency; via Machine Integrator or operator entry
- How are recipes defined, who owns them, where do they reside
- How does WEC want recipe adherence validated
- How will output lots be linked to feed materials — at what
  granularity (cylinder-to-lot, batch-to-batch, time-window-based)

**Product withdrawal (SOW Appendix B §3)**

> *"Withdrawing enriched UF6 from the conversion system into approved
> containers for storage or further processing. MES must validate that
> the process is complete, enforce QC requirements before withdrawal,
> record cylinder weights, and associate all withdrawal data with
> upstream enrichment."*

- What defines "process complete" for withdrawal
- What QC requirements must be enforced before withdrawal
- How will cylinder weights be recorded — automatic from scale (smart
  equipment per SOW Assumption A-15) or operator entry
- How will withdrawal data be associated with upstream enrichment

**Calibration thread for 2A**

- Which measurement/inspection devices are used at receipt, conversion,
  and withdrawal
- What calibration enforcement does WEC need

---

## Session 2B — Sampling and Quality Control

**Objective:** Walk through the sampling and quality control process
described in SOW Appendix B §4, capturing how sampling will operate at
LEU+ and how MES interfaces with LIMS.

**SOW reference:** Appendix B §4 Sampling and Quality Control.

> *"Critical material samples are taken throughout the conversion
> process for quality assurance. Sampling includes (weight, composition,
> moisture, etc.). MES must track sample IDs, log sampling locations
> and methods, interface with the LIMS system, and enforce hold points
> pending QC results to ensure no off-spec material proceeds."*

### Topics

- At which points in the conversion process are samples taken
- Who takes the samples; how are they labelled; how do they get to the
  lab (chain of custody)
- Sample attributes: SOW lists weight, composition, moisture, "etc."
  **Open question (OQ-06):** confirm full list
- How will sample IDs be generated; relationship to source material lot
- How will MES log sampling locations and methods
- How will MES interface with LIMS (Labware, per SOW §2.4) — what does
  MES send, what does LIMS return
- How will hold points be enforced in MES
- What happens when a sample fails — escalation path, QMS notification,
  hold management
- Per SOW Assumption A-12: notifications are electronic — what
  notifications must MES generate around sampling and QC

**Calibration thread for 2B**

- Which lab and inline measurement devices need calibration
  enforcement (per SOW Appendix A §6)

---

## Session 2C — Powder Blending & Pellet Manufacturing

**Objective:** Walk through powder blending and the four steps of pellet
manufacturing (Press, Grinding & Inspection, Coating, URRS Waste
Handling) capturing how each will operate in LEU+.

**SOW reference:** Appendix B §5 Powder Blending; §6.1 Pellet Press;
§6.2 Pellet Grinding and Inspection; §6.3 Pellet Coating;
§6.4 URRS Waste Handling.

### Topics

**Powder Blending (SOW Appendix B §5)**

> *"Blending operations combine enriched uranium oxide powders from
> different lots to achieve the desired chemical properties. MES should
> manage lot combinations, enforce blending recipes, validate inputs,
> and generate new blended lot identifiers with full backward
> traceability."*

- How will WEC determine which powder lots to combine
- How many source lots typically combine into one blend
- How are blending recipes defined, who owns them
- What input validation must MES perform before blending starts
- How will the blended lot identifier be generated and linked back to
  source lots
- What "chemical properties" must be tracked

**Pellet Press (SOW Appendix B §6.1)**

> *"Additives are added to the bulk blend of UO2 powder, and it is
> pressed and sintered to form cylindrical uranium oxide pellets. MES
> must track powder lots, equipment parameters, pressing recipes, and
> reject rates. It should generate pellet lot IDs and support
> traceability from powder through pellet formation and initial QC
> results."*

- How are additives tracked in MES
- Which equipment parameters does WEC want tracked at the press
- How are pressing recipes managed
- How are reject rates captured
- How will pellet lot IDs be generated; relationship to press run,
  furnace load, source blended lot
- Sintering: per SOW, "boats are transferred from press to a furnace…
  typically takes 2–3 furnaces per press… as many as three furnaces
  can be fed simultaneously" — how does WEC want MES to track which
  boats go to which furnace at what time

**Pellet Grinding and Inspection (SOW Appendix B §6.2)**

> *"Post-sintered boats are measured for density and finished to a
> final nominal outer diameter based on customer specification."*

- How is density measurement performed and recorded
- How does customer specification reach MES
- How is the OD finishing recorded

**Pellet Coating (SOW Appendix B §6.3)**

> *"Coating applies surface treatment to uranium oxide pellets to
> reduce dust, improve thermal performance, and meet regulatory
> packaging requirements. MES must control coating recipes, enforce
> coating thickness specifications, and associate coated pellets back
> to source pellet lots and processing conditions."*

- How are coating recipes defined and managed
- How is coating thickness measured and enforced
- How are coated pellets associated back to source pellet lots and
  processing conditions

**URRS Waste Handling (SOW Appendix B §6.4)**

> *"The Uranium Recovery and Recycling System (URRS) captures
> by-products, off-spec materials, and process residues for recycling
> and safe disposal. MES should classify waste, record source process
> and batch, track container IDs, and enforce interlocks to prevent
> improper disposal. This step is highly regulated and subject to
> audit."*

- How does WEC want waste classified in MES
- How are source process and batch recorded for waste
- How are URRS container IDs generated and tracked
- What interlocks does WEC need to prevent improper disposal
- What audit evidence must MES preserve for URRS

**Calibration thread for 2C**

- Press/flow sensors, density gauges, dimension gauges (per SOW
  Appendix A §6 named examples)

---

## Session 2D — Pellet and Powder Storage

**Objective:** Walk through intermediate product storage as described
in SOW Appendix B §8.

**SOW reference:** Appendix B §8 Pellet and Powder Storage.

> *"Intermediate products with blended powder and manufactured pellets
> are stored before being processed further. MES should manage location
> tracking, expiration dates, inventory levels, and enrichment zoning
> constraints. It should allow full lot traceability and secure access."*

### Topics

- Where physically is the storage area; how does material arrive and
  leave
- How does WEC want location tracking implemented — bin/zone level,
  area level, shelf level
- How are expiration dates managed
- How does WEC want inventory levels exposed
- Enrichment zoning constraints: how does WEC define the zones, what
  rules apply, how does MES enforce
- Lot traceability: confirm lot identity from Session 1E carries
  through storage
- Secure access: physical access vs. system access

> **Note:** the warehouse-management aspects of storage (transactions,
> location structure, container hierarchy, SAP synchronisation) are
> covered comprehensively in **Session 2G — Warehouse Management
> module** this afternoon. Session 2D stays focused on the SOW §8
> physical-storage description.

**Calibration thread for 2D**

- Storage scales for inventory verification (if used)
- Radiation monitoring devices in storage areas (if applicable)

---

## Session 2E — Production module (SOW §2.1)

**Objective:** Capture how WEC intends the Apriso **Production module**
to support manufacturing execution at LEU+. The morning's process
walkthrough is the reference: WEC describes how the module
configuration supports what we just walked.

**SOW reference:** §2.1 — *"The SI shall configure the following Apriso
modules: Production, Quality, and Warehouse Management."* SOW
Application Matrix MES (APRISO) rows for Plan to Produce, Test to
Release, Asset to Maintain, Track to Trace, Package to Ship — all
naming Apriso roles for production execution.

### Topics

**Process model**
- How WEC envisions the relationship between the **production order**
  (from SAP), the **process plan / routing** (where it lives, who
  owns it), the **operations / work centres**, and the **batch / lot
  / serial** identity (cross-reference Session 1E)
- Where does the routing definition live — SAP (sent to MES), Apriso
  (managed in MES), Enovia/PLM, or split

**Operation execution**
- How operators interact: start, parameter recording, sample triggers,
  completion declaration, scrap reporting
- Per SOW Application Matrix Plan to Produce row, APRISO performs
  "execution, scheduling, inspection, traceability, equipment
  interface, automation, Daily Shop Schedule" — confirm how each is
  expected operationally

**Work instructions**
- Where work instructions come from, who maintains them, how they
  reach the operator (paper, on-screen at terminal, mixed)
- Versioning of work instructions — how does WEC manage revisions

**Process parameters**
- Which parameters are recorded, by whom, at what frequency
- Captured automatically (Machine Integrator, per SOW Assumption A-15
  smart equipment) vs. manually entered

**Routing flexibility**
- Parallel operations: does WEC need to run operations in parallel on
  multiple machines
- Alternative routings: are there product variants that follow
  different routes
- Rework loops: does the production module need to support rework as
  a routing branch (cross-reference Day 3 Session 3E Deviate to
  Resolve)

**Production reporting back to SAP (per SOW §2.4)**
- Goods Issue: at which steps, what triggers
- Goods Receipt: when material is inventoried
- Operation Confirmation: what operations report progress to SAP

**Genealogy in the Production module**
- How the module maintains parent-child relationships during execution
  (cross-reference Session 1E lot identity scheme)
- Genealogy reporting from the Production module — what does an
  operator see, what does a supervisor see

**Out-of-scope items per SOW §3 that constrain Production module
configuration**
- No development or modification of PLC logic/programming
- No custom ERP or SCADA applications
- No changes to the Business Process Control System

**Per SOW Assumption A-16:** templates for Reports, Forms, Screens,
etc. will be developed during the project — no pre-existing templates

---

## Session 2F — Quality module (SOW §2.1)

**Objective:** Capture how WEC intends the Apriso **Quality module** to
support quality execution across the plant. Builds on Session 2B
(Sampling and QC) and previews Day 3 quality scenarios (Test to
Release, Deviate to Resolve, Product Certification).

**SOW reference:** §2.1 (Quality is one of three modules); Appendix A
§2 Deviate to Resolve, §3 Test to Release, §4 Product Certification —
detailed on Day 3, but module-level configuration is captured here;
SOW Assumption A-08 (QMS resides in PLM until a new system is defined).

### Topics

**Inspection plan structure**
- Who defines inspection plans — Quality SME, supervisor, central
  quality function
- What characteristics are inspected at each step
- How plans are versioned; how a plan revision flows to in-progress
  orders

**Inspection characteristics**
- Variable (measurement) vs. attribute (pass/fail) characteristics
- Target values, tolerances, control limits — where they live, who
  maintains
- Per SOW Appendix B §6.3: "enforce coating thickness specifications"
  — confirm how spec enforcement is configured

**Inspection types**
- In-process inspection vs. finished-goods inspection
- Sampling-based (statistical) vs. 100% inspection
- Plan determinations: how an inspection plan is matched to product /
  operation / equipment

**Disposition logic**
- Pass / fail / hold / scrap / use-as-is — who configures the rules
- Per SOW Appendix A §2 Deviate to Resolve: final disposition options
  are "rework, scrap, or use-as-is" — how does the Quality module
  represent each

**Hold management**
- How holds are placed: automatic from inspection result, manual,
  supervisor-escalated
- Who can release a hold and what evidence is required (cross-reference
  Session 1F regulatory drivers)
- Per SOW Appendix B §4: "enforce hold points pending QC results to
  ensure no off-spec material proceeds" — module-level configuration

**Statistical Process Control (SPC)**
- Per SOW Appendix A §2 Deviate to Resolve: SPC is named as part of
  the MES (APRISO) role for that scenario
- Which parameters does WEC want under SPC
- What reaction rules apply when a control limit is breached

**LIMS integration boundary (SOW §2.4)**
- Which inspections live in MES Quality module vs. LIMS (Labware) —
  cross-reference Day 3 Session 3D Test to Release
- Per SOW Test to Release row: LIMS performs "pass/fail logic based on
  specifications" and "send dispositions and reason codes back to MES"
  — what does the Quality module receive, what does it own

**QMS / Enovia boundary (per SOW Assumption A-08)**
- The QMS system is currently part of PLM (Enovia) and will stay as
  such until a new system is determined and functional requirements
  are defined
- What stays in QMS/PLM vs. what lives in the Apriso Quality module —
  inspection plans, characteristics, dispositions, deviation records

**Per SOW Assumption A-04:** traceability between requirements, test
cases, and delivered functionality maintained throughout the project
lifecycle — what implication for the Quality module configuration

---

## Session 2G — Warehouse Management module (SOW §2.1)

**Objective:** Capture how WEC intends the Apriso **Warehouse
Management module** to support material movement, storage, and
inventory across the plant. Builds on Session 2D (Pellet/Powder
Storage) and previews Day 3 sessions on rod/magazine storage and
packing/shipping.

**SOW reference:** §2.1 (Warehouse Management is one of three modules);
Appendix B §1 (cylinder receipt), §8 (Pellet/Powder Storage), §9
(Magazine Loading), §10 (Packing/Shipping); Appendix A §7 Weight to
Pack, §8 Package to Ship; SOW Assumption A-13 (AGV/AMR fleet manager
integration).

### Topics

**Inventory transactions**
- Receipt, putaway, transfer, pick, ship — which are managed in Apriso
  WM, which in SAP, which split
- How does the module support each transaction operationally — operator
  UX, system-driven, or both

**System of record**
- Where is inventory the truth — SAP (Enterprise level), Apriso (shop
  floor level), or split per stage of production
- How are inventory levels reconciled between SAP and Apriso

**Location structure**
- Facility, warehouse, zone, location, bin — what hierarchy does WEC
  need
- Per SOW Appendix B §8: "manage location tracking" — at what
  granularity

**Enrichment zoning constraints (per SOW Appendix B §8)**
- How does WEC define zones (criticality safety classification, per
  enrichment level, per material state)
- What rules apply (which materials in which zones)
- How does Apriso WM enforce — block, warn, both

**Container hierarchy**
- Cylinders, boats, totes, pallets, magazines (per SOW Appendix B and
  Session 1E lot identity scheme)
- How each container type is represented in WM
- Container lifecycle: empty → filled → in-transit → consumed →
  cleaned → reusable

**Material movement**
- AGV-driven vs. operator-driven (per SOW Assumption A-13: AGV/AMR
  fleet manager integration in scope; per SOW Appendix A Weight to
  Pack row: "AGV / Automation: material transport, location
  validation")
- Per SOW Appendix A Weight to Pack row, integration uses OPC-UA and
  REST APIs for "real-time data exchange"

**Goods Issue / Goods Receipt to SAP**
- At which production steps is Goods Issue triggered (component
  consumption)
- At which steps is Goods Receipt triggered (finished output)
- How are these aligned with SAP (per SOW Application Matrix Test to
  Release row: "Synchronize material master, batch status, and
  inventory with MES")

**Inventory counts and reconciliation**
- Frequency of inventory counts
- Who initiates, who approves, how variances resolve
- Per SOW Assumption A-11: all sign-offs and approvals are electronic
  — what evidence for inventory adjustments

**Out-of-scope per SOW §3**
- Implementation of an AGV/AMR System and the AGV/AMR Equipment is
  out of scope; integration with the AGV fleet manager is in scope
  (per SOW Assumption A-13)

---
---

# DAY 3 — Downstream Manufacturing + Business Scenarios + Integrations

**Theme:** Walk through the remaining Appendix B downstream
manufacturing areas (rod, magazine, fuel assembly), then the SOW
Appendix A cross-cutting business scenarios, then the SOW §2.4
integration landscape. Day 2's Appendix B walkthrough and modules
discussion are the reference.

**SOW reference:** Appendix B §7 (rod manufacturing), §9 (magazine
loading), §10 (fuel assembly, packing, shipping); Appendix A §2 Deviate
to Resolve, §3 Test to Release, §4 Product Certification, §5 Asset to
Maintain, §7 Weight to Pack, §8 Package to Ship; §2.3 Data Migration;
§2.4 Integration; §2.5 Data Analytics.

| Time | Duration | Topic | Owner |
|---|---|---|---|
| 08:30 | 0:15 | Day 3 opening — recap of Day 2 open items | Andea SA |
| 08:45 | 1:15 | Session 3A — Rod Manufacturing | Andea SA |
| 10:00 | 0:30 | Session 3B — Magazine Loading | Andea SA |
| 10:30 | 0:15 | Break | — |
| 10:45 | 1:00 | Session 3C — Fuel Assembly, Packing, Shipping | Andea SA |
| 11:45 | 0:45 | Session 3D — Test to Release | Andea SA |
| 12:30 | 1:00 | Lunch | — |
| 13:30 | 0:45 | Session 3E — Deviate to Resolve | Andea SA |
| 14:15 | 0:45 | Session 3F — Product Certification + Weight to Pack + Package to Ship | Andea SA |
| 15:00 | 0:15 | Break | — |
| 15:15 | 0:45 | Session 3G — Asset to Maintain | Andea SA |
| 16:00 | 1:00 | Session 3H — Integrations: scope + Enterprise + Manufacturing systems | Andea SA |
| 17:00 | 0:15 | Day 3 wrap-up — open items, parking lot review | Andea SA |
| 17:15 | — | End of Day 3 | — |

---

## Session 3A — Rod Manufacturing (SOW Appendix B §7)

**Objective:** Walk through the three steps of rod manufacturing
(Tube Preparation, Rod Loading, Rod Inspection) and capture WEC's
intent for rod storage between these steps.

**SOW reference:** Appendix B §7.1 Tube Preparation; §7.2 Rod Loading;
§7.3 Rod Inspection.

### Topics

**Tube Preparation (SOW Appendix B §7.1)**

> *"Incoming Zirconium alloy tubes are prepared in advance of holding
> uranium pellets. The process includes insertion and welding of a
> bottom plug into one each of each tube. The welded end is visually
> and electronically inspected to ensure proper weld insertion and
> straightness. The end plug is then welded, with the top end left
> open, and oxide coated to create a protective oxide layer for better
> performance within a reactor."*

- Where do Zirconium alloy tubes come from; how are they identified
  on arrival; how does MES track them
- How will bottom-plug insertion and welding be controlled and recorded
- How will visual and electronic inspection be performed and recorded
- How will the oxide coating be controlled — recipe, thickness,
  measurement
- Tube identifiers at this stage; relationship to rod serials in the
  next step

**Rod Loading (SOW Appendix B §7.2)**

> *"This stage assembles coated pellets and seals fuel rods. MES should
> control rod configurations, verify pellet counts, and lot continuity,
> assembly completion, record welding and inspection data, and
> serialize each rod for complete material traceability through the
> rest of the process."*

- How are rod configurations defined — per product type, per customer
  order
- How does MES verify pellet counts — automatic via Machine Integrator,
  operator entry, weight-based
- How is "lot continuity" interpreted operationally
- How is assembly completion validated and recorded
- What welding and inspection data must be recorded
- How are rod serial numbers generated (confirm with Session 1E)

**Rod Inspection (SOW Appendix B §7.3)**

> *"Surface/Visual, dimensional, weight/buoyancy, and gamma inspections
> are performed on sealed rods. Inspection confirms dimensional
> accuracy, structural integrity, cleanliness, and internal composition
> of each fuel rod before final fuel assembly. The process begins with
> x-ray and/or ultrasonic testing to ensure rods meet dimensional
> tolerances."*

- How does WEC plan to capture surface/visual inspection results
- Dimensional inspection: x-ray, ultrasonic — automated capture
- Weight/buoyancy inspection: how does this work operationally
- Gamma inspection: how is the result captured and linked to the rod
- Disposition flow for rods that fail inspection (cross-reference
  Day 2 Session 2F Quality module disposition logic)

**Rod Storage between steps**

- **Open question (OQ-04):** SOW Appendix B §8 covers Pellet and Powder
  Storage but does not separately describe rod storage. Where are
  finished rods stored before magazine loading? What does MES need to
  track? Cross-reference Day 2 Session 2G Warehouse Management module

**Calibration thread for 3A**

- Per SOW Appendix A §6 explicit examples: dimension gauges,
  non-destructive testing equipment — heavily relevant here
- X-ray, ultrasonic, gamma inspection equipment calibration enforcement

---

## Session 3B — Magazine Loading (SOW Appendix B §9)

**Objective:** Walk through magazine loading.

**SOW reference:** Appendix B §9 Magazine Loading.

> *"Rods are loaded into assembly magazines in specific arrangements.
> MES should enforce correct rod selection, validate serial numbers,
> document rod placement within magazines, and ensure full material
> traceability. Operator instructions and deviation logging are
> required."*

### Topics

- How are rod arrangements defined — per product type, per customer
  order, per assembly type
- How will MES enforce correct rod selection — barcode scan, RFID
  read, manual confirmation
- How will rod placement be documented within the magazine
- How will operator instructions be delivered (cross-reference Day 2
  Session 2E Production module work instructions)
- How will deviation logging work at this step (cross-reference Session
  3E Deviate to Resolve)

**Calibration thread for 3B**

- Inspection devices used for arrangement validation, if any

---

## Session 3C — Fuel Assembly, Packing, Shipping (SOW Appendix B §10)

**Objective:** Walk through the final manufacturing step.

**SOW reference:** Appendix B §10 Fuel Assembly, Packing, Shipping.

> *"This last step assembles fuel rods into complete assemblies
> (skeletons), performs final inspections, applies protective
> packaging, and ships the product to nuclear power…"*

> *(SOW text is truncated at the end of Appendix B in the PDF —
> confirm with WEC if more detail exists.)*

### Topics

- How is the fuel assembly built from magazines — physical process,
  who does what, what does MES record
- What final inspections are performed; how are results captured
- How is protective packaging applied; what is the operator workflow
- How is the shipment prepared — labels, paperwork, electronic
  documentation
- Relationship to Appendix A §7 Weight to Pack and §8 Package to Ship —
  covered as scenarios in Session 3F; here we capture the
  physical/operational reality
- How does the customer (nuclear power) receive the fuel assemblies

**Calibration thread for 3C**

- Final inspection equipment — dimensional, weight, visual

---

## Session 3D — Test to Release (SOW Appendix A §3)

**Objective:** Walk through the Test to Release business scenario —
sampling, testing, analyzing, releasing uranium product based on
quality specifications — with WEC describing how it operates across
the production line we walked on Day 2 and Day 3 morning.

**SOW reference:** Appendix A §3 Test to Release; Appendix A System
Application Matrix — Test to Release rows (LIMS/LABWARE,
LIMS/LABWARE+Lab Instrument, ERP/SAP ECC, SCADA/DCS, MES/APRISO).

> *"'Test to Release' in a conversion plant is the process of sampling,
> testing, analyzing, and releasing uranium product based on quality
> specifications before approval for storage or further production."*

### Topics

The SOW Application Matrix names the systems and roles for Test to
Release. For each row below, capture WEC's operational intent.

- **LIMS (LABWARE):** receive sample ID from MES automatically;
  schedule tests based on equipment availability and priority; capture
  results directly from lab instruments; apply pass/fail logic based
  on specifications; send dispositions and reason codes back to MES
- **LIMS / LABWARE + Lab Instrument:** run automated tests; stream
  results directly to LIMS; flag equipment status for scheduling
  visibility
- **ERP (SAP ECC):** synchronize material master, batch status, and
  inventory with MES; provide enterprise-wide visibility of
  released/held batches
- **SCADA / DCS:** display live sample status to control room
  operators; provide process parameter adjustments based on lab
  results; enforce production pauses if critical sample fails
- **MES (APRISO):** automated carrier and equipment interlocks based
  on QA status; display real-time lab test status to operators; manage
  digital chain of custody from sampling through release. Cross-reference
  Day 2 Session 2F Quality module for module-level configuration

---

## Session 3E — Deviate to Resolve (SOW Appendix A §2)

**Objective:** Walk through the Deviate to Resolve business scenario
— the structured process of managing deviations.

**SOW reference:** Appendix A §2 Deviate to Resolve; Appendix A System
Application Matrix — Deviate to Resolve rows (MES/APRISO, QMS/EPN,
PLM/ENOVIA).

> *"In nuclear-grade manufacturing, 'Deviate to Resolve' refers to the
> structured process of managing deviations (that do not have
> pre-defined and approved rework paths) from expected product or
> process standards when those deviations could impact safety,
> compliance, or performance. It encompasses detection, documentation,
> root cause analysis, corrective action, and final disposition
> (e.g., rework, scrap, or use-as-is)."*

### Topics

- **Process scope per SOW:** detection, documentation, root cause
  analysis, corrective action, final disposition (rework, scrap,
  use-as-is)
- **MES (APRISO) role per SOW:** execution, inspection, SPC, deviation
  triggers (cross-reference Day 2 Session 2F Quality module SPC and
  disposition logic)
- **QMS / EPN role per SOW:** Quality Notification, PLM specs, EH&S
  compliance — how does notification flow from MES to QMS/EPN, what
  does QMS/EPN return
- **PLM (ENOVIA) role per SOW:** product specs, drawings, BOM
- **Open question (OQ-09):** what triggers a deviation when no
  pre-approved rework path exists
- **Per SOW Assumption A-08:** the QMS system is currently part of PLM
  and will stay as such until a new system is determined

---

## Session 3F — Product Certification + Weight to Pack + Package to Ship

**Objective:** Walk through three end-of-line business scenarios
together: Product Certification to Release (App. A §4), Weight to Pack
(App. A §7), Package to Ship (App. A §8). Grouped because they all
operate at the back end of the line and share several systems.

**SOW reference:** Appendix A §4 Product Certification to Release;
Appendix A §7 Weight to Pack; Appendix A §8 Package to Ship; Appendix
A System Application Matrix.

### Product Certification to Release

> *"'Product Certification to Release' Process - BOM certification
> data is tracked and organized by time and nonconformance, links end
> to end products certification and stored and restrained for WEC in
> an archive. Collects and organizes to use for Archives. Does not
> certify nuclear but does certify non-nuclear materials."*

**Topics:**
- BOM certification data: what specifically does WEC mean operationally
- How is data organised by time and nonconformance
- End-to-end products certification linkage
- Archive storage via PRIME (per SOW System Application Matrix)
- Scope clarification: SOW says "does not certify nuclear but does
  certify non-nuclear materials" — confirm interpretation

### Weight to Pack

> *"'Weight to Pack' refers to the end-stage process of measuring,
> recording, and packaging of uranium bearing material such as uranium
> oxide into compliant containers, ensuring each unit is precisely
> weighed, properly labeled, and fully traceable."*

**Topics per SOW Application Matrix:**
- **MES (APRISO):** weighing, packing, labeling, interlocks — confirm
  Machine Integrator from smart scales (per SOW Assumption A-15) vs.
  manual entry
- **AGV (Automation):** material transport, location validation
- **LIMS (Labware):** QA release, usage decision
- **ERP (SAP ECC):** inventory, shipment, compliance
- **Analytics (Power BI):** KPI dashboards, traceability
- **Integration (OPC-UA, REST APIs):** real-time data exchange

### Package to Ship

> *"'Package to Ship' represents the complete set of activities
> required to take a finished product from the end of manufacturing
> through final packing and preparation for customer delivery. It
> captures all functional steps, system interactions, and data flows
> that ensure product is properly packaged, labeled, documented, and
> transferred to logistics for shipment."*

**Topics per SOW Application Matrix:**
- **MES (APRISO):** execution, inspection, SPC, deviation triggers,
  machine interface, data flow
- **ERP (SAP ECC):** Quality Notification, PLM specs, EH&S compliance
- **PLM (ENOVIA):** product specs, drawings, BOM
- **Power BI / Data Lake:** real-time KPI dashboards
- **Leading 2 Lean:** preventive maintenance linked to defect data —
  what does WEC mean operationally

---

## Session 3G — Asset to Maintain (SOW Appendix A §5)

**Objective:** Walk through the Asset to Maintain business scenario —
the entire lifecycle of equipment after commissioning — and the
boundary with the L2L (Leading2Lean) CMMS that the SOW places out of
scope for deployment but in scope for integration.

**SOW reference:** Appendix A §5 Asset to Maintain; Appendix A System
Application Matrix — Asset to Maintain rows; SOW §3 Out of Scope
("Deployment of CMMS modules"); SOW Assumption A-19 (24x7 continuous
production).

> *"'Asset to Maintain' refers to the entire lifecycle of equipment
> after commissioning. It focuses on reliability, uptime, cost, and
> machine performance."*

### Topics

- **CMMS (L2L) role per SOW row:** equipment registry, work orders,
  PM/PDM, spare parts, PM schedule, dispatch/work, OMNs, dispatches,
  and operator checklists; receives condition and usage data from MES
- **ERP (SAP ECC) role per SOW row:** BOM, production cost tracking,
  cost/finance, inventory; integrated with L2L for ordering and stock
  reservations
- **MES (APRISO) role per SOW row:** runtime/usage, machine condition
  and data, PM feedback; Apriso captures runtime, condition monitoring,
  and process execution metrics; feeds back to L2L for PM compliance
  and predictive alerts
- How does WEC envision the operator UX when equipment is in PM, out
  of calibration, or otherwise unavailable
- Per SOW §3: deployment of CMMS modules is out of scope — what does
  WEC interpret as the boundary
- Per SOW Assumption A-15: which equipment is in scope for condition
  monitoring back to L2L

---

## Session 3H — Integrations: scope + Enterprise + Manufacturing systems

**Objective:** Confirm the integration scope, responsibility split, and
the system-by-system inventory required by SOW §2.4.

**SOW reference:** Section 2.4 Integration.

> **Scope and split:** *"SI shall integrate the MES modules with other
> ISA-95 defined Level 2, 3 and 4 digital systems… The SI shall be
> responsible for integrating with manufacturing systems (ISA-95 Level
> 2 and 3), including any necessary middleware or connectors. For
> Enterprise systems (generally ISA-95 Level 4), the SI shall be
> responsible for the (Apriso) Business Integrator and WEC will be
> responsible for the connector associated with the Enterprise systems."*

### Topics

**Scope and responsibility split**
- ISA-95 layering: confirm what each named system is and at what level
- SI responsibility for Manufacturing systems (Levels 2, 3) — middleware
  or connectors as needed
- Split for Enterprise systems (Level 4) — SI owns Apriso Business
  Integrator; WEC owns connector on the Enterprise system side
- **Open question (OQ-10):** what WEC standard approaches exist that
  the SI should follow
- Integration testing approach per SOW: multiple cycles assumed; all
  integration activities reviewed and approved by WEC personnel
- Deliverables tied to integration: Deliverable 6 (Integration Test
  Plan), Deliverable 7 (Integration Test Execution & Remediation)
- Per SOW Assumption A-03: all integrations will leverage approved
  security and data transfer protocols

**Enterprise Level Systems (per SOW §2.4)**

> *"ERP – SAP ECC 6 EHP8; PLM – Dassault 3DExperience; QMS – A custom
> module which resides within Dassault 3DExperience; PRIME – The
> Westinghouse process, records and information management environment
> for long term document and image retention based upon the OpenText
> Documentum platform; ETAPS – A Westinghouse developed custom Employee
> training program."*

- **ERP — SAP ECC 6 EHP8:** confirm scope (production orders inbound,
  master data, BOM, Goods Issue/Receipt, batch status); per SOW
  Assumption A-07, one SAP instance with LEU+ plant code
- **PLM — Dassault 3DExperience:** confirm scope; per SOW Assumption
  A-09, Enovia is the source of truth on Certifications of machines
- **QMS — Dassault 3DExperience custom module:** per SOW Assumption
  A-08, QMS is currently part of PLM and will stay as such until a new
  system is determined and functional requirements are defined
- **PRIME (OpenText Documentum):** long-term document and image
  retention — what triggers PRIME transmission; what retention period
- **ETAPS:** per SOW Assumption A-10, source of truth for People
  Certifications; per SOW Assumption A-17, any user interaction in
  Apriso implies a check against ETAP and SSO
- **EHS:** per SOW Assumption A-18, Apriso fulfills EHS requirements
  in conjunction with PLM and ETAPS; the SAP module for EHS is not
  in use

**Manufacturing Systems (per SOW §2.4)**

> *"LIMS – Labware; GSQA – Westinghouse developed custom Global
> Supplier Quality system; CMMS – Leading2Lean (L2L); Control System
> IIOT – vendor not chosen; DCS – vendor not chosen
> (Rockwell/Honeywell/ABB candidates); PLCs – vendor not chosen
> (Rockwell expected); AGV/AMR with Fleet Manager – vendor not chosen."*

- **LIMS (Labware):** commercial off the shelf; cross-reference
  Sessions 2B and 3D
- **GSQA:** Westinghouse-developed custom Global Supplier Quality
  system — confirm WEC's intended scope of MES interaction
- **CMMS (Leading2Lean / L2L):** per SOW §3 deployment is out of scope;
  cross-reference Session 3G Asset to Maintain
- **Control System IIOT:** vendor not chosen
- **DCS:** vendor not chosen. **Open question (OQ-07):** when will
  selection be finalised
- **PLCs:** Rockwell expected. **Open question (OQ-08):** confirm
- **AGV/AMR:** vendor not chosen. Per SOW §3, AGV/AMR system
  implementation is out of scope, integration with the AGV fleet
  manager is in scope. Per SOW Assumption A-13, WEC will coordinate
  required design communication between SI and the chosen AGV/AMR
  vendor
- **Pre-commissioning system list per SOW §2.7.2:** MES, DCS, subset
  of PLCs, GSQA, LabWare, ETAPS, AGV fleet management, "and possibly
  other digital systems" must be connected during pre-commissioning

**Data Migration (SOW §2.3)**
- **Open question (OQ-12):** what legacy production and quality data
  is in scope; SOW says "identified during Configuration and
  Development activity" — start the identification here

**Data Analytics (SOW §2.5)**
- **Open question (OQ-13):** which Apriso analytics tools does WEC
  want activated; how will they be demonstrated
- Out of scope per SOW §3: full-scale data lake, advanced AI/ML,
  non-MES business reports, global analytics platforms beyond Apriso
  reporting

---
---

# DAY 4 — MVP, Architecture, Synthesis (half day)

**Theme:** Synthesis. Take everything from Days 1–3 and turn it into
agreed MVP scope, validated architecture, confirmed assumptions, and
reconfirmed deliverable timeline.

**SOW reference:** §2.1 (deliverable framing), §2.2 (hardware), §2.6
(UAT acceptance criteria), §2.7 (UAT), §2.7.2 (pre-commissioning),
§2.8 (Hypercare), §2.9 (Training), §2.10 (Project Governance), §3 (Out
of Scope), §4 (Change Requests), §5 (Deliverables and Milestones),
§6 (Assumptions).

| Time | Duration | Topic | Owner |
|---|---|---|---|
| 08:00 | 0:15 | Day 4 opening — recap of Days 1–3 open items | Andea SA |
| 08:15 | 1:00 | Session 4A — MVP Scope Definition | Andea SA + WEC Lead |
| 09:15 | 1:00 | Session 4B — System Architecture & Hardware Sizing | Andea SA |
| 10:15 | 0:15 | Break | — |
| 10:30 | 0:45 | Session 4C — Assumptions Confirmation (SOW §6) | All |
| 11:15 | 0:30 | Session 4D — Open Items Resolution | All |
| 11:45 | 0:15 | Session 4E — Next Steps, Deliverables & Timeline | Andea SA |
| 12:00 | — | End of Workshop | — |

---

## Session 4A — MVP Scope Definition

**Objective:** Agree which functional areas and capabilities are
delivered at go-live (MVP) and which are deferred, based on Days 1–3.

**SOW reference:** §2.6 UAT acceptance criteria; §3 Out of Scope;
§4 Change Requests; §2.7.2 Pre-commissioning.

> **§2.6 acceptance criteria:** *"All business use-cases and functional
> requirements identified in the 'MES Business Use Cases' and
> 'Functional Requirements Specification' are fully implemented,
> tested, remediated and accepted; All integrations pass end-to-end
> testing; No high-severity defects remain open at go-live; All
> documentation is complete and approved."*

> **Andea prep required:** Draft MVP scope table prepared overnight
> after Day 3 and shared with WEC before Day 4. WEC reacts to the
> draft — this is not a blank-canvas discussion.

### Topics

- Acceptance criteria from SOW §2.6
- Pre-commissioning readiness from SOW §2.7.2 — MES, DCS, subset of
  PLCs, GSQA, LabWare, ETAPS, AGV fleet management, possibly others —
  must be connected by May 2027
- MVP scope per Appendix B process area
- MVP scope per Appendix A business scenario
- MVP scope per Apriso module (Production, Quality, Warehouse Management)
- Out of Scope items confirmed per SOW §3:
  - Infrastructure (servers, network hardware) and software
    procurement
  - Non-MES related automation or SCADA projects
  - Implementation of an AGV/AMR System and the AGV/AMR Equipment
  - Changes to the Business Process Control System
  - Changes to Westinghouse in-house developed software
  - Custom ERP or SCADA applications
  - Full-scale data lake creation or advanced AI/ML predictive
    analytics projects
  - Reengineering of non-manufacturing business processes
  - Ongoing production support beyond the agreed Hypercare period
  - Continuous improvement enhancements after stabilisation
  - Creation of non-MES business reports
  - Deployment of CMMS modules
  - Implementation of global analytics platforms or corporate data
    warehouses beyond Apriso reporting
  - Development or modification of PLC logic/programming
- Change requests per SOW §4

---

## Session 4B — System Architecture & Hardware Sizing

**Objective:** Validate the proposed MES architecture and confirm
inputs for the SOW Hardware Sizing deliverable.

**SOW reference:** §2.1 (process and data flow map, gap-fill);
§2.2.1 MES Hardware; Deliverable 2 (Hardware Requirements and
Recommendations — Final Version, due April 30, 2026).

> **§2.2.1:** *"Hardware delivered on MES server hardware shall be
> sufficient to support a procurement specification. Information on
> terminals types shall be sufficient to permit evaluation by WEC for
> final selection for each user role or user location. WEC is
> responsible for all hardware procurements."*

### Topics

- MES server hardware
- Terminal types (Day 1 Session 1F user role list feeds this)
- Hardware procurement responsibility (WEC)
- Apriso modules in scope per SOW §2.1 — Production, Quality, Warehouse
  Management (cross-reference Day 2 Sessions 2E, 2F, 2G)
- Integration architecture per SOW §2.4 — ISA-95 layering
- Pre-commissioning environment per SOW §2.7.2
- Process and Data Flow Map per SOW §2.1 — Day 1 Session 1E (lot
  identity), Day 2 (process areas + modules), Day 3 (downstream +
  scenarios + integrations) feed this
- Gap-fill analysis per SOW §2.1 — reviewed with Dassault and WEC

---

## Session 4C — Assumptions Confirmation (SOW §6)

**Objective:** Walk through every assumption in SOW Section 6 and
obtain formal WEC confirmation or correction on each.

**SOW reference:** Section 6 Assumptions.

> All items below are sourced verbatim or close-paraphrase from SOW §6.

| # | SOW Assumption | Status |
|---|---|---|
| A-01 | MES licensing and infrastructure will be provided by Westinghouse | TBC |
| A-02 | Equipment and tooling resource count is estimated to be 270–324 | TBC |
| A-03 | All integrations will leverage approved security and data transfer protocols | TBC |
| A-04 | Traceability between requirements, test cases, and delivered functionality is maintained throughout the project lifecycle | TBC |
| A-05 | Technical requirements (business rules) will leverage an AI-based business rules extraction model to apply detailed configuration rules | TBC |
| A-06 | Concurrent SAP and equipment development will occur, and will in some cases require simulated data to model solutions | TBC |
| A-07 | There is one SAP instance with a plant code that identifies the LEU+ plant | TBC |
| A-08 | The QMS system is currently part of PLM and will stay as such until a new system is determined and functional requirements are defined | TBC |
| A-09 | Enovia will be the source of truth on Certifications of machines | TBC |
| A-10 | ETAPS is the source of truth for People Certifications | TBC |
| A-11 | All sign-offs and approvals are electronic | TBC |
| A-12 | All notifications are electronic | TBC |
| A-13 | WEC will coordinate required design communication between the System Integrator for Apriso and the chosen AGV and AMR vendor | TBC |
| A-14 | Personas and permissions cover the IAM requirements | TBC |
| A-15 | Equipment, such as machines for filling and scales for weighing, will be smart (i.e., controllable) and connected to the Plant control system and/or Apriso Machine integrator | TBC |
| A-16 | Templates for Reports, Forms, Screens, etc. will be developed during the project | TBC |
| A-17 | Any user interaction in Apriso implies a check against ETAP and SSO for access privileges and certification of person to be able to complete the task | TBC |
| A-18 | Apriso will fulfill Environmental, Health, and Safety requirements in conjunction with PLM and ETAPS as required. The SAP module for EHS is not in use | TBC |
| A-19 | The expectation for the Apriso MES is to be functioning and support 24x7 continuous production flow | TBC |
| A-20 | WEC code storage environment will be accessible for SI | TBC |

---

## Session 4D — Open Items Resolution

**Objective:** Resolve as many parking lot items from Days 1–3 as
possible with decision-makers in the room.

### Format

- Andea presents the consolidated open items list
- Each item: description, why it matters, proposed resolution
- WEC provides answer or assigns owner with due date
- Unresolved items logged as formal actions
- Items that change scope trigger a WEC Change Request per SOW §4

---

## Session 4E — Next Steps, Deliverables & Timeline

**Objective:** Confirm post-workshop commitments on both sides and
reconfirm the SOW deliverable timeline.

**SOW reference:** §2.7 UAT (Deliverable 8); §2.8 Hypercare; §2.9
Training (Deliverables 13, 14); §2.10 Project Governance; §5 Key
Deliverables and Milestones.

### SOW deliverables (per §5.1)

| # | Deliverable | Target due date |
|---|---|---|
| 1 | Functional and Technical Design Documents including Process and Data Flow Maps | April 17, 2026 |
| 2 | Hardware Requirements and Recommendations – Final Version | April 30, 2026 |
| 3–7 | Configuration & Development approach; Integration Test Plan & Execution; etc. | To be proposed by SI |
| 8 | User Acceptance Test Plan with Test Cases | To be proposed by SI, circa April 2027 |
| 9 | MES Installation Documentation | Per SOW table |
| 12 | UAT Results (original + remediation) | To be proposed by SI, February 2028 |
| 13 | Training materials for all user levels | To be proposed by SI, circa May 2027 |
| 14 | Initial training of personnel (4 sessions) | To be proposed by SI, circa July 2027 |

### SOW Tentative LEU+ Program Timeline (per §5.2)

- Dec 2025 — Expected contract award
- Jan/Feb 2026 — Requirements Workshops *(SOW shows "Jan/Feb 2025" —
  flagged as PDF typo, OQ-11)*
- March 2026 — Technical Requirements Complete *(SOW shows "March 2025"
  — flagged as PDF typo, OQ-11)*
- TBD — Deliverables 3–7
- TBD — Configuration and Development
- TBD — Simulated Manufacturing and Testing
- May 2027 — Pre-commissioning facility ready
- May 2027 — Initial training of personnel
- October 2027 – February 2028 — Production Equipment UAT / Commissioning
- March 2028 — Go Live
- March – July 2028 — Product Qualification

### Training (SOW §2.9)

- Up to 4 sessions; multiple user levels; 2 remote, 2 on-site
- Additional training session prior to early UAT (per §2.7.2)

### Hypercare (SOW §2.8)

- March 2028 to July 2028
- On-site within 2 days
- Initial proposal: 1 on-site for 1-week period

### Project Governance (SOW §2.10)

- Weekly status reports
- Monthly steering committee
- Formal change request process
- Risk and issue tracking

---
---

# ANDEA INTERNAL PREP NOTES

*This section is for Andea facilitators only. Not shared with WEC.*

---

## Source rule for v0.7.0

Every session, description, topic and assumption in this agenda is
sourced from `CFFF-25-44_Revision_0.pdf`. Operational questions added
by Andea use SOW vocabulary as the anchor and ask WEC how they intend
to operate LEU+. No content from Andea-internal documents has been
included.

When Andea-internal scoping work is reconciled with the SOW
post-workshop, additional topics may be added in the Conceptual
Design phase — but they cannot appear in the WEC-facing workshop
agenda unless they are sourced from the SOW.

---

## Facilitation Principles

- Information gathering, not design — Andea asks, WEC answers
- Operational learning first — Day 1 builds the foundation; Days 2 and
  3 build on it
- Modules are first-class citizens — Day 2 afternoon dedicates a full
  hour to each of Production, Quality, Warehouse Management
- Capture everything in real time — one SA facilitates, one takes notes
- Use the parking lot actively
- Andea has no prior nuclear fuel manufacturing experience — ask "why"
  more than usual; leverage WEC SMEs for nuclear context
- No PM at workshops

---

## SOW PDF coverage check

| SOW reference | Where covered |
|---|---|
| §1 Introduction | Day 1 opening |
| §2.1 Detailed Design (UI, user roles) | Session 1F |
| §2.1 Detailed Design (Apriso modules: Production / Quality / Warehouse Management) | **Sessions 2E, 2F, 2G** |
| §2.1 Detailed Design (process & data flow map, gap-fill) | Session 4B |
| §2.2 MES Hardware | Session 4B |
| §2.3 Data Migration | Session 3H |
| §2.4 Integration | Session 3H |
| §2.5 Data Analytics | Session 3H |
| §2.6 UAT acceptance criteria | Session 4A |
| §2.7 UAT | Session 4E |
| §2.7.2 Pre-commissioning | Sessions 4A, 4B |
| §2.8 Hypercare | Session 4E |
| §2.9 Training | Session 4E |
| §2.10 Project Governance | Session 4E |
| §3 Out of Scope | Session 4A |
| §4 Change Requests | Session 4A |
| §5 Deliverables and Milestones | Session 4E |
| §6 Assumptions | Session 4C; assumption-specific topics in Sessions 1B, 1C, 1D, 1F, 2A, 2D, 2E, 2F, 2G, 3F, 3G, 3H |
| Appendix A §1 Plan to Produce | Session 1D |
| Appendix A §2 Deviate to Resolve | Session 3E |
| Appendix A §3 Test to Release | Session 3D |
| Appendix A §4 Product Certification to Release | Session 3F |
| Appendix A §5 Asset to Maintain | Session 3G |
| Appendix A §6 Calibration Equipment Lifecycle | Calibration thread woven through Sessions 2A–2D and 3A–3C |
| Appendix A §7 Weight to Pack | Session 3F |
| Appendix A §8 Package to Ship | Session 3F |
| Appendix A System Application Matrix | Sessions 1D, 3D, 3E, 3F, 3G |
| Appendix B §1 UF6 feed handling | Session 2A |
| Appendix B §2 Conversion | Session 2A |
| Appendix B §3 Product withdrawal | Session 2A |
| Appendix B §4 Sampling and Quality Control | Session 2B |
| Appendix B §5 Powder Blending | Session 2C |
| Appendix B §6.1 Pellet Press | Session 2C |
| Appendix B §6.2 Pellet Grinding & Inspection | Session 2C |
| Appendix B §6.3 Pellet Coating | Session 2C |
| Appendix B §6.4 URRS | Session 2C |
| Appendix B §7.1 Tube Preparation | Session 3A |
| Appendix B §7.2 Rod Loading | Session 3A |
| Appendix B §7.3 Rod Inspection | Session 3A |
| Appendix B §8 Pellet and Powder Storage | Session 2D (+ Session 2G WM module) |
| Appendix B §9 Magazine Loading | Session 3B |
| Appendix B §10 Fuel Assembly, Packing, Shipping | Session 3C |

---

## Open questions for WEC (sourced only from SOW gaps)

| # | Question | SOW source / gap | Session |
|---|---|---|---|
| OQ-01 | Which user roles does WEC expect on MES screens? | §2.1 | 1F |
| OQ-02 | What does the Plan to Produce row "Calibration" Application/Role mean? SOW row is empty | App. A Matrix | 1D |
| OQ-03 | What does the Plan to Produce row "CMMS / L2L — Fuel Assembly Part Numbers" mean operationally? | App. A Matrix | 1D |
| OQ-04 | Where does Rod Storage sit? Appendix B describes Pellet/Powder Storage but not separately rod storage | App. B §8 / §9 | 3A |
| OQ-05 | Full list of equipment categories under Calibration Equipment Lifecycle — SOW says "etc." | App. A §6 | Day 2/3 thread |
| OQ-06 | Full list of sample attributes — SOW lists weight, composition, moisture, "etc." | App. B §4 | 2B |
| OQ-07 | When will DCS and IIOT vendors be selected? | §2.4 | 3H |
| OQ-08 | Confirmation of Rockwell PLCs | §2.4 | 3H |
| OQ-09 | What triggers a Deviate to Resolve when no pre-approved rework path exists? | App. A §2 | 3E |
| OQ-10 | What WEC standard approaches exist that the SI should follow? | §2.4 | 3H |
| OQ-11 | SOW timeline shows "Jan/Feb 2025" and "March 2025" — confirm intended dates | §5.2 | 4E |
| OQ-12 | What legacy production and quality data is in scope for migration? | §2.3 | 3H |
| OQ-13 | Which Apriso analytics tools does WEC want activated? | §2.5 | 3H |

---

## Pre-Workshop Checklist

- [ ] Confirm WEC attendee list and SME coverage per day, especially:
  - Plant Manager for Day 1 morning (plant tour)
  - Production SME for Day 1, 2, and 3 mornings
  - Quality / Lab SME for Day 2 afternoon (Session 2F) and Day 3
    (Sessions 3D, 3E, 3F)
  - Warehouse / Inventory SME for Day 2 afternoon (Session 2G)
  - Maintenance / Calibration Lead for Day 2 thread and Day 3 Session 3G
  - IT / Integration Lead, SAP Lead, PLM Lead for Day 3 afternoon
  - Regulatory Lead for Day 1 Session 1F
- [ ] Confirm dates, location (on-site preferred for plant tour), and
  logistics
- [ ] Send agenda to WEC at least 1 week before Day 1
- [ ] Prepare draft MVP scope table overnight after Day 3
- [ ] Prepare consolidated open items list overnight after Day 3
- [ ] Print or display assumptions table (A-01 to A-20) for Session 4C
- [ ] Prepare one-page architecture overview slide for Session 4B
- [ ] Review Deliverable 2 (Hardware Sizing) status (due April 30, 2026)

---

## Risk Flags

| Risk | Impact | Mitigation |
|---|---|---|
| Deliverable 1 already past due (April 17, 2026) per SOW §5 | High | Agree revised timeline post-workshop with PM |
| DCS/PLC/IIOT/AGV vendors not yet selected per SOW §2.4 | Medium | Log as open items (OQ-07, OQ-08); agree interim design approach |
| New requirements surfaced in workshops | Medium | Formal change process per SOW §4 |
| WEC SMEs unprepared on specific Appendix A or B areas | Medium | Send agenda 1 week before workshops |
| Day 1 pace — plant tour + 6 sessions in 8.75h | Medium | Use parking lot; Sessions 1B and 1C are highest-risk overruns |
| Day 2 pace — 4 morning Appendix B sessions + 3 module sessions afternoon | Medium | Sessions 2C is content-heavy (blending + 4 pellet sub-steps); modules each have 1 hour, monitor each closely |
| Day 3 pace — 3 Appendix B sessions + 4 Appendix A scenarios + integrations in 8.75h | High | Heaviest day; consider moving Session 3F (3 scenarios grouped) ahead if running short |

---

## Parking Lot

| # | Topic | Question / Issue | Session raised | Owner | Due |
|---|---|---|---|---|---|
| PL-001 | | | | | |
