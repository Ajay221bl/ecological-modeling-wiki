---
type: atomic
tags:
  - selection
  - flashcards/eco/selection
description: "An Akaike weight turns each model's ΔAIC into its share of the support in the model set, w = exp(−Δ/2) / Σ exp(−Δ/2); weights add to 1 and read as the chance a model is the best of the set."
aliases:
  - "Akaike weights"
  - "Model weight"
  - "AIC weight"
  - "wᵢ"
  - "AICc weight"
  - "Delta AIC and Akaike Weights"
  - "model weights"
status: seedling
---

# Akaike Weight

> **You need first:** [[AIC]] (lower is better) · [[Delta AIC]] (Δ: how far each model is behind the best) · [[Exponential Function]] (exp(), which turns differences into ratios)

**In one line:** an Akaike weight is each model's slice of the evidence pie: Δ values are turned into relative likelihoods, exp(−Δ/2), and then divided by their total so all the slices add up to 1.

**The picture.** A pie shared among the models in your set. The best model always gets the biggest slice. A model 2 units behind gets a noticeably smaller slice, and one 10 units behind gets crumbs. The size of a slice depends on who else is at the table: bring another guest and every slice shrinks.

**Build it from zero, with your numbers (all species).** The eight ΔAICc values were 0 (M3c), 8.389, 8.825, 10.147, 12.192, 21.014, 29.459 and 31.189.

| Step | What you do | Result |
|---|---|---|
| 1. Relative likelihood | exp(−Δ/2) for each model | 1, 0.0151, 0.0121, 0.0063, 0.0023, and three below 0.0001 |
| 2. Add them up | 1 + 0.0151 + 0.0121 + … | 1.0357 |
| 3. Divide each by the total | 1 / 1.0357 | **M3c: w = 0.97** |

For focal species the top two were close: M3a (Δ = 0) w = 0.58, M1 (Δ = 1.8) w = 0.24, then M3b and M3c 0.09 each. Two models sharing the pie is why your paper says the best *model* for focal species is unclear, even though tree cover is clearly important ([[Project Deep Dive 05 - Choosing Among Models with AICc]]).

![[Project Deep Dive Fig 5.1.png|700]]
*What to look at:* all species has one tall bar (M3c); focal species splits the weight between M3a and M1, both of which contain tree cover.

**Why exp(−Δ/2)?** AIC is −2 × log-likelihood plus a penalty, so dividing a Δ by −2 brings it back to the log-likelihood scale, and exp() turns a log difference into a ratio. exp(−Δ/2) is therefore the model's likelihood as a fraction of the best model's (Burnham and Anderson's "relative likelihood"); its inverse, exp(Δ/2), is how many times *less* likely the model is. The ratio of two weights is the [[Evidence Ratio|evidence ratio]]: M3c vs M3b is exp(8.389/2) = 66, so M3c is 66 times better supported; focal M3a vs M1 is exp(1.778/2) = 2.4, barely a preference.

**Watch out.**
- *"w = 0.97 means a 97% chance M3c is true."* No. It's the weight for M3c being the best approximation *within these eight models*. A model you never fit gets no weight.
- *Weights depend on the set.* Add a near-copy of the top model and the two split its weight.
- *Weights only make sense if the set was chosen in advance*, not built by looking at results ([[Why build the candidate model set before seeing the data]]).

```r
d <- c(M3c = 0, M3b = 8.389, M2c = 8.825, M1 = 10.147, M3a = 12.192, M2b = 21.014, M0 = 29.459, M2a = 31.189)
rl <- exp(-d / 2); sum(rl); round(rl / sum(rl), 3)        # 1.0357; M3c 0.966
exp(8.389 / 2); exp(1.778 / 2)                             # evidence ratios: 66 and 2.4
aic <- c(m1 = 246.0, m2 = 247.0, m3 = 251.3)
w  <- function(a) { dd <- a - min(a); exp(-dd / 2) / sum(exp(-dd / 2)) }
round(w(aic), 2); round(w(c(aic, m1_copy = 246.0)), 2)     # a duplicate of m1 splits its weight
```

**Use it.** Three models have Δ = 0, 2 and 6. (1) Compute their weights. (2) What is the evidence ratio of the first to the second?
*Answers:* (1) exp(0), exp(−1), exp(−3) = 1, 0.368, 0.050; total 1.418; weights 0.71, 0.26, 0.04. (2) 0.71 / 0.26 = exp(1) = 2.7.

**Explain it back:** why does adding a new model to the set change the weights of all the others?

## Connections
- **Builds on:** [[AIC]], [[AICc]], [[Delta AIC]], [[Exponential Function]], [[Likelihood Ratio]], [[Proportional To]]
- **Leads to:** [[Evidence Ratio]], [[Model Averaging]], [[Cumulative Weight]], [[Relative Variable Importance]], [[Uninformative Parameters]]
- **Used in the project:** [[Project Deep Dive 05 - Choosing Among Models with AICc]], [[Candidate Model Set]], [[Why build the candidate model set before seeing the data]]
- **Go deeper:** [[Anderson and Burnham 2002]], [[Johnson and Omland 2004]]
- **Part of:** [[MOC 10 - Model Selection|MOC - Model Selection]]

## Flashcards

What is the formula for an Akaike weight?
??
wᵢ = exp(−Δᵢ/2) / Σⱼ exp(−Δⱼ/2): relative likelihoods scaled to add to 1.
++++

What were the top AICc weights in the grassland bird project?
??
All species: M3c 0.97. Focal species: M3a 0.58 and M1 0.24.
++++

Does w = 0.97 mean a 97% chance the model is true?
??
No. It is the weight for being the best approximating model within the set considered.
++++

How do you get an evidence ratio from two Akaike weights?
??
Divide them; equivalently exp(ΔΔ/2). M3c vs M3b: exp(8.389/2) = 66.
++++
