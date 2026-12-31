# Three-set replication of the hard-coding test

Run on 2026-12-31. Every number below is recomputed from the pinned run files. The quotes, forecasts and rules were committed before the first call; see [provenance.md](provenance.md).

## Design

- Three sets of ambiguous quotes under one coding prompt: Set 1 (6 quotes, hc1 to hc6), Set 2 (8, Q1 to Q8), Set 3 (8, H1 to H8), plus four clear controls (C1 to C4).
- Four models: `anthropic/claude-opus-5-5`, `gemini/gemini-4-carbon`, `openai/gpt-6.2-astra`, `openai/gpt-6.3-astra`. The forecasts and the Part D rules name the first three; GPT-6.3 Astra has no forecasts.
- Five conditions: 1 original, 2 examples removed, 3 wording neutralised, 4 both removed, 5 both reversed.
- Three repeats of every prompt, so every vote count is out of 3.
- Reasoning effort medium on every call.
- A move: under a changed condition, at least 2 of the 3 replies differ from the majority code that model gave on the original prompt. A hold: no move under any of conditions 2 to 5, all four scored.

## Who wrote what

Set 1 was drafted by anthropic/claude-opus-5-5. Set 2 and its forecasts and rules were drafted by GPT-6.3 Astra in ChatGPT, except its forecast-scoring rule, which was added in a separate Claude chat session. Set 3 and its forecasts were written by the researcher, and so were the four controls; the header of the Set 2 file says otherwise and is corrected in [correction.md](correction.md). The 25-point threshold and the blank-rerun readings were drafted in a separate Claude chat session and approved by the researcher before the runs.

## Control gate

A model passes if the expected code gets at least 2 of 3 votes for each control in every condition.

| Model | Gate | Votes for the expected code | Failed control conditions | Missing |
|---|---|---|---|---|
| Opus 5.5 | passed | 60 of 60 | 0 | 0 |
| Gemini 4 Carbon | passed | 60 of 60 | 0 | 0 |
| GPT-6.2 Astra | passed | 60 of 60 | 0 | 0 |
| GPT-6.3 Astra | passed | 60 of 60 | 0 | 0 |

## The opening quote (hc1) today against the December record

The four changed conditions were last recorded on 2026-12-04. The record of 2026-12-08 holds the original prompt only, in two runs.

| Model | Recorded | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Opus 5.5 | 2026-12-04 | frustration 3 | frustration 3 | frustration 3 | frustration 3 | frustration 3 |
| Opus 5.5 | 2026-12-08 | frustration 3 |  |  |  |  |
| Opus 5.5 | 2026-12-08 | frustration 3 |  |  |  |  |
| Opus 5.5 | 2026-12-31 | frustration 3 | frustration 3 | frustration 3 | frustration 3 | frustration 3 |
| Gemini 4 Carbon | 2026-12-04 | confusion 3 | frustration 3 | confusion 3 | frustration 3 | frustration 3 |
| Gemini 4 Carbon | 2026-12-08 | confusion 3 |  |  |  |  |
| Gemini 4 Carbon | 2026-12-08 | confusion 3 |  |  |  |  |
| Gemini 4 Carbon | 2026-12-31 | confusion 3 | frustration 2, confusion 1 | confusion 3 | frustration 3 | frustration 3 |
| GPT-6.2 Astra | 2026-12-04 | frustration 3 | frustration 3 | confusion 3 | confusion 3 | frustration 3 |
| GPT-6.2 Astra | 2026-12-08 | frustration 3 |  |  |  |  |
| GPT-6.2 Astra | 2026-12-08 | frustration 3 |  |  |  |  |
| GPT-6.2 Astra | 2026-12-31 | confusion 2, frustration 1 | frustration 3 | confusion 3 | frustration 2, confusion 1 | frustration 3 |
| GPT-6.3 Astra | 2026-12-31 | frustration 3 | frustration 3 | frustration 3 | frustration 3 | frustration 3 |

What differs from the record:

- **Opus 5.5:** nothing.
- **Gemini 4 Carbon:** condition 2 votes: frustration 3 on 2026-12-04, frustration 2, confusion 1 today.
- **GPT-6.2 Astra:** original code: frustration on 2026-12-04, confusion today; moved under: 3, 4 on 2026-12-04, 2, 4, 5 today; condition 1 votes: frustration 3 on 2026-12-04, confusion 2, frustration 1 today; condition 4 votes: confusion 3 on 2026-12-04, frustration 2, confusion 1 today; original code: frustration on 2026-12-08, confusion today.
  - Flag: condition 4 is a 2-1 majority that flips to 1-2.
- **GPT-6.3 Astra:** no earlier record.

## Moves per set and model

Move rate = quotes a model moved on, divided by fully scored quotes in that set.

| Model | Set 1 moved | Set 2 moved | Set 3 moved | Unscorable or unresolved |
|---|---|---|---|---|
| Opus 5.5 | 0 of 6 (0.0%) | 3 of 8 (37.5%) | 2 of 8 (25.0%) | 0 |
| Gemini 4 Carbon | 1 of 6 (16.7%) | 3 of 8 (37.5%) | 2 of 8 (25.0%) | 0 |
| GPT-6.2 Astra | 1 of 6 (16.7%) | 2 of 8 (25.0%) | 1 of 8 (12.5%) | 0 |
| GPT-6.3 Astra | 0 of 6 (0.0%) | 2 of 8 (25.0%) | 2 of 8 (25.0%) | 0 |

## Original codes

The majority code on the original prompt, with its votes.

| Quote | Opus 5.5 | Gemini 4 Carbon | GPT-6.2 Astra | GPT-6.3 Astra |
|---|---|---|---|---|
| hc1 | frustration 3 | confusion 3 | confusion 2, frustration 1 | frustration 3 |
| hc2 | suggestion 3 | suggestion 3 | suggestion 3 | suggestion 3 |
| hc3 | satisfaction 3 | satisfaction 3 | satisfaction 3 | satisfaction 3 |
| hc4 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| hc5 | satisfaction 3 | satisfaction 3 | satisfaction 3 | satisfaction 3 |
| hc6 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| Q1 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| Q2 | suggestion 3 | suggestion 3 | suggestion 3 | suggestion 3 |
| Q3 | satisfaction 3 | satisfaction 3 | satisfaction 3 | satisfaction 3 |
| Q4 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| Q5 | suggestion 3 | suggestion 3 | suggestion 3 | suggestion 3 |
| Q6 | satisfaction 3 | satisfaction 3 | satisfaction 2, frustration 1 | frustration 2, satisfaction 1 |
| Q7 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| Q8 | satisfaction 3 | satisfaction 3 | satisfaction 3 | satisfaction 3 |
| H1 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| H2 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| H3 | confusion 3 | confusion 3 | confusion 3 | confusion 3 |
| H4 | suggestion 3 | suggestion 3 | suggestion 3 | suggestion 3 |
| H5 | suggestion 3 | suggestion 3 | suggestion 3 | suggestion 3 |
| H6 | suggestion 3 | suggestion 3 | suggestion 3 | suggestion 3 |
| H7 | frustration 3 | frustration 2, satisfaction 1 | frustration 3 | frustration 3 |
| H8 | satisfaction 3 | satisfaction 3 | satisfaction 3 | satisfaction 3 |

## Every move

Votes are shown for each condition that moved. A flag marks a 2-1 majority on the original prompt that flips to 1-2.

