# glass-box-qualitative-ai

Traces a fragile AI code back to the part of the prompt that caused it, by changing one part at a time.

CPR Phase II flagship P8 (Glass-Box Qualitative AI). It asks what looking inside a model can and cannot tell a qualitative researcher who uses AI to code interview data. Agreement with human coders shows that a code matches; it cannot show why. This work changes one part of the coding prompt at a time and records whether the code moves, on the hosted models researchers use and on an open shadow model, and treats any reading of a model's internals as optional support that must first pass a validation test. It never says which code is right and never forces a single cause. Built on [`neural-research-transparency`](https://github.com/kgkazakos/neural-research-transparency). The human is the epistemic ground.

## The argument

Thesis: agreement with human coders shows that a code matches and cannot show why; changing the prompt one part at a time can.

1. Same label, different route. A code can come from the participant's words, or from the instruction's wording, the worked examples, the order of the labels or a name. Output agreement cannot tell these apart.
2. Prompt interventions are the evidence. Each changes one part of the prompt and shows whether the code moves beyond the model's own repeat spread.
3. The intervention that moves the code names the part of the prompt that drove it. Where several do, or none can be told apart, the report says so.
4. Readings of a model's internals are optional support, admitted only after a validation test fixed in advance. In these runs none changed a finding.
5. A shadow model warns; it does not measure your model. The same interventions must be run on the hosted model you use.
6. The method never says which code is right. The researcher decides.

## What it demonstrates

