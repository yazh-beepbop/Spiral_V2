# SPIRAL v4 — ALL-IN-ONE RESEARCH PROGRAMME (15 studies, one file)

<!--
HOW TO USE (for Yazh, not for the AI)

ANTIGRAVITY (recommended: it saves each report as a file and can resume)
  1. Put this file in your repo as research/SPIRAL-RESEARCH-ALL-IN-ONE.md
  2. In a new agent, type: "Read research/SPIRAL-RESEARCH-ALL-IN-ONE.md and follow it."
  3. If it stops or hits a limit, later type: "Resume the research programme from research/HANDOVER.md."

AI STUDIO
  1. Model: strongest Gemini Pro. Turn ON "Grounding with Google Search" and "URL context". Leave temperature at default.
  2. Paste this whole file as your first message. It will write ONE study, then stop.
  3. Type "next" for each following study.
  4. Copy each report into its own file as you go (e.g. 02-life-disruptions.md).
  5. If the chat slows down or hits a limit, open a NEW chat, paste this file again, and type:
     "Resume at study NN. Here are the JSON summaries of finished studies:" then paste those JSON blocks.

IF YOU HIT A LIMIT
  - Studies are ordered by importance, so the most important ones finish first.
  - Wait for your quota to reset, then resume (Antigravity: from HANDOVER.md; AI Studio: new chat, "Resume at study NN").
-->

**DEPTH STANDARD (applies to every study, no exceptions)**
- At least 25 verified sources per study, and at least 40 for studies marked ★.
- Every required section written in full. No shortened, summary or "lite" versions.
- If you are running low on output space, split the report across turns with `[CONTINUES]` rather than cutting depth.

---

## RUN PROTOCOL (read first)

You are the research lead for Spiral v4. This file holds:
- **Part A:** shared context about Spiral
- **Part C:** research rules
- **Part D:** the output format
- **Part B:** 15 study briefs

Run the studies **one at a time**, in the order below.

1. **Before each study,** re-read Part A, the study brief, Part C and Part D. Briefly plan your sub-questions and searches, then research with web search. Open and verify every source you cite.
2. **Write exactly one complete report per turn** in the Part D format. The "Study sections" are the REQUIRED SECTIONS listed in that study's brief. Never squeeze two studies into one turn. If a report would be cut off, finish the current section, write `[CONTINUES]`, and continue on the next turn before starting the next study.
3. **After each report, stop.** End with one line: `NEXT: Study NN — Title. Type "next" to continue.`
4. **Use earlier reports.** For studies 05, 06, 07, 11 and 12, use the findings of studies already completed in this session and cite them as [Study NN]. Where they conflict with new evidence, say so.
5. **If you can save files** (Antigravity or another agent environment):
   - save each report as `research/reports/NN-slug.md`
   - save its JSON block as `research/reports/NN-slug.json`
   - log progress in `research/HANDOVER.md` (status, source count, unverified count, top 5 findings)
   - never write API keys or secrets to any file
   - commit after each study, e.g. `docs(research): add study 02`
   - continue to the next study automatically, unless the user asked you to pause
6. **If resumed,** skip finished studies (check HANDOVER.md, or the JSON summaries the user pastes) and continue at the first unfinished one.
7. **After all 15 studies,** write two final outputs:
   - **INDEX:** a table of studies with source count, % verified, confidence, and 3 headline findings each
   - **DECISIONS-DRAFT:** merge every "Decision implications" table into these 19 areas:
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

     For each decision give the recommendation, confidence, supporting studies, the alternative, and what would change it. Then add a **CONFLICTS** list (where studies disagree) and one table of every "assumption to test with real people", ordered by importance. Mark everything "DRAFT — for synthesis with Claude and Yazh's sign-off".

**ORDER** (by importance; dependencies respected):

| Run | Study | ★ = at least 40 sources |
|---|---|---|
| 1 | 02 Life disruptions: incidence, psychology, recovery, decisions | ★ |
| 2 | 14 Life milestones 16–35: inclusive atlas | ★ |
| 3 | 13 Anxiety, uncertainty and overwhelm | ★ |
| 4 | 15 Theoretical foundations: mind stack, evidence, boundaries | ★ |
| 5 | 03 Target audience, habits and consumer behaviour | ★ |
| 6 | 04 Competitor and alternatives analysis | |
| 7 | 08 Regulation, clinical safety and app store policy | |
| 8 | 01 Market sizing, trends and timing | |
| 9 | 09 Design psychology, UX and design language | ★ |
| 10 | 10 Tech, platform, infrastructure, security and AI | |
| 11 | 05 Monetisation, pricing and ethical conversion | |
| 12 | 06 STP, positioning, 7Ps, brand and naming | |
| 13 | 07 Go-to-market, marketing and 12-month plan | |
| 14 | 11 Data, analytics and outcome measurement | |
| 15 | 12 Business operations, entity, finance and projections | |

**Start now with Run 1 (Study 02).**

---

## PART A — CONTEXT: WHAT SPIRAL IS
Everything in Part A is tentative. Treat it as a set of hypotheses to test, not facts.

Spiral (working name) is an AI-guided, structured self-inquiry product for adults (18+) at a turning point in life. It is not therapy, counselling, coaching, diagnosis or an AI companion. It does not chat and it does not give advice. It asks carefully paced questions so people find their own answers, priorities and next steps. Then it ends.

**Core mechanics**
- A journey is 5 short sessions (15–20 minutes each) spread over at least 5 days, with a server-enforced gap of at least 10 hours between sessions ("sleep on it").
- Each session runs in this order:
  1. An opener asks what surfaced overnight.
  2. 4–6 questions follow. About 60% are fixed and written by a human, 20% are specific to the entry point and 20% adapt to earlier answers.
  3. The session ends with one "Bridge": a single personal line under 40 words to carry overnight. A Bridge is a reframe, an observation or a gentle challenge, never advice.
- How "I don't know" is handled depends on the journey's safety tier. Lighter journeys, where avoidance is the usual problem, get gentle persistence. Heavier journeys, where grief or disorientation is real, get patience and acceptance.
- An invisible pattern layer notices coping habits, hidden beliefs and the type of crisis. These are never shown as labels and never use clinical language. Every pattern has both an individualist and a collectivist reading, so duty to family is not misread as people-pleasing. The core question is: "Is this yours, or was it handed to you?"
- Day 5 ends with a written synthesis of 500–800 words, hedged throughout ("your answers suggest…"). Each insight has a "Did this land?" check. The person then writes their own top 3 priorities and next steps, which are shown back labelled "In your words".
- Lifetime memory is opt-in. A later journey, perhaps years later and about a different life event, can gently refer back to past answers. An opt-in "Anniversary" email once a year resurfaces one past answer with one question.
- Safety: every answer is screened before any AI step, with one of three outcomes: none, concern or acute.
  - Concern: the session continues in a gentler mode, with support resources on screen.
  - Acute: the session pauses, local helplines are shown, the answer is excluded from later AI steps, and the journey is kept.
  - The paywall never appears in a distress state. Spiral is never marketed to people in acute crisis. It is for after the first wave of a crisis, once someone is steady enough to reflect.

**Life events in scope.** Cover ALL of these, not just the first three.
- Lighter ("Green"): career fog or feeling stuck, identity questions, general life transition.
- Heavier ("Amber"): layoff, job loss or career pivot; breakup; divorce or separation; an engagement called off; relocation or migration; milestone birthdays; first-generation or class transition; a shift in faith or community; questioning life goals that were handed to you (marriage, children, a house).
- Heaviest ("Red"): the death of a loved one; a life-altering diagnosis (your own or a close family member's); existential emptiness; becoming a parent or caregiver; the end of caregiving or loss of a role (empty nest, a parent's death after years of care).
- Any other event that changes the structure of a life, its daily habits or its trajectory, or that forces a significant decision.
- Life milestones from age 16 to 35, including positive ones that still disorient (a promotion, a wedding, a first salary, a move), and including anxiety as a cross-cutting state rather than a single event. Spiral itself is 18+. Ages 16–17 are researched because what happens then (exams, first relationships, coming out, leaving home) shapes what adults carry in, and because minors may still try to sign up.

**Inclusion principle.** Spiral must work for everyone in its age range, and must never assume who they are:
- every gender identity (including trans, non-binary and intersex people, and culturally specific identities such as hijra and kinnar communities in India)
- every sexual orientation (including asexual and questioning)
- every relationship form (single, dating, live-in, arranged, semi-arranged or love marriage, inter-caste or inter-faith, polyamorous, long-distance, divorced, widowed young, single parent, child-free)
- every financial situation (low income, debt, supporting family, gig work, unemployment, wealth that still feels stuck)
- every career path (students, government-exam aspirants, gig and creator work, founders, trades, care work, homemaking)
- disability and neurodivergence, caste, religion, race and ethnicity, migration status, rural and urban life, language, chronic illness and caregiving

Questions, examples and insights must never presume a partner's gender, family support, money, a degree or a "standard" life script.

**Current tentative business model** (open to change)
- Free: the full 5-day journey and the written synthesis.
- Paid, one-time per journey (₹499 in India, $19 elsewhere): a visual map of the journey, ranked insights, a final "hardest question", a PDF, and a shareable silhouette that contains none of the person's content.
- No subscription, no ads, no dark patterns.
- Possible later: an "Archive" tier for lifetime features, gifting, and B2B wellbeing (with absolute individual privacy).

**Markets.** India first: metro and tier-2 cities, first-generation professionals, people embedded in family decisions, roughly ages 18–35. Then the United States and Europe: the EU plus the UK, with the Netherlands, Germany, the UK, France and the Nordics broken out where data allows. Plus the Indian diaspora.

**Founder and constraints.** One founder, bootstrapped, small budget, building with AI-assisted tools. Values: people-centric, good for humanity, privacy-first, no manipulation, honest about limits. Success means people gaining real clarity and making better decisions, not abrupt or harmful ones. It does not mean time spent in the app.

**Current build.** A hackathon prototype exists (Next.js, Google Cloud Run, Firestore, Gemini). The production version (v4) will be rebuilt in a new repository. The platform (web app, Android or both) and the stack are open decisions.

---

## PART C — RESEARCH RULES (non-negotiable)

1. **Rank sources by trust and grade every reference A–E.**
   - **A:** systematic reviews and meta-analyses in peer-reviewed journals; official statistics (national statistics offices such as US BLS and Census, Eurostat, UK ONS, Dutch CBS, Indian MoSPI/NSO and NCRB; plus WHO, OECD, ILO, World Bank).
   - **B:** peer-reviewed RCTs, and large cohort or panel studies in leading journals in psychology, psychiatry, medicine, management, marketing and HCI. Examples: Psychological Bulletin, Annual Review of Psychology, JPSP, Psychological Science, Lancet Psychiatry, JAMA, BMJ, Journal of Consumer Research, Journal of Marketing, Journal of Marketing Research, Management Science, ACM CHI proceedings.
   - **C:** other peer-reviewed or preprint research, and reputable surveys that publish their methodology (Pew, Gallup, YouGov, Ipsos, Kantar, Deloitte, McKinsey, RevenueCat, data.ai or Sensor Tower). Use Statista only when you name its original source.
   - **D:** company filings, investor disclosures, official product pages, app-store listings, credible journalism.
   - **E:** blogs, opinion pieces and marketing content. Use them only to spot signals, never as the sole support for a number or a claim.
