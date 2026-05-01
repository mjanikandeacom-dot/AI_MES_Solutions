# WEC_LEU_Plus — Workshop Preparation

## Purpose
Workshop preparation material for requirements-gathering sessions with WEC in May 2026.
Structured around the 8 end-to-end business scenarios from SOW Appendix A, with full
functional requirement coverage extracted from Andea's Scope and Assumptions.xlsx.

---

## Context for Workshop Facilitators

**What Andea already knows (from RFP scoping):**
Andea has already mapped FR-001 through FR-131+ to development tasks, sized them,
and defined implementation assumptions. The workshops are NOT starting from zero.
The workshops must:
1. Walk WEC through each process area to confirm Andea's understanding is correct
2. Fill gaps where requirements are unclear or missing
3. Correct assumptions that were wrong during the RFP phase
4. Capture WEC's operational reality — how they actually work, not just what they want

**Key nuclear-specific topics requiring deep focus:**
- Uranium material accountability (PATRIC integration) — no Andea precedent
- Enrichment lot traceability end-to-end (UF6 → pellet → rod → assembly)
- Nuclear-grade quality hold/release rules and regulatory compliance points
- ETAPS certification enforcement at every operation step

**Two architects attending:** mjanik + 1 colleague

---

## Workshop Agenda Structure

Recommended: 4–5 sessions, each 3–4 hours, structured by business scenario cluster.

### Session 1 — Plan to Produce (Production Execution)
*Covers: production planning, order management, operator console, scheduling*

### Session 2 — Conversion & Quality (Test to Release + Deviate to Resolve)
*Covers: UF6 feed, conversion, sampling, QC, LIMS, nonconformance, holds*

### Session 3 — Manufacturing Execution (Weight to Pack)
*Covers: blending, pellet manufacturing, rod manufacturing, storage, weighing, packing*

### Session 4 — Logistics & Compliance (Package to Ship + Product Certification)
*Covers: shipping, PATRIC, PRIME, certification, genealogy, uranium accountability*

### Session 5 — Asset & Maintenance + Cross-cutting (Asset to Maintain + Calibration)
*Covers: equipment lifecycle, calibration, L2L CMMS integration, integrations overview*

---

## Session 1 — Plan to Produce

### What Andea already has
- SAP inbound: Production Order Download, Contracts Download, Sales Order Download (FR-001, size M)
- SAP inbound: Master Data from SAP (FR-030, size M)
- Supervisor Console: Activate/list orders, production history, complete order (FR-001, size M)
- Supervisor Console: Display long-term production requirements with filtering (FR-116, size L)
- Supervisor Console: Change order priorities (FR-131, size S)
- Supervisor Console: Production Order update based on new planning data from ERP (FR-123, size S)
- Operator Console: Display BOM for Fuel Assembly Part Numbers (FR-120, size S)
- Operator Console: Validate material availability at operation start (FR-004, size XS)
- Operator Console: Validate machine certification at operation start (FR-005, size XS)
- Operator Console: Record start/finish time, quantities, equipment, enrichment lot IDs (FR-126, size XS each)
- Operator Console: Enforce operator checklist confirmation (FR-127, size S)
- Operator Console: Start/stop machines (FR-129, size S)
- Operator Console: Start production order out of schedule with supervisor authorisation (FR-131, size M)
- Scheduling: Basic optimisation for tube prep scheduling (FR-009, size L)
- Scheduling: Basic optimisation for rod scheduling and cart usage (FR-010, size L)
- Skills Management: Validate operator certifications and qualifications (FR-002, size M each)
- Skills Management: Supervisor sign-off exceptions to operator qualifications (FR-003, size S)
- Plant Monitoring: Display real-time plant status for technician dispatch (FR-040, size L)
- SIMIO scheduling integration assumed in scope

### Key questions to ask WEC
1. Walk us through how a production order is created and released in SAP for the LEU+ plant.
   What data comes with the order — routing, BOM, quantities, due dates?
