---
type: atomic
tags:
  - lm-glm
  - flashcards/eco/lm-glm
description: "The log link says log(expected count) = a straight line, so the expected count is always positive and every predictor works by multiplying it."
aliases:
  - "Log link function"
  - "Logarithmic link"
  - "Log-linear model"
status: seedling
---

# Log Link

> **You need first:** [[Natural Logarithm]] (log undoes exp) · [[Link Function]] (the bridge between a straight line and the mean) · [[Poisson Distribution]] (the usual model for counts)

**In one line:** the log link puts the straight line on the *log* of the expected count, so the count itself can never drop below zero and each predictor *multiplies* it instead of adding to it.

**The picture.** Think of a dimmer that works in percentages: each click makes the light 35% dimmer. Click as often as you like and the light gets very faint, but it never goes negative. A [[Linear Predictor|straight-line formula]] on its own is like a dimmer that subtracts a fixed amount per click: keep clicking and you reach "minus 2 birds", which is nonsense. The log link fixes this. The model says log(μ) = b₀ + b₁·x, where μ (mu) is the [[Expected Value|expected count]]. To get back to birds you undo the log with [[Exponential Function|exp()]]: μ = exp(b₀ + b₁·x). Since exp() of any number is above zero, μ is always positive.

**Tiny example with real numbers (your Final Draft).** In the best focal-species model (M3a), the [[Rate Ratio|rate ratio]] for tree cover within 50 m was **0.65** per [[Standardizing|standard deviation]] (SD), and one SD of tree cover is 35 percentage points. So b₁ = log(0.65) = −0.43. The model predicts 1.21 focal species at a point with no trees nearby (for an average property, other predictors at their means):

| Tree cover within 50 m | Log scale (subtract 0.43 per 35 points) | Count scale (× 0.65 per 35 points) |
|---|---|---|
| 0% | 0.19 | 1.21 |
| 36% (average) | −0.26 | 0.77 |
| 71% (average + 1 SD) | −0.69 | 0.50 |
| 100% | −1.05 | 0.35 |

Adding a fixed amount on the log scale is the same as multiplying by a fixed factor on the count scale, because exp(a + b) = exp(a) × exp(b) ([[Multiplicative Effects]]). The 1.21 and 0.35 at the two ends are the numbers in your paper; the middle rows follow from them ([[Project Deep Dive 07 - Every Result Explained]]).

![[Log link two scales.png]]
*What to look at:* the left panel is a straight line (that is what the model fits); the right panel is the same model turned back into species, a curve that drops by the same *percentage* every 35 points of tree cover and flattens out above zero.

**Why counts get a log link.** Births, deaths and arrivals happen per animal, so changes in abundance are naturally proportional: "35% fewer" makes biological sense where "0.4 fewer at every point" does not. That is why the log link is the default for Poisson and negative binomial models ([[Poisson Regression]]). Zuur et al. put it simply: the log link "ensures that the fitted values are always non-negative" ([[Zuur et al. 2009 Ch9]], p. 211).

**Watch out.**
- *"Zeros in my data break the log."* No. The log is taken of the expected count μ, which is always above zero, not of the raw data. Points with 0 focal species are fine.
- *"b₁ = −0.43 means 0.43 fewer species."* No. It means the count is multiplied by exp(−0.43) = 0.65, which is 35% fewer. Always exponentiate before you say it in words.
- *"Two SD more trees = 2 × 35% = 70% fewer."* No. Two steps multiply: 0.65 × 0.65 = 0.42, which is 58% fewer.

```r
b1 <- log(0.65); b1                            # -0.431: the coefficient on the log scale
1.21 * 0.65^(c(0, 36.4, 71.2, 100) / 34.8)     # 1.21 0.77 0.50 0.35 focal species
0.65^2                                         # 0.4225: two SD = 58% fewer, not 70%
set.seed(1); tree <- rnorm(376)                # standardized tree cover for 376 points
y <- rpois(376, exp(log(0.77) + b1 * tree))
m <- glm(y ~ tree, family = poisson)           # family = poisson uses the log link by default
exp(cbind(rate_ratio = coef(m), confint.default(m)))   # back on the multiply scale, near 0.77 and 0.65
```

**Use it.** In the best all-species model (M3c), mean wind had a rate ratio of 0.83 per one-step rise in the wind code. (1) What is the coefficient on the log scale? (2) Say the effect in words. (3) What happens after three steps?
*Answers:* (1) log(0.83) = −0.19. (2) About 17% fewer species detected per step. (3) 0.83³ = 0.57, about 43% fewer (not 51%).

**Explain it back:** could you tell a friend, without the formula, why a log-link model can never predict a negative number of birds?

## Connections
- **Builds on:** [[Natural Logarithm]], [[Exponential Function]], [[Link Function]], [[Linear Predictor]], [[Expected Value]], [[Poisson Distribution]]
- **Leads to:** [[Rate Ratio]], [[Multiplicative Effects]], [[Poisson Regression]], [[Offset]], [[Response Scale]]
- **Used in the project:** [[Project Deep Dive 07 - Every Result Explained]], [[Standardizing]]
- **Go deeper:** [[Zuur et al. 2009 Ch9]]
- **Part of:** [[MOC 08 - Generalized Linear Models|MOC - Generalized Linear Models]]

## Flashcards

What does the log link model as a straight line?
??
The log of the expected count: log(μ) = b₀ + b₁x, so μ = exp(b₀ + b₁x).
++++

Why can a log-link model never predict a negative count?
??
Because the prediction is exp(something), and exp() of any number is above zero.
++++

A Poisson coefficient is −0.43. What does it mean in words?
??
Each one-unit rise in x multiplies the expected count by exp(−0.43) = 0.65, about 35% fewer.
++++

Do zero counts in the data cause a problem for the log link?
??
No. The log is applied to the expected count μ, which is always positive, not to the raw zeros.
++++
