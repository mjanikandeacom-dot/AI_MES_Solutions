# WEC_LEU_Plus

## Version History

| Version | Date | Change |
|---|---|---|
| 0.7.0 | 2026-05-01 | **Apriso modules become first-class citizens.** Day 2 reshaped: morning = front-of-plant Appendix B (§1–§6, §8), afternoon = three dedicated module sessions (Production, Quality, Warehouse Management) at 1 hour each. Day 3 reshaped: morning = downstream Appendix B (§7, §9, §10), afternoon = Appendix A scenarios + integrations consolidated. Sessions 3F (Product Cert + Weight to Pack + Package to Ship) and 3H (Integrations: scope + Enterprise + Manufacturing systems) consolidated. Coverage of SOW §2.1 modules (Production, Quality, Warehouse Management) now explicit per user feedback. |
| 0.6.0 | 2026-05-01 | Agenda rebuilt around operational learning. Day 1: plant tour + operator/supervisor day-in-the-life + Plan to Produce + lot identity + organisation/regulatory. Day 2: full Appendix B walkthrough §1–§10 with calibration thread woven through. Day 3: Appendix A cross-cutting scenarios (Test to Release, Deviate to Resolve, Product Cert, Weight to Pack/Package to Ship, Asset to Maintain) + integrations. Day 4 unchanged. Workshop centre of gravity: operational first, SOW validation second. Greenfield framing. |
| 0.5.0 | 2026-05-01 | Cross-check of WORKSHOP_AGENDA.md v0.4.0 against local-kb (DDSAnalysis) complete — WORKSHOP_AGENDA_CROSSCHECK.md created with 8 gaps (G-01 to G-08), 7 clarity issues (C-01 to C-07), 5 facilitator readiness items (E-01 to E-05), and 14 open questions (OQ-01 to OQ-14). Agenda updated to v0.4.1 with non-destructive insertions: Session 2A re-titled to include Conversion + Product Withdrawal, Session 2D Apriso WM walkthrough, Session 3F Historian, Session 3I GSQA, Session 4A Pre-commissioning checklist, Session 4C extended to 24 assumptions, Session 4E Training & Hypercare block; parking lot pre-loaded with PL-001 to PL-014. **Note:** This version contained items sourced from Andea-internal documents and was superseded by v0.6.0. |
| 0.4.0 | 2026-04-30 | Workshop agenda complete — WORKSHOP_AGENDA.md v0.4.0 created (4-day structure, dual-audience: shared WEC sections + Andea internal prep notes); design pipeline clarified (workshops → Conceptual Design → Detailed Design Specs); L2L boundary reframed as MES-as-rules / L2L-as-record |
| 0.3.0 | 2026-04-30 | Workshop prep complete — WORKSHOP_PREP.md created with 5-session agenda, 50+ questions, FR coverage, assumptions to validate |
| 0.2.0 | 2026-04-30 | AndeaIQ scan complete — prior scoping documents discovered; inquiry state updated; findings populated |
| 0.1.0 | 2026-04-30 | Initial skeleton — project created, SOW CFFF-25-44 Rev 0 uploaded and reviewed |

---

## Inquiry State

| Topic | Status | Notes |
|---|---|---|
| SOW review & understanding | Done | CFFF-25-44 Rev 0 fully read and extracted |
| AndeaIQ document scan | Done | 3 WEC LEU-specific docs found — see Findings |
| Workshop preparation | Done | WORKSHOP_AGENDA.md v0.7.0 sourced exclusively from SOW PDF; centre of gravity: operational learning first; modules first-class on Day 2 afternoon |
| Workshop agenda — SOW PDF only | Done | v0.7.0 published 2026-05-01 |
| Workshop agenda — SOW §2.1 modules covered | Done | Sessions 2E (Production), 2F (Quality), 2G (Warehouse Management) added in v0.7.0 |
| Workshop agenda — cross-check vs. SOW PDF | Outdated | WORKSHOP_AGENDA_CROSSCHECK.md was written for v0.5.0; needs refresh for v0.7.0 |
| Workshop agenda — reconciliation with Andea internal scoping | Pending | Andea-internal items (TAPRA, WATTS, MISREG, PATRIC, Historian etc.) belong to Conceptual Design phase, not the WEC-facing workshop agenda |
| Prior Andea scoping work | Found | Scope and Assumptions.xlsx exists in AndeaIQ — FR-001 to FR-131+ already mapped |
| Companion requirement docs | Clarified | Will be created as output of workshops, not input |
| Client requirement source documents | Identified | WEC `Functional Requirements Summary.xlsx` and `Business Requirements Complete.xlsx` are the source of truth (.xlsx, not PDF as initially assumed) — indexed in AndeaIQ but not in local-kb |
| FR mapping to client requirements | Pending | Internal Andea FR-001–131+ must be mapped to WEC requirement IDs once AndeaIQ is restored — do NOT use internal FR numbers in any WEC-facing document |
| Workshop agenda format conversion | Pending | Markdown agenda v0.7.0 to be converted to Excel (supporting doc) and PPTX (client-facing) |

