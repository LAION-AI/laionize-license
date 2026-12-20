# Release Notice Template — LAIONIZE License 1.0 (Draft)

Replace the bracketed fields below and include this notice in your `README.md`, model/dataset card, or a root `NOTICE` file alongside the full text of [`LAIONIZE-1.0-draft.txt`](../licenses/LAIONIZE-1.0-draft.txt) saved as `LICENSE`.

---

## Minimal Release Notice

```text
[Work Name and Version] is licensed by [Rights Holder / Organization] under the
LAIONIZE License, Version 1.0 (Draft for review). See the accompanying LICENSE
file for eligibility, AI agent verification, and redistribution conditions.
Exclusions: [list separately licensed components, or "none"].
```

## Optional Release Manifest (Recommended for Weights, Checkpoints & Datasets)

Under Sections **C.1** and **4(b)**, a manifest clarifies which files are covered by the LAIONIZE License, which third-party files are excluded, and (for Derivative Works) which binary files were modified:

```yaml
work: "[Work Name]"
version: "[v1.0.0]"
rights_holder: "[Rights Holder / Organization]"
license: "LAIONIZE-1.0-draft"
license_file: "LICENSE"
covered_materials:
  - path: "weights/*.safetensors"
    description: "Model weights and checkpoints"
  - path: "src/"
    description: "Training and inference source code"
  - path: "data/"
    description: "Curated annotations and evaluation sets"
exclusions:
  - path: "third_party/tokenizer/"
    license: "Apache-2.0"
    note: "Separately licensed upstream tokenizer"
modifications: # Include when redistributing a Derivative Work
  - path: "weights/model-00001.safetensors"
    summary: "Fine-tuned on [dataset] on [YYYY-MM-DD]"
```
