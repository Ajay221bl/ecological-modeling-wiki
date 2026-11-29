---
type: atomic
tags:
  - lm-glm
  - flashcards/eco/lm-glm
description: "DHARMa residuals come from simulating many new data sets from the fitted model and recording where each real observation ranks among its simulations; if the model is right, these scaled residuals are uniform between 0 and 1."
aliases:
  - "DHARMa"
  - "Residual Diagnostics with DHARMa"
  - "simulateResiduals()"
  - "Simulation-based residuals"
  - "Scaled quantile residuals"
status: seedling
---

# DHARMa Simulated Residuals

> **You need first:** [[Residual]] (observed minus expected) · [[Simulating Data|Simulation]] (making fake data from a model) · [[Uniform Distribution]] (every value between 0 and 1 equally likely)

**In one line:** for each data point, DHARMa asks the fitted model to make up 250 fake values, then records what fraction of them fall below the real value; if the model is right, those fractions are spread evenly between 0 and 1.

**The picture.** You suspect a die is loaded and have a model of how it behaves. For each real throw, roll the *model* 250 times and see where the real throw ranks among them. If the model is right, the real throw is just one more roll, so it lands at the bottom, middle or top equally often. If real throws keep ranking in the middle, the real die is *less* variable than your model; if they keep ranking at the extremes, it's *more* variable.

**Build it from zero, with your point BK1001.** The best all-species model expects 10.15 species at BK1001; 11 were observed. DHARMa simulates 250 Poisson values around 10.15. In one illustrative set of 250 draws, 138 were below 11 and 33 were exactly 11. Because counts are whole numbers, ties are split at random, so BK1001's scaled residual lies somewhere between 138/250 = **0.55** and 171/250 = **0.68**: a bit above the middle, nothing unusual.

![[Project Deep Dive Fig 6.1.png|700]]
*What to look at:* the observed 11 sits a little right of centre among the 250 simulated counts, so its residual is a little above 0.5.

**Reading the patterns.** For a correct model the residuals are flat (uniform):
- **Bunched around 0.5, avoiding 0 and 1** → [[Underdispersion|underdispersion]] (data less variable than the model).
- **Piled up near 0 and 1** → [[Overdispersion|overdispersion]].
- **Drifting with the predicted value** → a missing curve or predictor.

`plot(simulateResiduals(model, n = 250))` gives two panels. Left, a [[QQ Plot|QQ plot]] against the uniform, with three tests: **KS** (uniformity), **dispersion** and **outliers**. Right, residuals against ranked predictions, with lines that should sit flat at 0.25, 0.5 and 0.75; a significant bend is drawn in red.

**In your project.**

| Check | All species (M3c) | Focal (M3a) |
|---|---|---|
| Dispersion test | significant: underdispersed | significant: underdispersed |
| KS uniformity, p | 0.11 | 0.017 |
| Outlier test, p | 0.1 | 0.82 |
| Quantile test | significant, a **hump** | significant |

![[Project Deep Dive Fig 6.2.png|700]]
*What to look at:* left, points close to the diagonal with a slight S (bunching); right, the red lower and middle lines rise in the middle of the predicted range and fall at both ends.

The hump means the model *under*-predicts richness at mid-range points and *over*-predicts at the extremes. A straight line on the log scale can't bend, so some effect probably levels off; smooth terms in a [[Generalized Additive Model|GAM]] could fix it ([[Project Deep Dive 06 - Checking the Models]]).

**Why simulate at all?** For counts, and especially for [[Mixed Effects Model|mixed models]], it's hard to know what "good" raw or Pearson residuals should look like. Simulated residuals always have the same target, a flat 0-to-1 spread, whatever the model. That's why Harrison et al. and the course labs use DHARMa ([[Harrison et al. 2018]], [[Course Website]]).

**Watch out.**
- *They are not normal residuals.* The target is uniform (flat), not a bell curve.
- *Big n makes tests touchy.* With 376 points, small departures become "significant"; look at the plots and the size of the problem, not only p-values.
- *Random ties:* rerunning with a new seed changes the residuals slightly; set a seed for reproducibility.
- Its Bayesian cousin is the [[Posterior Predictive Check]].

```r
# The core idea in base R: where does the observed 11 fall among 250 Poisson draws around 10.15?
set.seed(3); sims <- rpois(250, 10.15)
c(below = mean(sims < 11), below_or_equal = mean(sims <= 11))   # about 0.54 and 0.66 here; the illustration above gave 0.55 and 0.68 (random draws differ)
# Full DHARMa workflow (needs the DHARMa package):
# library(DHARMa)
# res <- simulateResiduals(m_top, n = 250)
# plot(res); testDispersion(res); testSpatialAutocorrelation(res, x = lon, y = lat)
```

**Use it.** A model's DHARMa residuals pile up near 0 and 1, and the dispersion test is significant. (1) Over- or underdispersion? (2) Would a negative binomial model help?
*Answers:* (1) Overdispersion: real values are too often more extreme than the simulations. (2) Yes, it adds spread. (For your underdispersed models it would not.)

**Explain it back:** if the model is right, why should the real value be equally likely to rank anywhere among its 250 simulations?

## Connections
- **Builds on:** [[Residual]], [[Simulating Data]], [[Uniform Distribution]], [[Randomized Quantile Residuals]], [[Fitted Value]]
- **Leads to:** [[Underdispersion]], [[Overdispersion]], [[QQ Plot]], [[Residual Tests in DHARMa]], [[Moran's I]], [[Generalized Additive Model]], [[Posterior Predictive Check]]
- **Used in the project:** [[Project Deep Dive 06 - Checking the Models]], [[Mixed Effects Model]]
- **Go deeper:** [[Harrison et al. 2018]], [[Course Website]], [[Model Validation]]
- **Part of:** [[MOC 08 - Generalized Linear Models|MOC - Generalized Linear Models]]

## Flashcards

How is a DHARMa residual made?
??
Simulate many responses (e.g. 250) from the fitted model for each observation; the residual is the fraction of simulations below the observed value (ties split at random).
++++

What distribution should DHARMa residuals follow if the model is right?
??
Uniform between 0 and 1 (flat).
++++

What does underdispersion look like in DHARMa residuals?
??
Residuals bunched around 0.5, avoiding 0 and 1 (a slight S in the QQ plot).
++++

What did the hump in the all-species DHARMa plot suggest?
??
Under-prediction at mid-range points and over-prediction at the extremes: some nonlinearity a straight log-scale line misses.
++++
