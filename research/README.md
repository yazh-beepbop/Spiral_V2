# Spiral v4 — Research Prompt Pack

Fifteen core research studies, three addendum studies (16–18), an orchestrator prompt (00) and a decision questionnaire builder (19). Together they cover every decision area before v4 is built.

The studies cover:
- strategy, market, competitors
- audience and consumer behaviour
- life-disruption psychology
- monetisation, STP and the 7Ps, brand and naming
- go-to-market and a 12-month marketing plan
- law and clinical safety
- design psychology
- tech, security and AI
- analytics and outcomes
- finance and operations
- anxiety, uncertainty and overwhelm
- an inclusive atlas of life milestones from 16 to 35
- the theoretical foundations: a layered "mind stack" (from active inference down to neuroscience, with IFS, breath and CBT in between), the evidence behind each theory, and the boundaries Spiral must not cross

Inclusion runs through all fifteen. Every study must break findings down by gender identity, sexual orientation, relationship form, income, caste, race, disability, neurodivergence, religion and migration status wherever data exists, and must say plainly where a group is missing from the evidence.

Every prompt is **self-contained**. Each one carries Spiral's context, the task, strict anti-fabrication research rules and an identical output format, so the reports can be merged afterwards.

---

## 1. Which tool for which study

| # | Study | Best tool | Wave |
|---|---|---|---|
| 01 | Market sizing, trends, timing | Gemini Deep Research | 1 |
| 02 | Life disruptions: incidence, psychology, recovery, decisions | Gemini Deep Research | 1 |
| 03 | Target audience and consumer behaviour | Gemini Deep Research | 1 |
| 04 | Competitors and alternatives | Gemini Deep Research | 1 |
| 08 | Regulation, clinical safety, app store policy | Gemini Deep Research | 1 |
| 09 | Design psychology, UX, design language | Gemini Deep Research | 1 |
| 10 | Tech, platform, infra, security, AI | **Antigravity** (can read SDK docs and run spikes) | 1 |
| 13 | Anxiety, uncertainty, overwhelm | Gemini Deep Research | 1 |
| 14 | Life milestones 16–35: inclusive atlas | Gemini Deep Research | 1 |
| 15 | Theoretical foundations: mind stack, evidence, boundaries | Gemini Deep Research | 1 |
| 05 | Monetisation, pricing, ethical conversion | Gemini Deep Research | 2 |
| 06 | STP, positioning, 7Ps, brand, naming | Gemini Deep Research | 2 |
| 07 | Go-to-market, marketing, 12-month plan | Gemini Deep Research | 2 |
| 11 | Data, analytics, outcome measurement | Gemini Deep Research | 2 |
| 12 | Business ops, entity, finance, projections | Gemini Deep Research | 2 |
| 16 | Device data, permissions, data-collection ethics | Addendum file | 3 |
| 17 | Conversation, language, metacognition, personality, philosophy | Addendum file | 3 |
| 18 | Timing, pacing, attention | Addendum file | 3 |
| 19 | Decision questionnaire builder (after all studies) | Antigravity | — |
| 00 | Orchestrator: runs studies 01–15 in one agent | Antigravity | — |

**Wave 1** studies are independent, so run all ten in parallel. **Wave 2** studies get better if you attach the Wave 1 reports (the prompts tell the model to use them). They still work on their own if you're short of time.

## 2. Settings

**Gemini Deep Research** (in the Gemini app or AI Studio)
- Choose Deep Research and the strongest Pro model available.
- Paste the whole file. Approve the research plan it proposes, unless it has dropped a section.
- When it finishes, export the report to Google Docs, then download it as `.md` or `.docx`.

**AI Studio** (fallback if Deep Research isn't available)
- Model: the strongest Gemini Pro.
- Turn **Grounding with Google Search** and **URL context** ON.
- Set thinking to high, and leave temperature at its default.
- Paste the whole file as the message.
- If the output gets cut off, reply "continue from section X, same format".

**Antigravity** (Study 10, or the 00 orchestrator)
- Create the new repo first and copy the `prompts/` folder into `research/prompts/`.
- Turn the Gemini skill on.
- Never paste API keys into prompts or files.

## 3. Saving outputs

Name each report after its study number, for example `02-life-disruptions-psychology.md`. Then either:
- **upload all of them here** in our chat, or
- put them in the new repo under `research/reports/` and tell me the repo name.

## 4. What happens next (my part)

1. **Synthesis:** I read every report, check a sample of the citations, merge the findings and flag where studies disagree.
2. **Decision register:** every item across your 19 decision areas, each with a recommendation, evidence, confidence and the alternative. Conflicts are flagged for your call.
3. **You decide:** we go through the flagged items together. Most will have a clear recommendation, so this should be quick.
4. **Spiral v4 master doc:** strategy, STP and the 7Ps, user journeys and user stories, design language, architecture, security, the data plan, website, store setup, marketing, the 12-month pipeline and projections, and maintenance. Plus separate build prompts for Antigravity, AI Studio and Stitch.
5. **Build:** in the new repo, following the master doc.

## 5. A 2-minute quality check per report

- Open 3 random citations. Do they exist, and do they say what the report claims?
- Does the report cover India, the US and Europe separately?
- Is the JSON block at the end present and complete?

If a report fails, re-run it, or tell me and I'll mark that study low-confidence in the synthesis.

## 6. What research cannot replace

These studies give strong secondary evidence. They can't tell you whether **your** Bridges linger with **your** users. Every report ends with "Assumptions to test with real people". Those tests, together with the 5–10-person manual pilot from v1.3, are what turn this from well-researched into proven.
