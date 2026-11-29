---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 9"
status: growing
---

# Project Deep Dive 09 - Limitations Honestly

> [!summary] In plain words
> Every limitation, what it could do to the results, and how it was handled or could be fixed.

← [[Project Deep Dive 08 - What the Results Mean|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 10 - The R Code Line by Line|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 9. Limitations, honestly.*

Every study has limitations. Knowing them, and knowing what each one does to the results, is what makes a scientist credible in front of an audience. The first nine are discussed in your paper’s Discussion; the last three are extra points worth knowing (the sky-code point is also mentioned in your Methods).

| **Limitation**                                                                                            | **What it could do to the results**                                                  | **How it was handled, or how it could be fixed**                                                                                         |
|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **[[Imperfect Detection\|Imperfect detection]].** Richness counts detected species, not species present                            | If detection differs by habitat or conditions, it could look like a habitat effect   | Three visits combined; wind and sky in every model. Next step: [[Occupancy Model\|occupancy models]] that estimate detection directly (MacKenzie et al. 2002) |
| **[[Underdispersion]]**                                                                                       | Confidence intervals too wide (conservative)                                         | Generalized Poisson refit gave the same conclusions                                                                                      |
| **Weak [[Spatial Autocorrelation\|spatial autocorrelation]]** among nearby points                                                      | Intervals slightly too narrow, partly offsetting underdispersion                     | A [[Spatial Smooths\|spatial smooth]] of coordinates in a [[Hierarchical GAM\|hierarchical GAM]] could absorb it (Pedersen et al. 2019)                                             |
| **A hump in the all-species residuals**                                                                   | Straight-line effects on the log scale may be wrong at the extremes                  | Smooth terms for the habitat covariates (Pedersen et al. 2019)                                                                           |
| **Wind lowered all-species richness by 17% per step**                                                     | A reminder that detection conditions affect counts                                   | Mean wind is in every model                                                                                                              |
| **2022 cover maps used for 2023 surveys**                                                                 | Assumes tree cover changed little in one year                                        | Reasonable for one year; could be checked with 2023 maps                                                                                 |
| **Richness ignores abundance**                                                                            | Cannot show whether habitat changes how many individuals of each species are present | Abundance models, or one model per species                                                                                               |
| **Only five properties**                                                                                  | The property variance, and the 52% and 58%, are rough                                | A Bayesian model would give full uncertainty for the property variance (Hobbs and Hooten 2015)                                           |
| **Property [[Confounding\|confounded]] with year, dates and partly observers**                                             | Leftover property differences cannot be explained                                    | Survey the same properties in more than one year, with observers rotated among properties                                                |
| **Sky codes averaged as numbers**                                                                         | Treats categories as amounts                                                         | Described as a rough index; sky had no clear effect anyway                                                                               |
| **Skewed [[Spatial Covariance\|spatial covariance]] at 0.81 ha**                                                                  | A few points with extreme values (down to −934) can pull the focal slope             | Another reason to treat the focal spatial covariance effect cautiously                                                                   |
| **Points dropped for missing habitat** (40 of 416, including 22 of 84 at Holla Bend, mostly flood-masked) | If flooded areas differ, the remaining sample may lean toward drier points           | Unavoidable with these data; worth stating                                                                                               |

**Things the project did not examine.** `Roadside` is in `ptClean` (212 of the 376 points were [[Roadside Surveys|roadside surveys]]) but no model uses it, and observer identity is not modeled. Either could be explored as a [[Detection Covariates|detection covariate]] in future work, with the caution that observers overlap with properties.

> [!tip] Key idea
> A limitation is not a confession of failure. For each one, say what it could do to the results and what you did or would do about it. Your two biggest model problems, underdispersion and spatial autocorrelation, push the confidence intervals in opposite directions, and the main conclusions held up under the generalized Poisson check.

> [!question] Check yourself (Q13)
> Of all the limitations above, which one most limits what you can say about *why properties differ*, and why can no statistical fix solve it?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q13|Q13 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[Confounding]], [[Detection Covariates]], [[Hierarchical GAM]], [[Imperfect Detection]], [[Occupancy Model]], [[Roadside Surveys]], [[Spatial Autocorrelation]], [[Spatial Covariance]], [[Spatial Smooths]], [[Underdispersion]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 08 - What the Results Mean]]
- **Next:** [[Project Deep Dive 10 - The R Code Line by Line]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
