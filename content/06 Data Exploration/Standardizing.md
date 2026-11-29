---
type: atomic
tags:
  - exploration
  - flashcards/eco/exploration
description: "Standardizing turns each value into a z-score, (value − mean) / SD, so every predictor is measured in "standard deviations from average" and their effects can be compared."
aliases:
  - "Standardization"
  - "Standardizing Predictors"
  - "z-score"
  - "scale()"
  - "Standardised predictor"
  - "standardize"
  - "standardized"
  - "standardised"
  - "centering and scaling"
  - "z-scores"
status: seedling
---

# Standardizing

> **You need first:** [[Mean]] (the average) · [[Standard Deviation]] (the typical distance of values from the average) · [[Predictor Variable]] (an input the model uses to explain the response)

**In one line:** standardizing re-measures a variable in "standard deviations from its average", z = (x − mean) / SD, so a value of 0 is average and +1 is one SD above.

**The picture.** A test score of 72 means little on its own: was the test out of 80 or out of 200? "One and a half standard deviations above the class average" tells you where the student stands, whatever the test was out of. Standardizing does the same for predictors that are measured on wildly different scales.

**Build it from zero, with your numbers.** Tree cover within 50 m runs from 0 to 100%, with mean 36.4% and SD 34.8 percentage points across your 376 points. Spatial covariance at 65.61 ha runs from about −1,007 to +181 covariance units (mean −220, SD 243). A slope "per unit" would mean per 1% of tree cover for one and per 1 covariance unit for the other, which can't be compared. Turn them into z-scores:

| Point's tree cover | z = (x − 36.4) / 34.8 | Meaning |
|---|---|---|
| 0% | −1.05 | about one SD less tree than average |
| 36.4% | 0 | exactly average |
| 71% | +0.99 | about one SD more tree than average |
| 100% | +1.83 | almost two SD above average |

Now every habitat effect is "per SD", and the rate ratios in your paper (tree 0.65 for focal species; spatial covariance 0.94 and scrub 1.05 for all species) are directly comparable ([[Rate Ratio]]).

**Why do it.** Three reasons. Effects become comparable across predictors. The intercept becomes the expected value at an *average* point, which is meaningful, instead of at "0% tree and 0 covariance". And model fitting is more stable when predictors are on similar scales, which helps [[glmer()]] converge.

**Converting back to real units.** "Per SD" depends on how spread out *your* data are. One SD of tree cover is 34.8 points, so per 10 points of tree cover the focal rate ratio is 0.65^(10/34.8) = 0.88, about 12% fewer. When you speak, give both: "35% fewer focal species per SD of tree cover, that is, per 35 percentage points". Wind and sky were *not* standardized in your models, so their effects are per one step of the mean code.

**Watch out.**
- *"Standardizing makes data normal."* No. It slides and stretches the scale; the shape of the distribution is unchanged.
- *New data must use the original mean and SD*, not their own, or the z-scores mean something different.
- *Your script standardizes twice* (visit table and point table); the models use the point-table values, so "one SD" means one SD across the 376 points.
- `scale()` returns a one-column matrix with the mean and SD stored as attributes. Wrap it in `as.numeric()` when storing it in a [[Data Frame|data frame]].

```r
tree <- c(0, 36.4, 71, 100)
(tree - 36.4) / 34.8                       # -1.05  0.00  0.99  1.83
0.65^(10 / 34.8)                           # 0.88: focal rate ratio per 10 points of tree cover
z <- scale(c(10, 20, 30, 40, 50)); as.vector(z); attributes(z)[c("scaled:center", "scaled:scale")]
set.seed(18); x <- rnorm(50, 30, 15); y <- 5 + 0.2 * x + rnorm(50)
b_z <- coef(lm(y ~ scale(x)))[2]
c(per_sd = b_z, per_unit = b_z / sd(x), direct = coef(lm(y ~ x))[2])   # per-SD slope / SD = per-unit slope
```

**Use it.** Scrub cover has mean 7.5% and SD 20 points; its all-species rate ratio is 1.05 per SD. (1) What is the z-score of a point with 47.5% scrub? (2) What is the rate ratio per 10 points of scrub?
*Answers:* (1) (47.5 − 7.5) / 20 = +2.0. (2) 1.05^(10/20) = 1.025, about 2.5% more species.

**Explain it back:** why does "per SD" make the tree-cover effect and the spatial-covariance effect comparable when their raw units are completely different?

## Connections
- **Builds on:** [[Mean]], [[Standard Deviation]], [[Predictor Variable]], [[Centering]], [[Scaling Predictors]], [[Deviation]]
- **Leads to:** [[Rate Ratio]], [[Effect Size]], [[Weakly Informative Prior]], [[GLMM]], [[Dummy Coding]], [[Standard Normal Distribution]]
- **Used in the project:** [[Project Deep Dive 03 - From Raw Records to One Row per Point]], [[Project Deep Dive 07 - Every Result Explained]]
- **Part of:** [[MOC 04 - Data Exploration|MOC - Data Exploration]], molecular note [[Centering, Scaling and Standardizing]]

## Flashcards

What is a z-score?
??
(value − mean) / standard deviation: how many SDs a value lies from the average.
++++

What is one SD of tree cover within 50 m in the project, and why does it matter?
??
34.8 (about 35) percentage points; "per SD" effects mean per 35 points of tree cover in this data set.
++++

Does standardizing change the shape of a distribution?
??
No. Only its location and scale.
++++

How do you convert a per-SD rate ratio to a per-k-units rate ratio?
??
Raise it to the power k / SD, e.g. 0.65^(10/34.8) = 0.88 per 10 points of tree cover.
++++