2. How does the daily shop schedule reach operators? Is it SAP-driven, manually adjusted,
   or does a scheduler intervene between SAP and the shop floor?
3. How many distinct work centres / production lines will exist at LEU+? What is the
   organisational hierarchy (Facility > Department > Production Line > Work Centre)?
4. How are operator qualifications and certifications managed today?
   ETAPS is the source of truth — how does a certification get created, updated, or revoked?
   What happens if an operator starts a job and their certification expires mid-shift?
5. What does a supervisor approval workflow look like when an operator is out-of-qualification?
   Who approves, what is logged, is it electronic?
6. When a production order needs to be started out of schedule — what triggers that,
   who authorises it, and what needs to be recorded?
7. What level of scheduling optimisation is expected? The RFP assumes basic optimisation
   for tube prep and rod scheduling. Is SIMIO the tool WEC will use for capacity planning?
   What does Apriso need to receive from SIMIO and send back?
8. What KPIs and real-time dashboards do supervisors and plant managers need?
   What decisions are made based on real-time plant status?
9. Are there shift management requirements — handover, shift reports, shift-based aggregation?
10. How many concurrent users are expected on the production execution screens?
    Is the 24x7 operation split across shifts, and how many operators per shift per area?

---

## Session 2 — Test to Release + Deviate to Resolve

### What Andea already has
- LabWare outbound: Upload lab test results, create sample ID, notify sample status/location (FR-014, FR-015, FR-035)
- LabWare inbound: Receive lab test results with pass/fail, interlock logic, SRD results (FR-015, FR-017, FR-099, FR-101)
- Machine Integrator: SCADA data points for lab tests, IoT sensor condition data (FR-008, FR-014, size L/XS)
- Quality Execution: Monitor lab test samples — status, progress, location (FR-015, size M)
- Quality Execution: Quality screen to create defects (FR-025, size L)
- Quality Execution: Genealogy creation (FR-052, size XL)
- Quality Execution: Put cylinder on hold, trigger investigation, send to QMS/EPN on failed inspection (FR-105, size L)
- Quality Execution: Calculate conformity from receipt inspection vs. customer values (FR-101, size M)
- Quality Execution: Store sample type on creation (arriving ahead of truck, with truck, co-sampling) (FR-102, size M)
- Quality Execution: Screen to link tubes with sample ID (FR-103, size XS/S)
- Quality Execution: Check machine certification status in Enovia (FR-007, size M)
- QMS/EPN interface: Bidirectional web service in Apriso XML format
- Receiving Execution: Receive samples from customer (FR-102, size S)
- Receiving Execution: Screen for hold on cylinder + trigger investigation + QMS message (FR-105, size L)
- SPC Charts: Full SPC analysis setup (FR-033, size XL)
- Plan Determinations for lab test results: set up by WEC, Andea assists

### Key questions to ask WEC
1. Walk us through the complete sampling lifecycle — who takes a sample, when, where,
   how is it labelled, how does it reach the lab, and how does the result come back?
   What is the chain of custody requirement?
2. How many sample types exist? The scope assumes: arriving ahead of truck,
   arriving with truck, co-sampling — are there others?
3. What triggers a hold on a batch or cylinder? Who can place a hold? Who can release it?
   What must be recorded at each step?
4. When a failed inspection occurs, what is the exact escalation path?
   How does QMS/EPN (the Dassault quality module) get notified? What does it send back?
5. What is the Deviate to Resolve process in practice? When a deviation is detected
   that has no pre-approved rework path — who is involved, what is the decision workflow,
   and what does MES need to record vs. what does QMS handle?
6. What SPC control charts are required? Which process parameters are under SPC?
   What are the reaction rules when a control limit is breached?
7. How is the Shipper-Receiver Difference (SRD) test handled? This is a nuclear
   material balance calculation — what triggers it, who owns it, and what happens
   if the SRD is outside tolerance?
8. What are the hold types — Quality Inspection, Quarantine, Reuse, Scrap?
   What business rules govern each transition between hold states?