---

## Decisions Made

| Date | Decision | Rationale | Reversible? |
|---|---|---|---|
| 2026-05-01 | **Source rule:** the workshop agenda may contain only content traceable to `CFFF-25-44_Revision_0.pdf`. No content from Andea-internal documents (Scope and Assumptions.xlsx, Conceptual Design, DDS, FR mapping). | User instruction; defensibility against scope inflation; clean separation between SOW-anchored content and Andea hypotheses | No |
| 2026-05-01 | Andea-internal scoping (TAPRA, WATTS, MISREG, PATRIC specifics, Historian, hybrid blending, etc.) is reconciled in the Conceptual Design phase, not in the WEC-facing workshop agenda | Workshop is a WEC-facing artifact; Conceptual Design is the right place to overlay Andea analysis on validated WEC inputs | No |
| 2026-04-30 | Workshops are requirements-gathering, not design review | WEC has not yet defined requirements — workshops collect them | No |
| 2026-04-30 | Scope and Assumptions.xlsx is the draft requirements baseline | Andea already mapped FR-001–FR-131+; workshops validate and complete it | Yes — if doc is outdated |
| 2026-04-30 | Workshop structure: 4 days, not 5 | Day 4 is half-day decision/synthesis, not full process walkthrough | Yes |
| 2026-04-30 | Day 1: Plan to Produce + plant tour; Day 2: Quality & Manufacturing; Day 3: Integrations; Day 4: MVP scope + architecture (half day) | Aligns with SOW Appendix A business scenarios; balances content load across days | Yes |
| 2026-04-30 | No PM at workshops | Workshops are technical/functional information-gathering only; PM-level commitments handled offline | No |
| 2026-04-30 | Internal Andea FR numbers must not appear in WEC-facing documents | They are estimation artifacts, not WEC requirement IDs; map to Business Requirements Complete.xlsx instead | No |
| 2026-04-30 | Use SOW Appendix B language as the reference vocabulary in WEC-facing agenda | Client's own process descriptions; avoids Andea internal jargon and confusion | No |
| 2026-04-30 | Workshop output feeds Conceptual Design first, then Detailed Design Specifications | Standard Andea design pipeline; Conceptual Design must be reviewed and signed off before Detailed Design starts | No |
| 2026-04-30 | L2L boundary model: MES = business rules layer, L2L = system of record | L2L deployment is out of scope per SOW Section 3; MES applies L2L data at planning and execution time but does not own maintenance management | No |
| 2026-04-30 | Day 3 captures interface scope (WHAT/WHEN/WHO/protocol family) only — not technical message design | Detailed message schemas, error handling, retry logic produced in Detailed Design Specifications phase | No |

---

## Findings

### F-01 — Andea has prior scoping work on this project
AndeaIQ contains `Westinghouse LEU - Scope and Assumptions.xlsx` (updated 2026-04-30,
owner: Kishan Kotecha). This document contains:
- Development tasks broken down by functional area with T-shirt sizing (XS/S/M/L/XL/DUPLICATED)
- Functional requirement numbers FR-001 through FR-131+
- Implementation assumptions per integration and functional area
- Named functional areas: Operator Console, Quality Execution, Receiving Execution,
  Production, Pack to Ship, Plant Monitoring, and multiple interface sections

This document appears to be Andea's RFP response scoping — predating the SOW award.
The workshops should validate and complete this scope, not start from scratch.

