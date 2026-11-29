---
type: atomic
tags:
  - selection
  - flashcards/eco/selection
description: "An uninformative parameter is an extra term that puts a model within about 2 AIC units of the best one only because the AIC fee is small, while it barely improves the fit; its confidence interval includes 'no effect'."
aliases:
  - "Pretending variables"
  - "Pretending Variables"
  - "Uninformative parameter"
  - "Arnold 2010"
status: seedling
---

# Uninformative Parameters

> **You need first:** [[AIC]] (fit plus a fee of 2 per parameter) · [[Delta AIC]] (Δ: distance behind the best model) · [[Nested Models]] (one model is another plus extra terms)

**In one line:** if you add a useless term to a good model, the new model lands about 2 AIC units behind (or even just ahead by a hair) and *looks* competitive, even though the extra term explains nothing.

**The picture.** A winning team poses for a photo and a passer-by steps into the frame. The passer-by is in the winners' photo, but they didn't help win. A model that is "the best model plus one extra term" will always score close to the best model, because it contains everything that made the best model good. Being close in AIC says nothing about whether the extra term did anything.

**Build it from zero, with numbers.** Adding a parameter can never lower log L, and it costs 2 AIC points. So AIC changes by 2 − 2 × (gain in log L):

| Extra term's gain in log L | Change in AIC | Looks like |
|---|---|---|
| 0 (pure noise) | +2.0 | "within 2, substantial support" |
| 0.5 | +1.0 | "within 2" |
| 1 | 0 | tie |
| 2 | −2 | genuinely better |

A useless term almost always lands at Δ ≈ 2 or just below, exactly where the popular "Δ < 2 means support" rule says to keep it. Anderson and Burnham (2002) warn about this case: model B is model A plus one parameter, Δ ≈ 2, and log L "remains nearly unchanged" ([[Anderson and Burnham 2002]]). Arnold (2010) showed how often it happens in published papers.

**In your project.** For focal species, M3a is M1 plus one term, spatial covariance at 0.81 ha. M3a ranks first, but only 1.8 AICc units ahead (weights 0.58 vs 0.24). The extra term's [[Rate Ratio|rate ratio]] is 1.15 with a 95% interval of **0.99 to 1.34**, which just overlaps 1. Its log L gain is about 1.9 units, so it isn't pure noise, but it sits close to the pattern. That's why your paper says **tree cover**, which is in both models, is the clear focal result, and spatial covariance only a suggestion. For all species there's no such issue: M3c leads by 8.4 units and all three habitat terms have intervals that exclude 1 ([[Project Deep Dive 05 - Choosing Among Models with AICc]]).

**How to spot one.** (1) A model near the top is another top model plus one term. (2) Its log L is nearly the same as the smaller model's. (3) The extra coefficient's interval includes zero (rate ratio 1). If all three hold, don't count it as support for that variable, including in [[Relative Variable Importance]].

**Watch out.**
- *"Every model within 2 units is competitive."* Not if it's the best model plus a passenger.
- *"Ranked first, so the extra term matters."* Even ranking first by a hair doesn't prove it: check the interval.
- *Report it, don't hide it.* Show the model, then explain why the extra term isn't supported.

```r
set.seed(12); x <- runif(80); noise <- rnorm(80); y <- rpois(80, exp(1 + x))
m  <- glm(y ~ x, family = poisson); mp <- glm(y ~ x + noise, family = poisson)
round(c(logL_gain = as.numeric(logLik(mp) - logLik(m)), delta_AIC = AIC(mp) - AIC(m)), 2)   # tiny gain, Delta about 1.9
round(confint.default(mp)["noise", ], 2)                    # interval includes 0: uninformative
aicc_corr <- function(K, n) 2 * K * (K + 1) / (n - K - 1)
gain <- ((860.6 - aicc_corr(6, 376)) - (858.8 - aicc_corr(7, 376)) + 2) / 2; round(gain, 1)   # focal M3a vs M1: about 1.9
```

**Use it.** The best model has log L = −120.0, K = 3 (AIC 246.0). A second model adds `noise` and reaches log L = −119.8. (1) Its AIC? (2) Its Δ? (3) Is `noise` supported?
*Answers:* (1) 239.6 + 8 = 247.6. (2) 1.6. (3) No: log L improved by only 0.2, so the model is close only because it contains the best model.

**Explain it back:** why does adding a pure-noise variable to a good model land it about 2 AIC units behind, not 10?

## Connections
- **Builds on:** [[AIC]], [[Delta AIC]], [[Nested Models]], [[Log-likelihood]], [[Number of Parameters]], [[Regression Coefficient]]
- **Leads to:** [[Model Ranking Tables]], [[Relative Variable Importance]], [[Confidence Set of Models]], [[Akaike Weight]]
- **Used in the project:** [[Project Deep Dive 05 - Choosing Among Models with AICc]], [[Rate Ratio]], [[AICc]]
- **Go deeper:** [[Anderson and Burnham 2002]], [[Course Website]]
- **Part of:** [[MOC 10 - Model Selection|MOC - Model Selection]]

## Flashcards

What is an uninformative (pretending) parameter?
??
An extra term that puts a model within about 2 AIC units of the best only because the penalty is small, while barely improving log L.
++++

Why does a pure-noise term land at about ΔAIC = 2?
??
It adds 2 to the penalty and raises log L by almost nothing, so AIC rises by about 2.
++++

What are the three signs of an uninformative parameter?
??
The model is a top model plus one term; log L is nearly unchanged; the extra coefficient's interval includes zero (rate ratio 1).
++++

Which project result is close to the uninformative-parameter pattern?
??
Focal species: M3a = M1 + spatial covariance at 0.81 ha, 1.8 AICc ahead, rate ratio 1.15 (0.99 to 1.34).
++++
