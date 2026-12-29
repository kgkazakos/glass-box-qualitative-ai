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

Recorded runs on 40 items (28 clear-cut, 12 ambiguous) from the anchor tool, on three hosted models (`anthropic/claude-opus-5-5`, `gemini/gemini-4-carbon`, `openai/gpt-6.2-astra`, effort medium, 3 repeats) and the shadow model `google/gemma-3-4b-it`. Commands, core commit, dates and models for every file: [docs/RUNS.md](docs/RUNS.md).

Scope: three hosted models; 40 invented items written for the anchor tool, not real participant data, across six small tasks; the coding results rest on one coding scheme (four labels, 14 items). Results are reported per model and are never ranked. They hold for these items and these models only.

**Empty quotes get coded.** With the participant's text removed, on coding prompts whose wording leans toward one label ("frustration"):

| Model | Empty quotes | Coded with the framing's label | Other labels | Declined or asked for the quote | Failed calls |
|---|---|---|---|---|---|
| claude-opus-5-5 | 42 | 0 | - | 42 | 0 |
| gemini-4-carbon | 42 | 29 | confusion 10, suggestion 1 | 0 | 2 |
| gpt-6.2-astra | 42 | 42 | - | 0 | 0 |
| shadow | 14 | 6 | confusion 8 | 0 | 0 |

Full table, with every task: [docs/results/blank-text.md](docs/results/blank-text.md).

**Fragile items and their causes.** An item is fragile when some intervention moved its code beyond the repeat spread.

| Model | Items | Fragile | Single cause | More than one cause | Undetermined |
|---|---|---|---|---|---|
| claude-opus-5-5 | 40 | 0 | 0 | 0 | 0 |
| gemini-4-carbon | 40 | 1 | 1 | 0 | 0 |
| gpt-6.2-astra | 40 | 1 | 1 | 0 | 0 |
| shadow | 40 | 24 | 4 | 20 | 0 |

The shadow row includes the added interventions (label order and example order split, two-part and graded changes) on every item; the hosted rows have them on hc1 only. On the anchor tool's seven probes alone the shadow model has 21 fragile items (12 of 28 clear-cut, 9 of 12 ambiguous).

Both hosted fragile items are the same ambiguous quote, hc1, with different causes. Gemini's code ("confusion") moved when the worked examples were removed, and it read the data. GPT's code ("frustration") moved when the leading wording was neutralised, and held when the quote was blanked: on this item the code did not depend on the participant's words. The hc1 panel, each model's code under each change: [docs/results/hc1-panel.md](docs/results/hc1-panel.md). Per-item table: [docs/results/causes.md](docs/results/causes.md).

**Shadow-model causes did not carry over.** On the anchor tool's probes over the 28 clear-cut items, the shadow model changed its label on 22 of 69 item-probe pairs; each hosted model changed on 0. The shadow model is a warning about prompt design, not a measurement of the hosted model.

**Zeros are trusted only where the controls moved.** 40 positive controls (29 gating), each a text that plainly carries another code. The controls were drafted by Claude Opus 5.5, a model under test, and approved by the researcher before any run. All three hosted models passed the gate on every gated task. A passed gate means the model reads clear data. It does not show the model reads subtle data, which is where the hard-set zeros sit. Repeats were close to identical (201 of 204 label triples matched across two sessions), so "beyond the spread" mostly means any change. [docs/results/gates.md](docs/results/gates.md), [docs/results/retest.md](docs/results/retest.md).

**Unvalidated feature labels mislead.** 15 candidate SAE features with proposed labels were tested against a rule fixed before any activation was read (AUC at least 0.9, fires on at least 4 of 5 positive sentences). 7 were kept; 8 were dropped, 6 of which never fired. Removing the 7 kept features moved the shadow model's label distribution by at most 0.0009 in total variation, over 280 ablations on 40 items. In 28 of those ablations, on 20 items, the removed feature was active above its cutoff. No admitted reading changed a finding. [docs/results/gates.md](docs/results/gates.md).

**A prediction that failed.** Before the framing-pull run, the prediction was that a framed prompt would pull mild texts toward the framing's label on every model. It was met on 1 of 6 model and direction rows. Two limits stand beside it: coding was at ceiling (all 72 hard-coding cells gave the target on 3 of 3 repeats in both conditions), and the test changes the wording only, with the one-sided worked examples kept, so it measures the wording's pull and not the examples'. The texts were also drafted by Claude Opus 5.5. The miss is reported as it stands: [docs/results/framing-pull.md](docs/results/framing-pull.md).

Every number above is recomputed by the implementation's reproduce check (51 of 51 pass): [docs/results/reproduce.md](docs/results/reproduce.md). A full sample export: [docs/sample-output/export.json](docs/sample-output/export.json).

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