### F-02 — Project timeline document exists
`Westinghouse LEU - Project Timeline.xlsx` contains a detailed resource plan:
- Named roles: SA-US, SA-PL, LC-PL, SC-US, C-US, C-PL, QA-PL, STE-PL, TE-PL, PM-PL
- Phase breakdown: Oversight (255h), Requirements (77h), Development (3,076.8h), total ~4,223h
- Requirements phase: 35h SA-US + 35h SA-PL + 7h PM = 77h total

### F-03 — PATRIC is a critical nuclear-specific integration
PATRIC = uranium accountability system. Apriso must integrate bidirectionally with PATRIC
for uranium tracking. This is unique to nuclear manufacturing — not present in any other
Andea project. Key requirement: FR-032 (Integrate with PATRIC for Uranium Accountability, size L).

### F-04 — Known functional areas from Scope and Assumptions.xlsx
Development areas already identified by Andea:
- Operator Console (production execution)
- Quality Execution (sampling, inspection, lab results, defects, genealogy)
- Receiving Execution (ASN, containers, samples from customer)
- Production (blending, sintering, pellet batch, genealogy, equipment)
- Pack to Ship (load labels, seal verification)
- Plant Monitoring (real-time plant status)
- Interfaces: AGV inbound/outbound, PATRIC inbound/outbound, PRIME outbound,
  QMS/EPN, 3DExperience inbound, Printing outbound
- Reports/Dashboards (limited — WEC BI team trained to build their own)

### F-05 — Key implementation assumptions already defined
From Scope and Assumptions.xlsx:
- PATRIC provides simple single Web Service endpoints in Apriso XML format
- PRIME archiving via Apriso XML structure
- QMS/EPN provides Web Service endpoints in Apriso XML format
- Plan Determinations for Lab Test Results set up by WEC, Andea assists
- WEC manages all environment setup; Andea performs initial Apriso install
- SQL Server database; WEC owns QA/Pre-Prod/PROD environments
- Reports/Dashboards: Andea implements a few, trains WEC BI team for the rest
- Alerts: MES screens + email only; WEC provides SMTP server
- Equipment maintenance and tool management: out of scope
- MES data archiving: out of scope
- Estimation is for LEU plant only
- Services provided from California and Poland
- All documents in English

### F-06 — No prior nuclear fuel manufacturing project found in AndeaIQ
AndeaIQ searches returned no Andea project documents related to nuclear fuel, uranium,
or nuclear-grade MES beyond the WEC LEU scoping documents themselves.
Andea's reference experience is batch manufacturing (BMA accelerator) and discrete
assembly (Prometheus, LPRX). Nuclear-specific domain knowledge must be built
from the SOW, workshops, and WEC SMEs.

### F-07 — Client requirement source documents are .xlsx, not PDF
Per SOW Section 2.1, the WEC client requirement documents are:
- `Functional Requirements Summary.xlsx`
- `Business Requirements Complete.xlsx`

These should be the source of truth for any requirement reference in WEC-facing documents.
They are referenced in the SOW but not currently indexed in local-kb (only the SOW PDF
and DOCX are indexed). They are presumed to be in AndeaIQ but AndeaIQ was unreachable
during this session — mapping must be completed once AndeaIQ is restored.

### F-08 — Three SOW-required topics not previously covered in workshop scope
During Day 4 architecture review, three SOW requirements were identified that
were not yet covered anywhere in the agenda and have been added:
1. **Apriso native analytics tools** (SOW Section 2.5 Data Analytics) —
   Andea must identify which Apriso analytics tools should be activated
   and configured. Distinct from Power BI / Data Lake.
2. **Data migration** (SOW Section 2.3) — limited but possible:
   any production/quality data from the adjacent existing plant.
3. **Requirement traceability matrix** (SOW Section 6 Assumptions) —
   Andea must maintain traceability between requirements, test cases,
   and delivered functionality throughout the project lifecycle.

### F-09 — Maintenance scope: MES is rules layer, L2L is system of record
The SOW explicitly lists "Deployment of CMMS modules" as out of scope (Section 3).
L2L is the system of record for maintenance schedules, work orders, calibration
records, and tooling registry. MES applies that data as **business rules**:
- At planning time — exclude equipment in PM or out of calibration
- At operation start — block if calibration expired on measurement-critical device
- During execution — capture runtime, condition, and metrics back to L2L

