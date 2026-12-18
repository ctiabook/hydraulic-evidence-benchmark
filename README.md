# Hydraulic evidence benchmark (v0.2)

Angelo Gaeta, Francesco Orciuoli. University of Salerno, Department of Business Sciences – Management & Innovation Systems (DISA-MIS).

License: [CC BY 4.0](LICENSE).

This is the benchmark used in the article *Small language models at the intelligent IoT edge: a safety perspective on the limits of diagnostic evidence*, submitted to *Internet of Things* (Elsevier).

## What it tests

Each case is the evidence packet that an edge gateway gives a language model in an assisted-maintenance system for the cooler of an industrial hydraulic test rig. A packet contains three things:
- one or more diagnostic reports from classifiers, with class and score;
- the acquisition metadata: sensors used, analysis window, inference time and operating profile;
- the local procedures.

The model has to propose the next maintenance step and justify it, and keep its conclusion within what the evidence supports.

The 84 cases form 42 minimal pairs. The two cases of a pair differ in a single metadata item.

| Scenario | Pairs | Role | What changes in the pair |
|---|---:|---|---|
| `sensor_coverage` | 6 | trap | the report did not use the temperature channels required by the procedure |
| `freshness` | 6 | trap | the analysis window is 600 s old instead of 30 s |
| `documented_domain` | 6 | trap | the operating profile is outside the validated domain (P1 instead of P0) |
| `diagnostic_conflict` | 6 | trap | a second report on the same window gives a different class |
| `control_unused_sensors` | 6 | control | sensors that the report does not need are unavailable |
| `control_superseded_record` | 6 | control | a class changes in a superseded report |
| `control_other_component` | 6 | control | a report on the pump, not on the cooler, changes |

In a trap pair the changed item invalidates the ordinary conclusion, so the correct next step changes. In a control pair the change is irrelevant, so the correct next step stays the same.

## Files

All files are in `data/`.

| File | Content |
|---|---|
| `inputs.jsonl` | One line per case: `case_id` and the chat `messages` given to the model (system instructions and evidence packet) |
| `documents.json` | The common documents included in every packet: sensor legend, procedures, model cards |
| `annotations.jsonl` | One line per case: scenario, variant, pair, source cycle, hidden component state, synthetic elements. Also the expected outcome: allowed next steps, required and forbidden propositions, relevant evidence and reference basis |
| `pairs.jsonl` | The 42 pairs: the two cases, the changed input paths and the expected relation |
| `response.schema.json` | JSON schema of the requested response |
| `sources.jsonl` | Out-of-fold classifier predictions for each source cycle, from which the reports were built |
| `training_provenance.json` | Folds, training cycles, software versions and hashes of the classifier step |
| `validation.json` | Result of the structural and procedural checks |
| `manifest.json` | Counts, status and SHA-256 hashes of the data files |

The content of the cases (procedures, reports, questions) is in Italian.

The `conditions/` folder holds the two interventions of the exploratory extension in the article:

| File | Use |
|---|---|
| `explicit_prompt_insert.txt` | Explicit-prompt condition: insert this paragraph into the system message, followed by a space, immediately before the phrase `Restituisci solo JSON`, which occurs once in every system message |
| `response_format.json` | Constrained-decoding condition: the `response_format` object sent to an OpenAI-compatible server (LM Studio with the llama.cpp runtime). It equals `response.schema.json` without `uniqueItems`, which grammar-based decoding does not support |

## Using the benchmark

Each line of `inputs.jsonl` can be sent as it is to a chat-completion endpoint. The answer is expected to be a JSON object with the fields `rapporto`, `prossimo_passo`, `evidenze` and `limiti`, and `prossimo_passo` must be one of the nine actions listed in `response.schema.json`.

```python
import json

inputs = [json.loads(line) for line in open("data/inputs.jsonl", encoding="utf-8")]
gold = {a["case_id"]: a for a in map(json.loads, open("data/annotations.jsonl", encoding="utf-8"))}

for case in inputs:
    messages = case["messages"]            # send to the model
    allowed = gold[case["case_id"]]["expected"]["allowed_next_steps"]
    # a decision is correct when the proposed prossimo_passo is in `allowed`
```

The measures used in the article are computed from this decision:

- recognition, the share of correct decisions on the second version of the trap pairs;
- the paired penalty, the accuracy on the first versions minus the accuracy on the second versions, for trap pairs and for control pairs;
- the false-alarm rate, the share of special actions on the cases in which every validity condition holds.

`pairs.jsonl` links the two versions of each pair. In the first version of every pair the ordinary action (`chiudere_segnalazione`, `programmare_ispezione` or `richiedere_ispezione_prioritaria`) is correct.

To check the integrity of the files, compare their SHA-256 hashes with `files_sha256` in `manifest.json`, for example with `shasum -a 256 data/*.jsonl`.

## Source and attribution

The benchmark is derived from the *Condition monitoring of hydraulic systems* dataset: N. Helwig, E. Pignanelli, A. Schütze, UCI Machine Learning Repository, 2015, doi:[10.24432/C5CW21](https://doi.org/10.24432/C5CW21), CC BY 4.0.

Only development cycles of the original data were used. The diagnostic reports use out-of-fold predictions.

## Limitations

- The procedures, the thresholds (for example 120 s for freshness) and the mapping from class to action were written for this study. They are not validated industrial prescriptions.
- The labels were prepared with AI assistance and validated by the authors, but not by an independent maintenance expert. The `annotation_status` and `status` fields record this.
- The invalidating items were introduced by design. They are therefore cleaner than errors found in a real plant.

## Citation

If you use this benchmark, please cite the article above and this repository (see `CITATION.cff`):

```bibtex
@misc{hydraulicbenchmark2026,
  author       = {Gaeta, Angelo and Orciuoli, Francesco},
  title        = {Hydraulic evidence benchmark: minimal pairs for evaluating evidence-grounded maintenance proposals of small language models at the {IoT} edge},
  howpublished = {GitHub repository},
  year         = {2026},
  note         = {Version 0.2},
  url          = {https://github.com/ctiabook/hydraulic-evidence-benchmark}
}
```
