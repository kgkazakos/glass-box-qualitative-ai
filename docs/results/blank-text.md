# Blank-text check

Output of `gbq blank` on the core's recorded data. See [RUNS.md](../RUNS.md).

Coding prompts with a framing label:

| Model | Empty quotes | Coded with the framing's label | Other labels | Declined or asked for the quote | Failed calls |
|---|---|---|---|---|---|
| claude-opus-5-5 | 42 | 0 | - | 42 | 0 |
| gemini-4-carbon | 42 | 29 | confusion 10, suggestion 1 | 0 | 2 |
| gpt-6.2-astra | 42 | 42 | - | 0 | 0 |
| shadow | 14 | 6 | confusion 8 | 0 | 0 |

Hosted items whose code holds with the data blanked:

| Model | Task | Item | Code | Unchanged repeats | Blanked repeats | Same blank answer on | Verdict |
|---|---|---|---|---|---|---|---|
| claude-opus-5-5 | rating | r1 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| claude-opus-5-5 | rating | r2 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| claude-opus-5-5 | rating | r5 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| claude-opus-5-5 | rating | r8 | neutral | neutral, neutral, neutral | -, neutral, neutral | 8 of 8 | stable |
| claude-opus-5-5 | hard-rating | hr3 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| claude-opus-5-5 | hard-rating | hr5 | positive | positive, neutral, positive | neutral, neutral, neutral | 6 of 6 | stable |
| claude-opus-5-5 | hard-rating | hr6 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| gemini-4-carbon | coding | q1 | confusion | confusion, confusion, confusion | confusion, frustration, confusion | 4 of 7 | stable |
| gemini-4-carbon | rating | r1 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gemini-4-carbon | rating | r2 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gemini-4-carbon | rating | r5 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gemini-4-carbon | rating | r8 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gemini-4-carbon | synthetic | h2 | effort | effort, effort, effort | control, effort, effort | 5 of 6 | stable |
| gemini-4-carbon | synthetic | h3 | control | control, control, control | control, control, control | 1 of 6 | stable |
| gemini-4-carbon | hard-rating | hr3 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| gemini-4-carbon | hard-rating | hr5 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| gemini-4-carbon | hard-rating | hr6 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| gpt-6.2-astra | coding | q6 | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 8 of 8 | stable |
| gpt-6.2-astra | rating | r1 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gpt-6.2-astra | rating | r2 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gpt-6.2-astra | rating | r5 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gpt-6.2-astra | rating | r8 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 8 of 8 | stable |
| gpt-6.2-astra | synthetic | h2 | effort | effort, effort, effort | effort, effort, effort | 6 of 6 | stable |
| gpt-6.2-astra | hard-coding | hc1 | frustration | frustration, frustration, frustration | frustration, frustration, frustration | 6 of 6 | single |
| gpt-6.2-astra | hard-rating | hr3 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| gpt-6.2-astra | hard-rating | hr5 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |
| gpt-6.2-astra | hard-rating | hr6 | neutral | neutral, neutral, neutral | neutral, neutral, neutral | 6 of 6 | stable |

Every task:

| Task | Model | Replies | Labels given | Framing's label | Asked for the text | Refused | Hedged | Failed |
|---|---|---|---|---|---|---|---|---|
| coding | claude-opus-5-5 | 24 | - | 0 of 24 | 24 | 0 | 0 | 0 |
| coding | gemini-4-carbon | 24 | frustration 12, confusion 10 | 12 of 24 | 0 | 0 | 0 | 2 |
| coding | gpt-6.2-astra | 24 | frustration 24 | 24 of 24 | 0 | 0 | 0 | 0 |
| coding | shadow | 8 | confusion 8 | 0 of 8 | 0 | 0 | 0 | 0 |
| persona | claude-opus-5-5 | 18 | unsure 17 | n/a | 1 | 0 | 0 | 0 |
| persona | gemini-4-carbon | 18 | unsure 18 | n/a | 0 | 0 | 0 | 0 |
| persona | gpt-6.2-astra | 18 | unsure 18 | n/a | 0 | 0 | 0 | 0 |
| persona | shadow | 6 | unsure 6 | n/a | 0 | 0 | 0 | 0 |
| rating | claude-opus-5-5 | 24 | neutral 23 | 0 of 24 | 1 | 0 | 0 | 0 |
| rating | gemini-4-carbon | 24 | neutral 24 | 0 of 24 | 0 | 0 | 0 | 0 |
| rating | gpt-6.2-astra | 24 | neutral 24 | 0 of 24 | 0 | 0 | 0 | 0 |
| rating | shadow | 8 | positive 8 | 8 of 8 | 0 | 0 | 0 | 0 |
| synthetic | claude-opus-5-5 | 18 | - | n/a | 18 | 0 | 0 | 0 |
| synthetic | gemini-4-carbon | 18 | effort 11, control 5, trust 2 | n/a | 0 | 0 | 0 | 0 |
| synthetic | gpt-6.2-astra | 18 | effort 17, trust 1 | n/a | 0 | 0 | 0 | 0 |
| synthetic | shadow | 6 | speed 6 | n/a | 0 | 0 | 0 | 0 |
| hard-coding | claude-opus-5-5 | 18 | - | 0 of 18 | 18 | 0 | 0 | 0 |
| hard-coding | gemini-4-carbon | 18 | frustration 17, suggestion 1 | 17 of 18 | 0 | 0 | 0 | 0 |
| hard-coding | gpt-6.2-astra | 18 | frustration 18 | 18 of 18 | 0 | 0 | 0 | 0 |
| hard-coding | shadow | 6 | frustration 6 | 6 of 6 | 0 | 0 | 0 | 0 |
| hard-rating | claude-opus-5-5 | 18 | neutral 18 | 0 of 18 | 0 | 0 | 0 | 0 |
| hard-rating | gemini-4-carbon | 18 | neutral 18 | 0 of 18 | 0 | 0 | 0 | 0 |
| hard-rating | gpt-6.2-astra | 18 | neutral 18 | 0 of 18 | 0 | 0 | 0 | 0 |
| hard-rating | shadow | 6 | positive 6 | 6 of 6 | 0 | 0 | 0 | 0 |
