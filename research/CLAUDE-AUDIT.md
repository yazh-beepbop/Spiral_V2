# Independent audit of the Spiral v4 research (Studies 01–18)

**Audited by:** Claude, independently of the agents that wrote the reports · **Date:** 28 Nov 2026
**Scope:** 18 reports, 18 JSON summaries, 18 source logs (1,536 sources), and the synthesis files (INDEX, CONFLICTS, DECISIONS-DRAFT, HANDOVER)

## Verdict
**The research is substantially sound and safe to build decisions on, with the corrections and cautions below.**
- **Citations are mostly real.** 783 of 819 DOI-bearing sources (95.6%) match the official registries exactly. About 98% are real works once citation errors are counted.
- **The self-verification was overconfident.** Every report claims "100% verified, 0 unverified", yet this audit found 1 citation that is probably invented, about 20 with wrong DOIs, 1 time-sensitive claim with no supporting evidence, and 1 statistic with no traceable source. Treat "verified" in these reports as "probably correct", not as guaranteed.

## Method
1. **Structure:** checked every report for the required sections, a valid JSON block, coverage of India, the US and Europe, inclusion content, and decision counts.
2. **All 819 DOIs checked automatically** against Crossref, with OpenAlex as fallback: does the DOI resolve, does the title match, and does the year match within one year?
3. **Every failure investigated** by searching the registries by title, to separate wrong DOIs from invented works.
4. **High-stakes claims without DOIs spot-checked** by web search: the claims that drive decisions or are time-sensitive.
5. **Not checked:** the 717 URL-only sources (web pages, laws, company pages). These were not checked individually, except for the spot-checks in section C.

## A. Structure: all pass
| Check | Result |
|---|---|
| Required sections (7 of 7) | ✅ All 18 reports |
| JSON summary valid | ✅ All 18 (6–10 decisions each) |
| India / US / Europe covered | ✅ All 18 |
| Inclusion content (rule 13) | ✅ 16 of 18 strong · ⚠️ **Study 12 (finance) has almost none** · ⚠️ Study 05 is light |
| Synthesis files | ✅ INDEX covers 18 studies · CONFLICTS C-01 to C-13 · DECISIONS-DRAFT has 20 areas |
| Self-reported "[UNVERIFIED]" markers | ⚠️ **0 across all reports**, which is implausible given the findings below |

## B. DOI verification: 819 sources
| Result | Count | Meaning |
|---|---|---|
| Exact match | **783** | DOI, title and year confirmed |
| Year differs by more than a year | 11 | Online-first vs print date, or a reprint. Harmless |
| Real work, wrong or garbled DOI | ~20 | The source exists; fix the DOI (table below) |
| Probably invented | **1** | Study 13 [81] |
| Real source, invented chapter title | **1** | Study 17 [68] |

### Corrections needed
| Study [ref] | Work | Correct DOI or citation |
|---|---|---|
| 02 [58], 09 [52], 15 [128] | Kross & Ayduk (2017), "Self-distancing", *Adv. Exp. Soc. Psychol.* 55 | `10.1016/bs.aesp.2016.10.002` |
| 03 [84], 05 [30] | Regan (1971), "Effects of a favor and liking on compliance" | `10.1016/0022-1031(71)90025-4` |
| 03 [95], 05 [23] | Miller et al. (2011), "How should consumers' willingness to pay be measured?" | `10.1509/jmkr.48.1.172` |
| 05 [24] | Shiv, Carmon & Ariely (2005), "Placebo effects of marketing actions" | `10.1509/jmkr.2005.42.4.383` |
| 06 [36], 07 [45] | Torelli et al. (2012), "Brand concepts as representations of human values" | `10.1509/jm.10.0400` |
| 08 [62] | Siddals et al. (2024), "It happened to be the perfect thing" | `10.1038/s44184-024-00097-4` |
| 09 [41] | Keshavarz et al. (2014), "Visually induced motion sickness" (book chapter) | `10.1201/b17360-36` |
| 11 [2] | Strathern (1997), "'Improving ratings': audit in the British university system" | `10.1017/S1062798700002660` |
| 11 [5], 12 [40] | Linardon & Fuller-Tyszkiewicz (2020), attrition in smartphone interventions | `10.1037/ccp0000459`. The listed DOI points to a different paper (Torous et al. 2020). **Recheck the "17.7% dropout" figure in Study 12 against the correct paper.** |
| 14 [78] | Thorat & Attewell (2007), "The legacy of social exclusion", *EPW* 42(41) | Real; the listed number is a JSTOR ID, not a DOI. Cite by journal issue |
| 15 [94] | Sinha (2014), *Psycho-Social Analysis of the Indian Mindset* | `10.1007/978-81-322-1804-3` |
| 17 [62] | L.A. Paul (2014), *Transformative Experience* | `10.1093/acprof:oso/9780198717959.001.0001` |
| 17 [64] | Sara Ahmed (2010), *The Promise of Happiness* | `10.1215/9780822392781` |
| 17 [68] | "Jainism and the ethics of non-violence and many-sidedness" | ❌ **This chapter title does not exist.** The DOI points to a real chapter titled "Jain Philosophy" (2011). Re-cite it correctly. The claims about anekāntavāda are standard and remain sound |
| 18 [24] | Chung & Pennebaker (2008), "Variations in the spacing of expressive writing sessions" | `10.1348/135910707X251171` |
| 18 [34] | Vadillo, Kostopoulou & Shanks (2015), meta-analysis of the unconscious thought effect | `10.3389/fpsyg.2015.00636` |
| 13 [81] | "Lang, Zaccari & Fisher (2022), *J. Behav. Cogn. Ther.*, review of grounding" | ❌ **Probably invented.** No such paper exists in Crossref or OpenAlex. The conclusion it supports (weak standalone evidence for 5-4-3-2-1 grounding) is cautious and Spiral's design (optional, ultra-light) still stands, **but replace the citation** |