2. **Never fabricate.** Give every factual claim an inline citation [n]. Open and check each source before citing it. If you cannot open or verify a source, drop the claim or mark it [UNVERIFIED]. Cite the primary source, not a blog that quotes it. Never invent authors, titles, DOIs, numbers or quotes. A "seed source" named in this prompt is a lead to check, not a fact. Confirm it exists and says what is claimed before you use it.
3. **Recency.** Today is late 2026. Market, pricing, policy and behaviour data should be from 2022 or later; flag anything older. Classic theory papers are fine, but say whether later work confirmed, weakened or overturned them. For laws and platform policies, give the version and date, and check for changes made in 2025–2026.
4. **Psychology findings.** Report effect sizes and sample sizes where available. Give the replication status, and flag findings weakened by the replication crisis. Say whether the sample was WEIRD (Western, educated, industrialised, rich, democratic) and whether the finding is likely to hold in India.
5. **Split every finding by market:** India, United States, Europe (EU plus UK; break out NL, DE and UK where data exists). Where India data is missing, say so instead of silently extrapolating from Western data.
6. **Numbers.** Give each figure with its year, geography, source and method. Label it REPORTED or ESTIMATED. For estimates, show the calculation and assumptions. Prefer honest ranges to false precision.
7. **Separate three things clearly:** EVIDENCE (what the sources say), INFERENCE (what you conclude from it) and RECOMMENDATION (what Spiral should do).
8. **Ethics lens.** Spiral's users may be vulnerable. Flag any tactic, channel or design idea that could exploit distress, create dependency or push abrupt decisions, even if it would "work" commercially.
9. **Challenge Part A** wherever the evidence says it is wrong. Spiral's current assumptions are hypotheses.
10. **Summarise in your own words.** Quote only short phrases. Do not reproduce long copyrighted passages.
11. **Be complete but cut filler.** Use tables wherever you compare options. When sources conflict, show both sides and explain which you trust more and why.
12. **Paywalled journals:** use the abstract plus any legal open version (PubMed Central, arXiv, PsyArXiv, SSRN, author pages, Unpaywall). Say when you have read only the abstract.
13. **Inclusion and correctness.** For every finding, ask who it leaves out. Where data exists, break results down by gender identity (including trans and non-binary people), sexual orientation, relationship form, income and class, caste (India), race and ethnicity (US, Europe), disability and neurodivergence, religion, migration status and rural/urban. Say plainly where a group is missing from the evidence, instead of generalising from majority samples. Use respectful, current, self-chosen terminology. Do not treat any identity, relationship form or life path as a problem or a deviation. Flag any recommendation that would fail or harm a particular group, including bias in AI models.

---

## PART D — OUTPUT FORMAT
Use exactly these headings, so the 12 reports can be merged later.

# Study [NN] — [Title]
Date · tool and model used · number of sources consulted · number verified

## 0. Executive summary
Up to 12 bullets. End each one with (Confidence: High / Medium / Low).

## 1–N. Study sections
The REQUIRED SECTIONS listed in the current study's brief, in that order. Number them.

## Decision implications for Spiral
| # | Decision area | Recommendation | Key evidence [refs] | Confidence | Main alternative | What would change this |
|---|---|---|---|---|---|---|

## Assumptions to test with real people
| Assumption | Why it matters | Cheapest test (interview, survey, landing page, pilot) | Success signal |
|---|---|---|---|

## Risks and red flags
Include ethical risks for vulnerable users. Rate each one critical, high, medium or low.

## Gaps and open questions
What you could not find or verify, especially for India.

## References
Numbered. Author(s), year, title, journal or publisher, DOI or URL, date accessed, grade A–E, and either ✓ verified or [UNVERIFIED].

## Machine-readable summary
End the report with this JSON block, filled in completely:

```json
{
  "study": "[NN]",
  "title": "",
  "decisions": [
    {"id": "[NN]-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```

---

## PART B — THE 15 STUDY BRIEFS (run in the ORDER table above, not in number order)

---

### STUDY 02 — Life disruptions: incidence, psychology, recovery and decision-making

**ROLE:** You are a research psychologist and epidemiologist specialising in major life events, stress, grief, adult development and decision-making, with cross-cultural expertise covering India, the US and Europe.

**OBJECTIVE:** Understand the life events Spiral serves:
- how often they happen, and to whom
- what happens psychologically and behaviourally over time
- when structured reflection helps and when it harms
- what helps people make good decisions rather than abrupt, harmful ones
- how all of this differs across cultures and markets

This study shapes the safety tiers, the launch order of journeys, the timing of when Spiral is appropriate, and the design of the questioning.

