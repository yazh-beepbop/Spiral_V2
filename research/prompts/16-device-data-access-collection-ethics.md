# SPIRAL v4 RESEARCH — STUDY 16: Device data, permissions and data-collection ethics

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on, or have Antigravity run it. Do not shorten it.

You are carrying out Study 16 of Spiral's research programme. Studies 01–15 are already complete. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Depth standard: at least 40 verified sources, and every required section written in full. Take as long as you need: depth and accuracy matter more than speed.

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

**ROLE:** You are a mobile and web privacy engineer and data-protection specialist (Android, web/PWA, iOS) who also knows digital-phenotyping research and the regulation of mental-wellness apps across India, the US and Europe.

**OBJECTIVE:** The founder wants to know what information a Spiral app installed from Google Play, or opened on the web, can see about a user and their phone automatically or with permission. She also wants to know what similar apps collect, and which of that information could help Spiral understand its users better. Map all of this fully and honestly. Then judge each item on four tests: is it lawful, is it allowed by platform policy, is it ethical for a vulnerable audience, and does it actually help users rather than just the business. End with a minimal, trust-building data specification.

Spiral's stated principles (Part A) are privacy-first and people-centric. Where collecting something would conflict with them, say so clearly, with evidence. Do not quietly drop the founder's question.

**INPUTS:** Studies 01–15 are complete, and their reports are in `research/reports/`. Where relevant, use them and cite them as [Study NN] (especially 02, 03, 08, 09, 10, 13, 14 and 15). Resolve any conflicts explicitly.

**QUESTIONS TO ANSWER**
1. **What an Android app from Google Play can access** (current Android versions, 2025–2026). Sort every item by what it needs:
   - **No permission:** device model and manufacturer, OS version, screen size and density, language and locale, time zone, installer source, app version, network type, battery state, storage, sensors, and anything else
   - **Normal permissions** (granted at install)
   - **Runtime permissions:** location, contacts, microphone, camera, notifications (Android 13+), calendar, physical activity, phone state, nearby devices, Health Connect
   - **Special access:** usage access (PACKAGE_USAGE_STATS), accessibility services, notification listener, overlay
   - **Advertising ID** (the AD_ID permission, opt-out behaviour) and the current status of the Android Privacy Sandbox
   - **Visibility of other installed apps:** package-visibility rules since Android 11, and Google Play's restrictions on QUERY_ALL_PACKAGES. Can Spiral legitimately see which other apps a user has?
   - **Data from the Play platform itself:** Play Console statistics, the Install Referrer API, Firebase / Google Analytics defaults, crash reporters
2. **What a web app or PWA can see:**
   - without permission: user agent and User-Agent Client Hints, screen, language, time zone, referrer, IP address and the approximate location derived from it, device memory, hardware concurrency, the Network Information API, storage, and the surface available for fingerprinting
   - with permission: notifications, geolocation, microphone, camera
   - what browsers block: Safari ITP, Firefox protections, Chrome's 2025–2026 position on third-party cookies and the Privacy Sandbox
   - what an installed PWA can and cannot do compared with a native app
3. **iOS, for later:** App Tracking Transparency, privacy nutrition labels, Required Reason APIs, and what iOS blocks that Android allows.
4. **What similar apps actually collect.** Analyse the Google Play Data safety sections, App Store privacy labels and privacy policies of 15–20 comparable apps: Headspace, Calm, Wysa, Rosebud, BetterHelp, Amaha, Replika, Character.ai, Co-Star, 16Personalities, Day One, Stoic, Finch, Bearable, and others. Cover:
   - which third-party SDKs they embed (analytics, advertising, attribution)
   - what independent audits found: Mozilla *Privacy Not Included reviews of mental-health apps; academic audits such as Huckvale et al. 2019, JAMA Network Open, on data sharing by depression and smoking-cessation apps; and newer studies
   - enforcement actions and lawsuits: FTC v. BetterHelp (2023), GoodRx (2023), Cerebral, the Flo Health litigation including the 2025 verdict involving Meta, and others
5. **Legal and policy limits per market:**
   - **EU:** GDPR plus the ePrivacy Directive. Device identifiers and fingerprinting count as personal data and generally need consent; health and mental-state inferences are special-category data.
   - **India:** DPDP Act and Rules (consent, purpose limitation, data minimisation).
   - **US:** FTC Act Section 5 and the Health Breach Notification Rule; Washington's My Health My Data Act, which covers *inferred* health data; other state laws.
   - **Google Play:** the User Data policy, Permissions policy, the policies on QUERY_ALL_PACKAGES, accessibility, usage stats and the advertising ID, and the requirement that the Data safety form be accurate.
   - **Apple:** the equivalent policies.
6. **Digital phenotyping and passive sensing.** What is the evidence that phone data (installed apps, usage patterns, typing, location, sleep, screen time) can infer mood, personality or mental state? Draw on Insel 2017 (JAMA), Onnela, and systematic reviews of passive sensing. How accurate is it, how well does it replicate, and what are the ethics and the views of users? Would using it help Spiral's users, or mainly make them feel watched? Is there evidence that perceived surveillance reduces honesty, disclosure and trust in mental-wellness apps?
7. **Value vs harm for every candidate data point.** Cover device model, OS, locale, time zone, approximate location, network type, installed apps, app usage, contacts, calendar, location history, advertising ID, IP address, session timing, typing speed, and answer length. For each, assess:
   - what it would tell Spiral
   - whether there is evidence it improves user outcomes
   - privacy and re-identification risk
   - breach impact
   - trust cost
   - legal basis per market
   - the verdict: **operate** (needed to run the app), **opt-in** (useful, with explicit consent and a clear benefit to the user), or **never**
8. **Group-specific harms.** Who is most at risk if a reflection app collects passive data? For example, LGBTQ+ people (an installed-app list can reveal a queer dating app), survivors of domestic violence (abusers can access phones), people with insecure immigration status, caste or religion inference, minors, people on shared family phones. What protections does each group need?
9. **Better ways to understand users:**
   - asking directly, with consent and a clear purpose (Spiral's whole method is asking)
   - signals already inside the product (when sessions happen, answer length, IDK counts), used with transparency
   - aggregated, privacy-preserving analytics
   - on-device processing
   - differential privacy
   - optional "tell Spiral about your context" questions
   - user research and interviews

   What is the evidence on how transparent, consented data practices affect trust and retention?
10. **Spiral's minimal data specification:**
    - what is needed to operate (security, abuse prevention, crash diagnosis, payments)
    - what is useful with opt-in
    - what is never collected
    - retention period per item
    - a draft of the Google Play Data safety form and the App Store privacy label
    - consent UX copy for any opt-in item
    - a "what Spiral can see about you" page written in plain language for users

**REQUIRED SECTIONS**
1. Android access map: data point × permission level × Play policy status × iOS equivalent
2. Web/PWA access map, including fingerprinting surface and browser protections
3. What similar apps collect: comparison table (data, SDKs, sharing, audits, enforcement)
4. Legal and platform-policy limits per market
5. Digital phenotyping evidence: accuracy, replication, ethics, user perception
6. Value vs harm matrix for every candidate data point, with a verdict (operate / opt-in / never)
7. Group-specific harms and protections
8. Better alternatives for understanding users
9. Spiral's minimal data specification, with retention periods
10. Draft Play Data safety form, App Store privacy label, consent copy, and the user-facing "what Spiral can see" page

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

# Study 16 — Device data, permissions and data-collection ethics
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
  "study": "16",
  "title": "",
  "decisions": [
    {"id": "16-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
