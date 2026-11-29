---
type: atomic
tags:
  - lm-glm
  - flashcards/eco/lm-glm
description: "Underdispersion means counts vary less than the model expects, for a Poisson model a variance smaller than the mean (dispersion ratio below 1); it makes standard errors too large, so intervals are conservative."
aliases:
  - "Underdispersed"
status: seedling
---

# Underdispersion

> **You need first:** [[Poisson Distribution]] (a count model whose variance equals its mean) · [[Variance]] (how spread out values are) · [[Mean-Variance Relationship]] (how a model ties spread to the average)

**In one line:** underdispersion is when your counts are *more regular* than the model expects; for a Poisson model, the variance is smaller than the mean, so the dispersion ratio is below 1.

**The picture.** Random arrivals, like raindrops on a paving stone, follow a Poisson pattern: some minutes get many, some few. Buses on a strict timetable arrive far more regularly than that. Counts that come out "too regular" are underdispersed. The opposite, counts that are too clumpy, is [[Overdispersion|overdispersion]].

**Build it from zero: why richness is naturally underdispersed.** Richness adds up yes-or-no outcomes: species A is found or not, species B is found or not, and each counts at most once. If each of S species is found with probability p, independently, then mean = S × p and variance = S × p × (1 − p), which is **always smaller than the mean**. Example: 20 possible species, each found with probability 0.5. Mean = 10, variance = 20 × 0.5 × 0.5 = 5, ratio 0.5. The ceiling (a point can't hold more species than the regional pool) squeezes the spread.

**In your project.** The *dispersion ratio* compares the spread the model sees with the spread it expects; a Poisson model expects 1.

| | All species (M3c) | Focal species (M3a) |
|---|---|---|
| Dispersion ratio, `check_overdispersion()` | **0.73** (p < 0.001) | **0.61** (p < 0.001) |
| Classical ratio: Σ Pearson residual² / (376 − 7) | 0.74 | 0.69 |
| Generalized Poisson refit: estimated variance / mean | 0.74 | 0.78 |

Both best models are clearly underdispersed: the counts vary about three quarters as much as a Poisson model assumes ([[Project Deep Dive 06 - Checking the Models]]).

![[Project Deep Dive Fig 4.2.png|700]]
*What to look at:* the bars (real Dark Corner richness) are bunched more tightly around the middle than the orange Poisson curve with the same mean.

**What it does, and what you did about it.** A Poisson model assumes variance = mean. When the true variance is smaller, the model *overstates* uncertainty: [[Standard Error|standard errors]] come out too large and confidence intervals too wide. So your results are **conservative**: an effect whose interval excludes 1 even under this cautious model is, if anything, more certain than it looks. To be sure underdispersion didn't change the story, the script refit all 16 models as **generalized Poisson** (glmmTMB `genpois`), which has an extra dispersion parameter. The rankings and conclusions did not change, so the paper keeps Poisson and reports the refit as a [[Sensitivity Analysis|sensitivity analysis]].

**Watch out.**
- *"No overdispersion, so all is fine."* A ratio well below 1 still means the variance model is wrong, just in the cautious direction.
- *A negative binomial model won't help*: it can only *add* spread. Use generalized Poisson, Conway-Maxwell-Poisson (`compois`) or [[Quasi-Poisson]].
- *Raw data can look overdispersed while the model is underdispersed.* Pooled over all 376 points, the raw variance/mean ratio for all species is 1.10, because points also differ by property and habitat. What matters is the spread *left after* the model, which is 0.73.

```r
S <- 20; p <- 0.5; c(mean = S * p, var = S * p * (1 - p))            # 10 and 5: ratio 0.5
set.seed(2); rich <- rbinom(376, 20, 0.55)                             # richness-like counts with a ceiling of 20
m <- glm(rich ~ 1, family = poisson)
sum(resid(m, "pearson")^2) / df.residual(m)                            # about 0.5: underdispersed
set.seed(19); clutch <- rbinom(300, 6, 0.75)                           # clutch sizes: mean 4.5, never above 6
c(mean = mean(clutch), var = var(clutch))
```

**Use it.** A model has a dispersion ratio of 0.6 and a rate ratio of 0.65 with a 95% interval of 0.56 to 0.75. (1) Is the true interval likely wider or narrower? (2) Does underdispersion threaten the conclusion that the effect is real?
*Answers:* (1) Narrower, because the Poisson model overstates the uncertainty. (2) No: the interval already excludes 1 under the cautious model.

**Explain it back:** why can't a point's species count vary as much as a Poisson model expects?

## Connections
- **Builds on:** [[Poisson Distribution]], [[Variance]], [[Mean-Variance Relationship]], [[Dispersion Parameter]]
- **Leads to:** [[Overdispersion]], [[Quasi-Poisson]], [[Standard Error]], [[Sensitivity Analysis]], [[DHARMa Simulated Residuals]], [[check_overdispersion()]]
- **Used in the project:** [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Project Deep Dive 06 - Checking the Models]], [[Species Richness]]
- **Go deeper:** [[Zuur et al. 2009 Ch9]], [[Harrison et al. 2018]]
- **Part of:** [[MOC 08 - Generalized Linear Models|MOC - Generalized Linear Models]]

## Flashcards

What is underdispersion in a Poisson model?
??
The counts' variance is smaller than their mean: dispersion ratio below 1.
++++

Why is species richness naturally underdispersed?
??
It is a sum of yes/no detections, each species counting at most once, so variance Σp(1−p) is less than the mean Σp.
++++

What does underdispersion do to Poisson confidence intervals?
??
Makes them too wide (standard errors too large): the results are conservative.
++++

What were the project's dispersion ratios, and how was the problem checked?
??
0.73 (all) and 0.61 (focal); all models were refit as generalized Poisson, and the rankings and conclusions did not change.
++++
