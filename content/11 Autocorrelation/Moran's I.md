---
type: atomic
tags:
  - autocorrelation
  - flashcards/eco/autocorrelation
description: "Moran's I measures spatial autocorrelation: for each pair of nearby places it asks whether both are above (or both below) average, giving positive values when neighbours are alike, negative when they alternate, and about −1/(n − 1) when there is no pattern."
aliases:
  - "Moran's I coefficient"
  - "Moran I"
  - "moran.test()"
  - "Moran's I test"
status: seedling
---

# Moran's I

> **You need first:** [[Spatial Autocorrelation]] (nearby places tend to be alike) · [[Covariance]] (do two numbers go up and down together?) · [[Spatial Weights Matrix]] (a table saying how "near" each pair of places counts)

**In one line:** Moran's I goes through every pair of neighbouring places and asks "are both on the same side of the average?"; lots of agreement gives a positive I (neighbours alike), lots of disagreement a negative I (neighbours opposite).

**The picture.** Look at a street of houses. If tall houses sit next to tall houses and short next to short, the street is *clustered*. If tall and short alternate like a chessboard, it's *dispersed*. If heights are scattered with no pattern, there's no autocorrelation. Moran's I puts one number on which of these you have.

**Build it from zero, with 4 sites in a row.** Neighbours are the sites next to each other (weight 1), everything else weight 0.

| Values | Deviations from mean 2.5 | Neighbour products | Moran's I |
|---|---|---|---|
| 1, 2, 3, 4 (a smooth gradient) | −1.5, −0.5, +0.5, +1.5 | +0.75, −0.25, +0.75 | **+0.33** (clustered) |
| 1, 4, 1, 4 (alternating) | −1.5, +1.5, −1.5, +1.5 | −2.25, −2.25, −2.25 | **−1.00** (dispersed) |

The formula just scales the sum of those neighbour products: I = (n / W) × Σᵢ Σⱼ wᵢⱼ (yᵢ − ȳ)(yⱼ − ȳ) / Σᵢ (yᵢ − ȳ)², where W is the sum of all the weights. With no pattern at all, I is expected to be **−1/(n − 1)**, slightly below zero, not exactly 0. For 4 sites that's −0.33, so the gradient's +0.33 is well above "no pattern".

**In your project.** Moran's I was computed on the model's DHARMa residuals, with inverse-distance weights (wᵢⱼ = 1/distance) from each point's longitude and latitude, via `testSpatialAutocorrelation()`:

| | All species (M3c) | Focal (M3a) |
|---|---|---|
| Observed I | **0.050** | **0.042** |
| Expected with no autocorrelation, −1/375 | −0.0027 | −0.0027 |
| p-value | 1.2 × 10⁻⁸ | 1.3 × 10⁻⁶ |

**Weak but statistically clear.** I is small, but with 376 points even a small I gets a tiny p-value. Properties are 18 to 164 km apart while a point's nearest neighbour is usually about 400 m away, so the pattern is mostly among nearby points *within* a property. Its effect, intervals slightly too narrow, works opposite to [[Underdispersion|underdispersion]] (intervals too wide), so the two partly offset each other ([[Project Deep Dive 06 - Checking the Models]]).

![[Correlogram.png|700]]
*What to look at:* computed for pairs at increasing distances, Moran's I is high for close pairs and falls to the dashed "no pattern" line further out ([[Correlogram]]).

**Why it matters.** Points that resemble their neighbours carry partly the same information, so 376 autocorrelated points are worth fewer than 376 independent ones. A model that ignores this has [[Standard Error|standard errors]] that are too small ([[Pseudoreplication]], [[Diniz-Filho et al. 2003]]).

**Watch out.**
- *"I = 0 means no autocorrelation."* The no-pattern value is −1/(n − 1).
- *Test the residuals, not the raw response.* Raw richness is bound to be clustered if habitat is; what matters is the pattern the model *hasn't* explained.
- *Degrees aren't metres.* Your script used longitude and latitude as flat x and y. At 35° N a degree of longitude is only about 82% as long as one of latitude; a check in kilometres gave the same I to two decimals, but projecting coordinates first is cleaner.
- Its sibling is [[Geary's c]], which looks at differences between neighbours instead of products.

```r
moran_I <- function(y, w) { d <- y - mean(y); n <- length(y); (n / sum(w)) * sum(w * outer(d, d)) / sum(d^2) }
w <- matrix(0, 4, 4); w[cbind(1:3, 2:4)] <- 1; w <- w + t(w)     # neighbours in a row
c(gradient = moran_I(c(1, 2, 3, 4), w), alternating = moran_I(c(1, 4, 1, 4), w), expected = -1 / 3)
-1 / (376 - 1)                                                   # -0.0027: the project's no-pattern value
set.seed(11); xy <- cbind(runif(120), runif(120)); wd <- 1 / as.matrix(dist(xy)); diag(wd) <- 0
round(c(clustered = moran_I(3 * xy[, 1] + rnorm(120, 0, 0.3), wd), random = moran_I(rnorm(120), wd)), 3)
```

**Use it.** Five sites in a row have residuals +2, +1, 0, −1, −2. (1) Without calculating, is Moran's I (adjacent neighbours) positive or negative? (2) What value would mean "no pattern"?
*Answers:* (1) Positive: neighbours are on the same side of the mean (a smooth gradient). (2) −1/(5 − 1) = −0.25.

**Explain it back:** why do neighbours on the same side of the average push Moran's I up?

## Connections
- **Builds on:** [[Spatial Autocorrelation]], [[Covariance]], [[Spatial Weights Matrix]], [[Expected Value]], [[Correlation]]
- **Leads to:** [[Correlogram]], [[Geary's c]], [[Residual Autocorrelation]], [[Pseudoreplication]], [[Distance Classes]]
- **Used in the project:** [[Project Deep Dive 06 - Checking the Models]], [[DHARMa Simulated Residuals]], [[Underdispersion]]
- **Go deeper:** [[Diniz-Filho et al. 2003]], [[Course Website]]
- **Part of:** [[MOC 13 - Autocorrelation|MOC - Autocorrelation]]

## Flashcards

What does a positive Moran's I mean?
??
Neighbouring places tend to be on the same side of the mean: clustering.
++++

What is the expected Moran's I with no autocorrelation?
??
−1/(n − 1), slightly below zero (−0.0027 for 376 points).
++++

What were the project's residual Moran's I values, and how should they be described?
??
0.050 (all) and 0.042 (focal), both p < 0.001: weak but statistically clear spatial autocorrelation, mostly among nearby points within properties.
++++

Why test residuals rather than the raw response for autocorrelation?
??
The raw response is expected to be clustered if its predictors are; only autocorrelation the model leaves unexplained breaks its independence assumption.
++++
