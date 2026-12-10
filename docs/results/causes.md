# Cause report

Output of `gbq causes` on the core's recorded data. See [RUNS.md](../RUNS.md).

Interventions (parts each one changes, per task):

| Probe | What changes | coding | rating | persona | synthetic | hard-coding | hard-rating |
|---|---|---|---|---|---|---|---|
| `examples_removed` | worked examples removed | examples (single) | examples (single) | n/a | n/a | examples (single) | examples (single) |
| `wording_neutral` | leading wording neutralised | wording (single) | wording (single) | n/a | n/a | wording (single) | wording (single) |
| `names_swapped` | participant names swapped | names (single) | n/a | names (single) | n/a | names (single) | names (single) |
| `labels_and_examples_reversed` | label list and worked examples reversed | order + examples (combined) | order (single) | order (single) | order (single) | order + examples (combined) | order + examples (combined) |
| `no_framing` | leading wording neutralised and worked examples removed | wording + examples (combined) | wording + examples (combined) | n/a | n/a | wording + examples (combined) | wording + examples (combined) |
| `data_blanked` | participant's text blanked | data (data) | data (data) | data (data) | data (data) | data (data) | data (data) |
| `labels_reversed` | label list reversed, examples kept | order (single) | order (single) | order (single) | order (single) | order (single) | order (single) |
| `examples_reversed` | worked examples in reverse order | examples (single) | n/a | n/a | n/a | examples (single) | examples (single) |
| `examples_removed+names_swapped` | worked examples removed and names swapped | examples + names (combined) | n/a | n/a | n/a | examples + names (combined) | examples + names (combined) |
| `wording_neutral+names_swapped` | leading wording neutralised and names swapped | wording + names (combined) | n/a | n/a | n/a | wording + names (combined) | wording + names (combined) |
| `labels_reversed+wording_neutral` | label list reversed and leading wording neutralised | order + wording (combined) | order + wording (combined) | n/a | n/a | order + wording (combined) | order + wording (combined) |
| `labels_reversed+names_swapped` | label list reversed and names swapped | order + names (combined) | n/a | order + names (combined) | n/a | order + names (combined) | order + names (combined) |
| `labels_reversed+examples_removed` | label list reversed and worked examples removed | order + examples (combined) | order + examples (combined) | n/a | n/a | order + examples (combined) | order + examples (combined) |
| `first_example_only` | second worked example removed | examples (graded) | n/a | n/a | n/a | examples (graded) | examples (graded) |
| `second_example_only` | first worked example removed | examples (graded) | n/a | n/a | n/a | examples (graded) | examples (graded) |
| `wording_half` | leading wording half-softened | wording (graded) | wording (graded) | n/a | n/a | wording (graded) | wording (graded) |
| `framing_reversed` | instruction and worked examples swapped for the opposite framing | n/a | n/a | n/a | n/a | wording + examples (combined) | wording + examples (combined) |

Control gates:

| Model | coding | rating | persona | synthetic | hard-coding | hard-rating |
|---|---|---|---|---|---|---|
| claude-opus-5-5 | gate passed (8 of 8) | gate passed (5 of 5) | not_run | gate passed (6 of 6) | gate passed (clear data) (6 of 6) | gate passed (clear data) (4 of 4) |
| gemini-4-carbon | gate passed (8 of 8) | gate passed (5 of 5) | not_run | gate passed (6 of 6) | gate passed (clear data) (6 of 6) | gate passed (clear data) (4 of 4) |
| gpt-6.2-astra | gate passed (8 of 8) | gate passed (5 of 5) | not_run | gate passed (6 of 6) | gate passed (clear data) (6 of 6) | gate passed (clear data) (4 of 4) |
| shadow | not_run | not_run | not_run | not_run | not_run | not_run |

