---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 7"
status: growing
---

# Project Deep Dive 07 - Every Result Explained

> [!summary] In plain words
> Every number in the Results, explained: the sample, richness by property, [[Model Selection|model selection]], effect sizes, predicted richness, property variance, and the verdict on H1 and H2.

← [[Project Deep Dive 06 - Checking the Models|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 08 - What the Results Mean|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 7. The results, explained number by number.*

This part walks through the [[Writing Results Sections|Results section]] of your Final Draft in order and shows where every number comes from.

## 7.1 The sample

The 376 points with complete data were 94 at Bald Knob, 35 at Camp Robinson, 93 at Dark Corner, 62 at Holla Bend and 92 at Howell. On their three kept visits, 88 species were detected on the ground (the raw file has 89 species across all 416 points). These numbers come from the wrangling script’s sanity checks and from the data.

## 7.2 How richness varied

All-species richness ranged from 3 to 22 species per point (mean 11.3). It was lowest at Bald Knob (9.0) and highest at Camp Robinson (14.4). Focal richness ranged from 0 to 4 (mean 0.97) and followed nearly the opposite pattern: highest at Bald Knob (1.64) and lowest at Holla Bend (0.35).

| **Property** | **Points** | **All species: mean** | **Variance** | **Variance / mean** | **Focal: mean** | **Variance** | **Variance / mean** |
|--------------|------------|-----------------------|--------------|---------------------|-----------------|--------------|---------------------|
| BK           | 94         | 9.00                  | 14.32        | 1.59                | 1.64            | 0.71         | 0.43                |
| CR           | 35         | 14.40                 | 9.01         | 0.63                | 0.63            | 0.42         | 0.66                |
| DC           | 93         | 12.54                 | 8.01         | 0.64                | 0.72            | 0.88         | 1.22                |
| HB           | 62         | 12.44                 | 7.63         | 0.61                | 0.35            | 0.40         | 1.12                |
| HO           | 92         | 10.30                 | 7.25         | 0.70                | 1.09            | 0.74         | 0.68                |

(RichnessBySite_Summary.csv.) The variance-to-mean ratios are the evidence for the sentence in your Methods that there was no sign of [[Overdispersion|overdispersion]] calling for a negative binomial model.

![[Project Deep Dive Fig 7.1.png|700]]

*Figure 7.1. Cumulative richness per point by property, for all species and the [[Focal Species|six focal species]] (Figure 1 of your paper). Boxes show the median and quartiles; dots are survey points, jittered slightly so they do not overlap.*

Across points, the two measures were weakly negatively correlated (Spearman’s ρ = −0.21): points rich in species overall tended to have slightly fewer focal species. Dickcissel (149 points) and [[Northern Bobwhite]] (130) were the most widespread focal species.

## 7.3 Convergence

All 16 models [[Convergence|converged]], with no singular fits or [[Convergence Warnings|convergence warnings]] (ModelConvergence.csv). This matters because singular fits cost points on the Project Report.

## 7.4 Model selection

| **Model**                        | **K** | **All species [[AICc]]** | **[[Delta AIC\|ΔAICc]]** | **w**  | **Focal AICc** | **ΔAICc** | **w**  |
|----------------------------------|-------|----------------------|-----------|--------|----------------|-----------|--------|
| M0 Null                          | 4     | 1920.5               | 29.5      | \<0.01 | 901.5          | 42.7      | \<0.01 |
| M1 Cover                         | 6     | 1901.2               | 10.1      | 0.01   | 860.6          | 1.8       | 0.24   |
| M2a [[Spatial Covariance\|Spatial covariance]], 0.81 ha  | 5     | 1922.3               | 31.2      | \<0.01 | 893.2          | 34.5      | \<0.01 |
| M2b Spatial covariance, 7.29 ha  | 5     | 1912.1               | 21.0      | \<0.01 | 896.5          | 37.7      | \<0.01 |
| M2c Spatial covariance, 65.61 ha | 5     | 1899.9               | 8.8       | 0.01   | 900.9          | 42.1      | \<0.01 |
| M3a Habitat, 0.81 ha             | 7     | 1903.3               | 12.2      | \<0.01 | 858.8          | 0.0       | 0.58   |
| M3b Habitat, 7.29 ha             | 7     | 1899.5               | 8.4       | 0.01   | 862.5          | 3.7       | 0.09   |
| M3c Habitat, 65.61 ha            | 7     | 1891.1               | 0.0       | 0.97   | 862.5          | 3.8       | 0.09   |

(Table 2 of your paper, from ModelSelection_Richness.csv and ModelSelection_FocalRichness.csv.)

**All species.** M3c, spatial covariance at 65.61 ha plus tree and scrub cover, was clearly best (w = 0.97), 8.4 units ahead of the next model. Support rose with [[Spatial Scale|spatial scale]]: among the spatial covariance models, 65.61 ha beat 7.29 ha, which beat 0.81 ha, both alone (M2) and with cover (M3). The smallest scale alone (M2a) was even slightly worse than the [[Null Model|null model]].

**Focal species.** M3a (spatial covariance at 0.81 ha plus cover; w = 0.58) and M1 (cover only; Δ = 1.8, w = 0.24) were similarly supported. Every model with tree cover (M1, M3a, M3b, M3c) was more than 30 AICc units ahead of every model without it (M0, M2a, M2b, M2c). Among the spatial covariance models the scale order reversed: the smallest window was best.

**Habitat versus property alone.** The best habitat model beat the property-only model M0 by 29.5 AICc units for all species and 42.7 for focal species. That is the core evidence for H2 over H1: an [[Evidence Ratio|evidence ratio]] of e<sup>(29.5/2)</sup>, which is in the millions.

## 7.5 Effect sizes

| **[[Predictor Variable\|Predictor]]**           | **All species (M3c)**      | **Focal species (M3a)**   |
|-------------------------|----------------------------|---------------------------|
| Spatial covariance      | 0.94 (0.91–0.97), 65.61 ha | 1.15 (0.99–1.34), 0.81 ha |
| Tree cover within 50 m  | 1.05 (1.01–1.08)           | 0.65 (0.56–0.75)          |
| Scrub cover within 50 m | 1.05 (1.02–1.09)           | 1.01 (0.91–1.12)          |
| Wind (mean)             | 0.83 (0.77–0.90)           | 1.02 (0.82–1.28)          |
| Sky (mean)              | 1.05 (0.98–1.13)           | 1.02 (0.78–1.35)          |

(Table 3 of your paper: [[Interpreting Poisson Coefficients|rate ratios]] and 95% CIs from TopModel_Coefficients.csv, columns `RateRatio`, `RR_0.025` and `RR_0.975`. Habitat effects are per 1 SD: 243 and 132 covariance units at 65.61 and 0.81 ha, 35 percentage points of tree cover and 20 of scrub cover. Wind and sky effects are per one step of the mean code.)

**In words, all species (M3c):**

- **6% fewer species per SD of spatial covariance** (0.94). Because more negative values mean stronger tree-grass boundaries, this means more species where boundaries were more pronounced.

- **5% more species per SD of tree cover** (1.05) and **5% more per SD of scrub cover** (1.05): more woody cover close to the point added species.

- **17% fewer species per one-step increase in mean wind** (0.83): a detection effect.

- **No clear sky effect:** its interval includes 1.

**In words, focal species (M3a):**

- **35% fewer focal species per SD of tree cover** (0.65), the strongest effect in the project. The cover-only model M1 gives nearly the same estimate (0.63, 0.54 to 0.72), so it does not depend on which of the two models you use.

- **15% more per SD of spatial covariance at 0.81 ha** (1.15), the predicted direction (more focal species where small-scale values are higher, toward “no boundary”), but the interval slightly overlaps 1 (0.99 to 1.34).

- **No clear effects of scrub, wind or sky.**

![[Project Deep Dive Fig 7.2.png|700]]

*Figure 7.2. Rate ratios and 95% CIs from the best all-species (M3c) and focal (M3a) models (Figure 2 of your paper). Values right of the dashed line at 1 mean more species. Each panel has its own x scale.*

> [!warning] Watch out
> The two panels of the dot plot have different x scales (the code uses `scales = "free"`), because the focal effects are much larger. Compare the numbers, not the visual distances, across panels.

## 7.6 Predicted richness across the habitat gradients

Rate ratios are abstract; [[Predicting New Data|predicted values]] make them concrete. The analysis script predicts richness from the best model across the observed range of each habitat covariate in it, holding the other covariates at their means and using an average property (Section [[Project Deep Dive 10 - The R Code Line by Line#10.4 The analysis script|10.4]] explains how).

![[Project Deep Dive Fig 7.3.png|700]]

*Figure 7.3. Predicted richness (lines) with 95% confidence bands from the best models, for an average property with the other covariates at their means (Figure 3 of your paper). Grey dots are the observed values, jittered vertically.*

The endpoints of the curves (from the data, using the fitted models):

| **Response**  | **Covariate**                | **From**                    | **To** | **Predicted richness** |
|---------------|------------------------------|-----------------------------|--------|------------------------|
| All species   | Spatial covariance, 65.61 ha | −1,007 (strongest boundary) | +181   | 13.75 → 10.20          |
| All species   | Tree cover within 50 m       | 0%                          | 100%   | 10.8 → 12.2            |
| All species   | Scrub cover within 50 m      | 0%                          | 100%   | 11.1 → 14.4            |
| Focal species | Tree cover within 50 m       | 0%                          | 100%   | 1.21 → 0.35            |
| Focal species | Spatial covariance, 0.81 ha  | −934                        | +185   | 0.30 → 1.00            |

Your paper reports the two main ones: predicted all-species richness fell from about 14 species at the most negative spatial covariance to about 10 where trees and grass were not separated, and predicted focal richness fell from about 1.2 species with no tree cover within 50 m to about 0.35 with complete tree cover. The focal curve for spatial covariance has a wide band, especially at the negative end where there are few points, which matches its uncertain [[Rate Ratio|rate ratio]].

## 7.7 How much of the property differences habitat explains

| **Response**  | **Property variance, null model (M0)** | **Property variance, best model** | **Reduction** |
|---------------|----------------------------------------|-----------------------------------|---------------|
| All species   | 0.0169                                 | 0.0081 (M3c)                      | 52%           |
| Focal species | 0.216                                  | 0.090 (M3a)                       | 58%           |

(SiteVariance_Explained.csv.) After habitat was added, the remaining property effects on all-species richness were small, from about 11% below average (Bald Knob, rate ratio 0.89) to 11% above (Camp Robinson, 1.11). For focal richness they were larger, from 35% below average (Holla Bend, 0.65) to 44% above (Bald Knob, 1.44) (PropertyEffects.csv; Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.13 Partial pooling: how the property effects are estimated|4.13]] shows the full table).

> [!warning] Watch out
> “52% of the among-property variance” is a rough figure. A variance estimated from only five properties is very uncertain, so the true share could be quite different (Harrison et al. 2018). Present it as “roughly half”, as your Discussion does.

## 7.8 Model checks

Both best models were [[Underdispersion|underdispersed]] (dispersion ratios 0.73 and 0.61). DHARMa showed residuals bunched toward the middle of their expected range (KS uniformity test p = 0.11 for all species and 0.02 for focal species) and a significant quantile test for both models, most clearly a hump for all species. The generalized Poisson refit estimated variance-to-mean ratios of 0.74 and 0.78 and gave the same rankings (all species: M3c, w = 0.99; focal: M3a and M1, w = 0.64 and 0.21). Residuals showed weak but significant [[Spatial Autocorrelation|spatial autocorrelation]] (Moran’s I = 0.050 and 0.042, both p \< 0.001, expected −0.003). Part [[Project Deep Dive 06 - Checking the Models|6]] explains each of these.

## 7.9 The verdict on the hypotheses

| **Question**                              | **Answer**                                                                       | **Evidence**                                                                                                  |
|-------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| H1 or H2?                                 | H2, local habitat, is much better supported                                      | Best habitat models beat M0 by 29.5 and 42.7 AICc units; habitat removed 52% and 58% of the property variance |
| All species higher at edges?              | Yes                                                                              | Spatial covariance 0.94 per SD (CI 0.91 to 0.97)                                                              |
| All species higher with more tree cover?  | Yes, slightly                                                                    | Tree cover 1.05 per SD (CI 1.01 to 1.08); scrub also 1.05                                                     |
| Focal species lower with more tree cover? | Yes, strongly                                                                    | Tree cover 0.65 per SD (CI 0.56 to 0.75)                                                                      |
| Focal species higher in cores?            | Suggested but not clear                                                          | Spatial covariance 1.15 per SD at 0.81 ha, CI 0.99 to 1.34                                                    |
| Best scale for spatial covariance?        | Largest (65.61 ha) for all species; smallest (0.81 ha) for focal species, weakly | Model rankings in Section [[Project Deep Dive 07 - Every Result Explained#7.4 Model selection|7.4]]                                                                                 |
| Is anything left for property?            | Yes, especially for focal species, but it cannot be interpreted                  | Property is [[Confounding\|confounded]] with year, dates and partly observers                                                  |

> [!question] Check yourself (Q11)
> Using Figure 7.3 and the table in Section [[Project Deep Dive 07 - Every Result Explained#7.6 Predicted richness across the habitat gradients|7.6]], explain in one sentence each why the all-species and focal results support the “edges add species, specialists avoid trees” story.
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q11|Q11 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Confounding]], [[Convergence]], [[Convergence Warnings]], [[Delta AIC]], [[Evidence Ratio]], [[Focal Species]], [[Interpreting Poisson Coefficients]], [[Model Selection]], [[Northern Bobwhite]], [[Null Model]], [[Overdispersion]], [[Predicting New Data]], [[Predictor Variable]], [[Rate Ratio]], [[Spatial Autocorrelation]], [[Spatial Covariance]], [[Spatial Scale]], [[Underdispersion]], [[Writing Results Sections]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 06 - Checking the Models]]
- **Next:** [[Project Deep Dive 08 - What the Results Mean]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