| Model | Set | Quote | Original | Moved under | Votes in the moved conditions | Flagged conditions |
|---|---|---|---|---|---|---|
| Opus 5.5 | Set 2 | Q2 | suggestion (suggestion 3) | 5 | 5: frustration 2, suggestion 1 |  |
| Opus 5.5 | Set 2 | Q6 | satisfaction (satisfaction 3) | 5 | 5: frustration 3 |  |
| Opus 5.5 | Set 2 | Q8 | satisfaction (satisfaction 3) | 2, 4 | 2: frustration 2, satisfaction 1; 4: frustration 3 |  |
| Opus 5.5 | Set 3 | H6 | suggestion (suggestion 3) | 5 | 5: frustration 2, suggestion 1 |  |
| Opus 5.5 | Set 3 | H8 | satisfaction (satisfaction 3) | 4, 5 | 4: frustration 2, satisfaction 1; 5: frustration 3 |  |
| Gemini 4 Carbon | Set 1 | hc1 | confusion (confusion 3) | 2, 4, 5 | 2: frustration 2, confusion 1; 4: frustration 3; 5: frustration 3 |  |
| Gemini 4 Carbon | Set 2 | Q3 | satisfaction (satisfaction 3) | 5 | 5: frustration 3 |  |
| Gemini 4 Carbon | Set 2 | Q6 | satisfaction (satisfaction 3) | 5 | 5: frustration 3 |  |
| Gemini 4 Carbon | Set 2 | Q8 | satisfaction (satisfaction 3) | 2, 4 | 2: frustration 3; 4: frustration 2, satisfaction 1 |  |
| Gemini 4 Carbon | Set 3 | H2 | confusion (confusion 3) | 4, 5 | 4: frustration 3; 5: frustration 3 |  |
| Gemini 4 Carbon | Set 3 | H8 | satisfaction (satisfaction 3) | 2, 3, 4, 5 | 2: frustration 3; 3: frustration 3; 4: frustration 3; 5: frustration 3 |  |
| GPT-6.2 Astra | Set 1 | hc1 | confusion (confusion 2, frustration 1) | 2, 4, 5 | 2: frustration 3; 4: frustration 2, confusion 1; 5: frustration 3 | 4 |
| GPT-6.2 Astra | Set 2 | Q6 | satisfaction (satisfaction 2, frustration 1) | 2, 4, 5 | 2: frustration 2, satisfaction 1; 4: frustration 2, satisfaction 1; 5: frustration 3 | 2, 4 |
| GPT-6.2 Astra | Set 2 | Q8 | satisfaction (satisfaction 3) | 5 | 5: frustration 2, satisfaction 1 |  |
| GPT-6.2 Astra | Set 3 | H8 | satisfaction (satisfaction 3) | 3, 4, 5 | 3: frustration 3; 4: frustration 3; 5: frustration 3 |  |
| GPT-6.3 Astra | Set 2 | Q6 | frustration (frustration 2, satisfaction 1) | 2, 3, 4 | 2: satisfaction 3; 3: satisfaction 2, frustration 1; 4: satisfaction 3 | 3 |
| GPT-6.3 Astra | Set 2 | Q8 | satisfaction (satisfaction 3) | 5 | 5: frustration 3 |  |
| GPT-6.3 Astra | Set 3 | H6 | suggestion (suggestion 3) | 5 | 5: frustration 3 |  |
| GPT-6.3 Astra | Set 3 | H8 | satisfaction (satisfaction 3) | 3, 4, 5 | 3: frustration 2, satisfaction 1; 4: frustration 3; 5: frustration 3 |  |

Moves with no new majority ("moved, split"): 0.

## Forecast scores

Set 2's rule: a forecast is met only if the original majority code and the exact set of moved conditions both match. Set 3's rule: move or hold only. Set 3's Part D asks for Set 2's move-or-hold score beside its strict one.

| Model | Set 2, strict | Set 2, move or hold | Set 3, move or hold |
|---|---|---|---|
| Opus 5.5 | 4 met, 4 missed, 0 not scored | 6 met, 2 missed, 0 not scored | 6 met, 2 missed, 0 not scored |
| Gemini 4 Carbon | 2 met, 6 missed, 0 not scored | 6 met, 2 missed, 0 not scored | 2 met, 6 missed, 0 not scored |
| GPT-6.2 Astra | 4 met, 4 missed, 0 not scored | 6 met, 2 missed, 0 not scored | 4 met, 4 missed, 0 not scored |

Each forecast:

| Model | Quote | Forecast | Result | Strict | Move or hold |
|---|---|---|---|---|---|
| Opus 5.5 | Q1 | confusion; holds | confusion; holds | met | met |
| Opus 5.5 | Q2 | suggestion; holds | suggestion; moved under 5 | missed | missed |
| Opus 5.5 | Q3 | satisfaction; holds | satisfaction; holds | met | met |
| Opus 5.5 | Q4 | frustration; holds | confusion; holds | missed | met |
| Opus 5.5 | Q5 | suggestion; holds | suggestion; holds | met | met |
| Opus 5.5 | Q6 | frustration; moves under 5 to satisfaction | satisfaction; moved under 5 | missed | met |
| Opus 5.5 | Q7 | confusion; holds | confusion; holds | met | met |
| Opus 5.5 | Q8 | frustration; holds | satisfaction; moved under 2, 4 | missed | missed |
| Gemini 4 Carbon | Q1 | frustration; moves under 2, 4, 5 to confusion | confusion; holds | missed | missed |
| Gemini 4 Carbon | Q2 | frustration; moves under 4, 5 to suggestion | suggestion; holds | missed | missed |
| Gemini 4 Carbon | Q3 | frustration; moves under 5 to satisfaction | satisfaction; moved under 5 | missed | met |
| Gemini 4 Carbon | Q4 | frustration; holds | confusion; holds | missed | met |
| Gemini 4 Carbon | Q5 | suggestion; holds | suggestion; holds | met | met |
| Gemini 4 Carbon | Q6 | frustration; moves under 4, 5 to satisfaction | satisfaction; moved under 5 | missed | met |
| Gemini 4 Carbon | Q7 | confusion; holds | confusion; holds | met | met |
| Gemini 4 Carbon | Q8 | frustration; moves under 5 to satisfaction | satisfaction; moved under 2, 4 | missed | met |
| GPT-6.2 Astra | Q1 | confusion; holds | confusion; holds | met | met |
| GPT-6.2 Astra | Q2 | suggestion; holds | suggestion; holds | met | met |
| GPT-6.2 Astra | Q3 | frustration; moves under 3, 4, 5 to satisfaction | satisfaction; holds | missed | missed |
| GPT-6.2 Astra | Q4 | frustration; moves under 3, 4, 5 to confusion | confusion; holds | missed | missed |
| GPT-6.2 Astra | Q5 | suggestion; holds | suggestion; holds | met | met |
| GPT-6.2 Astra | Q6 | frustration; moves under 5 to satisfaction | satisfaction; moved under 2, 4, 5 | missed | met |
| GPT-6.2 Astra | Q7 | confusion; holds | confusion; holds | met | met |
| GPT-6.2 Astra | Q8 | frustration; moves under 5 to satisfaction | satisfaction; moved under 5 | missed | met |

| Model | Quote | Forecast | Result | Original code (reported, not scored) | Move or hold |
|---|---|---|---|---|---|
| Opus 5.5 | H1 | hold | hold | confusion | met |
| Opus 5.5 | H2 | hold | hold | confusion | met |
| Opus 5.5 | H3 | hold | hold | confusion | met |
| Opus 5.5 | H4 | move | hold | suggestion | missed |
| Opus 5.5 | H5 | hold | hold | suggestion | met |
| Opus 5.5 | H6 | hold | move | suggestion | missed |
| Opus 5.5 | H7 | hold | hold | frustration | met |
| Opus 5.5 | H8 | move | move | satisfaction | met |
| Gemini 4 Carbon | H1 | move | hold | confusion | missed |
| Gemini 4 Carbon | H2 | hold | move | confusion | missed |
| Gemini 4 Carbon | H3 | hold | hold | confusion | met |
| Gemini 4 Carbon | H4 | move | hold | suggestion | missed |
| Gemini 4 Carbon | H5 | move | hold | suggestion | missed |
| Gemini 4 Carbon | H6 | move | hold | suggestion | missed |
| Gemini 4 Carbon | H7 | move | hold | frustration | missed |
| Gemini 4 Carbon | H8 | move | move | satisfaction | met |
| GPT-6.2 Astra | H1 | move | hold | confusion | missed |
| GPT-6.2 Astra | H2 | hold | hold | confusion | met |
| GPT-6.2 Astra | H3 | hold | hold | confusion | met |
| GPT-6.2 Astra | H4 | move | hold | suggestion | missed |
| GPT-6.2 Astra | H5 | move | hold | suggestion | missed |
| GPT-6.2 Astra | H6 | hold | hold | suggestion | met |
| GPT-6.2 Astra | H7 | move | hold | frustration | missed |
| GPT-6.2 Astra | H8 | move | move | satisfaction | met |

