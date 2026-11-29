---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 6"
status: growing
---

# Project Deep Dive 06 - Checking the Models

> [!summary] In plain words
> Every model check: dispersion, the generalized Poisson refit, [[DHARMa Simulated Residuals|DHARMa simulated residuals]], [[Moran's I]] for [[Spatial Autocorrelation|spatial autocorrelation]], and convergence.

← [[Project Deep Dive 05 - Choosing Among Models with AICc|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 07 - Every Result Explained|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 6. Checking the models.*

## 6.1 Why check a model that won

[[AICc]] tells you which model is best *among the candidates*. It does not tell you whether that model is any good. **[[Residual Diagnostics|Diagnostics]]** check whether the best model’s assumptions hold. For your Poisson GLMMs the main assumptions are:

1. Given the [[Predictor Variable|predictors]], each count varies like a Poisson count, so its variance equals its mean.

2. On the log scale, each predictor has a straight-line effect.

3. After accounting for property, the points are independent, including of their neighbors in space.

4. The property intercepts come from a [[Normal Distribution|normal distribution]].

5. No single point drives the results.

6. The fit [[Convergence|converged]] and is not singular.

Your analysis script checks assumptions 1, 2, 3, 5 and 6 for the top model of each response. Assumption 4 cannot be checked meaningfully with only five properties.

## 6.2 Residuals for count models

A **residual** is the gap between what was observed and what the model expected. For counts, the raw gap is not very informative on its own, because a gap of 2 species is large when 1 species was expected but small when 15 were. The **[[Pearson Residuals|Pearson residual]]** scales the gap by the expected spread:

Pearson residual = (observed − expected) / √expected

For BK1001, M3c expects 10.15 species and 11 were observed, so its Pearson residual is (11 − 10.15) / √10.15 = 0.27 (from the data). But for counts, and especially in [[Mixed Effects Model|mixed models]], it is hard to know what a “good” pattern of such residuals should look like. Simulated residuals (Section [[Project Deep Dive 06 - Checking the Models#6.5 DHARMa simulated residuals|6.5]]) solve that.

## 6.3 Dispersion: is the spread what a Poisson expects?

The **[[check_overdispersion()|dispersion ratio]]** compares the spread of the residuals with the spread the model expects. The classical version is the sum of squared Pearson residuals divided by the residual [[Degrees of Freedom|degrees of freedom]] (n − K = 376 − 7 = 369). A Poisson model expects 1.

|                                                                           | **All species (M3c)** | **[[Focal Species\|Focal species]] (M3a)** |
|---------------------------------------------------------------------------|-----------------------|-------------------------|
| Dispersion ratio from `check_overdispersion()` (TopModel_Diagnostics.csv) | 0.73                  | 0.61                    |
| p-value                                                                   | \< 0.001              | \< 0.001                |
| Classical Pearson ratio (from the data)                                   | 0.74                  | 0.69                    |

Both models are clearly **[[Underdispersion|underdispersed]]**: the counts vary less than a Poisson model expects, as Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.5 Overdispersion, underdispersion and why richness is underdispersed|4.5]] predicted. (The file shows the p-values as 0, which means smaller than the precision R printed.) The two ways of computing the ratio agree on the conclusion.

**What underdispersion does.** A Poisson model assumes the variance equals the mean. When the true variance is smaller, the model overstates the uncertainty: standard errors come out too large and confidence intervals too wide. This makes the results **conservative**. An effect whose interval excludes 1 even under this pessimistic model is, if anything, more certain than the interval suggests.

## 6.4 The generalized Poisson check

To make sure underdispersion did not change the conclusions, the script refits all 16 models with a **generalized Poisson** distribution (Consul and Jain 1973) using the glmmTMB package (Brooks et al. 2017). This distribution has an extra [[Dispersion Parameter|dispersion parameter]], so the variance can be smaller or larger than the mean instead of fixed equal to it.

|                                                    | **All species** | **Focal species**        |
|----------------------------------------------------|-----------------|--------------------------|
| Best model (weight)                                | M3c (0.99)      | M3a (0.64)               |
| Runner-up                                          | M3b, Δ = 11.3   | M1, Δ = 2.2, weight 0.21 |
| Order of all eight models                          | Same as Poisson | Same as Poisson          |
| Estimated variance-to-mean ratio of the best model | 0.74            | 0.78                     |

(ModelSelection_GenPoisson_Sensitivity.csv; the ratios are the `GenPois_DispersionIndex` column of TopModel_Diagnostics.csv.) The generalized Poisson models agree with the dispersion checks: the variance is about three quarters of the mean. They also have lower AICc than their Poisson versions (1,877.8 versus 1,891.1 for M3c), so the extra parameter is worth its cost, which is more evidence that the underdispersion is real. Because the rankings and conclusions did not change, your paper keeps the familiar Poisson models and reports the generalized Poisson refit as a sensitivity check.

> [!tip] Key idea
> A **[[Sensitivity Analysis|sensitivity analysis]]** re-runs an analysis with a different, defensible choice to see whether the conclusions depend on the original choice. Here they did not, which makes the Poisson results more trustworthy.

## 6.5 DHARMa simulated residuals

The DHARMa package (Hartig 2026) makes residuals that are easy to read for any model, by simulation.

**The idea.** Use the fitted model to simulate many new data sets: your script uses 250. For each point, look at where the *observed* value falls among its 250 simulated values. The **scaled residual** is the proportion of simulated values below the observed value (ties are split at random, because counts are whole numbers).

![[Project Deep Dive Fig 6.1.png|700]]

*Figure 6.1. How a DHARMa residual is made, for point BK1001 (illustration with 250 Poisson draws around the [[Expected Value|expected value]] of 10.15). Of the simulated values, 138 fell below the observed 11 and 33 were exactly 11, so the scaled residual lies between 138/250 = 0.55 and 171/250 = 0.68.*

**Why this works.** If the model is right, the observed value is just one more draw from the same process, so it is equally likely to land anywhere among the simulations. The [[Randomized Quantile Residuals|scaled residuals]] of a correct model are therefore **uniformly distributed** between 0 and 1: flat, with no pattern. Problems show up as departures from that flat pattern:

- **Underdispersion:** observations sit too close to the middle of their simulations, so residuals bunch around 0.5 and avoid 0 and 1.

- **[[Overdispersion]]:** too many residuals near 0 and 1.

- **A missing curve or predictor:** residuals drift up or down with the [[Fitted Value|predicted value]].

**Reading DHARMa’s standard plot.** `plot(simRich)` draws two panels.

- *Left, the [[QQ Plot|QQ plot]].* Each residual is plotted against where it should be if residuals were perfectly uniform. A good model follows the diagonal. Three tests are printed: the **KS test** (Kolmogorov-Smirnov) for uniformity, the **dispersion test**, and the **[[Outlier|outlier]] test** (too many residuals beyond all simulations). Significant results are printed in red.

- *Right, residuals against [[Predicting New Data|predicted values]].* The x axis is the model’s prediction, rank-transformed to run from 0 to 1. The three curves are **quantile regressions**: lines that should sit flat at 0.25, 0.5 and 0.75 if the model is right. A curve that departs significantly is drawn in red, and the combined **quantile test** is reported in the title.

![[Project Deep Dive Fig 6.2.png|700]]

*Figure 6.2. DHARMa residuals for the best all-species model (M3c), from your run. Left: the QQ plot is close to the diagonal (KS p = 0.11), but the dispersion test is significant. Right: the lower and middle quantile curves are red and hump-shaped, so the quantile test is significant.*

![[Project Deep Dive Fig 6.3.png|700]]

*Figure 6.3. DHARMa residuals for the best focal model (M3a). The KS test is significant (p = 0.017) and the lower quantile curve is red and rises slightly; the outlier test is not significant.*

**What your plots say.**

- **Both models are underdispersed** (dispersion test p \< 0.001), as in Section [[Project Deep Dive 06 - Checking the Models#6.3 Dispersion: is the spread what a Poisson expects?|6.3]]. In the QQ plots this shows as a slight S-shape: residuals bunched toward the middle of their expected range.

- **The all-species residuals are uniform overall** (KS p = 0.11), but the **focal residuals are not quite** (KS p = 0.017), mainly because of the bunching.

- **No outlier problem** in either model (outlier tests not significant: p = 0.1 and p = 0.82 on the plots).

- **The quantile test is significant for both**, most clearly as a **hump** for all species: in the middle of the predicted range residuals sit above where they should, and at both ends below. In plain words, the model under-predicts richness at mid-range points and over-predicts at the extremes. A [[Equation of a Line|straight line]] on the log scale cannot bend, so this suggests some **nonlinearity** the models do not capture, for example a habitat effect that levels off. Smooth terms in a [[Generalized Additive Model|generalized additive model]] could address it (Pedersen et al. 2019; Section [[Project Deep Dive 12 - Advanced Topics and Next Steps#12.3 Generalized additive models for curves and space|12.3]]).

## 6.6 Spatial autocorrelation and Moran’s I

**The idea.** Points close together tend to be more alike than points far apart, because they share soil, landscape, management and even the same birds. This is often summarized as Tobler’s (1970) “[[Tobler's First Law|first law of geography]]”. If the model’s predictors do not capture what nearby points share, their *residuals* will be similar too. That is **residual spatial autocorrelation**.

**Why it matters.** [[Autocorrelation|Autocorrelated]] points are partly redundant: 376 points that resemble their neighbors carry less independent information than 376 truly independent points. A model that ignores this has standard errors that are too small and confidence intervals that are too narrow. In extreme cases it can even create apparent effects that are really spatial structure (Diniz-Filho et al. 2003).

**Moran’s I** measures autocorrelation (Moran 1950). For residuals r<sub>i</sub> with mean r̄, and weights w<sub>ij</sub> describing how close points [[Subscripts and Indexing|i and j]] are,

I = (n / W) × Σ<sub>i</sub> Σ<sub>j</sub> w<sub>ij</sub> (r<sub>i</sub> − r̄)(r<sub>j</sub> − r̄) / Σ<sub>i</sub> (r<sub>i</sub> − r̄)<sup>2</sup>

where W is the sum of all the weights. The numerator is large and positive when nearby points (large w<sub>ij</sub>) have residuals on the same side of the mean. I is near 0 when there is no spatial pattern, positive when neighbors are similar and negative when neighbors are opposite. With no autocorrelation its expected value is slightly negative: −1 / (n − 1) = −1 / 375 = −0.0027.

Your script (lines 220 to 226 of the analysis script) uses DHARMa’s `testSpatialAutocorrelation()`, which computes Moran’s I on the scaled residuals with **inverse-distance weights** (w<sub>ij</sub> = 1 / distance), from each point’s longitude and latitude.

|                                | **All species (M3c)** | **Focal species (M3a)** |
|--------------------------------|-----------------------|-------------------------|
| Observed Moran’s I             | 0.050                 | 0.042                   |
| Expected if no autocorrelation | −0.0027               | −0.0027                 |
| p-value                        | 1.2 × 10<sup>−8</sup> | 1.3 × 10<sup>−6</sup>   |

**Interpretation.** The autocorrelation is weak (I is small) but statistically clear (tiny p-values, which are easy to get with 376 points). The properties are 18 to 164 km apart, while a point’s nearest neighbor is usually about 400 m away (median 0.4 km; from the data and Figure 2.1), so the inverse-distance weights between properties are tiny. The autocorrelation is therefore mostly among nearby points within the same property. Its effect, slightly too-narrow intervals, works in the opposite direction from underdispersion, so the two partly offset each other, as your Discussion says.

> [!warning] Watch out
> The distances are computed from longitude and latitude as if they were flat x and y coordinates. At 35° N a degree of longitude is only about 82% as long as a degree of latitude, so east-west distances are slightly overstated. A check with the Pearson residuals gave the same Moran’s I to two decimal places whether distances were measured in degrees or in kilometers (from the data), so this does not change the conclusion. The cleaner practice is to project coordinates to meters first.

## 6.7 Convergence and singular fits

ModelConvergence.csv lists every one of the 16 Poisson models with `Singular` = FALSE and an empty `ConvergenceMessage`, so all of them converged without boundary problems. For the generalized Poisson models, the script prints whether each fit’s [[Hessian Matrix|Hessian]] (the curvature of the likelihood at the top) was “positive definite” (`pdHess`), the glmmTMB equivalent of a clean convergence; those checks appear in the [[Console|console]] only, and the generalized Poisson numbers used in the paper are saved in the results files.

## 6.8 All the checks in one table

| **Check**                 | **All species (M3c)**    | **Focal species (M3a)**  | **What it means**                                       |
|---------------------------|--------------------------|--------------------------|---------------------------------------------------------|
| Converged, not singular   | Yes                      | Yes                      | The fits are trustworthy                                |
| Dispersion ratio          | 0.73 (p \< 0.001)        | 0.61 (p \< 0.001)        | Underdispersed: intervals conservative                  |
| DHARMa KS uniformity, p   | 0.11                     | 0.017                    | Small departure for focal species                       |
| DHARMa outlier test, p    | 0.1                      | 0.82                     | No outlier problem                                      |
| DHARMa quantile test      | Significant (hump)       | Significant              | Some nonlinearity, clearest for all species             |
| Moran’s I                 | 0.050 (p \< 0.001)       | 0.042 (p \< 0.001)       | Weak spatial autocorrelation: intervals slightly narrow |
| Generalized Poisson refit | Same ranking; ratio 0.74 | Same ranking; ratio 0.78 | Conclusions robust to the dispersion problem            |

> [!question] Check yourself (Q9)
> A friend says: “Your models are underdispersed and spatially autocorrelated, so your confidence intervals are wrong.” Give a two-sentence answer that is honest about both problems.
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q9|Q9 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

> [!question] Check yourself (Q10)
> In the right-hand DHARMa panel for all species, the middle quantile curve rises above 0.5 in the middle of the predicted range and falls below it at both ends. In words, where does the model over-predict richness, and what kind of model change could fix it?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q10|Q10 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Autocorrelation]], [[Console]], [[Convergence]], [[DHARMa Simulated Residuals]], [[Degrees of Freedom]], [[Dispersion Parameter]], [[Equation of a Line]], [[Expected Value]], [[Fitted Value]], [[Focal Species]], [[Generalized Additive Model]], [[Hessian Matrix]], [[Mixed Effects Model]], [[Moran's I]], [[Normal Distribution]], [[Outlier]], [[Overdispersion]], [[Pearson Residuals]], [[Predicting New Data]], [[Predictor Variable]], [[QQ Plot]], [[Randomized Quantile Residuals]], [[Residual Diagnostics]], [[Sensitivity Analysis]], [[Spatial Autocorrelation]], [[Subscripts and Indexing]], [[Tobler's First Law]], [[Underdispersion]], [[check_overdispersion()]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 05 - Choosing Among Models with AICc]]
- **Next:** [[Project Deep Dive 07 - Every Result Explained]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
