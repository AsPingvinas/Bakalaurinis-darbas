# Project Plan

## Working title

**Offline Visual Detection of Enemy Players in Team Fortress 2 Footage**

## Purpose

Build and assess an object-detection model for identifying the enemy-player categories represented in a public Team Fortress 2 dataset. The academic contribution is a documented experiment: dataset characterization, a reproducible baseline, measured performance, error analysis, and a discussion of limitations.

All experiments use downloaded dataset files and saved footage. The project will not operate as a live-game assistant and will not produce inputs for aiming or other gameplay actions.

## Research questions

1. How accurately can a YOLO-family detector identify the dataset's enemy-player classes on a held-out test split?
2. Which conditions (distance, occlusion, effects, motion blur, map/background, or class) account for the largest errors?
3. How do confidence threshold and input image size affect the precision/recall trade-off and offline inference cost?
4. How well do dataset test results transfer to a separately collected, permitted set of recorded frames, if a suitable set is available?

## Scope and boundaries

### Included

- Inspecting labels, class balance, split integrity, image resolution, and annotation quality.
- Training one documented baseline and a small number of controlled variants.
- Offline inference on saved images or video files.
- Precision, recall, F1, per-class results, mAP at stated IoU thresholds, confusion/error review, and throughput measured on named hardware.
- Reproducibility records: dataset version, configuration, random seeds where supported, software versions, and model checkpoints.

### Excluded

- Live game capture or integration with Team Fortress 2.
- Mouse/controller movement, automatic aiming, firing, overlays that assist play, or other gameplay automation.
- Circumventing anti-cheat systems, reading game memory, or hiding the model from a game or platform.
- Claims that dataset performance guarantees performance on unseen players, maps, builds, or recording conditions.

## Proposed workflow

1. **Confirm data provenance.** Verify project/version access, dataset terms, class definitions, and permitted academic use. Keep credentials outside source files.
2. **Audit the export.** Check YAML/config paths, image and label counts, empty or malformed labels, class indices, duplicates, and train/validation/test leakage.
3. **Create a baseline.** Fix the model variant, image size, epochs, batch size, seed, hardware, and software versions before training.
4. **Evaluate.** Use the held-out test set once the development choices are settled. Report the exact metric definitions and confidence/IoU settings.
5. **Analyze errors.** Inspect false positives, false negatives, localization errors, class confusion, and performance across meaningful subsets.
6. **Run controlled comparisons.** Change one relevant factor at a time (for example image size or confidence threshold) and retain the same split.
7. **Write up.** Include methodology, results, limitations, reproducibility details, data rights, and the offline-only scope.

## Milestones and acceptance criteria

| Milestone | Deliverable | Completion evidence |
|---|---|---|
| M1: Data audit | Dataset audit table | Counts, class mapping, split sizes, license/terms, integrity checks recorded |
| M2: Baseline | Baseline checkpoint and config | Training configuration and run metadata saved |
| M3: Evaluation | Metrics and representative examples | Test metrics plus documented qualitative error review |
| M4: Comparison | Controlled experiment table | At least one justified comparison with the same evaluation protocol |
| M5: Thesis package | Final report and reproducibility notes | Another student can understand the setup, limits, and reported results |

## Risks to track

- **Dataset mismatch or label noise:** audit annotations and report known issues.
- **Train/test leakage:** check duplicate and near-duplicate frames across splits before interpreting metrics.
- **Domain shift:** treat any separate footage evaluation as a distinct test set and document its source and selection.
- **Unclear data terms:** do not redistribute data or derived assets until the applicable terms are understood.
- **Overclaiming:** describe measured performance only for the tested data and conditions.

## Planned deliverables

- Versioned dataset audit notes (without redistributing restricted images).
- Training configuration and run summary.
- Evaluation table, plots/examples, and error analysis.
- Final bachelor's thesis methodology and limitations sections.
