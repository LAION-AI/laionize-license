# Release Notice Template — LAIONIZE NC License 1.0 (Draft)

Replace the bracketed fields below and include this notice in your `README.md`, model/dataset card, or release metadata alongside the full text of [`LAIONIZE-NC-1.0-draft.txt`](../licenses/LAIONIZE-NC-1.0-draft.txt) saved as `LICENSE`.

---

## Minimal Release Notice

```text
[Work Name and Version] is licensed by [Rights Holder / Organization] under the
LAIONIZE NC License, Version 1.0 (Draft for review). NonCommercial use only;
no author attribution is required. See the accompanying LICENSE file for
eligibility, AI agent verification, and redistribution conditions.
Exclusions: [list separately licensed components, or "none"].
```

## Optional Release Manifest (Recommended for Weights, Checkpoints & Datasets)

Under Sections **C.1** and **4(b)**, a manifest clarifies which files are covered by the LAIONIZE NC License, which third-party components are excluded, and (for Derivative Works) which binary files were modified:

```yaml
work: "[Work Name]"
version: "[v1.0.0]"
rights_holder: "[Rights Holder / Organization]"
license: "LAIONIZE-NC-1.0-draft"
license_file: "LICENSE"
commercial_use: false
attribution_required: false
covered_materials:
  - path: "weights/*.safetensors"
    description: "Research model checkpoints"
  - path: "data/*.parquet"
    description: "Research dataset and annotations"
exclusions:
  - path: "third_party/"
    license: "[Upstream License]"
    note: "Separately licensed components"
modifications: # Include when redistributing a Derivative Work
  - path: "weights/model-00001.safetensors"
    summary: "Modified on [YYYY-MM-DD]: [brief description]"
```