9. How does genealogy work in practice? If a defect is found in a finished fuel assembly,
   how far back does WEC need to trace — to which raw material lot, which equipment,
   which operator?
10. What regulatory or NRC reporting requirements touch MES quality data?
    Are there specific forms or data exports required for compliance?

---

## Session 3 — Weight to Pack (Manufacturing Execution)

### What Andea already has
- Production: Create blend orders tied to production orders, customer specs, due dates (FR-038, size XS)
- Production: Load sintering recipe based on WIP-linked order (FR-038, size S)
- Production: Support hybrid blending logic based on pellet enrichment profiles (FR-038 via Operator Console, size XL)
- Production: Create sintering batch ID with start date/time (FR-028, size S)
- Production: Create pellet batch traceability — many pellets to one batch (FR-042, size S)
- Production: Validate cart capacity rules (FR-042, size S)
- Production: Declare inventory as Molybdenum (FR-039, size S)
- Production: Build genealogy data for UO2 powder (FR-109, size M)
- Production: On machine stop event, track equipment utilisation and calculate performance (FR-024, size M)
- Production: Record equipment data for wear life (FR-115, size S)
- Production: Update machine capacity (FR-118, size XS)
- Supervisor Console: Modify sintering recipe by customer order (FR-038, size L)
- Supervisor Console: Blend orders linked to downstream rod/assembly orders (FR-054, size S)
- SAP inbound: Sintering recipes (FR-038, size M)
- Pack to Ship: On packing completion send print request for load label (FR-070, size M)
- Pack to Ship: Scan and verify seal (FR-071, size S)
- Shipping Execution: Scan by packaging, send UO2 packaging label print request (FR-109, size S)
- Shipping Execution: Trigger notification to TAPRA on packing list completion (FR-112, size S)
- TAPRA outbound: Send certification information of fuel assembly (FR-112)
- Printing outbound: Load label (FR-070), UO2 package label (FR-109)
- RFID inbound: Container move, tracking at location/zone/bin level (FR-089, size M)

### Key questions to ask WEC
1. Walk us through the powder blending process step by step.
   How many source lots can be blended? What determines the blend ratio?
   The scope assumes hybrid blending logic based on enrichment profiles — what does
   "hybrid" mean in WEC's context? Is the recipe fixed or calculated dynamically?
2. How does sintering work operationally? How many furnaces per press?
   The SOW notes 2–3 furnaces per press, up to 3 simultaneously. How does MES
   need to track which boats from which press go into which furnace at what time?
   What data is collected during sintering?
3. What is a "cart" in the pellet manufacturing process? What are the capacity rules?
   Who defines cart configurations and can they change per order?
4. What does the pellet lot identity look like? Is a lot tied to a single press run,
   a furnace load, or a blend batch? How does traceability work when pellets from
   multiple furnaces are combined?
5. What is Molybdenum in this context? Why would inventory be declared as Molybdenum,
   and what triggers that declaration?
6. For weighing and packing — what are the tolerance rules for pack weight?
   What happens if a container is over/under weight? Is reweighing required?
7. What is a "seal" in the Pack to Ship process? What does scanning and verifying
   a seal mean operationally? Is this a physical tamper-evident seal with a barcode?
8. What is TAPRA? This appears in the scope (FR-112) as a system that receives
   certification information of fuel assemblies and packing list notifications.
   Is TAPRA a customer system, a regulatory system, or internal?
9. What labelling is required at each stage — powder containers, pellet lots, rods,
   magazines, fuel assemblies? Who defines the label layouts?
10. What RFID infrastructure is planned? Is RFID at location/zone/bin level expected
    from day one, or is it a later phase?

---

## Session 4 — Package to Ship + Product Certification to Release

