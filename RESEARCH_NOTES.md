# Research, Ethics, and Reporting Notes

## Intended use

This project is an academic study of object detection on existing images and saved recordings. It should be described as a detector evaluation, not as a gameplay aid. No code or system in this project should direct a player, mouse, or controller during a live match.

## Data provenance and rights

Before use, record the dataset's license and any provider terms that apply to training, publication, and redistribution. Cite the dataset provider and version in the thesis. Keep the original annotations and files unchanged; record any cleaning or exclusions. Do not publish dataset images or trained weights if their terms prohibit redistribution.

For optional external recordings, document where they came from, why they may be used, and how frames were selected. Avoid including usernames, chat, or other personal information in public figures when it is not needed for the research.

## Validity and limitations

- Dataset labels and class balance can limit what the model can learn.
- Results may not transfer to different maps, lighting, game versions, visual settings, resolutions, or capture pipelines.
- Nearby frames can be nearly identical; random frame splits can inflate scores if related frames cross split boundaries.
- Aggregate metrics can conceal weak performance on rare classes or difficult conditions.
- Offline throughput does not establish end-to-end live latency or gameplay utility.
- A detector can mistake effects, props, teammates, or background details for a target; examples should be shown and discussed.

## Reporting checklist

- [ ] State the precise research question and offline-only scope.
- [ ] Cite dataset project, version, access date, and terms.
- [ ] Give class definitions, split sizes, label audit, and any exclusions.
- [ ] Document model, training settings, hardware, and software versions.
- [ ] Define all metrics, thresholds, and averaging methods.
- [ ] Report per-class performance and error examples, not only one aggregate score.
- [ ] Describe split leakage checks and any remaining uncertainty.
- [ ] Separate observed findings from hypotheses and avoid claims beyond tested footage.
- [ ] Disclose limitations and relevant data-use constraints.
