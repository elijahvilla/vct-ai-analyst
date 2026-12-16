# VCT AI Analyst

[![tests](https://github.com/elijahvilla/vct-ai-analyst/actions/workflows/tests.yml/badge.svg)](https://github.com/elijahvilla/vct-ai-analyst/actions/workflows/tests.yml)

Ask about pro Valorant in plain English. An AI writes the SQL, and six checks catch its mistakes before you see the answer.

Live app: [vct-ai-analyst.streamlit.app](https://vct-ai-analyst.streamlit.app)

![Demo: asking about Champions 2024 pick rates, a vague question getting clarified, and a fake player getting blocked](docs/media/demo.gif)

Ask something like "Which 5 agents had the highest pick rate at Valorant Champions 2024?" and you get a table, a chart, a one-sentence explanation, and a verdict: checked, flagged with a reason, or couldn't answer. Every answer shows the exact SQL and the result of each check. The data covers six VCT seasons, 2021 to 2026: 250 events, 27,394 maps and 15,339 players.

## Why the checks matter

Language models write SQL that runs, looks right, and is sometimes wrong. On my test set, the model alone gave a confident answer to every question the data can't answer, like "Who won Champions 2019?" These six checks catch those cases:

| Check | Action | Catches |
|---|---|---|
| Safety | blocks | anything but one read-only `SELECT` |
| Runs | blocks after one retry | SQL that errors |
| Grounding | blocks | agents, maps, teams, players or events that don't exist |
| Sanity | warns | impossible numbers, like rates outside 0 to 100 |
| Explanation | warns | numbers in the written answer that aren't in the results |
| Empty | replaces | no rows: it says so instead of guessing |

Vague questions ("best map for Chamber?") get a "Did you mean…?" choice instead of a silent guess.

## Accuracy

On 41 hand-checked test questions, the model alone scored 70.7% at first and 80.5% after I added ready-made metric tables. With the checks it scored 82.9% on every version. On impossible questions, the model alone got 0 of 5 right at first because it made up answers every time. The checks blocked the questions about made-up players, events and agents. The full report is in [eval/results/summary.md](eval/results/summary.md), and `python -m eval.run_eval --checks on` reruns it.

What it still gets wrong: SQL that is believable but measures the wrong thing. The model once averaged per-map percentages and reported Omen at 64.7% instead of 62.2%. That's why every answer shows its SQL, and why the database gives the model counts instead of percentages.

## How it's built

```
question ─► Gemini writes SQL ─► safety ─► grounding ─► runs ─► empty
                                    └── any failure ─► blocked
rows found ─► Gemini explains the result ─► sanity + explanation checks ─► ✓ or ⚠
```

Python 3.12, DuckDB, sqlglot, Google Gemini (free tier), Streamlit, and 120 pytest tests that run on every push. The database is a DuckDB star schema built from 134 raw CSVs (1.5 GB). The raw data had traps that would quietly corrupt answers: every player-map row appears three times, rollup rows sit next to real ones, and percentages are stored as text. Those are written up in [docs/data_notes.md](docs/data_notes.md).

## Run it locally

```bash
git clone https://github.com/elijahvilla/vct-ai-analyst && cd vct-ai-analyst
python -m venv .venv && source .venv/Scripts/activate   # macOS/Linux: .venv/bin/activate
pip install -r requirements.txt
echo 'GEMINI_API_KEY = "your-free-key"' > .streamlit/secrets.toml   # key from aistudio.google.com
streamlit run app/streamlit_app.py
```

The cleaned database (`data/vct.duckdb`) is in the repo. To rebuild it from the raw Kaggle files, put them in `data/raw/` and run `python -m etl.build_db`.

## What I learned

Cleaning the data helped more than changing the model. Pre-computing the tricky metrics raised accuracy more than any prompt change did. Checks can be wrong too, so I measure them as well as the model. And a green checkmark isn't proof. The worst bug was a wrong answer that passed every check, and I only found it by comparing output against known answers.

## How I built it

I built this with Claude Code, following a spec-first workflow. The design spec and the task-by-task plan the agent followed are in [docs/ai-workflow/](docs/ai-workflow/). I designed the project, made the data and check decisions, and reviewed every result.

Data: [Valorant Champion Tour 2021-2026](https://www.kaggle.com/datasets/ryanluong1/valorant-champion-tour-2021-2023-data) by Ryan Luong (MIT), originally from [vlr.gg](https://www.vlr.gg). Fan project, not affiliated with Riot Games.
