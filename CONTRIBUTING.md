# Contributing & Field Reference

This document defines the schema used by every protocol file and the conventions
for keeping the three formats (`.yaml`, `.md`, `.html`) consistent.

## Workflow

1. **YAML is the source of truth.** Always edit the `.yaml` file first.
2. Re-render the `.md` and `.html` to match the YAML.
3. Bump `metadata.version` (semantic versioning) and `metadata.last_updated`.
4. Open a pull request; protocols should be reviewed by a radiologist and an MR
   physicist before merge.

## Schema reference

Top-level keys in each protocol YAML file:

### `metadata`
| Field | Required | Notes |
| ----- | -------- | ----- |
| `id` | yes | Stable slug, kebab-case, unique (e.g. `brain-epilepsy`). |
| `title` | yes | Human-readable title. |
| `region` | yes | One of the region folder names (`brain`, `spine`, …). |
| `indication` | yes | Short clinical indication. |
| `version` | yes | Semantic version, e.g. `1.0.0`. |
| `last_updated` | yes | ISO date `YYYY-MM-DD`. |
| `authors` | no | List of names/initials. |
| `field_strength` | yes | List of supported field strengths, e.g. `[1.5T, 3T]`. |
| `estimated_scan_time_min` | no | Approximate table time in minutes. |

### `clinical`
| Field | Notes |
| ----- | ----- |
| `indications` | List of clinical scenarios this protocol covers. |
| `contraindications` | Absolute/relative contraindications. |
| `key_questions` | What the radiologist is trying to answer. |

### `patient_preparation`
| Field | Notes |
| ----- | ----- |
| `sedation` | Sedation/anesthesia guidance by age. |
| `npo_status` | Fasting requirements (often sedation-driven). |
| `coil` | Recommended coil(s). |
| `positioning` | Patient positioning notes. |
| `safety_screening` | Implant/device screening notes. |

### `contrast`
| Field | Notes |
| ----- | ----- |
| `required` | `true` / `false` / `conditional`. |
| `agent` | Gadolinium agent class (use macrocyclic for pediatrics). |
| `dose` | Weight-based dose, e.g. `0.1 mmol/kg`. |
| `notes` | Renal screening, timing, etc. |

### `sequences`
A list; each entry describes one acquisition, in scan order:

| Field | Notes |
| ----- | ----- |
| `name` | e.g. `Axial T2 FSE`. |
| `plane` | `axial` / `sagittal` / `coronal` / `oblique` / `3D`. |
| `weighting` | `T1` / `T2` / `FLAIR` / `DWI` / `SWI` / `T2*` / `PD` … |
| `purpose` | Why this sequence is included. |
| `phase` | `pre-contrast` / `post-contrast` / `n/a`. |
| `parameters` | Free-form map: `tr`, `te`, `ti`, `slice_thickness_mm`, `fov_mm`, `matrix`, `b_values`, etc. |
| `notes` | Optional acquisition tips. |

> Parameter values in examples are **starting points**, not validated settings.
> Tune to your scanner, software version, and patient size.

## Style

- Kebab-case file names matching `metadata.id`.
- Keep all three formats for a protocol in sync.
- Prefer macrocyclic gadolinium agents and weight-based dosing for pediatrics.
- Note age- or weight-specific deviations explicitly.