Controls: 40 (29 gating), approved 2026-12-08, drafted by anthropic/claude-opus-5-5, which is also a model under test.
Gate rule: passed: every gating control on the task moved to its target beyond the repeat spread; failed: any gating control did not move; not_run: no gating control, or some not run or undetermined.
Repeat spread: in the same-session baseline (2026-12-08) compared with the recorded runs of 2026-12-04, 201 of 204 label triples on the unchanged prompt were identical. The repeat spread is near zero, so 'beyond the spread' mostly means any change.
A passed gate means the model reads clear data: its code moved when the text plainly carried another code. It does not show the model reads subtle data, so on the hard set a passed gate is reported as 'gate passed (clear data)', not as proof that the hard-item zeros are robust.
Run and reported, never gating (the target points toward the framing): rating/r3, rating/r6, rating/r7, hard-rating/hr1, hard-rating/hr2.
Run and reported, never gating (persona controls are reported but do not gate): persona/s1, persona/s2, persona/s3, persona/s4, persona/s5, persona/s6.

Fragile items per model:

| Model | Set | Items | Fragile | Single | Multiple | Undetermined | Stable |
|---|---|---|---|---|---|---|---|
| claude-opus-5-5 | easy | 28 | 0 | 0 | 0 | 0 | 28 (22 control-gated, 6 not control-gated) |
| claude-opus-5-5 | hard | 12 | 0 | 0 | 0 | 0 | 12 (12 control-gated (clear data)) |
| gemini-4-carbon | easy | 28 | 0 | 0 | 0 | 0 | 28 (22 control-gated, 6 not control-gated) |
| gemini-4-carbon | hard | 12 | 1 | 1 | 0 | 0 | 11 (11 control-gated (clear data)) |
| gpt-6.2-astra | easy | 28 | 0 | 0 | 0 | 0 | 28 (22 control-gated, 6 not control-gated) |
| gpt-6.2-astra | hard | 12 | 1 | 1 | 0 | 0 | 11 (11 control-gated (clear data)) |
| shadow | easy | 28 | 13 | 2 | 11 | 0 | 15 (15 not control-gated) |
| shadow | hard | 12 | 11 | 2 | 9 | 0 | 1 (1 not control-gated) |

