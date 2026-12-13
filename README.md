# plp-capstone--Data-Analytics-with-Python---Tamara-Ajaluwa-# Executive Summary

**Kenya Agricultural Climate-Resilience Capstone — Track C**
**Prepared for:** the Climate-Smart Agriculture Programme (CSAP) *(a hypothetical, composite stakeholder constructed for this training exercise)*

## The Big Idea

CSAP has a limited resilience budget and 47 counties that could all use it. This analysis
turns ten years of county-level rainfall and crop-production data into a specific,
defensible answer to "where should it go first?" — a ranked shortlist of counties, backed
by three independent methods that all point to the same places, plus the quantified
reasoning for *why* rainfall-focused investment alone won't be enough on its own.

## Key Findings

1. **National yield trends hide a widening split.** Maize yield nationally is essentially
   flat over 2015–2024 (−0.2%), and most crops grew modestly (sugarcane +10.4%, wheat
   +8.4%) — but **sorghum, the crop concentrated specifically in the driest counties,
   declined 7.2%**. A single national number would have missed this entirely.

2. **Rainfall is a real driver of yield, but only part of the story.** Using each county's
   own rainfall anomaly against its own yield anomaly (the statistically correct way to
   isolate the weather effect from fixed differences between counties — see
   `notebooks/03_analysis.ipynb`), rainfall explains **≈38% of a county's year-to-year maize
   yield swings** (r≈0.62, p≪0.001, n=454). The remaining ~62% is driven by something other
   than rainfall.

3. **ASAL and Eastern Semi-Arid counties are both the lowest-yielding and the most
   volatile.** Their average maize yield (0.40 t/ha) is roughly a quarter of the rest of the
   country's (1.66 t/ha). This is not a visual impression — it holds up under both a Welch's
   t-test (t=22.1) and a non-parametric Mann-Whitney U test (both p≪0.001), run together
   specifically because the yield data is not normally distributed and a single test's
   assumptions shouldn't be taken on faith.

4. **A composite Vulnerability Index — combining low yield (40%), yield volatility (30%),
   and rainfall decline (30%) — produces a 15-county priority shortlist**, led by **Wajir
   (0.98), Samburu (0.90), Marsabit (0.86), Kajiado (0.77) and Tana River (0.76)**. The same
   counties are flagged independently by a plain SQL `HAVING` filter and by the EDA zone
   boxplots — three different methods, one answer.

## Recommendations

1. **Direct the first wave of the next funding cycle to the top 10–15 ranked counties**
   (full list: `data/exports/priority_counties_top15.csv`), starting with Wajir, Samburu,
   Marsabit, Kajiado, Tana River and Isiolo — irrigation infrastructure and drought-tolerant
   seed subsidies are the most directly relevant interventions for this group.
2. **Pair any rainfall/irrigation investment with extension services and input support.**
   Since rainfall explains only ~38% of yield variation, irrigation alone will under-deliver;
   the other ~62% (variety, management, soil, inputs) needs its own support.
3. **Re-run the KPI scorecard and ranking every funding cycle, not as a one-time exercise.**
   Rainfall trends are not static — Mandera's own trend is now slightly positive even though
   it still ranks in the top 10 on yield and volatility — so next cycle's priority list could
   shift, and a static report would miss that.

## Business Impact

- **Targeted, not scattershot:** the ranking concentrates attention on the ~33% of counties
  (top tier of the Vulnerability Index) carrying a disproportionate share of agricultural
  risk, rather than spreading a limited budget evenly across all 47.
- **Defensible in a funding review:** every recommendation above traces to a specific query
  in `sql/queries.sql`, a specific chart in `notebooks/02_eda.ipynb`, or a specific test in
  `notebooks/03_analysis.ipynb` — not a general impression of the data.
- **Repeatable, not one-off:** the KPI scorecard and the Vulnerability Index are both
  defined precisely enough (see `notebooks/03_analysis.ipynb`, §2 and §4) to be recalculated
  every cycle with new data, turning this from a single report into a standing process.

## Limitations

- **Synthetic, illustrative dataset.** This project could not reach FAOSTAT/KNBS/World Bank
  directly from its build environment, so the underlying numbers come from a documented
  generator script built on realistic (but not official) Kenyan agro-climatic patterns. See
  `data/README.md` for the full disclosure. Every figure above should be read as "a realistic
  illustrative number," not an official statistic — the *method* is what would carry over to
  real data, not these specific values.
- **Maize as the common lens.** Cross-county comparison uses maize because it is the one
  crop grown almost everywhere in the dataset; a county whose economy leans on a different
  crop (e.g. a coffee- or tea-heavy highland county) could rank differently under a
  crop-specific lens.
- **Correlation, not proof of causation.** The rainfall-yield relationship is robustly
  statistically significant, but rainfall is one input among several (soil, inputs,
  management) that this dataset does not fully capture.
- **No cost or price data.** The ranking reflects agricultural *need* (low, volatile yield;
  declining rainfall) — it is not a cost-benefit or ROI calculation, which would need input
  prices, crop prices, and intervention costs this dataset does not include.
- **Nairobi/Urban zone excluded from the ranking** — its negligible, noisy peri-urban maize
  sample would otherwise appear artificially "volatile" without representing a genuine
  agricultural economy worth prioritising.
