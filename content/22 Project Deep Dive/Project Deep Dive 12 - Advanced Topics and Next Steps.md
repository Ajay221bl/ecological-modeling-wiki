---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 12"
status: growing
---

# Project Deep Dive 12 - Advanced Topics and Next Steps

> [!summary] In plain words
> What could come next: [[Occupancy Model|occupancy models]], a Bayesian version, [[Generalized Additive Model|GAMs]], other count distributions, abundance, [[Model Averaging|model averaging]], and a design that breaks the [[Confounding|confounding]].

← [[Project Deep Dive 11 - How the Project Changed and Why|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 13 - Glossary|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 12. Advanced topics and what could come next.*

This part goes beyond what your paper does. It explains the methods your Discussion names as next steps, so you can talk about them with confidence.

## 12.1 Detection and occupancy models

Your richness counts mix two processes: whether a species is *present* at a point, and whether it is *detected* when present. An **occupancy model** separates them (MacKenzie et al. 2002). For one species it has two parameters:

- ψ (psi), the probability that the point is **occupied**;

- p, the probability of **detecting** the species on one visit, if it is there.

[[Repeat-Visit Design|Repeated visits]] make this possible. Write a point’s **[[Detection History|detection history]]** as 1 (detected) or 0 (not) for each visit. A history of 1 0 1 has probability ψ × p × (1 − p) × p, because the species must be present and was detected, missed and detected. A history of 0 0 0 has probability ψ(1 − p)<sup>3</sup> + (1 − ψ): either present and missed three times, or absent. Across many points, these histories pin down both ψ and p. Detection can depend on wind, date or observer, and occupancy on habitat.

Your Section [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.6 How much does a single visit miss?|3.6]] numbers show why this matters: most species at a point were detected on only one of three visits, which means p is often low. A **[[Multi-species Occupancy Model|multi-species occupancy model]]**, as Berry et al. (2026) used, fits all species together, lets rare species borrow strength from common ones, and estimates true richness as the sum of occupancy across species (Dorazio and Royle 2005).

## 12.2 A Bayesian version of the model

In **Bayesian** statistics, parameters are given probability distributions. You start with a **prior** (what is plausible before the data), combine it with the likelihood (Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.9 Likelihood and maximum likelihood|4.9]]) using Bayes’ theorem, and get a **posterior** distribution (what is plausible after the data):

posterior ∝ likelihood × prior

The posterior is usually explored by **[[MCMC|Markov chain Monte Carlo]]** (MCMC), which draws thousands of samples of the parameters, and summarized with **[[Credible Interval|credible intervals]]** (Hobbs and Hooten 2015). For your project, the main gain would be honest uncertainty about the property variance σ<sup>2</sup><sub>property</sub>. With only five properties, a likelihood-based estimate of a variance can be unstable, and its uncertainty is hard to express. A Bayesian model gives the whole [[Posterior Distribution|posterior distribution]] of σ<sup>2</sup><sub>property</sub>, and therefore of the “52% explained”, instead of a single number. In R, packages such as brms fit the same model formula in a Bayesian way.

## 12.3 Generalized additive models for curves and space

A **generalized additive model** (GAM) replaces a straight-line effect, β × x, with a smooth curve, f(x), whose wiggliness is estimated from the data and penalized to avoid overfitting (Wood 2017). Two problems in your [[Residual Diagnostics|diagnostics]] point toward GAMs.

- **The hump** in the all-species residuals suggests that some effects are not straight lines on the log scale. Smooth terms for the habitat covariates would let them bend.

- **[[Spatial Autocorrelation|Spatial autocorrelation]]** could be absorbed by a two-dimensional smooth of the coordinates, f(longitude, latitude), which soaks up shared spatial patterns among nearby points.

**Hierarchical GAMs** ([[Hierarchical GAM|HGAMs]]) combine smooths with group structure, for example a shared habitat curve plus property-specific deviations (Pedersen et al. 2019). In R they are fitted with the mgcv package.

## 12.4 Other count distributions

| **Distribution**       | **Variance compared with the mean** | **When to use it**                                                |
|------------------------|-------------------------------------|-------------------------------------------------------------------|
| Poisson                | Equal                               | The default for counts                                            |
| Negative binomial      | Larger ([[Overdispersion\|overdispersion]] only)        | Clumped counts; not useful for your [[Underdispersion\|underdispersed]] data           |
| Generalized Poisson    | Smaller or larger                   | Your sensitivity check (Consul and Jain 1973)                     |
| Conway-Maxwell-Poisson | Smaller or larger                   | Another option for under- or overdispersion; available in glmmTMB |

## 12.5 Abundance instead of richness

Richness counts each species once. **[[N-mixture Model|N-mixture models]]** estimate abundance from repeated counts while accounting for detection (Royle 2004), and could show whether habitat changes how many individuals of each [[Focal Species|focal species]] are present, not only whether they are detected. Your data, with counts by [[Distance Bands|distance band]] on three visits, are the kind such models use.

## 12.6 Model averaging

When no single model is clearly best, as for focal species (M3a w = 0.58, M1 w = 0.24), one option is **model averaging**: combine the estimates from several models, weighting each by its [[Akaike Weight|Akaike weight]] (Burnham and Anderson 2002). MuMIn’s `model.avg()` does this. For your focal results, averaging the tree cover coefficient over the four models that contain it gives a [[Rate Ratio|rate ratio]] of about 0.64 (from ModelSelection_FocalRichness.csv), between those of M3a (0.65) and M1 (0.63), so the conclusion would not change. Model averaging of coefficients has known pitfalls when [[Predictor Variable|predictors]] are correlated or effects are on different scales across models, which is one reason your paper simply reports both models.

## 12.7 Breaking the confounding with design

Statistics cannot separate property from year when every property was surveyed in one year. A design could: survey every property in both years, survey all properties within the same date window, rotate observers among properties, and add more properties so the property variance is better estimated. This is the most important lesson of the project for future fieldwork.

> [!question] Check yourself (Q16)
> A focal species was detected at a point on visits 1 and 3 but not visit 2. In an occupancy model, why does that history tell you that p is less than 1, and why is that information impossible to get from a single visit?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q16|Q16 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[Akaike Weight]], [[Confounding]], [[Credible Interval]], [[Detection History]], [[Distance Bands]], [[Focal Species]], [[Generalized Additive Model]], [[Hierarchical GAM]], [[MCMC]], [[Model Averaging]], [[Multi-species Occupancy Model]], [[N-mixture Model]], [[Occupancy Model]], [[Overdispersion]], [[Posterior Distribution]], [[Predictor Variable]], [[Rate Ratio]], [[Repeat-Visit Design]], [[Residual Diagnostics]], [[Spatial Autocorrelation]], [[Underdispersion]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 11 - How the Project Changed and Why]]
- **Next:** [[Project Deep Dive 13 - Glossary]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