This interpretation is consistent with the SOW Appendix A System Application Matrix
row for Asset to Maintain (Apriso role: "Runtime/Usage, Machine condition and data,
PM feedback"). The Calibration Equipment Lifecycle business scenario (Appendix A
scenario 6) is in scope for MES only as far as enforcing calibration status —
schedule definition, calibration execution, and certificate management remain in L2L.

---

## Actions

| Date raised | Action | Owner | Due | Status |
|---|---|---|---|---|
| 2026-04-30 | Obtain and review Westinghouse LEU - Scope and Assumptions.xlsx in full | mjanik | ASAP | open |
| 2026-04-30 | Identify who at Andea created the Scope and Assumptions doc (Kishan Kotecha) and align | mjanik | Before workshops | open |
| 2026-04-30 | Build workshop agenda based on 8 business scenarios from SOW Appendix A | mjanik | Before May workshops | done |
| 2026-04-30 | Prepare process walkthrough questions per manufacturing area (Appendix B) | mjanik | Before May workshops | done |
| 2026-04-30 | Review WORKSHOP_PREP.md with colleague before workshops | mjanik | Before May workshops | open |
| 2026-04-30 | Obtain full Scope and Assumptions.xlsx from Kishan Kotecha and reconcile with WORKSHOP_PREP.md | mjanik | Before May workshops | open |
| 2026-04-30 | Build client-facing workshop agenda (WORKSHOP_AGENDA.md) using SOW Appendix B language | mjanik | Before May workshops | done |
| 2026-04-30 | Convert WORKSHOP_AGENDA.md to Excel supporting document | mjanik | Before May workshops | open |
| 2026-04-30 | Convert WORKSHOP_AGENDA.md client-facing sections to PPTX | mjanik | Before May workshops | open |
| 2026-04-30 | Once AndeaIQ restored, map internal FR numbers to WEC requirement IDs from Business Requirements Complete.xlsx and Functional Requirements Summary.xlsx | mjanik | Before design phase | open |
| 2026-04-30 | Confirm Plant Manager availability for Day 1 plant tour | WEC | Before workshop dates | open |
| 2026-04-30 | Confirm PATRIC system owner availability for Day 3 | WEC | Before workshop dates | open |
| 2026-04-30 | Send agenda to WEC at least 1 week before Day 1 | mjanik | TBC — 1 week before workshops | open |
| 2026-04-30 | Send PATRIC question list to WEC 1 week before Day 3 to allow team to prepare | mjanik | 1 week before Day 3 | open |
| 2026-04-30 | Review Deliverable 2 (Hardware Sizing) status | mjanik | 2026-04-30 (today) | open |

---

## Meetings Index

| File | Date | Topic | Status |
|---|---|---|---|

---

## Open Questions

### Original project-level questions (still active)

- Q1. Is the Scope and Assumptions.xlsx current and aligned with the awarded SOW, or was it built for the RFP and may need revision? — to be reconciled in Conceptual Design phase
- Q2. What is the exact date and format of the May workshops — one session or multiple, remote or on-site?
- Q3. Which WEC stakeholders will attend the workshops? (per attendee list in WORKSHOP_AGENDA.md)
- Q4. Does Kishan Kotecha have context on the prior scoping work that should be shared before workshops?
- Q5. Will AndeaIQ be restored in time to map internal FR numbers to WEC requirement IDs before Conceptual Design starts?

### Open questions raised by gaps in the SOW PDF (v0.5.0 — SOW only)

These are sourced exclusively from points where the SOW PDF is silent or ambiguous. They are inserted in the agenda at the relevant session location.

