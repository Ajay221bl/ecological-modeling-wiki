---
type: atomic
tags:
  - mixed
  - flashcards/eco/mixed
description: "Partial pooling estimates each group as a compromise between its own data and the average of all groups, leaning toward the average when a group has little or noisy data; it is what a random effect does."
aliases:
  - "Partial pooling model"
  - "Adaptive pooling"
  - "Compromise estimate"
  - "Borrowing Strength"
  - "Borrowing information"
  - "Sharing information across groups"
  - "Borrowing strength across groups"
status: seedling
---

# Partial Pooling

> **You need first:** [[Random Intercept]] (each group gets its own baseline) · [[Mean]] (the average) · [[Variance]] (how spread out values are)

**In one line:** partial pooling estimates each group (each property) as a weighted blend of "what this group's own data say" and "what all groups say on average", trusting a group's own data more when it has more of it.

**The picture.** A new restaurant has two glowing five-star reviews. Should it rank above the city's best place, which has 900 reviews averaging 4.7? Common sense says no: you nudge the newcomer's rating toward the city average until more reviews come in. A restaurant with 900 reviews barely gets nudged. That nudge is partial pooling, and the pulling toward the average is called [[Shrinkage|shrinkage]].

**Build it from zero, with numbers.** There are three ways to estimate a group:

| Approach | What it does | Problem |
|---|---|---|
| [[Complete Pooling]] | one average for everyone, ignore groups | pretends all points are interchangeable |
| [[No Pooling]] | each group on its own data only | small, noisy groups give wild estimates |
| **Partial pooling** | a blend of the two | none of the above; this is the random effect |

The blend for a random intercept is roughly: estimate = w × (group's own mean) + (1 − w) × (overall mean), with w = σ²_b / (σ²_b + σ²/n). Here σ²_b is how much groups really differ, σ² the noise within a group, and n the group's sample size. Example: groups truly differ with σ²_b = 4, noise σ² = 100. A group with n = 5 has w = 4 / (4 + 20) = 0.17, so its estimate stays close to the overall mean. A group with n = 100 has w = 4 / (4 + 1) = 0.80, so it mostly keeps its own mean.

![[Partial pooling shrinkage.png|700]]
*What to look at:* the arrows from each site's own estimate to its pooled estimate are long for sites with 3 to 5 observations and short for sites with 20 or more.

**In your project.** The property effects come from partial pooling. Your properties have 35 to 94 points each, so pooling is mild, and Camp Robinson, with only 35 points, is pulled the most. Raw property means relative to the overall mean of 11.3 species are BK 0.80, CR 1.28, DC 1.11, HB 1.10, HO 0.91. The null model's estimates are 0.82, 1.19, 1.05, 1.05, 0.93: every one sits closer to 1. Part of that gap is pooling and part is the model adjusting for wind and sky, so don't read the whole gap as shrinkage. Adding habitat pulls them closer still (all species, M3c: 0.89 to 1.11) ([[Project Deep Dive 04 - Statistics from the Ground Up]]).

**Why it is a good idea.** On average, shrunk estimates are *closer to the truth* than separate estimates, especially for small groups, because a small group's extreme mean is partly luck. Harrison et al. call partial pooling "a principal benefit of fitting something as a random effect" ([[Harrison et al. 2018]]). In Bayesian language it's "borrowing strength": all groups inform the shared distribution, which then acts as a prior for each group ([[Hobbs and Hooten 2015 Ch6]]).

**Watch out.**
- *"Shrinkage distorts the data."* It trades a little bias for a big cut in noise and wins on average.
- *"Borrowing strength uses data twice."* No: each point informs its own group directly and the others only through the shared spread.
- *It assumes groups are exchangeable*, with nothing known in advance marking one as different. If something is known (like tree cover), put it in the model as a predictor, which is exactly what your habitat terms do.

```r
w <- function(sb2, s2, n) sb2 / (sb2 + s2 / n)
c(n5 = w(4, 100, 5), n100 = w(4, 100, 100))              # 0.17 and 0.80
round(c(BK = 9.00, CR = 14.40, DC = 12.54, HB = 12.44, HO = 10.30) / 11.26, 2)   # raw ratios to the overall mean
library(lme4)
m <- lmer(Reaction ~ Days + (Days | Subject), data = sleepstudy)
L <- lmList(Reaction ~ Days | Subject, data = sleepstudy)
round(c(sd_no_pooling = sd(coef(L)$Days), sd_partial_pooling = sd(coef(m)$Subject$Days)), 2)   # 6.6 vs 5.5: pulled together
```

**Use it.** Using the formula with σ²_b = 4 and σ² = 100, a group with n = 25 has an own mean of 20 while the overall mean is 10. (1) What is w? (2) What is its partially pooled estimate?
*Answers:* (1) 4 / (4 + 4) = 0.5. (2) 0.5 × 20 + 0.5 × 10 = 15.

**Explain it back:** why should a property with few survey points be pulled more toward the average than one with many?

## Connections
- **Builds on:** [[Random Intercept]], [[Random Effect]], [[Mean]], [[Variance]], [[Complete Pooling]], [[No Pooling]]
- **Leads to:** [[Shrinkage]], [[Group-level Model]], [[How Many Levels for a Random Effect]], [[Mixed Effects Model]]
- **Used in the project:** [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Predictor Variable]]
- **Go deeper:** [[Harrison et al. 2018]], [[Hobbs and Hooten 2015 Ch6]], [[Course Website]]
- **Part of:** [[MOC 14 - Mixed Models|MOC - Mixed Models]], molecular note [[Complete, No and Partial Pooling]]

## Flashcards

What is partial pooling?
??
Estimating each group as a compromise between its own data and the overall average, leaning to the average when the group has little or noisy data.
++++

In the formula w = σ²_b / (σ²_b + σ²/n), what makes w close to 1?
??
A large group (big n) or groups that truly differ a lot (big σ²_b): the group keeps its own mean.
++++

Which property was pulled most toward the average in the project, and why?
??
Camp Robinson, because it had the fewest points (35).
++++

What do Harrison et al. 2018 call partial pooling?
??
"A principal benefit of fitting something as a random effect."
++++
