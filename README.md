# polity-size-rd-reappraisal

A fuzzy regression-discontinuity reappraisal of Narasimhan & Weaver's (2024)
paper on India's gram panchayat delimitation, replicating its first stage and
stress-testing the design that identifies it.

> Narasimhan, S. & Weaver, J. (2024). "Polity Size and Local Government
> Performance: Evidence from India's Gram Panchayats." *American Economic
> Review*, 114(11): 3385–3426.

**The design.** In Uttar Pradesh's 1995 delimitation of gram panchayats (GPs)
— the lowest tier of rural local government — villages with at least 1,000
people in the 1991 census were meant to get their own, single-village GP;
smaller villages were folded into a shared, multi-village GP. Compliance was
imperfect, so the paper treats crossing the 1,000-person threshold as an
instrument for own-GP assignment: a fuzzy RD/IV design, with 1991 village
population (centred at 1,000) as the running variable.

**What this repo does:** re-estimates the first stage from the replication
data, checks the two assumptions a fuzzy RD lives or dies on — no manipulation
of the running variable, no discontinuity in pre-treatment covariates — and
then runs it through placebo cutoffs, a bandwidth grid, and a set of symmetric
windows to see how much of the result is choice-dependent.

![Placebo cutoff test: the true 1,000-person threshold against eight false ones](outputs/figures/03_placebo_cutoff_test.png)

## Headline result

The replicated first stage — bias-corrected estimate, triangular kernel,
MSE-optimal bandwidth (≈119 persons) — is **0.330** (robust SE 0.024,
t = 13.9, p < 0.001), against the paper's reported **0.295**: a gap of 0.035,
about 1.5 standard errors. Substantively that's the same story as the paper —
crossing 1,000 persons raises the probability of an own GP by close to a third
— but the gap itself is real, not "well within one SE."