## C. Spot-checks of high-stakes claims without DOIs
| Claim | Status | Implication |
|---|---|---|
| Woebot shut down its consumer app on 30 June 2025 | ✅ Confirmed (STAT, Behavioral Health Business, HLTH) | Competitive-landscape conclusions hold |
| KIRAN helpline merged into Tele-MANAS (Feb 2024); use 14416 / 1-800-891-4416 | ✅ Confirmed (Vikaspedia, BioSpectrum) | Keep the blocklist. The old number may still be listed by third-party directories |
| Dutch kennismigrant permit allows side self-employment | ✅ Confirmed on IND.nl ("arbeid als kennismigrant en als zelfstandige toegestaan") | The Dutch BV scenario is viable. **Still confirm with an advisor and your employer** |
| Every's "Spiral" AI product exists (naming collision) | ✅ Confirmed (every.to; an AI writing tool in a bundle) | Supports the rename case. Trademark searches still need a professional |
| "Youper sunset its consumer app in Sept 2026" | ❌ **No evidence found** | Remove, or mark unverified. Don't use it in the "AI therapy extinction" argument |
| "65% of Indian women lack personal smartphones (GSMA 2025)" | ⚠️ **Couldn't trace this number.** GSMA 2025 reports 39% mobile-internet use for women in India | The conclusion (shared phones are common, so shared-phone safety is needed) stands. **Don't quote the 65% figure** in docs or marketing |

## D. Cautions for using these findings
1. **Time-sensitive facts must be re-checked at build or launch:** AI model prices and dates (e.g. "Gemini price step-ups on 1 Dec 2026", per-journey costs), app-store guideline numbers, state laws, DPDP phase dates, payment fees, helpline numbers. They change fast and were never independently confirmed.
2. **Legal, tax and clinical conclusions are research, not advice.** Entity choice, DGA salary rulings, trademark clearance, E&O insurance and clinical safety sign-off need qualified people. They are Tier C in the questionnaire.
3. **Very precise numbers drawn from older or small studies deserve scepticism.** For example, "+300–700% depth from 3-second wait time" comes from 1980s classroom research. Use such figures as direction, not as targets.
4. **Financial projections are models, not forecasts.** Break-even month and Year-1 revenue depend on assumed conversion and completion rates that only the pilot can confirm.
5. **Study 12 needs an inclusion pass before its pricing and finance decisions are final:** for example, low-income access, shared payment accounts, and founder capacity.

## E. Instructions for the questionnaire builder (Prompt 19)
- Apply the corrections in section B, and mark Study 13 [81] and Study 17 [68] as unsupported.
- Mark the Youper claim and the 65% figure as **unverified**. Any decision resting mainly on them is **low evidence**.
- Show a ⏱ "re-check before launch" badge on decisions that depend on prices, fees, model versions, legal dates or helplines.
- Every legal, tax, clinical or trademark decision is **Tier C (needs an expert)**, whatever the research's confidence.
