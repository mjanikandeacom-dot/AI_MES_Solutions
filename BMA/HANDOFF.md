# HANDOFF — BMA (Batch Manufacturing Accelerator)

---

### Session 03 — 2026-04-29

**Type:** Open questions resolution — Supervisor Console DDS
**Output file updated:** `output/Supervisor-Console-0.1_analysis_2026-04-29.md`
**Token stats file:** `design/_process/logs/token_stats_BMA_2026-04-29_03.md`

**All 10 open questions from Session 02 resolved:**

1. ✅ EMPLOYEE.Name — confirmed in Apriso 2025 schema (NVARCHAR(100), nullable). Downgraded to [ADVISORY]. Separator fix still required in DDS.
2. ✅ WIP_ORDER.CompletedQuantity — confirmed: DECIMAL(28,10), exact name correct. Resolved.
3. ✅ REASON_CODE.ReasonType = 7 — confirmed in REASON_TYPE prime data: 7 = Hold. Resolved.
4. ✅ WIP_CONTENT.WipContentStatus = 2 — confirmed in WIP_CONTENT_STATUS prime data: 2 = Finished Goods. Resolved.
5. ✅ Assign Machine — defined in Process Order Console / Process Order Download DDS. Gap reclassified: [FORMAT GAP] add cross-reference.
6. ✅ WipOrderType — standard Apriso session variable pattern. Gap reclassified: [FORMAT GAP] DDS must name the variable and document the pattern.
7. ✅ WIP_ORDER_HOLD — confirmed multi-hold capable (surrogate PK, AllowMultipleHolds supported). PROC.20 predicate gap sharpened: must include WipOrderType + ReasonCode or ID.
8. ✅ Hold comment — optional. WIP_ORDER_HOLD has no direct comment column; TextID → TEXT/TEXT_TRANSLATION is the correct pattern. Gap reclassified: [FORMAT GAP] conditional insert logic must be specified.
9. ✅ Outbound ERP on Hold/Release — no message sent. ERP updates on Start/Complete only. Resolved.
10. ✅ Figure 2 — confirmed project-specific SCO010 workflow (verified from source DOCX). Not a template placeholder.

**Net gap movement:**
- Critical: 6 → 4
- Advisory: 16 → 11
- Resolved: 5 items closed
- Minor: +1 (POC030 screen name alignment)

**Remaining open questions for next session:** None from this DDS. Session 01 (Process Order Console) open questions still outstanding — see below.

---

## Session Log

### Session 03 — 2026-04-29

See header above.

---

### Session 02 — 2026-04-29

**DDS analysed:** Batch Manufacturing Accelerator — DDS — PRD — Supervisor Console — v0.1
**Output file:** `output/Supervisor-Console-0.1_analysis_2026-04-29.md`
**Token stats file:** `design/_process/logs/token_stats_BMA_2026-04-29_02.md`

**Key findings:**

- **6 Critical gaps** — including: Data Model section absent, Test Cases absent, PROC.10 WIP_ORDER_HOLD insert columns incomplete, PROC.20 logic error (missing Completed→Completed branch), Assign Machine pop-up and procedure entirely undefined, WipOrderType not resolved from grid selection.
- **16 Advisory gaps** — including: EMPLOYEE.Name column unconfirmed, CompletedQuantity column name unconfirmed, ReasonType = 7 enumeration unconfirmed, WipContentStatus = 2 unconfirmed, comment optionality undefined, WIP_ORDER_HOLD concurrent holds not addressed, role name inconsistency (MES_Supervisor vs MES_ Supervisor), Section 3 is template placeholder, no outbound ERP message spec for Hold/Release, no transaction spec for PROC.10 multi-step write.
- **6 Minor/cosmetic items** — including: TEXT_TRANSALTION typo, operator name concatenation missing separator, Progress column division-by-zero risk, figure labelling inconsistency.
- **All 5 diagrams absent** from MD conversion — screen layout, pop-up fields, and navigation paths unvalidated.
- All 10 open questions resolved in Session 03.

---

### Session 01 — 2026-04-29

**DDS analysed:** Batch Manufacturing Accelerator — DDS — PRD — Process Order Console — v0.2
**Output file:** `output/Process-Order-Console-0.2_analysis_2026-04-29.md`
**Token stats file:** `design/_process/logs/token_stats_BMA_2026-04-29_01.md`

**Key findings:**

- **8 Critical gaps** — including: Data Model section absent, LITE\_LABOR undeclared custom table, AD\_POC040\_TABS\_CFG section missing, SUBP.51 Setup validation steps absent, Complete button mis-wired to SUBP.50 instead of SUBP.80, TEST.70.B logic error for non-first operations.
- **15 Advisory gaps** — including: SUBP.60/SUBP.65 orchestration ambiguity, LABOR insert missing required columns, GENEALOGY/GENEALOGY\_DETAIL schema unconfirmed, POC040 Report Issue button fully undefined.
- **9 Minor/cosmetic items** — including: popup naming inconsistency (POC050.01 vs POC040.10), References section unpopulated, Open Points table empty.
- **All 22 diagrams absent** from MD conversion — findings requiring diagram cross-check are flagged [UNVALIDATED AGAINST DIAGRAM].

**Open questions for next session:**

1. Confirm whether LITE\_LABOR is a project-specific custom table and add to AT\_CUSTOM.md if so.
2. Confirm GENEALOGY and GENEALOGY\_DETAIL existence in live Apriso 2025 schema.
3. Clarify SUBP.60 vs SUBP.65 orchestration — review Figure 5 (POC040 action flow) in source DOCX.
4. Clarify Report Issue button scope — in scope for this DDS version or deferred?
5. Confirm WAREHOUSE.SAPWarehouse column name in live schema.
6. Confirm WarehouseType = 8 enumeration value for Production Warehouse.
7. Confirm REASON\_CODE.ReasonType = 13 (Scrap) is correct for this installation.
8. Specify LABOR columns required for PROC.65.10 insert — review nullability of LaborType, StartTimeLocal, TimeZoneID, Shift, WorkPeriod.

---