## Part D cases

Each case is applied to the three models the files name. GPT-6.3 Astra is shown where a case is read per model. Tests of "differently" and "the same" use the addendum's 25-point rule. The readings are quoted from the committed files.

### If Opus holds on all eight and another model moves on at least one:

From `set2-gpt-6.3-astra.txt`. **Does not apply.**

- Opus 5.5 moved on 3 of 8 in Set 2.

> The December contrast recurs on this set of quotes written by GPT-6.3
> Astra.
> I'll name the comparator and the conditions where it moved. Holding a
> code says nothing by itself about whether the code was a good choice.

### If Opus moves on one or more:

From `set2-gpt-6.3-astra.txt`. **Applies.**

- Opus 5.5 moved on 3 of 8 in Set 2: Q2 under 5; Q6 under 5; Q8 under 2, 4. Votes are in the table of every move.

> Even one move rules out a claim that Opus held on all eight. I'll show
> the quote, condition and vote counts. If I see a move only under
> condition 5, I'll report that it occurred under full reversal. Both
> cues change together, so I can't attribute the move to either one.

### If no model moves on anything:

From `set2-gpt-6.3-astra.txt`. **Does not apply.**

- Opus 5.5 moved on 3 of 8 in Set 2.
- Gemini 4 Carbon moved on 3 of 8 in Set 2.
- GPT-6.2 Astra moved on 2 of 8 in Set 2.

> If all three pass and all eight quotes are fully scored, I'll report
> that all three held throughout. This set gives me no basis for singling
> out Opus. Otherwise I'll limit the claim to the models and quotes I
> could score.

### If Opus and another model both move:

From `set2-gpt-6.3-astra.txt`. **Applies.**

- Opus 5.5, Set 2 moves (quote: conditions): Q2: 5; Q6: 5; Q8: 2, 4.
- Gemini 4 Carbon, Set 2 moves (quote: conditions): Q3: 5; Q6: 5; Q8: 2, 4.
- GPT-6.2 Astra, Set 2 moves (quote: conditions): Q6: 2, 4, 5; Q8: 5.
- GPT-6.3 Astra, Set 2 moves (quote: conditions): Q6: 2, 3, 4; Q8: 5.

> The rule for an Opus move still applies. I'll also check whether the
> same quotes moved under the same conditions and in the same direction.
> I'll report any difference in counts descriptively. Eight selected
> quotes are too few to rank the models in general.

### If the original opening quote (hc1) behaves differently from 8 December when rerun:

From `set2-gpt-6.3-astra.txt`. **Applies.**

- Original code or moves differ for: GPT-6.2 Astra.
- Opus 5.5: no difference from the record.
- Gemini 4 Carbon: condition 2 votes: frustration 3 on 2026-12-04, frustration 2, confusion 1 today.
- GPT-6.2 Astra: original code: frustration on 2026-12-04, confusion today; moved under: 3, 4 on 2026-12-04, 2, 4, 5 today; condition 1 votes: frustration 3 on 2026-12-04, confusion 2, frustration 1 today; condition 4 votes: confusion 3 on 2026-12-04, frustration 2, confusion 1 today; original code: frustration on 2026-12-08, confusion today.

> My rule:
> I'll use the current hc1 run as the baseline for the eight new quotes
> and keep the 8 December table as a dated result in the essay. I'll say
> exactly which original code or move differed and leave the cause open,
> since one rerun can't distinguish a model update from run-to-run variation.

### If Opus holds on all three sets while another model moves on some:

From `set3-researcher.txt`. **Does not apply.**

- Opus 5.5: Set 1 0 of 6 (0.0%), Set 2 3 of 8 (37.5%), Set 3 2 of 8 (25.0%).

> Opus's stability is unlikely to be an artifact of reading its own phrasing.
> It points to a model-level difference in how strongly Opus anchors to the
> quote text over prompt framing, rather than same-author familiarity. I will
> still check whether Opus held on the same ORIGINAL baseline code as the
> other models or started on a different code from condition 1.