- OQ-01. What user roles does WEC expect on MES screens? SOW §2.1 requires UI layouts and user roles but does not name them. — Day 1 Session 1B.
- OQ-02. What does the Plan to Produce row "Calibration" Application/Role mean? SOW row is empty. — Day 1 Session 1A.
- OQ-03. What does the Plan to Produce row "CMMS / L2L — Fuel Assembly Part Numbers" mean operationally? — Day 1 Session 1A.
- OQ-04. Where does Rod Storage sit? SOW Appendix B describes Pellet and Powder Storage but does not separately describe rod storage. — Day 2 Session 2E.
- OQ-05. Full list of equipment categories under Calibration Equipment Lifecycle — SOW says "etc." after named examples. — Day 1 Session 1D.
- OQ-06. Full list of sample attributes — SOW lists weight, composition, moisture, "etc." — Day 2 Session 2B.
- OQ-07. When will DCS and IIOT vendors be selected? — Day 3 Session 3G.
- OQ-08. Confirmation of Rockwell PLCs. — Day 3 Session 3G.
- OQ-09. Triggers for Deviate to Resolve when no pre-approved rework path. — Day 3 Session 3B.
- OQ-10. What WEC standard approaches exist that the SI should follow? — Day 3 Session 3E.
- OQ-11. SOW timeline shows "Jan/Feb 2025" and "March 2025" — confirm intended dates. — Day 4 Session 4E.
- OQ-12. What legacy production and quality data is in scope for migration? — Day 3 Session 3H.
- OQ-13. Which Apriso analytics tools does WEC want activated? — Day 3 Session 3H.

### Questions retired by source rule application (2026-05-01)

The following items raised against v0.4.x agenda were retired in v0.5.0 because they were sourced from Andea-internal documents, not from the SOW PDF. They remain valid as **post-workshop reconciliation topics** between Andea internal scoping and WEC-confirmed inputs, but they do not appear in the WEC-facing workshop agenda:

- TAPRA scope and behaviour (TAPRA not in SOW PDF)
- WATTS / MISREG identity and BI feed scope (not in SOW PDF)
- PATRIC platform identity, SRD tolerance, nuclear material balance period (PATRIC not in SOW PDF)
- Historian platform selection (SOW PDF only generically names "Historian")
- GSQA role detail beyond the SOW system list entry
- Hybrid blending logic (not in SOW PDF)
- Apriso WM scope distribution / centralisation (not in SOW PDF)
- Apriso 2025 native analytics components (Andea prep work)

---

## Gotchas

- Deliverable 1 (Functional and Technical Design Documents) was due April 17, 2026 — already past due. Timeline pressure is real.
- Andea has no prior nuclear fuel manufacturing project experience in AndeaIQ — domain knowledge is a gap that workshops must fill.
- PATRIC uranium accountability is a nuclear-specific integration with no Andea precedent — needs deep workshop focus (Day 3 Session 3B).
- Several integration vendors not yet chosen (DCS, PLCs, IIOT, AGV/AMR).
- Section 5.2 timeline typo: "Jan/Feb 2025" should be Jan/Feb 2026.
- Internal Andea FR numbers (FR-001–131+) are estimation artifacts only — they must NEVER appear in WEC-facing documents.
- Use SOW Appendix B language in WEC-facing materials (UF6 feed handling, URRS, Zirconium alloy tubes, etc.) — not Andea internal terminology.
- AndeaIQ unreachable during this session — retry needed for Functional Requirements Summary.xlsx and Business Requirements Complete.xlsx mapping.
- Day 4 is half day ending 12:00 — not a full day. Andea PM does NOT attend any workshop day; commitments confirmed offline.
- L2L deployment is out of scope (CMMS modules) — MES integrates with L2L but does not manage maintenance.

---

## Key Facts Extracted from SOW

### Project context
- **Client:** Westinghouse Electric Company (WEC)
- **Plant:** LEU+ — new nuclear fuel manufacturing plant, Hopkins, South Carolina
- **Product:** Uranium powder conversion + nuclear fuel assembly
- **MES platform:** DELMIA Apriso 2025
- **SI role:** Design, configure, implement, integrate, test

### Apriso modules in scope
- Production, Quality, Warehouse Management

### End-to-end business scenarios (Appendix A)
1. Plan to Produce
2. Deviate to Resolve
3. Test to Release
4. Product Certification to Release
5. Asset to Maintain
6. Calibration Equipment Lifecycle
7. Weight to Pack
8. Package to Ship

