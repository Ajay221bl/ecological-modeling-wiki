---
type: atomic
tags:
  - mixed
  - flashcards/eco/mixed
description: "A random intercept gives each group (here, each property) its own baseline, drawn from a normal distribution around the overall intercept, while all groups share the same slopes."
aliases:
  - "Random intercepts"
  - "Varying intercept"
  - "(1 | group)"
  - "Random intercept model"
status: seedling
---

# Random Intercept

> **You need first:** [[Intercept]] (the model's baseline value) · [[Random Effect]] (group differences treated as draws from a distribution) · [[Normal Distribution]] (the bell curve)

**In one line:** a random intercept lets every group start from its own baseline, shifted up or down from the overall average, while the effects of the predictors (the slopes) stay the same for every group.

**The picture.** Five schools give the same reading course. Some schools start with stronger readers, some weaker, but the course adds about the same amount everywhere. Draw it and you get five parallel lines at different heights. The heights are the random intercepts; the shared slope is the course effect. "Random" doesn't mean haphazard: it means we treat the five schools as a sample from all the schools that could exist, and we estimate how much schools *in general* differ.

**Build it from zero, with your numbers.** Your model for point i on property j is log(λᵢⱼ) = β₀ + (habitat, wind and sky effects) + uⱼ, with uⱼ ~ Normal(0, σ²). Each property gets one number uⱼ, and because of the [[Log Link|log link]] it *multiplies* expected richness by exp(uⱼ). In the best all-species model (M3c), σ² = 0.0081, so σ = 0.090. About 95% of properties would then lie within ±1.96 × 0.090 = ±0.18 on the log scale, that is between ×0.84 and ×1.19 of average. The five predicted multipliers (PropertyEffects.csv):

| Property | BK | CR | DC | HB | HO |
|---|---|---|---|---|---|
| All species, M3c | 0.89 | 1.11 | 1.03 | 1.06 | 0.93 |
| Focal species, M3a | 1.44 | 0.98 | 0.94 | 0.65 | 1.20 |

In R it's written `(1|Site)`: "1" means intercept and "| Site" means "a different one for each Site".

![[Project Deep Dive Fig 4.4.png|700]]
*What to look at:* five curves with the same shape, each shifted by its property's multiplier. Same slope, different baseline.

**Why your models need it.** Points on the same property share management, landscape, survey year, survey dates and often observers, so they are more alike than points on different properties. Treat all 376 as independent and the [[Standard Error|standard errors]] come out too small ([[Pseudoreplication]]). The random intercept soaks up those shared property differences. And its variance gave you your second headline: σ² fell from 0.0169 in the null model to 0.0081 with habitat, so habitat explained 1 − 0.0081/0.0169 = **52%** of the among-property variation (58% for focal species, 0.216 to 0.090).

**Watch out.**
- *A random intercept assumes the same slope in every group.* If tree cover hurt focal birds more on some properties than others, you'd need a [[Random Slope|random slope]].
- *`ranef()` vs `coef()`:* `ranef()` gives the deviations uⱼ; `coef()` adds them to the fixed effects.
- *The estimates are pulled toward average* ([[Partial Pooling]]), so they are not the same as each property's raw mean.
- *Five properties is few* for estimating a variance, so "52%" is rough: say "roughly half" ([[How Many Levels for a Random Effect]]).
- *It can't say why* properties differ: year, dates, observers and management are all bundled into uⱼ ([[Why site and year cannot be separated]]).

```r
sigma2 <- 0.0081; s <- sqrt(sigma2); s                    # 0.090
exp(c(-1.96, 1.96) * s)                                   # 0.84 1.19: range for 95% of properties
1 - 0.0081 / 0.0169; 1 - 0.090 / 0.216                    # 0.52 and 0.58: share removed by habitat
library(lme4)
m <- lmer(Reaction ~ Days + (1 | Subject), data = sleepstudy)
round(head(coef(m)$Subject, 3), 1)                        # intercepts differ, the slope is identical
```

**Use it.** In the focal null model M0, σ² = 0.216. (1) What is σ? (2) Between what multipliers would about 95% of properties lie? (3) Why is this range much wider than for all species?
*Answers:* (1) √0.216 = 0.465. (2) exp(±1.96 × 0.465) = ×0.40 to ×2.49. (3) Focal richness differs much more among properties (Bald Knob 1.64 vs Holla Bend 0.35 on average), largely because of tree cover.

**Explain it back:** what does a random intercept assume is the same across properties, and what does it let differ?

## Connections
- **Builds on:** [[Intercept]], [[Random Effect]], [[Normal Distribution]], [[Log Link]], [[Fixed Effect]], [[Deviation]]
- **Leads to:** [[Partial Pooling]], [[Random Slope]], [[Intraclass Correlation]], [[Compound Symmetry]], [[How Many Levels for a Random Effect]], [[Variance Components]]
- **Why it matters:** [[Pseudoreplication]], [[Standard Error]], [[Why site and year cannot be separated]]
- **Used in the project:** [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Project Deep Dive 07 - Every Result Explained]]
- **Go deeper:** [[Harrison et al. 2018]]
- **Part of:** [[MOC 14 - Mixed Models|MOC - Mixed Models]], molecular note [[Random Intercept vs Random Slope]]

## Flashcards

What does a random intercept let vary, and what does it keep the same?
??
Each group's baseline varies (drawn from a normal distribution); the slopes are shared by all groups.
++++

How is `(1|Site)` read?
??
A separate intercept for each level of Site, treated as a random effect.
++++

In a log-link model, what does a property's random intercept u do to expected richness?
??
Multiplies it by exp(u).
++++

How did the project measure how much of the property differences habitat explained?
??
By the drop in the random-intercept variance from the null model to the habitat model: 1 − 0.0081/0.0169 = 52% (all species).
++++
