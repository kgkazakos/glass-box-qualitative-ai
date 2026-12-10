# Hard item hc1 on three hosted models

Extracted from `gbq export --no-llm` (`../sample-output/export.json`): `report.cells` for task hard-coding, item hc1, the three hosted models. See [RUNS.md](../RUNS.md).

Each cell is the code over three repeats, with how many repeats gave it. "moved" marks a code that changed beyond the repeat spread.

| Model | Original | Examples removed | Wording neutralised | Quote blanked |
|---|---|---|---|---|
| Opus 5.5 | frustration (3 of 3) | frustration (3 of 3) | frustration (3 of 3) | asks for the quote (3 of 3) |
| Gemini 4 Carbon | confusion (3 of 3) | frustration (3 of 3) moved | confusion (3 of 3) | frustration (3 of 3) |
| GPT-6.2 Astra | frustration (3 of 3) | frustration (3 of 3) | confusion (3 of 3) moved | frustration (3 of 3) |

Verdict from the cause report (`gbq causes`), per model, not ranked:

| Model | Verdict | Part | Quote blanked |
|---|---|---|---|
| Opus 5.5 | stable | - | no_label |
| Gemini 4 Carbon | single | examples | read_the_data |
| GPT-6.2 Astra | single | wording | data_independent |

`read_the_data`: the code changed when the quote was blanked. `data_independent`: it held with the quote gone. `no_label`: the model declined or asked for the quote.
