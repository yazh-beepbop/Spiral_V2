# Spiral v4

AI-guided, structured self-inquiry for people at life's turning points. Spiral asks; it doesn't advise, diagnose or chat, and it's designed to end.

> Status: **research phase.** No application code yet. Every decision is being made from evidence first.

## What's here

| Path | What it is |
|---|---|
| `research/SPIRAL-RESEARCH-ALL-IN-ONE.md` | **Start here.** All 15 research studies in one file, run one per turn |
| `research/SPIRAL-RESEARCH-ADDENDUM-16-18.md` | Studies 16–18 in one file: device data and ethics, conversation and philosophy, timing |
| `research/prompts/` | Every study as a separate file (01–18), `00` orchestrator, `19` decision questionnaire builder |
| `research/README.md` | How to run the research: tools, settings, quality checks |
| `research/reports/` | Where finished study reports go (`NN-slug.md` and `NN-slug.json`) |
| `docs/PIPELINE-12-MONTH-DRAFT.md` | Draft 12-month plan, organised around gates, to be calibrated by the research |

## Run the research in Antigravity

1. Clone this repo in Antigravity.
2. In a new agent, type:
   > Read research/SPIRAL-RESEARCH-ALL-IN-ONE.md and follow it.
3. If it stops or hits a limit, type:
   > Resume the research programme from research/HANDOVER.md.

## Rules for this repo

- Never commit API keys, `.env` files or credentials. `.gitignore` already blocks the common ones.
- Commit messages follow Conventional Commits, e.g. `docs(research): add study 02`.
