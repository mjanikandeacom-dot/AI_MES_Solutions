# WORKSHOP_AGENDA.md — Cross-check Against SOW PDF

**Project:** WEC LEU+ MES Implementation
**Author:** Marcin Janik (Andea SA)
**Date:** 2026-05-01
**Source agenda:** WORKSHOP_AGENDA.md v0.7.0 (2026-05-01)
**Single source of truth:** `CFFF-25-44_Revision_0.pdf` (Westinghouse,
BMS #: CFFF-25-44, Revision 0.00, Effective Date OCT-28-2025)

---

## 1. Document purpose

This document confirms that **WORKSHOP_AGENDA.md v0.7.0** is fully
sourced from the SOW PDF and provides operational learning depth
appropriate for a requirements gathering workshop that feeds
Conceptual Design, Functional Design, and Detailed Design
Specifications.

It supersedes earlier cross-check versions:
- **v0.5.0** of this document (which audited v0.4.1 against the local
  KB and found 22 items sourced from Andea-internal documents)
- **v0.6.0** of this document (which documented the rebuild from SOW
  PDF only)

---

## 2. Agenda evolution timeline

| Agenda version | Cross-check version | Key change |
|---|---|---|
| v0.4.0 | v0.5.0 (audit) | Original agenda; mixed SOW + Andea-internal sources |
| v0.4.1 | v0.5.0 | Patched with 22 items from Andea-internal documents (TAPRA, WATTS, etc.) |
| v0.5.0 | v0.6.0 | Full rebuild — SOW PDF only; 22 items removed |
| v0.6.0 | v0.6.0 | Operational rebuild — Day 1 reshaped around plant tour, operator/supervisor day-in-the-life, lot identity, organisation/regulatory; Plan to Produce moved to Day 1; Day 2 = full Appendix B walkthrough; Day 3 = Appendix A scenarios + integrations |
| **v0.7.0** | **this document** | **Apriso modules become first-class.** Day 2 afternoon = three module sessions (Production, Quality, Warehouse Management). Day 3 morning absorbs downstream Appendix B (§7, §9, §10). Day 3 afternoon = Appendix A scenarios + integrations consolidated. |

---

## 3. v0.7.0 SOW coverage scorecard

Every topic in v0.7.0 is sourced from the SOW PDF. The scorecard maps
each SOW section / sub-section / appendix item to its agenda location.

### 3.1 SOW Section 2 — Scope of Work

| SOW reference | Topic | Agenda location |
|---|---|---|
| §2.1 Detailed Design — UI layouts, user roles | User roles in MES, electronic sign-offs, IAM | Session 1F |
| §2.1 Detailed Design — **Apriso modules: Production** | Process model, operation execution, work instructions, parameters, routing, SAP reporting, genealogy | **Session 2E** |
| §2.1 Detailed Design — **Apriso modules: Quality** | Inspection plans, characteristics, dispositions, hold management, SPC, LIMS boundary, QMS/Enovia boundary | **Session 2F** |
| §2.1 Detailed Design — **Apriso modules: Warehouse Management** | Inventory transactions, system of record, location structure, enrichment zoning, container hierarchy, material movement, SAP integration | **Session 2G** |
| §2.1 Detailed Design — Process & Data Flow Map | Inputs from Sessions 1E + 2A–2G + 3A–3H feed this | Session 4B |
| §2.1 Detailed Design — Gap-fill analysis | Reviewed with Dassault and WEC | Session 4B |
| §2.2 MES Hardware | Server hardware, terminal types, procurement responsibility | Session 4B |
| §2.3 Data Migration | Legacy production/quality data scope | Session 3H |
| §2.4 Integration — ISA-95 layering, SI/WEC split | Scope and responsibility | Session 3H |
| §2.4 Integration — Enterprise systems | SAP ECC, 3DExperience, QMS, PRIME, ETAPS | Session 3H |
| §2.4 Integration — Manufacturing systems | LIMS, GSQA, L2L, IIOT, DCS, PLCs, AGV/AMR | Session 3H |
| §2.5 Data Analytics | Apriso analytics tools | Session 3H |
| §2.6 UAT acceptance criteria | All business use-cases / FRs implemented; integrations pass; no high-severity defects; documentation complete | Session 4A |
| §2.7 UAT | Deliverable 8 (UAT Plan) | Session 4E |
| §2.7.2 Pre-commissioning | System list (MES, DCS, subset of PLCs, GSQA, LabWare, ETAPS, AGV) | Sessions 4A, 4B |
| §2.8 Hypercare | March 2028 to July 2028, on-site within 2 days | Session 4E |
| §2.9 Training | 4 sessions, 2 remote / 2 on-site | Session 4E |
| §2.10 Project Governance | Weekly status, monthly steering, change request, risk tracking | Session 4E |

### 3.2 SOW Section 3 — Out of Scope

Out-of-scope items confirmed in **Session 4A**:
Infrastructure procurement, non-MES SCADA projects, AGV/AMR system
implementation, BPCS changes, WEC in-house software changes, custom
ERP/SCADA, full-scale data lake, AI/ML projects, non-manufacturing
process reengineering, ongoing support beyond Hypercare, post-
stabilisation enhancements, non-MES business reports, CMMS module
deployment, global analytics platforms beyond Apriso reporting,
PLC logic development.

### 3.3 SOW Section 4 — Change Requests

WEC Change Request Form process confirmed in **Session 4A**.

### 3.4 SOW Section 5 — Deliverables and Milestones

All 14 numbered deliverables and the Tentative LEU+ Program Timeline
confirmed in **Session 4E**.

### 3.5 SOW Section 6 — Assumptions

All 20 SOW Assumptions (A-01 to A-20) listed verbatim or close
paraphrase in **Session 4C** assumption table. Several assumptions
also surface in earlier sessions for operational confirmation:

| Assumption | Earlier session reference |
|---|---|
| A-06 Concurrent SAP/equipment dev, simulated data | Session 1D |
| A-07 One SAP instance with LEU+ plant code | Session 1D |
| A-08 QMS in PLM until new system defined | Sessions 2F, 3E |
| A-09 Enovia source of truth for machine certifications | Session 3H |
| A-10 ETAPS source of truth for People Certifications | Sessions 1B, 1F, 3H |
| A-11 All sign-offs and approvals are electronic | Sessions 1B, 1C, 1F |
| A-12 All notifications are electronic | Session 2B |
| A-13 WEC coordinates AGV/AMR vendor design comm | Sessions 2G, 3H |
| A-14 Personas and permissions cover IAM requirements | Session 1F |
| A-15 Smart equipment connected to control system / Apriso Machine Integrator | Sessions 1A, 2A, 2C, 3F |
| A-16 Templates for Reports/Forms/Screens developed during project | Session 2E |
| A-17 ETAP and SSO check on every Apriso interaction | Sessions 1B, 1F, 3H |
| A-18 EHS via PLM and ETAPS; no SAP EHS module | Session 3H |
| A-19 24x7 continuous production flow | Sessions 1B, 1C, 3G |

### 3.6 SOW Appendix A — End-to-End Business Scenarios

| Appendix A scenario | Agenda location |
|---|---|
| §1 Plan to Produce | **Session 1D** (Day 1 — orchestration backbone) |
| §2 Deviate to Resolve | **Session 3E** (Day 3 afternoon) |
| §3 Test to Release | **Session 3D** (Day 3 afternoon) |
| §4 Product Certification to Release | **Session 3F** (Day 3 afternoon, grouped) |
| §5 Asset to Maintain | **Session 3G** (Day 3 afternoon) |
| §6 Calibration Equipment Lifecycle | **Calibration thread** woven through Sessions 2A–2D and 3A–3C |
| §7 Weight to Pack | **Session 3F** (Day 3 afternoon, grouped) |
| §8 Package to Ship | **Session 3F** (Day 3 afternoon, grouped) |

### 3.7 SOW Appendix A — System Application Matrix

Every named system row addressed:

| System | Where in agenda |
|---|---|
| APRISO (MES) | Sessions 1D, 2E, 3D, 3E, 3F, 3G |
| SAP ECC (ERP) | Sessions 1D, 2E, 3D, 3F, 3G, 3H |
| Enovia (PLM) | Sessions 3E, 3F, 3H |
| QMS / EPN | Sessions 2F, 3E |
| PRIME | Sessions 3F, 3H |
| ETAPS | Sessions 1B, 1F, 3H |
| LIMS / Labware | Sessions 2B, 2F, 3D, 3H |
| Lab Instrument | Session 3D |
| Leading2Lean (CMMS) | Sessions 1D, 3F, 3G, 3H |
| SCADA / DCS | Sessions 3D, 3H |
| PLCs | Session 3H |
| Control System IIOT | Session 3H |
| AGV / Automation | Sessions 2G, 3F, 3H |
| GSQA | Session 3H |
| Power BI / Analytics | Sessions 1D, 3F, 3H |
| SIMIO (Scheduling) | Session 1D |
| OPC-UA / REST APIs | Session 3F |

### 3.8 SOW Appendix B — Manufacturing Process Description

| Appendix B section | Agenda location |
|---|---|
| §1 UF6 feed handling | Session 2A (Day 2 morning) |
| §2 Conversion | Session 2A |
| §3 Product withdrawal | Session 2A |
| §4 Sampling and Quality Control | Session 2B |
| §5 Powder Blending | Session 2C |
| §6.1 Pellet Press | Session 2C |
| §6.2 Pellet Grinding & Inspection | Session 2C |
| §6.3 Pellet Coating | Session 2C |
| §6.4 URRS Waste Handling | Session 2C |
| §7.1 Tube Preparation | **Session 3A (Day 3 morning)** |
| §7.2 Rod Loading | **Session 3A** |
| §7.3 Rod Inspection | **Session 3A** |
| §8 Pellet and Powder Storage | Session 2D + Session 2G WM module |
| §9 Magazine Loading | **Session 3B (Day 3 morning)** |
| §10 Fuel Assembly, Packing, Shipping | **Session 3C (Day 3 morning)** |

---

## 4. Coverage gaps in the SOW PDF itself

Items where the SOW is silent or ambiguous appear as **open questions**
in the agenda, not as design-level detail.

| # | Question | SOW source / gap | Session |
|---|---|---|---|
| OQ-01 | Which user roles does WEC expect on MES screens? SOW §2.1 requires UI/roles but does not name them | §2.1 | 1F |
| OQ-02 | What does the Plan to Produce row "Calibration" mean? SOW row is empty | App. A Matrix | 1D |
| OQ-03 | What does "CMMS / L2L — Fuel Assembly Part Numbers" mean? | App. A Matrix | 1D |
| OQ-04 | Where is rod storage? SOW App. B describes Pellet/Powder Storage but not rod storage | App. B §8 / §9 | 3A |
| OQ-05 | Full list of equipment categories under Calibration Equipment Lifecycle | App. A §6 | Day 2/3 thread |
| OQ-06 | Full list of sample attributes — SOW lists weight, composition, moisture, "etc." | App. B §4 | 2B |
| OQ-07 | When will DCS and IIOT vendors be selected? | §2.4 | 3H |
| OQ-08 | Confirm Rockwell PLCs | §2.4 | 3H |
| OQ-09 | What triggers a Deviate to Resolve when no pre-approved rework path exists? | App. A §2 | 3E |
| OQ-10 | What WEC standard approaches exist that the SI should follow? | §2.4 | 3H |
| OQ-11 | SOW timeline shows "Jan/Feb 2025" and "March 2025" — confirm intended dates | §5.2 | 4E |
| OQ-12 | What legacy production and quality data is in scope for migration? | §2.3 | 3H |
| OQ-13 | Which Apriso analytics tools does WEC want activated? | §2.5 | 3H |

---

## 5. What changed from v0.6.0 to v0.7.0

User feedback: "what about quality and warehouse?"

The v0.6.0 agenda covered **Production module functionality** through
the operator's day, supervisor's day, and Plan to Produce, plus
manufacturing process areas. But:

- **Quality module** appeared scattered across Session 2B (sampling),
  Session 3A (Test to Release), Session 3B (Deviate to Resolve),
  Session 3C (Product Certification) — never as a module
- **Warehouse Management module** had only a brief mention in Session
  2D (Pellet/Powder Storage) — never as a module

SOW §2.1 names three Apriso modules in scope: *"The SI shall
configure the following Apriso modules: Production, Quality, and
Warehouse Management."* All three deserve explicit operational
discussion.

### Changes applied in v0.7.0

**Day 2 reshape:**
- Morning kept: Sessions 2A, 2B, 2C, 2D (Appendix B §1–§6, §8)
- Afternoon added: Sessions 2E (Production module, 1h), 2F (Quality
  module, 1h), 2G (Warehouse Management module, 1h)
- Lunch and break placement adjusted

**Day 3 reshape:**
- Morning added: Sessions 3A (Rod Manufacturing), 3B (Magazine
  Loading), 3C (Fuel Assembly, Packing, Shipping) — moved from Day 2
- Afternoon kept: Appendix A scenarios consolidated into Session 3D
  (Test to Release), 3E (Deviate to Resolve), 3F (three end-of-line
  scenarios grouped), 3G (Asset to Maintain), 3H (integrations
  consolidated)
- Day 3 is now the heaviest day (Appendix B downstream + Appendix A
  scenarios + integrations)

**Session content additions:**
- 2E Production module: process model (production order ↔ process
  plan ↔ operations ↔ batch/lot/serial), operation execution, work
  instructions, process parameters, routing flexibility, production
  reporting to SAP, genealogy in module, out-of-scope constraints
- 2F Quality module: inspection plan structure, characteristics,
  inspection types, disposition logic, hold management, SPC, LIMS
  boundary, QMS/Enovia boundary
- 2G Warehouse Management module: inventory transactions, system of
  record, location structure, enrichment zoning, container hierarchy,
  material movement, Goods Issue/Receipt to SAP, inventory counts

---

## 6. Open questions retired from earlier versions

The following items raised against v0.4.x were retired in v0.5.0 and
remain retired in v0.7.0 because they were sourced from Andea-internal
documents, not from the SOW PDF. They remain valid as **post-workshop
reconciliation topics** between Andea internal scoping and WEC-
confirmed inputs:

- TAPRA scope and behaviour (TAPRA not in SOW PDF)
- WATTS / MISREG identity and BI feed scope (not in SOW PDF)
- PATRIC platform identity, SRD tolerance, nuclear material balance
  period (PATRIC not in SOW PDF)
- Historian platform selection (SOW PDF only generically names
  "Historian")
- GSQA role detail beyond the SOW system list entry
- Hybrid blending logic (not in SOW PDF)
- Apriso WM scope distribution / centralisation (now addressed via
  Session 2G)
- Apriso 2025 native analytics components (Andea prep work)

---

## 7. Workshop pacing risk

| Day | Sessions | Total time | Risk |
|---|---|---|---|
| Day 1 | Plant tour + 6 sessions + opening + wrap | ~8.75h | Medium — Sessions 1B, 1C are highest-risk overrun |
| Day 2 | 4 morning Appendix B + 3 module sessions afternoon | ~8.5h | Medium — Session 2C is content-heavy (5 sub-areas); each module is 1h and must be timed tightly |
| Day 3 | 3 Appendix B + 4 Appendix A scenarios + integrations | ~8.75h | **High** — heaviest day; Session 3F (3 scenarios grouped) and 3H (integrations consolidated) need pre-work to keep within time |
| Day 4 | 5 sessions, half day | ~4h | Low — synthesis only, prep done overnight |

**Mitigations:**
- Day 3 afternoon — Andea pre-work overnight after Day 2 to draft
  scenario summaries; WEC reacts rather than starts from blank
- Aggressive parking lot use on Day 3 morning (Appendix B downstream)
  to protect afternoon time
- Session 3F covers three Appendix A scenarios in 45 min — tight; if
  any single scenario consumes more than 15 min, defer subsequent ones
  to Session 3H or parking lot

---

## 8. Conclusion

WORKSHOP_AGENDA.md v0.7.0 is fully sourced from the SOW PDF and
provides:

- **Operational learning depth** — Day 1 builds the foundation
  (plant tour, day-in-the-life, lot identity, organisation,
  regulatory) before scenario validation
- **All three Apriso modules covered** — Sessions 2E, 2F, 2G dedicated
  to Production, Quality, Warehouse Management per SOW §2.1
- **All Appendix A scenarios covered** — Plan to Produce on Day 1;
  five other scenarios on Day 3 afternoon; Calibration Equipment
  Lifecycle as a thread woven through Days 2 and 3
- **All Appendix B process areas covered** — front-of-plant on Day 2
  morning, downstream on Day 3 morning
- **All SOW §2.x sections covered** — design, hardware, data migration,
  integration, analytics, UAT, pre-commissioning, hypercare, training,
  governance
- **All §3 Out of Scope, §4 Change Requests, §5 Deliverables, §6
  Assumptions covered** — Day 4 synthesis

The agenda is defensible against the source rule: "the source for the
workshop preparation and for the agenda must be only the content from
CFFF-25-44_Revision_0.pdf."

**Reconciliation with Andea internal scoping** (Scope and
Assumptions.xlsx, internal FR-001..FR-131 mapping) belongs in the
Conceptual Design phase, not in the WEC-facing workshop agenda.

---

*End of analysis.*