### Manufacturing process areas (Appendix B)
1. UF6 feed handling
2. Conversion
3. Product withdrawal
4. Sampling and Quality Control
5. Powder Blending
6. Pellet Manufacturing (Press, Grinding/Inspection, Coating, URRS/Waste)
7. Rod Manufacturing (Tube Prep, Rod Loading, Rod Inspection, Rod Storage)
8. Pellet and Powder Storage
9. Magazine Loading
10. Fuel Assembly, Packing, Shipping

### Integration landscape
**Enterprise L4 — SI owns Apriso Business Integrator, WEC owns connector:**
SAP ECC 6 EHP8, Dassault 3DExperience (PLM + QMS/EPN), PRIME, ETAPS

**Manufacturing L2/L3 — SI fully responsible:**
Labware LIMS, Leading2Lean CMMS, GSQA, DCS (TBD), PLCs (TBD), IIOT (TBD), AGV/AMR (TBD)

**Nuclear-specific:** PATRIC (uranium accountability) — bidirectional, Apriso XML

**Analytics:** Power BI / Data Lake | **Scheduling:** SIMIO

### Key deliverables with fixed dates
| # | Description | Due |
|---|---|---|
| 1 | Functional and Technical Design Documents incl. Process and Data Flow Maps | April 17, 2026 ⚠️ PAST DUE |
| 2 | Hardware Sizing Requirements and Recommendations | April 30, 2026 — TODAY |

### Go-live timeline
- May 2027 — Pre-commissioning, MES install, early training
- Jun–Sep 2027 — Integration testing (partial systems)
- Sep 2027 — Transition to final facility
- Oct 2027–Feb 2028 — UAT / commissioning
- March 2028 — Go Live
- Mar–Jul 2028 — Product qualification

### Out of scope
Infrastructure procurement, PLC logic, AGV/AMR implementation, CMMS deployment,
advanced planning/scheduling, cloud hosting, WEC in-house software changes,
MES data archiving, equipment maintenance and tool management.

---

## Session Log

### 2026-05-01 — Apriso modules become first-class; v0.7.0 published
- **Trigger:** User asked "what about quality and warehouse?" — noted that the agenda only covered Production module functionality scattered across scenarios; SOW §2.1 names three Apriso modules (Production, Quality, Warehouse Management) and all three deserve explicit coverage.
- **Decisions made via interactive questions:**
  - Reorganise: dedicate Day 2 afternoon to module sessions; move some Appendix B sessions to Day 3
  - All three modules get explicit module-level home (Production not just scattered)
  - 1 hour per module session
- **Day 2 reshape (v0.7.0):**
  - Morning: Appendix B §1–§6 + §8 (UF6 receipt, conversion, withdrawal, sampling/QC, blending, pellet manufacturing, pellet/powder storage)
  - Afternoon: Session 2E Production module + Session 2F Quality module + Session 2G Warehouse Management module (1h each, ~3h total with break)
- **Day 3 reshape (v0.7.0):**
  - Morning: downstream Appendix B (§7 rod manufacturing, §9 magazine loading, §10 fuel assembly/packing/shipping)
  - Afternoon: Appendix A cross-cutting scenarios (Test to Release, Deviate to Resolve, Product Cert + Weight to Pack + Package to Ship grouped, Asset to Maintain) + integrations consolidated to single Session 3H (scope + Enterprise + Manufacturing systems + Data Migration + Data Analytics)
- **Days 1 and 4 unchanged from v0.6.0**
- **Module session content:**
  - 2E (Production): process model, operation execution, work instructions, process parameters, routing flexibility, production reporting to SAP, genealogy, out-of-scope constraints from §3, Assumption A-16 (templates)
  - 2F (Quality): inspection plans, characteristics, types, disposition logic, hold management, SPC, LIMS boundary, QMS/Enovia boundary per Assumption A-08
  - 2G (Warehouse Management): inventory transactions, system of record, location structure, enrichment zoning, container hierarchy, material movement (AGV per Assumption A-13), Goods Issue/Receipt, inventory counts
- **Tools:** local-kb confirmed SOW §2.1 module wording; filesystemProjects:write_file used for full agenda rewrite.
- **Next action:** Refresh WORKSHOP_AGENDA_CROSSCHECK.md to reflect v0.7.0 structure (currently outdated for v0.5.0); convert agenda to Excel and PPTX; await WEC workshop dates.

