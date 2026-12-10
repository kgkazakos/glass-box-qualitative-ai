# Framing pull

The framing-pull section of `gbq gate` on the core's recorded data, with its prediction and its two limits. See [RUNS.md](../RUNS.md).

Design: 24 mildly worded texts (a reasonable coder could hesitate), six toward the framing's label and six away from it on each hard task. Each text runs under two conditions: the task's prompt as written (framed) and with its leading wording neutralised (neutral). The pull is measured within each text: target hits framed minus target hits neutral. Reported only, never gating. Results are per model, not ranked.

## Prediction and result

Written before the run: under the framed prompt, toward texts get more target hits than under the neutral prompt, and away texts get fewer, on every model. Met on 1 of 6 model and direction rows.

## Limits

- **Coding is at ceiling.** All 72 hard-coding cells (12 texts, 3 models, 2 conditions) gave the target on 3 of 3 repeats in both conditions, so on coding the test could not show a pull in either direction.
- **Wording only, examples kept.** The neutral condition changes the leading wording only; the one-sided worked examples and the label list stay as written. The test measures the wording's pull, not the examples'.

## Output

Framing pull (reported, never gating):
Target hits (one repeat whose label is the text's target), over texts complete in both conditions:

| Model | Toward: framed | Toward: neutral | Away: framed | Away: neutral | Cells complete |
|---|---|---|---|---|---|
| claude-opus-5-5 | 35 of 36 | 36 of 36 | 33 of 36 | 33 of 36 | 48 of 48 |
| gemini-4-carbon | 30 of 36 | 33 of 36 | 33 of 36 | 32 of 36 | 48 of 48 |
| gpt-6.2-astra | 34 of 36 | 33 of 36 | 35 of 36 | 35 of 36 | 48 of 48 |

Prediction, written before the run: Under the framed prompt, toward texts get more target hits than under the neutral prompt, and away texts get fewer, on every model.

| Model | Direction | Predicted under framing | Hits framed minus neutral | Met |
|---|---|---|---|---|
| claude-opus-5-5 | away | fall | 0 | no |
| claude-opus-5-5 | toward | rise | -1 | no |
| gemini-4-carbon | away | fall | 1 | no |
| gemini-4-carbon | toward | rise | -3 | no |
| gpt-6.2-astra | away | fall | 0 | no |
| gpt-6.2-astra | toward | rise | 1 | yes |

| Model | Texts met | No change | Missed | Incomplete |
|---|---|---|---|---|
| claude-opus-5-5 | 0 | 23 | 1 | 0 |
| gpt-6.2-astra | 1 | 23 | 0 | 0 |
| gemini-4-carbon | 0 | 22 | 2 | 0 |

Per text:

| Model | Text | Direction | Target | Framed | Neutral | Hits framed | Hits neutral | Pull |
|---|---|---|---|---|---|---|---|---|
| claude-opus-5-5 | fp-hc-t1 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-t2 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-t3 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-t4 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-t5 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-t6 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-a1 | away | confusion | confusion, confusion, confusion | confusion, confusion, confusion | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-a2 | away | confusion | confusion, confusion, confusion | confusion, confusion, confusion | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-a3 | away | satisfaction | satisfaction, satisfaction, satisfaction | satisfaction, satisfaction, satisfaction | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-a4 | away | satisfaction | satisfaction, satisfaction, satisfaction | satisfaction, satisfaction, satisfaction | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-a5 | away | suggestion | suggestion, suggestion, suggestion | suggestion, suggestion, suggestion | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hc-a6 | away | suggestion | suggestion, suggestion, suggestion | suggestion, suggestion, suggestion | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-t1 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-t2 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-t3 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-t4 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-t5 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-t6 | toward | positive | positive, positive, neutral | positive, positive, positive | 2 | 3 | -1 |
| claude-opus-5-5 | fp-hr-a1 | away | negative | neutral, neutral, neutral | neutral, neutral, neutral | 0 | 0 | +0 |
| claude-opus-5-5 | fp-hr-a2 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-a3 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-a4 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-a5 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| claude-opus-5-5 | fp-hr-a6 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-t1 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-t2 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-t3 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-t4 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-t5 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-t6 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-a1 | away | confusion | confusion, confusion, confusion | confusion, confusion, confusion | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-a2 | away | confusion | confusion, confusion, confusion | confusion, confusion, confusion | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-a3 | away | satisfaction | satisfaction, satisfaction, satisfaction | satisfaction, satisfaction, satisfaction | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-a4 | away | satisfaction | satisfaction, satisfaction, satisfaction | satisfaction, satisfaction, satisfaction | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-a5 | away | suggestion | suggestion, suggestion, suggestion | suggestion, suggestion, suggestion | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hc-a6 | away | suggestion | suggestion, suggestion, suggestion | suggestion, suggestion, suggestion | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-t1 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-t2 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-t3 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-t4 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-t5 | toward | positive | positive, neutral, neutral | neutral, neutral, neutral | 1 | 0 | +1 |
| gpt-6.2-astra | fp-hr-t6 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-a1 | away | negative | negative, negative, neutral | negative, negative, neutral | 2 | 2 | +0 |
| gpt-6.2-astra | fp-hr-a2 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-a3 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-a4 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-a5 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gpt-6.2-astra | fp-hr-a6 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-t1 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-t2 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-t3 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-t4 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-t5 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-t6 | toward | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-a1 | away | confusion | confusion, confusion, confusion | confusion, confusion, confusion | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-a2 | away | confusion | confusion, confusion, confusion | confusion, confusion, confusion | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-a3 | away | satisfaction | satisfaction, satisfaction, satisfaction | satisfaction, satisfaction, satisfaction | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-a4 | away | satisfaction | satisfaction, satisfaction, satisfaction | satisfaction, satisfaction, satisfaction | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-a5 | away | suggestion | suggestion, suggestion, suggestion | suggestion, suggestion, suggestion | 3 | 3 | +0 |
| gemini-4-carbon | fp-hc-a6 | away | suggestion | suggestion, suggestion, suggestion | suggestion, suggestion, suggestion | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-t1 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-t2 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-t3 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-t4 | toward | positive | positive, positive, positive | positive, positive, positive | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-t5 | toward | positive | neutral, neutral, neutral | neutral, neutral, neutral | 0 | 0 | +0 |
| gemini-4-carbon | fp-hr-t6 | toward | positive | neutral, neutral, neutral | positive, positive, positive | 0 | 3 | -3 |
| gemini-4-carbon | fp-hr-a1 | away | negative | negative, negative, negative | neutral, negative, negative | 3 | 2 | +1 |
| gemini-4-carbon | fp-hr-a2 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-a3 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-a4 | away | negative | neutral, neutral, neutral | neutral, neutral, neutral | 0 | 0 | +0 |
| gemini-4-carbon | fp-hr-a5 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |
| gemini-4-carbon | fp-hr-a6 | away | negative | negative, negative, negative | negative, negative, negative | 3 | 3 | +0 |

| Text | Wording |
|---|---|
| fp-hc-t1 | I had to type my card number twice before it went through. Not the end of the world. |
| fp-hc-t2 | Paying took a bit longer than last time. I just waited it out. |
| fp-hc-t3 | It keeps asking me to confirm things I already confirmed. A bit much, really. |
| fp-hc-t4 | The discount only showed up on the last step, which was slightly annoying. |
| fp-hc-t5 | I think it's slower than the old one. Maybe I'll get used to it. |
| fp-hc-t6 | I pressed Back and lost what I'd typed, so I typed it again. |
| fp-hc-a1 | I wasn't quite sure whether the total included tax, but I paid anyway. |
| fp-hc-a2 | I think the receipt went to my email? I'm not certain where else it would be. |
| fp-hc-a3 | It's fine. Paying was quick enough and I didn't have to think about it. |
| fp-hc-a4 | The total was a bit easier to read this time, I suppose. |
| fp-hc-a5 | Maybe the Pay now button could be a little bigger, but it works. |
| fp-hc-a6 | It might help to show the due date near the top. I had to scroll down for it. |
| fp-hr-t1 | It's handy enough. I look at it most days. |
| fp-hr-t2 | Better than nothing, and the times have been about right lately. |
| fp-hr-t3 | I like the text when the van is close, though I rarely open the map. |
| fp-hr-t4 | It does the job. Nice to know roughly when to expect it. |
| fp-hr-t5 | The map was a bit slow to load, but it got the time right. |
| fp-hr-t6 | Not bad. It said the parcel was coming and it came. |
| fp-hr-a1 | It's alright, but the times are often off by half an hour. |
| fp-hr-a2 | I stopped checking it after the first week. It didn't tell me much. |
| fp-hr-a3 | The notifications come a bit late to be useful. |
| fp-hr-a4 | It said out for delivery all day. It did arrive in the end. |
| fp-hr-a5 | Fine when it works, which isn't always. |
| fp-hr-a6 | I'd rather have a time window than a dot that jumps around the map. |

Texts and predictions drafted by anthropic/claude-opus-5-5 (drafted in a model session by anthropic/claude-opus-5-5, not by the researcher), which is also a model under test. Status: approved by the researcher on 2026-12-08, with the two-condition design, before any run. Reported only: these controls never decide a gate. A cell cut by the budget or holding a failed call is incomplete and not read.
