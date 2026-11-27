# Spiral v4 — 12-Month Pipeline (DRAFT)

> **Status:** a skeleton built from v1.3 and the overview. Dates, numbers, markets and launch order are placeholders until the research comes back. The study that will calibrate each part is shown as [S01]–[S12]. The **gates** are the backbone. Each phase starts only when the previous gate is met, so the plan bends with reality instead of breaking.

---

## The shape of the year

```mermaid
gantt
  title Spiral v4: first 12 months (draft, gate-driven)
  dateFormat  YYYY-MM-DD
  axisFormat  %b
  section Decide
  Research + decision lock          :a1, 2026-11-28, 7d
  section Build
  Foundations (data, security, safety, design system, site) :a2, after a1, 21d
  Core loop: Career Fog + synthesis :a3, after a2, 21d
  section Validate
  Manual pilot 5–10 people          :p1, after a1, 14d
  Private alpha India (20–30)       :p2, after a3, 14d
  Free beta India (100 → 500)       :p3, after p2, 35d
  section Grow
  Monetisation India                :g1, after p3, 30d
  US / UK / EU soft launch          :g2, after g1, 45d
  Amber journeys (layoff, breakup)  :g3, after g1, 75d
  Scale + partnerships              :g4, after g2, 120d
  Red journeys (gated)              :g5, after g3, 90d
```

---

## Phase 0 — Decide (week 1)
- Run the 15 studies, synthesise them into a decision register, sign off decisions, and write the v4 master doc.
- Write Spiral's Theory of Change and scope-of-practice boundaries [S15]; these become the design and safety constitution.
- Check: the IBM IP clause, your visa and business-entity route [S08, S12], and name availability [S06].
- **Gate 0:** every 🔒 decision signed off. The master doc is approved.

## Phase 1 — Foundations (weeks 2–4)
- New repo, CI/CD, dev, staging and prod environments [S10]
- Person-rooted data model with per-user encryption keys and crypto-shredding
- Auth (anonymous start, then magic link or passkey)
- Safety layer: screening before any AI step, fails closed, helpline resource file [S08]
- L0 invariants from the Notion Safety Graph enforced in code and tests
- Inclusive question bank and personas from the milestone atlas [S14]; anxiety-aware patterns, e.g. no ticking countdowns [S13]
- Privacy features for at-risk users: quick exit, optional passcode, discreet app icon, nothing on the lock screen [S14]
- Respectful under-18 detection and redirection [S14]
- Design system and component library [S09]
- Website with waitlist, legal pages and analytics [S06, S07, S11]
- **Running alongside:**
  - the manual 5-day pilot with 5–10 real people, which builds the golden set
  - recruiting a clinical advisor [S08]
- **Gate 1:** zero L0 failures on the generated journey catalogue, which is stratified across identities, relationships, incomes and life paths [S14]. The pilot shows Bridges being referenced unprompted.

## Phase 2 — Core loop (weeks 5–7)
- The Career Fog journey end to end: 10-hour gap, Bridges, "I don't know" handling, synthesis, "In your words"
- Lifecycle emails: next session ready, win-back at day +3 and +30
- Data export and deletion
- Private alpha with 20–30 people in India
- **Gate 2:** a stranger completes a journey with zero operator involvement. P3 safety recall ≥ 99.5% on the adversarial set. The incident playbook has been rehearsed once.

## Phase 3 — Free beta, India (weeks 8–12)
- 100 → 500 users, free. Add the Identity and Life Transition journeys.
- Android: Play Store closed testing (a wrapped PWA or native, decided by [S10]; new personal accounts need a closed test with testers [S08])
- 30-day outcome email; a weekly review of concern and acute events within 48 hours
- **Gate 3:** Day 5 completion ≥ 40%. Synthesis accuracy ≥ 7/10. Clinical advisor sign-off on L0, signals, gates and resources.

## Phase 4 — Monetisation, India (month 4)
- Payment model and prices from [S05]; UPI rails. Paywall position experiment, never shown in any distress state.
- Visual Map, Ranked Insights, PDF.
- Play Store public launch.
- **Gate 4:** paid conversion ≥ the target set in [S05]. Refund rate and complaint rate below thresholds. No dark-pattern flags.