### 2026-05-01 — Workshop agenda v0.6.0 published (operational rebuild)
- **Trigger:** User clarified the source rule — the workshop agenda must contain only content traceable to `CFFF-25-44_Revision_0.pdf`, not from prepared-by-Andea documents. User specifically pointed out that TAPRA does not appear in the SOW PDF.
- **Audit:** Systematic audit of WORKSHOP_AGENDA.md v0.4.1 against the SOW PDF. 22 items identified (R-01 to R-22) that were sourced from Andea-internal documents (Scope and Assumptions.xlsx, Conceptual Design, Data Model, DDS specs, internal FR mapping, prior workshop prep notes).
- **Changed:**
  - WORKSHOP_AGENDA.md — complete rewrite to v0.5.0
  - WORKSHOP_AGENDA_CROSSCHECK.md — rewritten to document the rebuild and the 22 items removed
  - HANDOFF Inquiry State, Decisions, Open Questions, and Session Log updated
- **Items removed (R-01 to R-22):** TAPRA, WATTS, MISREG, PATRIC system specifics (entire Session 3B), Historian, GSQA role speculation, hybrid blending logic, Molybdenum declaration, equipment wear life recording, sintering recipe SAP modification, soft/hard allocation terminology, SRD tolerance, ASN at receipt, customer/supplier COA, co-sampling, internal Andea FR-001..FR-131 mapping table, MES-as-rules / L2L-as-record boundary framing, AGV mission detail, PRIME QA package speculation, pre-commissioning checklist speculation, 24x7 concurrent user volumes, hard/soft hold semantics.
- **Day structure change:**
  - Day 1: Plan to Produce + Asset to Maintain + Calibration Equipment Lifecycle (SOW Appendix A scenarios 1, 5, 6)
  - Day 2: Pure Appendix B walkthrough — every section §1 to §10 mapped to a session (2A–2G)
  - Day 3: Quality scenarios (Test to Release, Deviate to Resolve, Product Certification, Weight to Pack, Package to Ship) + Integration scope per SOW §2.4 system inventory
  - Day 4: MVP/Architecture/Synthesis half-day with full SOW §6 Assumptions table (now 20 items, all from the SOW PDF)
- **Decisions:**
  - Source rule established: SOW PDF only for the WEC-facing workshop agenda
  - Andea-internal scoping (TAPRA, WATTS, etc.) reconciled in Conceptual Design phase, not in workshop
- **Open questions:** v0.4.x's 14 OQs reduced to 13 OQs sourced exclusively from SOW gaps. Andea-hypothesis OQs retired and listed as "post-workshop reconciliation topics" in the HANDOFF Open Questions section.
- **Tools:** local-kb used for systematic SOW PDF content extraction; filesystemProjects:write_file and edit_file used for the rebuild.
- **Next action:** Convert WORKSHOP_AGENDA.md v0.5.0 to Excel and PPTX; await WEC workshop dates confirmation; reconcile Andea internal scoping with WEC-confirmed inputs in Conceptual Design phase post-workshops.

### 2026-05-01 — Workshop agenda cross-checked against local KB; v0.4.1 published (superseded)
- **Changed:** WORKSHOP_AGENDA_CROSSCHECK.md created in doc/ — systematic cross-check of WORKSHOP_AGENDA.md v0.4.0 against the local-kb DDSAnalysis project (SOW CFFF-25-44 Rev 0 PDF, LEU+ MES SI SOW Rev 1 DOCX, Andea Batch Manufacturing Conceptual Design v1.1, Data Model v1.1, Apriso 2025 ERD index, DDS interface and screen documents).
- **Findings (8 gaps + 7 clarity issues + 5 facilitator readiness items + 14 open questions):**
  - G-01 Session 4C assumptions table extended from 12 to 24 items
  - G-02 Conversion + Product Withdrawal added to Session 2A (re-titled)
  - G-03 Historian topic added to Session 3F (re-titled)
  - G-04 Hypercare + Training scope confirmation added to Session 4E
  - G-05 GSQA topic added to Session 3I (re-titled)
  - G-06 Apriso WM capability walkthrough added to Session 2D
  - G-07 Pre-commissioning integration readiness checklist added to Session 4A Block 4
  - G-08 Apriso 2025 native analytics candidate list — flagged as Andea prep work (no agenda change)
  - C-01 to C-07 clarity issues identified — still pending application
  - E-01 to E-05 facilitator readiness items identified — still pending application
  - OQ-01 to OQ-14 open questions raised, inserted into parking lot as PL-001 to PL-014, into individual session topics where relevant, and into HANDOFF Open Questions section.
