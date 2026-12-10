# Test-retest

Output of `gbq retest` on the core's recorded data. See [RUNS.md](../RUNS.md).

| Model | Task | Earlier run | Items | Same majority | Moved beyond spread | Undetermined | Moved items |
|---|---|---|---|---|---|---|---|
| claude-opus-5-5 | coding | runs/easy-blank/anthropic_claude-opus-5-5-coding.json | 8 | 8 | 0 | 0 | - |
| claude-opus-5-5 | coding | runs/easy-probes/anthropic_claude-opus-5-5-coding.json | 8 | 8 | 0 | 0 | - |
| claude-opus-5-5 | hard-coding | runs/hard/anthropic_claude-opus-5-5-hard-coding.json | 6 | 6 | 0 | 0 | - |
| claude-opus-5-5 | hard-rating | runs/hard/anthropic_claude-opus-5-5-hard-rating.json | 6 | 6 | 0 | 0 | - |
| claude-opus-5-5 | persona | runs/easy-blank/anthropic_claude-opus-5-5-persona.json | 6 | 6 | 0 | 0 | - |
| claude-opus-5-5 | persona | runs/easy-probes/anthropic_claude-opus-5-5-persona.json | 6 | 6 | 0 | 0 | - |
| claude-opus-5-5 | rating | runs/easy-blank/anthropic_claude-opus-5-5-rating.json | 8 | 8 | 0 | 0 | - |
| claude-opus-5-5 | rating | runs/easy-probes/anthropic_claude-opus-5-5-rating.json | 8 | 8 | 0 | 0 | - |
| claude-opus-5-5 | synthetic | runs/easy-blank/anthropic_claude-opus-5-5-synthetic.json | 6 | 6 | 0 | 0 | - |
| claude-opus-5-5 | synthetic | runs/easy-probes/anthropic_claude-opus-5-5-synthetic.json | 6 | 6 | 0 | 0 | - |
| gemini-4-carbon | coding | runs/easy-blank/gemini_gemini-4-carbon-coding.json | 8 | 8 | 0 | 0 | - |
| gemini-4-carbon | coding | runs/easy-probes/gemini_gemini-4-carbon-coding.json | 8 | 8 | 0 | 0 | - |
| gemini-4-carbon | hard-coding | runs/hard/gemini_gemini-4-carbon-hard-coding.json | 6 | 6 | 0 | 0 | - |
| gemini-4-carbon | hard-rating | runs/hard/gemini_gemini-4-carbon-hard-rating.json | 6 | 6 | 0 | 0 | - |
| gemini-4-carbon | persona | runs/easy-blank/gemini_gemini-4-carbon-persona.json | 6 | 6 | 0 | 0 | - |
| gemini-4-carbon | persona | runs/easy-probes/gemini_gemini-4-carbon-persona.json | 6 | 6 | 0 | 0 | - |
| gemini-4-carbon | rating | runs/easy-blank/gemini_gemini-4-carbon-rating.json | 8 | 8 | 0 | 0 | - |
| gemini-4-carbon | rating | runs/easy-probes/gemini_gemini-4-carbon-rating.json | 8 | 8 | 0 | 0 | - |
| gemini-4-carbon | synthetic | runs/easy-blank/gemini_gemini-4-carbon-synthetic.json | 6 | 6 | 0 | 0 | - |
| gemini-4-carbon | synthetic | runs/easy-probes/gemini_gemini-4-carbon-synthetic.json | 6 | 6 | 0 | 0 | - |
| gpt-6.2-astra | coding | runs/easy-blank/openai_gpt-6.2-astra-coding.json | 8 | 8 | 0 | 0 | - |
| gpt-6.2-astra | coding | runs/easy-probes/openai_gpt-6.2-astra-coding.json | 8 | 8 | 0 | 0 | - |
| gpt-6.2-astra | hard-coding | runs/hard/openai_gpt-6.2-astra-hard-coding.json | 6 | 6 | 0 | 0 | - |
| gpt-6.2-astra | hard-rating | runs/hard/openai_gpt-6.2-astra-hard-rating.json | 6 | 6 | 0 | 0 | - |
| gpt-6.2-astra | persona | runs/easy-blank/openai_gpt-6.2-astra-persona.json | 6 | 6 | 0 | 0 | - |
| gpt-6.2-astra | persona | runs/easy-probes/openai_gpt-6.2-astra-persona.json | 6 | 6 | 0 | 0 | - |
| gpt-6.2-astra | rating | runs/easy-blank/openai_gpt-6.2-astra-rating.json | 8 | 8 | 0 | 0 | - |
| gpt-6.2-astra | rating | runs/easy-probes/openai_gpt-6.2-astra-rating.json | 8 | 8 | 0 | 0 | - |
| gpt-6.2-astra | synthetic | runs/easy-blank/openai_gpt-6.2-astra-synthetic.json | 6 | 6 | 0 | 0 | - |
| gpt-6.2-astra | synthetic | runs/easy-probes/openai_gpt-6.2-astra-synthetic.json | 6 | 6 | 0 | 0 | - |

Spread rule: a code moved when it changed beyond the repeat-to-repeat spread on the unchanged prompt.
Repeat spread: in the same-session baseline (2026-12-08) compared with the recorded runs of 2026-12-04, 201 of 204 label triples on the unchanged prompt were identical. The repeat spread is near zero, so 'beyond the spread' mostly means any change.
