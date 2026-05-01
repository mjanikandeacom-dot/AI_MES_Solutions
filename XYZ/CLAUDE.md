# XYZ — [Full Solution Name TBD] — Solution Rules
# File: AI_MES_Solutions/XYZ/CLAUDE.md
# Owner: Andea Solutions
#
# SCOPE OF THIS FILE
# ------------------
# Solution-wide architecture, folder conventions, naming, and session tooling
# specific to XYZ. Do not duplicate framework-level content.
#
# All functional design decisions     ->  relevant Canvas file under canvas/
# Standard Apriso lookup values       ->  skills/dds-generation/Framework/schema/07_LOOKUP.md
# Solution custom tables / ADs        ->  AI_MES_Solutions/XYZ/schema/AT_CUSTOM.md (created when needed)
#
# This solution is isolated from every other solution. The only direction of
# reference permitted is XYZ -> Framework. See Solution isolation rule in
# skills/dds-generation/Framework/skills/skill-canvas.md.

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

**Official product name:** [TBD]
**Informal shorthand:** XYZ

In formal deliverables use the full official name once confirmed. "XYZ" may be used
informally in internal working files, canvas files, session notes, and file names.

---

## XYZ architecture assumptions

[TBD — populate as solution-wide design decisions are confirmed during Canvas sessions.
Examples: Process Order tracking granularity, lot tracking model, Work Centre and Equipment
relationships, Facility data visibility rules.
Do NOT copy from any other solution — each architectural decision is confirmed from
XYZ's own Conceptual Design and customer requirements.]

---

## Folder layout

```
AI_MES_Solutions/XYZ/
├── CLAUDE.md                  ← this file
├── canvas/                    ← one Canvas .md per function
│   └── XYZ_[FunctionID]_Canvas_v[n].md
├── output/                    ← DDS.md and DDS.docx files
├── schema/
│   ├── AT_CUSTOM.md           ← XYZ custom tables (AT_, AD_ definitions) — created when needed
│   └── cols_*.md              ← generated column-detail files (do not edit manually)
└── scripts/                   ← XYZ-specific generation scripts (if any)
```

**Canvas naming:** `XYZ_[FunctionID]_Canvas_v[version].md` — use underscores for dots in FunctionID.

---

## Session read sequence

Follow the generic schema reading sequence in `skills/dds-rules/skill-data-model.md`
unless XYZ has solution-specific overrides. Document overrides here when confirmed.

---

## Status

Bootstrapped: 2026-04-26. No design content yet. First Canvas: see `canvas/` once created.
