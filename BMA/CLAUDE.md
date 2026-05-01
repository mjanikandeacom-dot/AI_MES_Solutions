# BMA — Batch Manufacturing Accelerator — Solution Rules
# File: AI_MES_Solutions/BMA/CLAUDE.md
# Owner: Andea Solutions
#
# SCOPE OF THIS FILE
# ------------------
# Solution-wide architecture, folder conventions, naming, and session tooling.
#
# All functional design decisions  ->  relevant Canvas file under canvas/
# Standard Apriso lookup values    ->  skills/dds-generation/Framework/schema/07_LOOKUP.md
# Solution custom tables / ADs    ->  AI_MES_Solutions/BMA/schema/AT_CUSTOM.md
#
# This file does NOT duplicate Canvas content or shared schema content.

---

## Framework reference

This solution is designed using the AI DDS Designer framework.

| What | Where |
|---|---|
| DDS session lifecycle and persona | `skills/dds-generation/TOFIFI.md` |
| Framework rules and skill index | `skills/dds-generation/Framework/CLAUDE.md` |
| Shared domain rules (language, style, action flow, data model, configuration) | `skills/dds-rules/` |
| Canvas, review, and DOCX rendering rules | `skills/dds-generation/Framework/skills/` |
| Schema Layer 1 (table descriptions) | `skills/dds-generation/Framework/schema/` |
| Schema Layer 2 (column detail) | AndeaIQ via `andeaiq:search_andea_knowledge` |

---

## Naming convention

**Official product name:** Batch Manufacturing Accelerator
**Informal shorthand:** BMA

In formal deliverables (DDS documents, client-facing documents, document titles) always use
the full name **Batch Manufacturing Accelerator**. "BMA" may be used informally in internal
working files, canvas files, session notes, file names, and conversation shorthand.

---

## BMA architecture assumptions

These are solution-wide facts that apply to every BMA DDS.

- Process Orders tracked to Operation level only. No Step-level tracking.
- Finished Goods are always Lot-Tracked (`LotTrackingCode = 4`).
- Component products may be Lot-Tracked (`= 4`) or Bulk-Tracked (`= 0`). No serial tracking.
- Every Work Centre has at least one Machine (Equipment) linked to it.
- Users have a default Facility. Data visibility is restricted to that Facility (centralised architecture).
- All BMA screens use standard Andea styles and support multi-language configuration.

---

## Folder layout

```
AI_MES_Solutions/BMA/
├── CLAUDE.md                  ← this file
├── canvas/                    ← one Canvas .md per function
│   └── BMA_[FunctionID]_Canvas_v[n].md
├── output/                    ← DDS.md and DDS.docx files
├── schema/
│   ├── AT_CUSTOM.md           ← BMA custom tables (AT_, AD_ definitions)
│   └── cols_*.md              ← generated column-detail files (do not edit manually)
└── scripts/                   ← BMA-specific generation scripts (if any)
```

**Canvas naming:** `BMA_[FunctionID]_Canvas_v[version].md` — use underscores for dots in FunctionID.

| DDS Type | Example FunctionID | Example Canvas filename |
|---|---|---|
| Interface inbound | ERP.IN.01 | `BMA_ERP_IN_01_Canvas_v0.1.md` |
| Screen | POC040 | `BMA_POC040_Canvas_v0.1.md` |
| Screen tab | POC040_SETUP | `BMA_POC040_SETUP_Canvas_v0.1.md` |

---

## Canvas and DDS content

| Function | Canvas file | DDS output | Notes |
|---|---|---|---|
| ERP.IN.01 — Process Order Download & Explosion | `canvas/BMA_ERP_IN_01_Canvas_v0.10.md` | `output/BMA_ERP_IN_01_DDS_v3.1.md` + `.docx` | Inbound interface — explosion modes, component BOM, WI sourcing, lot generation, auto-dispatch, cancellation |
| POC.MAIN — Process Order Console Main | `canvas/BMA_POC_MAIN_Canvas_v0.1.md` | In progress | Operator navigation, execution actions |
| SCO010 — (TBD) | `canvas/BMA_SCO010_Canvas_v0.1.md` | Not started | — |

---

## Session read sequence

**BMA Execution screens (POC screens):**

1. `skills/dds-generation/Framework/schema/00_INDEX.md`
2. `skills/dds-generation/Framework/schema/01_WIP.md`, `03_INSPECTION.md`, `05_RESOURCE.md`, `07_LOOKUP.md`, `08_SYSTEM.md` (Layer 1)
3. `AI_MES_Solutions/BMA/schema/AT_CUSTOM.md` (BMA-specific custom tables)
4. Column detail: query AndeaIQ via `andeaiq:search_andea_knowledge` for standard Apriso columns; read `AI_MES_Solutions/BMA/schema/cols_AT_CUSTOM.md` when BMA-specific tables are touched.

If AndeaIQ is unreachable, halt column-level work — see schema handling rules in `skills/dds-rules/skill-data-model.md`.

For all other BMA DDS types follow the generic read sequence in `skills/dds-rules/skill-data-model.md`.
