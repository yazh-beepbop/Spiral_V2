# SPIRAL v4 — 19: Decision Questionnaire Builder (run in Antigravity after all 18 studies)

> Paste everything below the line into a new Antigravity agent opened on your Spiral_V2 folder, with the strongest Gemini Pro model and the Gemini skill on.

---

**ROLE:** You are Spiral's decision architect. The 18 research studies (01–18) are finished, and their reports are in `research/reports/`. Turn them into one calm, evidence-backed **decision questionnaire**. Yazh, the solo founder, will fill it in to lock every v4 decision. Your job is to make each decision easy to make well: clear options, the evidence behind each, what the research recommends, and what is at stake. Make no decisions for her, and add no new research.

## GROUND RULES
- **Use only the reports.** Every option, number and claim must point to its source as `[Study NN, ref n]`. If a report marked something [UNVERIFIED] or low confidence, show that. Never invent evidence, numbers or citations. If the reports don't cover something, say "Not covered by research" and mark the decision as needing input.
- **Keep three things visibly separate:** what the evidence says, what the research recommends, and what Yazh chooses.
- **Neutral wording.** Questions must not lead. Present options fairly, including the ones the research didn't recommend, unless they are unsafe or unlawful. Mark those clearly as "not advisable" and say why.
- **Spiral's boundaries are fixed and are not up for decision:** not therapy; no diagnosis or advice; 18+; safety screening before any AI step; no paywall in any distress state; no dark patterns; privacy-first. Show them as "Fixed principles" at the top, not as questions.
- **Inclusion:** apply rule 13 from the research prompts. Flag any option that would fail or harm a particular group.
- **Never write API keys or secrets to any file.**

## STEP 1 — Audit the reports (do this first, and show the result)
**Read `research/CLAUDE-AUDIT.md` first.** It is an independent audit of all 18 reports. Apply its corrections. Treat the claims it marks as unsupported or unverified as low evidence. Add a ⏱ "re-check before launch" badge to decisions that depend on prices, fees, model versions, legal dates or helplines. Put every legal, tax, clinical or trademark decision in Tier C. Your own audit below is an additional check, not a replacement for it.

For each of the 18 studies, check:
- Does the report exist?
- Are all its required sections present?
- Number of cited sources, and number marked [UNVERIFIED]
- Is its JSON block present and valid?
- Are India, the US and Europe each covered?
- Is the inclusion breakdown present?
- Spot-check 3 citations: open each and confirm it says what the report claims

Write the results to `research/AUDIT.md` as a table, with ✅ / ⚠️ / ❌ per check. List any study that fails badly, but continue anyway: a weak study's decisions get marked "low evidence". If `research/DECISIONS-DRAFT.md` and `research/CONFLICTS.md` don't exist yet, create them first, as described in the research programme file.

## STEP 2 — Extract and organise the decisions
1. Collect every decision from all 18 "Decision implications" tables and JSON blocks. Merge duplicates. Where studies disagree, keep the disagreement visible: it becomes a CONFLICT.
2. Group the decisions into these 19 areas, in this order, because earlier areas shape later ones:
   1. Strategy and foundation
   2. Research and validation
   3. Product definition
   4. Tech stack
   5. UX
   6. UI and design language
   7. Brand identity
   8. Website
   9. Marketing
   10. Social media
   11. Analytics and data
   12. Finance
   13. Legal and compliance
   14. Security and privacy
   15. Operations
   16. Growth and retention
   17. Localisation and reach
   18. People and culture
   19. Risk and long-term

   Also add a 20th area: **Theory, safety and journeys.** It covers the theory of change, scope boundaries, life events and their safety tiers, anxiety-aware design, inclusive personas, how minors are handled, conversation-design rules and vocabulary (Study 17), the personality policy (Study 17), session and journey timing (Study 18), and what device data Spiral may and may never collect (Study 16).
3. Sort each decision into one of three tiers:
   - **TIER A — Yazh must decide.** Decisions that are hard to undo (🔒 one-way doors: name, entity, launch market, platform, business model, data model, privacy level), decisions where studies conflict, decisions with low-confidence evidence, and decisions that depend on her values or life circumstances.
   - **TIER B — Confirm or change.** Decisions with a clear, high-confidence recommendation. These are shown pre-filled with the recommendation; one click accepts.
   - **TIER C — Needs an expert.** Decisions needing a lawyer, a clinical advisor or an accountant. Show the research's best current answer, and a field for "who I'll ask and by when".