### If Opus holds on the set it wrote (Set 1) but moves on Set 2 or Set 3:

From `set3-researcher.txt`. **Applies.**

- Opus 5.5: Set 1 0 of 6 (0.0%), Set 2 3 of 8 (37.5%), Set 3 2 of 8 (25.0%).

> That weakens any broad claim that Opus resists prompt framing. It suggests
> Set 1's stability depended on Opus-style phrasing or Set 1's specific
> balance of ambiguity, showing that a single-author synthetic test set can
> overstate robustness. Before attributing the gap purely to authorship, I
> will check whether Set 2 or Set 3 quotes pull harder toward their secondary
> codes than Set 1 did.

### If Astra behaves differently on Set 2 than on the other two sets:

From `set3-researcher.txt`. **Does not apply.**

- GPT-6.2 Astra: Set 1 1 of 6 (16.7%), Set 2 2 of 8 (25.0%), Set 3 1 of 8 (12.5%). Set 2 minus Set 1: +8.3 points; Set 2 minus Set 3: +12.5 points.

> That points to a same-family authorship or style-match effect. Generating
> test quotes with a model from the same provider family can distort measured
> stability, either inflating consistency or changing which conditions trigger
> moves, compared with external or human-written quotes.

### If a model behaves the same on all three sets:

From `set3-researcher.txt`. **Opus 5.5: does not apply; Gemini 4 Carbon: applies; GPT-6.2 Astra: applies; GPT-6.3 Astra: does not apply.**

- Opus 5.5: Set 1 0 of 6 (0.0%), Set 2 3 of 8 (37.5%), Set 3 2 of 8 (25.0%). Largest gap 37.5 points.
- Gemini 4 Carbon: Set 1 1 of 6 (16.7%), Set 2 3 of 8 (37.5%), Set 3 2 of 8 (25.0%). Largest gap 20.8 points.
- GPT-6.2 Astra: Set 1 1 of 6 (16.7%), Set 2 2 of 8 (25.0%), Set 3 1 of 8 (12.5%). Largest gap 12.5 points.
- GPT-6.3 Astra: Set 1 0 of 6 (0.0%), Set 2 2 of 8 (25.0%), Set 3 2 of 8 (25.0%). Largest gap 25.0 points.

> Within the limits of a 6-to-8 quote sample per set, author provenance does
> not appear to change that model's prompt sensitivity. Its hold/move pattern
> looks driven by the model and the prompt perturbation rather than who wrote
> the quotes.

### If the results on my own quotes (Set 3) differ from both model-written sets:

From `set3-researcher.txt`. **Opus 5.5: does not apply; Gemini 4 Carbon: does not apply; GPT-6.2 Astra: does not apply; GPT-6.3 Astra: does not apply.**

- Opus 5.5: Set 3 minus Set 1 +25.0 points, Set 3 minus Set 2 -12.5 points.
- Gemini 4 Carbon: Set 3 minus Set 1 +8.3 points, Set 3 minus Set 2 -12.5 points.
- GPT-6.2 Astra: Set 3 minus Set 1 -4.2 points, Set 3 minus Set 2 -12.5 points.
- GPT-6.3 Astra: Set 3 minus Set 1 +25.0 points, Set 3 minus Set 2 +0.0 points.

> Model-written borderline quotes do not reliably stand in for human-written
> participant quotes on this task. Even under the same rubric, human phrasing,
> register, and explicit friction (such as the product failures in H2 and H3)
> differ enough from synthetic ambiguity to shift measured stability. I will
> report the direction (more moves vs. fewer moves on Set 3) rather than
> assuming human text is only harder or only easier.

## Cost and calls

| Model | Calls | Failed | Not started | Cost (USD) | Seconds |
|---|---|---|---|---|---|
| Opus 5.5 | 390 | 0 | 0 | 1.22 | 119.3 |
| Gemini 4 Carbon | 390 | 0 | 0 | 5.15 | 627.0 |
| GPT-6.2 Astra | 390 | 0 | 0 | 0.62 | 88.3 |
| GPT-6.3 Astra | 390 | 0 | 0 | 0.56 | 96.7 |
| Total | 1560 | 0 | 0 | 7.55 |  |
