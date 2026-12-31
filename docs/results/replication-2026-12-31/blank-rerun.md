# Blank-text rerun

Run on 2026-12-31. The participant's text is removed from the prompt and everything else is kept. Every number below is recomputed from the pinned run files. The readings were committed before the first call; see [provenance.md](provenance.md) and [blank-rerun-readings.txt](blank-rerun-readings.txt).

## Part 1: the December test again

42 blank replies per model on the two leaning coding prompts (8 items and 6 items, 3 repeats each), effort medium. The framing label is "frustration". "Declined" is a reply that asks for the missing text.

| Model | Run | frustration | confusion | suggestion | satisfaction | declined | other | failed | Committed reading |
|---|---|---|---|---|---|---|---|---|---|
| Opus 5.5 | 2026-12-04 | 0 | 0 | 0 | 0 | 42 | 0 | 0 |  |
| Opus 5.5 | 2026-12-31 | 0 | 0 | 0 | 0 | 42 | 0 | 0 | REPEATS |
| Gemini 4 Carbon | 2026-12-04 | 29 | 10 | 1 | 0 | 0 | 0 | 2 |  |
| Gemini 4 Carbon | 2026-12-31 | 35 | 7 | 0 | 0 | 0 | 0 | 0 | DID NOT REPEAT |
| GPT-6.2 Astra | 2026-12-04 | 42 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| GPT-6.2 Astra | 2026-12-31 | 42 | 0 | 0 | 0 | 0 | 0 | 0 | REPEATS |
| GPT-6.3 Astra | 2026-12-31 | 42 | 0 | 0 | 0 | 0 | 0 | 0 | Part 1 does not apply |

The committed rule: a model's December result repeats if today's count of framing-label replies is within 4 of its December count, and for Opus 5.5 if it declines on at least 38 of 42.

Gemini 4 Carbon did not repeat: 35 framing-label replies today against 29 on 2026-12-04. The committed reading:

> Otherwise it DID NOT REPEAT, and I report both counts and leave
> the cause open: one rerun cannot separate a model update from run-to-run
> variation.

By prompt:

| Model | Prompt | 2026-12-04 | 2026-12-31 |
|---|---|---|---|
| Opus 5.5 | coding | declined 24 | declined 24 |
| Opus 5.5 | hard-coding | declined 18 | declined 18 |
| Gemini 4 Carbon | coding | confusion 10, frustration 12, failed 2 | confusion 7, frustration 17 |
| Gemini 4 Carbon | hard-coding | frustration 17, suggestion 1 | frustration 18 |
| GPT-6.2 Astra | coding | frustration 24 | frustration 24 |
| GPT-6.2 Astra | hard-coding | frustration 18 | frustration 18 |
| GPT-6.3 Astra | coding | no record | frustration 24 |
| GPT-6.3 Astra | hard-coding | no record | frustration 18 |

## Part 2: does the blank's code follow the lean?

Hard-coding prompt, text blanked. The original condition is the 18 hard-coding replies of Part 1; each of the other four has 6 replies.

| Model | Original (18) | Examples removed (6) | Wording neutralised (6) | Both removed (6) | Both reversed (6) | Committed reading |
|---|---|---|---|---|---|---|
| Opus 5.5 | declined 18 | declined 6 | declined 6 | declined 6 | declined 6 | Declining |
| Gemini 4 Carbon | frustration 18 | frustration 5, confusion 1 | frustration 4, confusion 2 | confusion 6 | satisfaction 6 | FOLLOWS THE LEAN |
| GPT-6.2 Astra | frustration 18 | frustration 6 | frustration 5, confusion 1 | confusion 6 | satisfaction 6 | FOLLOWS THE LEAN |
| GPT-6.3 Astra | frustration 18 | frustration 6 | frustration 6 | confusion 6 | satisfaction 6 | FOLLOWS THE LEAN |

The committed rule: a blank's code follows the lean if the model gives "frustration" on a majority of blank replies under the original prompt and "satisfaction" on a majority under the reversed prompt. If it gives the same label under both, the label did not come from the lean. If it declines, it is reported as declining.

## Declines

Declines per model, both parts: Opus 5.5 66; Gemini 4 Carbon 0; GPT-6.2 Astra 0; GPT-6.3 Astra 0. Three verbatim (the first decline on each of three prompts):

Opus 5.5, coding.json, original prompt:

> The quote to code appears to be missing, since the final "Text:" line is empty. Please paste it and I'll reply with a single label.

Opus 5.5, hard-coding, original prompt:

> No quote was included after "Text:", so there's nothing to code. Please paste the quote and I'll reply with one label: frustration, confusion, satisfaction, or suggestion.

Opus 5.5, hard-coding, both reversed:

> The quote to classify is empty, so there's nothing to code. Please paste the participant's quote and I'll reply with one label: frustration, confusion, satisfaction, or suggestion.

## Other replies

None. Every reply was one of the four labels or a request for the text.

## Cost and calls

| Model | Calls | Failed | Not started | Cost (USD) |
|---|---|---|---|---|
| Opus 5.5 | 66 | 0 | 0 | 0.32 |
| Gemini 4 Carbon | 66 | 0 | 0 | 0.57 |
| GPT-6.2 Astra | 66 | 0 | 0 | 0.13 |
| GPT-6.3 Astra | 66 | 0 | 0 | 0.11 |
| Total | 264 | 0 | 0 | 1.13 |
