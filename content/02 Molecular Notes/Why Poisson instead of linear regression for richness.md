---
type: molecular
tags:
  - molecular
  - glm
  - count-data
  - flashcards/eco/why
aliases:
  - "Why Poisson"
  - "Poisson vs linear regression"
status: seedling
---

# Why Poisson instead of linear regression for richness

> [!summary] In plain words
> Richness is a count: a whole number that can't go below zero and whose spread grows with its average. A straight-line (linear) model assumes smooth, symmetric, constant scatter and can predict negative species. A Poisson GLM with a log link matches counts: it only produces non-negative whole numbers, lets the spread grow with the mean, and turns effects into easy multipliers (rate ratios).

> **You need first:** [[Linear Model]] (a straight line plus normal scatter) · [[Poisson Distribution]] (the standard model for counts) · [[Log Link]] (the straight line goes on the log of the mean)

**In one line:** richness is a count, and a Poisson model is built for counts while a linear model is built for smooth, symmetric measurements.

**The reasoning, step by step.**
1. **Look at the data.** All-species richness ran from 3 to 22 species per point (mean 11.3); focal richness from 0 to 4 (mean 0.97), with 147 points at zero. Whole numbers, never negative, and focal richness is bunched against zero.
2. **Every model has two parts**: a rule for the average and a description of how real values scatter around it ([[Deterministic and Stochastic Components]]). Choosing linear regression quietly chooses the bell-shaped [[Normal Distribution]] for the scatter.
3. **The bell curve breaks for counts in three ways.** It allows 0.4 species and −2 species; it is symmetric, while small counts are skewed; and it assumes the same spread everywhere, while a count averaging 1 can only wobble a little (it hits zero) and one averaging 10 can wobble a lot.
4. **Poisson builds those facts in.** It "describes the probability of a number of events occurring in a given unit of time or space" and has one parameter, the mean λ ([[Hobbs and Hooten 2015 Ch3]]). Its variance equals its mean: average 2, variance 2; average 10, variance 10.
5. **The log link keeps predictions positive.** The straight line predicts log(λ); undoing the log with exp() always gives a positive number: e^−0.5 = 0.61, e^2.1 = 8.2 ([[Log Link]]).
6. **Effects become multipliers.** Adding on the log scale is multiplying on the count scale, so effects read as [[Rate Ratio|rate ratios]]: tree cover 0.65 means "35% fewer focal species per SD".
7. **Why not log the counts and fit a line?** You can't take the log of zero (147 focal zeros!), the usual "+1" fix is arbitrary, and the mean of logged counts isn't the log of the mean count. Harrison et al. note that log-transforming counts works well "in only a small number of circumstances" (citing O'Hara and Kotze 2010) and that GLMMs remove the need for such adjustments ([[Harrison et al. 2018]]).

**In your project.** All 16 models are Poisson GLMMs: `glmer(..., family = "poisson")` with a random intercept for property ([[Project Deep Dive 04 - Statistics from the Ground Up]]). Within properties, the variance-to-mean ratio of all-species richness was 0.61 to 0.70 at four properties and 1.59 at Bald Knob, with no sign of the strong overdispersion that would call for a negative binomial. After fitting, the counts turned out *less* spread than Poisson expects (dispersion 0.73 and 0.61, [[Underdispersion]]), so the script refit everything as generalized Poisson, still a count model, and the rankings didn't change. A linear model was never back on the table.

**Watch out.**
- *"Large counts look normal, so a line is fine."* At mean 11 the Poisson is fairly symmetric, but focal richness (mean 0.97) is not, and the spread still changes with the mean.
- *"Poisson means variance must equal mean exactly."* That's its assumption; check it ([[DHARMa Simulated Residuals]]). If it fails, stay in the count family (negative binomial for too much spread, generalized Poisson for too little).
- *Coefficients are on the log scale.* Exponentiate before saying them in words.

```r
lambda <- c(1, 10); rbind(mean = lambda, var = lambda)        # Poisson: variance = mean
round(dpois(0:4, 0.97), 2)                                    # focal-like counts: most mass at 0 and 1
exp(c(-0.5, 2.1))                                             # 0.61 8.17: exp() is always positive
set.seed(4); x <- seq(-2, 2, length = 200); y <- rpois(200, exp(0 - 1.2 * x))
coef(lm(y ~ x)); min(predict(lm(y ~ x)))                      # the straight line predicts negative counts
min(predict(glm(y ~ x, family = poisson), type = "response")) # the Poisson GLM never does
```

**Use it.** A linear model of focal richness on your data, `lm(CumFocalRichness ~ Tree50_z)`, gives intercept 0.97 and slope −0.47 per SD of tree cover. (1) What does it predict at +2.5 SD, a point with more trees than any you surveyed (your maximum is about +1.8 SD)? (2) What does a Poisson model with intercept log(0.97) and rate ratio 0.65 predict there?
*Answers:* (1) 0.97 − 0.47 × 2.5 = −0.21 species, impossible. (2) 0.97 × 0.65^2.5 = 0.33 species, small but positive.

**Explain it back:** name three ways a bell curve misdescribes bird counts, and how the Poisson fixes each.

## Connections
- **Built from:** [[Linear Model]], [[Normal Distribution]], [[Poisson Distribution]], [[Log Link]], [[Deterministic and Stochastic Components]], [[Generalized Linear Model]], [[Mean-Variance Relationship]]
- **Leads to:** [[Rate Ratio]], [[Interpreting Poisson Coefficients]], [[Underdispersion]], [[Overdispersion]], [[GLMM]]
- **Used in the project:** [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Species Richness]], [[glmer()]]
- **Go deeper:** [[Hobbs and Hooten 2015 Ch3]], [[Harrison et al. 2018]], [[Zuur et al. 2009 Ch9]]
- **Part of:** [[MOC 08 - Generalized Linear Models|MOC - Generalized Linear Models]]

## Flashcards

Why is a linear (normal) model a poor fit for richness counts?
??
It allows negative and fractional values, assumes symmetric scatter, and assumes constant spread, while counts' spread grows with the mean.
++++

What is the key property of the Poisson distribution's spread?
??
Its variance equals its mean.
++++

Why not log-transform counts and fit a straight line instead?
??
log(0) is undefined (the +1 fix is arbitrary), and the mean of logs is not the log of the mean; a GLM with a log link avoids both.
++++