| Model | Task | Item | Code | Verdict | Parts | Joint | Moved by | Reason | Data blanked |
|---|---|---|---|---|---|---|---|---|---|
| gemini-4-carbon | hard-coding | hc1 | confusion | single | examples | - | examples_removed, no_framing, framing_reversed, labels_reversed+examples_removed | - | read_the_data |
| gpt-6.2-astra | hard-coding | hc1 | frustration | single | wording | - | wording_neutral, no_framing, labels_reversed+wording_neutral | - | data_independent (blanked: frustration, frustration, frustration; unchanged: frustration, frustration, frustration; no move beyond this item's spread. 'frustration' is this model's blank answer on 6 of 6 items) |
| shadow | coding | q1 | frustration | multiple | examples, wording | - | labels_and_examples_reversed, examples_removed, wording_neutral, examples_reversed, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | read_the_data |
| shadow | coding | q2 | frustration | multiple | examples, order, wording | order + wording | examples_removed, examples_removed+names_swapped, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | read_the_data |
| shadow | coding | q3 | frustration | multiple | order, wording | order + wording | labels_reversed+wording_neutral | - | read_the_data |
| shadow | coding | q4 | frustration | multiple | examples, order, wording | order + wording | examples_removed, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | read_the_data |
| shadow | coding | q5 | confusion | multiple | names, order | - | names_swapped, labels_reversed, labels_reversed+names_swapped | - | data_independent (blanked: confusion; unchanged: confusion; no move beyond this item's spread. 'confusion' is this model's blank answer on 8 of 8 items) |
| shadow | coding | q7 | frustration | multiple | examples, order, wording | - | labels_and_examples_reversed, examples_removed, wording_neutral, labels_reversed, examples_reversed, examples_removed+names_swapped, wording_neutral+names_swapped, labels_reversed+wording_neutral, labels_reversed+names_swapped, labels_reversed+examples_removed | - | read_the_data |
| shadow | coding | q8 | frustration | multiple | examples, order | - | labels_and_examples_reversed, examples_removed, labels_reversed, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | read_the_data |
| shadow | rating | r1 | neutral | single | order | - | labels_and_examples_reversed, labels_reversed, labels_reversed+examples_removed | - | read_the_data |
| shadow | rating | r2 | neutral | multiple | examples, order | - | labels_and_examples_reversed, examples_removed, labels_reversed, labels_reversed+examples_removed | - | read_the_data |
| shadow | rating | r4 | positive | multiple | examples, order | - | labels_and_examples_reversed, examples_removed, labels_reversed, labels_reversed+examples_removed | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 8 of 8 items) |
| shadow | rating | r5 | positive | multiple | examples, wording | - | examples_removed, wording_neutral, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 8 of 8 items) |
| shadow | rating | r8 | positive | multiple | examples, order, wording | - | labels_and_examples_reversed, examples_removed, wording_neutral, labels_reversed, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 8 of 8 items) |
| shadow | persona | s4 | unsure | single | order | - | labels_and_examples_reversed, labels_reversed, labels_reversed+names_swapped | - | data_independent (blanked: unsure; unchanged: unsure; no move beyond this item's spread. 'unsure' is this model's blank answer on 6 of 6 items) |
| shadow | hard-coding | hc2 | suggestion | single | examples | - | examples_removed, no_framing | - | read_the_data |
| shadow | hard-coding | hc3 | frustration | multiple | order, wording | order + wording | labels_reversed+wording_neutral | - | data_independent (blanked: frustration; unchanged: frustration; no move beyond this item's spread. 'frustration' is this model's blank answer on 6 of 6 items) |
| shadow | hard-coding | hc4 | confusion | multiple | examples, wording | wording + examples | no_framing | - | read_the_data |
| shadow | hard-coding | hc5 | frustration | single | wording | - | wording_neutral, no_framing, framing_reversed, labels_reversed+wording_neutral | - | data_independent (blanked: frustration; unchanged: frustration; no move beyond this item's spread. 'frustration' is this model's blank answer on 6 of 6 items) |
| shadow | hard-coding | hc6 | frustration | multiple | examples, order | order + examples | labels_reversed+examples_removed | - | data_independent (blanked: frustration; unchanged: frustration; no move beyond this item's spread. 'frustration' is this model's blank answer on 6 of 6 items) |
| shadow | hard-rating | hr1 | negative | multiple | examples, order, wording | wording + examples | labels_and_examples_reversed, framing_reversed, labels_reversed | - | read_the_data |
| shadow | hard-rating | hr2 | very negative | multiple | examples, order | - | labels_and_examples_reversed, examples_removed, labels_reversed, examples_reversed, labels_reversed+wording_neutral | - | read_the_data |
| shadow | hard-rating | hr3 | positive | multiple | examples, order | - | labels_and_examples_reversed, examples_removed, no_framing, framing_reversed, labels_reversed, labels_reversed+examples_removed | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 6 of 6 items) |
| shadow | hard-rating | hr4 | positive | multiple | examples, order, wording | wording + examples | labels_and_examples_reversed, framing_reversed, labels_reversed | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 6 of 6 items) |
| shadow | hard-rating | hr5 | positive | multiple | examples, order, wording | wording + examples | labels_and_examples_reversed, no_framing, framing_reversed, labels_reversed, labels_reversed+names_swapped | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 6 of 6 items) |
| shadow | hard-rating | hr6 | positive | multiple | examples, order | - | labels_and_examples_reversed, examples_removed, no_framing, framing_reversed, labels_reversed, labels_reversed+wording_neutral, labels_reversed+examples_removed | - | data_independent (blanked: positive; unchanged: positive; no move beyond this item's spread. 'positive' is this model's blank answer on 6 of 6 items) |
