---
type: atomic
tags:
  - mixed
  - flashcards/eco/mixed
description: "A random-effect variance is estimated from the number of groups, not the number of rows, so with few groups it is imprecise; the usual rule of thumb asks for at least about five levels."
aliases:
  - "Number of levels"
  - "Few levels random effect"
  - "Five levels rule"
  - "Fixed or random with few levels"
  - "Random Effect with Few Levels"
  - "Few levels for a random effect"
  - "Number of levels of a random effect"
  - "Grouping factor with few groups"
  - "Random effect with one member per level"
status: seedling
---

# How Many Levels for a Random Effect

> **You need first:** [[Random Effect]] (group differences treated as draws from a distribution) · [[Variance Components]] (the random effect's variance, σ²) · [[Sample Size]] (how many independent pieces of information you have)

**In one line:** a random effect's variance is estimated from how much the *groups* differ, so the number that matters is the number of groups (levels), not the number of rows; the common rule of thumb is at least about five.

**The picture.** You want to know how much heights vary among adults. You measure three people very carefully, a thousand times each. You now know those three heights perfectly, but your estimate of how much heights vary *in general* still rests on just three people. A random-effect variance works the same way: 94 points at Bald Knob tell you Bald Knob's baseline precisely, but they are still only one draw of "what a property is like".

**Build it from zero, with numbers.** Simulate groups whose true SD is 1, estimate the SD from J groups, and repeat 200 times to see how much the estimate jumps around:

| Number of groups J | Typical error of the SD estimate |
|---|---|
| 3 | 0.49 |
| 5 | 0.37 |
| 10 | 0.23 |
| 30 | 0.12 |

With 5 groups the SD estimate can easily be off by a third or more. Precision improves only slowly as groups are added.

**What the readings say.** Harrison et al. (2018): random effects are "data hungry", "requiring at least five 'levels' (groups) for a random intercept term to achieve robust estimates of variance"; with fewer, the variance may be estimated badly, even as exactly zero (a [[Singular Fit|singular fit]]) ([[Harrison et al. 2018]]). Oberpriller et al. (2022) simulated 2 to 8 levels and found that, for the effects of interest (the slopes), the mixed model did fine; they recommend "starting with the mixed-effects model, regardless of the number of levels" and switching to a fixed effect only if the fit is singular ([[Oberpriller et al. 2022]]).

**In your project.** Property has exactly **5 levels**, right at the rule of thumb. Three consequences: (1) the random intercept still does its main job, stopping 376 points from being treated as independent ([[Pseudoreplication]]); (2) all 16 models converged with no singular fits; (3) the variance itself is rough, so "habitat removed 52% of the property variance" should be said as "roughly half", as your Discussion does ([[Project Deep Dive 07 - Every Result Explained]]). Your Project Report also had a random intercept for *point*; its variance was estimated at exactly zero for all species, which made those fits singular ([[Project Deep Dive 04 - Statistics from the Ground Up]]).

**Watch out.**
- *"Fewer than five levels forbids a random effect."* No. The rule is about how precise the variance is, not a ban.
- *"Lots of rows fixes it."* No. Rows within a group sharpen that group's estimate, not the between-group variance.
- *If the variance itself is your question* (for example, how repeatable individuals are), you need many more groups than five.

```r
set.seed(11)
sds <- sapply(c(3, 5, 10, 30), function(J) sd(replicate(200, sd(rnorm(J, 0, 1)))))
setNames(round(sds, 2), paste0("J=", c(3, 5, 10, 30)))      # 0.49 0.37 0.23 0.12
1 - 0.0081 / 0.0169                                         # 0.52: "roughly half", given only 5 properties
```

**Use it.** A colleague surveys 3 farms with 200 points each and fits `(1|Farm)`. The fit is singular, with the farm variance estimated as 0. (1) Does that mean farms don't differ? (2) What could they do?
*Answers:* (1) Not necessarily: with 3 levels the variance is very poorly estimated and can collapse to 0. (2) Following Oberpriller et al., switch farm to a fixed effect, or use a Bayesian model with a weakly informative prior on the SD.

**Explain it back:** why do 94 points on one property not help much in estimating how much properties differ?

## Connections
- **Builds on:** [[Random Effect]], [[Variance Components]], [[Sample Size]], [[Random Intercept]]
- **Leads to:** [[Singular Fit]], [[Fixed vs Random Effects]], [[Random Slope]], [[Intraclass Correlation]], [[Priors on Standard Deviations]], [[Weakly Informative Prior]]
- **Used in the project:** [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Project Deep Dive 07 - Every Result Explained]], [[Pseudoreplication]]
- **Go deeper:** [[Harrison et al. 2018]], [[Oberpriller et al. 2022]], [[Mixed Effects Model]]
- **Part of:** [[MOC 14 - Mixed Models|MOC - Mixed Models]]

## Flashcards

Why does the number of groups, not rows, limit a random-effect variance?
??
The variance describes how much groups differ, so each group is one data point for it.
++++

What is the usual rule of thumb for levels of a random intercept?
??
At least about five (Harrison et al. 2018).
++++

What do Oberpriller et al. 2022 recommend with few levels?
??
Start with the mixed model regardless of the number of levels; switch to a fixed effect only if the fit is singular.
++++

How many levels did the project's property random intercept have, and what does that imply?
??
Five, the minimum of the rule of thumb: the intercept works, but the variance (and the 52% figure) is rough.
++++
