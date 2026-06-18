<!--
  Brain MRI — Pediatric Epilepsy Protocol (Markdown rendering)
  Source of truth: epilepsy.yaml — keep this file in sync with it.
-->

# Brain MRI — Pediatric Epilepsy Protocol

> ⚠️ Parameter values are illustrative starting points only. Validate against your
> scanner, software version, SAR limits, and patient size before clinical use.

| | |
| --- | --- |
| **ID** | `brain-epilepsy` |
| **Region** | brain |
| **Indication** | Seizures / suspected epileptogenic lesion |
| **Version** | 1.0.0 |
| **Last updated** | 2026-06-18 |
| **Field strength** | 1.5T, 3T |
| **Est. scan time** | ~40 min |

## Clinical

**Indications**
- New-onset focal or unexplained seizures
- Drug-resistant epilepsy / pre-surgical evaluation
- Suspected focal cortical dysplasia or hippocampal sclerosis
- Surveillance of a known epileptogenic lesion

**Contraindications**
- MR-unsafe implant or device (absolute)
- Uncontrolled patient motion without safe sedation option (relative)

**Key questions**
- Is there a structural epileptogenic substrate?
- Is there hippocampal asymmetry, atrophy, or signal change?
- Is there focal cortical dysplasia or a malformation of cortical development?

## Patient preparation

- **Sedation:** Generally required for children under ~6 years or those unable to
  remain still for ~40 minutes. Coordinate with anesthesia/sedation per policy.
  Older cooperative children may scan awake; feed-and-wrap for infants.
- **NPO status:** Per sedation/anesthesia policy if sedated; none if awake.
- **Coil:** Dedicated multichannel head coil (≥16-channel preferred at 3T).
- **Positioning:** Supine, head first. Align temporal-lobe sequences oblique
  coronal, perpendicular to the long axis of the hippocampus.
- **Safety screening:** Standard MR screening including VNS and prior epilepsy
  surgery hardware; confirm conditional status and parameter limits.

## Contrast

- **Required:** Conditional
- **Agent:** macrocyclic gadolinium
- **Dose:** 0.1 mmol/kg
- **Notes:** Not routine for uncomplicated epilepsy screening. Add when tumor,
  infection, inflammation, or a vascular malformation is suspected. Screen renal
  function per policy.

## Sequences

> Parameters are starting points, not validated settings.

| # | Sequence | Plane | Weighting | Phase | Purpose | Key parameters |
|---|----------|-------|-----------|-------|---------|----------------|
| 1 | 3D Sagittal T1 MPRAGE/BRAVO | 3D | T1 | Pre | Volumetric anatomy, reformats, cortex | TR 2000 / TE 3.0 / TI 900; 1.0 mm iso; FOV 230 |
| 2 | Axial T2 FSE | Axial | T2 | Pre | Whole-brain T2 survey | TR 4500 / TE 90; 3.0 mm; FOV 220 |
| 3 | Axial FLAIR | Axial | FLAIR | Pre | Cortical/subcortical signal, gliosis | TR 9000 / TE 120 / TI 2500; 3.0 mm; FOV 220 |
| 4 | Oblique Coronal T2 FSE (hippocampal) | Oblique | T2 | Pre | Thin-section temporal lobes | TR 5000 / TE 100; 2.0 mm, no gap; FOV 180 |
| 5 | Oblique Coronal FLAIR (hippocampal) | Oblique | FLAIR | Pre | Mesial temporal sclerosis | TR 9000 / TE 120 / TI 2500; 2.0 mm; FOV 180 |
| 6 | Axial DWI/ADC | Axial | DWI | Pre | Ischemia, status-related change, abscess | b = 0, 1000; 4.0 mm; FOV 230 |
| 7 | Axial SWI | Axial | SWI | Pre | Microhemorrhage, calcification, cavernoma | TR 28 / TE 20; 2.0 mm; FOV 220 |
| 8 | Post-contrast 3D T1 (conditional) | 3D | T1 | Post | Enhancing lesion characterization | TR 2000 / TE 3.0 / TI 900; 1.0 mm iso — only if contrast indicated |