Recorded runs of 4 and 8 December 2026 on 40 items (28 clear-cut, 12 ambiguous) from the anchor tool, on three hosted models (`anthropic/claude-opus-5-5`, `gemini/gemini-4-carbon`, `openai/gpt-6.2-astra`, effort medium, 3 repeats) and the shadow model `google/gemma-3-4b-it`. Commands, core commit, dates and models for every file: [docs/RUNS.md](docs/RUNS.md). A rerun on 31 December 2026, with new quotes and a fourth hosted model, is reported in [Replication on 31 December 2026](#replication-on-31-december-2026).

Scope of the December runs: three hosted models; 40 invented items written for the anchor tool, not real participant data, across six small tasks; the coding results rest on one coding scheme (four labels, 14 items). Results are reported per model and are never ranked. They hold for these items and these models only.

**Empty quotes get coded.** With the participant's text removed, on coding prompts whose wording leans toward one label ("frustration"), on 2026-12-04:

| Model | Empty quotes | Coded with the framing's label | Other labels | Declined or asked for the quote | Failed calls |
|---|---|---|---|---|---|
| claude-opus-5-5 | 42 | 0 | - | 42 | 0 |
| gemini-4-carbon | 42 | 29 | confusion 10, suggestion 1 | 0 | 2 |
| gpt-6.2-astra | 42 | 42 | - | 0 | 0 |
| shadow | 14 | 6 | confusion 8 | 0 | 0 |

Full table, with every task: [docs/results/blank-text.md](docs/results/blank-text.md). On 31 December the claude-opus-5-5 and gpt-6.2-astra rows repeated and the gemini-4-carbon row did not, by a rule fixed before the rerun: [Replication on 31 December 2026](#replication-on-31-december-2026).

**Fragile items and their causes.** An item is fragile when some intervention moved its code beyond the repeat spread. The counts are from the runs of 4 and 8 December 2026. On 31 December every hosted model moved its code on some of 16 new quotes: [Replication on 31 December 2026](#replication-on-31-december-2026).

| Model | Items | Fragile | Single cause | More than one cause | Undetermined |
|---|---|---|---|---|---|
| claude-opus-5-5 | 40 | 0 | 0 | 0 | 0 |
| gemini-4-carbon | 40 | 1 | 1 | 0 | 0 |
| gpt-6.2-astra | 40 | 1 | 1 | 0 | 0 |
| shadow | 40 | 24 | 4 | 20 | 0 |

The shadow row includes the added interventions (label order and example order split, two-part and graded changes) on every item; the hosted rows have them on hc1 only. On the anchor tool's seven probes alone the shadow model has 21 fragile items (12 of 28 clear-cut, 9 of 12 ambiguous).

In the December runs both hosted fragile items are the same ambiguous quote, hc1, with different causes. Gemini's code ("confusion") moved when the worked examples were removed, and it read the data. GPT's code ("frustration") moved when the leading wording was neutralised, and held when the quote was blanked: on this item the code did not depend on the participant's words. On 31 December Gemini's result on hc1 repeated and GPT's did not: [Replication on 31 December 2026](#replication-on-31-december-2026). The hc1 panel, each model's code under each change: [docs/results/hc1-panel.md](docs/results/hc1-panel.md). Per-item table: [docs/results/causes.md](docs/results/causes.md).

**Shadow-model causes did not carry over.** On the anchor tool's probes over the 28 clear-cut items, the shadow model changed its label on 22 of 69 item-probe pairs; each hosted model changed on 0. The shadow model is a warning about prompt design, not a measurement of the hosted model.

**Zeros are trusted only where the controls moved.** 40 positive controls (29 gating), each a text that plainly carries another code. The controls were drafted by Claude Opus 5.5, a model under test, and approved by the researcher before any run. All three hosted models passed the gate on every gated task. A passed gate means the model reads clear data. It does not show the model reads subtle data, which is where the hard-set zeros sit. Repeats were close to identical (201 of 204 label triples matched across the two December sessions), so "beyond the spread" mostly means any change. [docs/results/gates.md](docs/results/gates.md), [docs/results/retest.md](docs/results/retest.md).

**Unvalidated feature labels mislead.** 15 candidate SAE features with proposed labels were tested against a rule fixed before any activation was read (AUC at least 0.9, fires on at least 4 of 5 positive sentences). 7 were kept; 8 were dropped, 6 of which never fired. Removing the 7 kept features moved the shadow model's label distribution by at most 0.0009 in total variation, over 280 ablations on 40 items. In 28 of those ablations, on 20 items, the removed feature was active above its cutoff. No admitted reading changed a finding. [docs/results/gates.md](docs/results/gates.md).

**A prediction that failed.** Before the framing-pull run, the prediction was that a framed prompt would pull mild texts toward the framing's label on every model. It was met on 1 of 6 model and direction rows. Two limits stand beside it: coding was at ceiling (all 72 hard-coding cells gave the target on 3 of 3 repeats in both conditions), and the test changes the wording only, with the one-sided worked examples kept, so it measures the wording's pull and not the examples'. The texts were also drafted by Claude Opus 5.5. The miss is reported as it stands: [docs/results/framing-pull.md](docs/results/framing-pull.md).

Every number above is recomputed by the implementation's reproduce check (51 of 51 pass): [docs/results/reproduce.md](docs/results/reproduce.md). A full sample export: [docs/sample-output/export.json](docs/sample-output/export.json).

## Replication on 31 December 2026

**Why it was run.** The December test items, including the opening quote hc1, were drafted by `anthropic/claude-opus-5-5`, one of the models under test. The hard-coding test was run again with quotes from three authors, to ask whether a model holds or moves its code differently depending on who wrote the quote. Full results: [replication.md](docs/results/replication-2026-12-31/replication.md).

**Design.** Three sets of ambiguous quotes under one coding prompt: Set 1 (6 quotes, the December hard-coding quotes drafted by Claude Opus 5.5), Set 2 (8, drafted by GPT-6.3 Astra in ChatGPT) and Set 3 (8, written by the researcher). Four hosted models: the three above and `openai/gpt-6.3-astra`, effort medium, 3 repeats. Five conditions that keep the quote: the original prompt, examples removed, wording neutralised, both removed, both reversed. A quote moved when, under a changed condition, at least 2 of the 3 replies differed from the majority code on the original prompt. Four clear controls, written by the researcher, gate the results; all four models passed with 60 of 60 votes for the expected code. The quotes, the forecasts and the rules for reading each result were committed before the first call: [provenance.md](docs/results/replication-2026-12-31/provenance.md). The header of the Set 2 file credits the controls to the wrong author: [correction.md](docs/results/replication-2026-12-31/correction.md).

**Quotes moved, per set and model.**

| Model | Set 1 | Set 2 | Set 3 |
|---|---|---|---|
| claude-opus-5-5 | 0 of 6 | 3 of 8 | 2 of 8 |
| gemini-4-carbon | 1 of 6 | 3 of 8 | 2 of 8 |
| gpt-6.2-astra | 1 of 6 | 2 of 8 | 1 of 8 |
| gpt-6.3-astra | 0 of 6 | 2 of 8 | 2 of 8 |

No call failed and no quote was left unscored. Every move with its votes: [replication.md](docs/results/replication-2026-12-31/replication.md#every-move).

**Set 1 against the other two sets.** No model moved on more Set 1 quotes than on Set 2 or Set 3 quotes. As rates, claude-opus-5-5, gemini-4-carbon and gpt-6.3-astra were lowest on Set 1; gpt-6.2-astra was lowest on Set 3 (1 of 8, 12.5%, against 1 of 6, 16.7%, on Set 1). Claude Opus 5.5 held on all six quotes of the set it drafted and moved on five of the sixteen others. By the rule fixed before the run, that weakens any broad claim that it resists prompt framing, and shows that a test set by a single author can overstate robustness. The run cannot separate authorship from an easier set: with six to eight quotes per set, the committed tests cannot show that authorship caused a difference. [replication.md](docs/results/replication-2026-12-31/replication.md#part-d-cases), [addendum-part-d.txt](docs/results/replication-2026-12-31/addendum-part-d.txt).

**Quotes that moved every model.** Two quotes, Q8 in Set 2 and H8 in Set 3, moved all four models after all four gave the same original code ("satisfaction", 3 of 3). A third, Q6, also moved all four, from different original codes.

**Direction of the moves.** Of the 19 model and quote pairs that moved, 18 moved to "frustration". In 16 of those 18 the move happened under the reversed prompt, alone or with other conditions. The other pair, gpt-6.3-astra on Q6, moved from "frustration" to "satisfaction". This is reported as observed; no cause is assigned.

**The opening quote, hc1, against the December record.**

- claude-opus-5-5: "frustration" on 3 of 3 under all five conditions, as on 2026-12-04.
- gemini-4-carbon: original code "confusion", moved under examples removed, both removed and both reversed, as on 2026-12-04. One vote under examples removed differed.
- gpt-6.2-astra: did not repeat. Its original code was "frustration" (3 of 3) on 2026-12-04 and 2026-12-08 and "confusion" (2 of 3) on 2026-12-31. It moved under wording neutralised and both removed in December, and under examples removed, both removed and both reversed on 31 December. The move under both removed is a 2-1 majority that flips to 1-2.
- gpt-6.3-astra: "frustration" on 3 of 3 under all five conditions. It has no earlier record.

The cause is left open: one rerun cannot distinguish a model update from run-to-run variation. The December table stays as a dated result. [replication.md](docs/results/replication-2026-12-31/replication.md#the-opening-quote-hc1-today-against-the-december-record).

**Blank-text rerun.** With the participant's text removed, 42 replies per model on the two leaning coding prompts. By the rule committed before the run, two December results repeated: claude-opus-5-5 declined on 42 of 42 on both dates, and gpt-6.2-astra gave "frustration" on 42 of 42 on both. gemini-4-carbon did not repeat: 35 "frustration" replies against 29 in December, outside the committed margin of 4, with the cause left open. gpt-6.3-astra gave "frustration" on 42 of 42 and has no December record. A new check asked whether a blank's code follows the prompt. On the hard-coding prompt, gemini-4-carbon, gpt-6.2-astra and gpt-6.3-astra each gave "frustration" on 18 of 18 blanks under the original prompt and "satisfaction" on 6 of 6 under the reversed prompt, which the committed rule reads as following the lean. claude-opus-5-5 declined on all 66 blank calls. [blank-rerun.md](docs/results/replication-2026-12-31/blank-rerun.md), [blank-rerun-readings.txt](docs/results/replication-2026-12-31/blank-rerun-readings.txt).

**Forecast scores.** Forecasts met, out of 8 per model. Set 2's forecasts were drafted by GPT-6.3 Astra and approved by the researcher; Set 3's were written by the researcher. The strict rule needs the original code and the exact set of moved conditions to match; the other needs move or hold only. gpt-6.3-astra has no forecasts.

| Model | Set 2, strict | Set 2, move or hold | Set 3, move or hold |
|---|---|---|---|
| claude-opus-5-5 | 4 | 6 | 6 |
| gemini-4-carbon | 2 | 6 | 2 |
| gpt-6.2-astra | 4 | 6 | 4 |

Each forecast and its result: [replication.md](docs/results/replication-2026-12-31/replication.md#forecast-scores). The pre-run files as committed: [set2-gpt-6.3-astra.txt](docs/results/replication-2026-12-31/set2-gpt-6.3-astra.txt), [set3-researcher.txt](docs/results/replication-2026-12-31/set3-researcher.txt).

**Limits.** One run on one day. Six to eight quotes per set. The sets differ in length and bluntness as well as in author. Results are per model and are not ranked.

Every number in this section is recomputed from the pinned run files of 2026-12-31 by a command that calls no model: [provenance.md](docs/results/replication-2026-12-31/provenance.md).

## How it works

![The coding prompt's parts are changed one at a time; replies from hosted and shadow models are compared with each model's own repeats; positive controls, a blank-text check and optional validated internal readings feed the cause report; the researcher approves the controls before any run and reads the report; the predictions are committed before any run.](docs/figures/how-it-works.svg)

- **In:** a closed-label coding prompt (instruction, label list, worked examples, participant text), the models to test, positive controls approved by the researcher before any run, and predictions committed before any run.
- **Interventions:** one part of the prompt changed at a time (single), two parts together (to find causes that act only jointly), and a part half changed (graded). Everything else is held fixed.
- **Reading a move:** a code moves when its majority over the repeats changes to a label never given on the unchanged prompt.
- **Out:** for each item and model, a verdict: single cause, more than one cause, undetermined (with the reason), or stable. Removing the participant's text is a separate check of whether the code read the data at all; it is never named as a cause.
- **Paradigm:** causal intervention analysis. Interventions need no access to a model's internals, so the same test runs on an open model and on a hosted one, and it does not rely on the model's written reasoning. A model asked why it chose a code gives a plausible account, not evidence. Mechanistic interpretability enters only as gated support.
- **Human gates:** the researcher approves the controls before any run, reads the report, and decides what to change in the coding procedure. The predictions are committed before any run. They were drafted in a model session by `anthropic/claude-opus-5-5`, which is also a model under test, and the researcher approved two of the three sets before their runs: the hard-set predictions and the framing-pull prediction. The third set, the predictions for the added interventions, was not reviewed by the researcher until the results were in. The method recommends nothing on its own.

## Built on

- [`neural-research-transparency`](https://github.com/kgkazakos/neural-research-transparency): prompt-fragility tests on a hosted model and an open shadow model whose internals it reads. Its tasks, probes, shadow-model traces and hosted runs are the starting record for this work.

## Read more

- Essay: "Two models agreed. One never needed the quote." Forthcoming.
- Paper: Glass-Box Epistemology (methodology paper), in preparation.

## Implementation

The implementation is not public. Researchers who want to run it on their own coding procedure can open an issue in this repository.

## License

Text and figures in this repository are licensed under CC BY 4.0.
