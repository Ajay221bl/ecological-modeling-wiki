---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 14"
status: growing
---

# Project Deep Dive 14 - Answers to the Self-test Questions

> [!summary] In plain words
> Answers to the 16 'Check yourself' questions.

← [[Project Deep Dive 13 - Glossary|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 15 - References|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 14. Answers to the self-test questions.*

### Q1
Tree cover within 50 m would be 0%, because there are no trees near the point. [[Spatial Covariance|Spatial covariance]] at 65.61 ha would be near 0, because tree cover never varies across the window (it is 0 everywhere), so every product in the covariance formula is zero. This is the “grassland core” case of Figure 1.1B.

### Q2
The July 6 visit added two species not found on the other visits (Indigo Bunting and Common Yellowthroat), which raised all-species richness from 10 to 12. Its only [[Focal Species|focal species]], [[Northern Bobwhite]], had already been recorded on June 20, so focal richness stayed at 2. Wind and sky were 0 on both the mislabeled record and the real visit, so the means did not change either.

### Q3
It simply had no focal species detected. Every point in `ptClean` has exactly three visits (the check on line 201), so a 0 cannot mean less [[Sampling Effort|survey effort]]. The code keeps such a point in three ways. `ptClean` is built from the list of kept visits (`ptVisits`, line 222), not from the bird records, so every point with three visits is in it. The richness counts are added with `left_join()` (line 229), which keeps every point even when there is nothing to join. And `n_distinct()` of the focal codes gives 0 when a point has none, while lines 230 and 231 turn any missing count into 0 as a safety step.

### Q4
e<sup>2.470</sup> = 11.8 species. That is the prediction with wind and sky codes of 0 (calm, clear). The 11.29 in Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.8 Rate ratios: how to read a Poisson coefficient|4.8]] uses the average conditions (mean wind 0.37 and mean sky 0.45); wind lowers expected richness more than sky raises it, so the prediction at average conditions is lower.

### Q5
Effects multiply, so two SDs give 0.65 × 0.65 = 0.42: about 58% fewer focal species than at a point with average tree cover.

### Q6
Richness is a sum of yes-or-no outcomes (each species found or not, counted at most once), and such a sum has variance Σ p(1 − p), which is smaller than its mean Σ p. A Poisson model assumes the variance equals the mean, so it overstates the uncertainty: its standard errors are too large and its confidence intervals too wide, which makes the results conservative.

### Q7
Adding spatial covariance at 0.81 ha raised the [[Log-likelihood|log-likelihood]] by only 0.16 (from −956.21 to −956.05), which lowers −2 log L by only 0.32, far less than the extra penalty of 2 units for one more parameter (plus a slightly larger small-sample correction). [[AICc]] rewards fit only when it outweighs the added complexity, so a useless [[Predictor Variable|predictor]] makes the model worse.

### Q8
Tree cover is by far the most important predictor of focal richness. But four models contain tree cover (M3a, M1, M3b and M3c), and M3a and M1 are within 2 units of each other, with M3a’s extra term possibly uninformative. The data are clear about the tree effect but cannot pick a single best model.

### Q9
“Yes, the counts are [[Underdispersion|underdispersed]], which makes our intervals conservative, and the residuals show weak [[Spatial Autocorrelation|spatial autocorrelation]], which makes them slightly too narrow, so the two partly cancel. A generalized Poisson refit that models the underdispersion gave the same rankings, and the main effects have intervals well away from 1, so the conclusions are robust, though a spatial model would be the next improvement.”

### Q10
The model over-predicts richness at points with low and high [[Fitted Value|predicted values]] and under-predicts at mid-range points. A nonlinear effect, such as a [[Smoother|smooth term]] in a GAM, or a missing predictor could fix it.

### Q11
All species: predicted richness falls from about 14 to about 10 as spatial covariance rises from the strongest tree-grass boundaries to no separation, and rises with tree and scrub cover, so edges and woody cover add species. Focal species: predicted richness falls from about 1.2 to 0.35 as tree cover within 50 m goes from 0% to 100%, so [[Habitat Specialist|grassland specialists]] avoid trees.

### Q12
[[Biodiversity]] is not just the [[Species Richness|number of species]]. The extra species at wooded edges are mostly common woodland and shrubland birds, while the six focal species are declining grassland specialists that need open habitat. Removing trees from grassland patches may lower the total count but improve conditions for the species of conservation concern, so total richness is the wrong target.

### Q13
The [[Confounding|confounding]] of property with survey year, survey dates and partly observers. Each property was surveyed in only one year and one date window, so the data contain no information to separate those causes. Only a different design, such as surveying each property in more than one year, could fix it.

### Q14
Building the formulas from one list (`habTerms`) and fitting them with one function guarantees that every model has exactly the same structure (wind, sky, the property [[Random Intercept|random intercept]], Poisson family, the same data and [[Numerical Optimization|optimizer]]) for both responses. It avoids copy-and-paste mistakes and puts the whole candidate set in one place, which is the point of specifying models in advance.

### Q15
If the mislabeled HO55 record were still present, sorting by date would put the June 20 “round 3” record before the real July 6 visit, and `distinct()` would keep the June 20 record as HO55’s round 3. Removing it first ensures that the July 6 visit is kept.

### Q16
The species must have been present on visit 2, because it was detected before and after, yet it was missed, so detection is imperfect (p \< 1). With a single visit, a non-detection cannot be told apart from absence, so p and ψ cannot be separated.

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Biodiversity]], [[Confounding]], [[Fitted Value]], [[Focal Species]], [[Habitat Specialist]], [[Log-likelihood]], [[Northern Bobwhite]], [[Numerical Optimization]], [[Predictor Variable]], [[Random Intercept]], [[Sampling Effort]], [[Smoother]], [[Spatial Autocorrelation]], [[Spatial Covariance]], [[Species Richness]], [[Underdispersion]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 13 - Glossary]]
- **Next:** [[Project Deep Dive 15 - References]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
