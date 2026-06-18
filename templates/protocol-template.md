<!--
  Pediatric MRI Protocol — TEMPLATE (Markdown rendering)
  Copy into a region folder, rename to match the protocol id, and fill in.
  The matching .yaml file is the source of truth — keep this in sync with it.
-->

# &lt;Region&gt; MRI — &lt;Indication&gt; Protocol

> ⚠️ Reference template only — validate all parameters locally before clinical use.

| | |
| --- | --- |
| **ID** | `region-indication` |
| **Region** | brain |
| **Indication** | _short clinical indication_ |
| **Version** | 0.1.0 |
| **Last updated** | 2026-01-01 |
| **Field strength** | 1.5T, 3T |
| **Est. scan time** | ~30 min |

## Clinical

- **Indications:** _scenario 1_
- **Contraindications:** _absolute or relative contraindication_
- **Key questions:** _what is the radiologist trying to answer?_

## Patient preparation

- **Sedation:** _guidance by age_
- **NPO status:** _fasting requirement_
- **Coil:** _recommended coil(s)_
- **Positioning:** _positioning notes_
- **Safety screening:** _implant/device screening notes_

## Contrast

- **Required:** No
- **Agent:** macrocyclic gadolinium
- **Dose:** 0.1 mmol/kg
- **Notes:** _renal screening, timing, etc._

## Sequences

> Parameters are starting points, not validated settings.

| # | Sequence | Plane | Weighting | Phase | Purpose | Key parameters |
|---|----------|-------|-----------|-------|---------|----------------|
| 1 | Axial T2 FSE | Axial | T2 | Pre | _why included_ | TR/TE …, slice … mm, FOV … mm |