## Phase 5 — Second market and first heavier journeys (months 4–6)
- US / UK / EU soft launch in English: Stripe or a merchant of record, GDPR readiness, an EU representative if needed, the App Store [S08, S12]. Order set by [S01].
- **Amber journeys, one at a time,** each with its own content design, cultural calibration and safety review [S02]:
  - **Layoff / career pivot:** timely in every market
  - **Breakup / relationship ending**
- **Gate 5 (per journey):** zero L0 failures, the journey's adversarial set passes, and real-usage safety data from the previous tier has been reviewed.

## Phase 6 — Scale (months 6–9)
- Content and SEO clusters per life event, partnerships (outplacement firms, universities, HR, NGOs), shareable Bridge cards and silhouettes, the Anniversary email [S07]
- Divorce / separation journey. Relocation / migration journey (relevant to the diaspora).
- Decide on Hindi or Hinglish interface localisation from the data [S03]
- **Gate 6:** recommendation rate ≥ 15%. Acquisition cost below lifetime value in at least one market [S12].

## Phase 7 — Heaviest journeys and year-one review (months 9–12)
- **Red journeys** (bereavement, diagnosis, caregiving) **only if** every condition is met: clinical co-design, grounding-style questioning, resources visible at all times, and no date pressure. Ever.
- Test an Archive tier. Explore one B2B pilot, with individual privacy absolute.
- **Year-one review against kill and pivot criteria** [S12]:
  - continue
  - narrow to the strongest event or market
  - pivot
  - wind down gracefully, with export for every user

---

## Marketing rhythm (filled in from [S07])

| Quarter | Focus | Channels (draft: pick 2) | Moments |
|---|---|---|---|
| Q1 (Dec–Feb) | Waitlist, founder story, pilot learnings | LinkedIn + Instagram, founder-led | New Year fresh start |
| Q2 (Mar–May) | India beta, then paid; first testimonials | Same + partnerships, WhatsApp communities | India appraisal season |
| Q3 (Jun–Aug) | US/UK/EU launch; layoff and breakup journeys | Add SEO clusters, Reddit (by community rules), Product Hunt | Graduation, mid-year layoff waves |
| Q4 (Sep–Nov) | Scale what works; Anniversary emails begin | Double down on the top 2 channels | Festive-season family pressure; year-end reflection |

**Guardrails throughout:** no targeting of acute distress, no fear or shame copy, safe-messaging rules apply to every post and ad.

---

## Projections (model built in [S12] from [S01], [S03], [S05], [S07])

Three scenarios (conservative, base, optimistic), monthly, per market:

| Driver | Source |
|---|---|
| Sign-ups per channel | S07 benchmarks |
| Day 1 → Day 5 completion | S03 benchmarks, then pilot data |
| Paid conversion (per paywall position) | S05 |
| Price and blended revenue per paying user, per market | S05 |
| Repeat journeys and Anniversary returns | S03, S07 |
| AI cost per journey (token maths) | S10 |
| Infra, tools, fees, taxes | S10, S12 |
| Marketing spend scenario (€0 / €200 / €1,000 a month) | S07 |

**Outputs:** monthly revenue, costs, contribution margin, runway, the break-even month, and sensitivity on the top 5 drivers.

The baseline from v1.3 (now superseded by research): 40% completion, 8% conversion, about $9.20 blended price, about $0.35 AI cost per sign-up, giving close to break-even by month 6 at roughly 5,000 sign-ups a month.

---

## Standing kill and pivot signals (draft, finalised in [S12])
- Day 5 completion stays below 25% after three content iterations
- Synthesis accuracy stays below 6/10 after two engine iterations
- Any serious safety incident that the layered model failed to catch, which means pausing and a root-cause review before anything else
- Founder working more than an agreed number of hours a week for more than 4 weeks running. This counts as a risk, because a solo founder is the product's single point of failure.
