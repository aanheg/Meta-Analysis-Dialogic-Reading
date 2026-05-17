# Meta-Analysis of Dialogic Reading Interventions in Early Childhood
 - project worked on & completed in Dec 2025.

A three-level meta-analytic regression examining whether dialogic reading interventions produce larger improvements in children's language and literacy outcomes than conventional shared reading approaches.

**Tools:** R · metafor · ggplot2 · dplyr  
**Methods:** Three-level meta-analytic regression (rma.mv), leave-one-study-out sensitivity analysis, Egger's test, trim-and-fill, publication bias diagnostics  
**Data:** 316 effect sizes nested within 54 studies (Hedges *g*)

---

## Research Questions

1. Do dialogic reading interventions produce larger improvements in children's language and literacy skills than non-dialogic reading interventions?
2. Do these effects vary systematically by age group, outcome domain, implementer (parent, teacher, researcher), socioeconomic status, intervention duration, or follow-up timing?

---

## Methods Summary

| Stage | Approach |
|---|---|
| Baseline | Simple random-effects model (all 316 effects treated as independent) |
| Primary model | Three-level rma.mv with random intercepts at study and effect levels |
| Moderator analysis | Multivariable three-level model: dialogic status, age, follow-up, duration (centered), outcome domain, experimenter, SES |
| Interaction models | Dialogic × age, dialogic × outcome domain, dialogic × follow-up |
| Sensitivity | Leave-one-study-out (full and trimmed datasets), influential study exclusion, missing-data imputation |
| Publication bias | Funnel plot, Egger's regression test, trim-and-fill, small vs large study subgroup analysis, log-N meta-regression |

---

## Key Findings

- Shared reading interventions show small to moderate positive effects on language/literacy outcomes (pooled *g* ≈ 0.24–0.35 across model specifications)
- Dialogic reading shows a small estimated advantage (~0.17 SD) over non-dialogic approaches, but confidence intervals include zero and the effect is sensitive to one influential study (Study 6)
- No moderator (age group, outcome domain, experimenter type, SES, duration, follow-up) shows a clearly non-zero effect after full adjustment
- Funnel plot asymmetry detected (Egger *p* = .003); trim-and-fill imputes zero missing studies, suggesting heterogeneity rather than simple suppression of null results drives the asymmetry

---

## Repository Structure

```
meta-analysis-dialogic-reading/
│
├── dialogic_reading_meta_analysis.Rmd   # Full analysis code (R Markdown)
├── dialogic_reading_meta_analysis_report.pdf  # Rendered output report
├── data/
│   └── reading.csv                      # Effect size dataset (place here to reproduce)
└── README.md
```

---

## Reproducing the Analysis

1. Clone the repository
2. Place `reading.csv` in the `data/` folder
3. Open `dialogic_reading_meta_analysis.Rmd` in RStudio
4. Install required packages if needed:

```r
install.packages(c("metafor", "ggplot2", "dplyr"))
```

5. Knit to PDF or HTML

> **Note on data:** The `reading.csv` dataset is derived from a published meta-analysis and is not included in this repository for licensing reasons. The analysis code and rendered report are fully available.

---

## Dependencies

| Package | Version tested | Purpose |
|---|---|---|
| metafor | ≥ 4.0 | Meta-analytic modelling (rma, rma.mv) |
| ggplot2 | ≥ 3.4 | Visualization |
| dplyr | ≥ 1.1 | Data wrangling |

---

## Context

This project was completed as part of statistical consulting work at the Indiana Statistical Consulting Center (ISCC), Indiana University Bloomington. The analysis was conducted for an education research client evaluating the evidence base for dialogic reading programs in early childhood settings.
