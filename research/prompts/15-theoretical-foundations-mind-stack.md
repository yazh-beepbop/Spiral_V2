# SPIRAL v4 RESEARCH — STUDY 15: Theoretical foundations: the mind stack, evidence and boundaries

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on. Do not shorten it.

You are carrying out Study 15 of a 15-part research programme for Spiral, a product described in Part A. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Take as long as you need: depth and accuracy matter more than speed.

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

**REQUIRED SECTIONS**
1. Evaluation of the founder's metaphor: what holds, what breaks
2. A refined "mind stack" for Spiral (diagram in Mermaid, plus a layer-by-layer table: layer, theories, evidence grade, interactions, whether Spiral touches it)
3. Theory deep-dives (one table per family: claims, evidence, critiques, borrow / don't borrow)
4. Contested and debunked ideas list
5. Boundaries: scope of practice, allowed vs off-limits techniques, ethics codes
6. Theory → mechanics map, with refinements
7. Spiral Theory of Change (logic model, assumptions, hypotheses, measures, harms and guardrails)
8. Cross-cultural and inclusion review of the theories
9. A plain-language "how Spiral works" explanation for users, grounded in the evidence and with no overclaiming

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

# Study 15 — Theoretical foundations: the mind stack, evidence and boundaries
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
  "study": "15",
  "title": "",
  "decisions": [
    {"id": "15-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