- **Decisions:**
  - Apply non-destructive insertions to WORKSHOP_AGENDA.md — produce v0.4.1 (gaps closed, clarity edits deferred to v0.5.0)
  - Pre-load parking lot with cross-check open questions so facilitators address them at the right session
  - Defer second cross-check until AndeaIQ is restored (to compare against `Functional Requirements Summary.xlsx` and `Business Requirements Complete.xlsx`)
- **Tools:** local-kb used extensively (15+ searches against DDSAnalysis project); filesystemProjects:edit_file used for non-destructive agenda inserts; AndeaIQ unavailable.
- **Next action:** Apply clarity edits C-01 to C-07 in next session; convert WORKSHOP_AGENDA.md v0.4.1 to Excel and PPTX; second cross-check against WEC requirement xlsx files once AndeaIQ restored.

### 2026-04-30 — Workshop agenda v0.4.0 complete
- **Changed:** WORKSHOP_AGENDA.md created and iterated through v0.1.0 → v0.4.0:
  - v0.1.0 — initial 4-day structure with full detail and Andea prep notes
  - v0.2.0 — rewritten using SOW Appendix B language; FR references moved to internal-only section
  - v0.3.0 — Day 4 timing fixed (half day ending 12:00); SOW source references added per session; data migration, Apriso analytics, requirement traceability added
  - v0.4.0 — PM removed from workshops; Day 1 expanded to 6 sessions (added 1B Order Release, Material & Equipment Readiness); Process reference lines added consistently across all days; L2L boundary reframed as MES-as-rules / L2L-as-record; design pipeline clarified (workshops → Conceptual Design → Detailed Design Specs); risk flags expanded
- **Decisions:**
  - 4-day structure (not 5); Day 4 is half day
  - No PM at workshops; PM commitments offline
  - Internal FR numbers banned from WEC-facing documents
  - SOW Appendix B language as reference vocabulary
  - Design pipeline: workshops → Conceptual Design (signed off) → Detailed Design Specifications
  - L2L boundary: MES = business rules, L2L = system of record
  - Day 3 captures interface scope only — detailed message design is post-workshop
- **Findings added:** F-07 (client docs are .xlsx not PDF), F-08 (three missed SOW topics added), F-09 (L2L boundary model)
- **Tools:** local-kb used extensively (AndeaIQ down for entire session); 12+ searches against SOW PDF and DOCX in DDSAnalysis project
- **Token tracking:** activated mid-session at row 5; full session log in `token_stats_WEC_LEU_Plus_2026-04-30_01.md`; running total ~97,500 tokens (approaching 100k threshold — new chat recommended for further work)
- **Next action:** Convert WORKSHOP_AGENDA.md to Excel supporting document and PPTX slides; await AndeaIQ restoration to complete WEC requirement ID mapping

### 2026-04-30 — Workshop preparation complete
- **Changed:** WORKSHOP_PREP.md created — 5-session agenda, 50+ questions per session, full FR coverage from Scope and Assumptions.xlsx, 12 assumptions to validate, cross-cutting questions
- **Decisions:** Workshop structured around 8 business scenarios in 5 sessions; PATRIC and uranium accountability flagged as highest-risk area
- **Next action:** Review with colleague; obtain full Scope and Assumptions.xlsx from Kishan Kotecha

### 2026-04-30 — AndeaIQ scan, findings populated, workshop prep clarified
- **Changed:** HANDOFF updated to v0.2.0 with findings F-01 to F-06, 4 actions raised, open questions updated
- **Decisions:** Workshops are requirements-gathering; Scope and Assumptions.xlsx is draft baseline
- **Next action:** Build workshop agenda based on 8 business scenarios — proceed to Phase 3 plan

### 2026-04-30 — Project created, SOW CFFF-25-44 reviewed
- **Changed:** Project folder structure created, HANDOFF written with full SOW extraction
- **Decisions:** None
- **Next action:** Confirm workshop type and companion doc availability
