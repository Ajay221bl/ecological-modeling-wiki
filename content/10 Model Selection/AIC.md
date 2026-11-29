---
type: atomic
tags:
  - selection
  - flashcards/eco/selection
description: "AIC scores a model as lack of fit plus a penalty of 2 per parameter, AIC = −2 log L + 2K; among models fit to the same data, the lowest AIC is expected to lose the least information about the truth."
aliases:
  - "Akaike Information Criterion"
  - "Akaike's information criterion"
  - "AIC()"
status: seedling
---

# AIC

> **You need first:** [[Log-likelihood]] (how probable the data are under the model; higher is better) · [[Number of Parameters]] (K, how many numbers the model estimates) · [[Overfitting]] (a model so flexible it fits noise)

**In one line:** AIC (the Akaike Information Criterion) = −2 × log-likelihood + 2 × K: a fit score plus a fee of 2 points for every parameter, and the lowest score wins.

**The picture.** A golf handicap. A player with lots of advantages has strokes added to their score, so they only win if they play well enough to pay for those advantages. A model with more parameters always fits the data in hand at least as well, because it has more freedom to bend. AIC adds 2 points per parameter, so an extra parameter only "wins" if it improves the fit enough to pay its fee.

**Build it from zero, with your numbers.** Two parts:
- **−2 log L**, lack of fit. The better the model makes your data probable, the higher log L and the smaller this term.
- **2K**, the fee. Two points per estimated parameter (each β *and* the property variance).

| Model (all species) | log L | K | −2 log L | + 2K | AIC |
|---|---|---|---|---|---|
| M0 (wind, sky, property only) | −956.212 | 4 | 1,912.42 | 8 | 1,920.42 |
| M3c (+ spatial covariance 65.61 ha, tree, scrub) | −938.385 | 7 | 1,876.77 | 14 | 1,890.77 |

M3c pays 6 extra points of fee for its 3 habitat terms, but its fit improves by 35.7 points, so it ends 29.7 lower. Rule of thumb that falls straight out of the formula: **each extra parameter must raise log L by more than 1** to lower AIC. Your project actually used [[AICc]], which adds a tiny small-sample correction (0.1 to 0.3 here) and gives the same ranking.

**Why the fee is 2.** It's not arbitrary. Akaike (1974) showed that a model judged on the data it was fit to looks too good, and that this optimism is about K on the log L scale. Correcting for it makes AIC an estimate of how much information is lost when the model stands in for the real process ([[Kullback-Leibler Information]]), which is closely tied to how well it would predict new data ([[Leave-one-out Cross-validation]]).

![[AIC tradeoff.png]]
*What to look at:* on the left, error on the data the model was fit to (blue) keeps falling as the curve gets more complex, but error on left-out data (orange) is lowest at degree 3 and then climbs. On the right, AIC is also lowest at degree 3: AIC tracks performance on new data, not just fit.

**Watch out.**
- *"An AIC of 1,890 is good."* A single AIC value means nothing. Only differences between models fit to **exactly the same rows** of the **same response** count ([[Delta AIC]]). That's why your script drops every point with any missing habitat value, even for models that don't use it.
- *"Lowest AIC = a good model."* It's the best *of the set*, even if all are poor. Checking fit is the job of diagnostics ([[DHARMa Simulated Residuals]]).
- *Can't compare y with log(y)*: different responses, different likelihoods.
- *Lowest AIC is not proof of cause:* habitat may stand in for something correlated with it.

```r
aic <- function(logL, K) -2 * logL + 2 * K
c(M0 = aic(-956.212, 4), M3c = aic(-938.385, 7))     # 1920.42 1890.77
set.seed(4); x <- runif(50); y <- 1 + 2 * x + rnorm(50); m1 <- lm(y ~ x); m2 <- lm(y ~ poly(x, 4))
c(by_hand = aic(as.numeric(logLik(m1)), attr(logLik(m1), "df")), AIC = AIC(m1))   # same; K = 3 (intercept, slope, sigma)
AIC(m1, m2)                                         # the wiggly curve fits a bit better but pays for 3 extra parameters
```

**Use it.** Model A has log L = −120 and K = 3. Model B adds two parameters and reaches log L = −118.5. (1) Compute both AICs. (2) Which wins, and why?
*Answers:* (1) A: 240 + 6 = 246. B: 237 + 10 = 247. (2) A, by 1 point: B's fit improved by 1.5 log L units, less than the 2 units its two extra parameters needed.

**Explain it back:** why does adding a parameter always improve fit, and how does AIC stop that from always winning?

## Connections
- **Builds on:** [[Log-likelihood]], [[Number of Parameters]], [[Overfitting]], [[Kullback-Leibler Information]]
- **Leads to:** [[AICc]], [[Delta AIC]], [[Akaike Weight]], [[Uninformative Parameters]], [[BIC]], [[Leave-one-out Cross-validation]]
- **Used in the project:** [[Project Deep Dive 05 - Choosing Among Models with AICc]], [[Mixed Effects Model]], [[Variance Components]]
- **Go deeper:** [[Anderson and Burnham 2002]], [[Johnson and Omland 2004]], [[Model Selection]]
- **Part of:** [[MOC 10 - Model Selection|MOC - Model Selection]]

## Flashcards

What is the AIC formula, and which model is preferred?
??
AIC = −2 log L + 2K; the lowest AIC among models fit to the same data.
++++

How much must an extra parameter raise the log-likelihood to lower AIC?
??
More than 1 unit (it costs 2 AIC points, and AIC changes by −2 × the log L gain).
++++

Why does a single AIC value mean nothing?
??
Only differences between models fit to the same response and the same rows of data are interpretable.
++++

What does K count in a mixed model like the project's?
??
Every estimated parameter: each fixed-effect coefficient including the intercept, plus the random-effect variance.
++++
