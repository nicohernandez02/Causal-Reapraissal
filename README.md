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

![Density continuity at the 1,000-person cutoff](outputs/figures/01_density_continuity_test.png)

## Reading the result

`outputs/reappraisal_final.html` is the rendered analysis — a single self-contained
document with every table and figure embedded, code folded by default.
It is committed on purpose: the replication data are licensed and not
included here, so nobody can re-render it, and the rendered document is
the only readable evidence of what the analysis found.

GitHub will not preview HTML inline. Download it, or open it through
[htmlpreview](https://htmlpreview.github.io/).

## Re-rendering it yourself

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
reappraisal_final.qmd        the analysis source
_quarto.yml                  renders into outputs/
outputs/figures/             six plots, as PNG
outputs/tables/              twelve result tables, as CSV
outputs/reappraisal_final.html   the full document, everything embedded
data/                        replication data — not tracked, see data/README.md
```

Figures and tables are extracted from the rendered document so they show
up directly on GitHub: PNGs display inline and CSVs render as tables. The
HTML holds the same results with the narrative around them.

| Figure | What it shows |
|---|---|
| `01_density_continuity_test` | McCrary-style density test at the 1,000-person cutoff |
| `02_rd_estimate_plot` | the RD estimate |
| `03_placebo_cutoff_test` | estimates at cutoffs where nothing should happen |
| `04_bandwidth_sensitivity` | how the estimate moves with the bandwidth |
| `05_symmetric_window_analysis` | symmetric windows around the threshold |
| `06_rd_bin_panels_2011` | binned RD panels, 2011 census window |

## Context

Summative assessment for MY457 Causal Inference, LSE, Winter Term 2026.
