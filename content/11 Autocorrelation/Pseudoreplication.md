---
type: atomic
tags:
  - autocorrelation
  - flashcards/eco/autocorrelation
description: "Pseudoreplication is treating observations as independent replicates when they are not, which makes the sample look bigger than it is and the standard errors too small."
aliases:
  - "Pseudoreplicates"
  - "Pseudo-replication"
status: seedling
---

# Pseudoreplication

> **You need first:** [[Independence of Observations]] (knowing one result tells you nothing extra about another) · [[Replication]] (repeating a study on separate units) · [[Sampling Unit]] (the thing your conclusions are about)

**In one line:** pseudoreplication is counting the same thing more than once and treating the copies as separate evidence, so your sample looks bigger, and your results more certain, than they really are.

**The picture.** You want to know whether a fertiliser makes trees grow taller. You fertilise one tree, leave one tree alone, and measure each tree 100 times. You don't have 100 replicates per treatment; you have 1. The 100 measurements tell you a lot about *those two trees* and almost nothing about fertiliser. Hurlbert (1984) named this mistake for experiments where samples, not treatments, were replicated ([[Hurlbert 1984]]).

**Build it from zero, with your data.** Your data have two layers of non-independence:

| Layer | Why they're not independent | How the Final Draft handles it |
|---|---|---|
| **Visits within points** (1,128 visits at 376 points) | the same habitat, the same territorial birds and often the same observer on all three visits | combine each point's 3 visits into **one row** (cumulative richness, mean wind, mean sky) |
| **Points within properties** (376 points on 5 properties) | shared management, landscape, survey year, survey dates and often observers | a **[[Random Intercept|random intercept]] for property** |

Treating 1,128 visits as independent would pretend you have about three times as much information as you do. Treating 376 points as independent of their property would make the [[Standard Error|standard errors]] too small. Either way, effects look more certain than they are ([[Project Deep Dive 03 - From Raw Records to One Row per Point]]).

**A small number example (made-up numbers).** Suppose the true spread of richness among *points* gives a standard error of 0.30 for some effect with 376 points. If you wrongly fed in 1,128 visit-rows as if independent, and the visits were close to copies of each other, the software would divide by about √3 more, giving about 0.17: the effect looks almost twice as precise, purely from copying.

**Why it matters.** Too-small standard errors mean confidence intervals that are too narrow, p-values that are too small and false "discoveries" ([[Inflated Type I Error]]). There are spatial and temporal versions too: neighbouring points that share birds and landscape are partly copies of each other ([[Spatial Autocorrelation]], [[Diniz-Filho et al. 2003]]). Your residual [[Moran's I]] of 0.05 shows a small amount of this remains among nearby points.

**Remedies.** Analyse at the level of the true unit (what combining visits does); average subsamples; add a [[Random Effect|random effect]] for the grouping (what the property intercept does, [[Harrison et al. 2018]]); or model the correlation directly ([[Correlation Structure]]).

**Watch out.**
- *"More measurements = more replicates."* Only independent units are replicates.
- *Combining visits isn't throwing data away*: it puts the information at the level your question is about (points).
- *Property isn't replicated within years.* Each property was surveyed in one year, so property and year are tangled no matter how many points you add ([[Why site and year cannot be separated]]).

```r
0.30 / sqrt(3)                                     # about 0.17: false precision from tripling the rows
set.seed(8); n_pt <- 60; pt <- rnorm(n_pt, 0, 1)   # 60 points, each with its own true level
x <- rnorm(n_pt)                                   # a predictor with NO real effect
visits <- data.frame(pt = rep(1:n_pt, each = 3), x = rep(x, each = 3), y = rep(pt, each = 3) + rnorm(3 * n_pt, 0, 0.3))
pts <- aggregate(cbind(x, y) ~ pt, data = visits, FUN = mean)
c(se_visits_as_independent = summary(lm(y ~ x, visits))$coef[2, 2],
  se_one_row_per_point     = summary(lm(y ~ x, pts))$coef[2, 2])   # the first is too small
```

**Use it.** A student measures soil moisture at 10 spots inside each of 2 fields, one grazed and one ungrazed, and reports n = 20 per treatment. (1) What is the real replication? (2) What would fix it?
*Answers:* (1) One field per treatment: n = 1. The 10 spots are subsamples. (2) Survey several grazed and several ungrazed fields, and analyse field means or use a random effect for field.

**Explain it back:** why do three visits to the same point not count as three independent samples?

## Connections
- **Builds on:** [[Independence of Observations]], [[Replication]], [[Sampling Unit]], [[Standard Error]]
- **Leads to:** [[Random Intercept]], [[Random Effect]], [[Inflated Type I Error]], [[Effective Sample Size]], [[Correlation Structure]], [[Repeated Measures]]
- **Used in the project:** [[Project Deep Dive 03 - From Raw Records to One Row per Point]], [[Repeat-Visit Design]], [[Moran's I]], [[Why site and year cannot be separated]]
- **Go deeper:** [[Hurlbert 1984]], [[Diniz-Filho et al. 2003]], [[Harrison et al. 2018]], [[Course Website]]
- **Part of:** [[MOC 13 - Autocorrelation|MOC - Autocorrelation]]

## Flashcards

What is pseudoreplication?
??
Treating non-independent observations as independent replicates, so the sample looks larger and the standard errors too small.
++++

What were the two layers of non-independence in the grassland bird data?
??
Visits within points, and points within properties.
++++

How did the Final Draft deal with each layer?
??
Visits were combined into one row per point; points within properties were handled with a random intercept for property.
++++

What is the consequence of pseudoreplication for inference?
??
Standard errors too small, intervals too narrow, too many false positives.
++++
