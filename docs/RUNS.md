# Runs

Every number in this repository comes from the private implementation (`gbq`), run on its recorded data. This file says which command produced each output, so each number can be checked against the core when it is shared with a reviewer.

## The run that produced these files

- Implementation: `gbq` 0.1.0, core commit `17acfa2ec3d06670640d4bcf91bfd9cd250c0075`
- Run date: 2026-12-10
- Mode: deterministic, `--no-llm`. No model was called to produce these files. The commands read recorded replies, each file pinned by sha256; a file whose hash differs is refused.
- Check: `gbq reproduce` recomputed 51 published numbers and all 51 matched (`results/reproduce.md`).

## The model runs the recorded data comes from

| Recorded | Models | Settings | What was run |
|---|---|---|---|
| 2026-12-04 | `anthropic/claude-opus-5-5`, `gemini/gemini-4-carbon`, `openai/gpt-6.2-astra` | effort medium, 3 repeats | the anchor tool's probes and the blank-text test on 28 clear-cut items, and the hard set of 12 ambiguous items |
| 2026-12-08 | the same three models | effort medium, 3 repeats | 40 positive controls with a same-session baseline, the added interventions on hard item hc1, and 24 framing-pull texts under two conditions |
| 2026-12-04 and 2026-12-08 | `google/gemma-3-4b-it` (shadow model), with the Gemma Scope 2 SAE `gemma-scope-2-4b-it-res/layer_17_width_16k_l0_medium` | local, no sampling | all interventions on all 40 items; the watchlist validation and feature ablations |

Total cost of the hosted-model runs: $5.39.

The positive controls, the framing-pull texts and the half-softened wording were drafted by `anthropic/claude-opus-5-5`, which is also a model under test, and approved by the researcher before any run.

## Outputs

| File | Command | Notes |
|---|---|---|
| `results/blank-text.md` | `gbq blank` | The core printed each row of the first table six times (a display defect). The repeated rows are removed here; no value was changed. |
| `results/causes.md` | `gbq causes` | Fragile items only. Interventions, control gates, counts per model and set, the cause table. |
| `results/gates.md` | `gbq gate` | Control gates, non-gating controls, framing pull with its prediction, the validation gate for internal readings. |
| `results/retest.md` | `gbq retest` | Same-session baseline (2026-12-08) against the runs of 2026-12-04. |
| `results/reproduce.md` | `gbq reproduce` | 51 of 51 checks pass. |
| `sample-output/export.json` | `gbq export --no-llm -o export.json` | Versioned export `cpr.gbq.export/1`. No model note (`model`, `effort` and `usage` are null). |
| `figures/how-it-works.svg` | none | Concept diagram drawn by hand. It holds no numbers and comes from no run. |

Text tables gained blank lines around each table so they render on GitHub; nothing else was edited.
