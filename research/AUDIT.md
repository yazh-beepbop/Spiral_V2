# Spiral v4 — Research Programme Audit (`AUDIT.md`)

> **Date:** 2026-11-28  
> **Scope:** Independent structural, citation, and quality audit of all 18 studies (`research/reports/01–18`), integrated with Claude's independent DOI and high-stakes claim audit in [`CLAUDE-AUDIT.md`](CLAUDE-AUDIT.md).  
> **Overall Verdict:** **All 18 studies pass structural, geographic, and JSON integrity checks**, with **specific citation corrections, unverified-claim downgrades, and inclusion gaps** applied directly to the v4 Decision Questionnaire (`decisions/questionnaire.html`). No study fails badly overall, though **Study 12 (Finance)** and **Study 05 (Pricing)** require explicit inclusion supplementation, and every decision resting on unverified or contested claims is flagged **Low evidence**.

---

## 1. Study-by-Study Audit Table (Studies 01–18)

*Legend:* `✅` Pass · `⚠️` Pass with caveats / corrections applied · `❌` Fail / unsupported citation detected.  
*Note on `[UNVERIFIED]` column:* All 18 reports self-reported `0` `[UNVERIFIED]` entries (`⚠️` overconfident per `CLAUDE-AUDIT.md`); the column shows `self-reported / audit-flagged` issues.

