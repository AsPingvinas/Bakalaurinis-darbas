# Team Fortress 2 Player Detection Research

## Project summary

This bachelor's project studies computer vision for detecting enemy-player classes in **recorded Team Fortress 2 footage**. The intended output is a detector that can be trained and evaluated reproducibly, with results reported using standard object-detection metrics and qualitative examples.

The work is limited to dataset analysis, model training, and offline evaluation on saved images or recordings. It does not include connecting to a live game, reading game memory, overlaying targets during play, or moving a mouse/controller to aim. Those features would turn the work into gameplay automation and are outside this research plan.

## Documents

- [Project plan](PROJECT_PLAN.md): research questions, scope, milestones, and deliverables.
- [Technical notes](TECHNICAL_NOTES.md): dataset handling, reproducibility, training, and evaluation approach.
- [Progress log](PROGRESS.md): current status, decisions, and next tasks.
- [Research and data notes](RESEARCH_NOTES.md): ethics, limitations, and reporting checklist.

## Current status

**Planning.** The proposed Roboflow project and version are recorded in the technical notes. The dataset has not yet been downloaded, inspected, or validated in this workspace.

## Quick start for the written plan

1. Revoke the API key that was pasted into the chat, then create a replacement if needed. Do not commit credentials to this repository.
2. Record the dataset version, license/terms, class names, split sizes, and download date in `TECHNICAL_NOTES.md` after inspecting the export.
3. Establish a baseline on a held-out split before changing model settings.
4. Evaluate only on saved/recorded material and document errors as well as aggregate metrics.

## Data source supplied by the researcher

Roboflow Universe project: `vinicius-soares/team-fortress-2-classes`, version 5. The supplied export format was `yolo26`. Verify the current project access, export format, and usage terms when downloading; those details can change. No API key is stored in these files.
