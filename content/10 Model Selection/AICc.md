---
type: atomic
tags:
  - selection
  - flashcards/eco/selection
description: "AICc is AIC plus a small-sample correction, AICc = AIC + 2K(K + 1)/(n − K − 1), which adds a bigger penalty when there are few observations per parameter and shrinks to nothing as the sample grows."
aliases:
  - "Corrected AIC"
  - "Small-sample AIC"
  - "AICc (small-sample correction)"
  - "Second-order AIC"
status: seedling
---

# AICc

> **You need first:** [[AIC]] (fit minus a penalty of 2 per parameter; lower is better) · [[Number of Parameters]] (K, how many numbers the model estimates) · [[Sample Size]] (n, how many observations)

**In one line:** AICc is AIC with an extra penalty that matters when you have few observations per parameter; with plenty of data it is almost exactly AIC.

**The picture.** A player who scores in 3 of their first 4 games looks like a star, but 4 games is a tiny sample and luck plays a big part. Junior leagues apply a stricter handicap for that reason. AIC's penalty of 2 per parameter was worked out for large samples; with small samples a model with extra parameters can "get lucky" and fit the quirks of the data ([[Overfitting]]). AICc adds a handicap that is large when data are scarce and fades away when data are plentiful.

**Build it from zero, with your numbers.** The correction is 2K(K + 1) / (n − K − 1). Your best all-species model M3c has log-likelihood −938.385, K = 7 and n = 376 points:

| Step | Calculation | Result |
|---|---|---|
| Lack of fit | −2 × (−938.385) | 1,876.770 |
| AIC penalty | 2 × 7 | 14 |
| AIC | 1,876.770 + 14 | 1,890.770 |
| Small-sample correction | 2 × 7 × 8 / (376 − 7 − 1) = 112 / 368 | 0.304 |
| **AICc** | 1,890.770 + 0.304 | **1,891.074** |

For the null model M0 (K = 4) the correction is 40 / 371 = 0.108. So in your project the corrections are tiny (0.11 to 0.30) and AICc ranks the eight models exactly as AIC would. Compare a small study: n = 20 and K = 5 gives 2 × 5 × 6 / 14 = 4.3 extra points, a real handicap.

**Why use it, then?** Burnham and Anderson's rule: use AICc when n / K is below about 40 for the model with the largest K ([[Anderson and Burnham 2002]]). Yours is 376 / 7 = 54, so AIC would have been fine. But AICc turns into AIC as n grows, so using it routinely costs nothing, and it is what Dr. Roberts asked for after the Project Report ([[Project Deep Dive 05 - Choosing Among Models with AICc]]).

**Watch out.**
- *"AICc is only for tiny data sets."* What matters is n relative to K, not n alone.
- *Use one criterion for the whole [[Candidate Model Set|model set]]*: never mix AIC for some models and AICc for others.
- *What is n in a mixed model?* Points or properties? Your script uses observations (376 points). It's a known grey area for [[Mixed Effects Model|mixed models]]; with n/K this large it doesn't change your result.
- *A single AICc value means nothing.* Only differences between models fit to the same rows of the same response mean anything ([[Delta AIC]]).

```r
aicc_by_hand <- function(logL, K, n) -2 * logL + 2 * K + 2 * K * (K + 1) / (n - K - 1)
aicc_by_hand(-938.385, 7, 376)                     # 1891.074: M3c, all species
aicc_by_hand(-956.212, 4, 376)                     # 1920.53: M0, all species (file says 1920.533; log L is rounded)
2 * 5 * 6 / (20 - 5 - 1); 2 * 5 * 6 / (200 - 5 - 1)   # 4.29 vs 0.31: the penalty fades with n
aicc <- function(m) { k <- attr(logLik(m), "df"); n <- nobs(m); AIC(m) + 2 * k * (k + 1) / (n - k - 1) }
set.seed(5); x <- runif(15); y <- 1 + x + rnorm(15); m1 <- lm(y ~ x); m4 <- lm(y ~ poly(x, 4))
round(rbind(AIC = c(line = AIC(m1), curve = AIC(m4)), AICc = c(aicc(m1), aicc(m4))), 1)  # n = 15: AIC prefers the curve, AICc the line
```

**Use it.** Your null model M0 had AICc 1,920.533 and M3c 1,891.074. (1) What is ΔAICc for M0? (2) If you had used plain AIC (1,920.425 and 1,890.770), would the gap change much?
*Answers:* (1) 1,920.533 − 1,891.074 = 29.5. (2) No: 1,920.425 − 1,890.770 = 29.7. With n = 376 the correction barely matters.

**Explain it back:** why does AICc's extra penalty shrink as you collect more data?

## Connections
- **Builds on:** [[AIC]], [[Number of Parameters]], [[Sample Size]], [[Log-likelihood]], [[Overfitting]]
- **Leads to:** [[Delta AIC]], [[Akaike Weight]], [[Uninformative Parameters]], [[Model Ranking Tables]], [[QAIC]]
- **Used in the project:** [[Project Deep Dive 05 - Choosing Among Models with AICc]], [[Candidate Model Set]], [[Mixed Effects Model]]
- **Go deeper:** [[Anderson and Burnham 2002]], [[Model Selection]]
- **Part of:** [[MOC 10 - Model Selection|MOC - Model Selection]]

## Flashcards

What is the AICc formula?
??
AICc = AIC + 2K(K + 1) / (n − K − 1).
++++

When do Burnham and Anderson recommend AICc over AIC?
??
When n / K is below about 40 for the model with the most parameters; since AICc approaches AIC as n grows, it can always be used.
++++

How big was the AICc correction in the grassland bird models, and why?
??
0.11 to 0.30 units, because n = 376 is large relative to K = 4 to 7; AICc ranked the models the same as AIC.
++++

Can you compare AICc values from models fit to different rows of data?
??
No. Only models fit to the same observations and the same response are comparable.
++++