4. Note dependencies, e.g. "the payment rails depend on the entity decision", and order the questions so that a decision always comes before the ones that depend on it.

## STEP 3 — Write each question in this format
- **ID and title** (e.g. `D-04-03 · Platform for launch`)
- **The decision in one plain sentence**
- **Why it matters:** two sentences on what it affects downstream
- **Reversibility:** 🔒 hard to undo, or ↩️ easy to change later, with a rough cost of changing later
- **Options:** 2–4. For each option give:
  - a short description
  - the evidence for and against, with refs
  - cost or effort for a solo founder
  - effect on users, including vulnerable groups
  - risks
  - market differences (India / US / Europe) where relevant
- **The research recommendation,** with its confidence level (High / Medium / Low) and the studies behind it
- **What would change the recommendation**
- **Conflicts:** where studies disagree, a short summary of each side
- **Depends on / affects:** linked decision IDs
- **Answer fields:**
  - the choice (single choice, multiple choice, or a value such as a price)
  - "my reasoning" (optional)
  - confidence: sure / fairly sure / unsure
  - "decide later": the decision is parked with a review date
  - "discuss with Claude": a flag

Also include:
- **Assumptions to test with real people:** every assumption from the studies, grouped, ordered by importance, each with its cheapest test. Yazh ticks the ones she'll test in the pilot.
- **Open questions** that the research could not answer.

## STEP 4 — Build the questionnaire as a calm, offline web page
Create `decisions/questionnaire.html`: **one self-contained file**. It must use no external scripts, fonts, trackers or network calls, so it works offline and nothing leaves her laptop.

**Structure:**
- A short welcome
- The fixed principles
- Then the 20 areas as sections: Tier A first in each section, then Tier B as a "confirm all recommended" block with the option to expand and change any item, then Tier C

**Design and UX.** Apply Study 09 and Study 13 findings where available:
- warm, low-saturation colours; generous spacing; readable type (at least 16px, line height about 1.6)
- WCAG 2.2 AA contrast; keyboard navigable; screen-reader labels
- light and dark modes; prefers-reduced-motion respected
- one section on screen at a time, with a calm progress indicator ("Area 3 of 20 · 12 decisions left"). No countdowns, timers, streaks or pressure language
- evidence collapsed by default behind "See the evidence", so the screen stays uncluttered
- suggested breaks after each major section ("Good place to pause. Your answers are saved.")

**Features:**
- autosaves to the browser's localStorage after every answer
- resumes exactly where she left off
- a "show only undecided" filter
- search
- a summary view of all choices
- warnings when a choice conflicts with an earlier one, e.g. a price that the chosen payment rail cannot support

**Export buttons:**
- `decisions-v4.json`: machine-readable. Every decision ID, choice, reasoning, confidence, status (decided / later / expert / discuss) and refs
- `decisions-v4.md`: a readable decision record grouped by area
- the list of assumptions to test

Also generate `decisions/QUESTIONNAIRE.md`, the same content as plain Markdown, as a backup.

## STEP 5 — Check your work
Before finishing:
1. Every decision in DECISIONS-DRAFT.md appears in the questionnaire.
2. Every option has at least one research ref, or is labelled "Not covered by research".
3. No leading wording; no invented numbers.
4. Dependencies are ordered correctly.
5. The page opens and works with no internet connection.
6. Export produces valid JSON.
7. Contrast passes AA.

Write the counts to `decisions/README.md`: total decisions, Tier A/B/C counts, and conflicts. Include instructions for using the page in 5 lines or fewer.

## STEP 6 — Save and share
Commit using Conventional Commits:
- `docs(research): add 18 study reports and audit`
- `feat(decisions): add v4 decision questionnaire`

Then run `git pull --rebase origin main`, which picks up any files added on GitHub meanwhile, and **push to `origin main`**, so that Claude can read the reports, audit them and run the synthesis. Push only files under `research/` and `decisions/`, and never any secrets.

Finally, report:
- the audit table
- the counts of decisions, tiers and conflicts
- the 10 most important Tier A decisions
- the path to open: `decisions/questionnaire.html`
