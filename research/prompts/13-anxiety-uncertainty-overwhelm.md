# SPIRAL v4 RESEARCH — STUDY 13: Anxiety, uncertainty and overwhelm

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on. Do not shorten it.

You are carrying out Study 13 of a 14-part research programme for Spiral, a product described in Part A. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Take as long as you need: depth and accuracy matter more than speed.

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

**REQUIRED SECTIONS**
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

# Study 13 — Anxiety, uncertainty and overwhelm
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
  "study": "13",
  "title": "",
  "decisions": [
    {"id": "13-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