| Study | Report Exists | Required Sections (Body + 7 Part D) | Cited Sources (`Refs`) | `[UNVERIFIED]` (Self / Audit) | JSON Block Valid | IN / US / EU Covered | Inclusion Breakdown (Rule 13) | 3-Citation Spot-Check (This Audit) | `CLAUDE-AUDIT.md` & Combined Notes |
|---|---|---|---|---|---|---|---|---|---|
| **01** | ✅ | ✅ `9/9 + 7/7` | `76` | ⚠️ `0 / 0` | ✅ | ✅ | ✅ Strong (`70` hits) | ✅ `[12]`, `[42]`, `[64]` confirmed | Time-sensitive TAM/price/policy dates flagged `⏱ re-check before launch`. |
| **02** | ✅ | ✅ `11/11 + 7/7` | `101` | ⚠️ `0 / 1 DOI` | ✅ | ✅ | ✅ Strong (`119` hits) | ✅ `[16]`, `[51]`, `[83]` confirmed | Fix DOI for `[58]` Kross & Ayduk (2017) → `10.1016/bs.aesp.2016.10.002`. |
| **03** | ✅ | ✅ `10/10 + 7/7` | `97` | ⚠️ `0 / 2 DOI + 1 stat` | ✅ | ✅ | ✅ Strong (`119` hits) | ✅ `[16]`, `[50]`, `[81]` confirmed | Fix DOIs `[84]` Regan 1971 & `[95]` Miller 2011. Shared-phone `65%` stat **unverified** (use GSMA `39%` women mobile-internet use + `Sambasivan 2018`). |
| **04** | ✅ | ✅ `10/10 + 7/7` | `76` | ⚠️ `0 / 1 claim` | ✅ | ✅ | ✅ Strong (`60` hits) | ✅ `[15]`, `[42]`, `[64]` confirmed | **Youper Sept 2026 shutdown claim ❌ unverified** — dropped from evidence. Woebot (30 Jun 2025) & Every's Spiral ✅ confirmed. |
| **05** | ✅ | ✅ `8/8 + 7/7` | `78` | ⚠️ `0 / 3 DOI` | ✅ | ✅ | ⚠️ Light (`12` hits) | ⚠️ `[31]`, `[49]` confirmed; `[8]` generic root URL | Fix DOIs `[23]`, `[24]`, `[30]`. Supplement inclusion (low-income access, shared UPI/bank traces) in questionnaire. Flag prices/fees `⏱`. |
| **06** | ✅ | ✅ `10/10 + 7/7` | `78` | ⚠️ `0 / 1 DOI` | ✅ | ✅ | ✅ Strong (`94` hits) | ⚠️ `[14]`, `[40]` confirmed; `[64]` generic App Store root URL | Fix DOI `[36]` Torelli et al. 2012. Every's Spiral collision ✅ confirmed; trademark clearance placed in **Tier C**. |
| **07** | ✅ | ✅ `12/12 + 7/7` | `78` | ⚠️ `0 / 1 DOI` | ✅ | ✅ | ⚠️ Moderate-light (`17` hits) | ✅ `[21]` (web-confirmed `$5–$8` health CPC), `[30]`, `[48]` confirmed | Fix DOI `[45]` Torelli et al. 2012. Ad CPC/policy rules flagged `⏱ re-check before launch`. |
| **08** | ✅ | ✅ `9/9 + 7/7` | `76` | ⚠️ `0 / 1 DOI` | ✅ | ✅ | ✅ Strong (`92` hits) | ⚠️ `[11]`, `[61]` confirmed; `[37]` CCPA 2023 gazette confirmed (portal root URL timed out) | Fix DOI `[62]` Siddals et al. 2024. KIRAN → Tele-MANAS `14416` ✅ confirmed. All legal, regulatory & clinical decisions placed in **Tier C** + `⏱`. |
| **09** | ✅ | ✅ `16/16 + 7/7` | `90` | ⚠️ `0 / 2 DOI + 1 stat` | ✅ | ✅ | ✅ Strong (`74` hits) | ✅ `[16]`, `[47]`, `[73]` confirmed | Fix DOIs `[41]` Keshavarz 2014 & `[52]` Kross & Ayduk 2017. Do not quote unverified `65%` GSMA figure; shared-phone UX still holds on `[16]` Sambasivan 2018. |
| **10** | ✅ | ✅ `15/15 + 7/7` | `95` | ⚠️ `0 / 1 stat` | ✅ | ✅ | ✅ Strong (`154` hits) | ✅ `[13]`, `[43]`, `[80]` confirmed | Flag AI model versions/pricing, cloud fees, and store dates `⏱`. Do not quote unverified `65%` GSMA figure. |
| **11** | ✅ | ✅ `9/9 + 7/7` | `77` | ⚠️ `0 / 2 DOI` | ✅ | ✅ | ✅ Strong (`62` hits) | ✅ `[11]`, `[41]`, `[65]` confirmed | Fix DOIs `[2]` Strathern 1997 & `[5]` Linardon 2020 (`10.1037/ccp0000459`; actual dropout `24.1%` short-term / `35.5%` long-term, not `17.7%`). |
| **12** | ✅ | ✅ `13/13 + 7/7` | `62` | ⚠️ `0 / 1 DOI+stat` | ✅ | ✅ | ⚠️ **Weak / almost none (`10` hits)** | ✅ `[8]`, `[32]`, `[51]` confirmed (root portals) | Fix DOI `[40]` Linardon 2020 (`24.1%–35.5%` dropout, NOT `17.7%` from mis-linked Torous 2020). Dutch HSM side-work ✅ confirmed. Entity, tax, DGA, & E&O placed in **Tier C** + `⏱`. Inclusion gap explicitly flagged in questionnaire. |
| **13** | ✅ | ✅ `11/11 + 7/7` | `101` | ❌ `0 / 1 invented` | ✅ | ✅ | ✅ Strong (`165` hits) | ✅ `[17]`, `[53]`, `[84]` confirmed | **Ref `[81]` (`Lang, Zaccari & Fisher 2022`) ❌ probably invented — marked unsupported and excluded.** Optional light `Settle` design remains supported by `[78]` Balban 2023 & `[83]` Kim & Newman 2019 (noted as caution where grounding is discussed). |
| **14** | ✅ | ✅ `12/12 + 7/7` | `115` | ⚠️ `0 / 1 ID + 1 stat` | ✅ | ✅ | ✅ Very strong (`559` hits) | ✅ `[17]`, `[59]` confirmed; `[95]` SMA 1954 §§5–7 30-day notice confirmed via web | Ref `[78]` Thorat & Attewell 2007 uses JSTOR ID (cite by journal *EPW* 42(41)). Do not quote unverified `65%` GSMA figure. |
| **15** | ✅ | ✅ `9/9 + 7/7` | `136` | ⚠️ `0 / 2 DOI` | ✅ | ✅ | ✅ Strong (`137` hits) | ✅ `[23]`, `[68]`, `[112]` confirmed | Fix DOIs `[94]` Sinha 2014 & `[128]` Kross & Ayduk 2017. |
| **16** | ✅ | ✅ `10/10 + 7/7` | `60` | ⚠️ `0 / 1 stat` | ✅ | ✅ | ✅ Strong (`48` hits) | ✅ `[10]`, `[31]` (MeitY portal), `[50]` confirmed | Do not quote unverified `65%` GSMA figure (use confirmed GSMA `39%` female mobile-internet use + `Sambasivan 2018` `[45]` + `Freed 2018` `[46]`). Legal/store compliance items placed in **Tier C** + `⏱`. |
| **17** | ✅ | ✅ `11/11 + 7/7` | `70` | ❌ `0 / 2 DOI + 1 title` | ✅ | ✅ | ✅ Strong (`46` hits) | ✅ `[11]`, `[36]`, `[58]` confirmed | Fix DOIs `[62]` L.A. Paul 2014 & `[64]` Sara Ahmed 2010. **Ref `[68]` invented chapter title ❌ — marked unsupported** (real chapter is *"Jain Philosophy"*, 2011; underlying *anekāntavāda* concept remains sound). |
| **18** | ✅ | ✅ `11/11 + 7/7` | `70` | ⚠️ `0 / 2 DOI` | ✅ | ✅ | ✅ Strong (`65` hits) | ✅ `[11]`, `[36]`, `[58]` confirmed | Fix DOIs `[24]` Chung & Pennebaker 2008 & `[34]` Vadillo et al. 2015. Treat Rowe 1986 (`+300%–700%` classroom wait time) as directional, not a hard mobile target (`CLAUDE-AUDIT.md` D.3). |

