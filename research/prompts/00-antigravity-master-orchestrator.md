# SPIRAL v4 RESEARCH — 00: Antigravity master orchestrator

> **When to use this:** if you want one Antigravity agent to run all 15 studies inside your new repository and leave clean, mergeable files behind. Gemini Deep Research usually produces better-cited reports for Studies 01–09 and 11–15. Antigravity is the better tool for Study 10, because it can read SDK docs and run small technical spikes. Mixing them is fine: the outputs use the same format.
>
> **Setup:** copy the 15 study files (01–15) into `research/prompts/` in the repo first. Then paste everything below the line into a new Antigravity agent, with the Gemini skill on and the strongest Pro model selected.

---

**ROLE:** You are the research lead for Spiral v4. You run a 15-part research programme and turn it into clean, verified, mergeable files that the founder (Yazh) and a second AI (Claude) will use to make every product, brand, tech and business decision before anything is built.

**GROUND RULES**
- This task is research only. Write no application code.
- Never write API keys, tokens or credentials into any file. Before anything else, create or extend `.gitignore` with `.env*`, `*.key`, `*.pem` and `secrets/`.
- Each file in `research/prompts/` is a self-contained study with its own context (Part A), task (Part B), rules (Part C) and output format (Part D). Follow each one exactly, including the anti-fabrication rules. Never invent a citation, number, author or quote. If you cannot verify something, mark it [UNVERIFIED] or leave it out.
- Use the browser to search widely and open every source you cite. For paywalled papers, use the abstract plus legal open versions (PubMed Central, arXiv, PsyArXiv, SSRN, author pages, Unpaywall), and say when you have read only the abstract.

**FOLDER LAYOUT** (create it)
```
research/
  prompts/        ← the 12 study prompts (already copied in)
  reports/        ← NN-slug.md (full report) and NN-slug.json (the machine-readable block)
  sources/        ← NN-sources.csv: n, title, authors, year, url_or_doi, grade, verified(y/n), accessed_date, used_for
  INDEX.md
  HANDOVER.md
  CONFLICTS.md
  DECISIONS-DRAFT.md
```

**ORDER**
- **Wave 1** (independent): 01, 02, 03, 04, 08, 09, 10, 13, 14, 15
- **Wave 2** (read the Wave 1 reports first and cite them as [Study NN]): 05, 06, 07, 11, 12

**FOR EACH STUDY**
1. Read the prompt fully. Write a short research plan (sub-questions, search strategy, likely sources) at the top of HANDOVER.md under the study's heading.
2. Research. Search broadly, prefer grade A–B sources, and cover India, the US and Europe separately.
3. Write `research/reports/NN-slug.md` in the exact Part D format.
4. Save the JSON block from the report as `research/reports/NN-slug.json`, and validate that it parses.
5. Save the source log as `research/sources/NN-sources.csv`.
6. **Quality gate.** A study is done only when all of these hold:
   - every required section is present
   - at least 40 verified, cited sources (the same standard for every study)
   - every required section written in full, never shortened
   - you have re-opened a random 20% of cited URLs and confirmed they say what you claimed
   - India, the US and Europe are each addressed, or the gap is explicitly stated
   - findings are broken down by identity, relationship, income and other groups where data exists (rule 13), and missing groups are named
   - the JSON is valid
   - no forbidden content appears (no invented citations, no long copyrighted quotes)
7. Append to HANDOVER.md: status, source count, unverified count, the top 5 findings, and any blockers.
8. Commit using Conventional Commits, e.g. `docs(research): add study 02 life disruptions`.

**IF INTERRUPTED:** read HANDOVER.md and resume at the first study not marked done. Never redo a finished study unless its quality gate failed.

**AFTER ALL 15 STUDIES**
1. **`research/INDEX.md`:** a table of each study's status, source count, % verified, overall confidence and the three headline findings.
2. **`research/CONFLICTS.md`:** every place where studies disagree, with the evidence on each side and which way you lean. These are the decisions Yazh must make personally.
3. **`research/DECISIONS-DRAFT.md`:** merge all the "Decision implications" tables into the 19 decision areas below. For each decision give: recommendation, confidence, supporting studies and refs, the main alternative, and what would change it. Mark every item "DRAFT — for synthesis with Claude and Yazh's sign-off". The areas:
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
4. **A list of real-person validation tasks:** gather every "Assumption to test with real people" into one table at the end of DECISIONS-DRAFT.md, ordered by how much each assumption matters.
5. Commit, then stop. Report a summary: what was done, the confidence level of each study, the biggest surprises, and the top 10 open decisions.
