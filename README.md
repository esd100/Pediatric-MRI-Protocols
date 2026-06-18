# Pediatric MRI Protocols

A structured, version-controlled collection of MRI scanning protocols for
pediatric patients, organized by body region.

> ⚠️ **Clinical disclaimer**
> These protocols are reference templates only. They are **not** a substitute
> for institutional policy, radiologist oversight, or vendor/scanner-specific
> safety limits. All parameters (especially SAR, sedation, contrast dosing, and
> field-strength–dependent timing) **must be reviewed and validated locally** by
> a qualified MR physicist and supervising radiologist before clinical use.

## Repository layout

```
.
├── README.md
├── CONTRIBUTING.md
├── templates/                 # Blank protocol templates (yaml / md / html)
│   ├── protocol-template.yaml
│   ├── protocol-template.md
│   └── protocol-template.html
├── brain/                     # Protocols by body region
│   ├── epilepsy.yaml          #   ← worked example
│   ├── epilepsy.md
│   └── epilepsy.html
├── spine/
├── head-neck/
├── chest/
├── cardiac/
├── abdomen/
├── pelvis/
├── musculoskeletal/
├── vascular/
└── whole-body/
```

Each region directory holds one set of files per protocol, in three formats:

| Format | Purpose |
| ------ | ------- |
| `.yaml` | Source of truth — structured, machine-readable. Edit this first. |
| `.md`   | Human-readable rendering for GitHub / printing. |
| `.html` | Standalone, styled rendering for the web or kiosk display. |

The convention is that the **YAML file is authoritative**; the Markdown and HTML
are human-facing renderings of the same data. Keep them in sync when editing.

## Adding a protocol

1. Copy the three template files from `templates/` into the appropriate region
   folder and rename them (e.g. `brain/tumor-surveillance.{yaml,md,html}`).
2. Fill in the YAML first.
3. Update the Markdown and HTML to match.
4. See [CONTRIBUTING.md](CONTRIBUTING.md) for the field definitions and style
   guide.

## Worked example

[`brain/epilepsy`](brain/) is a fully filled-in example you can use as a
reference for formatting and level of detail.

## License

See [LICENSE](LICENSE).
