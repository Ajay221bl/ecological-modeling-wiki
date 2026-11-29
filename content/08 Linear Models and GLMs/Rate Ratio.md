---
type: atomic
tags:
  - lm-glm
  - flashcards/eco/lm-glm
description: "A rate ratio is exp(coefficient) from a log-link count model: the number the expected count is multiplied by when the predictor goes up one unit."
aliases:
  - "Incidence rate ratio"
  - "IRR"
  - "exp(β) in a count model"
  - "Multiplicative change in the mean"
status: seedling
---

# Rate Ratio

> **You need first:** [[Log Link]] (the model works on the log of the count) · [[Exponential Function]] (exp() undoes the log) · [[Regression Coefficient]] (the slope the model estimates)

**In one line:** a rate ratio is the number the expected count gets *multiplied by* when a [[Predictor Variable|predictor]] goes up by one unit; you get it as exp(coefficient), and 1 means "no change".

**The picture.** Think of an exchange rate. If 1 dollar buys 0.65 euros, it doesn't matter whether you change 10 dollars or 1,000: you always multiply by 0.65. A rate ratio is the exchange rate between two points that differ by one unit of the predictor. Whatever the count is at the first point, multiply by the rate ratio to get the count at the second. Above 1 means more, below 1 means fewer, and exactly 1 means the predictor changes nothing.

**Tiny example with real numbers (your Final Draft, Table 3).** A [[Poisson Regression|Poisson]] model reports coefficients on the log scale, which are hard to say in words. Exponentiate them:

| Predictor (best model) | Coefficient (log scale) | Rate ratio = exp(coef) | In words |
|---|---|---|---|
| Tree cover, focal species | −0.43 | 0.65 (0.56 to 0.75) | 35% fewer per SD |
| Spatial covariance 65.61 ha, all species | −0.06 | 0.94 (0.91 to 0.97) | 6% fewer per SD |
| Scrub cover, all species | 0.05 | 1.05 (1.02 to 1.09) | 5% more per SD |
| Spatial covariance 0.81 ha, focal species | 0.14 | 1.15 (0.99 to 1.34) | 15% more per SD, but not clear |

The percent change is (rate ratio − 1) × 100, so 0.65 → −35% and 1.05 → +5%. The brackets are 95% [[Confidence Interval|confidence intervals]], made by exponentiating the two ends of the coefficient's interval. **If the interval includes 1, the data are consistent with no effect**: that is why the last row is "not clear" ([[Project Deep Dive 07 - Every Result Explained]]).

**Why it is this way.** Under a [[Log Link|log link]], log(μ) = b₀ + b₁x. Raise x by 1 and the log goes up by b₁, so μ is multiplied by exp(b₁) ([[Multiplicative Effects]]). That multiplier is the same at every starting value of x, which is what makes a single number like 0.65 a fair summary. For a category such as property, the rate ratio is that level's expected count divided by the [[Reference Level|reference level]]'s.

**Watch out.**
- *"A rate ratio of 2 means 2 more species."* No: twice as many.
- *"0.65 for one SD, so 0.30 for two SD."* No: multiply, 0.65 × 0.65 = 0.42 (58% fewer).
- *"1.15 is a 15% increase, so focal species do better in cores."* Only a hint: its interval (0.99 to 1.34) includes 1.
- Rate ratios are not [[Odds Ratio|odds ratios]]: a rate ratio acts on a count's mean, an odds ratio on the odds of a yes/no outcome.

```r
coef_tree <- log(0.65); exp(coef_tree)            # 0.65 back from -0.431
(c(0.65, 0.94, 1.05, 1.15) - 1) * 100             # -35 -6 5 15 percent change
0.65^2                                            # two SD of tree cover: 0.42
set.seed(7); g <- gl(2, 50, labels = c("control", "burned")); y <- rpois(100, c(4, 6)[g])
m <- glm(y ~ g, family = poisson)
exp(coef(m)[2]); mean(y[g == "burned"]) / mean(y[g == "control"])   # rate ratio = ratio of group means
exp(confint.default(m))[2, ]                      # its 95% interval
```

**Use it.** After habitat was added, Camp Robinson's property effect on all-species richness was 1.11 and Bald Knob's was 0.89, both relative to an average property. (1) Say each in words. (2) How many times more species does Camp Robinson have than Bald Knob, other things equal?
*Answers:* (1) Camp Robinson about 11% above average, Bald Knob about 11% below. (2) 1.11 / 0.89 = 1.25, so about 25% more (divide rate ratios, don't subtract).

**Explain it back:** why is it fair to summarize a whole curve with one number like 0.65?

## Connections
- **Builds on:** [[Log Link]], [[Exponential Function]], [[Regression Coefficient]], [[Predictor Variable]], [[Multiplicative Effects]], [[Confidence Interval]], [[Reference Level]]
- **Leads to:** [[Poisson Regression]], [[Interpreting Poisson Coefficients]], [[Odds Ratio]], [[Interpreting Regression Coefficients]]
- **Used in the project:** [[Project Deep Dive 07 - Every Result Explained]], [[Standardizing]]
- **Part of:** [[MOC 08 - Generalized Linear Models|MOC - Generalized Linear Models]]

## Flashcards

What is a rate ratio?
??
exp(β) from a log-link model: the factor the expected count is multiplied by per one-unit rise in the predictor.
++++

A rate ratio of 0.65 means what?
??
The expected count falls by 35% per unit (here, per SD) increase in the predictor.
++++

How do you tell from a rate ratio's 95% interval whether the effect is clear?
??
If the interval excludes 1, the effect is clearly different from no change; if it includes 1, it is not.
++++

Two SD of a predictor with rate ratio 0.65 per SD?
??
0.65² = 0.42, i.e. 58% fewer, not 70%.
++++