### What Andea already has
- PATRIC inbound: Integrate with PATRIC for uranium accountability (FR-032, size L)
- PATRIC outbound: Send seal information by shipping order (FR-096, size XS)
- PATRIC outbound: Send message to PATRIC (FR-096, size XS)
- PRIME outbound: Transmit certification certificates (FR-050, size L)
- PRIME outbound: Send data to be archived (FR-059, size S)
- PRIME outbound: Send QA data of the package (FR-109, size S)
- SAP outbound: Goods Issue delivery of finished goods (FR-077, size S)
- SAP outbound: Verify seal availability (FR-071, size S)
- SAP outbound: Notify SAP contract ready for completion (FR-111, size S)
- SAP WebService: Confirm part availability with SAP (FR-013, size L)
- Reporting: Data extract for release and shipment certification (FR-095, size L)
- Reporting: Data extraction for BI reports in SAP, WATTS, and MISREG (FR-114, size L)
- Supervisor Console: Blend orders linked to rod/assembly orders for full traceability (FR-054, size S)

### Key questions to ask WEC
1. What is PATRIC exactly — is it a Westinghouse internal system or a regulatory
   system (NRC/DOE)? What uranium data does it track? What format does it expect?
   The scope assumes Apriso XML — has this been confirmed with the PATRIC team?
2. Walk us through the uranium accountability process. At what points in the
   manufacturing flow does MES need to report to PATRIC? What events trigger a message?
3. What is a "shipper-receiver difference" (SRD) and what happens in MES/PATRIC
   when the SRD is outside tolerance?
4. What does product certification mean at the fuel assembly level?
   What data must be included in a certification certificate?
   Who signs it off — electronically in Apriso, in PLM/Enovia, or both?
5. What is PRIME used for in practice? Is it a long-term archive for regulatory
   audit purposes? What triggers a transmission to PRIME, and how long must
   data be retained?
6. What are WATTS and MISREG? These appear in the reporting scope (FR-114)
   as targets for BI data extraction alongside SAP — are these WEC internal systems
   or external regulatory reporting systems?
7. What is the complete set of documents that must accompany a fuel assembly shipment?
   Certificate of conformance, packing list, seal records, PATRIC accountability report?
8. Who is the customer receiving the fuel assemblies? Are there customer-specific
   formatting or data requirements for shipment documents?
9. What does the genealogy certificate contain at the fuel assembly level?
   How far back does the traceability chain need to go — to raw UF6 cylinder,
   to enrichment lot, to individual tube?
10. Are there any export control or customs requirements that MES data must support?

---

## Session 5 — Asset to Maintain + Calibration + Integration Overview

