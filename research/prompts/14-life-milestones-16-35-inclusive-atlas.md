# SPIRAL v4 RESEARCH — STUDY 14: Life milestones from 16 to 35: an inclusive atlas

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on. Do not shorten it.

You are carrying out Study 14 of a 14-part research programme for Spiral, a product described in Part A. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Take as long as you need: depth and accuracy matter more than speed.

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

**REQUIRED SECTIONS**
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

# Study 14 — Life milestones from 16 to 35: an inclusive atlas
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
  "study": "14",
  "title": "",
  "decisions": [
    {"id": "14-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