All numbers in this README are taken from `outputs/tables/*.csv` and
cross-checked against the committed `outputs/reappraisal_final.html`. The
`.qmd`'s own written discussion section states different figures (a 0.286
estimate, a 0.009 gap) that do not match its own code, or these outputs — see
[the note below](#a-note-on-the-discrepancy-between-the-write-up-and-the-numbers).

## What was done

**First stage.** The filtered sample (non-compliant districts excluded)
contains 80,157 villages — 49,276 below the 1,000-person threshold, 30,881
above it. Averaged over the whole sample, `P(own GP)` is 2.2% below the cutoff
and 65.5% above it; restricted to villages within ±200 persons of the
threshold — the region the local RD estimate actually draws on — it's 6.5%
below and 54.9% above (n = 7,669 vs. 6,098). The RD estimate of 0.330 is the
trend-adjusted version of that same jump. A continuous-outcome specification
confirms the mechanism runs the intended way: GP population drops by about 409
persons (1991 census) and 741 persons (2011 census) once a village crosses
1,000 — villages above the threshold end up in smaller, single-village GPs.
Excluding non-compliant districts sharpens the instrument as expected: the
unfiltered estimate is 0.282 (SE 0.024) versus 0.330 (SE 0.024) filtered.

**Validity checks.**
- *Manipulation of the running variable* — a Cattaneo-Jansson-Ma density test
  does not reject continuity at the cutoff (p = 0.82). The running variable
  does show heavy heaping: 80,157 villages take only 5,465 distinct population
  values, and the modal value (400 persons) alone accounts for 96 villages —
  but that reads as census rounding, not sorting specifically around 1,000.
- *Pre-treatment balance* — neither SC nor ST population share (1991 census)
  shows a significant discontinuity at the cutoff (p = 0.13 and p = 0.56).

**Robustness.**
- *Placebo cutoffs* (800–1200, excluding 1000) — most are null, but three are
  not: 900 (−0.050, p < 0.001), 1050 (−0.082, p = 0.02) and 1100 (−0.070,
  p = 0.01), while 1150 and 1200 return to insignificance. The `.qmd`'s
  discussion proposes a specific mechanism for this pattern (compliers near
  1,000 contaminating nearby placebo windows); that account isn't
  independently verified here, so the placebo test is best read as "mostly,
  not uniformly, clean" rather than a clean pass.
- *Bandwidth sensitivity* (50–500 persons, step 25) — the estimate is fairly
  stable between roughly 75 and 200 persons, then drifts up toward ~0.39 at
  the widest bandwidths, which is consistent with sticking to the MSE-optimal
  choice (≈119 persons) rather than an arbitrarily wide window.
- *Symmetric windows* (±50 / ±100 / ±200 persons) — estimates rise
  monotonically with window width: 0.268 (n = 3,381) → 0.328 (n = 6,800) →
  0.374 (n = 13,767) — the same drift seen in the bandwidth grid, from a
  different angle.
- *Mass points* — turning `rdrobust`'s mass-point adjustment on or off moves
  the estimate by only 0.0015, about 4% of the 0.035 gap to the paper's
  reported value. Census rounding is not the main source of the discrepancy.

The six-panel Figure 1 replication (`06_rd_bin_panels_2011.png`) adds one more
diagnostic: binning the effect by GP-population range shows a sharp, precisely
estimated jump only in the bin nearest the 1,000-person threshold, in both the
1991 and 2011 census rounds, with every bin further out flat at zero — the
effect is localized exactly where the design says it should be.

### A note on the discrepancy between the write-up and the numbers

`reappraisal_final.qmd` opens with a five-section prose discussion (research
design, replication, validity, robustness, limitations), followed by the R
code that actually produces the tables and figures. The two disagree on
specifics: the prose cites a 0.286 first-stage estimate, 95,426 observations,
and placebo estimates of "−0.087 to −0.097" at 1050–1150; the code — and the
committed `outputs/reappraisal_final.html` and `outputs/tables/*.csv` —
produce 0.330, 80,157 observations, and a placebo pattern that includes a
significant result at 900 and an insignificant one at 1150. This README uses
the latter throughout, since that's what the committed, re-checkable outputs
actually show. Whoever revises this repo next should either regenerate the
prose from the current code's output or reconcile which version is meant to be
the submitted one.

## Layout

```
reappraisal_final.qmd            the analysis source: prose discussion + R code, in one document
_quarto.yml                      renders into outputs/
outputs/reappraisal_final.html   the full rendered document, everything embedded
outputs/figures/                 six plots extracted from the render, as PNG
outputs/tables/                  twelve result tables extracted from the render, as CSV
data/                            replication data — not tracked, see data/README.md
```

| Figure | What it shows |
|---|---|
| `01_density_continuity_test` | McCrary-style density test at the 1,000-person cutoff |
| `02_rd_estimate_plot` | currently a byte-for-byte duplicate of `01` — a figure-extraction bug, not a distinct plot (see hygiene notes) |
| `03_placebo_cutoff_test` | the true cutoff vs. eight false ones |
| `04_bandwidth_sensitivity` | how the estimate moves with the bandwidth |
| `05_symmetric_window_analysis` | the estimate within ±50/±100/±200-person windows |
| `06_rd_bin_panels_2011` | the full six-panel Figure 1 replication — both 1991 and 2011 census rounds, despite the filename |

## Reading the result

`outputs/reappraisal_final.html` is the rendered analysis — a single
self-contained document with every table and figure embedded, code folded by
default. It's committed on purpose: the replication data are licensed and not
included here, so nobody can re-render the document, and this HTML is the only
complete, readable evidence of what the analysis found.

GitHub will not preview HTML inline. Download it, or open it through
[htmlpreview](https://htmlpreview.github.io/).

## Reproducing

```r
# 1. Get the replication data (see data/README.md) into data/cleandata/
# 2. Render:
quarto render reappraisal_final.qmd
```

Paths resolve through `here::here()`, so the project runs from any location as
long as it's opened at the repository root. The first code chunk installs its
own dependencies on first run: `here`, `tidyverse`, `haven`, `rdrobust`,
`rddensity`, `patchwork`, `knitr`, `kableExtra`.

## Context

Summative assessment for MY457 Causal Inference, LSE, Winter Term 2026.