### What Andea already has
- Machine Integrator: Configuration, IoT sensor capture, trigger condition data (FR-008, size XS/L)
- Production: On machine stop, track utilisation and performance data (FR-024, size M)
- Production: Record equipment data for wear life (FR-115, size S)
- Quality Execution: Check machine certification status in Enovia (FR-007, size M)
- SAP outbound: Send enriched usage data to adjust reorder points (FR-075, size M)
- L2L CMMS: Equipment maintenance and tool management is OUT OF SCOPE for Andea
  (L2L is WEC's responsibility for maintenance execution)
- Enovia: Source of truth for machine certifications
- ETAPS: Source of truth for people certifications

### Key questions to ask WEC
1. What is the boundary between Apriso and L2L (Leading2Lean)?
   Andea's scope excludes equipment maintenance — but what data must Apriso
   send to L2L (runtime, condition, alerts) and what must L2L send back (maintenance
   schedule, equipment availability, work order status)?
2. What condition monitoring data is available from equipment via IoT/SCADA?
   Which machines are "smart" (controllable and connected) from day one?
   Which will be connected later?
3. How does Enovia hold machine certifications? What is the data structure?
   When a machine certification expires or is revoked, how does that signal
   reach Apriso in real time?
4. What is the calibration equipment lifecycle process? The SOW defines this as
   a full end-to-end scenario (Scenario 6) — who manages calibration schedules,
   what equipment is in scope (gauges, radiation detectors, press/flow sensors, NDT),
   and what does MES need to record vs. what stays in a calibration management system?
5. What DCS/PLC vendors are being considered? The SOW lists Rockwell/Honeywell/ABB
   for DCS and expects Rockwell PLCs. What integration protocol is expected —
   OPC-UA, REST API, or proprietary? When will vendor selection be finalised?
6. What AGV/AMR system is being considered? What data does Apriso need to exchange
   with the AGV fleet manager (mission requests, location validation, inventory moves)?
7. For the Machine Integrator — what SCADA data points are expected to feed into Apriso?
   Which of these feed lab test triggers? Which feed condition monitoring?
8. What is the expected data volume and frequency from shop floor equipment?
   This affects Machine Integrator configuration sizing.
9. What security and data transfer protocols are required for all integrations?
   The SOW assumption states "approved security and data transfer protocols" —
   what does that mean specifically for OT/IT boundary crossing?
10. Who owns each integration on the WEC side? For each system (SAP, Enovia, PATRIC,
    PRIME, ETAPS, TAPRA, LIMS, L2L, DCS/PLCs, AGV) — who is the WEC technical
    contact Andea will work with during integration design?

---

## Cross-Cutting Questions (ask in Session 1, keep open throughout)

### Organisational structure
- What is the physical layout of the LEU+ plant — buildings, areas, production zones?
- How many work centres in total? How are they grouped?
- What are the user roles in MES? The SOW mentions operator, supervisor, administrator —
  are there others (quality inspector, lab technician, planner, shipping clerk)?

### Data and master data
- What is the master data strategy? Who owns product master, equipment master,
  employee master in each system?
- How are product revisions managed? PLM is the source of truth for specs/BOM —
  what triggers a revision, and how does Apriso consume it?
- What is the batch/lot numbering strategy? Who generates batch IDs — SAP, Apriso,
  or a combination?

### Regulatory and compliance
- What NRC/DOE reporting obligations touch MES data directly?
- What does a nuclear material balance period look like? How often, and what triggers it?
- What audit trail requirements exist — who needs to see what, for how long?
- Are there 21 CFR Part 11 or equivalent electronic records/electronic signatures
  requirements given the nuclear-grade nature of the product?

### Go-live and operational readiness
- The plant is new — there is no legacy MES. Is there a legacy system in the existing
  adjacent plant that will be a reference? Will any data be migrated?
- What does "product qualification testing" mean in the March–July 2028 window?
  What does MES need to support during that phase specifically?
- Who will be the WEC MES system administrator after go-live?

---

## Assumptions to Validate in Workshops
(From Andea's Scope and Assumptions.xlsx — items that need WEC confirmation)

| # | Assumption | Risk if wrong |
|---|---|---|
| A-01 | PATRIC provides simple single Web Service endpoints in Apriso XML format | Integration architecture may need to change |
| A-02 | QMS/EPN provides simple Web Service endpoints in Apriso XML format | Same as above |
| A-03 | Plan Determinations for lab test results set up by WEC team | WEC may expect Andea to own this |
| A-04 | Alerts via MES screens + email only; WEC provides SMTP server | WEC may expect SMS or other alerting |
| A-05 | Equipment maintenance and tool management out of scope | WEC may expect Apriso to handle maintenance scheduling |
| A-06 | Andea implements few Reports/Dashboards, trains WEC BI team for the rest | WEC may expect full reporting suite |
| A-07 | MES data archiving out of scope | Regulatory requirements may mandate MES-level archiving |
| A-08 | All sign-offs and approvals are electronic | Specific workflows may require wet signatures or dual approval |
| A-09 | 270–324 equipment/tooling resources | Actual count may affect hardware sizing significantly |
| A-10 | One SAP instance with LEU+ plant code | Multiple SAP plants or shared master data may complicate integration |
| A-11 | TAPRA receives certification info from Apriso | TAPRA's exact role and technical interface not confirmed |
| A-12 | WATTS and MISREG receive BI data from Apriso | These systems' interfaces not defined |