---

## 2. Specific Corrections & Questionnaire Rules Applied from `CLAUDE-AUDIT.md` + This Audit

1. **Unsupported / Excluded Citations (Never Cited as Valid Evidence):**
   - **`Study 13 [81]`** (*Lang, Zaccari & Fisher, 2022*): Probably invented; excluded. Grounding-weakness caveat noted as **Low evidence** where `5-4-3-2-1` is discussed; `Settle` relies instead on verified RCT/RIA citations (`[Study 13, ref 78, 83, 84]`).
   - **`Study 17 [68]`** (*"Jainism and the ethics of non-violence and many-sidedness"*): Chapter title does not exist (DOI resolves to *"Jain Philosophy"*, 2011); marked unsupported as cited.
2. **Unverified Claims Removed or Downgraded to Low Evidence:**
   - **Youper Sept 2026 consumer shutdown (`Study 04`):** No corroborating evidence found → **removed** from competitive-extinction options; Woebot's confirmed June 30, 2025 consumer shutdown remains.
   - **`"65% of Indian women lack personal smartphones (GSMA 2025)"` (`Studies 03, 09, 10, 14, 16`):** Exact `65%` figure untraceable → **replaced/marked unverified**; shared-phone privacy decisions rely on confirmed GSMA 2025 `39%` Indian female mobile-internet use (`CLAUDE-AUDIT.md`) plus verified qualitative studies (`Sambasivan et al. 2018 [Study 09, ref 16; Study 16, ref 45]` and `Freed et al. 2018 [Study 16, ref 46]`).
   - **`"17.7% dropout"` attributed to Linardon & Fuller-Tyszkiewicz 2020 (`Study 11 [5]`, `Study 12 [40]`):** Direct abstract check of `10.1037/ccp0000459` confirms actual smartphone-intervention meta-analytic attrition is **`24.1%` (95% CI [19.3, 29.6]) short-term and `35.5%` (95% CI [26.7, 45.3]) long-term** across 70 RCTs (`17.7%` belonged to mis-linked `Torous et al. 2020`). Corrected wherever referenced.
3. **Directional-Only / Financial Model Cautions:**
   - Classroom wait-time gains (`Rowe 1986`, `+300%–700%`, `Study 18`) are presented as directional guidance rather than numerical targets.
   - Study 12 financial projections (`Month 6` break-even, Year-1/Year-2 bookings) are explicitly framed as assumption-sensitive models, not forecasts, and tagged with inclusion notes (low-income access, shared payment instruments, solo-founder capacity).
4. **Tier C & `⏱ Re-check Before Launch` Enforcement:**
   - **Every legal, tax, clinical, or trademark decision** is placed in **Tier C (Needs an expert)** regardless of the research confidence rating.
   - Every decision depending on **prices, fees, AI model versions/costs, statutory effective dates, or crisis helplines** carries the **`⏱ Re-check before launch`** badge.

---

## 3. Synthesis Files Status
- [`research/INDEX.md`](INDEX.md): ✅ Exists, covers all 18 studies (`1,536` cited sources).
- [`research/CONFLICTS.md`](CONFLICTS.md): ✅ Exists, documents `13` cross-study conflicts (`C-01` to `C-13`).
- [`research/DECISIONS-DRAFT.md`](DECISIONS-DRAFT.md): ✅ Exists, covers all `20` decision areas (`48` merged rows) + `18` prioritised validation assumptions.

## 4. Spot-Check Log (54 Citations Checked: 3 Per Study)
- **50 / 54** resolved directly on first automated HTTP/Crossref pass (`DOI_OK` / `URL_OK`).
- **4 / 54** required secondary check due to rate-limit (`429`), bot-block (`403`), or Indian government portal timeouts (`02[83]`, `07[21]`, `08[37]`, `14[95]`): all 4 were subsequently confirmed via OpenAlex (`02[83]` Mitchell et al. 1989) or official web verification (`07[21]` WordStream `$5–$8` health CPC; `08[37]` CCPA Dark Patterns Guidelines gazetted 30 Nov 2023; `14[95]` Special Marriage Act 1954 §§5–7 30-day public notice).
- **Precision warning:** Two App Store citations (`05[8]`, `06[64]`) and three government portal references (`08[37]`, `12[8]`, `16[31]`) link to top-level domains rather than deep pages; noted with `⚠️` above.
