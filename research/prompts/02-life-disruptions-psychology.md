# SPIRAL v4 RESEARCH — STUDY 02: Life disruptions: incidence, psychology, recovery and decision-making

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on. Do not shorten it.

You are carrying out Study 02 of a 14-part research programme for Spiral, a product described in Part A. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Take as long as you need: depth and accuracy matter more than speed.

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

## PART B — YOUR TASK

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

**REQUIRED SECTIONS**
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

## PART D — OUTPUT FORMAT
Use exactly these headings, so the 12 reports can be merged later.

# Study 02 — Life disruptions: incidence, psychology, recovery and decision-making
Date · tool and model used · number of sources consulted · number verified

## 0. Executive summary
Up to 12 bullets. End each one with (Confidence: High / Medium / Low).

## 1–N. Study sections
The sections listed under "REQUIRED SECTIONS" in Part B, in that order. Number them.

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
  "study": "02",
  "title": "",
  "decisions": [
    {"id": "02-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