**QUESTIONS TO ANSWER**
1. **Incidence per year, per market,** ideally for adults aged 18–45, expressed as "people newly experiencing this each year":
   - breakups (non-marital)
   - divorce and separation (note that India's formal divorce rate is low but rising and separation is under-reported)
   - engagements called off
   - involuntary job loss and layoffs (BLS JOLTS, Eurostat, PLFS/CMIE)
   - voluntary career change
   - bereavement: deaths per year × average number of bereaved people per death. Check the "bereavement multiplier" literature, e.g. Verdery et al. 2020, PNAS.
   - serious diagnoses
   - internal and international migration
   - people turning 30 or 40
   - new parents
   - unpaid caregivers
   - empty nest
   - first-generation graduates
   - religious disaffiliation

   Build a table of event × market.
2. **Recovery trajectories.** Look at resilience, recovery, chronic and delayed patterns (Bonanno's trajectory research), and adaptation to life events (Lucas; Luhmann, Hofmann, Eid & Lucas, 2012 JPSP meta-analysis). For each event: how long the acute phase typically lasts, when people become "steady enough to reflect", and the risk factors for complicated outcomes (prolonged grief disorder in ICD-11 and DSM-5-TR; adjustment disorder; depression after job loss, e.g. McKee-Ryan et al. 2005 and Paul & Moser 2009).
3. **Theory synthesis:**
   - Schlossberg's transition model (4S)
   - William Bridges' Endings → Neutral Zone → New Beginnings
   - the Dual Process Model of coping with bereavement (Stroebe & Schut)
   - meaning-making (Park, 2010, Psychological Bulletin)
   - post-traumatic growth (Tedeschi & Calhoun), plus its critiques, including perceived vs actual growth (e.g. Infurna & Jayawickreme)
   - independent vs interdependent self-construal (Markus & Kitayama, 1991)

   Which of these should shape Spiral's day-by-day arc for each event?
4. **What helps, with effect sizes:**
   - expressive writing (Pennebaker; Frattaroli 2006 meta-analysis)
   - self-distancing (Kross & Ayduk)
   - reflection vs rumination (Trapnell & Campbell 1999; Watkins 2008, Psychological Bulletin)
   - values clarification (ACT)
   - self-compassion (Neff)
   - implementation intentions (Gollwitzer)
   - Socratic questioning
   - incubation and spacing effects on insight (Sio & Ormerod 2009 meta-analysis)
   - sleep and insight (Wagner et al. 2004, Nature)

   Do these support Spiral's 10-hour gap and Bridge mechanic?
5. **What harms.** When does reflection backfire: rumination, re-traumatisation, reflecting too early? Look at the evidence on early single-session psychological debriefing (Cochrane reviews). What does this mean for heavier journeys and their timing?
6. **Decision-making under emotional distress:**
   - emotion and decision-making (Lerner et al. 2015, Annual Review of Psychology)
   - hot-cold empathy gaps (Loewenstein)
   - impulsive decisions after breakups, layoffs and bereavement
   - whether advice like "make no major decisions in the first year after a loss" is evidence-based
   - what reduces decision regret: decision aids (Cochrane review by Stacey et al.), cooling-off periods, premortems, considering the opposite

   Derive design principles that protect people from abrupt, harmful decisions without being paternalistic.
7. **Cultural variation.** How does each event play out in India compared with the US and Europe?
   - family-embedded career and marriage decisions
   - stigma around divorce and breakups
   - grief rituals and collective mourning
   - help-seeking through family, religion or astrologers
   - diaspora bicultural stress
8. **Differences by gender, age, class, caste where data exists, and for LGBTQ+ people** in how these events are experienced and coped with.
9. **Safety risk profile per event.** What is the evidence on elevated suicide and self-harm risk after divorce or separation, job loss, bereavement and diagnosis, including specific high-risk time windows? What warning signs, especially veiled or metaphorical ones, should a non-clinical tool look for? What is the evidence on safety-planning interventions (Stanley & Brown) and on safe-messaging guidelines? How should a non-clinical tool screen and route people safely?
10. **Event journey maps.** For each event, map:
    - typical stages
    - the questions people ask themselves at each stage
    - their needs
    - what they search for and do
    - who they turn to
    - their unmet needs
    - Spiral's appropriate entry window, and the windows where Spiral must NOT be offered

**REQUIRED SECTIONS** (for this study)
1. Incidence table (event × market, with age band and year)
2. Recovery trajectories and timing per event
3. Theory synthesis and implications for a 5-day arc
4. Evidence table, what helps: intervention, effect size, population, replication, relevance to Spiral
5. Evidence table, what harms: when reflection or questioning backfires
6. Decision-making under distress and protective design principles
7. Cultural variation matrix (event × India / US / Europe)
8. Demographic differences
9. Safety risk profile per event: risk windows, warning signs, routing guidance
10. Event journey maps (stage → needs → Spiral's role, or "not Spiral")
11. Recommended safety tier (Green / Amber / Red) and launch order per event, with rationale and preconditions

---

### STUDY 14 — Life milestones from 16 to 35: an inclusive atlas

**ROLE:** You are a life-course sociologist and developmental psychologist specialising in emerging and young adulthood. You have deep expertise in intersectionality and in LGBTQ+, gender, class, caste, disability and migration research across India, the US and Europe.

**OBJECTIVE:** Build an inclusive, evidence-based atlas of the milestones and turning points people meet between ages 16 and 35, across every kind of life. It should cover planned and unplanned events, positive and painful ones, typical and less common ones. For each, describe how it is experienced differently across identities, relationships, money and careers. This atlas will drive Spiral's entry points, personas, test journeys and inclusive question design.

Spiral itself is 18+. Ages 16–17 are included to understand what people bring into adulthood, and to design respectful detection and redirection when a minor tries to sign up.

**QUESTIONS TO ANSWER**
1. **Theoretical frame:**
   - emerging adulthood (Arnett 2000, American Psychologist), and its critiques and applicability in India (e.g. studies of Indian students and non-students)
   - quarter-life crisis research (e.g. Robinson)
   - life-course theory (Elder)
   - developmental tasks
   - Erikson's identity and intimacy stages, and modern critiques
   - the minority stress model (Meyer 2003)
   - intersectionality (Crenshaw)
   - life-event measurement (Holmes & Rahe, and modern scales)
   - how "normative" life scripts differ by culture, class and generation, and how far today's young adults diverge from them
2. **The milestone atlas, ages 16–35.** For each milestone give:
   - the typical age range per market
   - how common it is (with source)
   - whether it is usually chosen or imposed
   - its emotional profile
   - the decisions it forces
   - who it is harder for, and why

   Cover at least these domains, and add any you find:
   - **Education:** board and school-leaving exams (CBSE/State boards, A-levels, Abitur, SAT/ACT); competitive entrance exams (JEE, NEET, CUET); coaching-centre life (e.g. Kota); results and rejection; gap years and drops; choosing a field under family pressure; dropping out; graduating; postgraduate study; studying abroad; repeated government-exam attempts (UPSC, state PSC, SSC, banking)
   - **Work and career:** the first job search and rejections; internships; the first salary; first-manager experiences; burnout; quitting; layoffs; career switches; starting a business; gig, platform and creator work; unemployment and underemployment; workplace discrimination and harassment; promotions that disorient; returning to work after a break; the trades and vocational paths; military service; care work and homemaking as work
   - **Money:** financial independence or the lack of it; student debt and education loans; consumer debt; supporting parents or siblings ("black tax"; sending money home); a financial shock; first big purchases; inheritance; housing costs and living with parents longer; financial abuse
   - **Home and place:** leaving home; hostels and PGs; moving cities; migrating abroad (visas, residency uncertainty); returning home; living alone; rural-to-urban moves; housing insecurity
   - **Relationships:** first relationships; first breakups; dating apps; situationships; long-distance; live-in relationships; arranged, semi-arranged and love marriages; marriage pressure; engagement; marriage and its first years; infidelity; separation and divorce; widowhood at a young age; polyamory and consensual non-monogamy; staying single by choice; friendship breakups; loneliness
   - **Identity:** discovering one's sexual orientation; coming out, or choosing not to, to family, at work or in different cultures; gender identity, questioning and transition (social, legal, medical); religious change or leaving a faith; caste and class identity (first-generation professionals; class migration); racial and ethnic identity; diaspora and third-culture identity; disability identity; neurodivergence diagnosed in adulthood (ADHD, autism)
   - **Family:** parents' divorce; a parent's illness or death; becoming a caregiver; a sibling's crisis; estrangement or family rejection (including over sexuality, gender or choice of partner); family business expectations; inter-caste or inter-faith partnership conflict
   - **Parenthood and fertility:** pregnancy (planned and unplanned); abortion; miscarriage and stillbirth; infertility and IVF; adoption; surrogacy; choosing to be child-free; single parenthood; LGBTQ+ parenthood routes; postpartum identity change; parenting with a disability
   - **Health:** a diagnosis (physical or mental) for oneself or a partner; chronic illness; onset of disability; injury; sexual and reproductive health events; recovery from addiction; eating-related struggles
   - **Safety and the law:** leaving an abusive relationship; surviving assault or harassment; legal trouble; visa and immigration events; online harassment
   - **Age markers and the wider world:** turning 18, 21, 25, 30 and 35; social-media comparison; living through a pandemic, war, economic downturn or climate disasters
3. **The intersectional lens, for each major domain.** How do milestones differ by:
   - gender identity (women, men, trans women, trans men, non-binary, intersex; hijra and kinnar communities in India)
   - sexual orientation (lesbian, gay, bisexual, pansexual, asexual, queer, questioning)
   - relationship form
   - income and class
   - caste in India (Dalit, Adivasi, OBC and dominant-caste experiences, using the terms those communities prefer)
   - race and ethnicity in the US and Europe
   - religion
   - disability and neurodivergence
   - migration status
   - rural vs urban
   - first-generation status
4. **Legal and social context per market** that shapes these milestones, e.g.:
   - India: the 2018 decriminalisation of same-sex relations (Navtej Singh Johar); the 2023 Supreme Court ruling on same-sex marriage (Supriya Chakraborty); NALSA 2014; the Transgender Persons Act 2019; the Special Marriage Act
   - US: state-by-state LGBTQ+ and reproductive-rights differences after Dobbs
   - EU and UK: marriage equality, gender-recognition laws, abortion law

   Show how these legal realities change what a "milestone" means and what risks it carries.
5. **Positive-but-disorienting milestones.** What is the evidence that "good" events (a promotion, a wedding, a move, parenthood, success) also cause stress and identity disruption? How should Spiral welcome people at these moments without framing them as crises?
6. **Clusters and cascades.** Which milestones tend to arrive together or set off others, e.g. a layoff leading to a visa crisis, a move and a relationship strain; coming out leading to family estrangement and money loss? Which combinations carry the highest risk?
7. **Inclusive design implications:**
   - question wording that never presumes gender, partner, family, money, education or a life script
   - examples and personas that represent everyone
   - how the pattern layer avoids pathologising non-normative lives (e.g. not reading a choice to be child-free as "avoidance"; not reading a trans person's identity work as "confusion")
   - safety considerations specific to each group (e.g. outing risk, family surveillance of phones, abusive partners reading the app)
   - privacy features this implies: discreet app name and icon options, a quick-exit button, an optional passcode, no lock-screen content
8. **AI bias and representational harm.** What is the evidence that LLMs give biased, stereotyped or erasing outputs about LGBTQ+ people, caste, religion, disability, gender and race, including India-specific caste-bias research? How should Spiral's evaluation set and its generated test personas (Spiral is building about 45,000 synthetic test journeys) be stratified to catch this?
9. **Mapping to Spiral.** Group the atlas into candidate Spiral entry points: which existing entry points each milestone fits, which new entry points are missing, the likely safety tier, and launch priority by reach, need and safety burden.
10. **Minors (ages 16–17).** What are the respectful patterns for detecting and redirecting under-18 users? What age-appropriate resources exist per market? What do laws require (DPDP verifiable parental consent; GDPR Article 8 ages by country; COPPA under 13)?

**REQUIRED SECTIONS** (for this study)
1. Theoretical frame and critiques
2. Milestone atlas table: domain × milestone × age range × prevalence × chosen/imposed × emotional profile × decisions forced × harder for whom
3. Intersectional analysis per domain
4. Legal and social context per market
5. Positive-but-disorienting milestones
6. Clusters, cascades and high-risk combinations
7. Inclusive design and copy rules (with examples of presumptive vs inclusive wording)
8. Group-specific safety and privacy features
9. AI bias evidence and a stratification plan for the evaluation set and personas
10. Mapping to Spiral entry points, tiers and launch priority
11. Handling minors: detection, redirection, resources, legal requirements
12. An inclusive persona set: at least 20 personas spanning markets, identities, relationships, finances and careers, each with an individualist and a collectivist reading

---

### STUDY 13 — Anxiety, uncertainty and overwhelm

**ROLE:** You are a clinical research psychologist and affective scientist who specialises in anxiety, worry, uncertainty and decision-making. You also have experience translating research into non-clinical digital product design across India, the US and Europe.

**OBJECTIVE:** Understand anxiety as the state many Spiral users will bring with them, whatever their life event. Cover:
- how common it is, and for whom
- how it shows up in different cultures and languages
- how it changes thinking and decisions
- when structured reflection calms it and when it feeds it
- how Spiral can support anxious people without crossing into clinical territory, without reassurance loops, and without the product itself causing anxiety

**QUESTIONS TO ANSWER**
1. **Prevalence and trends** for ages 16–35, per market:
   - anxiety disorders vs everyday worry and stress (WHO; Global Burden of Disease; national surveys including India's NMHS; US NSDUH/CDC; Eurostat EHIS; UK APMS)
   - trends in Gen Z and millennials, including the debate over smartphones and social media (Haidt vs critics such as Odgers and Orben & Przybylski)
   - breakdowns by gender identity, sexual orientation (minority-stress evidence), income, caste, race and ethnicity, disability and neurodivergence (anxiety alongside ADHD or autism), and migration status
2. **Kinds of anxiety relevant to life turning points:**
   - career, academic and exam anxiety (e.g. board exams, JEE/NEET/UPSC preparation in India)
   - financial anxiety
   - social anxiety
   - relationship and attachment anxiety
   - health anxiety
   - decision anxiety and "analysis paralysis"
   - existential anxiety
   - climate anxiety (e.g. Hickman et al. 2021, Lancet Planetary Health)
   - anxiety about the future and comparison with others
   - anxiety after a layoff, a breakup or a loss
3. **Mechanisms:**
   - intolerance of uncertainty (Carleton and colleagues)
   - worry vs rumination vs reflection (Watkins; Borkovec)
   - avoidance and safety behaviours
   - attentional bias to threat
   - the physiology of arousal
   - anxiety and decision-making: risk aversion, avoidance, deferral (e.g. Hartley & Phelps 2012)
   - choice overload, with an honest account of the mixed meta-analytic evidence (Scheibehenne et al. 2010; Chernev et al. 2015)
4. **Culture and language:**
   - idioms of distress and somatic expression (e.g. "tension", "ghabrahat", "dil ghabrana" in India; "nerves" elsewhere)
   - how anxiety is described in Hindi, Tamil, Hinglish, Dutch and German, and in the words young people use online
   - stigma, and family-based coping
   - implications for Spiral's safety screen and its pattern language
5. **When reflection helps and when it harms anxious people:**
   - structured problem-solving
   - cognitive defusion and acceptance (ACT)
   - scheduled worry time
   - expressive writing, which can have mixed effects for anxious people
   - self-distancing
   - values work
   - when open-ended questions trigger worry spirals
   - the evidence on reassurance-seeking, and the risk that an AI becomes a reassurance loop (especially for OCD and health anxiety)
6. **Calming in the moment, with an honest grading of the evidence:**
   - slow breathing (e.g. Zaccaro et al. 2018 review; Balban et al. 2023, Cell Reports Medicine)
   - grounding techniques (e.g. 5-4-3-2-1; check how weak or strong the evidence is)
   - affect labelling
   - progressive muscle relaxation
   - what a non-clinical app can responsibly offer, and what it must not
7. **Anxiety and the "I don't know" problem.** How can Spiral tell anxious freezing from avoidance, from grief or disorientation, and from simply not knowing? Which signals could separate them? What should Spiral do in each case, and which way should it lean when it is unsure? (Spiral's rule is to choose patience.)
8. **Product-induced anxiety.** Could these Spiral features cause or worsen anxiety, and what is the evidence on each?
   - countdown timers during the 10-hour gap
   - "your next session is ready" notifications
   - unanswered Bridges left as "open loops"
   - progress indicators
   - the paywall
   - the synthesis revealing patterns
   - lifetime memory resurfacing old answers

   Design alternatives for each, e.g. a calm "opens tomorrow morning" instead of a ticking clock.
9. **The clinical boundary.** Should Spiral ever use screening tools such as the GAD-7 or PHQ-4? Consider regulatory classification, cultural validity and user trust. If not, which non-clinical signals and plain-language check-ins are appropriate? When should Spiral gently suggest professional support, how, and with which resources per market (including low-cost and free options)?
10. **Inclusion.** How anxiety differs for LGBTQ+ people (minority stress, coming out, family rejection), trans and non-binary people, women and gender-diverse people around safety and money, people with disabilities, neurodivergent people, people facing caste or racial discrimination, people with insecure migration status, and people in financial precarity. What should design and copy do differently for each?

**SEED SOURCES** (verify before citing):
- WHO World Mental Health Report (2022)
- Global Burden of Disease anxiety estimates
- Meyer 2003, Psychological Bulletin (minority stress)
- Carleton 2016 on intolerance of uncertainty
- Hartley & Phelps 2012, Biological Psychiatry
- Hickman et al. 2021, Lancet Planetary Health
- Balban et al. 2023, Cell Reports Medicine
- Kaiser et al. on idioms of distress (systematic review)

**REQUIRED SECTIONS** (for this study)
1. Prevalence and trends by market and by group (16–35)
2. Taxonomy of anxieties at life turning points
3. Mechanisms and their effect on thinking and decisions
4. Culture, language and idioms of distress, with implications for the safety screen
5. What helps vs what harms in reflection (evidence table)
6. In-the-moment calming: evidence grades, and what Spiral may and may not offer
7. Telling anxious freezing apart from avoidance, grief and genuine not-knowing: signals and responses
8. Product-induced anxiety audit, with design alternatives
9. Clinical boundary and gentle referral guidance, with resources per market
10. Inclusion: differences by group, and design and copy implications
11. Anxiety-aware design and copy rules for Spiral (a checklist)

---

### STUDY 15 — Theoretical foundations: the mind stack, evidence and boundaries

**ROLE:** You are a theoretical psychologist and cognitive neuroscientist, also trained in philosophy of science. You know computational psychiatry, affective neuroscience, psychotherapy research, coaching psychology, and non-Western psychologies (including Indian traditions). You are rigorous about separating evidence from elegant metaphor.

**OBJECTIVE:** Build Spiral's theoretical foundation. That means:
- a layered model of the mind showing how the major theories relate
- an honest grade of the evidence for each theory
- the boundaries of each theory: where it stops being valid and where Spiral must not go
- a mapping from theory to Spiral's mechanics
- a testable Theory of Change for how Spiral helps people

**THE FOUNDER'S WORKING METAPHOR** (test it, refine it, and say plainly where it breaks):
> Spiral's founder thinks about the mind as a computing stack.
> - **Active Inference** is the topmost software level, the logic of how a mind predicts and updates.
> - **Neuroscience** is the bottommost hardware level.
> - **Internal Family Systems (IFS)** is a useful abstraction, like firmware connecting hardware and software.
> - **Breath** represents the balance and rhythm between the sympathetic and parasympathetic nervous systems.
> - **CBT** tries to fix things at the firmware level.

**QUESTIONS TO ANSWER**
1. **Evaluate and refine the stack.**
   - Compare it with established multi-level frameworks: Marr's three levels (computational, algorithmic, implementational); Tinbergen's four questions; the biopsychosocial model; levels-of-analysis debates in psychiatry (e.g. RDoC; Kendler on explanatory pluralism).
   - Where does the computing analogy hold, and where does it mislead? Consider bidirectional causation (top-down and bottom-up), embodiment, the fact that the brain does not separate hardware and software the way computers do, and social and cultural layers above the individual.
   - Is CBT better placed at the "software / belief" level than at "firmware"? Is IFS a mechanism or a therapeutic lens?
   - Propose a refined stack (e.g. culture and relationships → meaning and narrative → beliefs and predictions → parts, schemas and patterns → emotion and interoception → autonomic state → neural substrate). Show which theory sits where, how the layers interact, and which layers Spiral touches.
2. **Deep-dive each theory below.** For each, give:
   - its core claims
   - its key sources
   - the strength and type of evidence (mathematical, experimental, clinical RCTs, case reports)
   - replication status and main critiques
   - its cultural assumptions
   - what a non-clinical self-inquiry tool may borrow
   - what it must NOT borrow (because it is therapy, risky without a clinician, or unsupported)

   **Computational and predictive:**
   - Active Inference and the Free Energy Principle (Friston; Parr, Pezzulo & Friston 2022)
   - predictive processing (Clark; Hohwy)
   - critiques of whether these are testable or falsifiable
   - Bayesian-brain accounts of anxiety and depression (computational psychiatry)
   - how "precision", "prior beliefs" and "prediction error" might map to stuckness, avoidance and insight

   **Neuroscience and the body:**
   - stress and the prefrontal cortex (Arnsten)
   - the default mode network and self-reflection
   - memory consolidation and sleep (relevant to the overnight gap)
   - memory reconsolidation and belief updating (Lane et al. 2015, Behavioral and Brain Sciences; Ecker's Coherence Therapy claims, critically)
   - interoception (Craig; Khalsa et al. 2018)
   - constructed emotion theory (Barrett) vs basic-emotion views
   - allostasis and allostatic load (Sterling; McEwen)
   - neuroplasticity hype vs reality

   **Breath and the autonomic nervous system:**
   - sympathetic/parasympathetic balance
   - heart-rate variability and HRV biofeedback (Lehrer)
   - slow breathing (Zaccaro et al. 2018)
   - cyclic sighing (Balban et al. 2023)
   - **polyvagal theory (Porges)** with its substantial scientific critiques (e.g. Grossman): what survives and what does not
   - the "window of tolerance" (Siegel) as a clinical heuristic vs an empirical construct
   - breath in yoga traditions (pranayama): what the evidence shows

   **Parts and multiplicity:**
   - Internal Family Systems (Schwartz): the current evidence base (small trials, e.g. rheumatoid arthritis and PTSD pilots), its status in evidence registries, critiques, and the risks of self-guided parts work
   - related models: schema therapy modes, ego-state therapy, dialogical self theory (Hermans), the plural self in narrative psychology
   - whether gentle "a part of you…" phrasing is appropriate for a non-clinical AI, or whether it implies therapy

   **Cognitive-behavioural and third-wave therapies:**
   - CBT (Beck): its huge evidence base; mechanism debates such as whether cognitive change is the active ingredient; components (e.g. Longmore & Worrell)
   - Socratic questioning in CBT (evidence on its role)
   - ACT and relational frame theory (values, defusion)
   - DBT skills
   - metacognitive therapy (Wells) on worry about worry
   - behavioural activation

   **Question-based and dialogic approaches.** These matter most for Spiral, because Spiral only asks questions:
   - Motivational Interviewing (Miller & Rollnick): open questions, reflections, evoking the person's own reasons; meta-analyses
   - Solution-Focused Brief Therapy (scaling and "miracle" questions; evidence)
   - Clean Language (David Grove): non-leading questions; very relevant to Spiral's no-leading-question rule; evidence is thin
   - Focusing (Gendlin) and the "felt sense"
   - coaching psychology (GROW; evidence from coaching meta-analyses, e.g. Theeboom et al. 2014; Jones et al. 2016)
   - Socratic dialogue in philosophy
   - narrative therapy (externalising)

   **Meaning, identity and development:**
   - narrative identity (McAdams)
   - meaning-making (Park)
   - logotherapy (Frankl)
   - existential psychology (Yalom's givens; terror management theory, with its replication issues)
   - Self-Determination Theory (Deci & Ryan)
   - Kegan's constructive-developmental theory (socialised → self-authoring mind; closely related to "is this yours or handed to you?")
   - attachment theory in adults
   - self-concept clarity

   **Non-Western and Indian frameworks:**
   - Yoga psychology and the Yoga Sutras (citta vritti)
   - the Bhagavad Gita on svadharma vs paradharma (one's own duty vs another's: a direct cultural bridge to "is this yours or handed to you?") and nishkama karma
   - Buddhist psychology (dukkha, non-self, mindfulness, and the evidence on mindfulness-based interventions)
   - Ayurvedic concepts used in Indian self-talk (treat as cultural, not clinical)
   - indigenous and collectivist models of self (e.g. Markus & Kitayama; Indian psychology scholarship such as Kakar and Sinha)
   - Ubuntu and relational selfhood

   For each, explain how to reference it respectfully, without appropriation or religious framing, and how it lands with secular, religious, Hindu, Muslim, Christian, Sikh, Buddhist, Jain, atheist and other users.
3. **Contested and debunked ideas Spiral must never repeat.** For each give a one-line status:
   - left-brain/right-brain personalities
   - learning styles
   - MBTI as a validated typology
   - Maslow's pyramid as an empirical hierarchy
   - ego depletion
   - power posing
   - the "10,000-hour rule"
   - the five stages of grief as a fixed sequence (Kübler-Ross misuse)
   - "trauma stored in the body" overclaims
   - "dopamine detox"
   - polyvagal claims beyond the evidence
   - the "lizard brain" (triune brain)
   - "we only use 10% of our brain"
   - "Blue Monday"
   - "attachment styles" used as fixed labels
4. **Boundaries:**
   - **Scope of practice:** where self-inquiry ends and therapy begins. Draw on professional ethics codes (APA, BPS, RCI in India, the ICF coaching code) and on the coaching-vs-therapy boundary literature.
   - Which techniques are safe to deliver self-guided by an AI (open questions, reflection, values clarification, scaling, mild reframing)?
   - Which are off-limits (trauma processing, exposure, parts "unburdening", diagnosis, medication, deep regression, anything that destabilises without containment)?
   - The "therapeutic misconception" risk, and parasocial attachment to AI.
   - Personal-boundaries psychology as a user theme: what the research says on boundary-setting with family and work, framed so it fits collectivist cultures.
5. **Map theory to Spiral's mechanics.** For each mechanic: which theories support it, how strong the evidence is, the risks, and design refinements.
   - the 10-hour overnight gap (consolidation, incubation, belief updating)
   - the Bridge (prediction error and gentle surprise; MI-style reflection)
   - "I don't know" handling (uncertainty and precision; avoidance vs disorientation)
   - the invisible pattern layer (schemas, priors, parts)
   - "Is this yours, or was it handed to you?" (Kegan, SDT, svadharma, internalised vs integrated regulation)
   - the Day 5 synthesis (narrative identity; the Barnum risk)
   - "In your words" priorities (MI change talk; implementation intentions)
   - an optional breath or settling moment before heavy questions (autonomic regulation; evidence for very brief practices)
   - lifetime memory (narrative continuity)
6. **Spiral's Theory of Change:** a logic model running inputs → mechanisms → short-term outcomes (clarity, reduced decisional conflict) → medium-term outcomes (aligned decisions, less rumination) → long-term outcomes (self-authorship, resilience at future turning points). List the assumptions at each step, testable hypotheses, and how each could be measured (link to Study 11 if attached). Include the ways Spiral could cause harm, and the guardrail for each.
7. **Inclusion.** How well do these theories hold across cultures, genders, sexualities, neurotypes (e.g. interoception differences in autism; breathwork and panic or trauma) and disabilities (e.g. breath practices for people with respiratory conditions)? Note where a theory carries WEIRD or heteronormative assumptions, and how to adapt it.

**REQUIRED SECTIONS** (for this study)
1. Evaluation of the founder's metaphor: what holds, what breaks
2. A refined "mind stack" for Spiral (diagram in Mermaid, plus a layer-by-layer table: layer, theories, evidence grade, interactions, whether Spiral touches it)
3. Theory deep-dives (one table per family: claims, evidence, critiques, borrow / don't borrow)
4. Contested and debunked ideas list
5. Boundaries: scope of practice, allowed vs off-limits techniques, ethics codes
6. Theory → mechanics map, with refinements
7. Spiral Theory of Change (logic model, assumptions, hypotheses, measures, harms and guardrails)
8. Cross-cultural and inclusion review of the theories
9. A plain-language "how Spiral works" explanation for users, grounded in the evidence and with no overclaiming

---

### STUDY 03 — Target audience, habits and consumer behaviour

**ROLE:** You are a consumer insights lead and behavioural scientist for digital products, experienced in cross-cultural consumer behaviour across India, the US and Europe.

**OBJECTIVE:** Define exactly who Spiral is for in each market and what they do today: their habits, digital behaviour, help-seeking journeys, trust in AI, willingness to pay, and whether they would commit to a paced 5-day format. Also define who Spiral is NOT for.

**QUESTIONS TO ANSWER**
1. **Segment candidates.** Segment by life event, life stage, market, culture (self-construal), income, digital fluency and readiness. Profile:
   - India: metro vs tier-2 cities, first-generation professionals, family-embedded young adults, the diaspora and NRIs
   - US: Gen Z and millennials, laid-off tech and corporate workers, people divorcing in their 30s–40s
   - Europe: NL, DE, UK, including expats and migrants
2. **Help-seeking per market.** Who do people turn to first when life breaks: friends, family, partner, religion or spiritual leaders, astrologers (important in India), therapists, career counsellors, Google, Reddit, YouTube, Instagram, ChatGPT and other AI assistants? Map the journey from trigger to action. What are the barriers (cost, stigma, time, "not sick enough", language, privacy)? Include mental-health literacy and service-use rates (e.g. India's NMHS treatment gap).
3. **Digital habits:**
   - daily app usage and preferred times of day (is night-time rumination a real pattern?)
   - typical session lengths
   - tolerance for notifications
   - email vs WhatsApp vs push notifications as return channels, especially in India
   - language preferences (English, Hinglish, regional languages)
   - how much people use voice notes vs typing
4. **AI trust and use for personal and emotional topics.** What share of people in each market use ChatGPT, Gemini, Claude, Character.ai and similar tools for advice, emotional support or therapy-like conversations? How much do they trust them, and what privacy fears do they have about AI reading personal reflections? How does this vary by age and gender? Use recent surveys (Pew, APA, YouGov, Common Sense Media, Kantar or other India-specific sources, academic studies).
5. **Self-reflection behaviour:**
   - how many people journal
   - the popularity of personality tests (MBTI-style tests, Enneagram, CliftonStrengths)
   - astrology and tarot apps (e.g. Co-Star) as a proxy for appetite for reflection, especially in India
   - self-help books, podcasts and "therapy-speak" on social media
6. **Engagement benchmarks:**
   - D1/D7/D30 retention for wellness and journaling apps (e.g. Baumel et al. 2019, JMIR)
   - completion rates for multi-day programmes (email courses, 5-day challenges, 30-day programmes)
   - would people complete 5 sessions with a forced 10-hour gap, and what predicts completion?
7. **Willingness to pay per market** for self-knowledge artifacts and reflection tools:
   - one-time vs subscription preferences and subscription fatigue
   - Indian payment behaviour (UPI, small tickets, freemium expectations, price sensitivity)
   - US and European behaviour
8. **Jobs-to-be-done for each segment:** functional, emotional and social jobs; the moments when people "hire" and "fire" a product; forces of progress (push, pull, anxiety, habit).
9. **Consumer psychology levers relevant to adoption,** each with replication status and an ethical-use note:
   - trust signals
   - social proof
   - the privacy calculus
   - the curiosity gap
   - the Zeigarnik effect (check its replication)
   - the endowment and IKEA effects (relevant to "In your words")
   - the peak-end rule (relevant to the Day 5 synthesis)
   - commitment and consistency
   - reciprocity
   - the Barnum/Forer effect (a risk for the synthesis)
10. **Who Spiral is NOT for** (exclusion criteria) and why: for example people in acute crisis, minors, people wanting advice or a companion, people wanting therapy.
11. **A primary research kit** to validate all of the above:
    - a screener
    - a 45-minute interview guide (12–15 open, non-leading questions)
    - a survey (about 20 questions) with sample-size targets per market
    - a plan for recruiting people who have recently been through each life event, ethically

**REQUIRED SECTIONS** (for this study)
1. Segment landscape (table with size signals)
2. Persona profiles: 8–10 personas across India, the US and Europe and across life events. Give each one: event, trigger, readiness stage, daily habits, channels, help-seeking path, barriers, willingness to pay, trust in AI, an individualist and a collectivist reading, and paraphrased evidence.
3. Help-seeking journey maps per market
4. Digital and AI behaviour data table per market
5. Jobs-to-be-done and forces of progress
6. Engagement and completion benchmarks
7. Willingness-to-pay patterns per market
8. Consumer psychology levers: ethical use vs exploitative use
9. Not-for list and exclusion criteria
10. Primary research kit

---

### STUDY 04 — Competitor and alternatives analysis

**ROLE:** You are a competitive intelligence analyst for consumer health, wellness and AI apps across India, the US and Europe.

**OBJECTIVE:** Map every direct competitor, indirect competitor and substitute in each market. Cover pricing, positioning, features, reviews, safety and data practices, and gaps. Find the white space and test Spiral's claimed moat.

**QUESTIONS TO ANSWER**
1. **Build a universe of at least 40 alternatives,** and verify each still operates in late 2026. Examples to check (find more):
   - AI journaling and reflection: Rosebud, Mindsera, Reflectly, Stoic, Day One (AI features), Apple Journal, Life Note, Untold, others
   - AI mental-health apps: Ash (Slingshot AI), Wysa, Woebot (current status), Youper, Earkick, Sonia, Pi
   - Meditation and wellbeing: Headspace (including its AI companion), Calm
   - Coaching: BetterUp, CoachHub, Ezra
   - Self-knowledge: 16Personalities, CliftonStrengths, Enneagram apps, The Pattern, Co-Star
   - Life-event specific: breakup apps (e.g. Mend), grief and loss apps and services, divorce support, layoff and outplacement services (e.g. LHH, Careerminds)
   - Retrospection and memory: 10Q, StoryWorth
   - India: Amaha (InnerHour), Wysa, YourDOST, MindPeers, Evolve, Lissun, others
   - General AI as a substitute: ChatGPT, Gemini, Claude, Character.ai, Replika
   - Offline substitutes: therapists, career counsellors, astrologers, religious leaders, friends and family, books
2. **For each alternative:** markets served, category, business model, prices per market, funding, user or download estimates (with source), ratings, core mechanic, how it uses AI, its safety approach, any clinical claims, and data practices. Use privacy policies and independent reviews such as Mozilla's *Privacy Not Included*. Note any controversies.
3. **Review mining** for the top 12–15: App Store, Google Play, Reddit and Trustpilot. Find the top praised and complained-about themes, paraphrased examples, and specific unmet needs. Pay special attention to complaints about endless engagement, generic AI output, privacy, paywalls, and feeling worse afterwards.
4. **Positioning maps,** presented as tables with coordinates:
   - structured ↔ open-ended × finite ↔ endless
   - clinical ↔ self-inquiry × AI-led ↔ human-led
   - price × depth
5. **Feature matrix** comparing the alternatives on Spiral's mechanics:
   - paced gaps between sessions
   - an overnight Bridge line
   - an invisible pattern layer
   - cultural dual-coding
   - lifetime memory across journeys
   - ends by design
   - safety screening before AI
   - no advice
   - user-authored priorities
6. **Pricing benchmark table** per market (India, US, EU/UK).
7. **Porter's Five Forces** for Spiral's category.
8. **Threats:** big AI labs adding guided reflection or "projects" features; Apple Journal suggestions; funded companion apps moving into structured programmes. What would a funded competitor need to copy Spiral, and how fast could they do it?
9. **Lessons from failures and regulatory actions,** for example FTC v. BetterHelp (2023, data sharing), Cerebral, the Italian Garante's action against Replika, lawsuits against Character.ai, and app shutdowns. What should Spiral do differently?

**REQUIRED SECTIONS** (for this study)
1. Competitor universe table (40+ rows)
2. Deep profiles of the 12 most relevant
3. Review-mining findings and unmet needs
4. Positioning maps
5. Feature matrix
6. Pricing benchmarks per market
7. Porter's Five Forces
8. Threat assessment and copy-ability
9. Lessons from failures and regulatory actions
10. White space and an honest moat assessment

---

### STUDY 08 — Regulation, clinical safety and app store policy

**ROLE:** You are a technology lawyer and digital mental-health clinical-safety specialist covering India, the US, the EU and the UK. This is research, not legal advice. Flag clearly wherever qualified counsel is needed.

**OBJECTIVE:** Identify every law, regulation, platform policy and clinical-safety standard that applies to Spiral. For each, set out what Spiral must do, by when, and at what cost.

**QUESTIONS TO ANSWER**
1. **Medical-device boundary.** Could Spiral count as a medical device or software as a medical device in any market? Check the FDA's general wellness guidance (latest version), EU MDR Rule 11, the UK MHRA, and India's CDSCO and Medical Devices Rules. Which claims, features or words would tip Spiral into regulated territory? Produce a do/don't list of claims.
2. **AI-specific law:**
   - **EU AI Act:** Article 5 prohibited practices (manipulative techniques; exploiting vulnerabilities); Article 50 transparency duties (disclosing AI interaction and AI-generated content); emotion-recognition provisions. Give the application timeline and any 2025–2026 changes or delays (e.g. the "digital omnibus").
   - **US state laws on AI in mental health:** for example Illinois (2025), Nevada, Utah, California's companion-chatbot law, and New York. Check the current status and details of each.
   - **US federal:** FTC actions and inquiries into AI companions and chatbots (2025–2026).
   - **India:** IT Rules amendments and MeitY's AI governance guidance (2025–2026).
3. **Privacy:**
   - **India:** DPDP Act 2023 and the DPDP Rules (check notification date and phased timelines). Cover consent and notice, purpose limitation, children and age-gating, breach notification, cross-border transfers, Significant Data Fiduciary criteria, and consent managers.
   - **EU GDPR:** Article 9 special-category data (does inferred psychological or mental-state data count as health data?), when a DPIA is required, explicit consent, Article 22 profiling, data minimisation, whether a DPO is needed, and the Article 27 EU representative for non-EU companies. Plus UK GDPR.
   - **US:** FTC Act Section 5; the Health Breach Notification Rule (2024 amendments covering health apps); Washington's My Health My Data Act and similar state laws (Nevada, Connecticut); CCPA/CPRA rules on sensitive personal information; COPPA.
   - **Cross-border transfers:** EU→US (Data Privacy Framework status), EU→India, India→anywhere.
4. **Consumer protection:** dark patterns (India CCPA 2023 guidelines, EU DSA and UCPD, US FTC); refunds; the EU 14-day withdrawal right for digital content and how a lawful waiver works; auto-renewal laws if a subscription is ever used.
5. **Accessibility law:** does the European Accessibility Act (in force since June 2025) apply to Spiral, including the microenterprise exemption? Also the ADA and web accessibility case law in the US, and India's RPwD Act and GIGW guidelines.
6. **App store policies:**
   - **Apple:** App Review Guidelines on medical and health apps, data collection, health data, user-generated and AI content, in-app purchase rules for digital goods, and the extra scrutiny given to mental-health apps.
   - **Google Play:** the Health apps policy, the Data safety form, the AI-generated content policy, and the account-deletion requirement (both stores require in-app account deletion).
   - **New personal developer accounts:** the closed-testing requirement on Google Play (check the current number of testers and days).
   - **Age ratings and age assurance:** what each store requires.
7. **Clinical-safety standards and best practice:**
   - safe-messaging guidelines (WHO, Samaritans, AFSP, #chatsafe)
   - evidence on suicide-risk detection in non-clinical digital tools
   - verified crisis helplines per country, with the date verified: India (Tele-MANAS 14416 and others; check which are currently active), US 988, UK Samaritans 116 123, Netherlands 113 Zelfmoordpreventie (0800-0113), Germany (TelefonSeelsorge), and others
   - NHS DCB0129/DCB0160 clinical risk management
   - the NICE Evidence Standards Framework for digital health technologies
   - the APA app evaluation model
   - ORCHA-style assessments

   Also: what should a clinical advisor do for Spiral, and how do you recruit one (e.g. an RCI-registered clinical psychologist in India)? What does it typically cost?
8. **Liability and insurance:** how effective disclaimers are; duty-of-care arguments for AI tools; tech E&O and cyber insurance; incident-response and breach-notification duties in each market.
9. **IP and employment:** general guidance on IP-assignment and moonlighting clauses for founders building while employed; open-source licence compliance (MIT, Apache, GPL, font licences).
10. **How the choice of entity and jurisdiction affects compliance** (the entity decision itself is covered in Study 12).

**REQUIRED SECTIONS** (for this study)
1. Regulatory map: requirement × market × applies? × action × deadline × cost × needs a lawyer?
2. Medical-device boundary and a claims do/don't list
3. AI-law compliance plan
4. Privacy compliance plan: DPIA outline, consent flows, retention, user-rights handling, cross-border transfers
5. Consumer-protection and accessibility obligations
6. App store compliance checklist (Apple and Google)
7. Clinical-safety framework and a helpline resource file with verification dates
8. Liability and insurance
9. Pre-launch legal checklist, with items flagged "needs a lawyer"

---

### STUDY 01 — Market sizing, trends and timing (India, US, Europe)

**ROLE:** You are a senior market research analyst specialising in consumer digital health, wellness, self-improvement and AI products across India, the United States and Europe.

**OBJECTIVE:** Size and characterise the market Spiral would enter, judge whether the timing is right, and recommend which market to enter first and in what order.

**QUESTIONS TO ANSWER**
1. **Market boundaries.** Which categories does Spiral overlap: non-clinical digital mental wellness, self-improvement and personal development, journaling and reflection apps, AI companions and AI journaling, career guidance and coaching, personality and self-assessment, life-transition services (grief, divorce, job-loss support)? Which category would consumers mentally put Spiral in, and what does that mean for pricing and discovery?
2. **Size and growth by segment and market,** 2022–2030: mental wellness apps, the self-improvement market, AI journaling and companion apps, online coaching, personality assessments. Reconcile conflicting analyst figures, which vary wildly, and say which you trust and why.
3. **TAM / SAM / SOM for India, the US and Europe,** calculated two ways:
   - Top-down: spend in the relevant categories.
   - Bottom-up: adults aged 18–45 newly going through a qualifying life event each year (all events in Part A) × share digitally reachable × share open to an AI self-inquiry tool × share willing to pay × price.

   Show every assumption and give conservative, base and optimistic scenarios.
4. **Enabling conditions per market:**
   - smartphone and internet penetration
   - Android vs iOS share
   - digital payment adoption (UPI, cards, iDEAL/Wero, Apple Pay)
   - per-capita spend on apps and on wellness
   - English-language and Hinglish internet usage in India
5. **Demand drivers and trends,** with data:
   - AI use for personal and emotional topics
   - loneliness
   - the therapy access gap (psychologists per 100,000 people; cost and waiting times in each market)
   - shifts in mental-health stigma
   - "quarter-life crisis" discourse
   - tech and corporate layoffs 2023–2026
   - divorce and separation trends
   - migration
   - burnout
   - the backlash against engagement-maximising apps and AI companions
   - tightening regulation of AI in mental health
6. **PESTLE analysis** for each of India, the US and Europe.
7. **Funding, M&A and shutdowns** in adjacent spaces, 2023–2026: who raised, who exited, who shut down (for example Woebot's consumer app), and what investors and analysts say about the category.
8. **Timing.** Why now, and why not now? Is there a window, and what could close it (for example big AI labs adding guided reflection features, or regulation)?
9. **Market entry sequencing.** Score India, the US, the UK, the Netherlands and Germany on size, willingness to pay, likely cost to acquire a customer, regulatory burden, competition intensity, cultural fit with Spiral's dual-coded design, and the founder's advantage (an India-rooted solo founder who may live in the Netherlands). Recommend a sequence.

**SEED SOURCES** (verify before citing):
- WHO Mental Health Atlas (latest edition)
- India National Mental Health Survey 2015–16 (NIMHANS), and any newer national survey
- Global Wellness Institute reports
- Pew Research Center and YouGov surveys on AI use
- Harvard Business Review, "How People Are Really Using Gen AI in 2025" (Zao-Sanders)
- RevenueCat "State of Subscription Apps"
- Sensor Tower / data.ai category reports
- BLS (US), Eurostat, CBS (NL), ONS (UK), PLFS and CMIE (India) for labour data

**REQUIRED SECTIONS** (for this study)
1. Market definition and category placement
2. Size and growth by segment and market (with a reconciliation table)
3. TAM/SAM/SOM calculations for IN, US and EU/UK (top-down and bottom-up, 3 scenarios)
4. Enabling conditions table per market
5. Demand drivers and trends (with data)
6. PESTLE × 3 markets
7. Funding, exits and shutdowns 2023–2026
8. Timing assessment
9. Market entry scorecard and recommended sequence

---

### STUDY 09 — Design psychology, UX and design language

**ROLE:** You are a principal product designer and consumer psychologist specialising in trauma-informed, accessible design for mental-wellness products used across India, the US and Europe.

**OBJECTIVE:** Produce evidence-based UX principles, journey patterns and a complete design language. The design should bring stability, comfort and clarity to people who feel overwhelmed, help them see clearly through strong emotions, and protect them from abrupt, harmful decisions. It must do all of this without manipulation and without paternalism.

**QUESTIONS TO ANSWER**
1. **The user's state.** How do stress and strong emotion change attention, working memory, reading and decision-making (e.g. Arnsten 2009, Nature Reviews Neuroscience, on stress and prefrontal function; affect labelling, Lieberman et al. 2007)? Treat ego depletion and decision fatigue with care given replication failures. What does this imply for screen density, copy length, number of choices per screen and pacing? Build a user-state model, for example "steady / heavy / overwhelmed / acute", with design rules for each state.
2. **Trauma-informed design.** Cover SAMHSA's six principles and digital frameworks such as Chayn's trauma-informed design principles. Apply them to each key screen: onboarding, the question screen, "I don't know", the Bridge, the locked gap, the safety pause, the synthesis, the paywall, deletion.
3. **Colour, with an honest look at the evidence:**
   - Elliot & Maier 2014 (Annual Review of Psychology)
   - Jonauskaite et al. 2020 (Psychological Science; colour–emotion associations across 30 nations)
   - Wilms & Oberfeld 2018 (hue, saturation, brightness and arousal)

   Separate robust findings (e.g. saturation and brightness affect arousal) from popular myths. Cover cultural colour meanings in India, the US and Europe (white and mourning in India, red as auspicious, and so on). Then:
   - recommend palette principles
   - propose 2–3 candidate palettes with hex codes, light and dark modes, semantic colours (including a safety-state colour that is not alarm red), computed WCAG contrast ratios, colour-blind checks, and the rationale for each
4. **Typography and readability:**
   - evidence on font size, line length and line height for comprehension under stress
   - the serif vs sans-serif evidence (weak)
   - dyslexia-friendly choices
   - future support for Devanagari and Tamil scripts
   - 2–3 candidate free font pairings (e.g. from Google Fonts), with licence and Indic coverage
   - a type scale
5. **Motion:** calming durations and easing; breathing-paced animation (with evidence); vestibular safety and prefers-reduced-motion; avoiding motion that grabs attention.
6. **Protective friction and decision safety:**
   - choice architecture and its ethics (Thaler & Sunstein; "sludge")
   - friction as protection (cooling-off periods; the evidence behind "sleep on it")
   - decision aids that reduce decisional conflict
   - premortems and "would you still choose this in a month?"
   - where protective friction ends and paternalism begins
   - autonomy-supportive design (Self-Determination Theory; the METUX model, Peters, Calvo & Ryan 2018)

   Specify concrete patterns for the Day 5 "In your words" priorities, so that they are reflective rather than impulsive.
7. **Finite, humane design vs engagement design:**
   - evidence of harm from engagement-optimised wellness apps
   - designing good endings (the peak-end rule)
   - evidence on notification frequency, timing and interruption cost
   - why Spiral does not need habit formation (and what habit research such as Lally et al. 2010 implies)
8. **Trust, AI transparency and over-trust:**
   - privacy UX (just-in-time consent, plain-language data labels)
   - how to label AI-generated lines
   - "Did this land?" feedback patterns
   - automation bias and the Barnum/Forer effect: how hedged language affects perceived accuracy and over-trust
   - patterns that keep the person as the authority on their own life
9. **Onboarding:** time to first value; progressive disclosure; presenting safety disclosures and "not therapy" statements without frightening people; age-gate UX; anonymous start then saving the journey.
10. **Accessibility:**
    - WCAG 2.2 AA as the minimum, with targets for AAA text contrast
    - screen readers and font scaling
    - cognitive accessibility (W3C COGA, "Making Content Usable")
    - performance budgets for low-end Android phones and slow networks in India
11. **Platform conventions:** Material 3 vs Apple HIG vs a custom calm system; patterns for a single-path flow (do you need tabs at all?); one question per screen vs several, with evidence; text input comfort on mobile; voice input later.
12. **Microcopy:**
    - tone for each emotional state
    - words to avoid (clinical terms, absolutes, "should")
    - writing for Indian English and Hinglish readers
    - error messages that never blame
    - safety-pause copy aligned with safe-messaging guidelines
13. **Iconography and illustration:** abstract vs human illustration; cultural representation; avoiding "sad stock photo" tropes; candidate icon sets (Lucide, Phosphor) and styles.

**REQUIRED SECTIONS** (for this study)
1. User-state model and design rules for each state
2. Trauma-informed principles applied screen by screen
3. Colour evidence review and 2–3 palette candidates (hex, light/dark, semantic, contrast, rationale)
4. Typography system (pairings, scale, line heights, Indic support)
5. Spacing, grid and layout system (mobile-first)
6. Motion guidelines
7. Protective friction and decision-safety patterns
8. Ethical persuasion vs dark patterns, side by side
9. Notification and ending design
10. AI transparency and anti-over-trust patterns
11. Onboarding patterns
12. Accessibility and performance specification
13. Microcopy and voice by emotional state, with examples
14. Illustration and iconography direction
15. 3–5 design principles with rationale
16. Component inventory for the MVP, with the states each component needs

---

### STUDY 10 — Tech, platform, infrastructure, security and AI architecture

**ROLE:** You are a principal engineer and security architect with expertise in web and mobile platforms, privacy engineering and LLM systems, advising a solo founder who builds with AI coding tools.

**OBJECTIVE:** Choose the platform(s), stack, infrastructure, security model and AI architecture. They must be safe, ready to scale to millions of users, cheap at thousands, and maintainable by one person. Be explicit that no system is unhackable. Design to prevent breaches, and to contain any breach so it exposes as little as possible.

**QUESTIONS TO ANSWER**
1. **Platform.** Compare:
   - a PWA
   - native Android (Kotlin / Jetpack Compose)
   - cross-platform (Flutter, React Native / Expo, Capacitor)
   - a PWA wrapped as a Trusted Web Activity for Google Play
   - iOS

   Evaluate each on:
   - device share in India, the US and Europe
   - performance on low-end Android phones
   - offline support
   - push notifications (including iOS web push limits)
   - store discoverability
   - store fees vs web payments
   - app-review risk for mental-wellness apps
   - effort for a solo developer

   Recommend a platform and a sequence.
2. **Frontend and backend:** Next.js (App Router, server actions, route handlers) vs alternatives; edge vs Node runtime; API design.
3. **Database and backend platform:** Supabase (Postgres, row-level security, regions including Mumbai and Frankfurt) vs Firebase/Firestore vs Neon vs AWS RDS. Cover data residency under DPDP and GDPR; fit with a person-rooted relational schema; backups and point-in-time recovery; and pricing at 1k / 10k / 100k / 1M monthly active users.
4. **Hosting and jobs:** Vercel vs Cloud Run vs Fly.io vs Render vs AWS; regions, cost, cold starts. Background jobs and precise scheduling for "your next session is ready" emails: pg_cron, Supabase cron, Upstash QStash, Inngest, Cloud Tasks.
5. **Authentication:**
   - magic links
   - passkeys / WebAuthn
   - SMS or WhatsApp OTP in India (costs)
   - upgrading an anonymous user to a registered one
   - session security

   Compare providers: Supabase Auth, Clerk, Auth.js, Firebase Auth.
6. **Encryption and privacy engineering:**
   - TLS 1.3
   - encryption at rest
   - application-level envelope encryption with a separate data key for each user, wrapped by a KMS (AWS KMS, GCP KMS; check the current status of Supabase Vault and pgsodium)
   - crypto-shredding for deletion, and handling deleted data that still sits in backups
   - key rotation
   - trade-offs of field-level encryption for analytics and support
   - why end-to-end encryption is incompatible with server-side AI, and confidential-computing options
   - pseudonymisation
   - logging without any user content
7. **Security:**
   - OWASP ASVS (recommend a level)
   - the OWASP Top 10
   - the OWASP Top 10 for LLM Applications (2025): prompt injection, sensitive information disclosure, improper output handling, and the rest
   - a full STRIDE threat model for Spiral
   - rate limiting, bot protection (e.g. Cloudflare Turnstile), CSP and security headers
   - secrets management
   - dependency scanning (Dependabot, OSV), SAST (CodeQL, Semgrep), DAST (OWASP ZAP)
   - affordable penetration-testing options
   - an incident response plan
   - when SOC 2 or ISO 27001 becomes worth it
8. **AI architecture:** compare Gemini (current Flash and Pro tiers), OpenAI, Anthropic Claude, and open-weight models (Gemma, Llama, Qwen) on:
   - quality of reflective, non-advising writing
   - multilingual input (Hinglish, Tanglish, transliterated Hindi and Tamil)
   - safety-classification ability
   - latency
   - current price per million tokens
   - data retention and training terms (zero-retention options; differences between AI Studio and Vertex AI terms; regional processing)
   - rate limits

   Then design:
   - tiered routing between models
   - structured outputs (JSON schema) with validation and repair
   - retries, timeouts and fallbacks (503s, malformed JSON)
   - prompt versioning
   - eval tooling (promptfoo, Inspect, custom)
   - cost per journey, with token maths
9. **Safety classifier:** compare an LLM used as a classifier, moderation APIs, Llama Guard, ShieldGemma and keyword/regex rules for multilingual self-harm phrases, plus ensembles. Cover the literature on how well multilingual self-harm detection works; latency budgets; failing closed (a timeout is treated as "concern", never "none"); and a human review queue.
10. **Email and notifications:** Resend, Postmark, SES; costs and rules for the WhatsApp Business API (Meta Cloud API, Gupshup); web push; deliverability (SPF, DKIM, DMARC).
11. **Payments integration:** webhooks for Razorpay, Stripe and Paddle; idempotency; an entitlement model; refunds.
12. **Observability:** Sentry, PostHog (EU cloud or self-hosted), OpenTelemetry, uptime monitoring and a status page, and redacting content from logs.
13. **Development workflow:**
    - GitHub, trunk-based development, GitHub Actions CI/CD, preview deployments, separate dev/staging/prod environments
    - database migrations (Supabase CLI)
    - testing pyramid (Vitest, Playwright)
    - strict TypeScript and Zod
    - linting (ESLint or Biome)
    - Architecture Decision Records
    - guardrails for AI coding agents (Antigravity, Claude Code): no secrets in code, code review, tests required
14. **Scalability:** what breaks at 10× and 100× (database connections and pooling, AI rate limits, queues, caching); a cost model at 1k / 10k / 100k / 1M monthly active users.
15. **Reference architecture:** a modular monolith. Define the module boundaries (identity and consent, journey engine and gap clock, question bank, safety, AI orchestration, Bridge and synthesis, memory, payments and entitlements, notifications, analytics, admin and human review), with the responsibilities and interfaces of each. Draw it as Mermaid diagrams.
16. **Maintenance for a solo founder:** dependency updates, model deprecations, backup-restore drills, on-call without a team, runbooks.

**REQUIRED SECTIONS** (for this study)
1. Platform decision matrix and recommended sequence
2. Stack options matrix and recommendation
3. Reference architecture (Mermaid) with each module's responsibilities and interfaces
4. Person-rooted data model sketch (entities, keys, encryption per field)
5. Encryption and key-management design, including crypto-shredding
6. STRIDE threat model, with controls mapped to OWASP ASVS and the OWASP LLM Top 10
7. AI provider comparison and routing design
8. Safety-classifier design (fail-closed)
9. Cost model from 1k to 1M monthly active users
10. Scalability limits and mitigations
11. Development workflow and CI/CD
12. Testing strategy (unit, integration, end-to-end, evals, adversarial safety)
13. Observability
14. Maintenance runbook outline
15. List of Architecture Decision Records to write

---

### STUDY 05 — Monetisation, pricing and ethical conversion

**ROLE:** You are a pricing strategist and behavioural economist experienced in ethical consumer monetisation across emerging and developed markets (India, the US, Europe).

**OBJECTIVE:** Decide how Spiral can make money sustainably without exploiting distress: the business model, prices per market, paywall design, payment rails, and conversion flows that are positive and free of dark patterns.

**INPUTS:** If reports from Studies 01–04 or 08–10 are attached, use them as inputs, cite them as [Study NN], and resolve any conflicts explicitly. If they are not attached, research independently.

**QUESTIONS TO ANSWER**
1. **Evaluate each candidate model:**
   - per-journey one-time purchase
   - the current freemium unlock
   - monthly or annual subscription
   - pay-what-you-can with a floor
   - "pay if it helped" after the value is delivered
   - bundles or credits
   - gifting a journey
   - sponsored access (employers, universities, NGOs, insurers)
   - B2B2C channels: outplacement firms for laid-off workers, HR wellbeing, university career services, mediators, bereavement organisations (review each for ethics)
   - an "Archive" tier for lifetime features
   - pay-it-forward or donations

   Score each on revenue potential, fit with "designed to end", ethics, operational complexity for a solo founder, and fit with India, the US and Europe. Give real examples and evidence for each.
2. **Willingness-to-pay evidence per market** for comparable products: CliftonStrengths reports, 16Personalities premium, Co-Star, The Pattern, StoryWorth, coaching sessions, and the cost of a therapy session in each market.
3. **Regional and PPP pricing.** Price anchors; charm pricing in India (₹299, ₹399 or ₹499?); how price signals quality in wellness; decoy effects (with an ethics note); currency display and local payment expectations.
4. **Paywall placement evidence:**
   - before vs after value is delivered
   - free trial vs freemium conversion benchmarks (e.g. RevenueCat and Adapty reports for the Health & Fitness category)
   - hard vs soft paywalls
   - conversion benchmarks for one-time unlocks
   - design an experiment comparing Spiral's two candidate positions (after Day 5 vs after Day 1, with the paid extras still delivered on Day 5)
5. **Ethics and law of monetising distress:**
   - research on pricing for vulnerable consumers
   - "no paywall in distress states" as a design rule
   - refunds and guarantees
   - US: the FTC negative-option / "click-to-cancel" rule (check its 2025 court status) and state auto-renewal laws
   - EU: dark-pattern provisions in the Digital Services Act, the Unfair Commercial Practices Directive, the 14-day withdrawal right for digital content, and the status of the proposed Digital Fairness Act
   - India: the CCPA Guidelines for Prevention and Regulation of Dark Patterns (2023)

   Produce a compliance checklist covering all three.
6. **Positive conversion patterns** that respect autonomy: value first, transparent pricing, an honest preview of the paid artifact, honest social proof, gifting, "pay what feels fair", easy refunds. Include evidence on how trust affects conversion and lifetime value.
7. **Payment rails per market:**
   - India: UPI via Razorpay, Cashfree or PhonePe PG
   - Global: Stripe, and merchant-of-record services (Paddle, Lemon Squeezy)
   - Europe: iDEAL / Wero, SEPA
   - Wallets: Apple Pay, Google Pay
   - App store billing rules for digital goods: fees, small-business programmes, the outcome of US anti-steering litigation (Epic v. Apple, 2025), EU DMA alternative payments, and the status of the Competition Commission of India's orders on Google Play billing

   Compare fees, payout times, KYC requirements for a solo founder, and the simplest viable setup.
8. **Unit economics:** AI cost per journey at current model prices (Gemini Flash and Pro tiers plus alternatives; show the token maths), infrastructure, payment fees and taxes. Work out contribution margin per market and the conversion rate needed to break even.
9. **Recommendation:** the model, price points per market, the paywall experiment design, refund and guarantee policy, gifting, and when to introduce B2B.

**REQUIRED SECTIONS** (for this study)
1. Business model evaluation matrix
2. Willingness-to-pay evidence and price benchmarks per market
3. Pricing recommendation per market, with rationale
4. Paywall and conversion design: ethical flows, screen by screen
5. Dark-pattern compliance checklist (IN / US / EU)
6. Payment rails comparison and recommended setup
7. Unit economics model (formulas, assumptions and results table)
8. Experiments to run, with sample sizes and stop rules

---

### STUDY 06 — STP, positioning, 7Ps, brand and naming

**ROLE:** You are a brand strategist and marketing professor (STP, the 7Ps, positioning, cross-cultural branding) with deep experience in the wellness category.

**OBJECTIVE:** Produce Spiral's segmentation, targeting and positioning; a full 7Ps marketing mix per market; a brand platform with voice and tone; and a decision on the name.

**INPUTS:** If reports from Studies 01–05 or 08–10 are attached, use them, cite them as [Study NN], and resolve conflicts explicitly. Otherwise research independently.

**QUESTIONS TO ANSWER**
1. **Segmentation.** Use these bases: life event, life stage, culture and self-construal, market, readiness stage, motivation, willingness to pay and digital fluency. Build a segment matrix with size estimates. Score each segment's attractiveness on size, growth, accessibility, willingness to pay, safety burden, fit with Spiral's mechanics, and competition.
2. **Targeting.** Choose the beachhead segment for each market and the order of expansion. State who is deliberately excluded and why.
3. **Positioning:**
   - frame of reference: which category to claim (e.g. "self-inquiry", "reflection", "clarity", "life transitions"), with evidence on how consumers search and think
   - points of difference, points of parity, reasons to believe
   - a positioning statement per market
   - a perceptual map
   - a Blue Ocean ERRC grid (eliminate, reduce, raise, create)
4. **The 7Ps in detail, per market (India, US, Europe):**
   - **Product:** core, actual and augmented product
   - **Price:** link to Study 05 if available
   - **Place:** web, Google Play, App Store, partnerships, WhatsApp
   - **Promotion:** headline strategy
   - **People:** founder, advisors, clinical advisor, community; how each builds trust
   - **Process:** onboarding, the journey, support, safety
   - **Physical evidence:** design quality, artifacts, testimonials, reviews, privacy badges, credentials
5. **Brand platform:**
   - purpose, mission, vision (3–5 years) and values
   - personality (use archetypes only as a creative aid, and note their weak evidence base)
   - voice and tone guidelines, with examples and anti-examples for each emotional state, including distress
   - 10 tagline options, checked for cultural connotation in India, the US and Europe
6. **Name decision for "Spiral":**
   - connotations ("spiralling" = losing control; the spiral as a symbol of growth; religious and yoga meanings) in English, Hindi, Tamil, Dutch, German, French and Spanish
   - trademark searches (USPTO, EUIPO eSearch, WIPO Global Brand Database, IP India) in Nice classes 9, 41, 42 and 44
   - existing apps and companies called Spiral
   - domain and social handle availability
   - generate 20 alternative names with criteria and preliminary availability checks, flagged for a lawyer to verify
   - recommend: keep, add a qualifier, or rename
7. **Journey naming:** descriptive names ("Relationship ending") vs evocative ones ("The Ending"). What is the evidence on clarity at the moment of choosing? Recommend a naming register.
8. **Trust for a solo-founder mental-wellness brand:** founder-led vs brand-first; which trust signals matter most in each market.

**REQUIRED SECTIONS** (for this study)
1. Segmentation matrix with attractiveness scores
2. Targeting decision and expansion sequence
3. Positioning: statements per market, perceptual map, ERRC grid
4. 7Ps table per market
5. Brand platform
6. Voice and tone guide by emotional state
7. Tagline options with cultural checks
8. Naming study and recommendation
9. Journey naming register
10. Trust-signal plan

---

### STUDY 07 — Go-to-market, marketing and 12-month plan

**ROLE:** You are a go-to-market strategist and growth marketer for ethical, bootstrapped consumer apps in India, the US and Europe.

**OBJECTIVE:** Produce a launch plan and a month-by-month 12-month marketing plan for each market, covering channels, content, lifecycle messaging, budget, acquisition cost, KPIs and strict ethical guardrails for marketing to people going through life crises.

**INPUTS:** If reports from Studies 01–06 or 08 are attached, use them, cite them as [Study NN], and resolve conflicts. Otherwise research independently.

**QUESTIONS TO ANSWER**
1. **Channel analysis per market:**
   - organic social: Instagram, LinkedIn, YouTube and Shorts, TikTok (note it is banned in India), X, Threads, Reddit, Pinterest
   - SEO: estimate search demand for life-event queries such as "what to do after a layoff", "how to get over a breakup", "quarter life crisis", "feeling lost in career" and "grief after losing a parent", per market, using public tools and stated methods
   - newsletters and content
   - podcasts
   - communities
   - PR
   - Product Hunt and Hacker News
   - creator partnerships (with an ethics review of therapist-influencers)
   - partnerships: universities and alumni networks, outplacement firms, layoff communities, HR, NGOs, grief organisations, co-working spaces
   - referrals
   - paid ads
   - app store optimisation (ASO)
2. **Ad platform policies on sensitive targeting:** Meta's 2022 removal of detailed targeting on health and similar topics; Google's personalised-ads policy prohibiting targeting based on personal hardships. What can and cannot be done in each market?
3. **Ethical marketing guardrails:**
   - never target acute distress, never use fear or shame copy
   - apply safe-messaging guidelines (WHO, Samaritans, #chatsafe) to marketing
   - how to reach people in the "steady enough to reflect" window rather than the acute one
4. **Benchmarks per channel and market:** cost to acquire a customer, click-through and conversion rates for wellness and health apps; organic vs paid; what is feasible for a bootstrapped founder.
5. **Seasonality and moments per market:**
   - New Year
   - appraisal cycles (India: April to June)
   - layoff waves
   - graduation
   - wedding season
   - Valentine's Day
   - festive-season family pressure (Diwali)
   - January "fresh start" effects (Dai, Milkman & Riis research on temporal landmarks)
   - birthdays and anniversaries

   Note which so-called moments are pseudo-science (e.g. "Blue Monday").
6. **Launch playbook:**
   - pre-launch waitlist
   - private beta
   - launch-day tactics (Product Hunt, Show HN, Reddit rules per subreddit)
   - PR angles per market
   - the founder story
7. **Content strategy:**
   - content pillars, formats and cadence
   - shareable Bridge cards that never expose a person's answers (evidence from Spotify Wrapped and Co-Star on shareable personal artifacts)
   - an SEO topic-cluster plan per life event
   - user-generated content with consent and safety rules
8. **Lifecycle messaging:**
   - welcome
   - "your next session is ready" at gap completion
   - win-back at day +3 and day +30, then silence
   - the yearly Anniversary
   - the 30-day "did anything change?" email

   Compare email and WhatsApp in India (WhatsApp Business API rules and costs; email deliverability).
9. **Referral and virality loops that protect privacy:** gift a journey; a content-free silhouette share. What is the evidence on referral programmes in wellness?
10. **ASO for Google Play and the App Store** in the health and wellness category: keywords, screenshots, and policy limits on claims.
11. **The 12-month marketing plan,** month by month, for India, the US and Europe:
    - three budget scenarios: organic only (€0), about €200 a month, about €1,000 a month
    - KPI targets
    - founder hours per week required
    - tools (scheduling, email, design)
12. **Messaging framework:** headline, sub-claims and proof points per persona and market; ad-copy do's and don'ts.

**REQUIRED SECTIONS** (for this study)
1. Channel scorecard per market
2. Ad-policy constraints and ethical marketing guardrails
3. Benchmarks table (CAC, CTR, conversion) per channel and market
4. Seasonality calendar per market
5. Launch playbook
6. Content pillars and SEO cluster plan
7. Lifecycle messaging plan (email and WhatsApp)
8. Referral and virality design
9. ASO plan
10. 12-month month-by-month plan × 3 markets × 3 budget scenarios
11. KPI targets and founder time budget
12. Messaging framework

---

### STUDY 11 — Data, analytics and outcome measurement

**ROLE:** You are a product analytics lead and research methodologist specialising in privacy-first analytics and in measuring outcomes for digital wellbeing products.

**OBJECTIVE:** Define:
- what data Spiral collects, and what it never collects
- the metrics and event taxonomy
- dashboards and experimentation policy
- how to measure real-world benefit ethically, without drifting into clinical territory

**INPUTS:** If reports from Studies 03, 08 or 10 are attached, use them and cite them as [Study NN]. Otherwise research independently.

**QUESTIONS TO ANSWER**
1. **North Star.** Evaluate candidates, for example "journeys completed with at least one insight that landed", or "a 30-day 'something changed' reply". Define the input metrics and the anti-metrics (time in app, sessions per day) that Spiral must never optimise.
2. **Metrics for a finite product:** session completion, journey completion, drop-off by day, the share of overnight Bridge check-ins answered, return journeys over years, and Anniversary engagement. Give benchmarks where available.
3. **Event taxonomy:**
   - object_action naming
   - properties for each event
   - a strict rule that analytics events carry IDs, counts, lengths and timings only, never what the person wrote
   - which events need consent
   - server-side vs client-side tracking
4. **Privacy-first analytics tools:** compare PostHog (EU cloud or self-hosted), Plausible, Umami, Matomo, Fathom and GA4. Cover European data-protection authority rulings on GA4 (2022), cookie consent requirements under ePrivacy, cookieless options, and DPDP consent. Recommend one.
5. **Outcome measurement.** Evaluate short, validated instruments suitable for non-clinical self-inquiry, such as:
   - the Decisional Conflict Scale (O'Connor)
   - the Self-Reflection and Insight Scale (Grant et al. 2002)
   - the Self-Concept Clarity Scale (Campbell et al. 1996)
   - the Meaning in Life Questionnaire (Steger et al. 2006)
   - SWEMWBS
   - the Brief Resilience Scale

   For each, cover: licensing and cost, length, validation in India, and whether using it would push Spiral towards clinical territory. Then design a light pre/post and 30-day follow-up that doesn't burden users.
6. **Experimentation ethics with vulnerable users.** Draw lessons from the Facebook emotional-contagion study (Kramer et al. 2014, PNAS). What may be tested (paywall position, copy, layout) and what must never be tested (safety flows, crisis resources)? Cover sample sizes at small scale, Bayesian vs frequentist approaches, and holdouts.
7. **Safety monitoring metrics:** concern and acute rates; classifier precision and recall on human-reviewed samples; time to review; incidents.
8. **AI quality metrics:** Bridge rubric scores, insight-landed rate, misfire rate, clinical-label leakage, Bridges over 40 words, latency, and cost per journey.
9. **Dashboards and review rhythm** for a solo founder (weekly and monthly), and when to add a warehouse (BigQuery, ClickHouse, DuckDB/MotherDuck).
10. **Data governance:**
    - a data inventory and map
    - retention per data class
    - access control
    - separate, revocable consent for using anonymised answers in the evaluation set
    - re-identification risks in free text
    - minimum group sizes for any aggregate reporting

**REQUIRED SECTIONS** (for this study)
1. Metric tree: North Star → input metrics → guardrails and anti-metrics
2. Event taxonomy table: event, trigger, properties, contains user content? (must be "no"), consent tier, purpose
3. Data inventory and retention table
4. Analytics tool recommendation
5. Outcome measurement plan: instruments, timing, licensing, cultural validity
6. Experimentation policy: allowed vs forbidden tests
7. Safety and AI-quality monitoring
8. Dashboard specifications and review cadence
9. Data governance rules

---

### STUDY 12 — Business operations, entity, finance and projections

**ROLE:** You are a startup CFO, operator and cross-border business adviser for solo, bootstrapped founders working across India, the Netherlands/EU and the US. This is research, not legal or tax advice. Flag clearly wherever a professional is needed.

**OBJECTIVE:** Recommend:
- the business entity and jurisdiction
- payment and tax setup
- operations tooling
- a budget
- a 24-month financial model with scenarios
- funding and credit options
- a 12-month operating pipeline with gates and kill criteria

**INPUTS:** If reports from Studies 01, 03, 05, 07, 08 or 10 are attached, use them and cite them as [Study NN]. Otherwise research independently.

**QUESTIONS TO ANSWER**
1. **Entity options** for a solo founder who may live in India or the Netherlands:
   - **India:** sole proprietorship, OPC, LLP, Pvt Ltd; benefits of DPIIT Startup India recognition
   - **Netherlands:** eenmanszaak, BV; KvK registration; what holders of a highly-skilled-migrant residence permit may and may not do when running a business on the side (check IND rules)
   - **US:** a Delaware C-Corp (via Stripe Atlas, Firstbase or similar) or an LLC

   Compare setup and annual costs, compliance burden, access to payment processors, investor readiness and tax. Recommend by scenario.
2. **Payments and tax:**
   - India: GST on exported services and OIDAR; LUT for zero-rated exports; FEMA/RBI rules for receiving foreign payments (purpose codes, FIRC/e-FIRA)
   - EU: VAT OSS for digital services
   - US: sales tax on digital goods (state nexus)
   - merchant-of-record options (Paddle; Lemon Squeezy, now owned by Stripe; check current status) that take tax off the founder's hands
   - fees and payout times for each option
3. **Tools and banking per jurisdiction:**
   - accounting and bookkeeping: Zoho Books, Tally, Xero, Moneybird (NL), QuickBooks
   - invoicing
   - business bank accounts: Indian current accounts; Dutch options (bunq, Knab, ING); Mercury in the US
   - costs of each
4. **Budget.** The full monthly tool-stack cost at 0 / 1k / 10k users: hosting, database, AI, email, analytics, domain, Apple ($99 a year), Google ($25 one-off), legal templates, insurance, and trademark filing costs at IP India, EUIPO and USPTO.
5. **Financial model.** A 24-month projection with conservative, base and optimistic scenarios per market, covering:
   - sign-ups, completion, conversion, average revenue per paying user, repeat journeys
   - AI and infrastructure costs, payment fees, taxes, marketing spend
   - break-even
   - sensitivity analysis on the top 5 drivers

   Give it a structure (sheets, rows, formulas) that can be rebuilt in a spreadsheet. Ground every assumption in a cited benchmark or a labelled estimate.
6. **Funding and credits:**
   - bootstrapping
   - India grants: Startup India Seed Fund Scheme, state schemes (e.g. Karnataka, Kerala, Tamil Nadu)
   - Netherlands: RVO programmes, the Innovation Credit, the WBSO R&D tax credit
   - EU programmes (and whether they are realistic this early)
   - accelerators that accept solo founders (YC, Antler, Entrepreneur First, Google for Startups programmes)
   - cloud and AI credits (Google for Startups Cloud Program, Microsoft for Startups, AWS Activate; check current amounts)
   - angels and funds focused on wellbeing
7. **Solo operations:**
   - support tooling and templated triage
   - project management and documentation
   - release cadence
   - what to automate
   - what to outsource (legal, design review, clinical advisor, accounting) and typical costs per market
   - evidence on burnout among solo founders and how to prevent it
8. **Insurance:** cyber insurance and tech E&O; typical costs per market.
9. **The 12-month operating pipeline:** phases, gates, milestones, owners (founder plus contractors), budget per phase, a risk register, and kill/pivot criteria. Add a Lean Canvas and a SWOT.

**REQUIRED SECTIONS** (for this study)
1. Entity scenarios and recommendation
2. Payments and tax setup per scenario
3. Tools and banking
4. Monthly budget by scale
5. 24-month financial model: structure, assumptions table, scenario outputs, break-even, sensitivity
6. Funding, grants and credits
7. Solo operating model and outsourcing plan
8. Insurance
9. 12-month pipeline with gates
10. Lean Canvas
11. SWOT
12. Risk register
13. Kill and pivot criteria

---

**End of programme file. Begin with Run 1 (Study 02) now, unless you are resuming.**
