# SPIRAL v4 RESEARCH — STUDY 10: Tech, platform, infrastructure, security and AI architecture

> Copy everything below this line into Gemini Deep Research, or into AI Studio with Google Search grounding turned on. Do not shorten it.

You are carrying out Study 10 of a 14-part research programme for Spiral, a product described in Part A. Read Parts A–D fully before you start. Plan your research, search broadly, open and verify every source, then write the report exactly in the Part D format. Take as long as you need: depth and accuracy matter more than speed.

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

**REQUIRED SECTIONS**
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

# Study 10 — Tech, platform, infrastructure, security and AI architecture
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
  "study": "10",
  "title": "",
  "decisions": [
    {"id": "10-D1", "area": "", "recommendation": "", "confidence": "high|medium|low", "refs": [1, 2], "alternative": "", "would_change_if": ""}
  ],
  "key_numbers": [
    {"metric": "", "market": "IN|US|EU|UK|NL|DE|global", "value": "", "range": "", "year": "", "type": "reported|estimated", "ref": 1}
  ],
  "assumptions_to_test": [""],
  "risks": [{"risk": "", "severity": "critical|high|medium|low", "mitigation": ""}],
  "open_questions": [""]
}
```
