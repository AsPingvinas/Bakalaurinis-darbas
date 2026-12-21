# Technical Notes

## Dataset source and acquisition

- Provider: Roboflow Universe.
- Workspace/project: `vinicius-soares/team-fortress-2-classes`.
- Version requested: `5`.
- Export format requested in the original setup: `yolo26`.
- Download status: **not yet downloaded or inspected in this workspace**.
- License/usage terms: **verify on the dataset page before use or redistribution**.

The API key previously pasted into chat should be revoked. Store a replacement as an environment variable or in a local secret manager, never in a notebook, script, commit, screenshot, or these notes. A safe Python pattern is:

```python
import os
from roboflow import Roboflow

api_key = os.environ["ROBOFLOW_API_KEY"]
rf = Roboflow(api_key=api_key)
project = rf.workspace("vinicius-soares").project("team-fortress-2-classes")
version = project.version(5)
dataset = version.download("yolo26")
print(dataset.location)
```

Install the Roboflow package in the chosen virtual environment using the provider's current instructions. Pin the installed version in the experiment environment record. Confirm `yolo26` remains a supported export name for this project before relying on it.

## Dataset audit record

Fill this table after download. Keep a copy of the dataset configuration and a checksum manifest if the terms allow it.

| Field | Value |
|---|---|
| Download date/time (UTC) | Pending |
| Project/version identifier | `team-fortress-2-classes`, v5 |
| Export format | Requested: `yolo26`; confirm actual export |
| License / permitted use | Pending verification |
| Image counts: train / val / test | Pending |
| Image dimensions and formats | Pending |
| Class names and numeric IDs | Pending |
| Instances per class and split | Pending |
| Empty/corrupt/malformed labels | Pending |
| Duplicate or near-duplicate frames across splits | Pending |
| Dataset config path and checksum | Pending |

### Label checks

For a YOLO-style object-detection export, confirm each non-empty label line has the expected class index and normalized box coordinates, and that coordinates are finite and within the supported range. Check that class IDs match the dataset config exactly. Do not assume the export follows a particular variant's conventions without inspecting its documentation and files.

## Experiment record template

Copy and complete this block for each run:

```text
Run ID:
Date:
Dataset version / checksum:
Code revision:
Framework and version:
Python and package versions:
Hardware (CPU/GPU, memory):
Model/checkpoint and initialization:
Image size:
Batch size:
Epochs / stopping rule:
Optimizer and learning-rate settings:
Augmentations:
Random seed:
Split used for model selection:
Test set touched during tuning? (should be no):
Output checkpoint path:
Notes:
```

## Evaluation protocol

- Preserve the provided train/validation/test separation unless a documented data-integrity issue requires a new split.
- Tune model choices on training and validation data. Reserve the test split for final evaluation.
- State confidence and IoU thresholds, class averaging, and whether mAP is reported at one IoU or averaged across a range.
- Report per-class precision, recall, and AP, plus an overall summary. Include uncertainty or repeated-run variation if feasible.
- Measure offline processing speed with hardware, image size, batch size, warm-up, and timing method stated. Do not present this as live-game performance.
- Include representative false positives and false negatives, and classify likely causes.

## Saved-video evaluation (optional)

If permitted footage is available, sample frames using a documented rule (source, resolution, frame interval, and selection process). Annotate a separate evaluation subset, keep it out of training, and record consent/license/terms as relevant. Run inference over saved files and save outputs as research artifacts. Do not connect inference to an active game or any control device.

## Artifact layout suggestion

```text
data/                 # local, ignored; do not commit unless terms permit
configs/              # non-secret training and evaluation settings
runs/                 # checkpoints, logs, metrics (large files may be ignored)
reports/              # tables and figures used in the thesis
```

Add dataset files, credentials, and large checkpoints to `.gitignore` as appropriate. Confirm no secrets are staged before sharing a repository.
