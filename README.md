# SENAITE Phase 2 — Drinking-Water QC Master Data Build Log

Hands-on LIMS configuration exercise in SENAITE (open-source analogue to
LabWare master-data configuration). Built 2026-12-16 in a clean site,
separate from a demo site loaded with test data. This log records what was
configured and how it was verified; it contains no credentials or site URLs.

## Scenario

A drinking-water QC panel: pH and lead checked against specification
limits, calcium and magnesium measured, total hardness calculated from
Ca/Mg with a dilution-factor interim.

## Configured and verified

### Chunk 1 — Organisation foundation
- Lab Contact: Chris Maguire (no login account)
- Lab Department: Chemistry (ID `CHEM`, manager Chris Maguire)
- Analysis Category: Water Chemistry (department Chemistry)
- Verified: each Setup list exactly 1/1; records persisted across a
  container restart.

### Chunk 2 — Analysis services
All Point of Capture = Lab, Category = Water Chemistry, Department =
Chemistry. Verified 5/5 in the Analysis Services list.

| Service | Keyword | Unit |
|---|---|---|
| pH | `pH` | (blank) |
| Lead | `Pb` | µg/L |
| Calcium | `Ca` | mg/L |
| Magnesium | `Mg` | mg/L |
| Total Hardness | `THCaCO3` | mg/L |

### Chunk 3 — Calculation
- Calculation: Total Hardness
- Formula: `([Ca] * 2.497 + [Mg] * 4.118) * [x_df]`
- Interim field: `x_df` / Dilution Factor / default 1
- Dependent services: Calcium, Magnesium
- Test parameters Ca=40, Mg=12, x_df=1 → UI result exactly **149.296**
- Attached to the Total Hardness (`THCaCO3`) service, so its result is
  calculated rather than manually entered.

### Chunk 4 — Sample type, specification, profile
- Sample Type: Drinking Water, prefix `DW`, minimum volume 100 ml
- Analysis Specification: Drinking Water Spec (sample type Drinking Water)
  - pH: min 6.5, max 8.5, min warn 6.2, max warn 8.8
  - Lead: max 15 µg/L, max warn 16.5, no minimum
  - Total Hardness: report only. A blank specification row was omitted
    by SENAITE on save, so hardness has no limits by absence; none were
    invented.
  - Note: SENAITE warn fields are shoulders *outside* the valid range,
    not early warnings inside it — warn values inside the range silently
    do nothing. The values above are deliberate.
  - Honest-label note: EPA's 15 µg/L lead value is a water-system action
    level (90th percentile of tap samples), not a per-sample pass/fail
    standard, and pH 6.5–8.5 is a non-enforceable secondary standard.
    They are used here as specification flags in a learning build.
- Analysis Profile: Drinking Water Panel — pH, Lead, Calcium, Magnesium,
  Total Hardness.

## Not yet done (paused 2026-12-16)
- Client + contact (Happy Hills Water District, `HHWD`)
- Enable self-verification for solo submit/verify
- Sample end-to-end: receive a DW sample, enter pH 7.4 / Pb 22 / Ca 40 /
  Mg 12, confirm hardness auto-calculates to ~149.3 and lead flags out of
  specification, then submit → verify → publish report.
- Optional shoulder proof: a second sample at Pb 16 should flag in the
  warning shoulder, unlike Pb 22's hard out-of-range flag.

## Persistence note
The live site runs in a GitHub Codespace with data in a Docker volume.
Auto-stop when idle is fine; deleting the Codespace without a backup would
lose the build. The live site is not public.

---
Configured with Muse assistance and reviewed by Chris Maguire. The live site is private; this repository is the build record.
