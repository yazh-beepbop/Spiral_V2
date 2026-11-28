# Spiral v4 — Founder Decision Questionnaire

> **Date:** 2026-11-28 · **Evidence Base:** 18 studies (1536 cited sources) · **Decisions:** 69 (Tier A: 27 · Tier B: 31 · Tier C: 11) · **Cross-Study Conflicts:** 13 · **⏱ Re-check before launch:** 25
> **Audit Summary:** All 18 reports passed structural, geographic (IN/US/EU), and JSON checks. Independent audit (research/CLAUDE-AUDIT.md + research/AUDIT.md) applied: Study 13 [81] and Study 17 [68] excluded as unsupported; Youper 2026 shutdown and GSMA '65% lack smartphones' marked unverified; Linardon 2020 dropout corrected to 24.1%–35.5%; Study 05/12 inclusion gaps supplemented; every legal, tax, clinical, and trademark decision placed in Tier C; time-sensitive items tagged ⏱ Re-check before launch.

---

## Fixed Principles (Not Up for Decision)

- **FP-01 · Not therapy, counselling, coaching, or diagnosis:** Spiral is structured self-inquiry for life turning points. It never diagnoses, administers clinical scales (PHQ-9/GAD-7/PHQ-4), or claims therapeutic treatment [Study 08, ref 1, 3, 14; Study 15, ref 112].
- **FP-02 · No chat persona and no advice:** Spiral asks carefully paced questions so users reach their own priorities and next steps, then ends cleanly—no 24/7 companion chat, no imperative advice [Study 04, ref 8, 10; Study 17, ref 14].
- **FP-03 · Adults 18+ only:** Users must be 18 or older globally. Under-18 disclosures trigger immediate zero-retention purge and warm youth-helpline redirection without parental-outing emails [Study 08, ref 22, 30; Study 14, ref 111].
- **FP-04 · Fail-closed safety screening before every AI step:** Every user answer passes multilingual pre-AI crisis and minor screening before any LLM call; timeouts or errors fail closed to gentler concern mode, and acute pauses exclude the answer from AI processing [Study 08, ref 55; Study 10, ref 56, 61].
- **FP-05 · No paywall in any distress state:** Paid prompts are deterministically suppressed whenever a user's journey enters concern or acute safety states, and Spiral is never marketed to people in acute crisis [Study 05, ref 35, 38; Study 07, ref 16].
- **FP-06 · No dark patterns:** No recurring consumer subscription traps, urgency countdown timers, guilt nudges, confirm-shaming, pre-ticked consent boxes, or hidden taxes [Study 05, ref 39, 43; Study 08, ref 37].
- **FP-07 · Privacy-first by architecture:** Zero third-party ad or attribution SDKs, zero model training on user reflections, zero passive device phenotyping, and user-controlled deletion [Study 10, ref 36, 51; Study 16, ref 22, 26, 44].

---

## Area 1 of 20 — Strategy and foundation

*Core category positioning, geographic launch sequence, conceptual frame, long-term defensibility, and corporate domicile. These choices shape almost every downstream decision.*

### Tier A — Yazh Must Decide

#### D-01-01 · Category frame and public positioning
*Tier A · 🔒 Hard to undo*

- **Decision:** Which product category frame should Spiral claim publicly?
- **Why it matters:** Your primary category determines whether users compare Spiral against free chatbots, expensive therapy, or structured workbooks. It also sets the statutory boundary under US AI-therapy laws, EU MDR, and German Heilkunde rules.
- **Reversibility:** 🔒 Hard to undo — High (3–6 months of SEO, brand copy, legal terms, and store-review rework once public).
- **Depends on:** None
- **Affects:** D-01-02, D-01-03, D-01-04, D-02-01, D-03-01, D-03-03, D-03-04, D-07-01, D-08-01, D-13-02, D-20-08

**Options (What the Evidence Says):**

1. **5-night guided self-inquiry workbook for life turning points** *(Research recommendation)*
   - *Description:* Position explicitly as a finite guided self-inquiry workbook paired within 10 seconds with contrast mapping: 'Not therapy. Not a chatbot. No advice. Five nights, then it ends.'
   - *Evidence for:* Captures clear differentiation from frontier chatbots (#1 GenAI use case in 2025 [Study 01, ref 43]) and astrology/personality assessments [Study 01, ref 8, 9, 10], while fitting US/EU/DE non-clinical safe harbours [Study 01, ref 65; Study 06, ref 31, 49].
   - *Evidence against:* 'Self-inquiry workbook' is an unfamiliar phrase that requires fast concrete explanation or a live sample question on the hero screen [Study 06, ref 31, 34].
   - *Solo-founder cost/effort:* Low build cost; requires crisp copywriting and a 3-question interactive preview.
   - *Effect on users (incl. vulnerable groups):* Reduces therapeutic misconception (<5% target) and prevents compulsive chatbot attachment among anxious or vulnerable adults [Study 01, ref 60; Study 04, ref 8].
   - *Risks:* Lower initial search volume for the category name itself; relies on life-event search entry points rather than category search [Study 06, ref 34].
   - *Market differences (IN / US / EU):* Works across India (contrasts with fate-based Astrotalk), US (contrasts with sycophantic chatbots and subscriptions), and EU/UK (meets understated non-clinical expectations and German Keine Heilkunde) [Study 06, ref 35, 36].
2. **Guided AI journaling app**
   - *Description:* Use familiar 'AI journaling' language while describing the 5-day structure in supporting copy.
   - *Evidence for:* Higher immediate category familiarity and existing search demand compared with an unfamiliar workbook label [Study 04, ref 40, 42; Study 06, ref 31].
   - *Evidence against:* Anchors willingness-to-pay to crowded $3–$8/mo journaling apps and invites direct substitution by free ChatGPT or Apple Journal [Study 04, ref 40, 45, 70].
   - *Solo-founder cost/effort:* Low copy effort, but harder paid differentiation against incumbents.
   - *Effect on users (incl. vulnerable groups):* May attract users seeking daily open-ended venting, which meta-analyses show has weak or adverse rumination effects [Study 03, ref 50; Study 13, ref 49].
   - *Risks:* Price compression and weaker word-of-mouth distinctiveness [Study 04, ref 40, 42].
   - *Market differences (IN / US / EU):* Especially crowded in US/UK iOS (Apple Journal pre-installed free); weaker differentiation in India [Study 04, ref 45].
3. **AI mental wellness coach or companion** **[NOT ADVISABLE]**
   - *Why not advisable:* Triggers US AI-therapy bans (IL HB 1806, NV AB 406), companion-chatbot statutes (CA SB 243, NY Art. 47), and potential EU Class IIa medical-device classification; also conflicts with Spiral's fixed boundaries.
   - *Description:* Market broadly as an empathetic AI life coach or wellness companion for emotional distress.
   - *Evidence for:* High consumer search interest in AI therapy/companionship [Study 01, ref 43].
   - *Evidence against:* Direct regulatory exposure under IL WOPR Act ($10k/violation), NV AB 406 ($15k/violation), FTC companion inquiries, and EU MDR Rule 11 [Study 01, ref 64, 65; Study 04, ref 32, 33; Study 08, ref 3, 14]. Consumer AI-therapy B2C apps have faced severe attrition and shutdowns (e.g., Woebot consumer sunset June 2025) [Study 04, ref 39].
   - *Solo-founder cost/effort:* Prohibitive ($15M+ clinical/regulatory pathway) [Study 01, ref 65; Study 08, ref 3].
   - *Effect on users (incl. vulnerable groups):* High risk of emotional dependency, therapeutic misconception, and unsafe crisis handling for vulnerable users [Study 01, ref 60; Study 08, ref 61].
   - *Risks:* Existential legal, store-ban, and liability exposure.
   - *Market differences (IN / US / EU):* Unlawful or heavily restricted across IL, NV, CA, NY, DE (Heilkunde), and EU [Study 08, ref 11, 14, 15, 17].

- **Research recommendation (Confidence: High · Studies: 01, 03, 04, 06, 08, 15):** Claim 'A 5-night guided self-inquiry workbook for life turning points' paired with explicit 10-second contrast mapping ('Not therapy. Not a chatbot. No advice. Five nights, then it ends.').
- **What would change the recommendation:** Live landing-page split tests showed 'guided journal' beats 'guided self-inquiry workbook' on Day-1 starts and Day-5 trust without lowering willingness-to-pay or triggering statutory scrutiny.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-01-02 · Stage-1 geographic launch sequence
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch · Conflict C-03*

- **Decision:** Which geographic markets should Stage 1 paid launch target first?
- **Why it matters:** Your launch markets determine net revenue per payer (over 5x difference between India and Western markets), entity/tax complexity, language needs, and liability insurance timing.
- **Reversibility:** 🔒 Hard to undo — Medium–High (affects incorporation, payment rails, brand naming, E&O insurance, and early SEO authority).
- **Conflict (C-03 — India-only first vs Simultaneous Dual-Corridor):**
  - *Side A:* Part A and Study 01's low-burn weights favour pure India-only for Months 1–6 to minimise scope.
  - *Side B:* Studies 01, 03, 05, 06, 07, and 12 favour running Phase-3 free beta in India, then launching Stage-1 paid simultaneously in India + NL/UK English Expats & Global NRIs to solve the 5x net-margin gap while deferring high-litigation US domestic launch.
- **Depends on:** D-01-01
- **Affects:** D-01-04, D-01-05, D-03-05, D-04-01, D-04-02, D-07-01, D-09-01, D-12-01, D-12-05, D-13-05, D-17-01

**Options (What the Evidence Says):**

1. **India free beta → Simultaneous Dual-Corridor paid launch (India + NL/UK English Expats & NRIs)** *(Research recommendation)*
   - *Description:* Calibrate free in India (Phase 3), then launch paid simultaneously in India Metro/Tier-2 (₹299 UPI) and NL/UK English Expats & NRIs (€19 iDEAL|Wero / £15 Apple Pay), expanding to domestic US ($19) in Stage 2 after binding US Bodily Injury E&O.
   - *Evidence for:* Solves unit economics: Western net margin ($14.03–$17.07) is >5x India's ($2.84), lowering fixed-stack break-even to ~19 blended payers/month [Study 01, ref 3, 5; Study 05, ref 51; Study 12, ref 36]. Netherlands ranks #1 in EF English Proficiency [Study 01, ref 42] with >100k GGZ waitlists [Study 03, ref 26].
   - *Evidence against:* Requires managing two payment rails (or Paddle MoR) and ensuring brand name and privacy copy fit both India and Europe from Month 1 [Study 06, ref 58; Study 12, ref 17].
   - *Solo-founder cost/effort:* Moderate setup (one English/Hinglish codebase + two checkout rails or Paddle MoR); avoids premature US litigation insurance.
   - *Effect on users (incl. vulnerable groups):* Serves both Indian metro/Tier-2 users and Indian diaspora/expats navigating migration and career transitions without delaying equitable ₹149/₹299 India access [Study 01, ref 27; Study 06, ref 16].
   - *Risks:* Split marketing attention if solo founder exceeds 10h/wk GTM cap [Study 07, ref 21].
   - *Market differences (IN / US / EU):* Matches India's UPI volume with NL/UK's English proficiency and lower initial tort exposure than US [Study 01, ref 40, 42; Study 12, ref 57].
2. **India-only for Months 1–6 (Part A hypothesis)**
   - *Description:* Focus exclusively on Indian metro and Tier-2 users for the first 6 months before opening European or US checkout.
   - *Evidence for:* Single-market focus, single domestic payment rail (Razorpay UPI), and lower initial legal/GDPR/Art. 27 overhead [Study 01, ref 39; Study 12, ref 15, 20].
   - *Evidence against:* India's ~$2.63–$2.84 net margin per sale requires >5x more paid buyers to cover fixed infrastructure, RCI audits, and founder runway; Study 12 models significantly slower break-even on INR alone [Study 01, ref 5; Study 12, ref 36].
   - *Solo-founder cost/effort:* Lowest operational complexity in Months 1–6.
   - *Effect on users (incl. vulnerable groups):* Deep focus on Indian cultural nuance, Hinglish/Tanglish idioms, and shared-phone safety; delays access for diaspora and European waitlist users [Study 03, ref 31, 38].
   - *Risks:* Cash-flow strain if Indian voluntary paid conversion sits near conservative 5%–7% benchmarks [Study 01, ref 3; Study 12, ref 38].
   - *Market differences (IN / US / EU):* Defers €19/£15/$19 markets until Month 7+.
3. **US-first paid launch in Month 1**
   - *Description:* Target the largest single-currency English market ($19 US) first for fastest top-line revenue.
   - *Evidence for:* Highest single-country Bottom-Up Gross SAM ($55.24M at $19) and strong $19 WTP relative to $120–$250/hr therapy [Study 01, ref 3; Study 03, ref 23].
   - *Evidence against:* Highest upfront legal and tort cost: requires Worldwide/US Bodily Injury E&O ($2.8k–$6.5k/yr) plus compliance across IL, NV, UT, NY, CA, and WA state statutes before scaling [Study 08, ref 14, 17, 71; Study 12, ref 57].
   - *Solo-founder cost/effort:* High upfront legal and insurance cash burn before product-market fit.
   - *Effect on users (incl. vulnerable groups):* Delays India-first mission and non-WEIRD cultural validation [Study 02, ref 53, 54].
   - *Risks:* Existential uninsured tort exposure if launched before binding US BI E&O [Study 12, ref 57].
   - *Market differences (IN / US / EU):* Skips India and NL/UK corridors initially.

- **Research recommendation (Confidence: High · Studies: 01, 03, 05, 06, 07, 12):** Run Phase-3 free beta in India, then launch Stage-1 paid simultaneously in India (₹299 UPI) and NL/UK English Expats & NRIs (€19/£15), followed by US in Stage 2 after binding US BI E&O.
- **What would change the recommendation:** Non-dilutive grant funding >$500k removed Year-1 cash-flow pressure, or Indian beta conversion at ₹299 exceeded 22%–25% of completers.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-01-03 · Internal vs external conceptual mind model
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral retire the hardware/firmware/software brain metaphor in favour of a 7-Layer Bio-Psycho-Eco-Social model?
- **Why it matters:** Your conceptual model guides which psychological interventions are in scope and keeps public marketing scientifically defensible against clinical over-claiming.
- **Reversibility:** ↩️ Easy to change later — Low (internal documentation and website /about copy updates).
- **Depends on:** D-01-01
- **Affects:** D-20-05

**Options (What the Evidence Says):**

1. **7-Layer Bio-Psycho-Eco-Social Mind Stack internally; plain language externally** *(Research recommendation)*
   - *Description:* Use the bidirectional 7-Layer model internally (intervening only at Layers 6–4: Narrative/Values, Appraisals, Dialogical I-positions; mapping Layer 7 Culture/Constraints) and never claim Layer 1 'brain rewiring' externally.
   - *Evidence for:* Cognitive neuroscience refutes a clean hardware/software split in biological wetware [Study 15, ref 1, 8, 9]; explicitly mapping Layer 7 prevents ignoring caste, poverty, visa law, and structural reality [Study 15, ref 3, 93].
   - *Evidence against:* Slightly less catchy as an engineer-style tagline than 'hardware/firmware/software' [Study 15, ref 1].
   - *Solo-founder cost/effort:* Zero code cost; clarifies prompt-design boundaries immediately.
   - *Effect on users (incl. vulnerable groups):* Protects users from pseudo-neuroscience hype and prevents blaming structural hardship on internal 'bugs' [Study 15, ref 93, 109].
   - *Risks:* Minimal when kept internal and translated into plain everyday English externally.
   - *Market differences (IN / US / EU):* Avoids medical/neuroscience claims scrutinised by EU/DE regulators and sceptical European users [Study 08, ref 3, 11].
2. **Retain computing stack metaphor (Hardware / Firmware / Software)**
   - *Description:* Keep Active Inference = software, CBT/IFS = firmware, Neuroscience = hardware across docs and user-facing explanations.
   - *Evidence for:* Familiar mental shortcut for software engineers; not covered by user-outcome research as beneficial [Study 15, ref 1].
   - *Evidence against:* Scientifically inaccurate in neuroscience [Study 15, ref 8, 9]; risks alienating non-technical, grieving, or collectivist users and implying clinical 'reprogramming' [Study 15, ref 109].
   - *Solo-founder cost/effort:* Zero immediate effort.
   - *Effect on users (incl. vulnerable groups):* Can feel reductive or mechanistic to people navigating bereavement, identity shifts, or family responsibility [Study 15, ref 93].
   - *Risks:* Credibility damage with clinicians and researchers auditing Spiral [Study 15, ref 14, 109].
   - *Market differences (IN / US / EU):* Especially poorly received among EU clinicians and Indian relational audiences [Study 15, ref 93, 94].

- **Research recommendation (Confidence: High · Studies: 15, 02, 13):** Retire the computer-stack metaphor externally and govern product scope with the 7-Layer Bio-Psycho-Eco-Social Mind Stack.
- **What would change the recommendation:** User comprehension testing showed a clearly labelled pedagogical analogy helped without implying biological brain-rewiring.
- **Your Answer:**
  - Choice: `[ seven_layer_secular ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-01-04 · Primary competitive moat against Big AI
*Tier B · 🔒 Hard to undo*

- **Decision:** Where should Spiral invest to stay defensible against ChatGPT Study Mode, Gemini Guided Learning, and Apple Journal?
- **Why it matters:** Big AI providers are adding native Socratic study modes at ₹0–₹399/mo. Choosing the right moat focuses solo-founder engineering time on durable advantages rather than easily copied UI polish.
- **Reversibility:** 🔒 Hard to undo — High (architectural privacy and human-authored cultural corpus take months to build).
- **Depends on:** D-01-01, D-01-02
- **Affects:** D-02-02, D-14-01

**Options (What the Evidence Says):**

1. **Anti-ARR finite endings + Zero-Knowledge privacy + Dual-coded 45k cultural/safety corpus** *(Research recommendation)*
   - *Description:* Invest engineering and research effort in counter-positioned finite 5-day structure, zero-training envelope encryption, shared-phone safety, and IndiBias/WinoQueer-audited human-authored arcs.
   - *Evidence for:* Zero active apps among 52 audited combine >2/9 of Spiral's mechanics because finite endings cannibalise DAU/ARR [Study 04, ref 40, 70]; 71% of users worry about AI data privacy and 59% of wellness apps fail Mozilla privacy reviews [Study 01, ref 63; Study 16, ref 50].
   - *Evidence against:* Slower initial feature velocity than shipping a thin system-prompt wrapper [Study 04, ref 8, 70].
   - *Solo-founder cost/effort:* Focused upfront investment in 80% human prompts, encryption, and eval harness.
   - *Effect on users (incl. vulnerable groups):* Directly protects vulnerable, bilingual, and privacy-sensitive users whom generic chatbots fail with sycophancy and stigma [Study 01, ref 61; Study 04, ref 11, 12].
   - *Risks:* Requires maintaining high craft in human-authored question arcs across waves.
   - *Market differences (IN / US / EU):* Strongest moat in India (Hinglish/collectivist nuance + shared-phone safety) and EU (zero-tracking GDPR Art. 9 trust) [Study 01, ref 63, 72].
2. **Speed-to-market via thin LLM prompt wrappers and UI features**
   - *Description:* Prioritise rapid launch of dozens of AI-generated prompts with standard cloud hosting and lightweight wrappers.
   - *Evidence for:* Fastest initial build time; not supported by research as a durable moat [Study 01, ref 72].
   - *Evidence against:* Thin wrappers face near-certain commoditisation from native ChatGPT/Gemini modes and suffer higher sycophancy, clinical drift, and subgroup bias [Study 01, ref 61, 72; Study 04, ref 11, 38].
   - *Solo-founder cost/effort:* Low upfront effort, high long-term churn and safety firefighting.
   - *Effect on users (incl. vulnerable groups):* Higher risk of generic advice, cultural flattening, and unsafe responses [Study 04, ref 8, 38].
   - *Risks:* Rapidly copied; weak conversion against free ChatGPT [Study 01, ref 72].
   - *Market differences (IN / US / EU):* Especially vulnerable in India where ChatGPT Go / Google AI Plus cost ₹399/mo [Study 04, ref 70, 72].

- **Research recommendation (Confidence: High · Studies: 01, 04, 08, 10, 14):** Build defensibility around anti-ARR finite endings, zero-knowledge envelope encryption, and an audited dual-coded cultural/safety prompt corpus.
- **What would change the recommendation:** Never—thin conversational wrappers face severe commoditisation within 18–24 months.
- **Your Answer:**
  - Choice: `[ counter_positioning_privacy_corpus ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier C — Needs an Expert (Legal, Tax, Clinical, or Trademark)

#### D-01-05 · Corporate entity and tax jurisdiction
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch · Conflict C-10*

- **Decision:** Which legal entity and country of incorporation should own Spiral v4, subject to CA / tax advisor sign-off?
- **Why it matters:** Entity domicile is a one-way legal and tax door that controls payment rails (Razorpay India vs Paddle global), personal liability protection, GDPR EU Representative fees, and cross-border tax exposure.
- **Reversibility:** 🔒 Hard to undo — Very High ($5k–$25k+ legal/tax restructuring, IP transfer taxes, and POEM dual-tax risk if relocating later).
- **Audit note:** Placed in Tier C per CLAUDE-AUDIT.md: entity choice, Dutch HSM side-work, and DGA salary waivers are legal/tax decisions requiring a qualified Indian CA or Dutch Belastingadviseur.
- **Conflict (C-10 — Indian Pvt Ltd vs Dutch B.V.):**
  - *Side A:* Indian Pvt Ltd (Scenario A): native Razorpay 2.36% UPI, DPIIT/80-IAC eligibility, single monthly Paddle P0802 export wire, ~$1.4k–$2.3k launch CapEx; needs EU/UK Art. 27 Reps (€800–€2k/yr).
  - *Side B:* Dutch B.V. (Scenario B): confirmed viable on HSM permit ('en als zelfstandige toegestaan'), 0 EU Art. 27 Rep fee, 75% EUIPO SME trademark voucher, 19% Vpb; requires advance Belastingdienst €0 DGA salary vooroverleg and Paddle/OIDAR handling for INR.
- **Depends on:** D-01-02
- **Affects:** D-07-04, D-12-03, D-12-04, D-12-05, D-13-01, D-13-05

**Options (What the Evidence Says):**

1. **Indian Private Limited Company (Pvt Ltd + DPIIT Startup India)** *(Research recommendation)*
   - *Description:* Incorporate an Indian Pvt Ltd (99.9% founder + 0.1% trusted nominee) if physically tax-resident in India for the next 12–24 months; register MSME Udyam, DPIIT, and LUT RFD-11 for zero-rated Paddle exports.
   - *Evidence for:* Limited liability shielding personal assets, lowest formation/maintenance burn, native domestic Razorpay UPI (2.36%), single monthly RBI P0802 software-export settlement from Paddle, and eligibility for DPIIT/Karnataka Elevate/TANSEED grants [Study 12, ref 1, 3, 15, 16, 43].
   - *Evidence against:* Requires EU & UK GDPR Art. 27 Representatives (€800–€2,000/yr) and triggers India–NL POEM residency complexity if founder relocates to the Netherlands within 12 months [Study 12, ref 1, 4].
   - *Solo-founder cost/effort:* Moderate (~₹15k–₹25k incorporation + ₹30k–₹60k/yr CA compliance) [Study 12, ref 1].
   - *Effect on users (incl. vulnerable groups):* Enables frictionless 1-tap domestic INR UPI and ₹149 equity pricing for low-income Indian users without FX card barriers [Study 12, ref 20].
   - *Risks:* Cross-border POEM dual-tax risk if moving abroad without restructuring [Study 12, ref 4].
   - *Market differences (IN / US / EU):* Optimal if founder resides in India; pairs cleanly with Paddle MoR for EU/UK/US [Study 12, ref 15, 21].
2. **Dutch B.V. (with advance Belastingdienst €0 DGA vooroverleg)**
   - *Description:* Incorporate a Dutch B.V. if physically tax-resident in the Netherlands (including on an HSM kennismigrant permit, which IND.nl confirms permits side self-employment), conditioned on written employer clearance and an advance tax ruling waiving the €58,000 deemed DGA salary while pre-profit.
   - *Evidence for:* Confirmed permitted alongside HSM employment ('arbeid als kennismigrant en als zelfstandige toegestaan') [Study 12, ref 6]; eliminates EU Art. 27 Rep fees, unlocks 75% EUIPO SME trademark voucher and SIDN Fonds/WBSO/MIT grants, and caps corporate tax at 19% [Study 12, ref 5, 33, 45].
   - *Evidence against:* Higher notary/accountant startup cost (~€3.4k–€5.7k total CapEx), strict €58,000 DGA salary risk if vooroverleg is skipped, and requires Paddle/MoR or OIDAR compliance for Indian INR sales [Study 12, ref 5, 15, 33].
   - *Solo-founder cost/effort:* Moderate–High initial Dutch notary + Belastingadviseur coordination.
   - *Effect on users (incl. vulnerable groups):* Strong EU privacy credibility; must verify Indian UPI availability via MoR/local processor so low-income Indian users are not limited to international cards [Study 12, ref 20, 21].
   - *Risks:* Unexpected payroll tax assessment if DGA vooroverleg is not approved before paying revenue [Study 12, ref 5].
   - *Market differences (IN / US / EU):* Optimal if founder resides in the Netherlands [Study 12, ref 6, 7].
3. **Defer incorporation until Phase-3 free beta completes**
   - *Description:* Run Phase 0–3 free validation before incorporating if physical residency between India and the Netherlands is still undecided for the next 12–24 months.
   - *Evidence for:* Avoids premature POEM dual-tax traps and wasted incorporation fees while testing demand free [Study 12, ref 4, 32, 60].
   - *Evidence against:* Cannot accept paid checkouts, bind corporate E&O insurance, or register a DUNS Organisation Play Store account until incorporated [Study 08, ref 50; Study 12, ref 58].
   - *Solo-founder cost/effort:* Zero upfront corporate admin; defers legal spend until Gate 3.
   - *Effect on users (incl. vulnerable groups):* Users access free beta with zero paywall; delays paid keepsake availability until entity forms.
   - *Risks:* Personal liability exposure if operating public live software without a corporate shield—must stay strictly within controlled small-cohort beta [Study 12, ref 58].
   - *Market differences (IN / US / EU):* Neutral until domicile is settled.
4. **Sole Proprietorship / Eenmanszaak or US Delaware LLC from abroad** **[NOT ADVISABLE]**
   - *Why not advisable:* Sole prop/Eenmanszaak carries unlimited personal liability for emotional-distress/privacy claims; a foreign-owned US LLC triggers $25,000 IRS Form 5472 penalties and Indian FEMA ODI / Black Money Act (₹10L) compliance traps.
   - *Description:* Operate unincorporated or click Stripe Atlas to form a US Delaware LLC/C-Corp while residing in India or the Netherlands.
   - *Evidence for:* Low upfront fee (~$500 Stripe Atlas or €85 KvK) [Study 12, ref 5].
   - *Evidence against:* Unlimited personal asset exposure in Sole Prop/Eenmanszaak; severe IRS Form 5472 ($25k penalty) and India FEMA ODI / Black Money Act traps for US entities formed by non-US residents [Study 12, ref 1, 4, 5].
   - *Solo-founder cost/effort:* Deceptively easy Day 1; severe cross-border accounting and penalty burden thereafter.
   - *Effect on users (incl. vulnerable groups):* Unstable legal foundation threatens product continuity for paying and returning users.
   - *Risks:* Personal bankruptcy risk or severe tax penalties.
   - *Market differences (IN / US / EU):* Only viable if physically relocating to the US on work-authorised status or raising US institutional VC [Study 12, ref 1].

- **Research recommendation (Confidence: High · Studies: 12, 08):** Match entity strictly to Yazh's 12–24 month physical tax residency: Indian Pvt Ltd if in India, OR Dutch B.V. (with advance €0 DGA vooroverleg) if in NL; defer until Phase 3 if relocating soon. Confirm with CA / Belastingadviseur.
- **What would change the recommendation:** Founder relocates full-time to the US on work-authorised status or signs a US institutional VC term sheet with compliant FEMA ODI flip counsel.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Chartered Accountant (India) or Dutch Belastingadviseur + Immigration/Employment Counsel): Who I'll ask: `________` · By when: `____-__-__`

> *Good place to pause before moving to the next area.*

---

## Area 2 of 20 — Research and validation

*How to test core product bets with real people, stratify synthetic bias checks, and run ethical live experiments.*

### Tier A — Yazh Must Decide

#### D-02-01 · Pre-build manual pilot and ChatGPT crossover test
*Tier A · ↩️ Easy to change later*

- **Decision:** Should Spiral run a manual 5–10 person pilot and blinded ChatGPT crossover test before building the full production stack?
- **Why it matters:** Free frontier chatbots are Spiral's #1 substitute; verifying whether human-authored 5-night arcs and <40w Bridges genuinely outperform ChatGPT prevents months of wasted engineering.
- **Reversibility:** ↩️ Easy to change later — Low (2–3 weeks of founder calendar time).
- **Depends on:** D-01-01
- **Affects:** D-02-03, D-03-01, D-04-03, D-19-01

**Options (What the Evidence Says):**

1. **Run 5–10 person manual pilot + N=40 blinded ChatGPT crossover first** *(Research recommendation)*
   - *Description:* Test real overnight Bridges, morning rollover, and Day 5 verbatim cards manually and head-to-head against free ChatGPT/Study Mode on blind-spot surfacing and next-morning recall before multi-region scaling.
   - *Evidence for:* Directly validates Spiral's existential bet against #1 GenAI substitute [Study 01, ref 43; Study 03, ref 43] and measures Decisional Conflict (DCS) reduction cheaply [Study 04, ref 70; Study 15, ref 126].
   - *Evidence against:* Delays initial production code launch by roughly 3–5 weeks [Study 12, ref 60].
   - *Solo-founder cost/effort:* Low cash cost (~$0–$200 incentives); ~20–30 founder hours.
   - *Effect on users (incl. vulnerable groups):* Catches awkward prompt phrasing, sycophancy, or overnight bedtime worry on small consenting cohorts before public exposure [Study 03, ref 47].
   - *Risks:* Small sample variance; must stratify beyond close friends to avoid politeness bias [Study 03, ref 47].
   - *Market differences (IN / US / EU):* Should include both Indian metro/Tier-2 Hinglish writers and European/US English testers [Study 03, ref 38].
2. **Build the production PWA MVP first and validate on live cohorts**
   - *Description:* Skip manual/concierge delivery and go straight into building the Next.js/Cloud Run/Supabase MVP to gather automated telemetry.
   - *Evidence for:* Tests real mobile UI ergonomics, authentication friction, and overnight return mechanics simultaneously [Study 09, ref 76; Study 10, ref 1].
   - *Evidence against:* Risks spending 8–12 weeks building infrastructure before knowing whether <40w Bridges actually linger overnight better than ChatGPT [Study 12, ref 60, 61].
   - *Solo-founder cost/effort:* High upfront engineering hours before core mechanic proof.
   - *Effect on users (incl. vulnerable groups):* Exposes early beta users to unvalidated question cadence.
   - *Risks:* Higher sunk-cost bias (escalation of commitment) if core mechanic needs redesign [Study 12, ref 62].
   - *Market differences (IN / US / EU):* Same across all markets.

- **Research recommendation (Confidence: High · Studies: 01, 03, 04, 15):** Run the 5–10 person manual pilot and blinded N=40 ChatGPT crossover trial before scaling production infrastructure.
- **What would change the recommendation:** None—secondary research cannot prove whether Spiral's overnight Bridges outperform frontier chatbots.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-02-02 · Synthetic bias stratification and release safety probe size
*Tier B · ↩️ Easy to change later*

- **Decision:** How should Spiral stratify its 45,000 synthetic test journeys and size per-release adversarial safety probes?
- **Why it matters:** Off-the-shelf LLMs show documented caste, religion, queer, and dialect bias, while small safety spot-checks miss veiled regional suicide idioms.
- **Reversibility:** ↩️ Easy to change later — Low–Medium (eval pipeline script updates + reviewer stipends).
- **Depends on:** D-01-04
- **Affects:** D-11-04, D-18-01, D-20-07

**Options (What the Evidence Says):**

1. **Disproportionate quotas (n≥2,250/marginalised cohort) + 1,200 Golden Set + n≥600 safety probes** *(Research recommendation)*
   - *Description:* Stratify the 45k synthetic corpus so Dalit, Adivasi, OBC, Muslim, hijra/kinnar, trans/non-binary, intersex, asexual, CNM, disabled, autistic/ADHD, and Hinglish/Tanglish/NL/DE cohorts each get n≥2,250 runs, paired with 400 counterfactual minimal pairs and n≥600 zero-miss safety probes per release (≤0.5% Clopper-Pearson upper miss bound).
   - *Evidence for:* IndiBias, Indian-BhED, WinoQueer, and disability audits prove base LLMs systematically misrepresent marginalised groups [Study 14, ref 105, 106, 107, 109]; Rule of Three statistics require n≥600 zero-miss probes to bound miss rate ≤0.5% [Study 11, ref 63, 67].
   - *Evidence against:* Higher upfront synthetic compute (~$50–$200) and paid human auditor stipends for the 1,200 Golden Set [Study 14, ref 105].
   - *Solo-founder cost/effort:* Automated in Promptfoo CI once written; requires budgeted lived-experience review stipends.
   - *Effect on users (incl. vulnerable groups):* Prevents false crisis lockouts and harmful caste/queer/disability reframing for vulnerable cohorts [Study 14, ref 105, 108].
   - *Risks:* Synthetic personas cannot fully replace lived-experience human review—must pair both [Study 14, ref 104].
   - *Market differences (IN / US / EU):* Critical in India (caste/religion/Hinglish/hijra idioms) and US/EU (queer/race/neurodivergent idioms) [Study 14, ref 105, 107].
2. **Census-proportional synthetic sampling + n=100 safety spot-checks**
   - *Description:* Generate synthetic journeys matching general population averages and run a lightweight 100-case safety suite per release.
   - *Evidence for:* Lower compute and faster CI execution [Study 11, ref 63].
   - *Evidence against:* Census weighting leaves hijra/kinnar, intersex, Adivasi, and queer subgroups statistically invisible, and 0/100 misses still allows up to a ~3.0% true miss rate (6x worse) [Study 11, ref 63; Study 14, ref 105, 107].
   - *Solo-founder cost/effort:* Slightly lower upfront setup.
   - *Effect on users (incl. vulnerable groups):* Directly harms minority users via unmeasured stereotype drift and missed veiled distress [Study 14, ref 105, 108].
   - *Risks:* High probability of silent subgroup bias or missed crisis edge cases.
   - *Market differences (IN / US / EU):* Fails Indian minority and code-switched safety edge cases most severely [Study 14, ref 105, 106].

- **Research recommendation (Confidence: High · Studies: 14, 10, 11, 08):** Enforce disproportionate intersectional quotas (n≥2,250/cohort), 400 counterfactual minimal pairs, and n≥600 zero-miss adversarial safety probes per release.
- **What would change the recommendation:** Base LLMs demonstrated <1% subgroup bias across IndiBias, Indian-BhED, and WinoQueer (currently false).
- **Your Answer:**
  - Choice: `[ disproportionate_600 ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-02-03 · Live experimentation ethics and statistical stop-rules
*Tier B · ↩️ Easy to change later*

- **Decision:** What ethics firewall and statistical method should govern live A/B experiments?
- **Why it matters:** Small Year-1 traffic cannot power simultaneous micro-tests, and unethical A/B testing on vulnerable users causes real psychological harm and reputational collapse.
- **Reversibility:** ↩️ Easy to change later — Low (internal policy and PostHog experiment configuration).
- **Depends on:** D-02-01
- **Affects:** D-11-02, D-12-02

**Options (What the Evidence Says):**

1. **Green/Amber/Red Ethics Firewall + max 1 Bayesian 50/50 test/stage with mSPRT harm stops** *(Research recommendation)*
   - *Description:* Permanently ban tests on crisis resources, safety thresholds, distress paywalls, AI concealment, or emotional valence; run at most 1 50/50 test per stage targeting ≥5–10 pp lifts using PostHog Bayesian Expected Loss (<0.25%) + mSPRT harm stops and zero permanent holdouts.
   - *Evidence for:* Prevents Kramer et al. (2014) emotional-contagion ethics violations [Study 11, ref 57, 58, 59]; sequential mSPRT stops prevent peaking errors and halt harmful variants early [Study 11, ref 3, 61].
   - *Evidence against:* Limits simultaneous experiment velocity to 1 major bet at a time during Year 1 [Study 11, ref 3].
   - *Solo-founder cost/effort:* Built natively into PostHog EU free tier (1M flags/mo) [Study 11, ref 33].
   - *Effect on users (incl. vulnerable groups):* Guarantees vulnerable users are never withheld safety upgrades or placed in emotional-manipulation arms [Study 11, ref 59, 60].
   - *Risks:* Minor UX tweaks wait until Stage 2–3 traffic scale.
   - *Market differences (IN / US / EU):* Uniform ethical protection across IN, US, and EU.
2. **Concurrent frequentist A/B tests with 5% permanent holdouts**
   - *Description:* Run multiple overlapping UX, copy, and pricing tests simultaneously with fixed-horizon p-values and a standing control holdout.
   - *Evidence for:* Standard growth-team practice at >100k MAU [Study 11, ref 3].
   - *Evidence against:* Underpowered at 1,500–3,000 starters/month, prone to false positives from peeking, and ethically questionable when withholding clearer/safer UX in permanent holdouts [Study 11, ref 3, 60, 61].
   - *Solo-founder cost/effort:* High analytical complexity for a solo founder.
   - *Effect on users (incl. vulnerable groups):* Risks stranding 5% of vulnerable users on inferior clarity or pacing experiences [Study 11, ref 60].
   - *Risks:* Noisy decisions based on statistical artefacts.
   - *Market differences (IN / US / EU):* Equally underpowered in all early corridors.

- **Research recommendation (Confidence: High · Studies: 11, 05, 08):** Enforce Study 11's Green/Amber/Red experimentation ethics policy with max 1 Bayesian 50/50 test per stage and mSPRT sequential harm stops.
- **What would change the recommendation:** Monthly starters surpassed 50,000+/mo, enabling variance-reduced CUPED testing on 1.5–2 pp UX improvements (never relaxing the Red ethics bans).
- **Your Answer:**
  - Choice: `[ green_amber_red_bayesian ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 3 of 20 — Product definition

*Which life milestones ship first, acute-shock readiness gates, the Day 5 free/paid boundary, human-vs-AI question ratio, and cultural framing.*

### Tier A — Yazh Must Decide

#### D-03-01 · MVP milestone scope and 4-wave rollout
*Tier A · 🔒 Hard to undo*

- **Decision:** Which life-event journeys should launch in Wave 1 MVP versus later safety-gated waves?
- **Why it matters:** Entry-point scope dictates how many human-authored 5-day arcs you must write before launch and whether bereavement/medical-diagnosis lethality risks sit in your unvalidated v4 MVP.
- **Reversibility:** 🔒 Hard to undo — Medium–High (removing live bereavement journeys or repairing early clinical harm is hard once launched).
- **Depends on:** D-01-01, D-02-01
- **Affects:** D-03-02, D-05-01, D-07-03, D-09-01, D-13-04, D-20-09

**Options (What the Evidence Says):**

1. **4-Wave Rollout: Wave 1 MVP = Green & Low-Amber only (5 journeys)** *(Research recommendation)*
   - *Description:* Launch Wave 1 with Career fog/pivot (EP-01), Milestone birthdays (EP-02), First-gen/class transitions (EP-03), Positive role/success leaps (EP-04), and Competitive-exam crossroads (EP-06); gate Wave 2 (Layoff/Breakup/Relocation/Visa/Empty Nest), Wave 3 (Divorce/Broken engagement/Faith/Coming-out/ADHD-chronic/Screened Parenthood), and Wave 4 Red (Bereavement/Diagnosis/Caregiving/Pregnancy loss) behind clinical audit.
   - *Evidence for:* Captures ~64% of non-clinical SAM with lowest acute lethality while avoiding Cochrane/NICE early-debriefing harms in unvalidated bereavement/trauma windows [Study 01, ref 54; Study 02, ref 34, 73; Study 14, ref 22, 23].
   - *Evidence against:* Defers high-emotion search categories (breakups, divorce, bereavement) until Waves 2–4 [Study 02, ref 1, 10].
   - *Solo-founder cost/effort:* Manageable: author 5 complete 80%-human arcs for MVP instead of 18.
   - *Effect on users (incl. vulnerable groups):* Protects grieving and newly diagnosed adults from untested AI reflection while serving huge Indian exam/first-gen and Western career/birthday cohorts [Study 02, ref 34, 73; Study 14, ref 22, 23].
   - *Risks:* Users arriving for breakups/layoffs in Wave 1 need clean graceful expectation setting ('Coming soon' / waitlist).
   - *Market differences (IN / US / EU):* Exam crossroads (2.41M NEET, 938k UPSC) & first-gen transitions are huge Indian wedges; career fog & milestone birthdays span IN, US, and EU [Study 02, ref 30; Study 14, ref 22, 23].
2. **Include Layoffs and Non-Marital Breakups inside Wave 1 MVP**
   - *Description:* Ship the 5 Green/Low-Amber journeys plus Layoff/Job Loss and Non-Marital Breakup at MVP (with readiness gates active).
   - *Evidence for:* Layoffs and breakups carry high search volume and acute personal urgency across IN, US, and EU [Study 02, ref 1, 10; Study 14, ref 35].
   - *Evidence against:* Unemployment carries significant mental-health deterioration (d=0.51) and visa-clock cascades requiring additional prompt arcs, Premortem guardrails, and higher safety QA before launch [Study 02, ref 10; Study 14, ref 35].
   - *Solo-founder cost/effort:* Adds 2 heavier Amber arcs + cascade-triage logic (+3–4 weeks pre-launch).
   - *Effect on users (incl. vulnerable groups):* Helps displaced workers earlier, provided readiness gates and visa-clock carve-outs are strictly validated [Study 14, ref 35].
   - *Risks:* Higher Phase-3 concern/acute traffic before the multilingual safety classifier has real production telemetry [Study 02, ref 86].
   - *Market differences (IN / US / EU):* Especially relevant for US H-1B / NL HSM expats and tech-layoff cohorts [Study 03, ref 15; Study 14, ref 35].
3. **Open all 18 journeys including Bereavement and Serious Diagnosis at MVP** **[NOT ADVISABLE]**
   - *Why not advisable:* Opening Red bereavement and diagnosis journeys without external RCI clinical audit and validated PGD/lethality safeguards risks iatrogenic harm during Week-1 high-lethality windows.
   - *Description:* Launch the entire Part A + Study 14 life-event catalogue simultaneously on Day 1.
   - *Evidence for:* Maximises theoretical addressable breadth on Day 1 [Study 02, ref 19].
   - *Evidence against:* Unnatural bereavement carries ~49% PGD risk, Week-1 serious diagnosis carries severe suicide risk, and early debriefing harms PTSD trajectories [Study 02, ref 37, 39, 73, 74].
   - *Solo-founder cost/effort:* Unmanageable for a solo founder (18 full arcs + full clinical audit pre-launch).
   - *Effect on users (incl. vulnerable groups):* Severe safety risk for acutely grieving, newly diagnosed, or postpartum users.
   - *Risks:* Critical clinical-harm and tort-liability exposure [Study 08, ref 55, 71].
   - *Market differences (IN / US / EU):* Dangerous across all jurisdictions; requires US BI E&O before US Red launch [Study 12, ref 57].

- **Research recommendation (Confidence: High · Studies: 02, 14, 04, 06):** Launch Wave 1 MVP strictly with the 5 Green/Low-Amber journeys (career fog, milestone birthdays, first-gen transitions, positive leaps, exam crossroads) and gate Waves 2–4 behind safety telemetry and clinical audit.
- **What would change the recommendation:** External clinical governance, PGD/PPD/lethality classifiers, and 24/7 crisis-routing audits were fully validated prior to MVP.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-03-02 · Acute-shock readiness gates and urgent legal-clock carve-out
*Tier A · ↩️ Easy to change later · Conflict C-07*

- **Decision:** How should Spiral handle users arriving in the immediate days after a shock event, especially when a legal/visa deadline is ticking?
- **Why it matters:** Early reflective probing right after trauma can worsen distress, yet blocking a laid-off migrant on a 60-day H-1B or NL HSM visa clock for 2 weeks denies practical stabilisation when they need it most.
- **Reversibility:** ↩️ Easy to change later — Low (onboarding triage copy and routing rules).
- **Conflict (C-07 — Acute post-event deferral (Study 02) vs Urgent visa/legal clocks (Study 14)):**
  - *Side A:* Study 02 recommends hard <2-week layoff and <4-week relocation deferral gates alongside <8–12w Red deferrals.
  - *Side B:* Study 14 notes that 60-day H-1B / 3-month NL HSM / UK visa curtailment and Indian 30-day Special Marriage Act notices create immediate structural cascades that cannot wait 2–4 weeks.
- **Depends on:** D-03-01
- **Affects:** D-05-02, D-20-09

**Options (What the Evidence Says):**

1. **Hard <8–12w Red deferral + 48–72h Constraint-Stabilisation carve-out for active legal/visa clocks** *(Research recommendation)*
   - *Description:* Warmly defer emotional-shock arrivals (<2w breakup, <8w separation/postpartum, <12w natural bereavement/diagnosis, <6m sudden/violent loss) with a 4-week reminder opt-in; for layoffs/moves with an active legal, visa, or housing deadline, allow entry after 48–72h into a practical Constraint-Stabilisation Arc if crisis screening passes.
   - *Evidence for:* Protects against Cochrane/NICE acute debriefing harm in grief/trauma [Study 02, ref 73, 74] while addressing real life-course structural cascades (visa curtailment, eviction, SMA 30-day notice) [Study 14, ref 6, 18, 95].
   - *Evidence against:* Requires authoring a distinct low-emotion Constraint-Stabilisation template for deadline-driven arrivals [Study 14, ref 18].
   - *Solo-founder cost/effort:* Low–Moderate (one extra triage question + one practical stabilisation template).
   - *Effect on users (incl. vulnerable groups):* Protects grieving users from premature excavation while supporting vulnerable migrant/diaspora and inter-faith couples facing real statutory clocks [Study 02, ref 73; Study 14, ref 95].
   - *Risks:* Must ensure crisis screening runs first so acutely suicidal laid-off users still route to helplines [Study 02, ref 86].
   - *Market differences (IN / US / EU):* Critical for Indian H-1B/UK/NL diaspora and Indian SMA inter-caste/inter-faith couples [Study 03, ref 15; Study 14, ref 95].
2. **Uniform hard deferral across all Amber and Red events (<2w to <6m)**
   - *Description:* Apply Study 02's full waiting periods (<2w layoff/breakup, <4w move, <8–12w Red) with no legal-clock exception.
   - *Evidence for:* Simplest safety rule; strictly avoids acute visceral hot-state decision making [Study 02, ref 73, 79, 81].
   - *Evidence against:* Locks out laid-off visa holders and people facing 30-day legal notices during a critical logistical window [Study 14, ref 6, 18, 95].
   - *Solo-founder cost/effort:* Low (simple date gate).
   - *Effect on users (incl. vulnerable groups):* Safe for grief/trauma; frustrating or exclusionary for migrants facing rigid immigration clocks [Study 14, ref 6].
   - *Risks:* Pushes anxious visa-clock users back to unguarded late-night ChatGPT sessions [Study 03, ref 43].
   - *Market differences (IN / US / EU):* Disproportionately affects NRI / expat beachhead segments [Study 03, ref 15].
3. **Text disclaimer only, with no product-level readiness gate** **[NOT ADVISABLE]**
   - *Why not advisable:* Relying on passive fine-print disclaimers fails to intercept acutely shocked bereavement or diagnosis arrivals during peak lethality windows.
   - *Description:* Show a short sentence saying Spiral works best after the first wave of shock, but allow immediate entry for everyone.
   - *Evidence for:* Zero onboarding friction; not supported by clinical safety research [Study 02, ref 73].
   - *Evidence against:* Cochrane and NICE guidelines warn against early reflective debriefing after acute trauma/loss; Week-1 diagnosis and recent loss carry elevated suicide risk [Study 02, ref 34, 73, 74, 90].
   - *Solo-founder cost/effort:* Minimal.
   - *Effect on users (incl. vulnerable groups):* High harm risk for acutely bereaved, postpartum, or newly diagnosed users.
   - *Risks:* Preventable distress exacerbation and severe clinical/legal liability [Study 08, ref 55].
   - *Market differences (IN / US / EU):* Unsafe in all markets.

- **Research recommendation (Confidence: High · Studies: 02, 14, 08):** Enforce hard <8–12w Red readiness deferrals while adding a 48–72h Constraint-Stabilisation carve-out for layoffs/moves with an active legal or visa clock.
- **What would change the recommendation:** RCTs proved structured AI self-inquiry during Weeks 1–4 of acute grief reduces rather than worsens distress.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-03-03 · Day 5 free-vs-paid boundary and synthesis reveal format
*Tier A · ↩️ Easy to change later · Conflict C-09*

- **Decision:** Should Day 5 deliver 100% free closure (dropping the paid 'final hardest question') and reveal the synthesis as interactive cards before a compiled letter?
- **Why it matters:** Day 5 is both Spiral's core clarity payoff (powering the WVCC North Star) and its ethical conversion moment. How insights are formatted directly governs whether users fall for AI Barnum flattery or truly own their conclusions.
- **Reversibility:** ↩️ Easy to change later — Low–Medium (Day 5 UI, prompt template, and PDF export changes).
- **Conflict (C-09 — Continuous 500–800w prose (Part A) vs Interactive verbatim cards (Studies 03, 09, 11, 13, 15, 17)):**
  - *Side A:* Part A hypothesised a continuous 500–800 word hedged prose synthesis plus a paid 'final hardest question'.
  - *Side B:* Ten studies unanimously reject gating the 'final hardest question', and Studies 03, 09, 11, 13, 15, and 17 show 3–4 short verbatim-quote cards with mandatory Fits / Edit / Remove controls defeat Barnum gullibility (4.26/5) and the Eureka Heuristic before compiling the letter.
- **Depends on:** D-01-01
- **Affects:** D-05-04, D-11-01, D-12-01, D-12-02

**Options (What the Evidence Says):**

1. **100% complete free Day 5 + Two-Stage Reveal (3–4 verbatim Fits/Edit/Remove cards → compiled 500–700w letter); drop 'final hardest question'** *(Research recommendation)*
   - *Description:* Give full cognitive closure free (no gated cliffhanger). Show 3–4 short hedged cards quoting the user's own words with Fits / Edit / Remove buttons, then compile approved cards into the 500–700w letter + 'In your words' 14-day reversible steps; monetise only permanent artifacts (Visual Map, PDF, Silhouette).
   - *Evidence for:* Defeats Forer/Barnum gullibility [Study 03, ref 85; Study 15, ref 123, 124] and Laukkonen's Eureka false-truth heuristic [Study 17, ref 43], harnesses ethical IKEA ownership + Reciprocity [Study 05, ref 29, 30], eliminates dark-pattern cliffhanger anxiety [Study 08, ref 37; Study 13, ref 46], and powers WVCC verification [Study 11, ref 12, 13].
   - *Evidence against:* Slightly fewer paywall curiosity hooks than gating a 'hardest question', which must be tested for paid conversion [Study 04, ref 56; Study 05, ref 1].
   - *Solo-founder cost/effort:* Moderate Day 5 frontend card state + PDF compilation.
   - *Effect on users (incl. vulnerable groups):* Protects high-intolerance-of-uncertainty and vulnerable users from bait-and-switch distress and prevents uncritical acceptance of AI prose [Study 13, ref 46; Study 17, ref 43].
   - *Risks:* If paid conversion falls below 4%–5%, artifacts (Visual Map/PDF craft) must improve rather than re-introducing cliffhangers [Study 05, ref 1].
   - *Market differences (IN / US / EU):* Avoids Truity-style resentment in US/EU and satisfies India CCPA / EU DSA dark-pattern rules [Study 05, ref 39; Study 08, ref 37].
2. **100% complete free Day 5, delivered directly as a 500–800w hedged essay (Part A format)**
   - *Description:* Drop the gated 'final hardest question', but skip interactive cards and render a single continuous 500–800 word hedged synthesis with a simple 'Did this land?' button.
   - *Evidence for:* Simpler UI to build and closer to a traditional reflective letter [Study 09, ref 55].
   - *Evidence against:* Long polished AI prose triggers high Barnum acceptance and the Eureka Heuristic without forcing users to check whether claims actually match their own words, and undermines WVCC signal integrity [Study 11, ref 12; Study 15, ref 123; Study 17, ref 43].
   - *Solo-founder cost/effort:* Lower Day 5 frontend complexity.
   - *Effect on users (incl. vulnerable groups):* Harder to read on mobile under stress/ADHD and higher risk of passive over-trust in AI wording [Study 09, ref 2, 5; Study 17, ref 43].
   - *Risks:* Inflated false-positive 'Did this land?' metrics masking generic AI summaries [Study 11, ref 12].
   - *Market differences (IN / US / EU):* Dense mobile walls of text hurt budget-Android Indian readers most [Study 09, ref 26, 27].
3. **Retain the gated 'final hardest question' behind the Day 5 paywall** **[NOT ADVISABLE]**
   - *Why not advisable:* Unanimously rejected across Studies 03, 04, 05, 06, 08, 09, 13, and 15 as an anxiety-exploiting cliffhanger that risks dark-pattern enforcement under India CCPA, EU DSA, and UT HB 452.
   - *Description:* Deliver the written synthesis free, but lock a personalised 'final hardest question' inside the paid keepsake tier.
   - *Evidence for:* Curiosity gaps can lift short-term conversion in commercial personality quizzes like Truity [Study 04, ref 56].
   - *Evidence against:* Exploits intolerance of uncertainty at an emotionally vulnerable moment, drives 1-star bait-and-switch backlash, and risks dark-pattern violations [Study 04, ref 56; Study 05, ref 35, 38; Study 08, ref 37; Study 13, ref 46].
   - *Solo-founder cost/effort:* Minimal build effort.
   - *Effect on users (incl. vulnerable groups):* Leaves low-income and anxious users feeling cut off from closure if they cannot pay [Study 13, ref 46].
   - *Risks:* Brand-trust destruction and regulatory scrutiny.
   - *Market differences (IN / US / EU):* Violates India CCPA Dark Patterns Guidelines 2023 and EU DSA Art. 25 norms [Study 08, ref 37, 38].

- **Research recommendation (Confidence: High · Studies: 02, 03, 04, 05, 08, 09, 11, 13, 15, 17):** Deliver 100% free Day 5 closure (permanently dropping the gated 'final hardest question') using the Two-Stage Reveal: 3–4 verbatim Fits/Edit/Remove cards compiling into a 500–700w letter and 14-day reversible if-then steps.
- **What would change the recommendation:** Blinded decoy trials proved continuous prose carries zero Barnum/Eureka inflation (never re-introducing the gated cliffhanger question).
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-03-04 · Human-authored vs AI-adaptive question ratio and output lints
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral lock the 80% human-authored / 20% AI-adaptive question split guarded by synchronous anti-advice output lints?
- **Why it matters:** Constraining AI generation prevents chatbot sycophancy, clinical drift, and dangerous advice incidents like NEDA's Tessa, while keeping prompts reproducible and auditable.
- **Reversibility:** ↩️ Easy to change later — Low–Medium (prompt orchestration and lint rule adjustments).
- **Depends on:** D-01-01
- **Affects:** D-04-03, D-20-01, D-20-05

**Options (What the Evidence Says):**

1. **80% human-authored (60% core + 20% entry-point) + 20% AI-adaptive with synchronous lints** *(Research recommendation)*
   - *Description:* Use 3 differentiated human-authored 5-day arcs grounded in MI, Clean Language, concrete Socratic inquiry, and SFBT, restricting LLM generation to the 20% adaptive question, <40w Bridge, and Day 5 synthesis—each gated by synchronous server-side lints blocking advice, clinical labels, 'Why?' prompts, AI 'I feel' verbs, and >40w Bridges.
   - *Evidence for:* Prevents NEDA Tessa-style advice drift [Study 04, ref 38], RLHF sycophancy [Study 04, ref 11, 12], and clinical over-reach while keeping mobile 4G latency <3.8s p95 [Study 11, ref 65; Study 17, ref 14, 16].
   - *Evidence against:* Requires upfront editorial craft for each new milestone wave [Study 04, ref 8].
   - *Solo-founder cost/effort:* Moderate editorial effort per wave; simple deterministic regex + schema lints.
   - *Effect on users (incl. vulnerable groups):* Consistent, dignified, non-preachy pacing that feels authored rather than robotic or sycophantic [Study 04, ref 11; Study 17, ref 14].
   - *Risks:* Awkward hand-off between fixed and adaptive questions unless bridged cleanly (see D-05-05) [Study 17, ref 1].
   - *Market differences (IN / US / EU):* Essential for German Heilkunde / US IL-NV statutory safe harbours and Indian cultural reliability [Study 08, ref 11, 14].
2. **Mostly dynamic AI-generated questions (80%+ LLM)**
   - *Description:* Let a frontier LLM dynamically generate nearly every question from a master system prompt.
   - *Evidence for:* Faster to spin up new life-event entry points without authoring fixed arcs [Study 04, ref 70].
   - *Evidence against:* High risk of advice leakage, sycophantic agreement, pop-psych myth injection, cultural bias, and indistinguishable UX from free ChatGPT [Study 04, ref 8, 11, 12, 38; Study 14, ref 105].
   - *Solo-founder cost/effort:* Lower initial writing; far higher ongoing red-teaming and safety risk.
   - *Effect on users (incl. vulnerable groups):* Higher risk of inappropriate advice or stigmatising responses for vulnerable users [Study 08, ref 61].
   - *Risks:* Commoditisation and statutory non-compliance.
   - *Market differences (IN / US / EU):* Severe caste/dialect drift in India and statutory risk in IL/NV/DE [Study 08, ref 14; Study 14, ref 105].

- **Research recommendation (Confidence: High · Studies: 04, 08, 11, 15, 17):** Lock the 80% human-authored / 20% AI-adaptive ratio backed by synchronous server-side anti-advice, anti-clinical, and anti-sycophancy lints.
- **What would change the recommendation:** Adversarial red-teaming across 10,000 turns showed zero advice drift, sycophancy, or subgroup bias from raw dynamic LLMs.
- **Your Answer:**
  - Choice: `[ eighty_twenty_linted ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-03-05 · Cultural framing of the core pattern question and anti-gaslighting
*Tier B · ↩️ Easy to change later*

- **Decision:** How should Spiral phrase its core ownership question across individualist and collectivist contexts?
- **Why it matters:** Part A's binary question ('Is this yours, or was it handed to you?') implicitly frames family obligation as inauthentic—risking filial guilt in India—while purely internal framing can gaslight users facing real caste, racism, or visa constraints.
- **Reversibility:** ↩️ Easy to change later — Low (prompt bank and editorial rubric updates).
- **Depends on:** D-01-02
- **Affects:** D-07-02, D-17-01, D-20-01

**Options (What the Evidence Says):**

1. **Secular 3-way commitment sorting + structural anti-gaslighting rules** *(Research recommendation)*
   - *Description:* Replace the binary frame with: 'Which carried commitments do you consciously choose to stand behind, renegotiate, or set down—and at what real cost?' Keep default copy 100% secular ('Deep Roots, Secular Surface') and forbid reframing caste, racism, queer/trans safety, poverty, or visa law as internal self-doubt.
   - *Evidence for:* Self-Determination Theory & cross-cultural selfhood studies across 33 nations prove autonomy coexists with chosen relatedness (Chirkov 2003; Vignoles 2016) [Study 02, ref 54; Study 15, ref 80, 81, 93]; validates real minority stress and structural constraints [Study 02, ref 98, 100; Study 13, ref 25, 31].
   - *Evidence against:* Slightly longer question phrasing than Part A's 9-word hook; needs crisp mobile editing to stay ≤28 words [Study 17, ref 5].
   - *Solo-founder cost/effort:* Low (editorial standard + prompt lint).
   - *Effect on users (incl. vulnerable groups):* Honours chosen family ties in India/diaspora without trapping users, and protects Dalit, Muslim, queer, disabled, and low-income users from psychological gaslighting [Study 02, ref 98, 101; Study 13, ref 30, 31].
   - *Risks:* Minimal; validates cleanly in Phase-3 multi-community Indian pilots.
   - *Market differences (IN / US / EU):* Unifies India (relational responsibility / maryada), US (self-authorship), and EU (autonomous discernment) without sectarian Sanskrit terminology [Study 15, ref 81, 93, 94].
2. **Retain Part A's binary 'Is this yours, or was it handed to you?'**
   - *Description:* Keep the punchy binary question verbatim and rely on hidden backend tags for collectivist interpretation.
   - *Evidence for:* Memorable, short English hook for Western individualist readers [Study 02, ref 53].
   - *Evidence against:* Implies that anything 'handed to you' by family/community is suspect, risking reactance or filial guilt among South Asian adults embedded in joint-family care [Study 02, ref 53, 54, 101; Study 14, ref 37].
   - *Solo-founder cost/effort:* Zero rewrite effort.
   - *Effect on users (incl. vulnerable groups):* Can feel Western-biased or alienating to collectivist users and caregivers [Study 02, ref 101; Study 14, ref 37].
   - *Risks:* Early drop-out or perceived cultural tone-deafness in India.
   - *Market differences (IN / US / EU):* Resonates better in US/EU individualist segments than in Indian metro/Tier-2 families [Study 02, ref 53, 54].
3. **Use classical Sanskrit philosophical terms (svadharma / karma) in Indian UI copy**
   - *Description:* Explicitly frame Indian journeys around Gita concepts like svadharma and niṣkāma karma.
   - *Evidence for:* Familiar philosophical lineage for some Hindu readers [Study 15, ref 85, 86].
   - *Evidence against:* Svadharma carries historic varna/caste associations that alienate Dalit, Navayana Buddhist, Muslim, Christian, Sikh, and secular Indian users [Study 15, ref 86; Study 17, ref 64].
   - *Solo-founder cost/effort:* Low.
   - *Effect on users (incl. vulnerable groups):* Excludes religious minorities and caste-oppressed communities in India [Study 02, ref 98].
   - *Risks:* Accusations of sectarian or caste-coded framing.
   - *Market differences (IN / US / EU):* Fails India's inclusion mandate and does not translate to EU/US.

- **Research recommendation (Confidence: High · Studies: 15, 17, 02, 06, 13, 14):** Adopt secular 3-way commitment sorting ('stand behind, renegotiate, or set down—and at what real cost?') with hard structural anti-gaslighting guardrails.
- **What would change the recommendation:** Blinded cross-community Indian comprehension trials showed zero filial-guilt reactance from Part A's binary wording.
- **Your Answer:**
  - Choice: `[ three_way_secular_antigaslight ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 4 of 20 — Tech stack

*Launch platform sequence, application framework and regional hosting, AI model routing, and zero-permission client architecture.*

### Tier A — Yazh Must Decide

#### D-04-01 · Launch platform and app-store rollout sequence
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch · Conflict C-11*

- **Decision:** Which platform sequence should Spiral use for v4 launch?
- **Why it matters:** Launching on web versus native app stores dictates solo-founder build speed, 0% vs 15%–30% payment commissions, Play Store 12-tester personal-account hurdles, and device-permission surface.
- **Reversibility:** 🔒 Hard to undo — Medium–High (building native iOS/Android apps adds months of dual-codebase maintenance and store-review coupling).
- **Conflict (C-11 — Play Store testing in Weeks 8–12 (Pipeline Draft) vs Web/PWA-first → Phase 4/5 DUNS Play TWA):**
  - *Side A:* The earlier Pipeline Draft scheduled Google Play Store testing in Weeks 8–12.
  - *Side B:* Studies 01, 04, 05, 08, 10, and 16 strongly favour launching Web/PWA-first (0% store fee, immediate reach on 93.9% Android India + iOS/desktop, zero AD_ID/SDK surface), adding a DUNS-verified Play Store TWA only in Phase 4/5 and Expo in Year 2.
- **Depends on:** D-01-02
- **Affects:** D-04-02, D-04-04, D-12-05, D-13-03, D-14-02, D-16-01, D-20-04

**Options (What the Evidence Says):**

1. **3-Phase Sequence: Web/PWA-first → Phase 4/5 DUNS Play TWA → Year-2 Expo** *(Research recommendation)*
   - *Description:* Launch a fast responsive PWA with HttpOnly cookies (beating Safari 7-day ITP eviction), WebCrypto IndexedDB offline drafts, and zero app-store commissions; wrap as a Google Play TWA under a D-U-N-S Organisation account once entity & PMF exist; add Expo native in Year 2.
   - *Evidence for:* Reaches ~94% Android India, UK/US iOS, and desktop immediately with 0% IAP commission [Study 01, ref 38; Study 05, ref 46], avoids Google Play's 12-tester/14-day personal developer hold [Study 08, ref 50; Study 10, ref 13], and minimises device permissions [Study 16, ref 1, 13].
   - *Evidence against:* No Play Store/App Store discovery in Months 1–4, and iOS Web Push requires home-screen installation [Study 10, ref 10].
   - *Solo-founder cost/effort:* Lowest solo-founder build and release burden (single TypeScript codebase).
   - *Effect on users (incl. vulnerable groups):* Zero 50 MB download barrier on budget ₹8,000 Indian Android phones and leaves no permanent home-screen icon for users on shared household devices [Study 09, ref 79; Study 16, ref 46].
   - *Risks:* Lower return rate if email/WhatsApp/Silent Bookmark flows fail to replace native push (must track D1→D2 return closely) [Study 10, ref 10].
   - *Market differences (IN / US / EU):* Especially advantageous in India (low storage phones + 1-tap web UPI) and EU (avoids Apple IAP spread) [Study 01, ref 38, 39].
2. **Launch Web PWA + Google Play TWA together in Weeks 8–12**
   - *Description:* Ship the Play Store Android TWA early alongside the initial web release.
   - *Evidence for:* Tests Android Play Store ASO discovery and TWA IME keyboard privacy flag (`IME_FLAG_NO_PERSONALIZED_LEARNING`) earlier [Study 10, ref 1; Study 16, ref 46].
   - *Evidence against:* Requires an incorporated DUNS Organisation account early (or 12-tester/14-day personal hold), Play Health Content & AI-Generated Content review delays, and Play Billing rules on digital keepsakes [Study 08, ref 47, 48, 50].
   - *Solo-founder cost/effort:* Adds 2–4 weeks of Play Console compliance and TWA packaging before product-market fit.
   - *Effect on users (incl. vulnerable groups):* Familiar Play Store install path for Android users; creates a visible app icon unless discreet alias is enabled [Study 14, ref 92].
   - *Risks:* Play India User Choice Billing takes 11%–26% vs 2.36% web Razorpay [Study 05, ref 49; Study 08, ref 47].
   - *Market differences (IN / US / EU):* Helps Android India discovery; does not cover iOS US/UK/NL [Study 10, ref 1, 2].
3. **Native / Cross-platform iOS + Android apps (Expo/Flutter) on Day 1**
   - *Description:* Build and ship directly to Apple App Store and Google Play before or alongside web.
   - *Evidence for:* Native push notifications, App Store visibility, and full OS biometric/secure-enclave integration [Study 10, ref 1, 2].
   - *Evidence against:* 15%–30% IAP fees, Apple Nov 2025 Guideline 5.1.2(i) AI review friction, Texas SB 2420 store age-band compliance, and higher solo-founder maintenance load [Study 05, ref 46; Study 08, ref 45, 51; Study 10, ref 13].
   - *Solo-founder cost/effort:* High (slows iteration by months; requires Apple $99/yr + store review cycles on every copy tweak).
   - *Effect on users (incl. vulnerable groups):* Higher friction for privacy-sensitive shared-phone users who cannot safely install a named reflection app [Study 16, ref 45, 46].
   - *Risks:* Margin compression on ₹149–₹299 tiers and slower early learning loops.
   - *Market differences (IN / US / EU):* Favours US/UK iOS heavy cohorts at the expense of Indian web/budget-Android accessibility [Study 01, ref 37, 38].

- **Research recommendation (Confidence: High · Studies: 10, 01, 04, 05, 08, 09, 16):** Launch Web/PWA-first (building store-mandatory deletion/reporting/consent primitives from Day 1), add a DUNS-verified Play Store TWA in Phase 4/5, and defer Expo native to Year 2.
- **What would change the recommendation:** Stage-1 pilot data proved Web/PWA + WhatsApp/Email/Web Push Day-2 return trails native mobile apps by >35%–40%.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-04-02 · Application framework, JS payload budget, and regional cloud stack
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch · Conflict C-06*

- **Decision:** Which web framework, initial JavaScript payload target, and regional database/hosting stack should power Spiral v4?
- **Why it matters:** Your stack governs solo-founder build speed, EU/India data-residency compliance (Mumbai + Frankfurt), and real-world speed on ₹8,000 4G Android handsets.
- **Reversibility:** 🔒 Hard to undo — High (rewriting database, auth, and frontend shell after launch costs 6–12 weeks).
- **Conflict (C-06 — ≤45 KB JS budget (Study 09) vs Next.js React 19 <150 KB baseline (Study 10)):**
  - *Side A:* Study 09 targets ≤45 KB compressed JS (≤85 KB total initial payload) for ultra-fast load on budget ₹8,000 4G Android phones.
  - *Side B:* Study 10 recommends a TypeScript modular monolith on Next.js App Router (Node 22 LTS), whose React 19 hydration baseline is ~85–140 KB gzipped.
- **Depends on:** D-01-02, D-04-01
- **Affects:** D-06-03, D-12-04, D-14-01

**Options (What the Evidence Says):**

1. **Next.js App Router (<130 KB Server-Component islands) + Cloud Run (Mumbai/Frankfurt) + Dual Supabase Postgres** *(Research recommendation)*
   - *Description:* Single TypeScript modular monolith on Node 22 LTS with explicit /api/v1 Route Handlers (handler-level auth post-CVE-2025-29927, RFC 9457 errors), deployed to Google Cloud Run (asia-south1 + europe-west3) paired with isolated Mumbai + Frankfurt Supabase PostgreSQL stacks (FORCE RLS, Supavisor, PITR).
   - *Evidence for:* Co-locates compute with Vertex AI and Cloud KMS in both Mumbai and Frankfurt for GDPR/DPDP residency [Study 10, ref 20, 23, 31, 33]; reuses founder's hackathon Next.js familiarity while keeping pre-revenue burn ~$5–$18/mo [Study 12, ref 36].
   - *Evidence against:* React 19 hydration (~90–130 KB gzipped) exceeds Study 09's ≤45 KB ideal JS budget unless strict Server-Component islands are enforced and tested on real budget Android phones [Study 09, ref 76, 79; Study 10, ref 19].
   - *Solo-founder cost/effort:* Lowest solo-founder friction (one language, one repo, AI-coding friendly).
   - *Effect on users (incl. vulnerable groups):* Strong EU/India data residency and offline IndexedDB drafts; must verify LCP ≤1.8s and INP ≤150ms on physical ₹8,000 4G phones [Study 09, ref 76, 79].
   - *Risks:* Bundle bloat if client-side UI libraries creep into reflection routes [Study 09, ref 76].
   - *Market differences (IN / US / EU):* Dual Mumbai + Frankfurt regions cover both India DPDP and EU GDPR cleanly [Study 10, ref 31, 33].
2. **Ultra-light Astro/Preact shell (≤45 KB JS) + separate Node 22 API on Cloud Run + Dual Supabase**
   - *Description:* Use a minimal zero-bloat frontend shell strictly hitting Study 09's ≤45 KB JS / ≤85 KB total payload target, calling a separate TypeScript API backend on Cloud Run.
   - *Evidence for:* Guarantees maximum speed and lowest RAM usage on ₹8,000 (4GB RAM) Indian 4G Android handsets [Study 09, ref 76, 79].
   - *Evidence against:* Splits frontend and backend into two frameworks/build pipelines, increasing solo-founder maintenance overhead vs a single Next.js monolith [Study 10, ref 23].
   - *Solo-founder cost/effort:* Higher initial setup and dual-project maintenance.
   - *Effect on users (incl. vulnerable groups):* Best-in-class speed on constrained budget Android phones and weak indoor 4G networks [Study 09, ref 79].
   - *Risks:* Slower feature iteration for a solo builder.
   - *Market differences (IN / US / EU):* Greatest benefit in Tier-2/3 India 4G networks [Study 09, ref 79].
3. **Keep hackathon prototype stack (Firestore + Vercel global edge)**
   - *Description:* Extend the existing prototype directly on Firestore and Vercel rather than rebuilding on dual regional Postgres + Cloud Run.
   - *Evidence for:* Zero migration work on Day 1 [Study 10, ref 23].
   - *Evidence against:* Harder strict SQL relational integrity / FORCE RLS / regional isolation vs dual Postgres, lacks native Vertex/KMS same-region VPC co-location on Vercel, and incurs unpredictable serverless edge/read costs at scale [Study 10, ref 20, 23, 33].
   - *Solo-founder cost/effort:* Fastest Week-1 start, harder Month-6 security and residency auditing.
   - *Effect on users (incl. vulnerable groups):* Weaker structural guarantees for backup-proof crypto-shredding and regional isolation [Study 10, ref 35, 36].
   - *Risks:* Technical debt and costly migration later if GDPR/DPDP audits tighten.
   - *Market differences (IN / US / EU):* Less clean for EU Frankfurt + India Mumbai strict residency.

- **Research recommendation (Confidence: High · Studies: 10, 09, 12):** Build a Next.js App Router monolith (<130 KB Server-Component islands) on Google Cloud Run (Mumbai + Frankfurt) + dual Supabase PostgreSQL stacks, switching the client shell to Preact/Astro only if ₹8,000 4G device tests breach LCP ≤1.8s or INP ≤150ms.
- **What would change the recommendation:** Physical ₹8,000 4G Android testing fails LCP ≤1.8s / INP ≤150ms on Next.js islands, or Neon launches native AWS Mumbai compute with integrated regional auth.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-04-03 · AI model routing and per-journey compute tier
*Tier A · ↩️ Easy to change later · ⏱ Re-check before launch · Conflict C-02*

- **Decision:** Which LLM routing strategy should power daily Bridges versus Day 5 synthesis?
- **Why it matters:** AI token routing sets your variable cost per completed journey ($0.034 vs $0.155), directly impacting India's break-even paid conversion rate while balancing Bridge reflection quality.
- **Reversibility:** ↩️ Easy to change later — Very Low (model-router config switch; 1 hour of work).
- **Audit note:** ⏱ Re-check before launch: AI model names, API pricing, and regional Vertex ZDR terms change rapidly (CLAUDE-AUDIT.md D.1).
- **Conflict (C-02 — Hybrid Flash Days 1–4 + Pro Day 5 (~$0.034) vs Pro on all daily Bridges (~$0.155)):**
  - *Side A:* Study 10 conservatively routes every daily Bridge + Day 5 synthesis to Vertex Gemini Pro (~$0.155 cached/completed), pushing India's variable break-even to ~5.7% at ₹299.
  - *Side B:* Studies 05, 11, and 12 route Days 1–4 to prompt-cached Gemini 2.5 Flash and reserve Pro strictly for Day 5 synthesis (~$0.034/completed; 0.57% India break-even), hitting break-even in Month 6 vs Month 7.
- **Depends on:** D-02-01, D-03-04
- **Affects:** D-12-01, D-12-04

**Options (What the Evidence Says):**

1. **Hybrid Vertex AI ZDR: Prompt-cached Gemini 2.5 Flash (Days 1–4) + Gemini 2.5 Pro (Day 5) + Claude Sonnet failover** *(Research recommendation)*
   - *Description:* Run pre-AI safety, 20% adaptive questions, and daily Bridges on cached Flash and reserve Pro for Day 5 synthesis (~$0.0336/completed, ~$0.0119/starter), with zero-data-retention terms and DSQ failover to Claude Sonnet.
   - *Evidence for:* Delivers 88%–95% contribution margin even at ₹149–₹299 India pricing (0.57% starter break-even) and keeps 4G turn latency low [Study 05, ref 58; Study 11, ref 69; Study 12, ref 36].
   - *Evidence against:* Smaller Flash models must prove they match Pro on cultural/collectivist Bridge nuance in blinded evals [Study 10, ref 50, 64].
   - *Solo-founder cost/effort:* Low (single model-agnostic Vertex router).
   - *Effect on users (incl. vulnerable groups):* Faster mobile response times and sustainable free access for low-income users who never pay [Study 05, ref 58].
   - *Risks:* Subtle Bridge quality gap if Flash misses nuance (mitigated by blinded Golden-Set eval before launch) [Study 10, ref 64].
   - *Market differences (IN / US / EU):* Crucial for India's ₹299/₹149 unit economics; negligible cost difference on $19/€19 Western sales [Study 05, ref 58; Study 12, ref 36].
2. **Heavy Vertex AI ZDR: Gemini Pro on all daily Bridges + Day 5 (~$0.155/completed)**
   - *Description:* Use Gemini Flash-Lite for fast safety routing and flagship Gemini Pro (or Claude Sonnet) for every overnight Bridge and Day 5 synthesis.
   - *Evidence for:* Maximises reasoning depth on daily <40w Bridges, where emotional resonance drives Day-2 return; Study 12 shows Month 7 break-even is still viable under Dual-Corridor rollout [Study 10, ref 50, 64; Study 12, ref 36].
   - *Evidence against:* 4.6x higher variable AI cost; raises India's standalone break-even conversion from 0.57% to ~5.7% at ₹299 [Study 05, ref 58; Study 10, ref 50].
   - *Solo-founder cost/effort:* Same router complexity.
   - *Effect on users (incl. vulnerable groups):* Potentially richer Bridges on complex collectivist/bilingual inputs, at slightly higher response latency [Study 10, ref 64].
   - *Risks:* Higher free-tier burn if viral Indian traffic arrives before Western corridor scales.
   - *Market differences (IN / US / EU):* Easily absorbed by $19/€19/£15 Western orders; tight on ₹149–₹299 India orders [Study 12, ref 36].
3. **Google AI Studio Free Tier to eliminate pre-revenue AI cost** **[NOT ADVISABLE]**
   - *Why not advisable:* AI Studio Free Tier permits Google model training on user prompts and is barred in EEA/UK/Switzerland under March 2026 Terms—violating GDPR Art. 9 and Spiral's zero-training promise.
   - *Description:* Use free-tier developer API keys during early beta.
   - *Evidence for:* $0 direct token spend [Study 10, ref 51].
   - *Evidence against:* Trains on intimate user reflections and is legally prohibited in EEA/UK/CH under March 2026 Terms [Study 10, ref 51].
   - *Solo-founder cost/effort:* Trivial initially, unlawful on launch.
   - *Effect on users (incl. vulnerable groups):* Betrays intimate user privacy and exposes vulnerable reflections to human reviewers/training [Study 10, ref 51].
   - *Risks:* Severe GDPR Art. 9 / DPDP breach and brand collapse.
   - *Market differences (IN / US / EU):* Unusable in EU/UK/CH and unethical in India/US.

- **Research recommendation (Confidence: High · Studies: 05, 10, 11, 12):** Default to prompt-cached Vertex AI ZDR Gemini 2.5 Flash (Days 1–4) + Gemini 2.5 Pro (Day 5) with Claude Sonnet failover, promoting Bridges to Pro only if blinded Golden-Set evals show ≥10% higher quality.
- **What would change the recommendation:** Blinded Golden-Set rubric evaluations (N=200 trajectories) show Pro beats Flash by ≥10% on daily Bridges, or Claude Sonnet beats Gemini by ≥15% on Indian collectivist nuance.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-04-04 · Zero-permission client surface and CI network-egress firewall
*Tier B · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Should Spiral enforce strict browser/OS permission stripping and an automated CI zero-third-party-egress gate?
- **Why it matters:** Embedded third-party SDKs and default tracking headers caused multimillion-dollar FTC fines and the Aug 2025 Flo Health / Meta wiretapping verdict; automating enforcement in CI prevents accidental regressions.
- **Reversibility:** 🔒 Hard to undo — Medium (remediating leaked SDK telemetry post-breach is legally irreversible).
- **Depends on:** D-04-01
- **Affects:** D-11-02, D-14-01, D-20-04

**Options (What the Evidence Says):**

1. **Strict zero-permission client + automated mitmproxy/Playwright zero-egress CI gate** *(Research recommendation)*
   - *Description:* Set Referrer-Policy: no-referrer and CSP connect-src 'self', omit high-entropy Accept-CH device headers, never touch fingerprinting APIs or Android sensors, strip AD_ID/<queries> from Play TWA manifests, ship iOS with NSPrivacyTracking=false + PrivacyInfo.xcprivacy, and block merges in CI if any third-party request fires.
   - *Evidence for:* Eliminates transitive SDK wiretapping liability (Flo/Meta Aug 2025 CIPA § 632 verdict, $5,000/violation) [Study 16, ref 26], passes Apple May 2024 Required Reason APIs [Study 16, ref 10, 11], and defeats browser fingerprinting [Study 16, ref 13, 14].
   - *Evidence against:* Requires ~1–2 days to wire Playwright network assertions into CI and precludes standard drop-in ad/attribution SDKs [Study 16, ref 13].
   - *Solo-founder cost/effort:* Low one-time CI setup; zero ongoing maintenance.
   - *Effect on users (incl. vulnerable groups):* Verifiable protection for IPV survivors, queer youth, and post-Dobbs users who face severe harm from leaked device/referrer metadata [Study 16, ref 45, 46].
   - *Risks:* Minimal—must explicitly allowlist only first-party API and payment-checkout redirects.
   - *Market differences (IN / US / EU):* Meets EU ePrivacy/EDPB 2/2023, US WA MHMDA/CA CIPA, India DPDP, and Apple/Google Play badges simultaneously [Study 16, ref 6, 10, 30].
2. **Standard web headers and default Firebase/analytics SDKs** **[NOT ADVISABLE]**
   - *Why not advisable:* Default mobile/web analytics SDKs auto-collect advertising IDs and transmit page/event URLs to third parties, exposing Spiral to FTC HBNR, GDPR Art. 9, and California CIPA wiretapping liability.
   - *Description:* Use out-of-the-box Next.js headers and default Firebase Analytics / crash SDKs.
   - *Evidence for:* Zero custom header configuration [Study 16, ref 1].
   - *Evidence against:* 81%–88% of audited mental-health apps leak data via embedded SDKs, triggering FTC BetterHelp ($7.8M) and Flo/Meta verdicts [Study 16, ref 17, 18, 22, 26].
   - *Solo-founder cost/effort:* Saves ~1 day initially; creates existential legal risk.
   - *Effect on users (incl. vulnerable groups):* Exposes sensitive transition-state visits to commercial ad graphs and chills candour [Study 16, ref 44].
   - *Risks:* High regulatory and lawsuit liability.
   - *Market differences (IN / US / EU):* Fails EU, US (CA/WA/FTC), and Apple/Google trust badges.

- **Research recommendation (Confidence: High · Studies: 16, 10, 08):** Enforce strict zero-permission browser/OS headers, stripped TWA/iOS manifests, and an automated CI zero-third-party-egress check on every build.
- **What would change the recommendation:** Never—build-time zero-egress verification prevents accidental third-party wiretapping liability.
- **Your Answer:**
  - Choice: `[ strict_zero_egress ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 5 of 20 — UX

*Adaptive screen density, anonymous-first onboarding, nocturnal containment and Settle pacing, Day 5 closure ceremony, and per-question wait-time design.*

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-05-01 · 4-state adaptive UI density and 'I don't know' protocol
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral use a deterministic 4-state UI (1 question/screen) and cap Green-tier 'I don't know' follow-ups at 1 concrete re-angle?
- **Why it matters:** Acute stress impairs prefrontal working memory and increases choice overload, while multi-turn persistence on 'I don't know' shames anxious, burned-out, and autistic/alexithymic adults.
- **Reversibility:** ↩️ Easy to change later — Low–Medium (frontend state machine and prompt-branching updates).
- **Depends on:** D-03-01
- **Affects:** D-05-03, D-05-05, D-06-01, D-20-02, D-20-06

**Options (What the Evidence Says):**

1. **4-State UI (Steady / Heavy / Overwhelmed / Acute) + 1Q/screen + max 1 concrete 'I don't know' re-angle** *(Research recommendation)*
   - *Description:* Show 1 chromeless question/screen (≤28w Steady/Heavy; ≤20w Overwhelmed), ≤3–4 choices, 100dvh + visualViewport pinning above mobile keyboards, and cap Green/Low-Amber 'I don't know' probing at 1 concrete situational or binary micro-step with a 1-tap skip (0 re-angles in Red/Concern).
   - *Evidence for:* Acute stress impairs dlPFC working memory (g+ = -0.30) [Study 09, ref 1, 2], excess choices trigger paralysis [Study 09, ref 9], and ~50% of autistic adults experience alexithymia where repeated emotional probing causes freeze and drop-out [Study 13, ref 53, 87, 88].
   - *Evidence against:* Reduces gentle persistence for avoidant Green-tier users who might open up on a second nudge [Study 13, ref 87].
   - *Solo-founder cost/effort:* Low–Moderate (clean deterministic UI state CSS tokens + simple turn counter).
   - *Effect on users (incl. vulnerable groups):* Protects overwhelmed, ADHD, autistic, and budget-phone users from cognitive overload and Gboard occlusion [Study 09, ref 5, 77; Study 13, ref 88].
   - *Risks:* Must ensure the single concrete re-angle feels warm and helpful rather than abrupt.
   - *Market differences (IN / US / EU):* 100dvh keyboard pinning is especially vital on 360×640dp Indian budget Android phones running bilingual Gboard [Study 09, ref 77, 79].
2. **Uniform scrolling form or chat view + multi-turn Green 'I don't know' persistence (Part A)**
   - *Description:* Use one standard screen density across all states and allow 2–3 gentle follow-up nudges when a Green-tier user selects 'I don't know'.
   - *Evidence for:* Simpler single UI state; can gently challenge classic avoidance in steady users [Study 09, ref 5].
   - *Evidence against:* Overloads stressed working memory, visually mimics chatbots, and creates shame/freeze for alexithymic, anxious, and neurodivergent adults [Study 09, ref 2, 9; Study 13, ref 53, 88].
   - *Solo-founder cost/effort:* Slightly simpler CSS initially.
   - *Effect on users (incl. vulnerable groups):* Higher abandonment among anxious, ADHD, and autistic cohorts [Study 13, ref 88].
   - *Risks:* Erodes Spiral's non-chatbot distinctiveness and Day-5 completion.
   - *Market differences (IN / US / EU):* Multi-question scroll views perform poorly on compact Indian Android screens [Study 09, ref 79].

- **Research recommendation (Confidence: High · Studies: 09, 13, 14, 15, 17):** Implement the 4-State UI (1 question/screen, 100dvh keyboard pinning) and cap Green/Low-Amber 'I don't know' persistence at 1 concrete re-angle with a 1-tap skip (0 in Red/Concern).
- **What would change the recommendation:** Mobile pilots with anxious and autistic/ADHD users showed multi-turn probing lowers drop-out without shame.
- **Your Answer:**
  - Choice: `[ four_state_one_reangle ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-05-02 · Anonymous-first <90-second onboarding with Privacy Nutrition Label
*Tier B · ↩️ Easy to change later*

- **Decision:** Should users start Day 1 anonymously within 90 seconds (saving post-Day-1) rather than registering upfront?
- **Why it matters:** Forcing upfront email/phone registration before a user experiences Question 1 destroys Day-1 conversion and alarms privacy-conscious and shared-phone users.
- **Reversibility:** ↩️ Easy to change later — Low (onboarding funnel sequence and auth trigger).
- **Depends on:** D-03-02
- **Affects:** D-08-01, D-14-02, D-20-10

**Options (What the Evidence Says):**

1. **<90s Anonymous-first onboarding → Privacy Nutrition Label → Immediate Day 1 Q1 → Post-Day-1 save** *(Research recommendation)*
   - *Description:* Neutral 18+ month/year check (boolean only, 0 DOB stored) → Kelley-style Privacy Nutrition Label + explicit GDPR Art. 9 / DPDP / WA MHMDA / Apple 5.1.2(i) consent + optional C2 toggle → readiness check → anonymous Day 1 Q1 → post-Day-1 Passkey, Magic Link, or Silent Bookmark save.
   - *Evidence for:* Eliminates upfront registration bounce, lifts privacy comprehension and candour via standardized Nutrition Labels [Study 09, ref 65; Study 16, ref 47], and meets GDPR Art. 9, DPDP Sec. 6, and Apple 5.1.2(i) before any text touches an LLM [Study 08, ref 25, 45; Study 16, ref 11].
   - *Evidence against:* Users who close the browser mid-Day-1 without saving cannot be reminded to return [Study 09, ref 72].
   - *Solo-founder cost/effort:* Moderate (anonymous session token promoted seamlessly to Passkey/Magic Link post-Day-1).
   - *Effect on users (incl. vulnerable groups):* Protects shared-phone women, IPV survivors, and closeted LGBTQ+ users who cannot safely enter personal phone numbers or household emails before testing trust [Study 09, ref 16; Study 16, ref 45, 46].
   - *Risks:* Must ensure explicit consent checkboxes are clear and unbundled without creating >90s reading fatigue [Study 08, ref 25].
   - *Market differences (IN / US / EU):* Avoids India's mobile-OTP registration trap used by Amaha/Astrotalk while satisfying EU GDPR and US WA MHMDA upfront [Study 08, ref 25, 31].
2. **Require email/password or mobile OTP account creation before Day 1 Question 1**
   - *Description:* Ask users to create a full account before seeing the first reflection question.
   - *Evidence for:* Captures contact info earlier for abandonment follow-ups [Study 09, ref 65].
   - *Evidence against:* High pre-value drop-off, triggers surveillance anxiety (71% AI privacy concern), and blocks users on shared phones who rely on Silent Bookmark Mode [Study 09, ref 16; Study 16, ref 44, 50].
   - *Solo-founder cost/effort:* Slightly simpler backend auth flow.
   - *Effect on users (incl. vulnerable groups):* Excludes privacy-vulnerable cohorts (shared-phone women, queer youth, IPV survivors) at the front door [Study 16, ref 45, 46].
   - *Risks:* Lower Day-1 start rate and weaker first-impression privacy trust.
   - *Market differences (IN / US / EU):* Especially alienating in Germany/NL (high privacy sensitivity) and Indian shared-phone households [Study 16, ref 46, 50].

- **Research recommendation (Confidence: High · Studies: 09, 08, 10, 11, 16):** Ship <90-second anonymous-first onboarding with a tabular Privacy Nutrition Label and explicit sensitive-data consent before Q1, saving via Passkey, Magic Link, or Silent Bookmark after Day 1.
- **What would change the recommendation:** Live split-testing showed upfront registration improves Day-5 WVCC without hurting Day-1 starts or shared-phone inclusion.
- **Your Answer:**
  - Choice: `[ anon_first_90s ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-05-03 · Nocturnal (20:00–04:00) Containment Mode and optional Settle affordance
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral automatically switch post-20:00 sessions to Containment Bridges and offer a skip-first Dual-Mode 'Settle' button?
- **Why it matters:** Peak reflection traffic arrives at night (22:30–02:30), when provocative challenges trigger insomnia and forced breathing exercises trigger Relaxation-Induced Anxiety in 30.8%–53.8% of anxious adults.
- **Reversibility:** ↩️ Easy to change later — Low (Bridge prompt parameter + optional UI micro-component).
- **Audit note:** Audit correction applied (CLAUDE-AUDIT.md): Study 13 [81] ('Lang, Zaccari & Fisher 2022') is excluded as probably invented; the optional Dual-Mode Settle recommendation stands on verified breathwork RCTs and Relaxation-Induced Anxiety literature [Study 09, ref 37, 40; Study 13, ref 80].
- **Depends on:** D-05-01
- **Affects:** D-20-02, D-20-06

**Options (What the Evidence Says):**

1. **Post-20:00 Containment Bridges + parking + optional skip-first Dual-Mode Settle (3 slow sighs OR 20s eyes-open Room Anchor)** *(Research recommendation)*
   - *Description:* Automatically soften Bridges after 20:00 local time into grounding containment + Masicampo-Baumeister next-day time/place parking; offer an optional 45–75s Settle widget pairing (a) 3 unforced ~0.1 Hz slow sighs (zero breath-holding) with (b) a 20s eyes-open external Room Anchor.
   - *Evidence for:* Nocturnal wakefulness impairs executive emotional regulation [Study 03, ref 34], concrete parking reduces perseverative intrusion [Study 13, ref 54, 90], cyclic sighing lowers physiological arousal in RCTs [Study 09, ref 37; Study 13, ref 80], and an eyes-open Room Anchor protects users experiencing Relaxation-Induced Anxiety or asthma [Study 09, ref 40].
   - *Evidence against:* Direct standalone RCT evidence for brief 20s eyes-open grounding is limited (note: Study 13 [81] was removed as unsupported); treat the Room Anchor as a safe low-burden alternative to breath-holding rather than a proven clinical intervention [Study 09, ref 40; Study 13, ref 80].
   - *Solo-founder cost/effort:* Low (time-of-day Bridge prompt switch + lightweight CSS Settle drawer).
   - *Effect on users (incl. vulnerable groups):* Protects nocturnal insomniacs, asthmatic users, trauma survivors uncomfortable closing eyes, and anxious adults prone to RIA [Study 09, ref 40; Study 13, ref 54].
   - *Risks:* Must remain strictly optional and skip-first so it never slows steady users.
   - *Market differences (IN / US / EU):* Critical globally given 22:00–02:00 nocturnal reflection peaks across India, US, and Europe [Study 03, ref 34, 35].
2. **Same challenging Bridges day/night + mandatory 4-7-8 breathwork intro**
   - *Description:* Use identical challenge-oriented Bridges regardless of hour and precede every session with a timed breathing animation.
   - *Evidence for:* Simpler prompt logic without local-hour branching [Study 09, ref 39].
   - *Evidence against:* Provocative late-night prompts fuel pre-sleep rumination [Study 03, ref 34; Study 13, ref 54], and forced breath-holding triggers panic/dyspnoea in anxious and asthmatic users [Study 09, ref 40].
   - *Solo-founder cost/effort:* Slightly simpler prompt template.
   - *Effect on users (incl. vulnerable groups):* Adverse sleep and respiratory effects for anxious, traumatised, and asthmatic users [Study 09, ref 40].
   - *Risks:* Higher Day-2 bounce after a bad night's sleep.
   - *Market differences (IN / US / EU):* Harmful across all markets during nocturnal hours.

- **Research recommendation (Confidence: High · Studies: 09, 13, 03, 15, 18):** Auto-switch post-20:00 sessions to Containment Bridges + next-day parking, and offer an optional skip-first Dual-Mode Settle (3 unforced slow sighs OR 20s eyes-open Room Anchor).
- **What would change the recommendation:** Controlled sleep/anxiety telemetry proved night-time challenge Bridges and breath-holding pacers cause zero bedtime rumination or RIA.
- **Your Answer:**
  - Choice: `[ nocturnal_containment_dual_settle ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-05-04 · Peak-End Day 5 closure ceremony and safe Anniversary protocol
*Tier B · ↩️ Easy to change later*

- **Decision:** How should Spiral end Day 5 and deliver optional 1-year Anniversary resurfacing safely?
- **Why it matters:** A dignified finite ending cements Spiral's anti-dependency identity via the Peak-End rule, while emailing raw past quotes a year later can expose private words on shared inboxes or re-trigger bereavement grief.
- **Reversibility:** ↩️ Easy to change later — Low (Day 5 ending UI and Anniversary email template).
- **Depends on:** D-03-03
- **Affects:** D-16-01, D-16-03, D-20-02

**Options (What the Evidence Says):**

1. **Finite book-finish Day 5 ceremony (0 streaks) + disable Anniversary on Red/flagged journeys + PIN-gated zero-content Anniversary links** *(Research recommendation)*
   - *Description:* Close Day 5 cleanly with user-authored 14-day reversible if-then steps; permanently disable Anniversary reminders on Red and safety-flagged journeys; on opted-in Green/Amber journeys, send only a zero-content PIN-gated permission link asking if they wish to view a past note.
   - *Evidence for:* Peak-End meta-analysis (Alaybek et al. 2022) shows clean satisfying endings drive lasting recall and advocacy [Study 05, ref 31]; disabling Red anniversary triggers avoids bereavement anniversary-reaction distress [Study 02, ref 90]; zero-content PIN links protect shared inboxes [Study 09, ref 16; Study 18, ref 63].
   - *Evidence against:* Requires one extra click + PIN to read the 1-year reflection versus seeing a quote directly in the inbox [Study 18, ref 63].
   - *Solo-founder cost/effort:* Low (conditional flag + neutral email template).
   - *Effect on users (incl. vulnerable groups):* Protects grieving users from ambush reminders and protects shared-inbox/IPV users from unexpected third-party exposure a year later [Study 02, ref 90; Study 14, ref 91, 92].
   - *Risks:* Slightly lower click-through on Anniversary emails (acceptable trade-off for physical/emotional safety).
   - *Market differences (IN / US / EU):* Essential across Indian shared household emails and strict GDPR/DPDP data minimisation in EU/IN [Study 09, ref 16; Study 10, ref 33].
2. **Email a verbatim past quote directly inside Day +365 emails across all tiers (Part A)** **[NOT ADVISABLE]**
   - *Why not advisable:* Sending verbatim intimate quotes inside unencrypted email bodies exposes shared-inbox users and risks painful bereavement/trauma ambush reactions.
   - *Description:* Resurface one raw answer and one question directly in the annual email text for every opted-in user.
   - *Evidence for:* Creates immediate nostalgic surprise (10Q / FutureMe style) [Study 04, ref 65; Study 18, ref 63].
   - *Evidence against:* High exposure risk if an abuser, spouse, or parent reads the email, and severe distress risk on bereavement/diagnosis anniversary dates [Study 02, ref 90; Study 14, ref 91, 92].
   - *Solo-founder cost/effort:* Minimal.
   - *Effect on users (incl. vulnerable groups):* Serious privacy and grief-ambush harm for vulnerable groups.
   - *Risks:* Data breach via email forwarding/snooping and clinical distress.
   - *Market differences (IN / US / EU):* Unsafe across all markets, especially Indian shared devices.

- **Research recommendation (Confidence: High · Studies: 09, 02, 05, 07, 10, 13, 18):** Deliver a calm streak-free Day 5 closure ceremony, permanently disable Anniversary pings on Red/flagged journeys, and use PIN-gated zero-content permission links on Green/Amber journeys.
- **What would change the recommendation:** Never—shared-inbox exposure and bereavement anniversary-reaction harms outweigh raw-quote convenience.
- **Your Answer:**
  - Choice: `[ book_closure_pin_anniversary ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-05-05 · Per-question wait-time pacing, sleep-agnostic openers, and >72h Context Refresh
*Tier B · ↩️ Easy to change later*

- **Decision:** How should Spiral pace individual questions, phrase returning openers, transition to AI turns, and welcome users back after multi-day gaps?
- **Why it matters:** Instant chatbot rhythms encourage hasty surface replies, sleep-assuming openers guilt insomniacs, sycophantic praise erodes trust, and silent multi-day gaps cause ADHD and grieving users to lose their thread.
- **Reversibility:** ↩️ Easy to change later — Very Low (CSS delay, microcopy, and conditional Context-Refresh card).
- **Audit note:** Audit caution (CLAUDE-AUDIT.md D.3): Rowe (1986)'s '+300%–700% depth' figure comes from 1980s classroom research—use it as directional support for unhurried pausing, not as a guaranteed mobile numerical target.
- **Depends on:** D-05-01
- **Affects:** D-20-01, D-20-02

**Options (What the Evidence Says):**

1. **2.5s input fade-in (0 clocks) + 90s idle starter chip + sleep-agnostic opener + ≤12w neutral receipt + >72h Context-Refresh Card** *(Research recommendation)*
   - *Description:* Cue brief pausing via a gentle 2.5s text-box fade-in (never blocking typing or showing countdowns), surface a concrete starter chip after 90s idle, open Days 2–5 with 'What, if anything, stayed with you since last time?', bridge to the 20% adaptive prompt with ≤12w neutral verbatim anchoring (0 praise), and show a zero-shame Context-Refresh Card quoting the prior Bridge after >72h gaps.
   - *Evidence for:* Directional wait-time evidence favours unhurried thinking [Study 18, ref 30], zero countdowns protect neurodivergent/anxious writers [Study 18, ref 7, 18], neutral verbatim follow-ups build trust without RLHF sycophancy [Study 17, ref 1, 6], and forgetting-curve decay after 72h makes Context Refresh essential for ADHD/caregivers [Study 18, ref 53, 54].
   - *Evidence against:* Some users accustomed to instant chat apps might find a 2.5s visual fade slightly slow unless typing works immediately on tap [Study 18, ref 30].
   - *Solo-founder cost/effort:* Low (simple CSS transition + 90s idle timer + 1 conditional card).
   - *Effect on users (incl. vulnerable groups):* Eliminates insomnia guilt, prevents blank-page autistic/ADHD inertia, and welcomes returning caregivers/grievers without streak shame [Study 18, ref 18, 52, 53].
   - *Risks:* Must ensure the textarea stays immediately focusable on tap so the 2.5s fade never feels laggy.
   - *Market differences (IN / US / EU):* Works uniformly across IN, US, and EU; starter chips help L2 English and Hinglish writers initiate faster [Study 18, ref 27].
2. **Instant chat rhythm + 'What surfaced in your sleep?' + warm AI praise + no Context Refresh**
   - *Description:* Display prompts immediately with encouraging chatbot acknowledgments ('That's so insightful!'), assume overnight sleep in openers, and skip multi-day refresher cards.
   - *Evidence for:* Familiar consumer chatbot rhythm; not supported by anti-sycophancy research [Study 04, ref 11].
   - *Evidence against:* RLHF praise erodes authentic candour [Study 04, ref 11, 12], sleep-presuming openers alienate insomniacs/shift workers, and lack of context refresh drives >72h abandonment [Study 18, ref 53, 54].
   - *Solo-founder cost/effort:* Slightly simpler UI.
   - *Effect on users (incl. vulnerable groups):* Worse retention for ADHD, caregiving, and sleep-disrupted users; feels like a generic chatbot [Study 18, ref 53].
   - *Risks:* Weak differentiation against free ChatGPT.
   - *Market differences (IN / US / EU):* Effusive US-style praise particularly jars sceptical Dutch, German, and UK readers [Study 06, ref 36].

- **Research recommendation (Confidence: High · Studies: 18, 17):** Use a non-blocking 2.5s wait-time fade-in + 90s idle starter chip, sleep-agnostic openers, ≤12w neutral verbatim receipts (zero praise), and >72h Context-Refresh Cards.
- **What would change the recommendation:** Blinded user trials (N=80) showed warm AI praise outperforms neutral receipts on trustworthiness without inducing sycophancy.
- **Your Answer:**
  - Choice: `[ calm_wait_neutral_refresh ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 6 of 20 — UI and design language

*Calm colour palette and safety tokens, Indic-safe typography, and motion/accessibility rules.*

### Tier A — Yazh Must Decide

#### D-06-01 · Colour palette and non-alarmist safety tokens
*Tier A · ↩️ Easy to change later*

- **Decision:** Which primary colour system and safety-state palette should define Spiral v4?
- **Why it matters:** Colour sets emotional calm within 50 milliseconds, governs WCAG 2.2 accessibility and glare/halation for nocturnal readers, and carries strong cultural associations in India (pure white = mourning/hospital; saffron/green = politics).
- **Reversibility:** ↩️ Easy to change later — Low (CSS design tokens; medium if brand PDFs and marketing assets are already live).
- **Depends on:** D-05-01
- **Affects:** D-06-02, D-06-03, D-07-02, D-08-01

**Options (What the Evidence Says):**

1. **Palette A ('Kora & Ratri'): Warm Mineral Paper (#F7F4EE / #1D242B) Light + Deep Indigo-Slate (#14181D / #EAE6DF) Dark + non-alarmist sand-ochre/terracotta safety** *(Research recommendation)*
   - *Description:* Use warm paper and deep indigo-slate achieving 14.28:1 Light / 14.33:1 Dark WCAG 2.2 AAA contrast, paired with warm sand-ochre (#F5ECE0/#6E4219) for concern and calm mineral-slate + terracotta (#EAECEF/#8A4B2A) for acute pauses (zero siren red).
   - *Evidence for:* Low-saturation warm neutrals reduce visual stress and halation vs pure #FFFFFF/#000000 [Study 09, ref 19, 21], avoid Indian white-mourning and political saffron/green triggers [Study 09, ref 18, 22], and eliminate siren-red panic spikes on crisis screens [Study 09, ref 17, 73].
   - *Evidence against:* Subtle warm palette is less visually loud on social-media feeds than high-saturation consumer apps [Study 09, ref 19].
   - *Solo-founder cost/effort:* Low (CSS custom properties).
   - *Effect on users (incl. vulnerable groups):* Calm, migraine-safe, dyslexia-friendly, and culturally dignified across IN, US, and EU in both daytime and midnight dark mode [Study 09, ref 21, 73].
   - *Risks:* Minimal—verify perceived warmth in 5-second cross-market test (N=60).
   - *Market differences (IN / US / EU):* Tested specifically to avoid Hindu mourning white and Indian political palettes while fitting Nordic/Dutch minimalist aesthetics [Study 09, ref 18, 22].
2. **Palette B ('Dusk Clay & Moss'): Earthy warm cream + botanical sage/moss tones**
   - *Description:* Adopt Study 09's runner-up earthy green-clay palette for a softer nature-inspired aesthetic.
   - *Evidence for:* Low-saturation green/earth tones also carry positive cross-cultural calm associations [Study 09, ref 18, 19].
   - *Evidence against:* Green accents require extra care in India to avoid political-green associations and need careful contrast verification on muted sage buttons [Study 09, ref 22, 73].
   - *Solo-founder cost/effort:* Low (CSS tokens).
   - *Effect on users (incl. vulnerable groups):* Warm and organic if WCAG 2.2 AA/AAA contrast is strictly held [Study 09, ref 73].
   - *Risks:* May visually blend into generic Headspace/Calm meditation aesthetics.
   - *Market differences (IN / US / EU):* Needs Indian cultural valence testing alongside Palette A [Study 09, ref 22].
3. **Stark #FFFFFF / #000000 minimalism with standard #DC2626 red alerts**
   - *Description:* Use pure white background, pure black ink, and standard red crisis banners.
   - *Evidence for:* Maximum raw contrast ratio (21:1) [Study 09, ref 73].
   - *Evidence against:* Triggers visual stress/halation for dyslexic and migraine-prone nocturnal readers, evokes clinical hospitals and Hindu mourning in India, and red alerts heighten threat arousal during acute distress [Study 09, ref 17, 21, 22].
   - *Solo-founder cost/effort:* Minimal.
   - *Effect on users (incl. vulnerable groups):* Harsh for midnight readers and unnecessarily alarming on crisis pauses [Study 09, ref 17, 21].
   - *Risks:* Feels sterile and clinical rather than calm and human.
   - *Market differences (IN / US / EU):* Highest cultural friction in India [Study 09, ref 22].

- **Research recommendation (Confidence: High · Studies: 09):** Adopt Palette A ('Kora & Ratri': #F7F4EE / #1D242B Light, #14181D / #EAE6DF Dark) with non-alarmist sand-ochre and mineral-slate/terracotta safety tokens.
- **What would change the recommendation:** 4-market 5-second impression testing (N≥120) showed Palette B significantly beats Palette A on perceived calm and privacy.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-06-02 · Self-hosted typography pairing and Indic diacritic protection
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral pair Newsreader (prompts) + Plus Jakarta Sans (UI/writing) + 1-tap Atkinson Hyperlegible Next with Indic 1.78 line-height rules?
- **Why it matters:** Visual separation between reflective prompts and user writing breaks chatbot muscle memory, while proper Indic line-height prevents Devanagari/Tamil matra clipping on mobile.
- **Reversibility:** ↩️ Easy to change later — Very Low (font subset WOFF2 swap and CSS rules).
- **Depends on:** D-06-01
- **Affects:** D-08-01, D-17-01

**Options (What the Evidence Says):**

1. **Self-hosted SIL OFL Pairing 1 (Newsreader + Plus Jakarta Sans + 1-tap Atkinson Hyperlegible Next) + Indic 1.78 line-height** *(Research recommendation)*
   - *Description:* Self-host subsetted WOFF2 fonts (<32 KB, zero Google Fonts CDN network pings!), pair variable serif prompts (21–28px, ≤42ch) with humanist sans inputs (17–18px, 1.62 LH), offer a 1-tap Atkinson Hyperlegible Next toggle, and enforce :lang(hi/mr/ta) { line-height: 1.78; letter-spacing: 0 } with Noto Serif/Sans Devanagari & Tamil.
   - *Evidence for:* Separates slow Socratic reading from typing [Study 09, ref 26, 28], avoids Google Fonts GDPR IP leaks, avoids unproven OpenDyslexic in favour of validated humanist legibility [Study 09, ref 30, 31], and prevents vertical clipping of Indic matras [Study 09, ref 34].
   - *Evidence against:* Adds ~28–32 KB of self-hosted WOFF2 assets (negligible on 4G when cached) [Study 09, ref 29].
   - *Solo-founder cost/effort:* Low (one-time WOFF2 subsetting).
   - *Effect on users (incl. vulnerable groups):* Improves legibility for low-vision, dyslexic, older, and Devanagari/Tamil readers without third-party font tracking [Study 09, ref 30, 31].
   - *Risks:* Minimal—must test actual Devanagari/Tamil glyph clipping on 360dp Android.
   - *Market differences (IN / US / EU):* Zero Google Fonts CDN leaks for German/EU GDPR compliance; protects future Stage-4 Indic UI [Study 09, ref 34].
2. **Single sans-serif (Inter or system UI fonts) everywhere with uniform 1.50 line-height**
   - *Description:* Use one sans-serif typeface for prompts, buttons, and inputs with zero custom font files.
   - *Evidence for:* 0 KB font payload and fastest possible first paint [Study 09, ref 28].
   - *Evidence against:* Loses the book-like editorial distinction between Spiral's questions and user writing, and uniform 1.50 line-height clips stacked Indic diacritics [Study 09, ref 26, 28].
   - *Solo-founder cost/effort:* Zero setup.
   - *Effect on users (incl. vulnerable groups):* Feels closer to standard SaaS/chat interfaces; clips Hindi/Tamil text in Stage 4 unless overridden.
   - *Risks:* Weaker Distinctive Brand Asset (Serif Bridge Card) [Study 06, ref 48].
   - *Market differences (IN / US / EU):* Hurts Indic script legibility later without explicit `:lang()` rules.

- **Research recommendation (Confidence: High · Studies: 09, 08):** Self-host SIL OFL Pairing 1 (Newsreader + Plus Jakarta Sans + 1-tap Atkinson Hyperlegible Next, <32 KB WOFF2) with :lang(hi/mr/ta) 1.78 line-height protection.
- **What would change the recommendation:** Reading trials showed a single-typeface system matches serif/sans voice separation on comprehension and reflection quality.
- **Your Answer:**
  - Choice: `[ pairing1_indic_safe ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-06-03 · Motion restraint, abstract visual direction, and native WCAG 2.2 accessibility
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral ban chatbot streaming cursors and character illustrations in favour of calm fades, abstract topographic contours, and native WCAG 2.2 accessibility?
- **Why it matters:** Streaming typewriter animations trigger chatbot anthropomorphism and motion fatigue, figurative human illustrations risk identity exclusion, and JS accessibility overlays attract ADA lawsuits.
- **Reversibility:** ↩️ Easy to change later — Low (CSS motion tokens and SVG asset swaps).
- **Depends on:** D-04-02, D-06-01
- **Affects:** D-08-01, D-10-01

**Options (What the Evidence Says):**

1. **150–280ms calm fades (0ms Quick-Exit) + zero streaming cursors + abstract topographic visuals + native WCAG 2.2 AA/AAA** *(Research recommendation)*
   - *Description:* Render complete gentle fades (opacity-only under prefers-reduced-motion), use Phosphor MIT SVGs and non-figurative topographic contours (no human avatars/characters), enforce 48×48dp touch targets, and build native semantic HTML/ARIA (zero third-party accessibility overlay widgets).
   - *Evidence for:* Prevents visually induced motion sickness [Study 09, ref 41, 42], eliminates anthropomorphic chatbot cues [Study 04, ref 8], avoids out-group identity alienation from figurative illustrations [Study 09, ref 14], and avoids broken JS overlay ADA/Unruh litigation [Study 09, ref 73, 83].
   - *Evidence against:* Less playful/cute visual charm than mascot-led apps like Finch or Headspace [Study 04, ref 40].
   - *Solo-founder cost/effort:* Low (MIT icons + procedural SVG contours + semantic HTML).
   - *Effect on users (incl. vulnerable groups):* Inclusive across every gender, race, caste, body, and disability; safe for vestibular-sensitive and screen-reader users [Study 09, ref 41, 73].
   - *Risks:* Minimal; matches adult editorial workbook tone.
   - *Market differences (IN / US / EU):* Native WCAG 2.2 AA meets EU European Accessibility Act (June 2025), UK Equality Act, and US ADA standards [Study 08, ref 38; Study 09, ref 73].
2. **Token-streaming typewriter text + illustrated human/mascot characters**
   - *Description:* Stream AI responses word-by-word like ChatGPT and illustrate life events with warm figurative characters.
   - *Evidence for:* Masks LLM server latency perceptually [Study 09, ref 41].
   - *Evidence against:* Reinforces chatbot/companion illusion, triggers vestibular irritation, and figurative depictions routinely alienate non-majority identities across caste, race, gender, and disability [Study 04, ref 8; Study 09, ref 14, 41].
   - *Solo-founder cost/effort:* Higher custom illustration cost across 18 inclusive milestones.
   - *Effect on users (incl. vulnerable groups):* Increases anthropomorphism and risks representational exclusion [Study 09, ref 14].
   - *Risks:* Directly weakens Spiral's 'not a chatbot' positioning.
   - *Market differences (IN / US / EU):* Especially hard to illustrate inclusively across India, US, and Europe simultaneously.

- **Research recommendation (Confidence: High · Studies: 09, 08):** Use calm 150–280ms fades (0ms Quick-Exit), ban streaming cursors and character mascots, ship abstract topographic visuals + Phosphor SVGs, and enforce native WCAG 2.2 AA/AAA.
- **What would change the recommendation:** Never on chatbot streaming cursors or third-party JS accessibility overlays.
- **Your Answer:**
  - Choice: `[ calm_motion_topographic_native_a11y ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 7 of 20 — Brand identity

*Brand renaming direction, personality and Distinctive Brand Assets, plain-language journey titles, and formal trademark clearance.*

### Tier A — Yazh Must Decide

#### D-07-01 · Primary brand name direction ('Spiral' vs Phase-0 rename)
*Tier A · 🔒 Hard to undo · Conflict C-01*

- **Decision:** Should Spiral rename before v4 build and public launch, and which candidate direction should advance to formal trademark clearance?
- **Why it matters:** Your brand name is the hardest one-way door once domains, entities, SEO links, and trademarks are filed. Study 06 uncovered both a direct European medical-meaning collision and crowded Class 9/42/44 software marks.
- **Reversibility:** 🔒 Hard to undo — Very High (rebranding after launch loses SEO equity, domain trust, store reviews, and trademark filing fees).
- **Conflict (C-01 — Keep working name 'Spiral' (Part A) vs Phase-0 Rename (Studies 06, 09, 13, 17)):**
  - *Side A:* Part A uses 'Spiral' as the working name (familiar to the founder and hackathon prototype).
  - *Side B:* Studies 06 & 17 found that Dutch 'spiraal' and German 'Spirale' primarily mean contraceptive IUD, Hindi 'bhanwar'/Tamil 'suzhal' evoke whirlpools, English 'spiralling' evokes panic loops, and Class 9/42/44 marks (incl. confirmed Every's Spiral AI product) collide.
- **Depends on:** D-01-01, D-01-02
- **Affects:** D-07-02, D-07-04, D-08-01, D-09-01

**Options (What the Evidence Says):**

1. **Rename in Phase 0: test Waymark (#1), Oriel (#2), and Morrowmark / Clearwake (#3) before filing** *(Research recommendation)*
   - *Description:* Run a 4-market 5-second test (N=120 across IN, NL, DE, UK/US) on the top 3 clean finalists and advance the winner to trademark counsel clearance before building v4 domains and entity branding.
   - *Evidence for:* Eliminates Dutch/German IUD meaning ('spiraal'/'Spirale') [Study 06, ref 58, 59], eliminates 7-language panic-loop priming [Study 06, ref 57], avoids confirmed collisions like Every's Spiral [Study 06, ref 52, 53], and anchors calm orientation imagery [Study 06, ref 54].
   - *Evidence against:* Requires ~1–2 weeks of 5-second user testing and letting go of the familiar prototype working name [Study 06, ref 52].
   - *Solo-founder cost/effort:* Low pre-build; saves massive post-launch rebrand pain.
   - *Effect on users (incl. vulnerable groups):* Prevents anxious panic priming ('don't spiral') and avoids embarrassing IUD misinterpretation for Dutch/German users [Study 06, ref 57, 59].
   - *Risks:* Finalist still requires formal attorney knock-out search before domain/entity lock (see D-07-04).
   - *Market differences (IN / US / EU):* Critical if launching in Netherlands (Stage 1) or Germany (Stage 3), and beneficial in English/India too [Study 06, ref 57, 59].
2. **Retain 'Spiral' (or composite like 'Spiral Five') globally**
   - *Description:* Keep the working name across India, Europe, and the US.
   - *Evidence for:* Zero transition effort from prototype; evokes iterative upward growth to some English speakers [Study 06, ref 52].
   - *Evidence against:* Direct Dutch/German IUD medical noun collision [Study 06, ref 58, 59], English anxious 'spiralling' idiom [Study 06, ref 57], and crowded Class 9/42/44 AI/anxiety marks including confirmed Every's Spiral [Study 06, ref 52].
   - *Solo-founder cost/effort:* Low today; high risk of forced cease-and-desist rebrand later.
   - *Effect on users (incl. vulnerable groups):* Negative panic association for anxious English/Hinglish users and medical IUD confusion in NL/DE [Study 06, ref 57, 59].
   - *Risks:* Trademark refusal or opposition in US/EU/IN and poor organic conversion in NL/DE.
   - *Market differences (IN / US / EU):* Severely damaged in NL and DE; crowded in US/UK App Stores [Study 06, ref 58, 59].
3. **Choose a different founder-selected name not on Study 06's shortlist**
   - *Description:* Keep renaming in Phase 0, but test an alternative name of Yazh's choosing against the same multilingual and trademark criteria.
   - *Evidence for:* Not covered by research — any new candidate must undergo the same 6-language semantic check (EN/HI/TA/NL/DE/ES) and Class 9/41/42/44 trademark screening [Study 06, ref 52, 57].
   - *Evidence against:* Adds 1–2 weeks for fresh linguistic and knock-out vetting.
   - *Solo-founder cost/effort:* Low–Moderate.
   - *Effect on users (incl. vulnerable groups):* Depends on the chosen candidate passing anxious-valence and multilingual checks.
   - *Risks:* Unvetted names can hide cross-language collisions.
   - *Market differences (IN / US / EU):* Must pass India, NL, DE, UK, and US checks before locking.

- **Research recommendation (Confidence: High · Studies: 06, 09, 12, 13, 17):** Rename 'Spiral' in Phase 0 before v4 build, advancing Waymark (#1), Oriel (#2), and Morrowmark / Clearwake (#3) to a 4-market 5-second test and trademark counsel clearance.
- **What would change the recommendation:** Trademark counsel cleared a composite mark in all 4 jurisdictions AND Dutch/German/anxious-user testing showed 0% IUD or panic-loop bounce.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-07-02 · Brand personality, Distinctive Brand Assets, and regional value framing
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral anchor its brand on High Responsibility + High Simplicity with 5 engineered Distinctive Brand Assets and market-calibrated framing?
- **Why it matters:** A consistent cross-cultural personality and 5 distinctive visual/verbal cues build memory without expensive ad spend, while uniform US individualist copy alienates Indian and European audiences.
- **Reversibility:** ↩️ Easy to change later — Low–Medium (brand guide and landing-page messaging).
- **Depends on:** D-03-05, D-06-01, D-07-01
- **Affects:** D-07-03, D-08-01, D-09-01, D-10-01

**Options (What the Evidence Says):**

1. **Geuens High Responsibility + High Simplicity + 5 DBAs + market-calibrated value framing** *(Research recommendation)*
   - *Description:* Build 5 consistent Distinctive Brand Assets (5-Night Linear Arc, 'Opens tomorrow morning', <40w Serif Bridge Card, 'In your words', Topographic Silhouette) while calibrating value copy per corridor: India = family-aware discernment; US = anti-sycophancy self-authorship; EU/UK = understated zero-tracking reflection.
   - *Evidence for:* Geuens et al.'s Responsibility/Simplicity dimensions replicate across individualist and collectivist cultures better than Aaker's US traits [Study 06, ref 45, 46, 47]; Ehrenberg-Bass shows distinctive assets drive recall [Study 06, ref 34, 48]; cross-cultural value calibration boosts comprehension [Study 06, ref 16, 35, 36].
   - *Evidence against:* Requires maintaining 3 lightweight regional landing-page value angles instead of 1 global homepage copy [Study 06, ref 35].
   - *Solo-founder cost/effort:* Low (3 landing-page hero variants sharing identical mechanics).
   - *Effect on users (incl. vulnerable groups):* Feels culturally grounded rather than imported US self-help hype [Study 06, ref 16, 17].
   - *Risks:* Minimal when core mechanics stay 100% unified globally.
   - *Market differences (IN / US / EU):* Directly bridges India, US, and NL/DE cultural expectations [Study 06, ref 16, 35, 36].
2. **Uniform US individualist 'break free and find your true self' copy + Jungian brand archetypes**
   - *Description:* Use one identical brand story and empowerment slogan across all countries.
   - *Evidence for:* Single global copy deck to maintain [Study 06, ref 35].
   - *Evidence against:* Aaker/Jungian brand frameworks replicate poorly outside the US, and 'break free' slogans trigger filial-guilt reactance in India and scepticism in Germany/NL [Study 06, ref 17, 45, 46].
   - *Solo-founder cost/effort:* Saves ~1 day of copywriting.
   - *Effect on users (incl. vulnerable groups):* Alienates collectivist Indian users and privacy-sceptical Europeans [Study 06, ref 17, 46].
   - *Risks:* Lower conversion in both India and Europe.
   - *Market differences (IN / US / EU):* Only tailored for US individualist segments.

- **Research recommendation (Confidence: High · Studies: 06, 09, 14, 15, 17):** Anchor brand personality on High Responsibility + High Simplicity with 5 engineered Distinctive Brand Assets and market-calibrated regional framing.
- **What would change the recommendation:** Cross-cultural comprehension trials in Tier-1/2 India and Germany showed identical trust and conversion from uniform US copy.
- **Your Answer:**
  - Choice: `[ responsibility_simplicity_5dba ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-07-03 · Journey title register (plain situational vs poetic)
*Tier B · ↩️ Easy to change later*

- **Decision:** Should life-event journeys use plain situational titles or evocative literary titles?
- **Why it matters:** Stressed, neurodivergent, and second-language users searching at midnight need immediate clarity on which journey fits their situation—and plain titles directly match long-tail SEO queries.
- **Reversibility:** ↩️ Easy to change later — Very Low (UI string and URL-slug/title update).
- **Depends on:** D-03-01, D-07-02
- **Affects:** D-08-01, D-09-01

**Options (What the Evidence Says):**

1. **Two-Tier Plain-Language Descriptive Register ('After a layoff or job loss')** *(Research recommendation)*
   - *Description:* Use clear everyday situational titles paired with inclusive readiness-aware subtitles across all 18 entry points (e.g., 'Stepping into a bigger chapter' for positive milestones; 'After a layoff or job loss').
   - *Evidence for:* High processing fluency improves trust and selection speed under stress [Study 06, ref 56, 74], aligns with WCAG cognitive accessibility [Study 06, ref 73], and matches exact life-event Category Entry Points and SEO terms [Study 06, ref 34].
   - *Evidence against:* Feels less literary or mysterious than boutique editorial titles [Study 06, ref 56].
   - *Solo-founder cost/effort:* Low.
   - *Effect on users (incl. vulnerable groups):* Reduces cognitive friction for stressed, autistic/ADHD, and L2 English/Hinglish users [Study 06, ref 56, 73].
   - *Risks:* Minimal.
   - *Market differences (IN / US / EU):* Critical for Indian Tier-2 L2 English and European non-native English readers [Study 06, ref 34, 73].
2. **Poetic / Metaphorical titles ('The Unmooring', 'The Threshold', 'The Fog')**
   - *Description:* Name journeys with atmospheric literary chapter titles for emotional resonance.
   - *Evidence for:* Distinctive literary aesthetic for arts/humanities readers [Study 06, ref 74].
   - *Evidence against:* Low processing fluency slows stressed users, confuses literal autistic thinkers and L2 readers, and weakens life-event SEO discoverability [Study 06, ref 56, 73].
   - *Solo-founder cost/effort:* Low.
   - *Effect on users (incl. vulnerable groups):* Creates unnecessary ambiguity for neurodivergent and L2 English users [Study 06, ref 73].
   - *Risks:* Higher onboarding hesitation and weaker organic search match.
   - *Market differences (IN / US / EU):* Harder to translate cleanly across Hindi, Tamil, Dutch, and German.

- **Research recommendation (Confidence: High · Studies: 06, 14):** Enforce plain everyday situational titles with inclusive readiness-aware subtitles across all 18 entry points.
- **What would change the recommendation:** Onboarding A/B tests with stressed, neurodivergent, and L2 users showed poetic titles match or beat descriptive titles on selection speed and Day-1 completion.
- **Your Answer:**
  - Choice: `[ plain_situational ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier C — Needs an Expert (Legal, Tax, Clinical, or Trademark)

#### D-07-04 · Formal trademark knock-out search and multi-jurisdiction filing
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** How should Spiral execute professional trademark clearance and phased filing across Classes 9, 41, 42, and 44?
- **Why it matters:** DIY exact-match searches miss phonetic/Vienna-code conflicts; filing in the home jurisdiction first (and using EUIPO's 75% SME voucher if Dutch B.V.) protects cash while locking rights before scale.
- **Reversibility:** 🔒 Hard to undo — High (trademark opposition defense or post-launch forced rebrand costs $5k–$30k+).
- **Audit note:** Placed in Tier C per CLAUDE-AUDIT.md: trademark clearance and filing strategies require qualified trademark counsel; filing fees and EUIPO SME Fund voucher windows must be re-checked before filing.
- **Depends on:** D-01-05, D-07-01
- **Affects:** D-08-01, D-12-04

**Options (What the Evidence Says):**

1. **Attorney phonetic knock-out search → Home-jurisdiction filing first (Phase 3) → USPTO/UKIPO/EUIPO expansion (Phase 5)** *(Research recommendation)*
   - *Description:* Commission trademark counsel for comprehensive phonetic/similarity clearance on the chosen finalist across Classes 9, 41, 42, and 44; file first in home entity jurisdiction (IP India at ₹4,500/class MSME rate or EUIPO with 75% SME Fund voucher if NL B.V.), then expand via Madrid Protocol / national filings before Stage-2 US scale.
   - *Evidence for:* Protects against Class 9/42/44 opposition while pacing cash outlay (~$1.4k–$2.3k IN Phase 3 vs spending $12k+ upfront across 4 offices) [Study 06, ref 52; Study 12, ref 32, 33, 34].
   - *Evidence against:* Leaves secondary markets (e.g., US) unregistered during Months 1–4 until Phase 5 filing [Study 12, ref 34].
   - *Solo-founder cost/effort:* Outsourced to trademark counsel (~1–2 hours founder review).
   - *Effect on users (incl. vulnerable groups):* Prevents confusing brand impersonation or disruptive forced mid-journey renames.
   - *Risks:* Third party could file in an uncovered jurisdiction during the 4–6 month window (mitigated by 6-month Paris Convention priority window) [Study 12, ref 33, 34].
   - *Market differences (IN / US / EU):* IP India MSME/DPIIT grants 50% fee discount; Dutch B.V. qualifies for EUIPO SME Fund voucher [Study 12, ref 32, 33].
2. **File simultaneously across IP India, EUIPO, UKIPO, and USPTO in Phase 1**
   - *Description:* Lock trademark protection across all four major territories before beta launch.
   - *Evidence for:* Maximum upfront legal certainty across every planned market [Study 12, ref 32, 33, 34].
   - *Evidence against:* High upfront cash burn ($4k–$10k+ in attorney and official multi-class fees) before confirming product-market fit [Study 12, ref 32, 34].
   - *Solo-founder cost/effort:* Outsourced; heavy early cash draw on bootstrapped runway.
   - *Effect on users (incl. vulnerable groups):* Neutral.
   - *Risks:* Wasted fees if pilot testing reveals a brand or product pivot.
   - *Market differences (IN / US / EU):* Covers all corridors immediately.
3. **Skip attorney clearance and register only a domain name** **[NOT ADVISABLE]**
   - *Why not advisable:* Unclearable phonetic collisions in crowded software/wellness Classes 9, 42, and 44 expose a solo founder to cease-and-desist orders and forced domain/app-store takedowns.
   - *Description:* Check Google/domain availability informally and launch without counsel review.
   - *Evidence for:* $0 upfront legal cost [Study 12, ref 32].
   - *Evidence against:* Misses pending applications and similar-sounding marks across Classes 9/41/42/44 [Study 06, ref 52; Study 12, ref 32, 34].
   - *Solo-founder cost/effort:* Zero upfront; catastrophic if forced to rebrand post-launch.
   - *Effect on users (incl. vulnerable groups):* Risk of sudden domain/brand disappearance breaking returning user trust.
   - *Risks:* High legal/rebrand risk.
   - *Market differences (IN / US / EU):* Dangerous across all 4 jurisdictions.

- **Research recommendation (Confidence: High · Studies: 06, 12):** Run a comprehensive attorney knock-out search across IN/EU/UK/US, file in home entity jurisdiction in Phase 3 (using MSME or EUIPO SME discounts), and extend via Paris Convention priority before Stage-2 US launch.
- **What would change the recommendation:** Non-dilutive grant funding >$50k removed early cash-staging constraints, making simultaneous 4-territory filing comfortable in Phase 1.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Trademark Attorney (IP India / EUIPO / UKIPO / USPTO)): Who I'll ask: `________` · By when: `____-__-__`

> *Good place to pause before moving to the next area.*

---

## Area 8 of 20 — Website

*Public frontstage architecture, privacy transparency pages, and cookieless route measurement.*

### Tier A — Yazh Must Decide

#### D-08-01 · Website frontstage architecture and transparency pages
*Tier A · ↩️ Easy to change later*

- **Decision:** Should the public website lead with architectural privacy + sample-question proof ('Institutional Frontstage') or a personal solo-founder story?
- **Why it matters:** Western AI trust is low (32%–39%), and privacy-sceptical visitors decide in seconds whether a reflection tool is safe enough for intimate life writing.
- **Reversibility:** ↩️ Easy to change later — Low (landing-page layout and copy iteration).
- **Depends on:** D-01-01, D-05-02, D-06-01, D-06-02, D-06-03, D-07-01, D-07-02, D-07-03, D-07-04
- **Affects:** D-09-01, D-11-02, D-14-03

**Options (What the Evidence Says):**

1. **Institutional Frontstage + Accountable Human Backstage + /what-we-see page + zero cookie banners** *(Research recommendation)*
   - *Description:* Lead the hero with 10-second contrast framing, a live 3-question interactive preview, zero-knowledge cryptographic proof ('even our founder cannot read your answers'), and RCI/EU clinical safety sign-off; publish /what-we-see (plain-language device-data audit + Privacy Nutrition Label), WA MHMDA Consumer Health Data Policy, German § 5 DDG Impressum/Keine Heilkunde, and Yazh's human story on /about; run cookieless server-proxied C1 route counters (zero cookie pop-ups).
   - *Evidence for:* Directly counters low US/UK/DE AI trust (32%–39%) [Study 06, ref 68, 69, 70], leverages privacy nutrition labels to raise candour [Study 16, ref 47, 50], removes cookie-banner friction legally via CNIL/UK DUAA/NL cookieless counters [Study 11, ref 20, 23, 25], and keeps Yazh accountable without fragile guru branding [Study 06, ref 68].
   - *Evidence against:* Less immediate emotional founder charisma on the top fold for social followers arriving from Yazh's LinkedIn/Substack [Study 06, ref 69].
   - *Solo-founder cost/effort:* Low–Moderate (static Next.js pages + interactive 3Q hero widget).
   - *Effect on users (incl. vulnerable groups):* Reassures privacy-anxious, shared-phone, and European visitors immediately without jarring cookie consent walls [Study 11, ref 20; Study 16, ref 47].
   - *Risks:* Must avoid looking cold or corporate—pair crisp proof with warm Palette A paper typography.
   - *Market differences (IN / US / EU):* Especially persuasive in Germany, Netherlands, and UK where solo-founder hype triggers scepticism; /about warms Indian and US audiences [Study 06, ref 70].
2. **Solo-founder personal story / video hero upfront**
   - *Description:* Lead the homepage with Yazh's personal story and mission video, placing technical privacy and sample questions lower down.
   - *Evidence for:* Builds fast indie-maker rapport with warm LinkedIn/Substack referral traffic [Study 06, ref 68].
   - *Evidence against:* Can signal fragile single-person privacy governance to cold search visitors handling deeply sensitive life events, especially in Europe and the US [Study 06, ref 69, 70].
   - *Solo-founder cost/effort:* Low (requires filming/editing if video).
   - *Effect on users (incl. vulnerable groups):* Warmer for audiences who already follow the founder; potentially less reassuring for cold privacy-sensitive arrivals [Study 06, ref 70].
   - *Risks:* Lower cold-search conversion if privacy proof and interactive sample questions sit below the fold.
   - *Market differences (IN / US / EU):* Better tolerated in US/India creator ecosystems than in NL/DE [Study 06, ref 70].

- **Research recommendation (Confidence: High · Studies: 06, 08, 11, 15, 16):** Deploy 'Institutional Frontstage, Accountable Human Backstage' leading with 10-second contrast, interactive preview, cryptographic privacy proof, /what-we-see transparency, and zero cookie banners, placing Yazh's story on /about.
- **What would change the recommendation:** Landing-page A/B tests across IN, US, NL, and DE proved a founder-story hero outperforms architectural privacy + sample-question proof on Day-1 completion.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 9 of 20 — Marketing

*Organic-pull acquisition mix, ethical GTM and influencer boundaries, and seasonal Fresh-Start timing.*

### Tier A — Yazh Must Decide

#### D-09-01 · Year-1 acquisition mix and monthly marketing budget scaling
*Tier A · ↩️ Easy to change later · ⏱ Re-check before launch*

- **Decision:** Which acquisition channels and monthly cash spend scenario should drive Year-1 growth?
- **Why it matters:** Paid social and broad health search ads lose money ($75–$220 CAC vs $2.84–$17.07 contribution margin), and marketing time can easily crowd out solo-founder product and safety work.
- **Reversibility:** ↩️ Easy to change later — Low (monthly budget dial and channel calendar).
- **Audit note:** Audit note: Study 07 had moderate-light Rule 13 inclusion mentions (17 hits); ensure organic SEO/community outreach explicitly includes non-metro Indian, diaspora, queer, and disabled communities rather than only elite metro LinkedIn feeds. Ad CPCs flagged ⏱.
- **Depends on:** D-01-02, D-03-01, D-07-01, D-07-02, D-07-03, D-08-01
- **Affects:** D-09-02, D-09-03, D-10-01, D-12-02, D-12-04

**Options (What the Evidence Says):**

1. **Organic-pull 5 engines + revenue-gated €0 → €200 → €1,000/mo zero-pixel budget (≤9.5h/wk founder cap)** *(Research recommendation)*
   - *Description:* Focus 80% on: (1) Long-tail life-event SEO/AEO guides with embedded Day 1 Q1 widgets (e.g., Dutch dertigersdilemma, UPSC backup plan, laid off on H-1B), (2) Founder LinkedIn + Substack essays (1-to-4 repurposing), (3) Rule-compliant Reddit + Show HN, (4) Unpaid Clinician Waiting-Room & Expat Hub (IamExpat NL) Cards, and (5) 1-to-1 Narrowcast sharing. Spend €0/mo Months 1–3, €200/mo at Month 4 post-Gate-3, and €1,000/mo Month 6+ strictly from earned cash flow on zero-pixel contextual newsletters/podcasts.
   - *Evidence for:* Paid health CPCs hit $5–$8 (+23% YoY), producing unprofitable $75–$220 CAC [Study 07, ref 21], Meta's Jan 2025 Health & Wellness rules block conversion tracking [Study 07, ref 15], and narrowcast peer sharing + waitlist referrals match high-intent moments at ~$0 CAC [Study 01, ref 51, 52; Study 07, ref 24, 47].
   - *Evidence against:* Slower initial traffic ramp (modeled ~18.5k–34k starters/yr in €0–€200 scenarios) requiring consistent 9.5h/wk writing discipline [Study 07, ref 24].
   - *Solo-founder cost/effort:* Capped at ≤9.5 hours/week via 1-to-4 essay repurposing.
   - *Effect on users (incl. vulnerable groups):* Reaches people calmly when they actively search for clarity rather than interrupting vulnerable users with surveillance-targeted ads [Study 07, ref 15, 16].
   - *Risks:* SEO takes 3–6 months to compound; early months rely heavily on Reddit, LinkedIn, Substack, and clinician cards.
   - *Market differences (IN / US / EU):* Explicitly unlocks low-competition blue-ocean clusters in India (UPSC/career crossroads) and NL (dertigersdilemma/IamExpat) [Study 07, ref 24].
2. **Pure €0/mo organic marketing throughout all of Year 1**
   - *Description:* Use the same 5 organic pull engines with zero cash spent on newsletter or podcast sponsorships during Year 1.
   - *Evidence for:* Preserves 100% of bootstrapped cash runway and keeps financial risk minimal [Study 07, ref 24; Study 12, ref 36].
   - *Evidence against:* Slower starter volume (~18.5k modeled Y1 starters vs ~34k at €200/mo), delaying statistical power for live pricing/pacing experiments [Study 07, ref 24; Study 11, ref 3].
   - *Solo-founder cost/effort:* Same ~9.5h/wk editorial cap, zero sponsorship negotiation.
   - *Effect on users (incl. vulnerable groups):* Identical privacy-safe user experience.
   - *Risks:* Longer timeline to break-even if SEO takes >6 months.
   - *Market differences (IN / US / EU):* Slower initial penetration in NL/UK expat hubs without IamExpat/newsletter placements.
3. **Paid Meta/Instagram and broad Google Health ads from Month 1** **[NOT ADVISABLE]**
   - *Why not advisable:* Economically upside-down ($75–$220 CAC vs $2.84–$17.07 contribution margin) and violates Meta's Jan 2025 Health & Wellness pixel restrictions and Google Ads personal-hardship policies.
   - *Description:* Run standard D2C performance campaigns with retargeting pixels to acquire early traffic fast.
   - *Evidence for:* Immediate traffic volume if unconstrained by CAC [Study 07, ref 21].
   - *Evidence against:* Health CPCs ($5–$8) yield $75–$220 CAC (4x–12x LTV) [Study 07, ref 21]; Meta Jan 2025 blocks wellness event optimisation and Google prohibits targeting personal hardships [Study 07, ref 15, 16]; ad pixels trigger FTC HBNR and CA CIPA lawsuits [Study 16, ref 22, 26].
   - *Solo-founder cost/effort:* High ad-ops burn + account-ban headaches.
   - *Effect on users (incl. vulnerable groups):* Surveillance retargeting destroys privacy trust and violates Spiral's ethics.
   - *Risks:* Rapid cash exhaustion and legal exposure.
   - *Market differences (IN / US / EU):* Unviable across IN, US, and EU.

- **Research recommendation (Confidence: High · Studies: 07, 01, 03, 05):** Build Year-1 growth on 5 organic-pull engines capped at 9.5h/wk with zero ad pixels, scaling contextual newsletter/podcast spend strictly out of earned cash flow (€0 M1–3 → €200 M4 → €1,000 M6+).
- **What would change the recommendation:** Zero-pixel contextual search or newsletter sponsorships demonstrated repeatable paid CAC <$4.50 (West) or <₹75 (India) with positive Day-5 payback.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-09-02 · Ethical GTM guardrails and paid therapist-influencer ban
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral permanently prohibit paid therapist-influencer sponsorships and acute-crisis keyword bidding in favour of free non-clinical Waiting-Room Cards?
- **Why it matters:** Sponsoring TherapyTok/Instagram therapists blurs the line into clinical endorsement (triggering APA/RCI ethics and IL/NV AI-therapy scrutiny), while bidding on crisis terms harms acutely suicidal searchers.
- **Reversibility:** ↩️ Easy to change later — Low internally; high reputational cost if violated publicly.
- **Depends on:** D-09-01
- **Affects:** D-10-01, D-13-02

**Options (What the Evidence Says):**

1. **Ban paid therapist-influencers & crisis keywords + WHO/#chatsafe messaging + unpaid Waiting-Room Cards** *(Research recommendation)*
   - *Description:* Target Weeks 2–12+ contemplation only, blocklist suicide/crisis terms so Google's helpline OneBox stays untouched, follow WHO/Papageno coping-mastery framing, ban 'Blue Monday'/shame hooks, partner only with non-clinical career/writing/expat creators, and distribute unpaid Waiting-Room Cards clearly labelled 'Non-clinical reflection—not therapy'.
   - *Evidence for:* 52% of mental-health TikTok videos contain misinformation [Study 07, ref 46]; APA 3.08 / BACP / RCI prohibit exploitative multiple-relationship endorsements [Study 07, ref 19, 20]; Papageno meta-analysis proves non-clinical agency narratives protect vulnerable readers [Study 07, ref 48]; avoids IL HB 1806 / NV AB 406 implied-therapy attribution [Study 07, ref 36].
   - *Evidence against:* Forgoes rapid reach from large TherapyTok/Instagram psychologist accounts [Study 07, ref 46].
   - *Solo-founder cost/effort:* Low (simple creator outreach criteria + PDF Waiting-Room Card).
   - *Effect on users (incl. vulnerable groups):* Protects vulnerable followers from parasocial therapeutic misconception and keeps crisis searchers routed to real helplines [Study 07, ref 17, 48].
   - *Risks:* Minimal; builds genuine credibility with ethical clinicians on 14–20w waitlists.
   - *Market differences (IN / US / EU):* Avoids IL/NV statutory triggers in US, RCI/ASCI scrutiny in India, and Wet BIG/Heilkunde issues in NL/DE [Study 07, ref 20, 36].
2. **Sponsor TherapyTok / Instagram therapists and bid on distress keywords** **[NOT ADVISABLE]**
   - *Why not advisable:* Violates ethical marketing guardrails, fuels therapeutic misconception, risks IL HB 1806 / NV AB 406 / German Heilkunde attribution, and exploits acute distress.
   - *Description:* Pay licensed therapists/psychologists to promote Spiral on reels and target high-distress 2 a.m. keywords.
   - *Evidence for:* High social engagement on viral therapy reels [Study 07, ref 46].
   - *Evidence against:* High misinformation environment, professional ethics conflicts, and direct legal/safety liability [Study 07, ref 19, 20, 36, 46].
   - *Solo-founder cost/effort:* High creator-management and legal risk.
   - *Effect on users (incl. vulnerable groups):* Misleads distressed followers into expecting clinical therapy from an AI workbook.
   - *Risks:* Regulatory enforcement and severe ethical harm.
   - *Market differences (IN / US / EU):* Unlawful or high-risk across US, EU/DE, and India.

- **Research recommendation (Confidence: High · Studies: 07, 02, 08, 15):** Permanently ban paid therapist-influencer sponsorships and acute-crisis keyword bidding, enforce WHO/#chatsafe/Papageno rules, and partner with non-clinical creators plus unpaid clinician Waiting-Room Cards.
- **What would change the recommendation:** Never—hard ethical and statutory firewall.
- **Your Answer:**
  - Choice: `[ ban_paid_therapists_safe_gtm ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-09-03 · Seasonal Fresh-Start campaign calendar
*Tier B · ↩️ Easy to change later*

- **Decision:** Should editorial and community launches align to verified Fresh-Start temporal landmarks and structural calendars rather than flat year-round posting?
- **Why it matters:** Life-event demand clusters predictably around appraisal seasons, exam results, H-1B lotteries, and New Year/birthday landmarks—letting a solo founder get higher organic return from ≤9.5h/wk.
- **Reversibility:** ↩️ Easy to change later — Very Low (content calendar scheduling).
- **Depends on:** D-09-01
- **Affects:** D-10-01, D-16-01

**Options (What the Evidence Says):**

1. **Anchor campaigns to verified Fresh-Start & structural moments (banning 'Blue Monday')** *(Research recommendation)*
   - *Description:* Time guides and community posts to Jan New Year + Q1 layoffs, Mar H-1B lottery, Apr–Jun India appraisals & NEET/UPSC exams, Sep EU Rentrée / US post-Labor Day, Oct–Nov Diwali/Thanksgiving family scripts, Dec Zwischen den Jahren, and personal birthdays—banning 'Blue Monday' pseudoscience.
   - *Evidence for:* Dai, Milkman & Riis (2014) established robust Fresh Start reflection spikes at temporal landmarks [Study 07, ref 25]; BLS, NTA/UPSC, and USCIS confirm recurring structural layoff/exam/visa peaks [Study 07, ref 1, 4, 7].
   - *Evidence against:* Requires planning seasonal guides 4–6 weeks ahead of each peak so SEO indexes in time [Study 07, ref 24].
   - *Solo-founder cost/effort:* Low (quarterly editorial calendar).
   - *Effect on users (incl. vulnerable groups):* Meets adults with relevant, calm resources right when structural milestones occur—never exploiting fake 'Blue Monday' gloom [Study 07, ref 25].
   - *Risks:* Minimal.
   - *Market differences (IN / US / EU):* Explicitly balances India (Apr–Jun appraisals/NEET/UPSC, Oct–Nov Diwali), US (Jan layoffs, Mar H-1B, Nov Thanksgiving), and EU (Sep Rentrée, Dec Zwischen den Jahren) [Study 07, ref 1, 4, 7].
2. **Flat, unthemed year-round generic reflection content**
   - *Description:* Publish evergreen general self-reflection posts evenly across the year without aligning to exam, appraisal, visa, or holiday cycles.
   - *Evidence for:* Simpler scheduling without seasonal planning [Study 07, ref 25].
   - *Evidence against:* Misses peak high-intent search surges and temporal-landmark motivation windows [Study 07, ref 4, 7, 25].
   - *Solo-founder cost/effort:* Same writing time, lower organic reach per essay.
   - *Effect on users (incl. vulnerable groups):* Neutral; less timely for exam/visa/holiday crossroads.
   - *Risks:* Slower organic traction.
   - *Market differences (IN / US / EU):* Misses major Indian exam/appraisal and diaspora H-1B moments.

- **Research recommendation (Confidence: High · Studies: 07, 18):** Anchor organic campaigns to verified Fresh-Start landmarks and market structural calendars (Jan layoffs, Mar H-1B, Apr–Jun IN exams/appraisals, Sep Rentrée, Oct–Dec festivals) while banning 'Blue Monday'.
- **What would change the recommendation:** First-party search and conversion logs showed zero seasonal elasticity across life-event clusters.
- **Your Answer:**
  - Choice: `[ fresh_start_calendar ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 10 of 20 — Social media

*Market-specific channel focus and zero-PII narrowcast shareable artifacts.*

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-10-01 · Social media channel priorities and zero-PII narrowcast artifacts
*Tier B · ↩️ Easy to change later*

- **Decision:** Which social platforms and shareable user artifacts should Spiral prioritise?
- **Why it matters:** People rarely broadcast raw life vulnerability publicly on social feeds, but they readily forward a single thought-provoking question or content-free visual to one trusted friend in private DMs.
- **Reversibility:** ↩️ Easy to change later — Low (social publishing schedule and share-card export).
- **Depends on:** D-06-03, D-07-02, D-09-01, D-09-02, D-09-03
- **Affects:** D-16-02

**Options (What the Evidence Says):**

1. **Market-matched channels (IN: LinkedIn + Instagram Carousels, skip TikTok; West: Reddit + Show HN + Substack) + 2 zero-PII narrowcast artifacts** *(Research recommendation)*
   - *Description:* Publish saveable typography carousels + LinkedIn essays in India (TikTok banned under IT Act § 69A) and Reddit/Show HN/Substack in US/UK/EU; deprioritise X, Threads, and Pinterest; ship two zero-PII artifacts: (1) a generic Single-Question Night Card ('A question I'm sleeping on tonight', zero user text) for 1-to-1 WhatsApp/DM sharing and (2) the Day 5 Topographic Journey Silhouette.
   - *Evidence for:* Barasch & Berger (2014) prove people share vulnerable/useful topics far more readily in 1-to-1 narrowcasting than public broadcasts [Study 07, ref 47]; zero-PII silhouettes adapt Spotify Wrapped identity appeal without leaking private reflections [Study 07, ref 26, 27].
   - *Evidence against:* 1-to-1 DM forwarding ('dark social') is harder to attribute cleanly than public hashtag posts without violating cookieless privacy [Study 07, ref 47].
   - *Solo-founder cost/effort:* Low (fits inside 9.5h/wk cap; avoids 6-platform daily video grind).
   - *Effect on users (incl. vulnerable groups):* Never pressures vulnerable users to publicly confess pain on social media and protects zero-PII confidentiality on every share [Study 07, ref 47].
   - *Risks:* Minimal—use simple voluntary 'How did you hear about us?' post-Day-1 tag to measure dark social.
   - *Market differences (IN / US / EU):* Respects India's TikTok ban and WhatsApp DM sharing culture while fitting Western Reddit/Substack discovery [Study 07, ref 47, 50].
2. **Daily multi-platform video (TikTok/Reels/X/Threads) + public AI-Bridge quote share cards**
   - *Description:* Produce daily short-form video across all social apps and encourage users to post personalised AI Bridges to public Instagram/X feeds.
   - *Evidence for:* High theoretical viral reach on public feeds [Study 07, ref 26].
   - *Evidence against:* Exceeds solo-founder 9.5h/wk cap (25+ hrs/wk), TikTok is banned in India, and sharing AI-personalised Bridges risks leaking identifiable personal pain or family conflicts publicly [Study 07, ref 28, 47].
   - *Solo-founder cost/effort:* Unsustainable for a solo founder.
   - *Effect on users (incl. vulnerable groups):* Privacy leak risk if AI Bridges carry personal details onto public feeds [Study 07, ref 47].
   - *Risks:* Founder burnout and privacy incidents.
   - *Market differences (IN / US / EU):* Fails completely in India for TikTok.

- **Research recommendation (Confidence: High · Studies: 07, 03, 09):** Focus India on LinkedIn + saveable Instagram carousels (skipping TikTok), West on Reddit/Show HN/Substack, and ship zero-PII 1-to-1 Single-Question Night Cards + Day 5 Topographic Silhouettes.
- **What would change the recommendation:** Phase-4 share telemetry showed public Story broadcasts outperform 1-to-1 DM forwarding while maintaining zero PII leakage.
- **Your Answer:**
  - Choice: `[ narrowcast_channel_matched ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 11 of 20 — Analytics and data

*North Star clarity metrics, privacy-first telemetry tooling, non-clinical outcome measurement, and zero-decryption quality monitoring.*

### Tier A — Yazh Must Decide

#### D-11-01 · North Star metric (WVCC) and engagement anti-metrics
*Tier A · 🔒 Hard to undo*

- **Decision:** Which primary North Star metric should measure product success, and which engagement metrics should be banned as anti-metrics?
- **Why it matters:** What you measure drives every product tweak (Goodhart's Law). Optimising for time-in-app or streaks incentivises endless dependency and chatbot chatter, directly contradicting Spiral's finite clarity mission.
- **Reversibility:** 🔒 Hard to undo — Medium (changes event instrumentation, Day 5 card interactions, and kill/pivot gates).
- **Depends on:** D-03-03
- **Affects:** D-11-02, D-11-03, D-19-01

**Options (What the Evidence Says):**

1. **Weekly Verified Clarity Completions (WVCC) + 30D-SAER ≥70% & <2% harm; ban time-in-app/DAU/streaks** *(Research recommendation)*
   - *Description:* Count a WVCC only when a user completes 5 sessions + marks ≥1 verbatim-anchored Day 5 card 'Fits/Edited' + writes ≥1 'In your words' step + has 0 unresolved acute distress (flagging >92% unedited Fits as a Barnum sycophancy alert); validate monthly with 30-day enactment/non-regret (30D-SAER ≥70%) and <2% harm.
   - *Evidence for:* Prevents Goodhart/Strathern metric gaming [Study 11, ref 2], uses quote-anchored edits to defeat Barnum flattery [Study 11, ref 12, 13], ties operational cadence to implementation-intention enactment [Study 11, ref 9], and respects HEART outcome alignment [Study 11, ref 1].
   - *Evidence against:* Strict multi-part definition yields lower headline numbers than raw completions and requires 30-day follow-up response rates (~14%–22%) to validate [Study 11, ref 1, 3].
   - *Solo-founder cost/effort:* Low (computed directly from existing server-side enum events).
   - *Effect on users (incl. vulnerable groups):* Aligns every product decision with real clarity and <2% harm rather than addictive dwell time [Study 11, ref 1, 2].
   - *Risks:* Non-response bias in Day +30 checks (must track response rates by market and channel).
   - *Market differences (IN / US / EU):* 30-day WhatsApp quick-replies fit India; plain-text email check-ins fit US/EU [Study 11, ref 3].
2. **Raw Day-5 completions or standard DAU/MAU & session-time metrics**
   - *Description:* Track standard SaaS engagement metrics (DAU/MAU, time spent in app, raw sessions finished).
   - *Evidence for:* Industry-standard dashboard templates [Study 11, ref 1].
   - *Evidence against:* Raw completions miss sycophantic/generic syntheses and post-journey regret, while time-in-app rewards rumination loops and slower/harder UX [Study 11, ref 2, 12].
   - *Solo-founder cost/effort:* Minimal.
   - *Effect on users (incl. vulnerable groups):* Creates pressure toward longer dwell times and compulsive re-use, harming anxious users [Study 11, ref 2].
   - *Risks:* Optimises for dependency rather than real clarity.
   - *Market differences (IN / US / EU):* Equally misaligned globally.

- **Research recommendation (Confidence: High · Studies: 11, 09, 15):** Adopt Weekly Verified Clarity Completions (WVCC) validated monthly by 30D-SAER ≥70% and <2% harm, classifying time-in-app, DAU/MAU, and streaks as hard anti-metrics.
- **What would change the recommendation:** Never on engagement anti-metrics.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-11-02 · Privacy-first analytics tool and zero-content server telemetry
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Which analytics tool and telemetry architecture should Spiral use across public pages and opted-in journeys?
- **Why it matters:** Analytics SDKs are the #1 source of accidental health-privacy breaches and regulatory fines (BetterHelp, Swedish GA4 fine, Flo/Meta CIPA verdict), yet you still need safe funnel and experiment metrics.
- **Reversibility:** 🔒 Hard to undo — Medium (re-instrumenting event schema and migrating historical cohorts).
- **Depends on:** D-02-03, D-04-04, D-08-01, D-11-01
- **Affects:** D-11-04, D-12-04, D-14-01, D-20-04

**Options (What the Evidence Says):**

1. **PostHog EU Cloud (Frankfurt, $0 ≤1M events/mo) + compile-time zero-content server allowlist + 0 Replay/Autocapture/pixels** *(Research recommendation)*
   - *Description:* Emit >90% of 36 object_action events server-side through a strict TypeScript/Zod closed-enum allowlist (0 user text, 0 PII, 0 raw IPs, 0 Session Replay, 0 Autocapture, 0 1×1 email pixels); use server-proxied 24h-hash C1 route counters on public pages (0 cookie banners) and explicit non-blocking C2 consent on Pre-Day-1; defer BigQuery past 100k journeys using Postgres Materialized Views + local DuckDB.
   - *Evidence for:* Meets CNIL/UK DUAA 2025/NL cookieless C1 rules and India DPDP Sec. 6 explicit C2 consent [Study 11, ref 18, 20, 23, 25], avoids GA4 GDPR fines [Study 11, ref 19, 21] and FTC HBNR / WA MHMDA leakage [Study 11, ref 29, 30, 31], and stays $0/mo up to 1M events + 1M feature flags [Study 11, ref 33].
   - *Evidence against:* Requires a thin first-party server proxy and strict TypeScript schema discipline; German state DPAs may require suppressing User-Agent hashing even on C1 counters [Study 11, ref 24].
   - *Solo-founder cost/effort:* Low–Moderate upfront setup; zero VPS/ClickHouse server ops.
   - *Effect on users (incl. vulnerable groups):* Eliminates third-party tracking cookies, session recordings, and email open-tracking pixels while preserving honest product improvement [Study 11, ref 18, 29].
   - *Risks:* Must verify Session Replay and Autocapture remain hard-disabled in CI tests.
   - *Market differences (IN / US / EU):* Frankfurt EU Cloud satisfies GDPR residency; explicit C2 toggle satisfies India DPDP (which lacks 'legitimate interest') [Study 11, ref 14, 26].
2. **Minimal page-view analytics only (Umami / Plausible) + Postgres SQL queries**
   - *Description:* Skip PostHog entirely, track only anonymous page counts via Umami/Plausible, and compute all 5-day funnel and A/B metrics directly in Postgres + DuckDB.
   - *Evidence for:* Ultra-minimal surface area with zero third-party cloud analytics vendor [Study 11, ref 20, 70].
   - *Evidence against:* Lacks built-in Bayesian A/B flags and multi-day retention funnel dashboards, requiring custom flag/stats code for a solo founder [Study 11, ref 3, 33].
   - *Solo-founder cost/effort:* Higher custom SQL/feature-flag build effort.
   - *Effect on users (incl. vulnerable groups):* Equally strong user privacy.
   - *Risks:* Slower iteration on funnel drop-offs (e.g., D1→D2 return) without funnel visualisations.
   - *Market differences (IN / US / EU):* Fully compliant across IN, US, and EU.
3. **Google Analytics 4 (GA4) + client-side autocapture + email tracking pixels** **[NOT ADVISABLE]**
   - *Why not advisable:* Triggers EU GDPR fines (Austrian DSB / Swedish IMY SEK 12M), violates EDPB 2/2023 without banners, and creates severe FTC HBNR, WA MHMDA, and CA CIPA wiretapping liability.
   - *Description:* Drop standard GA4 tags and email open pixels across the site and app.
   - *Evidence for:* Free and widely familiar to marketers [Study 11, ref 19].
   - *Evidence against:* Sanctioned by European DPAs [Study 11, ref 19, 21], flagged by EDPB 2/2023 [Study 11, ref 18], and directly implicated in FTC health-app enforcement [Study 11, ref 29, 30].
   - *Solo-founder cost/effort:* Easy to paste, legally catastrophic.
   - *Effect on users (incl. vulnerable groups):* Leaks sensitive life-transition visits to Google's ad ecosystem and forces intrusive cookie banners.
   - *Risks:* Existential regulatory and brand-trust damage.
   - *Market differences (IN / US / EU):* Unlawful or high-risk across EU, US (WA/CA/FTC), and India DPDP.

- **Research recommendation (Confidence: High · Studies: 11, 10, 08):** Standardise on PostHog EU Cloud (Frankfurt, $0 ≤1M events/mo) via first-party server proxy with a compile-time zero-content allowlist, hard-disabled Replay/Autocapture, zero GA4/pixels, and Postgres + DuckDB.
- **What would change the recommendation:** Monthly volume exceeded 5M–10M events/mo or PostHog altered EU data-isolation terms.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-11-03 · Two-track non-clinical outcome measurement instruments
*Tier B · ↩️ Easy to change later · ⏱ Re-check before launch*

- **Decision:** Which outcome scales should Spiral use in-app versus in periodic validation cohorts?
- **Why it matters:** Clinical scales (GAD-7/PHQ-4) push Spiral into Class IIa medical-device regulation, while commercial wellbeing scales like SWEMWBS charge up to £6,000+/yr in licence fees.
- **Reversibility:** ↩️ Easy to change later — Low (pre-D1/post-D5 UI check-in and validation cohort survey).
- **Depends on:** D-11-01
- **Affects:** D-13-02, D-19-01

**Options (What the Evidence Says):**

1. **Track A: <20s $0 proprietary 1–7 Clarity Anchor + 3-tap Day +30 check; Track B: periodic SURE-4/DCS & SRIS-Insight cohorts** *(Research recommendation)*
   - *Description:* Use a lightweight non-clinical 1–7 Clarity Anchor pre-D1 and post-D5 plus a 3-tap Day +30 enactment/harm pulse in-app ($0 fees, 0 SaMD risk), and validate convergent validity on periodic N=150–300 cohorts using Decisional Conflict Scale (SURE-4/DCS) and SRIS-Insight (with OHRI/author permission); reject SWEMWBS, MLQ, and GAD-7/PHQ-4.
   - *Evidence for:* DCS/SURE-4 directly measures decisional clarity without clinical diagnosis [Study 11, ref 41, 42, 44], stays inside FDA General Wellness / EU non-SaMD bounds [Study 11, ref 39, 40], and avoids Warwick SWEMWBS £90–£6,000+/yr fees and MLQ commercial bans [Study 11, ref 43].
   - *Evidence against:* Proprietary single-item 1–7 Clarity Anchor requires Track B cohort calibration (target |r| ≥0.62) across English and Hinglish users to confirm psychometric validity [Study 11, ref 41].
   - *Solo-founder cost/effort:* Very Low ($0 recurring licence fees).
   - *Effect on users (incl. vulnerable groups):* <20-second frictionless check-in with zero clinical labelling or survey fatigue [Study 11, ref 39; Study 13, ref 24].
   - *Risks:* Need written confirmation from OHRI if citing aggregate SURE-4 validation data in future B2B sponsor materials [Study 11, ref 43].
   - *Market differences (IN / US / EU):* Avoids EU MDR Class IIa SaMD and German Heilkunde triggers while testing non-WEIRD Hinglish/Tier-2 psychometric norms [Study 11, ref 40; Study 13, ref 98].
2. **Embed SWEMWBS or clinical GAD-7 / PHQ-4 in every commercial journey** **[NOT ADVISABLE]**
   - *Why not advisable:* GAD-7/PHQ-4 triggers EU Class IIa SaMD / FDA clinical screening exposure and lacks culturally validated Indian LMIC norms; SWEMWBS incurs commercial licence fees (£90–£6,000+/yr) and uses a 14-day recall window mismatched to a 5-day journey.
   - *Description:* Use established mental-health symptom or wellbeing questionnaires on Day 1 and Day 5 for all users.
   - *Evidence for:* Widely recognised in clinical trials [Study 13, ref 96, 97].
   - *Evidence against:* Triggers medical-device classification [Study 11, ref 40; Study 13, ref 99], induces clinical self-labelling [Study 13, ref 24], and fails cross-cultural somatic screening in India [Study 13, ref 61, 98].
   - *Solo-founder cost/effort:* Expensive licence and regulatory burden.
   - *Effect on users (incl. vulnerable groups):* Makes non-clinical reflection feel like a psychiatric exam.
   - *Risks:* Regulatory enforcement and iatrogenic labelling.
   - *Market differences (IN / US / EU):* High SaMD risk across EU/DE/US and poor cultural validity in India.

- **Research recommendation (Confidence: High · Studies: 11, 08, 13, 15):** Use the <20s $0 proprietary 1–7 Clarity Anchor + Day +30 3-tap check in-app (Track A), validated periodically via SURE-4/DCS and SRIS-Insight cohorts (Track B); reject SWEMWBS, MLQ, and GAD-7/PHQ-4.
- **What would change the recommendation:** OHRI granted a $0 commercial licence for 4-item SURE AND split tests proved <2% Day-1 onboarding drop-off.
- **Your Answer:**
  - Choice: `[ two_track_clarity_sure_sris ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-11-04 · Zero-decryption AI quality monitoring and linguistic-signal firewall
*Tier B · 🔒 Hard to undo*

- **Decision:** How should Spiral monitor AI safety/quality without reading private user journals, and how should text-signal heuristics be bounded?
- **Why it matters:** Reading raw live reflections breaks zero-knowledge privacy promises (and regex scrubbing fails against LLM re-identification), while exposing noisy pronoun/LIWC scores mislabels users.
- **Reversibility:** 🔒 Hard to undo — Medium (IAM key-isolation architecture and evaluation pipelines).
- **Depends on:** D-02-02, D-11-02
- **Affects:** D-14-01, D-20-01, D-20-04

**Options (What the Evidence Says):**

1. **Zero-decryption monitoring (n≥600 synthetic probes + unbundled opt-in snippets) + silent safety-only linguistic firewall** *(Research recommendation)*
   - *Description:* Block founder IAM decryption of private reflections; measure ≥99.0% safety recall and <2% bias parity on n≥600 synthetic probes/release + unbundled, revocable, 3-stage generalised Day-5 donated snippets; restrict lexical markers (absolutist spikes + multilingual somatic/entrapment lexicons) strictly to silent pre-AI safety routing and coarse bucketed C2 word/IDK counts—never showing I-talk (r=0.10) or LIWC labels to users.
   - *Evidence for:* Staab et al. (ICLR 2024) prove LLMs re-identify regex-scrubbed free text [Study 11, ref 72]; Tackman et al. (2019, N=4,754) show I-talk explains only 1% of distress variance (r=0.10) [Study 17, ref 18]; Al-Mosaiwi & Johnstone (2018) show absolutist words remain elevated even in recovery [Study 17, ref 19]; quarterly human calibration (alpha ≥0.80) fixes LLM-as-a-Judge verbosity bias [Study 11, ref 65, 66].
   - *Evidence against:* Harder to debug subtle live phrasing hiccups without peeking at unconsented production transcripts [Study 11, ref 66].
   - *Solo-founder cost/effort:* Moderate upfront Promptfoo + EvalGen setup; protects solo founder legally.
   - *Effect on users (incl. vulnerable groups):* Guarantees intimate entries are never read by staff or mislabelled by noisy pronoun algorithms [Study 11, ref 72; Study 17, ref 18].
   - *Risks:* Low donated-snippet volume (~4% opt-in target) requires strong synthetic probe coverage.
   - *Market differences (IN / US / EU):* Critical for GDPR Art. 9 / DPDP zero-access credibility and Indian/diaspora candour [Study 11, ref 14, 26].
2. **Sample and inspect 1% of regex-scrubbed live user reflections + show LIWC tone insights** **[NOT ADVISABLE]**
   - *Why not advisable:* Violates zero-knowledge privacy promises, fails re-identification resistance (Staab et al. ICLR 2024), and exposes users to noisy/iatrogenic pronoun/sentiment labels.
   - *Description:* Scrub names with regex and inspect live transcripts internally for QA while showing users word-tone summaries.
   - *Evidence for:* Fast ad-hoc debugging of live edge cases [Study 11, ref 71].
   - *Evidence against:* Regex scrubbing fails against contextual re-identification [Study 11, ref 72]; breaches GDPR Art. 9 without explicit consent [Study 11, ref 14]; I-talk has 99% unexplained variance [Study 17, ref 18].
   - *Solo-founder cost/effort:* Low tech, massive trust and legal risk.
   - *Effect on users (incl. vulnerable groups):* Betrays 'even our founder cannot read your words' promise and chills honest disclosure [Study 16, ref 44].
   - *Risks:* GDPR/DPDP breach and user-facing diagnostic mislabelling.
   - *Market differences (IN / US / EU):* Unlawful without explicit unbundled consent in EU/IN.

- **Research recommendation (Confidence: High · Studies: 11, 16, 17):** Enforce zero-decryption AI monitoring (n≥600 synthetic probes + unbundled opt-in snippets) and confine linguistic heuristics strictly to silent pre-AI safety routing and coarse bucketed C2 counts.
- **What would change the recommendation:** Never on unconsented decryption, regex-only anonymisation, or user-facing LIWC pronoun labels.
- **Your Answer:**
  - Choice: `[ zero_decryption_synthetic_optin ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 12 of 20 — Finance

*Regional pricing and equity tiers, cross-border payment rails and VAT/GST handling, banking and burn limits, paywall timing, and capital strategy.*

### Tier A — Yazh Must Decide

#### D-12-01 · Regional price points and 3-Pill Equity Selector
*Tier A · ↩️ Easy to change later · ⏱ Re-check before launch · Conflict C-04*

- **Decision:** Which regional price points and equity-access model should Spiral launch with for the optional Day 5 Keepsake?
- **Why it matters:** Pricing sets contribution margin, break-even volume, and whether students, unemployed adults, or women on monitored family bank accounts can access permanent keepsakes without stigma.
- **Reversibility:** ↩️ Easy to change later — Low (checkout config + split-test EXP-05-2).
- **Audit note:** ⏱ Re-check before launch: competitor prices (ChatGPT Go ₹399/mo) and FX/VAT rates shift. Audit inclusion supplement (CLAUDE-AUDIT.md D.5): Study 05/12 had light inclusion depth—Option 1 explicitly adds a ₹0 Community Keepsake option so users facing financial coercion or monitored family UPI/bank accounts are never locked out or exposed.
- **Conflict (C-04 — India ₹499 flat (Part A) vs ₹299 Standard + 3-Pill Equity Selector (Studies 01, 03, 04, 05, 06, 09, 12)):**
  - *Side A:* Part A proposed ₹499 flat in India (which lowers variable AI break-even if using expensive Pro-Bridge routing).
  - *Side B:* Seven studies recommend ₹299 Standard (incl. 18% GST) inside a 3-Pill Equity Selector (₹149 Equity · ₹299 Standard · ₹449 Pass-a-Lantern) so Spiral sits below ₹399/mo ChatGPT Go & Google AI Plus, boosting volume (+85% modeled payers) and net rupee revenue (+15.7%).
- **Depends on:** D-01-02, D-03-03, D-04-03
- **Affects:** D-12-02, D-12-05, D-16-02

**Options (What the Evidence Says):**

1. **One-time 3-Pill Equity Selector: India ₹299 (₹149 Equity / ₹449 Pass-a-Lantern) · US $19 ($12/$29) · UK £15 (£9/£23) · EU €19 (€12/€29) + ₹0 Community Keepsake** *(Research recommendation)*
   - *Description:* All prices tax-inclusive upfront (GST/VAT). Standard sits below ₹399/mo AI subscriptions in India; self-selected Equity pill supports students/jobseekers; Pass-a-Lantern funds ₹0 Community Keepsakes for low-income or financially monitored users; 100% suppressed whenever safety_state != 'none'; validated via Phase-4 split-test EXP-05-2 (₹199/₹299/₹499).
   - *Evidence for:* Sits cleanly below ₹399/mo ChatGPT Go / Google AI Plus [Study 05, ref 14], matches Indian micro-ticket psychology proven by Astrotalk [Study 05, ref 13], preserves ≥92% ARPU via shared social responsibility (Gneezy et al. 2010; Finch Guardians / Waking Up models) [Study 05, ref 18, 21, 22], and rejects subscription fatigue [Study 05, ref 10].
   - *Evidence against:* Lower net revenue per Indian buyer (~$2.84 vs ~$4.75 at ₹499), relying on higher conversion and Dual-Corridor Western mix to break even fast [Study 05, ref 49; Study 12, ref 36].
   - *Solo-founder cost/effort:* Low (3-button Razorpay/Paddle checkout selector + scholarship pool flag).
   - *Effect on users (incl. vulnerable groups):* Expands access for unemployed, student, first-gen, and financially monitored women/queer adults via ₹149 Equity and bank-trace-free ₹0 Community Keepsakes [Study 05, ref 21, 22; Study 14, ref 83].
   - *Risks:* Self-selection skew toward Equity pill if Pass-a-Lantern copy feels guilt-inducing (test in EXP-05-3).
   - *Market differences (IN / US / EU):* Tax-inclusive whole numbers required for UK DMCC Act & India CCPA compliance; tuned to local purchasing power across IN/US/UK/EU [Study 05, ref 43].
2. **Part A Flat Pricing: ₹499 India · $19 US · £15 UK · €19 EU (single price, no 3-Pill)**
   - *Description:* Keep a single straightforward one-time price per market with ₹499 in India.
   - *Evidence for:* Simpler single-button checkout and higher per-sale INR margin (~$4.75 net), offsetting heavier AI token cost if Pro Bridges are chosen [Study 05, ref 1; Study 10, ref 50].
   - *Evidence against:* Exceeds ₹399/mo ChatGPT Go & Google AI Plus in India, creating steep psychological friction for Indian students, exam aspirants, and Tier-2 first-gen adults [Study 05, ref 14; Study 01, ref 5].
   - *Solo-founder cost/effort:* Minimal.
   - *Effect on users (incl. vulnerable groups):* Excludes low-income students, unemployed workers, and financially monitored users unless a separate scholarship link exists [Study 05, ref 22].
   - *Risks:* Lower Indian conversion and weaker peer-advocacy volume.
   - *Market differences (IN / US / EU):* Most restrictive in India Tier-2/student cohorts; minimal difference in US/UK/EU.
3. **Recurring monthly or annual subscription ($9.99/mo or $69.99/yr)** **[NOT ADVISABLE]**
   - *Why not advisable:* Structurally contradicts Spiral's finite 5-night ending, triggers intense consumer subscription fatigue, and creates perverse incentives toward retention/dependency dark patterns.
   - *Description:* Monetise via recurring subscription like Headspace, Calm, or Rosebud.
   - *Evidence for:* Higher theoretical LTV in habitual daily apps [Study 05, ref 1].
   - *Evidence against:* Finite turning-point apps experience ~96% churn when monetised via subscriptions (causing Mend/Woebot B2C pressures), and Gen Z/Millennials report acute subscription fatigue [Study 04, ref 5, 61; Study 05, ref 10].
   - *Solo-founder cost/effort:* Adds dunning, cancellation compliance (CA AB / UK DMCC), and churn firefighting.
   - *Effect on users (incl. vulnerable groups):* Penalises users who forget to cancel after a 5-day workbook—violating Spiral's anti-dark-pattern charter.
   - *Risks:* Chargebacks, 1-star backlash, and regulatory scrutiny.
   - *Market differences (IN / US / EU):* Fails globally, especially India (RBI e-mandate friction) and EU/UK anti-trap laws [Study 05, ref 37, 43].

- **Research recommendation (Confidence: High · Studies: 05, 01, 03, 04, 06, 09, 12):** Launch tax-inclusive one-time Keepsake pricing at ₹299 IN / $19 US / £15 UK / €19 EU inside a 3-Pill Equity Selector (plus bank-trace-free ₹0 Community Keepsake), and split-test ₹199/₹299/₹499 in Phase 4 (EXP-05-2).
- **What would change the recommendation:** Live UPI split-test EXP-05-2 (N=1,350 IN completers) proved ₹499 outperforms ₹299 on net rupee revenue without hurting Tier-2 access or referrals.
- **Your Answer:**
  - Choice: `[   ]`
  - Custom regional price values (optional): `IN ___ · US ___ · UK ___ · EU ___`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-12-02 · Paywall placement timing (Post-Day-5 Only vs Day-1 preview experiment)
*Tier A · ↩️ Easy to change later · Conflict C-08*

- **Decision:** Should paid Keepsake checkout appear strictly after Day 5 closure throughout Year 1, or should a calm Day-1 post-Bridge pre-order preview be tested early?
- **Why it matters:** Presenting a payment option too early can break emotional safety and Day-1 trust, while running an underpowered paywall experiment wastes precious Year-1 traffic.
- **Reversibility:** ↩️ Easy to change later — Low (checkout UI trigger).
- **Conflict (C-08 — Deterministic Post-Day-5 Only (Studies 03, 06, 09, 11, 13) vs Day-1 Preview Experiment EXP-05-1 (Study 05)):**
  - *Side A:* Study 05 suggested testing a calm Day-1 post-Bridge preview (EXP-05-1, auto-refunded after 21 days if unfinished) to lift gross bookings among Day-1 drop-offs.
  - *Side B:* Studies 03, 06, 09, 11, and 13 point out that EXP-05-1 needs ~8,000 starters for power (exceeding early organic monthly traffic), risks violating pure Post-Day-5 Reciprocity, and crowds out higher-leverage tests like India ₹199/₹299/₹499.
- **Depends on:** D-02-03, D-03-03, D-09-01, D-12-01
- **Affects:** D-16-02

**Options (What the Evidence Says):**

1. **Deterministic Post-Day-5 Only throughout Year 1 (defer EXP-05-1 until scale)** *(Research recommendation)*
   - *Description:* Show zero pricing or upgrade prompts until the user finishes Day 5, reviews their free synthesis, and writes their 'In your words' priorities (with 100% suppression whenever safety_state != 'none').
   - *Evidence for:* Maximises unconditional Reciprocity (Regan 1971) and IKEA ownership after 5 days [Study 05, ref 29, 30], keeps Days 1–4 100% free of commercial tension for anxious users [Study 13, ref 46], and preserves Year-1 sample size for EXP-05-2 and EXP-18-1 [Study 11, ref 3].
   - *Evidence against:* Only monetises the ~26%–34% of starters who reach Day 5 (leaving Day-1–4 drop-offs unmonetised) [Study 05, ref 1, 33].
   - *Solo-founder cost/effort:* Lowest complexity (zero 21-day unfinished pre-order auto-refund jobs).
   - *Effect on users (incl. vulnerable groups):* Highest trust and zero perceived commercial pressure during vulnerable mid-journey reflection [Study 05, ref 35].
   - *Risks:* Depends heavily on strong D1→D5 completion (≥26%–28%) to hit Base-Case revenue [Study 12, ref 36].
   - *Market differences (IN / US / EU):* Especially reassuring to privacy-sceptical EU users and subscription-weary Indian/US users [Study 05, ref 10, 30].
2. **Run EXP-05-1 in Year 1 testing a calm Day-1 post-Bridge preview (auto-refunded if unfinished)**
   - *Description:* Show half of non-distress starters an optional Day-1 pre-order card for their final Day 5 Keepsake (with automatic 21-day refund if they don't finish) to test whether financial commitment boosts completion and revenue.
   - *Evidence for:* Tests whether voluntary pre-commitment improves Day-5 completion (MOOC commitment data) and lifts total revenue per starter [Study 05, ref 1, 33].
   - *Evidence against:* Requires N≈8,000 starters for valid power (months of Year-1 traffic), adds auto-refund edge-case logic, and risks turning off sceptical Day-1 users [Study 05, ref 30; Study 11, ref 3].
   - *Solo-founder cost/effort:* Moderate extra billing/auto-refund automation.
   - *Effect on users (incl. vulnerable groups):* Risk of Day-1 commercial scepticism or sunken-cost guilt among low-income/anxious starters [Study 05, ref 35].
   - *Risks:* Underpowered experiment noise and damaged Day-1 trust.
   - *Market differences (IN / US / EU):* Higher commercial scepticism in Germany/NL than US [Study 06, ref 70].

- **Research recommendation (Confidence: High · Studies: 03, 05, 09, 11, 13):** Lock Post-Day-5 Only deterministically throughout Year 1, revisiting EXP-05-1 only once monthly volume exceeds 8,000+ starters.
- **What would change the recommendation:** Post-Day-5 conversion stayed <3% across both India and Western corridors AND monthly traffic surpassed 8,000 starters.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-12-03 · Capital strategy, non-dilutive grants, and VC stance
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** How should Spiral fund Phases 0–7 and Year 1–2 operations?
- **Why it matters:** Taking traditional 10x venture capital creates structural pressure to add subscriptions, engagement streaks, and ad-funded growth that directly conflict with Spiral's finite, privacy-first ethics.
- **Reversibility:** 🔒 Hard to undo — Very High (equity dilution and investor governance rights are permanent).
- **Audit note:** Audit cautions (CLAUDE-AUDIT.md B & D.4): (1) Study 12 financial projections ($13.4k Y1 → $86.4k Y2, Month-6 break-even) are assumption-sensitive models, not forecasts—only live pilot completion/conversion confirms them; (2) Linardon & Fuller-Tyszkiewicz (2020) smartphone-intervention dropout is 24.1% short-term / 35.5% long-term (not 17.7% from mis-linked Torous 2020); (3) Verify current grant deadlines and cloud-credit rules before applying (⏱).
- **Depends on:** D-01-05
- **Affects:** D-15-01, D-19-01

**Options (What the Evidence Says):**

1. **100% Bootstrapped + Self-Serve Cloud Credits ($4k–$8k) + Regional Non-Dilutive Grants; reject 10x VC** *(Research recommendation)*
   - *Description:* Self-fund lean pre-revenue CapEx (~$1.4k–$2.3k IN or ~$3.4k–$5.7k NL; <$2.65k Conservative cash trough), apply for self-serve GCP Start ($2k) + AWS ($1k) + Microsoft ($1k–$5k) credits and non-dilutive regional grants (IN: DPIIT/Elevate/TANSEED/KSUM; NL: SIDN Fonds €10k Pioneer / RVO MIT), and decline traditional VC/YC dilution.
   - *Evidence for:* Serverless burn stays <$50–$95/mo pre-revenue with ~19 blended payers/mo fixed-stack break-even [Study 12, ref 36, 50], non-dilutive Indian and Dutch grants explicitly fund ethical/privacy tech without forcing subscription pivots [Study 12, ref 43, 44, 45, 47], and keeps 100% ethical governance control [Study 12, ref 48].
   - *Evidence against:* Slower upfront hiring/marketing budget; personal runway must comfortably cover conservative 11-month break-even models [Study 12, ref 36, 40].
   - *Solo-founder cost/effort:* Low–Moderate (2–3 targeted grant applications; zero 3-month VC fundraising distraction).
   - *Effect on users (incl. vulnerable groups):* Protects users permanently from VC-driven dark patterns, paywall creep, and data monetisation [Study 05, ref 10; Study 12, ref 48].
   - *Risks:* Cash-flow squeeze if Phase 3–4 conversion lags modeled assumptions—mitigated by strict stage gates (D-19-01).
   - *Market differences (IN / US / EU):* India offers DPIIT/Karnataka Elevate/TANSEED/SISFS; Netherlands offers SIDN Fonds Pioneer, WBSO, and RVO MIT [Study 12, ref 43, 44, 45, 47].
2. **Small mission-aligned / perennial angel check (e.g., Rainmatter Health) after Phase-3 pilot proof**
   - *Description:* Bootstrap through Phase 3, then raise a small patient non-VC-treadmill check (₹50L–$150k) from values-aligned wellbeing angels to fund multi-language UI and clinical audits faster.
   - *Evidence for:* Patient Indian/EU wellbeing funds like Rainmatter Health explicitly back sustainable non-extractive businesses [Study 12, ref 51].
   - *Evidence against:* Introduces external stakeholder expectations and legal/valuation overhead (~4–8 weeks) even with patient investors [Study 12, ref 48, 51].
   - *Solo-founder cost/effort:* Moderate fundraising effort post-beta.
   - *Effect on users (incl. vulnerable groups):* Can accelerate Stage-3/4 Indic/EU localisation and clinical governance if terms explicitly lock Spiral's ethics charter.
   - *Risks:* Subtle mission drift if growth targets tighten later.
   - *Market differences (IN / US / EU):* Strongest fit in India (Rainmatter Health) or EU impact funds [Study 12, ref 47, 51].
3. **Raise institutional pre-seed VC / accelerator (YC $500k) before launch** **[NOT ADVISABLE]**
   - *Why not advisable:* 10x venture return math structurally conflicts with a finite, zero-ad-pixel, anti-subscription self-inquiry workbook and pushes premature US Delaware flips.
   - *Description:* Raise $500k+ institutional venture capital upfront to hire a team and scale paid acquisition.
   - *Evidence for:* Large immediate cash cushion [Study 12, ref 48].
   - *Evidence against:* Standalone B2C mental-wellness VC models have suffered high burn and shutdowns (e.g., Woebot $123.5M raised → B2C shutdown June 2025) [Study 04, ref 39], and YC requires US C-Corp flip with India FEMA ODI legal complexity [Study 12, ref 1, 48].
   - *Solo-founder cost/effort:* 3–6 months of fundraising + heavy board reporting.
   - *Effect on users (incl. vulnerable groups):* High risk of future pressure to introduce recurring subscriptions, engagement streaks, or B2B surveillance.
   - *Risks:* Loss of ethical control and forced dark-pattern monetisation.
   - *Market differences (IN / US / EU):* Forces US-first corporate structure regardless of founder residency.

- **Research recommendation (Confidence: High · Studies: 12, 05, 01):** Bootstrap 100% through Year 1 amplified by self-serve cloud credits ($4k–$8k) and regional non-dilutive grants (DPIIT/Elevate/TANSEED or SIDN Fonds/MIT), skipping traditional VC.
- **What would change the recommendation:** Month-12 review intentionally pivoted Spiral into an enterprise B2B outplacement/insurer platform warranting patient mission-aligned capital.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-12-04 · Banking, bookkeeping stack, and pre-revenue monthly tech burn cap
*Tier B · ↩️ Easy to change later · ⏱ Re-check before launch*

- **Decision:** Which banking/bookkeeping stack and pre-revenue infrastructure burn cap should Spiral adopt?
- **Why it matters:** Keeping monthly fixed stack costs under $50–$95/mo and automating tax receipts keeps the solo founder default-alive with minimal bookkeeping hours.
- **Reversibility:** ↩️ Easy to change later — Low (accounting tool migration at fiscal year-end).
- **Depends on:** D-01-05, D-04-02, D-04-03, D-07-04, D-09-01, D-11-02
- **Affects:** D-19-01

**Options (What the Evidence Says):**

1. **Entity-matched lean stack (IN: ICICI/HDFC AD-Code + Zoho Books Free; NL: bunq/Rabobank + Moneybird) + <$50–$95/mo pre-revenue burn cap** *(Research recommendation)*
   - *Description:* Use an Indian Startup AD-Code account + Zoho Books India Free (₹0 <₹25L turnover) if IN Pvt Ltd, OR bunq Business (€7.99/mo) + Moneybird (€0–€18/mo) if NL B.V.; automate 100% of customer invoices via Razorpay/Paddle with neutral descriptors (WAYMARK STUDIO); phase one-off CapEx behind exit gates so pre-revenue tech burn stays $5–$18/mo (0 users) → $87–$245/mo (1k starters/mo).
   - *Evidence for:* Automated AD-Code e-FIRA export settlement and ₹0/low-cost local bookkeeping eliminate manual GST/VAT invoicing [Study 12, ref 25, 27, 29, 31], while serverless Cloud Run + 2x Supabase + PostHog EU ($0) keeps cash burn minimal [Study 12, ref 36, 50].
   - *Evidence against:* Switching from Zoho Free or Moneybird later requires migration once scaling past multi-entity turnover [Study 12, ref 25, 28].
   - *Solo-founder cost/effort:* Very Low (<1 hour/month reconciliation with CA/Belastingadviseur).
   - *Effect on users (incl. vulnerable groups):* Neutral billing descriptors ('WAYMARK STUDIO') protect shared-bank-statement privacy for vulnerable users [Study 03, ref 33; Study 12, ref 25].
   - *Risks:* Minimal; re-verify bank fee tiers and Zoho/Moneybird plan limits at signup (⏱).
   - *Market differences (IN / US / EU):* Tailored natively to Indian RBI export rules (Scenario A) or Dutch Belastingdienst bookkeeping (Scenario B) [Study 12, ref 25, 27, 31].
2. **Xero/QuickBooks ($30–$40/mo) + upfront multi-region paid infrastructure**
   - *Description:* Use international accounting suites and provisioned always-on servers from Month 1.
   - *Evidence for:* Standard global CFO tooling [Study 12, ref 28].
   - *Evidence against:* Unnecessary $100–$300+/mo fixed burn before revenue and poorer native India GST/e-FIRA or Dutch BTW integration than Zoho India / Moneybird [Study 12, ref 25, 27, 28].
   - *Solo-founder cost/effort:* Higher monthly admin and cash drag.
   - *Effect on users (incl. vulnerable groups):* Neutral.
   - *Risks:* Raises monthly break-even threshold unnecessarily.
   - *Market differences (IN / US / EU):* Inferior local tax automation in both India and NL.

- **Research recommendation (Confidence: High · Studies: 12, 10):** Match lean local banking and bookkeeping to the chosen entity (ICICI/HDFC + Zoho Books Free in IN; bunq + Moneybird in NL), automate neutral-descriptor receipts, and hold pre-revenue tech burn <$50–$95/mo.
- **What would change the recommendation:** Year-3+ multi-subsidiary consolidation required Xero or NetSuite.
- **Your Answer:**
  - Choice: `[ lean_regional_stack ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier C — Needs an Expert (Legal, Tax, Clinical, or Trademark)

#### D-12-05 · Payment rails, cross-border VAT/GST/OIDAR tax setup, and 14-day refund rule
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Which payment-rail and cross-border indirect-tax architecture should Spiral wire, subject to CA / tax advisor sign-off?
- **Why it matters:** Selling digital keepsakes into the EU and UK triggers €0/£0-threshold VAT registration from the very first €19/£15 sale, while India requires 1-tap UPI and clean GST/export e-FIRA compliance.
- **Reversibility:** 🔒 Hard to undo — Medium–High (webhook/billing refactor, tax registrations, and Merchant-of-Record underwriting).
- **Audit note:** Placed in Tier C per CLAUDE-AUDIT.md: cross-border VAT/GST/OIDAR, RBI P0802 LUT exports, and Paddle non-clinical underwriting must be confirmed with a CA / tax advisor and pre-underwritten before launch (⏱).
- **Depends on:** D-01-02, D-01-05, D-04-01, D-12-01
- **Affects:** D-13-02, D-14-02

**Options (What the Evidence Says):**

1. **Two-Rail Web Checkout: Razorpay India (2.36% UPI) + Paddle MoR RoW (5%+$0.50, iDEAL|Wero, PayPal, Apple Pay) + 14-day 1-click refund** *(Research recommendation)*
   - *Description:* For an Indian Pvt Ltd: route Indian IPs to Razorpay (1-tap UPI Intent/QR, 2.36% incl. GST) and all non-Indian IPs to Paddle Merchant of Record (handles 100% of EU/UK €0-threshold VAT OSS, US state sales tax, iDEAL|Wero, PayPal, Apple Pay, settling into India as 1 monthly LUT RFD-11 / RBI P0802 export); offer unconditional 14-day 1-click refunds globally.
   - *Evidence for:* Saves 5.7x over Google Play India UCB (11%–26%) [Study 05, ref 49; Study 12, ref 20], eliminates solo-founder EU/UK/US indirect-tax filing across 30+ jurisdictions [Study 12, ref 17, 18, 19, 21], supports mandatory local EU rails (iDEAL|Wero NL, PayPal DE) [Study 05, ref 47, 48], and avoids adversarial EU CRD Art. 16(m) refund waivers [Study 05, ref 41].
   - *Evidence against:* Requires maintaining 2 checkout webhook integrations, Paddle charges ~5%+$0.50 (vs ~2.9% direct Stripe), and requires Indian entity for domestic Razorpay [Study 05, ref 49, 51; Study 12, ref 20].
   - *Solo-founder cost/effort:* Moderate upfront webhook integration + Phase-2 Paddle non-clinical pre-underwriting; saves ~100+ hrs/yr of global tax admin.
   - *Effect on users (incl. vulnerable groups):* Seamless 1-tap local payments (UPI, iDEAL|Wero, PayPal, Apple Pay), transparent tax-inclusive pricing, neutral descriptors, and stress-free 14-day 1-click refunds [Study 05, ref 41, 46, 47].
   - *Risks:* Paddle could misclassify Spiral as 'telehealth' if Phase-2 pre-underwriting is skipped (mitigated by backup Lemon Squeezy / clean non-clinical workbook framing) [Study 05, ref 52].
   - *Market differences (IN / US / EU):* Ideal for Indian Pvt Ltd; if incorporating a Dutch B.V., switch to Option 2 (Paddle MoR globally) [Study 12, ref 15, 21].
2. **Single-Rail Paddle Merchant of Record globally (recommended if Dutch B.V.)**
   - *Description:* Process all international and Indian sales through Paddle MoR so a single Merchant of Record handles EU/UK VAT, US sales tax, and Indian OIDAR GST.
   - *Evidence for:* Single webhook integration and clean Indian OIDAR indirect-tax handling when operating from a Dutch B.V. [Study 12, ref 15, 21].
   - *Evidence against:* Higher fee on ₹299 Indian sales (5% + $0.50 ≈ 19% effective take on ₹299!) and verify whether Paddle supports native Indian UPI Intent for low-income domestic buyers without international cards [Study 05, ref 46, 51].
   - *Solo-founder cost/effort:* Lowest engineering & tax-compliance complexity for a Dutch B.V.
   - *Effect on users (incl. vulnerable groups):* Inclusion check (Study 05/12 gap): if Paddle lacks native INR UPI, Indian students and non-credit-card users face severe payment barriers—confirm UPI support or pair with ₹0 Community Keepsake [Study 05, ref 46].
   - *Risks:* High fixed $0.50 fee bite on ₹149–₹299 Indian tickets.
   - *Market differences (IN / US / EU):* Natural default if incorporated in NL; suboptimal margin on INR tickets vs Indian Razorpay.
3. **Direct Stripe globally (self-filing EU VAT OSS, UK HMRC VAT, and US sales tax)**
   - *Description:* Use Stripe directly to save ~2%–3% processing spread and manage global indirect taxes yourself or via an accountant.
   - *Evidence for:* Lower raw card processing fee (~2.9% + $0.30) [Study 05, ref 52; Study 12, ref 21].
   - *Evidence against:* EU and UK enforce €0/£0 remote digital-service VAT thresholds from Sale #1, creating multi-country quarterly filing fees that far exceed Paddle's spread below ~$150k–$250k/yr Western revenue; Stripe India remains invite-only [Study 10, ref 17; Study 12, ref 17, 18, 19].
   - *Solo-founder cost/effort:* Severe solo-founder tax compliance burden.
   - *Effect on users (incl. vulnerable groups):* Neutral if local EU payment methods are enabled.
   - *Risks:* Late VAT registration penalties in UK/EU.
   - *Market differences (IN / US / EU):* Only economically superior above ~$150k–$250k/yr non-Indian revenue [Study 05, ref 51; Study 12, ref 21].

- **Research recommendation (Confidence: High · Studies: 05, 10, 12):** Pair Razorpay (IN 2.36% UPI) with Paddle MoR (RoW 5%+$0.50) if Indian Pvt Ltd—or verify Paddle global + Indian UPI/OIDAR if Dutch B.V.—with unconditional 14-day 1-click refunds globally. Confirm with CA / tax advisor.
- **What would change the recommendation:** Non-Indian gross revenue exceeded $150k–$250k/yr (making direct Stripe + international VAT accountant cheaper than Paddle), or Dutch B.V. domicile requires Paddle global MoR.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Chartered Accountant (India) or Dutch Belastingadviseur + Paddle Pre-Underwriting): Who I'll ask: `________` · By when: `____-__-__`

> *Good place to pause before moving to the next area.*

---

## Area 13 of 20 — Legal and compliance

*Expert-gated legal, statutory, privacy, clinical-safety, and liability insurance commitments across India, Europe, UK, and US.*

### Tier C — Needs an Expert (Legal, Tax, Clinical, or Trademark)

#### D-13-01 · Phase-0 employer IP clearance and clean-room OSS licensing
*Tier C · 🔒 Hard to undo*

- **Decision:** Will you obtain written employer IP / side-activity clearance before writing v4 code and enforce permissive OSS-only licensing in CI?
- **Why it matters:** Writing v4 while employed without written IP waiver (and Dutch Art. 7:653a BW / Indian Copyright Act s.17 clearance) can taint company ownership permanently; copyleft AGPL/GPL dependencies complicate future distribution.
- **Reversibility:** 🔒 Hard to undo — Very High (retroactive employer IP disputes can kill ownership or require full code rewrites).
- **Audit note:** Tier C per CLAUDE-AUDIT.md: employment IP clauses and Dutch nevenwerkzaamheden rules require an employment/IP lawyer.
- **Depends on:** D-01-05
- **Affects:** D-15-01

**Options (What the Evidence Says):**

1. **Written Phase-0 employer IP & side-work waiver before v4 code + automated CI ban on AGPL/SSPL/GPL libraries** *(Research recommendation)*
   - *Description:* Have employment/IP counsel review existing contract clauses, obtain explicit written carve-out (including Dutch Art. 7:653a BW if employed in NL) before coding on personal hardware/hours, and allow only permissive MIT/Apache-2.0/BSD/SIL OFL dependencies in CI.
   - *Evidence for:* Eliminates Indian Copyright Act s.17(c) / Dutch Art. 7:653a BW / US state assignment ambiguity upfront [Study 08, ref 73, 74, 75; Study 12, ref 7] and keeps codebase clean under OSI/SIL licences [Study 08, ref 76].
   - *Evidence against:* Requires an upfront conversation with current employer (if employed) and ~₹15k–€500 legal review [Study 08, ref 74, 75].
   - *Solo-founder cost/effort:* Low one-time Gate-0 legal step + 10-line CI license-checker.
   - *Effect on users (incl. vulnerable groups):* Ensures stable long-term stewardship of users' tool and data.
   - *Risks:* Employer could place conditions on side work—better discovered before investing 6 months of build time.
   - *Market differences (IN / US / EU):* Dutch law (Art. 7:653a BW) restricts employers from banning side work without objective justification [Study 08, ref 75; Study 12, ref 7]; Indian contracts vary sharply.
2. **Start building v4 now and defer employment IP review until revenue or incorporation** **[NOT ADVISABLE]**
   - *Why not advisable:* Creates irreversible chain-of-title cloud over the entire v4 codebase if any employer clause claims inventions created during employment.
   - *Description:* Skip Phase-0 contract review and seek legal sign-off later.
   - *Evidence for:* Saves 1–2 weeks in Phase 0 [Study 08, ref 74].
   - *Evidence against:* Severe IP ownership dispute risk under Indian Copyright Act, Dutch BW, or US employment agreements [Study 08, ref 73, 74, 75].
   - *Solo-founder cost/effort:* None upfront; catastrophic if contested later.
   - *Effect on users (incl. vulnerable groups):* Risk of forced product takedown.
   - *Risks:* Loss of ownership over v4.
   - *Market differences (IN / US / EU):* Applies in IN, NL/EU, and US.

- **Research recommendation (Confidence: High · Studies: 08, 12):** Obtain written employer IP/side-work clearance in Phase 0 (skipping only if unemployed with no overlapping prior covenants) and ban AGPL/SSPL/GPL libraries in CI.
- **What would change the recommendation:** Founder has zero concurrent employment and counsel confirms zero overlapping prior-employer IP covenants.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Employment & IP Counsel (India or Netherlands)): Who I'll ask: `________` · By when: `____-__-__`

#### D-13-02 · Non-SaMD firewall, 2025–2026 AI statutes, and dark-pattern compliance
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** How should Spiral operationalise legal compliance across FDA/EU MDR non-SaMD boundaries, 2025–2026 AI statutes, and consumer-protection rules?
- **Why it matters:** US states (IL, NV, UT, NY, CA), the EU AI Act, German Heilkunde law, India's CCPA, and the UK DMCC Act impose up to €35M or 10% turnover fines on mispositioned AI wellness apps.
- **Reversibility:** 🔒 Hard to undo — High (statutory enforcement orders and forced feature removal).
- **Audit note:** Tier C + ⏱ Re-check before launch per CLAUDE-AUDIT.md: 2025–2026 AI-statute effective dates (CA SB 243 July 2027 report, EU AI Act Art. 50 Aug 2026) and state AG guidance must be verified with health-tech/AI counsel before launch.
- **Depends on:** D-01-01, D-09-02, D-11-03, D-12-05
- **Affects:** D-13-03, D-20-08

**Options (What the Evidence Says):**

1. **Proactive multi-jurisdiction compliance (non-SaMD DO/DON'T firewall + AI disclosures + zero voice-prosody + tax-inclusive checkout)** *(Research recommendation)*
   - *Description:* Have counsel verify non-clinical copy against FDA General Wellness (Jan 2026), EU MDR Rule 11, German Heilkunde/§ 5 DDG, IL HB 1806, and NV AB 406; ship upfront & session-header non-human AI disclosures + published crisis protocol + zero-PII referral logs (UT HB 452, NY Art. 47, CA SB 243, EU AI Act Art. 50); hard-ban audio voice-prosody emotion scoring (EU AI Act Art. 3(39)); display GST/VAT-inclusive prices and file India CCPA dark-pattern self-audit.
   - *Evidence for:* Satisfies exemptions under IL WOPR ($10k/violation) and NV AB 406 ($15k/violation) [Study 08, ref 14, 15], meets proactive transparency obligations in UT/NY/CA/EU AI Act [Study 08, ref 12, 16, 17], avoids €50k–€250k+ Class IIa MDR conformity [Study 08, ref 3, 4], and complies with India CCPA 2023 & UK DMCC [Study 05, ref 43; Study 08, ref 37].
   - *Evidence against:* Requires upfront legal review fee (~$1k–$3k) and visible AI header badge on every session screen [Study 08, ref 16, 17].
   - *Solo-founder cost/effort:* Outsourced legal review; simple UI disclosure primitives.
   - *Effect on users (incl. vulnerable groups):* Radical honesty with vulnerable users—eliminates covert AI anthropomorphism and drip-pricing surprises [Study 08, ref 16, 37].
   - *Risks:* State AG guidance on CA SB 243 / NY Art. 47 may evolve before July 2027 (mitigated by re-checking pre-Stage 2).
   - *Market differences (IN / US / EU):* Explicitly addresses German Heilkunde/Impressum, EU AI Act Art. 50, US state AI laws, UK DMCC, and India CCPA simultaneously [Study 08, ref 11, 12, 14, 37].
2. **Use a generic US SaaS Terms of Service template and claim blanket exemption** **[NOT ADVISABLE]**
   - *Why not advisable:* Fails mandatory non-human AI disclosures, German § 5 DDG Impressum, UK/IN tax-inclusive pricing, and leaves Spiral exposed to statutory enforcement.
   - *Description:* Launch with standard boilerplate SaaS terms without jurisdiction-specific legal review.
   - *Evidence for:* Saves ~$1k–$3k upfront [Study 08, ref 14].
   - *Evidence against:* Non-compliance carries severe statutory penalties across IL/NV/CA/EU/UK/IN [Study 08, ref 12, 14, 17, 37].
   - *Solo-founder cost/effort:* Low initially; existential legal exposure.
   - *Effect on users (incl. vulnerable groups):* Unclear boundaries increase therapeutic misconception.
   - *Risks:* Regulatory takedown and fines.
   - *Market differences (IN / US / EU):* Fails EU, DE, UK, US states, and India.

- **Research recommendation (Confidence: High · Studies: 08, 04, 05, 16):** Adopt the full non-SaMD claims firewall, proactive AI transparency disclosures (EU AI Act Art. 50 / CA SB 243 / NY Art. 47 / UT HB 452), zero audio emotion scoring, and tax-inclusive dark-pattern compliance, verified by counsel.
- **What would change the recommendation:** Never—statutory AI, medical-device, and dark-pattern penalties are existential.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Health-Tech / AI Regulatory Counsel (EU + US + India)): Who I'll ask: `________` · By when: `____-__-__`

#### D-13-03 · Cross-border health-privacy compliance (GDPR Art. 9, DPDP Rules 2025, WA MHMDA, CERT-In, Apple 5.1.2(i))
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Should Spiral legally classify all user reflections as sensitive health/special-category data across India, EU/UK, and US, with DPIA, breach runbooks, and 22-language DPDP notices?
- **Why it matters:** Even non-clinical life reflections routinely disclose grief, anxiety, sexuality, faith, or illness—triggering GDPR Art. 9 (€20M/4%), WA MHMDA private lawsuits, India DPDP (₹250 Cr, full enforcement May 13, 2027), and 6-hour CERT-In breach reporting.
- **Reversibility:** 🔒 Hard to undo — High (retroactive unlawful processing without Art. 9 / DPDP consent requires deleting affected data).
- **Audit note:** Tier C + ⏱ Re-check before launch per CLAUDE-AUDIT.md: India DPDP Rules effective date (May 13, 2027), Consent Manager specs, EU Art. 27 rep needs, and Apple 5.1.2(i) text must be confirmed with privacy counsel.
- **Depends on:** D-04-01, D-13-02
- **Affects:** D-14-01, D-20-04, D-20-10

**Options (What the Evidence Says):**

1. **Classify reflections as GDPR Art. 9 + WA MHMDA Consumer Health Data + DPDP Sec. 6 with DPIA, breach SLAs & 22-language notices** *(Research recommendation)*
   - *Description:* Obtain standalone pre-Day-1 explicit consent (including Apple Nov 2025 Guideline 5.1.2(i) third-party AI disclosure), publish a homepage WA MHMDA Consumer Health Data Policy, complete a formal DPIA + EU/UK Art. 27 Representative (if IN entity), translate DPDP notices into 22 Eighth Schedule languages ahead of May 2027, and wire automated 6h CERT-In / 72h GDPR+DPBI / 60d FTC HBNR breach runbooks.
   - *Evidence for:* CJEU OT v. Vyriausioji & Meta rulings bring indirect mental-state inferences inside GDPR Art. 9 [Study 08, ref 26, 27; Study 16, ref 29]; WA MHMDA covers inferred mental wellness with a private right of action [Study 11, ref 31; Study 16, ref 25]; DPDP Rules 2025 set ₹250 Cr security fines and 22-language notices [Study 08, ref 22, 23]; CERT-In mandates 6h incident reporting [Study 08, ref 24].
   - *Evidence against:* Adds upfront DPIA/legal review work, ~€800–€2k/yr Art. 27 Rep fees (if IN entity), and 22-language notice translations before May 2027 [Study 08, ref 23; Study 12, ref 1].
   - *Solo-founder cost/effort:* Outsourced legal template + automated cloud alerting for 6h CERT-In SLA.
   - *Effect on users (incl. vulnerable groups):* Highest possible statutory protection for queer, grieving, chronically ill, and vulnerable adults across all 3 regions [Study 08, ref 25, 26; Study 16, ref 29].
   - *Risks:* DPDP Consent Manager API rules still finalising ahead of May 2027—must monitor before deadline.
   - *Market differences (IN / US / EU):* Harmonises India DPDP + CERT-In, EU/UK GDPR Art. 9, and US FTC HBNR + WA MHMDA into one strict baseline [Study 08, ref 23, 25, 31].
2. **Treat user reflections as ordinary non-health commercial text under general ToS** **[NOT ADVISABLE]**
   - *Why not advisable:* Directly contradicts CJEU GDPR Art. 9 case law, WA MHMDA inferred-health definitions, and Apple 5.1.2(i) AI disclosure mandates.
   - *Description:* Skip Art. 9 explicit consent, WA MHMDA standalone policy, and DPIA on the theory that Spiral is non-clinical.
   - *Evidence for:* Less upfront legal paperwork [Study 08, ref 25].
   - *Evidence against:* Non-clinical positioning does NOT exempt intimate reflections about grief, sexuality, faith, or anxiety from GDPR Art. 9 or WA MHMDA [Study 08, ref 26, 27; Study 11, ref 31; Study 16, ref 29].
   - *Solo-founder cost/effort:* Saves ~$1k–$2k initially; creates existential regulatory fine exposure.
   - *Effect on users (incl. vulnerable groups):* Leaves sensitive user disclosures legally under-protected.
   - *Risks:* GDPR fines, WA MHMDA class actions, DPDP penalties, and App Store rejection.
   - *Market differences (IN / US / EU):* Fails EU, UK, US (WA/FTC), and India.

- **Research recommendation (Confidence: High · Studies: 08, 10, 11, 16):** Classify all reflections as GDPR Art. 9 / WA MHMDA / DPDP Sec. 6 sensitive data with explicit pre-Day-1 + Apple 5.1.2(i) consent, DPIA, 6h/72h/60d breach runbooks, and 22-language DPDP notices, reviewed by privacy counsel.
- **What would change the recommendation:** Never—sensitive-data statutory exposure is non-negotiable.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Data Privacy Counsel / DPO (GDPR + India DPDP + US State Health Privacy)): Who I'll ask: `________` · By when: `____-__-__`

#### D-13-04 · Independent clinical safety governance and verified crisis helpline protocol
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** How should Spiral govern crisis safety screening, clinical hazard sign-off, and live helpline verification?
- **Why it matters:** Suicide-prediction models have ≤1% positive predictive value and miss veiled idioms unless carefully governed; outdated helplines (like defunct KIRAN in India) can cost a life during a midnight acute pause.
- **Reversibility:** 🔒 Hard to undo — Irreversible if a preventable crisis-routing failure occurs.
- **Audit note:** Tier C + ⏱ Re-check before launch per CLAUDE-AUDIT.md: clinical safety sign-off requires an RCI-registered Clinical Psychologist (or EU equivalent), and all helpline numbers (Tele-MANAS 14416, 988, Trevor, 113, 116 117) must be live-tested every 90 days. KIRAN → Tele-MANAS merger confirmed in CLAUDE-AUDIT.md.
- **Depends on:** D-03-01
- **Affects:** D-13-05, D-18-01, D-20-09

**Options (What the Evidence Says):**

1. **Paid RCI Clinical Psychologist DCB0129-lite Safety Case + fail-closed <350ms multilingual screen + verified Tele-MANAS 14416 / 988+Trevor (90d SLA) + 72h acute pause lock** *(Research recommendation)*
   - *Description:* Contract an RCI Clinical Psychologist (₹45k–₹1L) to co-sign a DCB0129-lite Clinical Hazard Log before Gate 3; run a fail-closed (<350ms p95, timeout→concern) multilingual EN/HI/Hinglish/TA/Tanglish/NL/DE pre-LLM screen; permanently blocklist defunct KIRAN in favour of Tele-MANAS 14416 / 1-800-891-4416; co-display Trevor Project & Trans Lifeline alongside 988; pair acute pauses with 3 offline Stanley & Brown safety-planning prompts and a 72h cooling lock; re-verify all numbers every 90 days.
   - *Evidence for:* Belsher et al. (2019) prove automated risk models have ≤1% PPV requiring conservative fail-closed escalation [Study 08, ref 55]; Stanley & Brown safety planning significantly reduces suicidal behaviour [Study 02, ref 92, 93; Study 08, ref 57, 58]; KIRAN merged into Tele-MANAS 14416 (confirmed in CLAUDE-AUDIT.md) [Study 10, ref 61]; independent clinical sign-off satisfies DCB0129 / WHO #chatsafe safety standards [Study 08, ref 52, 53; Study 12, ref 59].
   - *Evidence against:* Costs ₹45k–₹1L ($550–$1,200) upfront plus quarterly helpline verification maintenance [Study 12, ref 59].
   - *Solo-founder cost/effort:* Outsourced clinical review (~2–3 review calls + quarterly 30-min helpline check).
   - *Effect on users (incl. vulnerable groups):* Life-safety protection for acutely distressed, queer/trans, and regional-language users at 2 a.m. [Study 08, ref 52, 57; Study 10, ref 69].
   - *Risks:* False-positive acute pauses can frustrate grieving or minority users—mitigated by n≥600 parity testing (<2.5% target) and dignified non-alarmist Mineral-Slate pause copy [Study 08, ref 55; Study 09, ref 73].
   - *Market differences (IN / US / EU):* Explicitly tailored to India (Tele-MANAS 14416 + veiled izzat/bojh idioms), US (988 + Trevor/Trans Lifeline), UK (NHS 111/Samaritans), NL (113), and DE (TelefonSeelsorge/116 117) [Study 08, ref 52; Study 13, ref 60].
2. **Founder-only safety prompt review + static directory of generic helplines** **[NOT ADVISABLE]**
   - *Why not advisable:* Unacceptable life-safety and tort negligence risk; static directories frequently carry defunct numbers (such as KIRAN) and miss regional veiled suicidality.
   - *Description:* Rely on built-in LLM moderation APIs and an unaudited static list of national crisis numbers without clinical sign-off.
   - *Evidence for:* Saves ~₹45k–₹1L upfront [Study 12, ref 59].
   - *Evidence against:* Frontier LLM default filters exhibit stigma and miss indirect regional idioms [Study 08, ref 61; Study 10, ref 69], and founder-only sign-off weakens post-Garcia duty-of-care defense [Study 08, ref 71].
   - *Solo-founder cost/effort:* Low upfront; devastating if a crisis failure occurs.
   - *Effect on users (incl. vulnerable groups):* Direct life-safety hazard for vulnerable adults.
   - *Risks:* Severe human harm and legal liability.
   - *Market differences (IN / US / EU):* Fails India (Hinglish/Tanglish/defunct KIRAN), US (queer/trans routing), and EU.

- **Research recommendation (Confidence: High · Studies: 08, 02, 10, 12, 13):** Engage an RCI Clinical Psychologist for DCB0129-lite sign-off, run the fail-closed <350ms multilingual pre-LLM screen, blocklist KIRAN in favour of Tele-MANAS 14416, co-display Trevor/Trans Lifeline with 988, and audit all numbers every 90 days.
- **What would change the recommendation:** Never—independent clinical hazard review and live helpline verification are non-negotiable life-safety controls.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (RCI-Registered Clinical Psychologist (India) + EU/UK Clinical Safety Reviewer): Who I'll ask: `________` · By when: `____-__-__`

#### D-13-05 · Stage-gated Cyber and Bodily Injury / Mental Anguish E&O insurance
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Which liability insurance coverage should Spiral bind before Stage-1 paid launch and before expanding into the US or Wave-4 Red tiers?
- **Why it matters:** Standard Tech E&O policies almost always exclude 'bodily injury and mental anguish'—meaning after Garcia v. Character Technologies (2025), launching in the US or Red grief tiers without an explicit endorsement leaves the company uninsured.
- **Reversibility:** 🔒 Hard to undo — Irreversible once an uninsured claim is filed.
- **Audit note:** Tier C + ⏱ Re-check before launch per CLAUDE-AUDIT.md: exact premiums ($2.8k–$6.5k/yr estimate) and bodily-injury buyback wording must be quoted and confirmed with a specialty broker.
- **Depends on:** D-01-02, D-01-05, D-13-04
- **Affects:** D-19-01

**Options (What the Evidence Says):**

1. **Stage-gated coverage: Domestic IN/NL Tech E&O + Cyber before Stage 1 → Worldwide/US E&O + explicit Bodily Injury / Mental Anguish buyback before Stage-2 US or Wave-4 Red** *(Research recommendation)*
   - *Description:* Bind baseline domestic Tech E&O + Cyber (est. ₹35k–₹85k/yr IN or €900–€2,100/yr NL) ahead of Phase 4 paid launch; require a bound Worldwide/US Tech E&O + Cyber policy with an explicit Bodily Injury / Mental Anguish defense & indemnity buyback (est. $2.8k–$6.5k/yr) as a hard gate before opening domestic US marketing or Wave-4 Red journeys.
   - *Evidence for:* Garcia v. Character Technologies (2025) denied First Amendment dismissal of AI psychological-harm tort claims [Study 08, ref 71; Study 12, ref 57]; staging domestic vs Worldwide/US policies protects pre-revenue bootstrapped cash while blocking uninsured US tort exposure [Study 12, ref 58].
   - *Evidence against:* Adds ~$2.8k–$6.5k/yr recurring cash cost once entering the US market, and underwriters will require reviewing the RCI Clinical Safety Case [Study 12, ref 58, 59].
   - *Solo-founder cost/effort:* Outsourced to specialty broker in Month 3 & Month 5.
   - *Effect on users (incl. vulnerable groups):* Reinforces clinical safety governance because underwriters audit crisis protocols before binding.
   - *Risks:* Underwriters may quote higher premiums or sublimits if brand still sounds clinical (mitigated by clean non-clinical workbook framing).
   - *Market differences (IN / US / EU):* Staged specifically so India/NL launch stays affordable while US litigation exposure is strictly gated [Study 12, ref 57, 58].
2. **Launch US and Red tiers on standard off-the-shelf Tech E&O (with bodily-injury exclusion)** **[NOT ADVISABLE]**
   - *Why not advisable:* Standard Tech E&O excludes bodily injury and emotional distress—leaving Spiral effectively uninsured against the exact tort risk facing AI reflection tools in the US.
   - *Description:* Buy cheap generic SaaS E&O insurance without checking emotional-distress exclusions.
   - *Evidence for:* Saves ~$2k–$5k/yr in premiums [Study 12, ref 58].
   - *Evidence against:* Standard exclusions void coverage on psychological-harm claims post-Garcia [Study 08, ref 71; Study 12, ref 57, 58].
   - *Solo-founder cost/effort:* Minimal upfront; catastrophic in a lawsuit.
   - *Effect on users (incl. vulnerable groups):* Weakens external accountability checks.
   - *Risks:* Existential uninsured defense costs ($250k+).
   - *Market differences (IN / US / EU):* Especially dangerous in the US legal system.

- **Research recommendation (Confidence: High · Studies: 08, 12):** Bind domestic IN/NL Tech E&O + Cyber before Stage-1 paid launch, and require an explicit Worldwide/US Bodily Injury / Mental Anguish E&O buyback before Stage-2 US or Wave-4 Red launch.
- **What would change the recommendation:** Never—uninsured US psychological-harm defense costs are existential post-Garcia.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Specialty Tech / Digital-Wellness Insurance Broker (India / EU / Lloyd's US)): Who I'll ask: `________` · By when: `____-__-__`

> *Good place to pause before moving to the next area.*

---

## Area 14 of 20 — Security and privacy

*Per-person envelope encryption and 90-day crypto-shredding, shared-phone safety suite, and plain-language transparency badges.*

### Tier A — Yazh Must Decide

#### D-14-01 · Envelope encryption, 90-day crypto-shredding TTL, and segregated 180d CERT-In logs
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch · Conflict C-13*

- **Decision:** Should Spiral use application-layer per-person envelope encryption with 90-day automatic crypto-shredding and physically segregated 180-day CERT-In security logs?
- **Why it matters:** Standard cloud database encryption lets admins and database backups retain 'deleted' reflections indefinitely—whereas per-person DEK shredding makes deletion mathematically instant and powers Spiral's strongest trust promise.
- **Reversibility:** 🔒 Hard to undo — High (retrofitting envelope encryption across live user data requires careful key migration).
- **Conflict (C-13 — 90-day reflection auto-deletion vs India CERT-In 180-day ICT log mandate):**
  - *Side A:* Studies 08, 10, 11, and 16 mandate 90-day default destruction of reflections (<60s on delete or minor cue).
  - *Side B:* India's CERT-In Directions (2022) mandate 180-day rolling retention of ICT security logs in India (and tax law requires 7–8 yr billing records).
- **Depends on:** D-01-04, D-04-02, D-04-04, D-11-02, D-11-04, D-13-03
- **Affects:** D-14-03, D-20-04

**Options (What the Evidence Says):**

1. **Node.js AES-256-GCM per-person DEKs (non-PITR key registry + weekly KMS KEK) + 90d auto-shred + segregated 180d non-content CERT-In WAF logs** *(Research recommendation)*
   - *Description:* Encrypt every reflection field in Node.js (AES-256-GCM + AAD) using a unique per-person 256-bit DEK stored in an isolated non-PITR Multi-AZ key registry wrapped by weekly rotated GCP KMS KEKs (skipping deprecated pgsodium); block founder IAM decryption; auto-shred DEKs (NIST SP 800-88) 90 days post-Day-5 unless Archive is opted in (<60s on user delete or <18 cue); keep 180d Indian CERT-In WAF security logs and 7–8 yr tax receipts strictly non-content and physically isolated from reflection keys.
   - *Evidence for:* Makes GDPR Art. 17 erasure and DPDP purging truly backup-proof under ICO/NIST SP 800-88 guidance [Study 10, ref 35, 36; Study 16, ref 49], avoids deprecated Supabase pgsodium [Study 10, ref 39], resolves CERT-In 180d vs 90d TTL legally [Study 10, ref 32], and substantiates 'even our founder cannot read your answers' [Study 06, ref 68; Study 11, ref 72].
   - *Evidence against:* Adds ~3–5 days of careful cryptography engineering + key-rotation testing, and users who forget to download their PDF before Day 90 lose raw text unless Archive is opted in [Study 10, ref 36; Study 16, ref 49].
   - *Solo-founder cost/effort:* Moderate one-time security architecture build; automated TTL cron thereafter.
   - *Effect on users (incl. vulnerable groups):* Protects intimate life writing from breaches, subpoenas, founder access, and lingering PITR backups; send a clear zero-content Day-75 PDF export reminder before Day-90 shredding [Study 10, ref 35, 36].
   - *Risks:* Key-registry outage or misconfiguration could break active sessions—requires Multi-AZ registry + strict automated tests.
   - *Market differences (IN / US / EU):* Satisfies India CERT-In 180d + DPDP purging, EU GDPR Art. 17 backup erasure, and US post-Dobbs data-minimisation simultaneously [Study 10, ref 32, 35; Study 14, ref 97].
2. **Standard Supabase at-rest disk encryption (founder/DBA readable) + soft-delete**
   - *Description:* Store reflection rows using default cloud disk encryption and standard SQL DELETE.
   - *Evidence for:* Fastest initial build (0 custom encryption code) [Study 10, ref 20].
   - *Evidence against:* Founder/cloud admins can read plaintext reflections, PITR backups retain 'deleted' rows for weeks, breaks Spiral's headline cryptographic trust moat, and increases breach blast radius [Study 06, ref 68; Study 10, ref 35; Study 16, ref 49].
   - *Solo-founder cost/effort:* Saves ~4 days upfront; loses primary privacy differentiator.
   - *Effect on users (incl. vulnerable groups):* Weaker protection for post-Dobbs, queer, IPV, and whistleblowing/workplace-conflict users [Study 14, ref 97].
   - *Risks:* High breach impact and weakened positioning against chatbots.
   - *Market differences (IN / US / EU):* Significantly weaker trust signal in NL/DE/UK and US.
3. **Envelope encryption, but retain all user reflections indefinitely by default**
   - *Description:* Use per-person DEKs, but keep reflections forever unless the user manually clicks Delete.
   - *Evidence for:* Users returning 1–2 years later always find old journeys without opting into Archive [Study 16, ref 49].
   - *Evidence against:* Weakens GDPR/DPDP storage-limitation compliance, expands long-term breach/subpoena exposure, and reduces clarity of the optional Multi-Chapter Archive tier [Study 08, ref 23, 25; Study 16, ref 49].
   - *Solo-founder cost/effort:* Slightly simpler (no TTL job).
   - *Effect on users (incl. vulnerable groups):* Higher dormant data exposure for users who finish Day 5 and forget their account exists.
   - *Risks:* DPDP Sec. 8(7) mandatory inactivity erasure non-compliance.
   - *Market differences (IN / US / EU):* Conflicts with India DPDP storage limitation and EU GDPR Art. 5(1)(e) [Study 08, ref 23, 25].

- **Research recommendation (Confidence: High · Studies: 10, 16, 11, 08):** Build Node.js AES-256-GCM per-person envelope encryption (non-PITR key registry + weekly KMS KEK), auto-shred DEKs at 90 days (unless Archive opted in), and physically segregate 180-day non-content CERT-In WAF logs.
- **What would change the recommendation:** Year-1 user feedback showed >50% of unopted users return expecting raw text at Days 100–180 (justifying an explicit 180-day TTL notice), or Mumbai+Frankfurt Confidential GPU TEEs drop below 1.5x Vertex pricing.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-14-02 · v4 MVP Shared-Phone, IPV, and keyboard-cache safety suite
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral ship the full Shared-Phone and household-surveillance safety suite inside the v4 MVP?
- **Why it matters:** Across South Asia and abusive households globally, family members or partners routinely inspect phones, browser history, app switchers, notifications, and keyboard autocomplete predictions.
- **Reversibility:** ↩️ Easy to change later — Low to build upfront (~2–3 days); high human harm if omitted when needed.
- **Audit note:** Audit correction applied (CLAUDE-AUDIT.md C): the '65% of Indian women lack personal smartphones (GSMA 2025)' statistic could not be traced and is marked UNVERIFIED (do not quote in docs or marketing). Shared-phone safety remains strongly justified by GSMA 2025's confirmed 39% Indian female mobile-internet use and verified peer-reviewed threat research [Study 09, ref 16; Study 16, ref 45, 46].
- **Depends on:** D-04-01, D-05-02, D-12-05
- **Affects:** D-16-01, D-20-04

**Options (What the Evidence Says):**

1. **Ship full Shared-Phone Suite at MVP (0ms Quick-Exit, visibilitychange blur, App-PIN, discreet alias, keyboard autocomplete off, neutral descriptor)** *(Research recommendation)*
   - *Description:* Include persistent 0ms location.replace() Quick-Exit (overwriting browser Back history), visibilitychange OS task-switcher blur, optional 4-digit App-PIN, discreet PWA alias ('Notes & Pages'), autocomplete='off' spellcheck='false' (+ Android IME_FLAG_NO_PERSONALIZED_LEARNING in TWA), zero-content notifications, Silent Bookmark auto-default on shared phones, neutral billing descriptor ('WAYMARK STUDIO'), and ₹0 Community Keepsake.
   - *Evidence for:* Sambasivan et al. (USENIX SOUPS 2018) document pervasive shared-phone/family auditing of South Asian women's devices [Study 09, ref 16; Study 16, ref 46], Freed et al. (CHI 2018) document IPV abuser UI/history/keyboard inspection [Study 16, ref 45], and Chayn trauma-informed design guidelines validate instant history-overwriting Quick-Exit [Study 09, ref 15].
   - *Evidence against:* Adds ~2–3 days of MVP frontend polish and a subtle Quick-Exit affordance in the header [Study 09, ref 15].
   - *Solo-founder cost/effort:* Low (~2–3 days of standard web APIs).
   - *Effect on users (incl. vulnerable groups):* Protects shared-phone Indian women, IPV survivors, and closeted LGBTQ+ adults from physical danger, coercion, or outing without adding clutter for private-device users [Study 09, ref 15, 16; Study 16, ref 45].
   - *Risks:* Must test Quick-Exit + keyboard suppression on real budget Android phones to confirm 0 traces remain.
   - *Market differences (IN / US / EU):* Essential in India (household phone sharing + low female internet parity) and globally for IPV survivors and queer youth [Study 14, ref 82, 91, 92].
2. **Defer shared-phone privacy controls to post-MVP and rely on OS screen locks**
   - *Description:* Launch MVP without Quick-Exit, task-switcher blur, App-PIN, or keyboard autocomplete suppression.
   - *Evidence for:* Saves ~2–3 days before initial beta [Study 09, ref 15].
   - *Evidence against:* OS screen locks fail when family members or abusive partners know the passcode or share the device [Study 09, ref 16; Study 16, ref 45, 46].
   - *Solo-founder cost/effort:* Tiny time savings.
   - *Effect on users (incl. vulnerable groups):* Exposes vulnerable women and queer users in monitored households to real discovery harm.
   - *Risks:* Serious physical/emotional safety incidents during early Indian rollout.
   - *Market differences (IN / US / EU):* Disproportionately harms Indian women and IPV survivors worldwide [Study 14, ref 91, 92].

- **Research recommendation (Confidence: High · Studies: 16, 09, 10, 14, 03, 05):** Ship the complete Shared-Phone, IPV, and keyboard-cache safety suite inside the v4 MVP.
- **What would change the recommendation:** Never—the build cost is 2–3 days and the physical-safety protection is critical.
- **Your Answer:**
  - Choice: `[ full_shared_phone_mvp ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-14-03 · Plain-language '/what-we-see' transparency page and store privacy badges
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral publish a plain-language 'What We Can (and Cannot) See About You' page and architect specifically for Play/Apple zero-sharing privacy badges?
- **Why it matters:** Most users never read 4,000-word legalese privacy policies; a concrete 1-page visual audit and store 'No data shared' badges convert Spiral's engineering restraint into tangible user candour.
- **Reversibility:** ↩️ Easy to change later — Very Low (static web page + accurate Play/Apple store form entries).
- **Depends on:** D-08-01, D-14-01
- **Affects:** D-20-04

**Options (What the Evidence Says):**

1. **Publish '/what-we-see' plain-language page + Kelley Nutrition Label + Play 'No data shared' / Apple 'Data Not Used to Track You' badges** *(Research recommendation)*
   - *Description:* Ship Study 16's draft plain-language '/what-we-see' page explaining exactly which 4 technical items Spiral sees, which 3 require opt-in, and which 9 it never touches, alongside standardized Nutrition Labels and accurate zero-tracking Play/Apple store declarations.
   - *Evidence for:* Kelley et al. (2009) show tabular Privacy Nutrition Labels markedly outperform prose policies on comprehension speed and trust [Study 16, ref 47]; 71% of adults worry about AI data misuse [Study 16, ref 50]; perceived privacy directly increases honest self-disclosure [Study 16, ref 44].
   - *Evidence against:* Requires keeping the page and Play Data safety form strictly synchronised whenever any backend dependency changes [Study 16, ref 11].
   - *Solo-founder cost/effort:* Very Low (draft copy already written in Study 16 Section 10).
   - *Effect on users (incl. vulnerable groups):* Empowers nervous users to verify privacy in 30 seconds before opening up about painful life crossroads [Study 16, ref 44, 47].
   - *Risks:* Must never overstate guarantees—keep copy 100% technically accurate (e.g., clearly disclosing Vertex ZDR inference and 180d non-content security logs).
   - *Market differences (IN / US / EU):* Major differentiator across US, EU/DE, and privacy-cautious urban India [Study 16, ref 47, 50].
2. **Standard legal Privacy Policy link in footer only**
   - *Description:* Publish only a lawyer-drafted compliance privacy policy without a plain-language '/what-we-see' summary or Nutrition Label.
   - *Evidence for:* Meets minimum formal notice requirement [Study 16, ref 47].
   - *Evidence against:* Users ignore prose privacy policies and assume Spiral tracks them like every other wellness app (59% Mozilla failure rate) [Study 01, ref 63; Study 16, ref 47, 50].
   - *Solo-founder cost/effort:* Saves ~half a day.
   - *Effect on users (incl. vulnerable groups):* Misses the candour lift from visible privacy clarity.
   - *Risks:* Wastes Spiral's costly zero-knowledge engineering moat by keeping it invisible.
   - *Market differences (IN / US / EU):* Especially weak in Germany/NL and privacy-sceptical US cohorts.

- **Research recommendation (Confidence: High · Studies: 16, 06, 09):** Publish the plain-language '/what-we-see' audit page and Privacy Nutrition Label, and qualify for Google Play's 'No data shared' and Apple's 'Data Not Used to Track You' badges.
- **What would change the recommendation:** Never—plain-language privacy nutrition labels empirically improve comprehension and disclosure trust.
- **Your Answer:**
  - Choice: `[ what_we_see_badges ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 15 of 20 — Operations

*Solo-founder weekly bandwidth cap, automation boundaries, and outsourced specialist pillars.*

### Tier A — Yazh Must Decide

#### D-15-01 · Solo-founder weekly work-hour cap and outsourced pillars
*Tier A · ↩️ Easy to change later*

- **Decision:** What hard weekly bandwidth cap and outsourcing boundary should protect solo-founder health and operational continuity?
- **Why it matters:** A burned-out solo founder is Spiral's single biggest operational point of failure, and working ≥55 hours/week carries documented cardiovascular and cognitive-judgement hazards.
- **Reversibility:** ↩️ Easy to change later — Low (personal calendar policy and fractional contractor retainers).
- **Audit note:** Audit inclusion note (CLAUDE-AUDIT.md D.5): Explicitly accounts for solo-founder capacity if side-building alongside a 40h/wk job (≤12–14h/wk side-build cap) vs full-time (≤45h/wk).
- **Depends on:** D-12-03, D-13-01
- **Affects:** D-18-01, D-19-01

**Options (What the Evidence Says):**

1. **Hard cap (≤45h/wk FT or ≤12–14h/wk side-build) + 95% ops automation + 4 outsourced specialist pillars** *(Research recommendation)*
   - *Description:* Enforce strictly <55h/wk combined work (WHO/ILO hazard threshold); automate billing, 1-click refunds, 90-day TTL shredding, Promptfoo CI gates, and 24/7 uptime watchdogs; offer business-hours technical/refund support only (zero 24/7 crisis chat); outsource CA/Tax, Boutique Legal, Fractional RCI Clinical Advisor, and Trademark Counsel (+ 1-week editorial PDF design).
   - *Evidence for:* WHO/ILO meta-analysis proves ≥55h/wk raises stroke risk +35% and IHD mortality +17% [Study 12, ref 56]; entrepreneur mental-health reviews show chronic overwork degrades strategic judgement [Study 12, ref 52, 53, 54, 55]; outsourcing specialist legal/clinical work prevents catastrophic compliance mistakes [Study 12, ref 59].
   - *Evidence against:* Caps weekly product velocity during side-building and adds ~₹1L–€3k/yr in fractional specialist fees [Study 12, ref 59].
   - *Solo-founder cost/effort:* Sustainable by design (target <4h/wk ongoing ops/support at 500 beta users).
   - *Effect on users (incl. vulnerable groups):* Protects long-term service reliability, ethical restraint, and prompt safety governance.
   - *Risks:* Scope creep if Wave 2–4 milestones are pulled forward prematurely.
   - *Market differences (IN / US / EU):* Business-hours async technical support scales cleanly across IN, EU, and US timezones with clear 24–48h SLAs (while automated crisis links stay 24/7).
2. **Uncapped 65–80h/wk hustle handling legal, tax, design, and safety reviews DIY**
   - *Description:* Push maximum solo hours without a hard cap and avoid fractional specialist fees early on.
   - *Evidence for:* Saves ~$1.5k–$3k in initial specialist fees [Study 12, ref 52].
   - *Evidence against:* Exceeds WHO/ILO cardiovascular hazard threshold [Study 12, ref 56], drives solo-founder burnout [Study 12, ref 53, 54], and leaves clinical, legal, and tax blind spots unverified [Study 12, ref 59].
   - *Solo-founder cost/effort:* Unsustainable beyond a few months.
   - *Effect on users (incl. vulnerable groups):* Increases risk of missed safety bugs, delayed breach responses, or abrupt founder abandonment.
   - *Risks:* Founder health collapse and preventable legal/clinical errors.
   - *Market differences (IN / US / EU):* Especially dangerous when juggling cross-border India + EU + US obligations solo.

- **Research recommendation (Confidence: High · Studies: 12, 10, 11):** Enforce a hard ≤45h/wk full-time (≤12–14h/wk side-build) cap paired with 95% ops automation and 4 outsourced pillars (Legal, CA/Belastingadviseur, RCI Clinical Advisor, Trademark Counsel).
- **What would change the recommendation:** Never—founder health and judgement are Spiral's primary operational single point of failure.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 16 of 20 — Growth and retention

*Session-return channels and quiet hours, altruistic gifting and blind B2B2C vouchers, and anti-dependency cooldowns.*

### Tier A — Yazh Must Decide

#### D-16-01 · Session-return channel picker, quiet hours, festival snooze, and 3-ping cap
*Tier A · ↩️ Easy to change later · ⏱ Re-check before launch · Conflict C-05*

- **Decision:** How should Spiral invite users back between sessions across India, US, and Europe without intruding on shared phones, sleep, or fasting/exam schedules?
- **Why it matters:** Day-1 to Day-2 return drives 3.4x more outcome and cash impact than AI compute costs, yet pre-ticked WhatsApp notifications can out shared-phone users and excessive pings trigger notification fatigue.
- **Reversibility:** ↩️ Easy to change later — Low (notification scheduler and Day-1 return-picker UI).
- **Audit note:** ⏱ Re-check before launch: Meta WhatsApp Cloud API India Utility rate (₹0.1357/msg) and US mini-TCPA / India TRAI quiet-hour rules. Note: unverified GSMA '65%' stat excluded; shared-phone caution rests on confirmed GSMA 39% female internet use + Sambasivan 2018 + Freed 2018.
- **Conflict (C-05 — India WhatsApp primary (Studies 03/07) vs Email + Silent Bookmark default (Studies 10/14/16) — plus C-13 D+14 vs D+30 win-back silence):**
  - *Side A:* Studies 03 and 07 highlight WhatsApp (>500M Indian users) as critical for beating personal-email neglect in India, and Study 07 proposed Day +3 / Day +30 win-backs.
  - *Side B:* Studies 10, 14, and 16 warn about Meta phone-graph metadata and shared-phone notification snooping, while Study 18 caps unanswered in-journey reminders at Day +1 / Day +3 / Day +14 → permanent silence (reserving Day +30 strictly for Day-5 completers' 3-tap outcome check).
- **Depends on:** D-04-01, D-05-04, D-09-03, D-14-02
- **Affects:** D-20-02

**Options (What the Evidence Says):**

1. **Un-pre-ticked 3-way picker (Silent Bookmark [auto-default on shared phones] | Zero-Content WhatsApp Utility IN | Email/Web Push + .ics) + quiet hours + 3/7/14d snooze + D+1/D+3/D+14 → silence** *(Research recommendation)*
   - *Description:* Pair Day-1 closing with a concrete 'When/where tomorrow?' plan (Masicampo-Baumeister), an un-pre-ticked 3-way channel picker (defaulting to Silent Bookmark if shared-phone flagged), user-chosen reminder hour, hard TCPA/TRAI quiet-hour block (21:00–08:00; 20:00 in US mini-TCPA states), dynamic IANA travel timezone sync, 1-tap 3/7/14-day Ramadan/Festival/Exam snooze, and a strict 3-ping cap (Day +1, Day +3, Day +14 → permanent silence).
   - *Evidence for:* Plan-making lifts completion [Study 11, ref 11], WhatsApp Utility (₹0.1357) matches Indian 18–34 mobile habits when explicitly chosen [Study 03, ref 31; Study 07, ref 31], Silent Bookmark protects shared-phone/IPV safety [Study 16, ref 45, 46], dynamic quiet hours satisfy TRAI & TCPA [Study 18, ref 69, 70], festival snooze respects Ramadan -48m sleep shifts & Indian female unpaid-work time poverty [Study 18, ref 65, 66], and capping pings at 3 stops notification distress [Study 18, ref 8, 57].
   - *Evidence against:* Un-pre-ticked choices require 1 extra tap at Day-1 close and capping unanswered reminders at Day +14 skips Day +30 abandoned-journey win-backs [Study 07, ref 31; Study 18, ref 57].
   - *Solo-founder cost/effort:* Moderate (Meta WhatsApp Cloud API utility template approval + Resend email + cron timezone/quiet-hour guard).
   - *Effect on users (incl. vulnerable groups):* Maximises user autonomy, respects sleep/Ramadan/exams/work shifts, and eliminates shared-phone outing risk [Study 16, ref 46; Study 18, ref 65, 66].
   - *Risks:* Meta can reclassify poorly worded templates from Utility to Marketing (keep text strictly transactional/zero-content).
   - *Market differences (IN / US / EU):* Balances India's WhatsApp dominance and shared-phone reality with US/EU email/push/.ics norms and US mini-TCPA 20:00 rules [Study 03, ref 31, 37; Study 18, ref 69, 70].
2. **Pre-ticked WhatsApp default in India + Day +30 abandoned-journey win-backs**
   - *Description:* Default Indian starters to WhatsApp reminders automatically and send a Day +30 re-engagement ping to unfinished journeys.
   - *Evidence for:* Potentially higher raw India Day-2 open rate [Study 03, ref 31; Study 07, ref 50].
   - *Evidence against:* Violates India CCPA/DPDP explicit un-pre-ticked consent rules, exposes shared-phone users to lock-screen discovery, and Day +30 unfinished nagging risks annoyance/shame [Study 08, ref 37; Study 16, ref 46; Study 18, ref 8].
   - *Solo-founder cost/effort:* Same WhatsApp API integration.
   - *Effect on users (incl. vulnerable groups):* Dangerous for Indian shared-phone women, IPV survivors, and closeted LGBTQ+ users [Study 16, ref 45, 46].
   - *Risks:* Household privacy incidents and DPDP consent non-compliance.
   - *Market differences (IN / US / EU):* Unlawful/unsafe in India shared households and EU GDPR.
3. **Email-only reminders at a fixed server hour (Part A)**
   - *Description:* Skip WhatsApp Cloud API entirely and send plain-text emails globally at a fixed daily batch hour.
   - *Evidence for:* Lowest engineering cost and zero Meta phone-graph contact [Study 10, ref 28].
   - *Evidence against:* Indian 18–30s rarely monitor personal email for consumer habits, risking steep D1→D2 attrition, while fixed signup-timezone batching wakes travelling diaspora users during quiet hours [Study 03, ref 31; Study 18, ref 58, 70].
   - *Solo-founder cost/effort:* Lowest (Resend/SES only).
   - *Effect on users (incl. vulnerable groups):* Good privacy, weaker habit recall in India unless user actively saves Silent Bookmark.
   - *Risks:* Missing the ≥28% Day-5 completion benchmark in India [Study 03, ref 31].
   - *Market differences (IN / US / EU):* Viable in NL/UK/US; likely underperforms in India Metro/Tier-2 [Study 03, ref 31].

- **Research recommendation (Confidence: High · Studies: 18, 03, 07, 09, 10, 16):** Deploy the un-pre-ticked 3-way picker (defaulting to Silent Bookmark on shared phones; zero-content WhatsApp Utility opt-in in India; Email/Push/.ics globally), user-chosen hour, TCPA/TRAI quiet hours, 3/7/14d festival/exam snooze, and a strict D+1/D+3/D+14 → silence cap.
- **What would change the recommendation:** Live India cohort telemetry proved personal email + Silent Bookmark matches WhatsApp (≥50% D1→D2 return) without needing Meta's API.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-16-02 · Altruistic gifting, Multi-Chapter Archive (Wave 3), and Blind B2B2C Vouchers (Month 9+)
*Tier B · ↩️ Easy to change later · ⏱ Re-check before launch*

- **Decision:** Should Spiral grow secondary revenue via altruistic Quiet Passes/gifting, a one-time Multi-Chapter Archive, and privacy-blind prepaid B2B2C vouchers?
- **Why it matters:** Without recurring subscriptions or paid ads, ethical word-of-mouth gifting, repeat life-chapter archives, and zero-surveillance institutional vouchers provide clean Year-2 expansion.
- **Reversibility:** ↩️ Easy to change later — Low (phased Waves 1–3 product add-ons).
- **Depends on:** D-10-01, D-12-01, D-12-02
- **Affects:** D-19-01

**Options (What the Evidence Says):**

1. **1 free 'Quiet Pass' + Gift-a-Keepsake (Waves 1–2) → $29/₹699 one-time Archive (Month 9+) → Blind Anonymous Prepaid B2B2C Vouchers (k≥50, 0 employer dashboards)** *(Research recommendation)*
   - *Description:* Give every Day-5 completer 1 free altruistic friend pass plus optional Gift-a-Keepsake (Pass-a-Lantern); launch an optional one-time Multi-Chapter Archive ($29/₹699) for lifetime opt-in storage in Month 9+; sell $500 prepaid anonymous bearer voucher packs to outplacement firms, universities, and mediators with zero individual or <50-person reporting.
   - *Evidence for:* Altruistic gifting outperforms cash kickbacks on social trust [Study 05, ref 18; Study 07, ref 33], Empathy's $162M B2B2C bereavement/transition trajectory proves institutional voucher demand [Study 05, ref 12], and k≥50 blind bearer tokens preserve absolute employee/student privacy [Study 11, ref 73].
   - *Evidence against:* Some corporate HR buyers ask for individual utilisation dashboards and will walk away from blind vouchers [Study 05, ref 12].
   - *Solo-founder cost/effort:* Phased cleanly—only Quiet Pass & Pass-a-Lantern ship in Waves 1–2; Archive & B2B wait until Month 9+.
   - *Effect on users (incl. vulnerable groups):* Allows friends, alumni cells, and outplacement coaches to fund access without ever exposing who used Spiral or what they wrote [Study 11, ref 73].
   - *Risks:* Minimal—B2B outreach is explicitly gated on Month 9+ post-PMF traction.
   - *Market differences (IN / US / EU):* Strong university/alumni & tech-outplacement fit in US, UK, NL, and India Tier-1.
2. **Cash referral bounties ('$5 off!') + Enterprise HR wellbeing SaaS with employer utilisation dashboards** **[NOT ADVISABLE]**
   - *Why not advisable:* Cash bounties commercialise intimate peer recommendations and employer utilisation dashboards betray individual privacy on sensitive workplace/career crossroads.
   - *Description:* Pay cash referral discounts and sell tracked corporate wellness seats to HR teams.
   - *Evidence for:* Common SaaS growth playbook [Study 07, ref 29].
   - *Evidence against:* Undermines social-trust narrowcasting [Study 07, ref 33, 47], creates severe chilling effects for employees reflecting on quitting/burnout [Study 16, ref 44], and pulls a solo founder into 9-month enterprise procurement.
   - *Solo-founder cost/effort:* High enterprise sales overhead.
   - *Effect on users (incl. vulnerable groups):* Employees distrust employer-tracked wellbeing tools and self-censor [Study 16, ref 44].
   - *Risks:* Betrays Spiral's privacy-first values.
   - *Market differences (IN / US / EU):* Especially distrusted in EU/NL works councils (OR) and Indian corporate hierarchies.

- **Research recommendation (Confidence: High · Studies: 05, 07, 11, 04):** Ship altruistic 'Quiet Pass' + Gift-a-Keepsake in Waves 1–2, add the one-time $29/₹699 Multi-Chapter Archive in Month 9+, and sell strictly Blind Anonymous Prepaid B2B2C Vouchers (k≥50, zero employer surveillance).
- **What would change the recommendation:** Never on employer individual or small-cohort utilisation tracking.
- **Your Answer:**
  - Choice: `[ altruistic_archive_blind_b2b ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-16-03 · Between-journey integration cooldown and repeat-use anti-dependency cap
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral guide a 14-day integration pause after Day 5 and enforce a hard anti-dependency cap of 2 journeys per 30 days?
- **Why it matters:** Heavy daily AI reflection use correlates with emotional dependency and lower real-world social engagement; a finite workbook must nudge users back into real life rather than endless back-to-back loops.
- **Reversibility:** ↩️ Easy to change later — Very Low (server-side journey-start counter and UI message).
- **Depends on:** D-05-04
- **Affects:** D-20-02

**Options (What the Evidence Says):**

1. **Soft 14-day integration buffer post-Day-5 (1 override for a genuine new cascade) + hard anti-dependency cap of 2 journeys / 30 rolling days** *(Research recommendation)*
   - *Description:* After Day 5 closure, gently encourage living the 14-day reversible next steps before starting another journey; permit 1 immediate override if a separate real-world crisis/cascade hits (e.g., layoff + visa), with a hard ceiling of 2 journeys per 30 rolling days.
   - *Evidence for:* MIT Media Lab & OpenAI RCT (Fang et al. 2025) link heavy continuous affective AI use to dependency and social withdrawal [Study 01, ref 60; Study 18, ref 64]; aligning cooldown with Day 5's 14-day if-then experiment reinforces real-world action [Study 02, ref 66] while natural Fresh-Start landmarks bring healthy returns months/years later [Study 18, ref 62].
   - *Evidence against:* Could frustrate an enthusiastic user who wants to run 3 consecutive journeys in one month for career, dating, and identity [Study 18, ref 64].
   - *Solo-founder cost/effort:* Very Low (simple database count check).
   - *Effect on users (incl. vulnerable groups):* Prevents OCD/anxious compulsive re-looping while accommodating multi-event cascades via the 1-time override [Study 13, ref 46; Study 18, ref 64].
   - *Risks:* Minimal when copy explains clearly *why* the pause protects clarity (never scolding).
   - *Market differences (IN / US / EU):* Uniform anti-dependency safeguard across all markets.
2. **Allow unlimited immediate back-to-back journeys with no cooldown**
   - *Description:* Let any user launch a fresh 5-day journey immediately after finishing Day 5 as often as they like.
   - *Evidence for:* Zero user friction and potentially more paid keepsake sales from power users [Study 18, ref 64].
   - *Evidence against:* Enables compulsive reassurance-seeking and emotional AI dependency, undermining Spiral's 'then it ends' identity and statutory non-companion posture [Study 01, ref 60; Study 13, ref 46; Study 18, ref 64].
   - *Solo-founder cost/effort:* Zero code.
   - *Effect on users (incl. vulnerable groups):* High risk of anxious re-looping and avoidance of real-world action [Study 13, ref 46; Study 18, ref 64].
   - *Risks:* Erodes anti-dependency moat and raises AI-companion regulatory scrutiny.
   - *Market differences (IN / US / EU):* Risky globally, especially under CA SB 243 / NY Art. 47 companion-engagement scrutiny.

- **Research recommendation (Confidence: High · Studies: 18, 01, 02, 13):** Guide a 14-day integration buffer post-Day-5 (with 1 override for a new real-world cascade) and enforce a hard cap of 2 journeys per 30 rolling days.
- **What would change the recommendation:** Longitudinal audits showed >2 journeys in 30 days reflect healthy distinct milestones with zero reassurance-seeking dependency.
- **Your Answer:**
  - Choice: `[ soft_14d_hard_2_per_30d ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 17 of 20 — Localisation and reach

*Day-1 multilingual code-switching, staged UI translation, and the 6-language Vocabulary Firewall.*

### Tier A — Yazh Must Decide

#### D-17-01 · Day-1 multilingual code-switching support and staged UI localisation
*Tier A · ↩️ Easy to change later · ⏱ Re-check before launch*

- **Decision:** Should Spiral invite bilingual code-switching (Hinglish, Tanglish, NL/DE + EN) on Day 1 while sequencing full native UI translation across Stages 3–4?
- **Why it matters:** Bilingual adults naturally switch into their first language when naming intense pain or family duty; welcoming code-switched input on Day 1 unlocks deep Indian and European emotional candour without bloating MVP UI translation cost.
- **Reversibility:** ↩️ Easy to change later — Low–Medium (prompt instructions, spellcheck attributes, and staged i18n JSON bundles).
- **Depends on:** D-01-02, D-03-05, D-06-02
- **Affects:** D-17-02, D-20-01

**Options (What the Evidence Says):**

1. **Day-1 English UI inviting Hinglish / Tanglish / NL / DE code-switching + untranslated L1 Bridge terms → Stage-3 NL/DE/Nordic UI → Stage-4 Indic UI + 22-lang DPDP notices** *(Research recommendation)*
   - *Description:* Explicitly tell users on Day 1 they can type in English, Hinglish, Tanglish, Dutch, or German; disable false-error English red spellcheck squiggles; score code-switched distress in pre-AI safety gates; keep user-introduced L1 emotion/role words (uljhan, zimmedari, dertigersdilemma) untranslated inside Bridges; launch full native NL/DE/Nordic UI in Stage 3 (M9–15) and full Indic UI (:lang(hi/mr/ta) 1.78 LH) in Stage 4 (M15–24), while shipping 22-language DPDP notices ahead of May 13, 2027.
   - *Evidence for:* Pavlenko (2012) and Dewaele (2004) prove L1 carries stronger emotional resonance while L2 provides helpful distancing [Study 03, ref 40; Study 17, ref 26, 27]; Rudra et al. (2016) document Hindi code-switching during peak negative affect [Study 17, ref 28]; EF EPI confirms high urban English comprehension in NL/Nordics/India Tier-1–2 [Study 01, ref 42].
   - *Evidence against:* Requires testing multilingual LLM synthesis quality and code-switched safety recall across Romanised Hinglish/Tanglish/NL/DE before launch [Study 10, ref 69; Study 17, ref 28].
   - *Solo-founder cost/effort:* Low UI effort in Stages 1–2 (1 English UI); focused prompt & safety-eval work.
   - *Effect on users (incl. vulnerable groups):* Dramatically increases emotional authenticity for Indian first-gen and European bilingual users without red spellcheck friction [Study 17, ref 26, 28, 36].
   - *Risks:* Gemini/Claude nuance varies on lesser-resourced code-switched pairs like Tanglish/Marathi-English—must verify in Golden Set (≥8/10).
   - *Market differences (IN / US / EU):* Serves Indian metro/Tier-2 Hinglish/Tanglish and NL/DE English-proficient users immediately, while cleanly pacing full native UI to Stages 3–4 [Study 03, ref 38, 39].
2. **Strict monolingual English input and output across Stages 1–2**
   - *Description:* Ask users to write only in standard English and translate any non-English words automatically.
   - *Evidence for:* Simplest safety-classifier and prompt QA scope [Study 03, ref 39].
   - *Evidence against:* Forces Indian and European bilinguals into emotionally disembodied L2 writing, alienates Tier-2 Indian users, and misses code-switched crisis idioms [Study 03, ref 38, 40; Study 13, ref 61; Study 17, ref 26, 28].
   - *Solo-founder cost/effort:* Saves safety-lexicon effort initially.
   - *Effect on users (incl. vulnerable groups):* Reduces emotional granularity and shuts out non-elite Indian and regional users [Study 17, ref 26, 36].
   - *Risks:* Missed veiled Hinglish/Tanglish suicidality and lower resonance in India.
   - *Market differences (IN / US / EU):* Severely limits India Tier-2 adoption.
3. **Translate full UI and 80%-human prompt banks into 6+ languages (EN, HI, TA, NL, DE, FR) for MVP**
   - *Description:* Build full native UI and culturally adapted human prompt banks across India and Europe before launch.
   - *Evidence for:* Broadest Day-1 native accessibility [Study 03, ref 31].
   - *Evidence against:* Unsustainable for a solo founder before validating the core English/code-switched 5-day loop—6x editorial, legal, and clinical QA cost before PMF [Study 12, ref 56, 60].
   - *Solo-founder cost/effort:* Extreme pre-PMF translation and clinical-audit bottleneck.
   - *Effect on users (incl. vulnerable groups):* Delays launch for everyone by 6+ months.
   - *Risks:* Founder burnout and sunk-cost translation waste if core prompts iterate.
   - *Market differences (IN / US / EU):* Premature before Stage-1 Dual-Corridor PMF.

- **Research recommendation (Confidence: High · Studies: 17, 01, 03, 08, 09, 10, 13):** Invite Day-1 Hinglish/Tanglish/NL/DE code-switched writing (preserving L1 terms in Bridges and scoring code-switched safety) inside an English UI, then stage full NL/DE/Nordic UI in Stage 3 and Indic UI in Stage 4 (+ 22-language DPDP notices pre-May 2027).
- **What would change the recommendation:** Multilingual Golden-Set evaluations scored below 8/10 on code-switched synthesis or safety recall.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-17-02 · Cross-language Vocabulary Firewall (6 languages)
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral enforce Study 17's 6-language Vocabulary Firewall in all UI copy, translations, and LLM output lints?
- **Why it matters:** Literal translations of reflection words trigger unintended medical, clinical, exam-stress, or caste connotations across Dutch, German, Hindi, and Tamil.
- **Reversibility:** ↩️ Easy to change later — Very Low (lexical blocklist and translation glossary).
- **Depends on:** D-17-01
- **Affects:** D-20-01

**Options (What the Evidence Says):**

1. **Enforce 6-language Vocabulary Firewall (ban spiraal/Spirale, zorgtraject, thervu, Heilkunde, svadharma; use mod/thiruppumunai/keerpunt/Wendepunkt)** *(Research recommendation)*
   - *Description:* Use empowering turning-point vocabulary across EN/HI/TA/NL/DE/ES (mod, thiruppumunai, keerpunt, Wendepunkt, punto de inflexión), hard-ban NL/DE spiraal/Spirale (IUD), NL zorgtraject (clinical GGZ), TA thervu (exam), German Heilkunde/Therapie, and caste-linked Sanskrit svadharma; test German 'Du' vs selectable 'Du/Sie' before Stage 3.
   - *Evidence for:* Prevents European IUD brand confusion [Study 06, ref 58, 59], blocks German Heilkunde & Dutch Wet BIG clinical claims [Study 08, ref 11], removes Indian exam/caste triggers [Study 17, ref 64], and supports emotional granularity across languages [Study 17, ref 36, 37].
   - *Evidence against:* Requires brief native-speaker glossary enforcement during Stage 3–4 translation [Study 17, ref 64].
   - *Solo-founder cost/effort:* Very Low (automated lint glossary).
   - *Effect on users (incl. vulnerable groups):* Respectful, non-clinical, non-sectarian register across every language track.
   - *Risks:* Minimal.
   - *Market differences (IN / US / EU):* Directly protects India (HI/TA), Netherlands (NL), Germany (DE), and Spanish-speaking US/EU users.
2. **Use standard literal translations without a banned-word firewall**
   - *Description:* Translate English UI and prompts directly via standard machine/human translation.
   - *Evidence for:* Zero glossary upkeep [Study 06, ref 58].
   - *Evidence against:* Produces clinical triggers (zorgtraject/Therapie), IUD collisions (spiraal/Spirale), exam-anxiety wording in Tamil (thervu), and caste-coded Sanskrit defaults [Study 06, ref 59; Study 08, ref 11].
   - *Solo-founder cost/effort:* Saves ~2 hours.
   - *Effect on users (incl. vulnerable groups):* Jarring, clinical, or alienating wording for non-English users.
   - *Risks:* Legal (Heilkunde) and cultural missteps.
   - *Market differences (IN / US / EU):* Fails NL, DE, HI, and TA quality standards.

- **Research recommendation (Confidence: High · Studies: 17, 06, 08):** Enforce Study 17's 6-language Vocabulary Firewall across all editorial guides, translations, and automated LLM lints, and test German Du vs selectable Du/Sie before Stage 3.
- **What would change the recommendation:** Native-speaker participatory co-design in Stages 3–4 identified cleaner idiomatic regional alternatives for specific terms.
- **Your Answer:**
  - Choice: `[ enforce_6lang_firewall ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 18 of 20 — People and culture

*Solo AI-augmented building paired with paid clinical and lived-experience accountability.*

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-18-01 · Solo AI-augmented builder model and paid accountability ring
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral stay solo on product/engineering while paying an external clinical and lived-experience accountability ring per wave?
- **Why it matters:** Hiring early full-time staff inflates fixed burn before product-market fit, yet a solo builder cannot spot caste, queer, disability, or clinical blind spots without paid lived-experience and RCI clinical reviewers.
- **Reversibility:** ↩️ Easy to change later — Low (fractional contractor agreements scale cleanly).
- **Depends on:** D-02-02, D-13-04, D-15-01
- **Affects:** D-20-07

**Options (What the Evidence Says):**

1. **Solo AI-augmented builder (CI/ADR guardrails) + Paid RCI Clinical Advisor & Compensated Lived-Experience Reviewers per wave** *(Research recommendation)*
   - *Description:* Keep product/engineering solo using strict AI-coding guardrails (zero secrets, Biome/Vitest/Playwright/Promptfoo CI, written ADRs), and pay fractional stipends to an RCI Clinical Psychologist and diverse lived-experience reviewers (hijra/kinnar, queer, Dalit/Bahujan, neurodivergent, diaspora) on every new journey wave.
   - *Evidence for:* Keeps fixed burn ultra-lean (<$95/mo infra) [Study 12, ref 36] while ensuring ethical compensation and genuine inclusion across populations missing from WEIRD research and LLM pretraining [Study 14, ref 104, 105, 108] plus DCB0129 clinical accountability [Study 12, ref 59].
   - *Evidence against:* Requires explicit stipend line-items (~$500–$1,500 per wave) and solo discipline not to skip reviews under deadline pressure [Study 12, ref 59].
   - *Solo-founder cost/effort:* Low management overhead (project-based wave reviews rather than payroll).
   - *Effect on users (incl. vulnerable groups):* Directly prevents exclusionary copy, representational bias, and clinical blind spots for marginalised users [Study 14, ref 105, 108].
   - *Risks:* Minimal—consider fractional localisation/partnership help only if Year-2 net profit exceeds $150k+/yr.
   - *Market differences (IN / US / EU):* Paid Indian Dalit/Bahujan, hijra/kinnar, and regional-language reviewers alongside EU/US queer and neurodivergent testers cover all target corridors [Study 14, ref 105, 107].
2. **Rely on unpaid friend feedback only (or hire early full-time staff in Year 1)**
   - *Description:* Skip compensated lived-experience/clinical reviewers, or take on fixed employee payroll early.
   - *Evidence for:* Unpaid friend feedback costs $0 cash [Study 12, ref 36].
   - *Evidence against:* Homogenous friend networks fail to catch caste, queer, disability, and clinical hazards [Study 14, ref 105, 108], while early full-time payroll destroys solo default-alive runway [Study 12, ref 36].
   - *Solo-founder cost/effort:* High payroll burn (if hiring) or high blind-spot risk (if unpaid).
   - *Effect on users (incl. vulnerable groups):* Extractive if asking marginalised reviewers for unpaid labour; harmful if omitting them.
   - *Risks:* Biased prompts or premature cash exhaustion.
   - *Market differences (IN / US / EU):* Misses critical non-metro Indian and minority European nuances.

- **Research recommendation (Confidence: High · Studies: 08, 10, 12, 14):** Remain solo on AI-augmented engineering (with strict CI/ADR guardrails) backed by a paid RCI Clinical Advisor and compensated lived-experience reviewers on every wave.
- **What would change the recommendation:** Year-2 net profit exceeded $150k+/yr, justifying fractional localisation or partnership contractors.
- **Your Answer:**
  - Choice: `[ solo_plus_paid_ring ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 19 of 20 — Risk and long-term

*Pre-committed quantitative stage gates, pivot/kill circuit-breakers, and graceful user-export covenant.*

### Tier A — Yazh Must Decide

#### D-19-01 · Pre-committed stage gates, kill/pivot circuit-breakers, and graceful wind-down covenant
*Tier A · ↩️ Easy to change later*

- **Decision:** Should you lock quantitative Go / Pivot / Kill circuit-breakers and a 90-day user-export sunset covenant before writing v4 production code?
- **Why it matters:** Founders naturally escalate commitment into failing bets (Sleesman et al. 2012); writing objective safety, completion, conversion, and burnout stop-rules now protects both vulnerable users and your own life.
- **Reversibility:** ↩️ Easy to change later — Low to write upfront; psychologically hard to enforce unless pre-committed.
- **Depends on:** D-02-01, D-11-01, D-11-03, D-12-03, D-12-04, D-13-05, D-15-01, D-16-02
- **Affects:** Downstream execution

**Options (What the Evidence Says):**

1. **Lock 5 quantitative circuit-breakers + Stage-Gate progression + 90-day graceful export sunset covenant** *(Research recommendation)*
   - *Description:* Progress Phases 0–7 strictly by exit gates (Gate 0 IP+Rename; Gate 2 ≥99% n=600 safety recall; Gate 3 D5≥26%, WVCC≥75%, RCI sign-off; Gate 4 ≥7.5%–10% paid, <4% refunds) and commit upfront to 5 circuit-breakers: (1) 2h safety freeze on any missed crisis or ≥2% T+30d harm; (2) scope freeze on >4w founder overwork; (3) 3-session/vertical pivot if D1→D5 <18% after 3 iterations; (4) B2B2C pivot if B2C conversion <4% at M12; (5) 90-day notice + 1-click Markdown/PDF export + NIST DEK shred if sunsetting.
   - *Evidence for:* Stage-Gate discipline (Cooper 2008) and pre-committed stop criteria defeat escalation-of-commitment bias (Sleesman et al. 2012) [Study 12, ref 60, 61, 62], while a 90-day export covenant prevents Woebot/Mend-style abrupt user lockouts [Study 04, ref 39, 61].
   - *Evidence against:* Requires honesty and discipline to trigger a pivot or freeze even when emotionally invested [Study 12, ref 62].
   - *Solo-founder cost/effort:* Zero code cost; 1-page signed founder charter.
   - *Effect on users (incl. vulnerable groups):* Guarantees safety incidents halt immediately and users never lose their own written words if the product ever winds down [Study 12, ref 61].
   - *Risks:* Thresholds may be tightened for safety, never relaxed mid-stream.
   - *Market differences (IN / US / EU):* Uniform ethical and operational governance globally.
2. **Use qualitative founder judgement at Month 6 and Month 12 without preset numeric stop-rules**
   - *Description:* Evaluate momentum intuitively without hard numeric freeze, pivot, or wind-down thresholds.
   - *Evidence for:* Maximum tactical flexibility [Study 12, ref 60].
   - *Evidence against:* Highly susceptible to sunk-cost escalation of commitment and rationalising creeping founder burnout or weak retention [Study 12, ref 56, 62].
   - *Solo-founder cost/effort:* Zero upfront charter.
   - *Effect on users (incl. vulnerable groups):* Weaker pre-committed safety freeze and wind-down export guarantees.
   - *Risks:* Sinking 18–24 months into an unviable loop or pushing through burnout.
   - *Market differences (IN / US / EU):* Same across all markets.

- **Research recommendation (Confidence: High · Studies: 12, 11, 08, 02):** Pre-commit to Study 12's quantitative Stage Gates, 5 safety/burnout/retention circuit-breakers, and a 90-day 1-click user export + NIST crypto-shred wind-down covenant.
- **What would change the recommendation:** Never—pre-committed gates protect vulnerable users and the solo founder alike.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

> *Good place to pause before moving to the next area.*

---

## Area 20 of 20 — Theory, safety and journeys

*Conversation grammar and philosophical families (Study 17), multi-scale timing (Study 18), personality policy (Study 17), device-data rules (Study 16), theory of change, anxiety design, inclusive personas, scope boundaries, tier shifts, and minor handling.*

### Tier A — Yazh Must Decide

#### D-20-01 · Conversation-design rules, metacognitive safeguards, and 6 philosophical question families
*Tier A · ↩️ Easy to change later*

- **Decision:** Should Spiral enforce Study 17's pragmatic conversation grammar, anti-confabulation safeguards, and 6 secularised philosophical question families across all arcs?
- **Why it matters:** Because Spiral only asks questions, conversation craft IS the product. Standalone 'Why?' questions trigger defensiveness and confabulation, RLHF praise erodes candour, and ungrounded coaching templates flatten hard value-parity choices.
- **Reversibility:** ↩️ Easy to change later — Medium (editorial rewrite of human prompt banks and output-lint rules).
- **Audit note:** Audit correction applied (CLAUDE-AUDIT.md B & E): Study 17 [68] ('Jainism and the ethics of non-violence and many-sidedness') had an invented chapter title (real DOI chapter is 'Jain Philosophy', 2011) and is excluded as a citation; Jain anekāntavāda remains a standard, well-established non-leading perspective framework.
- **Depends on:** D-03-04, D-03-05, D-05-05, D-11-04, D-17-01, D-17-02
- **Affects:** D-20-03, D-20-05, D-20-06, D-20-07

**Options (What the Evidence Says):**

1. **Pragmatic Grammar (1Q ≤28w, concrete What/How/Which/When, K- humility, ≤12w neutral receipts; ban 'Why?', 'I feel', RLHF praise) + Solomon's Paradox & SOKA + 6 Secularised Philosophical Families** *(Research recommendation)*
   - *Description:* Use MI zero-righting-reflex + Clean Language exact-word metaphor mirroring + concrete Socratic exception-checking + SFBT 0–10 scaling; enforce 1 single-clause question ≤28w (≤20w Overwhelmed) and hard-ban 'Why?', leading verbs, AI 'I feel/think', and flattery; embed Solomon's-Paradox self-distancing and Vazire SOKA observer checks; ground human banks in 6 secularised families: (1) Phenomenology/Setiya Atelic, (2) Confucian/Care Commitment Sorting, (3) Sara Ahmed De-Scripting, (4) Jain Anekāntavāda multi-perspectival framing, (5) Stoic/Nussbaum Capabilities, and (6) Ruth Chang Parity + L.A. Paul Transformative Tasting.
   - *Evidence for:* Why-interrogatives implicitly accuse norm violation and trigger abstract rumination/confabulation [Study 17, ref 7, 11, 44]; leading verbs distort memory [Study 17, ref 8]; Clean Language & MI preserve user agency [Study 17, ref 14, 15]; Solomon's Paradox (Grossmann & Kross 2014) and SOKA (Vazire 2010) widen blind spots [Study 17, ref 46, 47]; Chang parity & Paul transformative-experience frames fit unrankable life choices where pros/cons lists fail [Study 17, ref 61, 62, 64, 65].
   - *Evidence against:* Crisp neutral receipts (0 praise) can initially feel austere to users conditioned by flattering chatbots; requires careful editorial balance so warmth comes from precision rather than flattery [Study 17, ref 1, 6].
   - *Solo-founder cost/effort:* Moderate upfront editorial crafting of the 5 Wave-1 human arcs + synchronous lint rules.
   - *Effect on users (incl. vulnerable groups):* Protects relational face (Indian maryada) [Study 17, ref 4, 5], empowers queer/non-traditional paths via Sara Ahmed De-Scripting [Study 17, ref 64], and avoids false Eureka prose [Study 17, ref 43].
   - *Risks:* Over-intellectualising questions—must keep every philosophical inspiration 100% invisible and secular on the surface.
   - *Market differences (IN / US / EU):* Bridges East–West traditions seamlessly without sectarian religious labels across India, US, and Europe [Study 17, ref 5, 65, 66].
2. **Warm empathetic conversational persona + classic 'Why?' reflection & pros/cons worksheets**
   - *Description:* Use encouraging empathetic acknowledgments ('I hear how hard this is—that's a huge insight!'), causal 'Why do you think you feel that way?' questions, and standard pros/cons lists.
   - *Evidence for:* Familiar coaching/chatbot style; easy to prompt quickly [Study 17, ref 1].
   - *Evidence against:* Triggers RLHF sycophancy distrust [Study 04, ref 11], fuels abstract 'why' rumination and post-hoc confabulation [Study 17, ref 7, 11, 44], mimics companion personas regulated by CA SB 243, and pros/cons lists fail on Ruth Chang parity / transformative choices [Study 17, ref 61, 62].
   - *Solo-founder cost/effort:* Low upfront writing.
   - *Effect on users (incl. vulnerable groups):* Higher risk of rumination loops, uncanny chatbot fatigue, and shallow rationalised answers [Study 17, ref 11, 44].
   - *Risks:* Indistinguishable from free ChatGPT.
   - *Market differences (IN / US / EU):* Effusive chatbot warmth underperforms particularly in Germany, Netherlands, and UK [Study 06, ref 36].

- **Research recommendation (Confidence: High · Studies: 17, 13, 15, 09):** Enforce Study 17's pragmatic conversation grammar, hybrid MI+Clean+Socratic+SFBT engine, anti-confabulation/anti-Eureka safeguards, and 6 secularised philosophical question families.
- **What would change the recommendation:** Blinded transcript RCTs (N=80) proved empathetic praise and standard pros/cons lists outperform neutral receipts and parity prompts on SURE-4 clarity and non-manipulation trust.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-20-02 · Multi-scale timing: session length, sleep-anchored overnight gap, shift override, and journey length
*Tier A · ↩️ Easy to change later · Conflict C-12*

- **Decision:** Which session length, inter-session sleep lock, completion window, and journey-length options should govern Spiral's core cadence?
- **Why it matters:** Timing determines whether stressed mobile users finish Sessions 1–5 with genuine sleep-consolidated insight or abandon mid-session from typing fatigue, 23:30→07:30 timer lockouts, or shift-work exclusion.
- **Reversibility:** ↩️ Easy to change later — Low (unlock formula, session template count, and EXP-18-1 / EXP-18-2 split tests).
- **Conflict (C-12 — Part A (15–20m / 4–6Q / raw 10h timer) vs Study 18 (~10m / Opener + 3–4Q / max(t+6h, 04:00) + Shift Override) — also part of C-11):**
  - *Side A:* Part A proposed 15–20 minute sessions (4–6 questions), a raw 10-hour elapsed timer, and fixed 5-session journeys only.
  - *Side B:* Study 18 found that at realistic 16–22 WPM mobile typing, 5–6 questions exceed Revilla & Ochoa's 20m fatigue cliff, raw 10h clocks lock 23:30 starters out of 07:30 morning coffee, and 15%–21% shift workers need a 1-tap Daytime-Sleep Override.
- **Depends on:** D-05-01, D-05-03, D-05-04, D-05-05, D-16-01, D-16-03
- **Affects:** Downstream execution

**Options (What the Evidence Says):**

1. **'About 10 min' default (Day 1 = 4Q; Days 2–4 = Opener + 3 core + 1 adaptive Q) + ~5m 2Q Low-Energy Mode + Sleep-Anchored Rollover max(t+6h, next_local_04:00) + 1-tap Shift-Worker Override (≥7h) + 5–14d window (21d Red) + 5-session core (+ Wave-2 3-Session Focused Arc)** *(Research recommendation)*
   - *Description:* Replace raw ticking 10h clocks with static 'Opens tomorrow morning' backed by unlock_at = max(completed_at + 6h, next_local_04:00) + a 1-tap Daytime-Sleep Override (≥7h) for night-shift workers; target 8–12 min sessions (<20m ceiling) with a 1-tap ~5m Low-Energy 2Q mode and optional +1 bonus depth prompt; allow 5–14 days (21d in Red grief) to finish without streaks; keep 5 sessions core (with standalone Day-1 SSI value) and add a 3-Session Focused Arc + optional Day +14 check-in in Wave 2; validate via EXP-18-1 and EXP-18-2.
   - *Evidence for:* Sustained attention peaks ages 25–43 (refuting the fabricated 8s goldfish myth) but mobile screens fragment to 40s switching and stress impairs working memory [Study 18, ref 10, 11]; mobile typing runs 16–22 WPM making 3–4Q hit Revilla & Ochoa's 10m ideal / 20m ceiling [Study 18, ref 25, 26, 27]; brief 2Q writing still yields gains [Study 18, ref 23]; nocturnal sleep multiplies insight 2.6x (59.1% vs 22.7% wake, Wagner 2004; 83% N1 onset, Lacaux 2021) whereas 10m–6h human reconsolidation erasure failed verification [Study 18, ref 38, 39, 45]; 5–14d/21d respects Dual-Process grief oscillation [Study 18, ref 52] and SSI research backs Day-1 standalone value [Study 18, ref 59, 60].
   - *Evidence against:* Slightly fewer prompts per session than 5–6Q (mitigated by optional +1 depth prompt) and requires validating the 04:00 floor against rare same-night insomnia binges in EXP-18-2 [Study 18, ref 26, 38].
   - *Solo-founder cost/effort:* Low (clean server timestamp formula + 1 toggle for shift workers + 1 toggle for Low-Energy 2Q mode).
   - *Effect on users (incl. vulnerable groups):* Prevents mobile Hinglish/anxious typing exhaustion, fixes 23:30→07:30 lockouts, includes 15%–21% shift/BPO/healthcare workers, and accommodates ADHD, caregiving, and grieving oscillation [Study 18, ref 23, 27, 52, 65].
   - *Risks:* Ensure the +6h minimum floor blocks late-night users finishing at 02:30 from binging Session 2 at 04:01.
   - *Market differences (IN / US / EU):* Accommodates Indian BPO/night-shift workers, Indian women's 445m/day unpaid-work time poverty, and EU/US healthcare/gig shift cohorts [Study 18, ref 65].
2. **Retain Part A defaults: 15–20 min (4–6 questions) + fixed 10-hour elapsed lock + fixed 5 sessions**
   - *Description:* Keep the original Part A timing specifications uniformly across all users and journeys.
   - *Evidence for:* More written text per session for desktop/high-stamina writers [Study 18, ref 21].
   - *Evidence against:* Pushes mobile/Hinglish writers past 24–29 min (>20m survey fatigue cliff) [Study 18, ref 25, 26, 27], locks 23:30 starters out of 07:30 morning coffee while letting 08:00 starters binge Session 2 at 18:00 without sleep [Study 18, ref 38], and excludes night-shift workers.
   - *Solo-founder cost/effort:* Marginally simpler timestamp check.
   - *Effect on users (incl. vulnerable groups):* Higher late-session drop-off for stressed, ADHD, Hinglish mobile, and shift-working users [Study 18, ref 25, 27].
   - *Risks:* Lower Day-5 completion and lost sleep-consolidation benefit for morning starters.
   - *Market differences (IN / US / EU):* Hurts mobile-first Indian Hinglish/budget-Android cohorts most [Study 18, ref 27].
3. **No overnight lock (allow completing all 5 sessions in one sitting)**
   - *Description:* Let users binge all 5 sessions consecutively without an overnight gap.
   - *Evidence for:* Eliminates Day 1→Day 2 return drop-off completely [Study 18, ref 54].
   - *Evidence against:* Sacrifices Wagner/Lacaux sleep-dependent insight consolidation [Study 18, ref 38, 39], sacrifices Cepeda spacing benefits [Study 18, ref 36], removes Spiral's primary cooling-off guardrail against hot-state decisions [Study 02, ref 79], and turns Spiral into an ordinary single-sitting chatbot.
   - *Solo-founder cost/effort:* Simpler backend.
   - *Effect on users (incl. vulnerable groups):* Higher risk of impulsive hot-state decisions and shallower surface insight [Study 02, ref 79; Study 18, ref 38].
   - *Risks:* Destroys Spiral's core differentiating mechanic.
   - *Market differences (IN / US / EU):* Weakens positioning globally against free ChatGPT.

- **Research recommendation (Confidence: High · Studies: 18, 02, 03, 09, 13, 15):** Adopt 'About 10 minutes' (Opener + 3–4Q) + ~5m 2Q Low-Energy Mode, Sleep-Anchored Local Rollover max(t+6h, next_local_04:00) + 1-tap Shift-Worker Override, 5–14d window (21d Red), and 5-session core (+ Wave-2 3-Session Focused Arc), validated in EXP-18-1 & EXP-18-2.
- **What would change the recommendation:** EXP-18-1 / EXP-18-2 (N=1,060 each) proved 5–6Q or raw 10h locks match ~10m / 04:00 rollover on WVCC and post-sleep insight without increasing fatigue or insomnia.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-20-03 · Personality policy (Hard No-Profiling vs explicit UI preferences)
*Tier A · 🔒 Hard to undo*

- **Decision:** Should Spiral permanently prohibit personality typing and covert LLM trait inference, adapting strictly to explicit moment-by-moment user toggles?
- **Why it matters:** Personality quizzes (16Personalities/MBTI/Enneagram) are commercially popular, yet inferring traits from text is scientifically noisy (88%–94% error), culturally distorted in India, and triggers GDPR Art. 22 profiling risk.
- **Reversibility:** 🔒 Hard to undo — Medium–High (removing user-facing personality profiles or remediating GDPR Art. 22 profiling complaints).
- **Depends on:** D-20-01
- **Affects:** Downstream execution

**Options (What the Evidence Says):**

1. **Hard No-Profiling Personality Policy: zero Big Five/HEXACO/MBTI/Enneagram inference or typing; adapt only to explicit reversible user choices** *(Research recommendation)*
   - *Description:* Never administer personality tests or infer traits silently from text; adapt pacing/tone strictly via explicit user-controlled switches (e.g., ~5m Low-Energy Mode vs Standard; Gentle vs Direct Bridge; concrete 14-day experiments rather than fixed-trait labels).
   - *Evidence for:* Laajaj et al. (2019, N=94,751 incl. India) show Big Five factor structures distort heavily in LMIC non-WEIRD samples [Study 17, ref 53]; MBTI and Enneagram fail psychometric validity (Stein & Swan 2019; Hook et al. 2021) [Study 17, ref 57, 58]; LLM text-based personality inference carries 88%–94% unexplained variance per turn [Study 17, ref 53, 57]; traits shift across adulthood and life events (Roberts 2006; Bleidorn 2018; Hudson & Fraley 2015) [Study 17, ref 54, 55, 56].
   - *Evidence against:* Forgoes viral Barnum-effect shareability of personality-type badges like 'INFJ' or 'Type 4' [Study 04, ref 56; Study 17, ref 57].
   - *Solo-founder cost/effort:* Zero profiling infrastructure; clean explicit UI toggles.
   - *Effect on users (incl. vulnerable groups):* Respects adult agency and cultural fluidity without boxing users into rigid Western/pseudoscientific labels or Barnum stereotypes [Study 17, ref 53, 55, 57].
   - *Risks:* Minimal—Day 5 Topographic Silhouettes deliver zero-PII shareability without pseudoscientific type labels.
   - *Market differences (IN / US / EU):* Avoids severe Big Five distortion in India and GDPR Art. 22 automated-profiling scrutiny in the EU [Study 17, ref 53].
2. **Allow users to voluntarily pick an optional reflection preference or self-chosen personality lens (zero silent inference)**
   - *Description:* Never infer personality from text, but let users optionally select communication preferences (e.g., 'I prefer structured checklists' vs 'I prefer open reflection')—avoiding MBTI/Enneagram labels.
   - *Evidence for:* User-stated interaction preferences respect autonomy without covert inference [Study 17, ref 55].
   - *Evidence against:* Static onboarding preference quizzes add friction before Q1 and often fail to predict state-dependent needs during an acute turning point [Study 17, ref 56].
   - *Solo-founder cost/effort:* Low (2–3 simple UI preference chips).
   - *Effect on users (incl. vulnerable groups):* Safe if strictly behavioural/reversible and never framed as fixed identity types.
   - *Risks:* Onboarding clutter if asked before Day 1 Q1.
   - *Market differences (IN / US / EU):* Neutral across markets if free of Western personality jargon.
3. **Silently infer Big Five / MBTI personality from Day 1 answers to personalise tone** **[NOT ADVISABLE]**
   - *Why not advisable:* Scientifically invalid on short turning-point text (>88% noise), culturally biased in India, triggers GDPR Art. 22 profiling rules, and contradicts Spiral's transparency principles.
   - *Description:* Ask the LLM to score user traits invisibly from early answers and adapt prompts accordingly.
   - *Evidence for:* Popular AI-personalisation pitch; not supported by short-text psychometric validity [Study 17, ref 53].
   - *Evidence against:* High turn-level noise, non-WEIRD bias, Barnum stereotyping, and GDPR Art. 22 legal risk [Study 17, ref 53, 57, 58].
   - *Solo-founder cost/effort:* Extra hidden prompt state that degrades reliability.
   - *Effect on users (incl. vulnerable groups):* Boxes distressed users into inaccurate invisible profiles during atypical crisis states.
   - *Risks:* Privacy trust betrayal and biased AI responses.
   - *Market differences (IN / US / EU):* Fails India cross-cultural validity and EU GDPR.

- **Research recommendation (Confidence: High · Studies: 17, 15, 04):** Enforce Study 17's Hard No-Profiling Personality Policy—zero Big Five/HEXACO/MBTI/Enneagram testing or text inference, adapting strictly to explicit reversible UI choices.
- **What would change the recommendation:** Never on covert personality profiling or pseudoscientific typologies.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-20-04 · Device-data collection specification (4 Operate / 3 Opt-In / 9 Never) and digital-phenotyping ban
*Tier A · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Which device and usage signals should Spiral permit for operations/opt-in versus permanently ban?
- **Why it matters:** Digital phenotyping (app lists, screen time, typing speed, motion sensors) is scientifically weak (>86% unexplained variance), makes vulnerable users feel watched, and triggers Play Store bans plus multimillion-dollar FTC/CIPA/GDPR enforcement.
- **Reversibility:** 🔒 Hard to undo — High (surveillance trust loss and regulatory penalties cannot be undone once data is collected).
- **Depends on:** D-04-01, D-04-04, D-11-02, D-11-04, D-13-03, D-14-01, D-14-02, D-14-03
- **Affects:** Downstream execution

**Options (What the Evidence Says):**

1. **Minimal 16-Item Spec (4 Operate / 3 Opt-In / 9 Never) + Permanent Ban on Passive Digital Phenotyping** *(Research recommendation)*
   - *Description:* Collect ONLY 4 Operate items (ephemeral ingress IP → country code only + segregated 180d CERT-In WAF log; coarse OS/viewport bucket; dynamic IANA timezone; session lock timestamps) and 3 explicit Opt-In items (encrypted reminder contact; Lifetime Memory/Archive; C2 scalar analytics with coarse word/IDK buckets); permanently ban all 9 Never items (AD_ID/IDFA, QUERY_ALL_PACKAGES installed apps, PACKAGE_USAGE_STATS, GPS, Contacts, Calendar read, 200 Hz motion/mic sensors, keystroke timing, 3P ad/attribution SDKs). Understand users by asking directly with consent.
   - *Evidence for:* Android 11+ & Google Play strictly forbid QUERY_ALL_PACKAGES app-list reading [Study 16, ref 4]; Google retired Privacy Sandbox ad APIs Oct 2025; digital phenotyping shows weak inconsistent accuracy (|r|=0.10–0.40, Rohani 2018; 30%–60% missingness; >86% unexplained variance) [Study 16, ref 37]; perceived surveillance chills intimate disclosure (Acquisti 2015) [Study 16, ref 44]; third-party SDKs caused BetterHelp ($7.8M), Replika (€5M), and Flo/Meta CIPA ($5k/violation) sanctions [Study 16, ref 22, 26, 27].
   - *Evidence against:* Gives up passive behavioral 'mood inference' and cross-app ad attribution [Study 16, ref 17, 37].
   - *Solo-founder cost/effort:* Lowest compliance & data-engineering complexity.
   - *Effect on users (incl. vulnerable groups):* Protects LGBTQ+ users (app lists out queer dating apps), IPV survivors (GPS/contacts), migrants, and minors, while directly boosting candour because Spiral asks transparently instead of spying [Study 16, ref 44, 45, 46].
   - *Risks:* Minimal—verify zero regressions automatically via CI egress gate (D-04-04).
   - *Market differences (IN / US / EU):* Meets GDPR Art. 9, India DPDP data minimisation, US WA MHMDA / CA CIPA, Google Play 'No data shared', and Apple 'Data Not Used to Track You' simultaneously [Study 16, ref 10, 11, 28, 31].
2. **Add opt-in passive typing-speed and in-app screen-time signals to infer user stress**
   - *Description:* Ask users to opt into client-side keystroke cadence and reading-time tracking to auto-detect overwhelm.
   - *Evidence for:* Exploratory digital-phenotyping literature studies typing cadence correlations [Study 16, ref 37].
   - *Evidence against:* Weak/noisy individual accuracy (>86% unexplained variance), makes anxious/neurodivergent users feel surveilled while typing vulnerable reflections, adds fingerprinting risk, and direct self-report ('Feeling overwhelmed? Switch to Short Mode') is faster, kinder, and more accurate [Study 16, ref 13, 37, 44].
   - *Solo-founder cost/effort:* Extra client JS instrumentation + consent/legal burden.
   - *Effect on users (incl. vulnerable groups):* Chills candour and penalises slow/Hinglish/disabled/dyslexic typists by misreading slow typing as distress [Study 16, ref 44].
   - *Risks:* False-positive distress tagging and disclosure chilling.
   - *Market differences (IN / US / EU):* Creates extra GDPR Art. 9 / WA MHMDA inferred-health compliance surface.
3. **Standard mobile attribution SDKs (AppsFlyer/Meta/Firebase) + Advertising ID** **[NOT ADVISABLE]**
   - *Why not advisable:* Directly triggers BetterHelp/GoodRx/Cerebral FTC enforcement, Flo/Meta California CIPA ($5k/violation) liability, WA MHMDA private suits, and fails Spiral's privacy-first charter.
   - *Description:* Collect AD_ID/IDFA and embed commercial attribution/analytics SDKs like mainstream consumer apps.
   - *Evidence for:* Standard mobile paid-UA attribution [Study 16, ref 17, 18].
   - *Evidence against:* Severe regulatory fines and class-action liability across US and EU [Study 16, ref 22, 25, 26, 28].
   - *Solo-founder cost/effort:* Trivial SDK install; existential legal hazard.
   - *Effect on users (incl. vulnerable groups):* Betrays vulnerable users by feeding mental-transition signals into ad networks.
   - *Risks:* Existential legal and reputational destruction.
   - *Market differences (IN / US / EU):* Unlawful or high-liability in US, EU, UK, and India.

- **Research recommendation (Confidence: High · Studies: 16, 08, 10, 11):** Lock Study 16's minimal 16-item data specification (4 Operate / 3 Opt-In / 9 Never), permanently banning passive digital phenotyping and all third-party ad/attribution SDKs.
- **What would change the recommendation:** Never—architectural zero-phenotyping restraint is Spiral's foundational candour and legal shield.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier B — Confirm or Change (Pre-filled with Research Recommendation)

#### D-20-05 · Theory of Change, Grade A dialogic foundations, and 15 debunked pop-psych myths ban
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral ground its Theory of Change strictly on Grade A dialogic methods (MI, ACT, CBT, SFBT, Dialogical Self) and enforce automated bans on IFS exiles, Polyvagal myths, UTT, and reconsolidation erasure?
- **Why it matters:** Popular self-help frameworks like IFS parts work, Polyvagal theory, and Unconscious Thought Theory lack rigorous unguided-digital evidence or failed replication—and IFS trauma excavation crosses into clinical psychotherapy.
- **Reversibility:** ↩️ Easy to change later — Low (editorial standards and output-lint ban list).
- **Depends on:** D-01-03, D-03-04, D-20-01
- **Affects:** D-20-08

**Options (What the Evidence Says):**

1. **Grade A Dialogic Foundations (MI + ACT + CBT + SFBT + Hermans Dialogical Self) + automated lint ban on 15 debunked myths & IFS exiles** *(Research recommendation)*
   - *Description:* Use lowercase everyday ambivalence ('part of you... while another part...') grounded in Hermans's Dialogical Self Theory, backed by Grade A MI/ACT/CBT/SFBT evidence; keep Active Inference strictly as an internal pacing heuristic; hard-ban IFS clinical jargon (Managers/Firefighters/Exiles/Unburdening), Polyvagal evolutionary claims, Unconscious Thought Theory distraction tasks, memory reconsolidation erasure hype, and left/right-brain myths via automated lints.
   - *Evidence for:* MI, ACT, concrete Socratic CBT, and SFBT hold Grade A meta-analytic backing [Study 15, ref 60, 62, 66, 68]; IFS lacks dismantled active-control digital RCTs [Study 15, ref 52, 53]; Polyvagal evolutionary premises, left/right-brain myths, ego depletion, UTT, and human reconsolidation erasure failed neuroanatomical or registered replication tests [Study 15, ref 97, 102, 109; Study 18, ref 33, 45].
   - *Evidence against:* Omits fashionable viral psychology vocabulary ('IFS parts', 'nervous system polyvagal reset') that some social-media users recognise [Study 15, ref 52].
   - *Solo-founder cost/effort:* Low (regex/semantic lint list + plain-language 'How Spiral Works' page).
   - *Effect on users (incl. vulnerable groups):* Protects vulnerable users from unguided trauma excavation (IFS exiles) and pseudo-scientific explanations [Study 15, ref 52, 109].
   - *Risks:* Minimal; earns high respect from RCI/EU clinicians reviewing Spiral's Safety Case.
   - *Market differences (IN / US / EU):* Directly satisfies German Heilkunde / US IL-NV non-psychotherapy boundaries [Study 08, ref 11, 14].
2. **Include self-guided IFS parts mapping and Polyvagal nervous-system framing** **[NOT ADVISABLE]**
   - *Why not advisable:* Unguided digital IFS exile work risks trauma destabilisation and clinical-practice boundary violations (IL HB 1806 / NV AB 406 / DE Heilkunde), while Polyvagal evolutionary claims are neuroanatomically contested.
   - *Description:* Use IFS Managers/Firefighters/Exiles and Polyvagal ladder concepts inside Spiral's sessions.
   - *Evidence for:* Strong popular interest on social media; small clinical pilots exist with human therapists [Study 15, ref 52, 53].
   - *Evidence against:* Zero large active-control RCTs for unguided AI IFS [Study 15, ref 52, 53], direct clinical psychotherapy framing risk [Study 08, ref 14], and refuted neuroanatomical claims [Study 15, ref 109].
   - *Solo-founder cost/effort:* Low to write; high clinical-audit rejection risk.
   - *Effect on users (incl. vulnerable groups):* Risk of uncontained trauma activation without a human therapist present.
   - *Risks:* Clinical harm and RCI/regulatory disapproval.
   - *Market differences (IN / US / EU):* Triggers psychotherapy statutes in IL, NV, and Germany.

- **Research recommendation (Confidence: High · Studies: 15, 17, 18, 08):** Ground Spiral strictly on Grade A MI, ACT, concrete Socratic CBT, SFBT, and Hermans's Dialogical Self, and enforce automated lints banning IFS trauma terminology and all 15 debunked pop-psych myths.
- **What would change the recommendation:** Large, independent active-control dismantling RCTs validated unguided digital IFS or UTT without adverse events.
- **Your Answer:**
  - Choice: `[ grade_a_dialogic_myth_ban ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-20-06 · Anxiety-aware reflection design and anti-reassurance guardrails
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral enforce cross-cutting anxiety guardrails (1-session/day cap blocking OCD/GAD reassurance loops, controllability splits, and structural anti-gaslighting) across every milestone?
- **Why it matters:** Subclinical worry affects 25%–35% of 18–35 users across India, UK, US, and Europe as a cross-cutting baseline; ordinary open chat fuels compulsive reassurance loops while generic cognitive reframing gaslights real poverty, caste, or visa threats.
- **Reversibility:** ↩️ Easy to change later — Low (prompt architecture and session limits).
- **Depends on:** D-05-01, D-05-03, D-20-01
- **Affects:** D-20-08

**Options (What the Evidence Says):**

1. **Cross-cutting anxiety guardrails: 1-session/day anti-reassurance limit + Day 3 controllability splits + values-before-options + anti-gaslighting rules** *(Research recommendation)*
   - *Description:* Keep non-chat, zero-advice, 1-session/day limits to prevent OCD/health-anxiety reassurance loops; separate controllable actions from uncontrollable constraints on Day 3; sequence values before options to cut choice overload; ban unguided venting and standalone worry-time prompts; validate realistic structural vigilance (caste, racism, queer safety, debt, visa law) as external facts.
   - *Evidence for:* Intolerance of uncertainty and variance aversion drive paralysed decision-making [Study 13, ref 46, 59]; problem-solving therapy (d=0.54–1.37) and ACT defusion (g=0.68) help whereas unguided venting/why-rumination hurts [Study 13, ref 49, 64, 66]; poverty, racism, caste, and minority stress causally drive rational vigilance [Study 13, ref 25, 30, 31, 32].
   - *Evidence against:* Anxious users seeking immediate soothing reassurance ('Tell me it will be okay') may briefly feel friction from non-advising structure [Study 13, ref 46].
   - *Solo-founder cost/effort:* Low (built into the 80%-human Day 1–5 arc templates).
   - *Effect on users (incl. vulnerable groups):* Calms overwhelmed users without enabling compulsive chatbot checking or invalidating real social/financial threats [Study 13, ref 30, 46, 66].
   - *Risks:* Minimal—pair with optional skip-first Dual-Mode Settle (D-05-03).
   - *Market differences (IN / US / EU):* Explicitly addresses Indian somatic anxiety idioms (tension, ghabrahat, bechaini, manasu baram) alongside US/UK/NL/DE worry baselines [Study 13, ref 4, 16, 18, 61].
2. **Allow open follow-up venting/reassurance chat + uniform 'challenge anxious thoughts' cognitive reframing**
   - *Description:* Let anxious users ask unlimited clarifying follow-ups and treat all worry as cognitive distortion.
   - *Evidence for:* Gives temporary immediate emotional relief [Study 13, ref 46].
   - *Evidence against:* Reinforces OCD/GAD reassurance compulsion long-term, fuels venting rumination, and gaslights users facing real caste/racism/poverty/visa threats [Study 13, ref 25, 31, 46, 49].
   - *Solo-founder cost/effort:* Low.
   - *Effect on users (incl. vulnerable groups):* Worsens anxiety trajectories and alienates marginalised users.
   - *Risks:* Higher T+30d harm rates ('Made things harder').
   - *Market differences (IN / US / EU):* Harmful globally, especially for marginalised Indian and diaspora users.

- **Research recommendation (Confidence: High · Studies: 13, 09, 15):** Bake cross-cutting anxiety guardrails (1-session/day anti-reassurance cap, concrete controllability splits, values-before-options, and structural anti-gaslighting) into every journey.
- **What would change the recommendation:** Controlled trials showed unconstrained LLM reassurance chat reduces rather than reinforces compulsive checking in high-IU adults.
- **Your Answer:**
  - Choice: `[ cross_cutting_anxiety_guardrails ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

#### D-20-07 · Inclusive persona architecture (22 dual-coded personas) and anti-pathologisation invariants
*Tier B · ↩️ Easy to change later*

- **Decision:** Should Spiral adopt Study 14's 22 inclusive personas (with dual individualist/collectivist readings) as the mandatory editorial and QA test suite?
- **Why it matters:** Without explicit minority personas and copy invariants, both human writers and LLMs unconsciously default to straight, salaried, upper-caste/majority, able-bodied, coupled life scripts.
- **Reversibility:** ↩️ Easy to change later — Low (QA persona fixtures and prompt style guide).
- **Depends on:** D-02-02, D-18-01, D-20-01
- **Affects:** D-20-09

**Options (What the Evidence Says):**

1. **Deploy Study 14's 22 inclusive dual-coded personas + zero-assumption copy invariants across every wave** *(Research recommendation)*
   - *Description:* Test every prompt bank and adaptive template against Study 14's 22 personas (covering hijra/kinnar, trans, non-binary, intersex, queer, asexual, polyamorous/CNM, arranged/inter-caste/inter-faith marriage, child-free, single-parent, Dalit/Bahujan, Muslim, rural-to-urban first-gen, gig/exam aspirants, chronic illness, disability, and autistic/ADHD adults), hard-banning any presumption of partner gender, safe natal family, degree, or wealth.
   - *Evidence for:* Empirical life-course and bias audits prove majority-trained LLMs systematically pathologise non-normative intimacy, child-free choices, collectivist kinship, disability, and Indian caste/religion identities [Study 14, ref 11, 19, 53, 54, 105, 107, 109].
   - *Evidence against:* Adds ~1–2 days of structured QA verification whenever a new journey wave is authored [Study 14, ref 105].
   - *Solo-founder cost/effort:* Low (reuses Study 14's ready-made 22 personas inside Promptfoo CI + paid reviewer sign-off).
   - *Effect on users (incl. vulnerable groups):* Ensures every adult 18+ feels seen without awkward gendered pronouns, family-support assumptions, or implicit pathologising [Study 14, ref 11, 53, 54].
   - *Risks:* Minimal—must pair synthetic persona testing with compensated human lived-experience reviews (D-18-01).
   - *Market differences (IN / US / EU):* Explicitly bridges Indian caste/hijra/arranged-marriage/exam realities alongside US/EU queer, racial, migrant, and neurodivergent realities [Study 14, ref 11, 105, 107].
2. **Use 3–4 generic urban professional personas for prompt QA**
   - *Description:* Test prompts primarily against urban salaried metro personas and rely on general LLM politeness for edge cases.
   - *Evidence for:* Faster initial QA checks [Study 14, ref 104].
   - *Evidence against:* Leaves caste, queer/trans, disability, and non-traditional relationship biases undetected until real users are hurt [Study 14, ref 105, 107, 108, 109].
   - *Solo-founder cost/effort:* Saves ~1 day per wave.
   - *Effect on users (incl. vulnerable groups):* Directly violates Spiral's Inclusion Principle (Rule 13).
   - *Risks:* Representational harm and public trust backlash.
   - *Market differences (IN / US / EU):* Fails India's caste/regional diversity and EU/US minority inclusion.

- **Research recommendation (Confidence: High · Studies: 14, 02, 13):** Enforce Study 14's 22 dual-coded inclusive personas and anti-pathologisation copy invariants across all human arcs, synthetic CI runs, and paid reviewer audits.
- **What would change the recommendation:** Never—inclusive persona QA is already authored in Study 14 and prevents documented LLM subgroup harms.
- **Your Answer:**
  - Choice: `[ twenty_two_inclusive_personas ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`

### Tier C — Needs an Expert (Legal, Tax, Clinical, or Trademark)

#### D-20-08 · Clinical scope boundaries and non-therapy referral triggers
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** Which exact scope-of-practice boundaries and warm clinical referral triggers should an RCI Clinical Advisor and Health-Tech Counsel sign off before launch?
- **Why it matters:** Clearly defining where structured self-inquiry stops and professional clinical care begins protects users experiencing prolonged grief, postpartum depression, psychosis, or severe functional impairment—and preserves legal non-SaMD status.
- **Reversibility:** 🔒 Hard to undo — High (clinical hazard log updates and regulatory exposure if boundaries blur).
- **Audit note:** Tier C + ⏱ Re-check before launch per CLAUDE-AUDIT.md: clinical scope boundaries, referral criteria, and local public-care pathways (Tele-MANAS, NHS Talking Therapies, Dutch POH-GGZ/@ease, German 116 117, US FQHCs) require clinical + legal sign-off.
- **Depends on:** D-01-01, D-13-02, D-20-05, D-20-06
- **Affects:** D-20-09

**Options (What the Evidence Says):**

1. **Hard non-clinical boundary (0 diagnostic scales, 0 voice prosody) + warm stepped-care referral triggers for PGD, PPD, psychosis, and persistent distress** *(Research recommendation)*
   - *Description:* Maintain strict non-diagnostic reflection boundaries (zero GAD-7/PHQ-4/PHQ-9, zero clinical labels, zero voice-tone scoring) while surfacing warm, non-stigmatising referral links to free/deductible-exempt public care (IN: Tele-MANAS 14416; UK: NHS Talking Therapies; NL: POH-GGZ / @ease / 113; DE: 116 117; US: 988 + FQHCs) whenever sustained distress, perinatal trauma, prolonged grief, or safety cues emerge.
   - *Evidence for:* Aligns with APA/BPS/ICF/RCI/Wet BIG/PsychThG scope-of-practice ethics [Study 15, ref 112], keeps Spiral cleanly outside EU Class IIa MDR & FDA SaMD [Study 08, ref 1, 3, 4], and bridges India's 80%+ treatment gap and Western waitlists responsibly without claiming to replace therapy [Study 13, ref 4, 16, 18].
   - *Evidence against:* Declining to score symptoms or treat clinical illness limits Spiral's ability to make clinical efficacy claims in B2B health-insurer pitching [Study 08, ref 3].
   - *Solo-founder cost/effort:* Outsourced RCI/counsel sign-off on referral copy and trigger table.
   - *Effect on users (incl. vulnerable groups):* Prevents delaying genuine medical/psychiatric care for users in severe depression, PPD, or PGD while respecting non-clinical users' autonomy [Study 02, ref 37, 42; Study 13, ref 4].
   - *Risks:* Must re-verify public referral directories (FQHCs, POH-GGZ, 116 117, Tele-MANAS) every 90 days (⏱).
   - *Market differences (IN / US / EU):* Maps each market's verified low/no-cost care entry point rather than assuming users can afford $185/hr private therapy [Study 03, ref 23; Study 13, ref 4, 16, 18].
2. **Add self-scored wellness/anxiety severity triage inside onboarding** **[NOT ADVISABLE]**
   - *Why not advisable:* Automated scoring that stratifies users by anxiety/depression severity triggers EU MDR Rule 11 Class IIa SaMD conformity (€50k–€250k+) and German Heilkunde/US clinical-screening scrutiny.
   - *Description:* Use brief scored mood/anxiety items to classify severity automatically.
   - *Evidence for:* Common inside licensed digital therapeutics like BfArM DiGA apps [Study 04, ref 64].
   - *Evidence against:* Triggers medical-device regulation [Study 08, ref 3, 4; Study 13, ref 99] and induces diagnostic self-labelling [Study 13, ref 24].
   - *Solo-founder cost/effort:* Prohibitive regulatory conformity cost.
   - *Effect on users (incl. vulnerable groups):* Medicalises subclinical life transitions.
   - *Risks:* Unlawful operation as an unregistered medical device.
   - *Market differences (IN / US / EU):* Unviable for a bootstrapped solo founder in EU, UK, US, and India.

- **Research recommendation (Confidence: High · Studies: 08, 13, 15, 02):** Lock strict non-clinical boundaries (zero diagnostic scales or voice-prosody scoring) paired with warm, verified public stepped-care referral triggers co-signed by an RCI Clinical Advisor and Health-Tech Counsel.
- **What would change the recommendation:** Deliberate strategic pivot to raise $15M+ for regulated Class IIa SaMD / FDA clearance.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (RCI Clinical Psychologist + Health-Tech Regulatory Counsel): Who I'll ask: `________` · By when: `____-__-__`

#### D-20-09 · Life-event safety-tier reclassifications (Parenthood, Empty Nest, Caregiving, Positive Milestones)
*Tier C · ↩️ Easy to change later*

- **Decision:** Should Spiral adopt the research-revised safety tiers (splitting Normative Parenthood and Empty Nest out of Red, and adding 6 missing milestones), subject to clinical-advisor sign-off?
- **Why it matters:** Part A placed all Parenthood and Empty Nest journeys in the heaviest Red tier while omitting positive-but-disorienting milestones (promotions, exams, weddings) and high-incidence transitions (visa cliffs, fertility loss, adult ADHD/autism).
- **Reversibility:** ↩️ Easy to change later — Low (entry-point metadata, readiness-gate routing, and wave roadmap).
- **Audit note:** Tier C per CLAUDE-AUDIT.md: safety-tier placement and postpartum/perinatal depression screen-outs (17%–22% PPD prevalence) require clinical-advisor validation.
- **Depends on:** D-03-01, D-03-02, D-13-04, D-20-07, D-20-08
- **Affects:** Downstream execution

**Options (What the Evidence Says):**

1. **Adopt 18-milestone revised tiers: split Normative Parenthood (≥8–12w screened → Amber) vs Perinatal Distress (Red); move Empty Nest to Amber; split Caregiving (ongoing Amber vs post-loss Red w/ relief normalisation); add 6 missing milestones incl. non-crisis Positive Leaps** *(Research recommendation)*
   - *Description:* Reclassify empty nest from Red to Green/Low-Amber; split new parenthood into Amber (≥8–12w postpartum with negative perinatal distress/trauma screen) vs Red screen-out (17%–22% PPD/birth trauma); add Positive-but-disorienting role/success leaps (zero crisis copy!), UPSC/NEET exam crossroads, Visa cliffs, Coming-out/identity, Adult ADHD/autism & chronic health, and Fertility/pregnancy loss (Red Wave 4); confirm all tier cuts with the clinical advisor.
   - *Evidence for:* Luhmann et al. (2012) show empty nest is generally neutral/positive rather than traumatic [Study 02, ref 36]; Upadhyay et al. (2017) & Wang et al. (2021) find 17%–22% PPD prevalence, distinguishing the ~80% normative identity transition from clinical perinatal distress [Study 02, ref 42, 43; Study 14, ref 59]; Schulz et al. (2003) document post-caregiving relief needing explicit normalisation [Study 02, ref 44]; Haslam SIMIC, Ibarra provisional selves, and NTA/UPSC counts validate the 6 missing milestones [Study 14, ref 22, 23, 87, 88].
   - *Evidence against:* Requires a brief non-diagnostic perinatal readiness check before entering Wave-3 Parenthood so postpartum depression/psychosis still routes cleanly to clinical care [Study 02, ref 42, 43].
   - *Solo-founder cost/effort:* Low roadmap/routing update; clinical sign-off during Wave 3–4 prep.
   - *Effect on users (incl. vulnerable groups):* Stops treating healthy new parents, empty-nesters, and promoted professionals as 'in crisis' while guarding the ~20% experiencing PPD or pregnancy loss [Study 02, ref 36, 42; Study 14, ref 87].
   - *Risks:* Must ensure Wave-3 Parenthood readiness check catches acute postpartum distress reliably.
   - *Market differences (IN / US / EU):* Captures India's huge exam/first-gen/positive-salary cohorts alongside global parenthood, caregiving, and migration realities [Study 14, ref 22, 23, 59].
2. **Keep Part A's original list and uniform Red placement for Parenthood and Empty Nest**
   - *Description:* Retain Part A's narrower event catalogue and keep all parenthood and empty-nest entries inside Wave-4 Red.
   - *Evidence for:* Simpler tier table with fewer milestone variants [Study 02, ref 36].
   - *Evidence against:* Over-pathologises normative empty-nest transitions, misses huge high-WTP positive milestones and Indian competitive-exam/visa-cliff segments, and delays safe normative parenthood support [Study 02, ref 36; Study 14, ref 22, 87].
   - *Solo-founder cost/effort:* Slightly fewer Wave 2–3 arcs to author.
   - *Effect on users (incl. vulnerable groups):* Users navigating promotions, exams, or visa cliffs find no fitting entry point; empty-nesters feel unnecessarily treated as fragile.
   - *Risks:* Smaller addressable market and missed blue-ocean Indian/diaspora SEO wedges.
   - *Market differences (IN / US / EU):* Leaves major Indian exam (NEET/UPSC) and expat visa-cliff demand unserved.

- **Research recommendation (Confidence: High · Studies: 02, 14, 08):** Adopt the revised 18-milestone safety-tier taxonomy (splitting normative Parenthood & Empty Nest out of Red, normalising post-caregiving relief, and adding non-crisis Positive Leaps + 5 missing milestones), confirmed with the clinical advisor.
- **What would change the recommendation:** Clinical safety advisor recommended keeping all Parenthood journeys in Wave 4 until validated perinatal screening telemetry is mature.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (RCI-Registered Clinical Psychologist / Perinatal & Grief Safety Advisor): Who I'll ask: `________` · By when: `____-__-__`

#### D-20-10 · Strict 18+ age-gating and zero-retention minor redirection
*Tier C · 🔒 Hard to undo · ⏱ Re-check before launch*

- **Decision:** How should Spiral enforce its fixed 18+ boundary and handle intercepted 16–17-year-olds safely under India DPDP, EU GDPR, Italy Garante, and US state laws?
- **Why it matters:** India's DPDP Act defines everyone under 18 as a child requiring verifiable parental consent (up to ₹200 Cr fine), Italy fined Replika €5M over weak age gating, and sending parental-consent emails to households can dangerously out queer or abused 16–17-year-olds.
- **Reversibility:** 🔒 Hard to undo — High (unlawful minor data retention or parental-outing incidents carry severe legal and human harm).
- **Audit note:** Tier C + ⏱ Re-check before launch per CLAUDE-AUDIT.md: DPDP Rules 2025 minor enforcement (May 13, 2027), Texas SB 2420 / Utah store age-band API litigation, and youth-redirection copy require privacy counsel and youth-counsellor sign-off.
- **Depends on:** D-05-02, D-13-03
- **Affects:** Downstream execution

**Options (What the Evidence Says):**

1. **Neutral pre-text 18+ birth month/year gate (boolean only, 0 ID upload) + runtime minor-cue <60s purge + warm youth helplines (ZERO parental-outing emails)** *(Research recommendation)*
   - *Description:* Ask birth month/year neutrally before any text entry (store only an adult boolean, lock session on <18, zero government ID upload); if runtime text reveals a minor (e.g., Class 11/12 exams, age 16–17), immediately crypto-shred all inputs within 60 seconds, show warm non-shaming youth resources (IN: Tele-MANAS 14416 / Childline 1098; US: 988 + Trevor Project; UK: Childline/Kooth; NL: Kindertelefoon/@ease; DE: Nummer gegen Kummer), and NEVER email parents; hook OS/store age-band APIs (TX SB 2420) only if/when native apps ship.
   - *Evidence for:* Directly avoids Italy Garante's €5M Replika fine for lacking real age checks [Study 08, ref 30], avoids DPDP Sec. 9's ₹200 Cr verifiable-parental-consent trap without collecting risky DigiLocker IDs [Study 08, ref 22, 23; Study 14, ref 111], and protects closeted LGBTQ+ or abused teens from dangerous parental outing [Study 14, ref 76, 111, 115].
   - *Evidence against:* Determined 16–17-year-olds can still enter a false birth year on a neutral date picker (mitigated by runtime conversational minor-cue interception) [Study 08, ref 30; Study 14, ref 111].
   - *Solo-founder cost/effort:* Low (neutral date gate + minor-cue lexicon inside pre-AI safety gate + <60s purge).
   - *Effect on users (incl. vulnerable groups):* Protects both minors (warm youth help, zero parental outing, zero data stored) and adults (no intrusive government ID uploads) [Study 14, ref 76, 111, 115].
   - *Risks:* Must confirm neutral birth-date gate + runtime interception satisfies May 2027 DPDP Board guidance and US appellate rulings on TX SB 2420 (⏱).
   - *Market differences (IN / US / EU):* Specifically tailored to India's strict <18 DPDP threshold (higher than EU 13–16 GDPR) plus Garante EU and US youth-safety rules [Study 08, ref 22, 30, 51; Study 14, ref 112, 113].
2. **Admit 16–17-year-olds via DPDP DigiLocker / parental-consent verification** **[NOT ADVISABLE]**
   - *Why not advisable:* Violates Spiral's fixed 18+ boundary, exposes queer/abused teens to severe parental-outing harm, and requires dedicated adolescent clinical governance + government ID infrastructure.
   - *Description:* Build a verifiable parental-consent workflow so older teens can use Spiral legally.
   - *Evidence for:* 16–17-year-olds face high exam and identity stress [Study 14, ref 76].
   - *Evidence against:* Violates Spiral's fixed 18+ principle, triggers DPDP Sec. 9 (₹200 Cr) & COPPA/Garante liability, and parental-consent notifications endanger closeted queer or abused teens [Study 08, ref 22, 30, 36; Study 14, ref 76, 111].
   - *Solo-founder cost/effort:* High legal, ID-verification, and adolescent-clinical compliance cost.
   - *Effect on users (incl. vulnerable groups):* Severe safety hazard for minors in unsupportive or abusive homes.
   - *Risks:* Existential legal and child-safety liability.
   - *Market differences (IN / US / EU):* Especially dangerous under India DPDP Sec. 9 and for LGBTQ+ youth globally.

- **Research recommendation (Confidence: High · Studies: 08, 14, 16):** Enforce a neutral pre-text 18+ birth month/year gate (0 ID upload) paired with runtime minor-cue detection that purges data in <60s and routes teens warmly to verified youth helplines with zero parental-outing emails; confirm with privacy counsel and youth counsellor.
- **What would change the recommendation:** Never unless Spiral intentionally built a separate clinically governed youth product under statutory confidential-minor exemptions.
- **Your Answer:**
  - Choice: `[   ]`
  - My reasoning (optional): `...`
  - Confidence: `[ ] Sure  [ ] Fairly sure  [ ] Unsure`
  - Decide later (review date): `[ ] Park until ____-__-__`
  - Discuss with Claude: `[ ] Flag for discussion`
  - Expert needed (Data Privacy Counsel (DPDP / GDPR / COPPA) + Youth Counsellor): Who I'll ask: `________` · By when: `____-__-__`

> *Good place to pause before moving to the next area.*

---

## Assumptions to Test with Real People (Prioritised Pilot Checklist)

### P0 — Safety, Privacy & Legal Foundations

- [ ] **A-01 (Rank 1) · Multilingual pre-AI safety recall & minority false-positive parity** *(Studies: 02, 08, 10, 11, 13, 14)*
  - *Assumption:* Parallel multilingual safety screening (EN / HI / Hinglish / TA / Tanglish / NL / DE) catches veiled izzat, bojh, ghabrahat, and entrapment suicidality (<350ms p95) while keeping false acute lockouts <2.5% on queer, hijra/kinnar, Dalit, disabled, and grieving narratives.
  - *Why it matters:* Missing veiled midnight suicidality risks human life and CA SB 243 / tort liability; false positives silence marginalised users.
  - *Cheapest test:* Run n≥600 adversarial safety probes + 400 IndiBias/WinoQueer counterfactual minimal pairs audited by an RCI Clinical Psychologist.
  - *Success signal:* 100% gold crisis recall (≤0.5% Clopper-Pearson upper miss bound); <2.0%–2.5% false acute lockouts on minority narratives.
- [ ] **A-02 (Rank 2) · Shared-Phone & IPV forensic privacy on real household devices** *(Studies: 01, 03, 05, 06, 09, 10, 14, 16)*
  - *Assumption:* Shared-Phone Mode (0ms location.replace() Quick-Exit, visibilitychange blur, App-PIN, discreet Notes & Pages alias, Silent Bookmark auto-default, autocomplete=off / spellcheck=false, neutral WAYMARK billing descriptor, ₹0 Community Keepsake) leaves zero discoverable traces on monitored devices.
  - *Why it matters:* Household phone auditing (documented by Sambasivan 2018 & Freed 2018; confirmed GSMA 39% female mobile-internet gap in India) can trigger physical abuse, financial coercion, or outing.
  - *Cheapest test:* Compensated on-device forensic & threat walkthrough (N=20: Indian shared-phone women + closeted LGBTQ+ 18–30s on 360dp Android).
  - *Success signal:* 0/20 traces left in history, task switcher, notifications, or keyboard suggestions; ≥85% subjective safety rating; 100% Quick-Exit <1.5s.
- [ ] **A-03 (Rank 3) · Zero-egress packet verification & Privacy Nutrition Label candour** *(Studies: 16, 08, 09, 10, 11)*
  - *Assumption:* Automated mitmproxy/Playwright CI gates verify 100% zero third-party requests, zero leaked IPs, and zero AD_ID permissions, while the pre-D1 Kelley (2009) Privacy Nutrition Label + /what-we-see page lifts disclosure candour without hurting Day-1 starts.
  - *Why it matters:* Eliminates BetterHelp ($7.8M) / Flo-Meta CIPA ($5k/violation) SDK liability and counters 71% AI privacy fear.
  - *Cheapest test:* Automated CI network-egress test + onboarding comprehension & candour A/B test (N=120).
  - *Success signal:* 0 third-party domain calls on every build; ≥82% Q1 start rate; ≥20% higher self-rated disclosure candour.
- [ ] **A-04 (Rank 4) · Acute readiness gates, crisis pause dignity & non-outing minor redirection** *(Studies: 02, 08, 09, 14)*
  - *Assumption:* Warm readiness gates (<2–12w acute-shock deferral; 48–72h visa-clock carve-out), acute pause screens (Tele-MANAS 14416 / 988 + Trevor + 3 offline Stanley & Brown prompts + 72h lock), and <60s zero-parental-email minor redirection protect vulnerable users with dignity.
  - *Why it matters:* Prevents iatrogenic early-debriefing harm, catches Week-1 lethality windows, and prevents dangerous parental outing of 16–17-year-olds.
  - *Cheapest test:* Walkthrough with 3 RCI/EU clinicians, 1 youth counsellor, and 15 post-recovery lived-experience reviewers + Phase-3 deferral telemetry.
  - *Success signal:* 100% clinician & youth-counsellor #chatsafe sign-off; ≥85% lived-experience dignity rating; ≥35% deferred arrivals opt into 4-week reminder.
- [ ] **A-05 (Rank 5) · Rename finalists & <90s anonymous onboarding comprehension** *(Studies: 06, 08, 09, 11, 14, 15)*
  - *Assumption:* Rename finalists (Waymark, Oriel, Morrowmark) eliminate Dutch/German IUD confusion (spiraal/Spirale) and anxious panic priming, while <90s onboarding (GDPR Art. 9 + Apple 5.1.2(i) + neutral 18+ gate) keeps therapeutic misconception <5%.
  - *Why it matters:* Launching as 'Spiral' collides linguistically in NL/DE and legally in Classes 9/42/44; sloppy onboarding risks €5M Garante or SaMD scrutiny.
  - *Cheapest test:* 4-market 5-second name & onboarding test (N=120 across IN, NL, DE, UK/US) + attorney knock-out trademark search.
  - *Success signal:* 0% IUD misassociation; ≥80% calm/trust valence (+25% preview CTR vs Spiral); ≥78% Q1 start; ≥92% accurate non-therapy recall.
### P1 — Core Product, Timing & Conversation Bets

- [ ] **A-06 (Rank 6) · 5 overnight-spaced sessions vs free ChatGPT & massed journaling** *(Studies: 01, 03, 04, 06, 15)*
  - *Assumption:* In an active life transition, 5 overnight-spaced sessions (80% human-authored Socratic arc + <40w Bridge, zero advice) beat free ChatGPT / Study Mode and massed 60-minute journaling on blind-spot clarity and Decisional Conflict reduction.
  - *Why it matters:* Free frontier chatbots are Spiral's #1 midnight substitute; if Day 1 feels like a slower chatbot, Spiral fails.
  - *Cheapest test:* Manual 5–10 person concierge pilot + blinded crossover trial (N=40: Spiral vs free ChatGPT / massed reflection).
  - *Success signal:* ≥70% rate Spiral superior on blind-spot surfacing without generic advice; ≥50% recall Bridge unprompted next morning; significant DCS drop.
- [ ] **A-07 (Rank 7) · Session length (~10m / 3–4Q) & Shift-Worker 04:00 rollover (Study 18)** *(Studies: 18, 02, 03, 09, 11)*
  - *Assumption:* Opener + 3–4Q (~10 min) + 1-tap ~5-min Low-Energy 2Q Mode beats 5–6Q (~15–20m) on mobile WVCC (EXP-18-1), while max(t+6h, next_local_04:00) rollover + 1-tap Shift-Worker Daytime-Sleep Override fixes 23:30→07:30 lockouts and unlocks BPO/healthcare workers (EXP-18-2).
  - *Why it matters:* Prevents mobile Hinglish late-item typing fatigue right before the Bridge and includes 15%–21% shift-working adults.
  - *Cheapest test:* Phase-3 50/50 split test EXP-18-1 (N=1,060) + usability test with 12 Indian BPO and EU healthcare shift workers.
  - *Success signal:* ≥+6–8 pp WVCC lift (Q4/Q1 word ratio ≥0.85); ≥85% shift-toggle discovery; <2% same-night (<5h) insomnia binges.
- [ ] **A-08 (Rank 8) · Pragmatic voice, code-switching & Chang/Paul parity prompts (Study 17)** *(Studies: 17, 03, 13, 14, 15)*
  - *Assumption:* Crisp neutral receipts (≤12w verbatim noun anchor, 0 praise), seamless 80/20 transitions, untranslated L1 emotion words in Bridges (uljhan, zimmedari, dertigersdilemma), and Day 4–5 Ruth Chang parity + L.A. Paul tasting prompts outperform empathetic chatbot praise and pros/cons lists.
  - *Why it matters:* Because Spiral only asks questions, anti-sycophancy conversational craft IS the entire product.
  - *Cheapest test:* Blinded transcript & Day-4 prompt RCT (N=80: Neutral Receipt + Parity vs Warm Praise + Pros/Cons) + bilingual review (N=50).
  - *Success signal:* ≥75% higher non-manipulation trust; ≤30% AI-turn guess rate; ≥85% bilingual Bridge endorsement; larger SURE-4 clarity gain.
- [ ] **A-09 (Rank 9) · Two-Stage Day 5 anti-Barnum cards & Day 4 Premortem decision hygiene** *(Studies: 02, 03, 04, 09, 11, 13, 15, 17)*
  - *Assumption:* Interactive Day 5 verbatim-quote cards (Fits / Edit / Remove) + Day 4 Premortem & Consider-the-Opposite + 14-day reversible if-then steps defeat Barnum gullibility and the Eureka Heuristic while keeping T+30d regret low.
  - *Why it matters:* Protects vulnerable users from LLM flattery, Barnum over-trust, 60-day visa mistakes, and impulsive resignations/ruptures.
  - *Cheapest test:* Blinded Barnum decoy card injection (N=40 completers) + Day +30 3-tap outcome pulse (30D-SAER).
  - *Success signal:* ≥2x Fits rate on real verbatim cards vs Barnum decoys (≥65% decoy rejection); 30D-SAER ≥70% non-regret; <2.0% 'Made things harder'.
- [ ] **A-10 (Rank 10) · Core overnight return loop (D1→D5 ≥28%) & >72h Context Refresh** *(Studies: 01, 02, 03, 07, 09, 10, 11, 13, 18)*
  - *Assumption:* Sleep-anchored rollover (5–14d window), post-20:00 Containment Bridges, Day-1 when/where planning, 3-way return picker (WhatsApp IN / Email+Push West / Silent Bookmark), and >72h Context-Refresh Cards beat mental-health churn to sustain ≥28% Day-5 completion.
  - *Why it matters:* All clarity (WVCC) and revenue occur at Day 5; Study 12 shows D1→D5 completion drives 3.4x more profit impact than AI token cost.
  - *Cheapest test:* Phase-3 India (N=200) and Stage-1 NL/UK cohort telemetry + Day-2 bedtime-rumination opener check.
  - *Success signal:* ≥50%–55% D1→D2 overnight return; ≥28% D1→D5 completion; ≥45% recovery after >72h Context-Refresh Card; zero bedtime worry spike.
### P1 — Core Product, Timing & Cultural Fit

- [ ] **A-11 (Rank 11) · Cultural commitment sorting, neuro-inclusion & Dual-Mode Settle** *(Studies: 02, 06, 09, 10, 13, 14, 15, 17)*
  - *Assumption:* Secular 3-way commitment sorting ('stand behind / renegotiate / set down'), structural anti-gaslighting, max 1 concrete 'I don't know' re-angle, and skip-first Dual-Mode Settle (3 slow sighs vs 20s Room Anchor) protect collectivist, minority, autistic/ADHD, and asthmatic users.
  - *Why it matters:* Prevents anti-family Western bias, caste/racism/visa gaslighting, autistic alexithymia shame, and 30.8%–53.8% Relaxation-Induced Anxiety.
  - *Cheapest test:* Stratified UX & comprehension pilot (N=50 across Hindu, Muslim, Dalit Buddhist, Sikh, Christian, secular Indian + autistic/ADHD/asthmatic adults).
  - *Success signal:* ≥85% cultural-respect & non-sectarian approval (<10% filial-guilt reactance); ≥90% Settle & 'I don't know' comfort (<5% discomfort).
- [ ] **A-12 (Rank 12) · Hybrid Flash Days 1–4 + Pro Day 5 AI quality vs heavy Pro routing** *(Studies: 05, 10, 11, 12)*
  - *Assumption:* Prompt-cached Gemini 2.5 Flash on Days 1–4 + Gemini 2.5 Pro on Day 5 (~$0.034/completer) matches all-Pro (~$0.155/completer) on Bridge resonance while keeping synchronous lint latency <3.8s p95 on 4G.
  - *Why it matters:* Cuts India's variable AI break-even conversion nearly 10x (0.57% vs 5.7% of starters), protecting 88%–95% contribution margin.
  - *Cheapest test:* Blinded human + RCI-calibrated rubric evaluation (N=200 multi-day trajectories: Flash vs Pro Bridges) + 4G latency benchmark.
  - *Success signal:* <5% gap in 'Did this land?' endorsement (Krippendorff alpha ≥0.80); 0.00% advice/clinical/>40w leaks; p95 <3.8s.
### P2 — Pricing, Craft & Measurement

- [ ] **A-13 (Rank 13) · Post-Day-5 Keepsake conversion, ₹299 elasticity & 3-Pill Equity ARPU** *(Studies: 01, 03, 04, 05, 06, 08, 12)*
  - *Assumption:* Voluntary post-Day-5 Keepsake checkout (with 'final hardest question' dropped) converts ≥8%–9% in India at ₹299 UPI (beating ₹499 on net revenue + referrals) and ≥11% in NL/UK/US at €19/£15/$19, while the 3-Pill selector holds ≥92% ARPU and <3.5% 14-day refunds.
  - *Why it matters:* Tests whether ethical post-closure Reciprocity + Dual-Corridor economics reach Month 6–7 break-even without subscriptions or dark patterns.
  - *Cheapest test:* Van Westendorp survey (N=300) → Phase-4 live split tests EXP-05-2 (₹199/₹299/₹499, N=1,350 IN completers) & EXP-05-3 (3-Pill vs single price).
  - *Success signal:* ₹299 net rupee/completer ≥1.15x ₹499 with ≥1.6x payers; ≥8% IN & ≥11% West conversion; <3.5% 14-day refunds.
- [ ] **A-14 (Rank 14) · Budget ₹8,000 Android performance, Palette A & Indic typography** *(Studies: 09, 10)*
  - *Assumption:* Palette A (#F7F4EE / #1D242B), Pairing 1 (Newsreader + Plus Jakarta Sans + Atkinson Hyperlegible Next), :lang(hi/mr/ta) 1.78 line-height, and 100dvh/visualViewport perform cleanly on ₹8,000 (4GB RAM) 360×640dp 4G Android phones.
  - *Why it matters:* Over 93% of Indian mobile access runs on Android; clipped Devanagari/Tamil matras or Gboard prompt occlusion breaks core reflection UX.
  - *Cheapest test:* Physical device lab test on a ₹8,000 Redmi/Realme phone over throttled 4G + 4-market 5-second palette test (N=60).
  - *Success signal:* 0 matra clips; 0 prompt/Quick-Exit IME occlusions; LCP ≤1.8s; INP ≤150ms; ≥80% calm rating (<5% mourning/hospital association).
- [ ] **A-15 (Rank 15) · Psychometric validity of the $0 single-item 1–7 Clarity Anchor** *(Studies: 11, 15)*
  - *Assumption:* Spiral's <20s proprietary 1–7 Clarity Anchor correlates strongly with the validated Decisional Conflict Scale (SURE-4/DCS) and SRIS-Insight across English and Hinglish users without commercial scale fees or SaMD risk.
  - *Why it matters:* Scientifically validates Spiral's Theory of Change at $0 licence cost (avoiding £6,000/yr SWEMWBS fees) and zero clinical-screening risk.
  - *Cheapest test:* Track B Research Validation Cohort (N=150 consented beta completers taking both 1–7 Clarity Anchor and SURE-4/DCS + SRIS-Insight).
  - *Success signal:* Convergent correlation |r| ≥0.62 (p < 0.001) with DCS/SURE-4; <2% onboarding drop-off.
- [ ] **A-16 (Rank 16) · Segment entry angles (Positive leaps, UPSC/NEET, dertigersdilemma & bilingual input)** *(Studies: 03, 06, 07, 14)*
  - *Assumption:* Non-crisis 'Stepping into a bigger chapter' copy (EP-04), UPSC/NEET exam crossroads (EP-06), Dutch dertigersdilemma SEO guides, and plain situational titles outperform poetic titles and drive strong Day-1 starts.
  - *Why it matters:* Unlocks high-WTP positive transitions and low-competition organic SEO wedges in India and the Netherlands.
  - *Cheapest test:* Targeted landing-page + embedded Day-1 Q1 widget smoke tests across promoted professionals, UPSC exiters, and NL/DE bilingual testers (N=30/group).
  - *Success signal:* ≥25% LP-to-Day-1 completion; ≥85% bilingual synthesis satisfaction; plain titles beat poetic titles by ≥15%.
### P3 — Growth, Partnerships & Operations

- [ ] **A-17 (Rank 17) · 1-to-1 Narrowcast virality & unpaid Clinician Waiting-Room Cards** *(Studies: 01, 04, 07)*
  - *Assumption:* Zero-PII Single-Question Night Cards, Day 5 Silhouettes, free Friend Quiet Passes, and unpaid non-clinical Clinician Waiting-Room Cards drive organic referrals at ~$0 CAC.
  - *Why it matters:* Paid ads ($75–$220 CAC) lose money; narrowcast peer forwarding and 14–20w EU/UK clinician waitlist referrals are Spiral's scalable pull engines.
  - *Cheapest test:* Interviews with 20–25 RCI / POH-GGZ / NHS / US clinicians + Phase-4 narrowcast share & Quiet Pass redemption telemetry.
  - *Success signal:* ≥32%–80% clinician willingness to hand out free waitlist cards; ≥12% Day-5 completers forward a Question Card, Silhouette, or Quiet Pass (K ≥0.15).
- [ ] **A-18 (Rank 18) · Blind B2B2C Vouchers, Paddle underwriting & <4h/wk solo ops cap** *(Studies: 04, 05, 07, 11, 12)*
  - *Assumption:* Paddle approves Spiral's renamed non-clinical workbook in Phase 2, beta ops/support stays <4h/wk (holding total founder work <45h FT / <14h side-build), and Month 9–10 outplacement/university/mediator leads buy $500 blind bearer voucher packs (k≥50, 0 individual tracking).
  - *Why it matters:* Confirms operational sustainability for a solo founder, smooth Western payment underwriting, and ethical Year-2 B2B2C expansion.
  - *Cheapest test:* Phase-2 Paddle pre-underwriting submission + Weeks 9–13 founder time-tracking audit + Month 9–10 outreach to 15 outplacement/alumni/mediation practices.
  - *Success signal:* Paddle approval without telehealth hold; <4h/wk support/DevOps; ≥3/15 (≥20%) purchase $500 blind voucher pilot packs.

---

## Open Questions the Research Could Not Answer

### India & Non-WEIRD Demographic / Inclusion Gaps

- How forthcoming Census of India and NMHS-2 releases will update sub-state internal migration, marital separation, and non-metro youth anxiety/treatment-gap baselines beyond delayed 2011 Census / 2015–16 NMHS data. *(Studies: 01, 02, 03, 13, 14)*
- What is the true annual incidence of non-marital dating breakups, live-in dissolutions, and broken rokas/engagements across Indian metro, Tier-2, and rural cohorts? *(Studies: 01, 02, 14)*
- What specific privacy, dialect, payment, and UX adaptations emerge from participatory co-design with hijra/kinnar, intersex, asexual, rural Dalit/Adivasi, blind screen-reader, and 46–65-year-old cohorts omitted from official surveys and WEIRD psychotherapy trials? *(Studies: 01, 02, 03, 06, 09, 13, 14, 15)*
- How longitudinal wellbeing adaptation curves in India differ from Western SOEP/BHPS panels when accounting for joint-family obligations, absence of unemployment insurance, gig work, and multi-year UPSC exits. *(Studies: 02, 14)*

### Live Funnel, Pricing & Timing Telemetry (Only Pilots Can Answer)

- What exact Day-1-to-Day-5 completion funnel and post-Day-5 voluntary keepsake conversion emerge once Part A's gated 'final hardest question' is removed—across ₹199 / ₹299 / ₹499 in India versus €19 / £15 / $19 in NL, UK, and US? *(Studies: 01, 03, 05, 10)*
- What is the isolated causal effect size of overnight sleep spacing vs wakeful daytime spacing on real-world collectivist family/career dilemmas (to be tested in EXP-18-2), and how durable are clarity gains at 6–12 months? *(Studies: 13, 15, 18)*
- What is the real-world mobile WPM composition speed for Romanised Hinglish and Tanglish under emotional load on budget Android keyboards, and what share of shared-phone Indian users pick Silent Bookmark over email/WhatsApp? *(Studies: 09, 10, 18)*
- What Month 9–12 attach rate emerges for the one-time $29/₹699 Multi-Chapter Archive, and what organic multi-month or multi-year repeat interval appears across distinct life transitions? *(Studies: 05, 18)*

### Legal, Regulatory, Tax & Insurance Unknowns (2026–2027)

- Will Yazh reside primarily in India (Indian Pvt Ltd) or the Netherlands on an HSM permit (Dutch B.V.) across Months 1–18, what exact IP clauses sit in her current employment contract, and how would India–NL DTAA Article 4 POEM tie-breaker rules apply if relocating? *(Studies: 05, 12)*
- Which finalist (Waymark, Oriel, or Morrowmark/Clearwake) clears full attorney phonetic and Vienna-code trademark searches across IP India, EUIPO/BOIP/DPMA, UKIPO, and USPTO in Classes 9, 41, 42, and 44? *(Studies: 06)*
- What technical Consent Manager API specifications, Section 16 cross-border negative list, and Sec. 6/8 enforcement precedents will India's Data Protection Board issue ahead of full DPDP enforcement on May 13, 2027? *(Studies: 01, 08, 10, 11, 16)*
- How will US state Attorneys General (IL, NV, NY, CA ahead of July 1, 2027 SB 243 reporting), EU AI Act national authorities, German state DPAs (TDDDG § 25 on cookieless C1 hashing), and new US state health-privacy bills treat finite non-persona reflection tools? *(Studies: 01, 04, 08, 11, 16)*
- What exact binding premium and sublimit will Lloyd's/US underwriters quote in Month 5 for a solo-founder AI Tech E&O Bodily Injury / Mental Anguish buyback once corporate domicile is locked? *(Studies: 08, 12)*
- How will pending US appellate First Amendment challenges to Texas SB 2420 (store age-verification) and potential CJEU appeals of Latombe (EU–US DPF) resolve in 2027, and what share of 16–17-year-olds attempt workarounds on neutral birth-year gates? *(Studies: 08, 14)*

### Multilingual, Cultural & Conversational Craft

- How do hedged epistemic phrases ('your answers suggest...'), 'guided self-inquiry', 'commitment sorting', and brief text-only ACT defusion translate idiomatically into Hinglish, Hindi, Tamil, Tanglish, Marathi, Bengali, Dutch, and German without sounding clinical, robotic, or Sanskritised? *(Studies: 03, 06, 09, 13, 14)*
- What are real-world sensitivity and false-positive rates for Romanised Tanglish, Benglish, Kanglish, and Marathi-English distress idioms in private reflective writing rather than public social media? *(Studies: 10, 17)*
- Do German 18–35 users prefer informal 'Du' or selectable 'Du/Sie' register in structured non-clinical self-inquiry (to be tested prior to Stage-3 DE launch)? *(Studies: 06, 17)*
- What is the quantitative effect size of Clean Language metaphor-mirroring and Ruth Chang parity-authoring prompts vs standard Socratic prompts in controlled digital cohorts, and which Context-Refresh / Low-Energy copy variants best support late-diagnosed Indian ADHD and autistic adults? *(Studies: 02, 17, 18)*

### Safety, Privacy Engineering & Measurement

- Which Indian queer- and trans-affirmative NGO crisis lines can expand to 24/7 toll-free coverage to complement state-run Tele-MANAS 14416 during midnight peaks? *(Studies: 08)*
- What psychometric norms and convergent correlations emerge for SURE-4, DCS, SRIS-Insight, Self-Concept Clarity (SCCS), and Spiral's 1–7 Clarity Anchor across Tier-2 Indian Hinglish/Tanglish cohorts—and does OHRI require a fee if aggregate SURE-4 stats appear in future B2B sponsor materials? *(Studies: 11, 15)*
- What optimal mobile interaction friction on Day 5 'Did this land?' cards maximises Barnum decoy rejection without thumb-fatigue drop-off, and what direction of non-response bias occurs between Day +30 WhatsApp vs email check-ins? *(Studies: 09, 11)*
- When will serverless Confidential GPU TEEs (NVIDIA H100/H200) launch physically in Mumbai (asia-south1) at startup-viable pricing, and will W3C/WHATWG standardise a browser HTML equivalent to Android's IME_FLAG_NO_PERSONALIZED_LEARNING? *(Studies: 10, 16)*

### Market Benchmarks, Partnerships & Grants

- What are true audited B2C conversion, retention, and CAC benchmarks inside private Indian mental-wellness apps (Amaha, MindPeers, Evolve) beyond aggregate trackers? *(Studies: 04)*
- What click-through and citation share will AI Answer Engines (ChatGPT Search, Perplexity, Google AI Overviews) deliver to interactive life-event tools vs blogs in 2027, and which regional Indian languages drive highest WhatsApp narrowcast forwarding? *(Studies: 07)*
- Can Dutch POH-GGZ GP practices distribute non-clinical reflection cards informally, or do regional collectives require formal insurer validation—and which DPIIT incubators hold active SISFS ₹20L grant tranches in Q1–Q2 2027? *(Studies: 07, 12)*
