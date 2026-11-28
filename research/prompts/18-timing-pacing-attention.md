# SPIRAL v4 RESEARCH — STUDY 18: Timing, pacing and attention

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on, or have Antigravity run it. Do not shorten it.

You are carrying out Study 18 of Spiral's research programme. Studies 01–15 are already complete. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Depth standard: at least 40 verified sources, and every required section written in full. Take as long as you need: depth and accuracy matter more than speed.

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

**ROLE:** You are a cognitive scientist specialising in attention, memory, spacing, incubation and sleep, who also has product-analytics experience with multi-day digital programmes across India, the US and Europe.

**OBJECTIVE:** Find the ideal timing for Spiral at every scale, based on evidence and on the attention and lives of its target users (18–35, all life events in Part A):
- how long a session should be
- how long to give a single question
- the gap between sessions (currently a minimum of 10 hours)
- how many days a journey should last
- the gap between whole journeys (repeat "spirals" over months or years)

Recommend defaults, adaptive rules and an ethical experiment to validate them.

**INPUTS:** Studies 01–15 are complete, and their reports are in `research/reports/`. Where relevant, use them and cite them as [Study NN] (especially 02, 03, 08, 09, 10, 13, 14 and 15). Resolve any conflicts explicitly.

**QUESTIONS TO ANSWER**
1. **Attention span: the real evidence.**
   - Debunk or confirm popular claims, such as the "8-second attention span / goldfish" statistic.
   - What does research show about sustained attention, mobile session lengths, reading on phones, and media multitasking in 18–35-year-olds?
   - How do stress, grief and anxiety change attention?
   - What changes for ADHD and other neurodivergent users?
   - What does this mean for session design?
2. **Session length and question count:**
   - evidence on the best length for reflective or self-guided sessions
   - fatigue and drop-off within a session
   - realistic time for typing an open answer on mobile, and the trade-off between answer length and depth
   - whether 15–20 minutes and 4–6 questions is right, too long or too short
   - whether optional short and long session modes would help
3. **Time per question.**
   - What does the evidence say about pausing before answering: response latency and depth, the value of a "take a breath before you answer" pause, and time pressure vs open time?
   - Unconscious-thought theory: Dijksterhuis 2006, and the failed replications and meta-analyses such as Nieuwenstein et al. 2015. What actually holds?
4. **The gap between sessions.** Evaluate the evidence for each candidate:
   - 6 hours
   - 10 hours (current)
   - 12–16 hours ("next morning")
   - 24 hours
   - 48 hours
   - a user-chosen time window
   - an adaptive gap based on journey tier or user state

   Using:
   - the spacing effect and optimal spacing (Cepeda et al. 2006 meta-analysis; Cepeda et al. 2008 on the gap-to-retention ratio)
   - incubation effects and incubation length (Sio & Ormerod 2009)
   - sleep and insight (Wagner et al. 2004) and sleep-dependent memory consolidation
   - memory reconsolidation windows in humans (and how contested they are)
   - the Zeigarnik effect for open loops (check recent meta-analytic status)
   - rumination risk for anxious users when a question stays open too long
   - momentum and decay in multi-day programmes: completion vs spacing in email courses, cohort courses, challenges and digital interventions
   - circadian rhythm and chronotype: morning vs evening reflection; night-time rumination; the "sleep on it" evidence
   - weekday vs weekend effects

   Also: **the maximum gap** before context and momentum fade, and when a gentle reminder helps rather than pressures.
5. **Journey length:** 3 vs 5 vs 7 sessions. Compare with evidence on single-session interventions (e.g. Schleider and colleagues' meta-analyses), brief interventions and multi-week programmes. Does depth need 5 sessions, or could a shorter journey work for some events and a longer one for heavier events?
6. **The gap between journeys:**
   - how long life transitions typically take to settle (use Study 02 if attached)
   - temporal landmarks and the fresh-start effect (Dai, Milkman & Riis 2014) as natural moments to return (birthdays, New Year, anniversaries)
   - evidence on yearly reflection rituals (e.g. 10Q-style annual questions)
   - avoiding dependency: should there be a minimum cooldown between journeys, and how long?
   - recommended return intervals and the Anniversary timing
7. **Notification timing** per market: when people read personal email, WhatsApp and push notifications; quiet hours; respecting sleep; cultural and religious calendars (Ramadan, Navratri, Diwali, Christmas, exam seasons); time zones for diaspora users.
8. **Differences between groups:**
   - chronotypes
   - shift and gig workers
   - parents of young children and caregivers
   - students in exam season
   - people observing religious fasts
   - neurodivergent users
   - people in acute vs settled phases of a life event
   - people with irregular sleep

   Which of them need flexible or adaptive timing?
9. **Recommendation and experiment:**
   - recommended defaults: session length, questions per session, gap minimum and window, journey length, between-journey guidance, notification rules
   - adaptive rules, by journey tier, user state and user preference
   - an ethical A/B test plan: arms, primary metrics (journey completion, overnight Bridge engagement, depth of answers, user-rated clarity), safety guardrail metrics (concern rates, distress signals), sample sizes, duration, and stop rules
   - what must never be tested on vulnerable users

**REQUIRED SECTIONS**
1. Attention span: myths vs evidence, and effects of distress and neurodivergence
2. Session length and question count
3. Time per question and pausing
4. The gap between sessions: evidence table and comparison of the candidate gaps
5. Maximum gap, decay and reminders
6. Journey length
7. The gap between journeys, cooldown and Anniversary timing
8. Notification timing per market and cultural calendar
9. Group differences and flexibility needs
10. Recommended timing defaults and adaptive rules
11. Ethical experiment design to validate the timing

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
Use exactly these headings, so all reports can be merged later.

# Study 18 — Timing, pacing and attention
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
  "study": "18",
  "title": "",
  "decisions": [
    {"id": "18-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
