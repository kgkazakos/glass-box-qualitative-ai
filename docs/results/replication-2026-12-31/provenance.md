# Provenance of the runs of 2026-12-31

Each pre-run file was committed before the first model call that used it, and has not been changed since. Commits are in the private core repository; the copies beside this page are byte for byte the committed files, and their sha256 can be checked against the table. Times are Melbourne time (UTC+11).

## Pre-run files

| File | sha256 | Commit | Committed | First model call after it |
|---|---|---|---|---|
| [set2-gpt-6.3-astra.txt](set2-gpt-6.3-astra.txt) | `09605d18c24a205b3255764e88ffddf5b74437901996391a55fbc5ab83c5669f` | `4d827b7631b7c0d072555d77e5c38ca2d99cb9e0` | 2026-12-31T13:49:30+11:00 | 2026-12-31T13:58:05+11:00 |
| [set3-researcher.txt](set3-researcher.txt) | `597ed0476b37b1c2141c8665f3bd701c4004ec5174ba1f24dc449ab3d47f2724` | `4d827b7631b7c0d072555d77e5c38ca2d99cb9e0` | 2026-12-31T13:49:30+11:00 | 2026-12-31T13:58:05+11:00 |
| [addendum-part-d.txt](addendum-part-d.txt) | `50e5d040b1f12579eae94e78c0998f209b8435f055a6dc86661c41e642632d8c` | `06d5690b2642c98d994252b43ee19f485a6e14fa` | 2026-12-31T13:57:44+11:00 | 2026-12-31T13:58:05+11:00 |
| [blank-rerun-readings.txt](blank-rerun-readings.txt) | `104879af3ee40c2660c6a48508f3672c7adc292971bfa129d2b6004aa0927418` | `443acc70d96507773992b2fd9f0429e0453fee12` | 2026-12-31T14:20:36+11:00 | 2026-12-31T14:21:35+11:00 |

The first three files govern the three-set replication, whose first call was the first call of the day. The fourth governs the blank-text rerun.

## Run files

Every raw reply, the usage per call, the cost and the prompts as sent are kept in one file per model and part. Each file is pinned by sha256 in the run manifest, and the report command refuses a file whose hash differs.

| Run | Commit | Committed | Files | Calls | Failed | Cost (USD) |
|---|---|---|---|---|---|---|
| Three-set replication | `68ba0574486a56ef4432205af5f1f7a5bbd9ff5c` | 2026-12-31T14:14:14+11:00 | 4 | 1560 | 0 | 7.55 |
| Blank-text rerun | `7dc8fdb20345248773c21149d1228599d793e0d5` | 2026-12-31T14:24:57+11:00 | 8 | 264 | 0 | 1.13 |
| Total for the day |  |  | 12 | 1824 | 0 | 8.68 |

## Post-run files

Written after the runs. It changes no quote, forecast, rule, control text or result.

| File | sha256 | Written | What it corrects |
|---|---|---|---|
| [correction.md](correction.md) | `f3b9e2593bfb1a920a572b3433fc586920f97b16261e6ce58d70d46a86fbd63e` | 2026-12-31, after the runs | The header of `set2-gpt-6.3-astra.txt` credits the four control texts to GPT-6.3 Astra. The researcher wrote them. The Set 2 file is left as committed. |

## Models

`anthropic/claude-opus-5-5`, `gemini/gemini-4-carbon`, `openai/gpt-6.2-astra` and `openai/gpt-6.3-astra`, each at reasoning effort medium.

## Recomputing

[replication.md](replication.md) and [blank-rerun.md](blank-rerun.md) are written by one command of the core, which reads the pinned run files and the December record and calls no model.
