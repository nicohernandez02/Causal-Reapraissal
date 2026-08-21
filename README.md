# causal-reappraisal

A reappraisal of **Narasimhan & Weaver (2024)**, *"Polity Size and Local
Government Performance: Evidence from India's Gram Panchayats"*,
American Economic Review 114(11): 3385–3426.

The original paper uses a **fuzzy regression discontinuity** design: villages
with at least 1,000 people in the 1991 census were meant to receive their own
single-village gram panchayat in the 1995 delimitation, while smaller villages
were grouped with neighbours. Compliance was imperfect, so threshold-crossing
acts as an instrument for own-GP assignment.

**What this repo does:** replicates the first stage, stress-tests the
identifying assumptions, and re-estimates the downstream effects under
alternative bandwidth and specification choices.

**Headline result:** the replicated first stage is a bias-corrected coefficient
of **0.286** (robust SE 0.024) against the **0.295** reported in the paper — a
gap of 0.009, well inside one standard error. Crossing the 1,000-person
threshold raises the probability of an own GP by about 29 percentage points,
with t > 11. The first stage is not the weak link.

## Reproducing

```r
# 1. Get the data (see data/README.md) into data/cleandata/
# 2. Render:
quarto render reappraisal_final.qmd
```

Paths resolve through `here::here()`, so the project runs from any location
as long as you open it at the repository root. Dependencies install themselves
on first run: `here`, `tidyverse`, `haven`, `rdrobust`, `rddensity`,
`patchwork`, `knitr`, `kableExtra`.

## Layout

```
reappraisal_final.qmd   the full analysis, code folded by default
data/                   replication data — not tracked, see data/README.md
```

The rendered HTML is not committed; `quarto render` regenerates it.

## Context

Summative assessment for MY457 Causal Inference, LSE, Winter Term 2026.
