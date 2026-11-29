---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 0"
status: growing
---

# Project Deep Dive 00 - The Whole Project on One Page

> [!summary] In plain words
> The whole project on one page: the question, the data, the design, the models, the answer, the caveats, and the numbers worth memorizing.

← [[Project Deep Dive - How to Use This Guide|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 01 - The Ecology Behind the Question|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 0. The whole project on one page.*

**The question.** Grassland birds are declining, and trees spreading into grasslands are one of the main reasons. Your project asks: at a survey point in a fragmented Arkansas grassland, how much of the variation in the number of bird species is explained by the habitat around that point, and how much of the difference among the five properties does that habitat account for?

**The data.** A U.S. Geological Survey data release (Roberts et al. 2025) holds 7,742 detection records of 89 species at 416 survey points on five properties, counted in 2022 and 2023. Each point was visited three times in one [[Breeding Season Timing|breeding season]]. A second file gives habitat around each point: tree cover and scrub cover within 50 m, and [[Spatial Covariance|spatial covariance]], a satellite-based measure of whether trees and grass are separated (a tree-grass boundary) or not.

**The design.** You combined the three visits at each point into one record, so the survey point is the [[Sampling Unit|sampling unit]]. You counted two responses at each point: all species detected on the ground, and the six focal grassland species of Berry et al. (2026). Points with missing habitat data were dropped, leaving 376 points.

**The models.** Eight Poisson generalized linear [[Mixed Effects Model|mixed models]] (GLMMs) per response, all specified in advance. Every model has mean wind and mean sky (conditions that affect detection) and a [[Random Intercept|random intercept]] for property. The models differ only in their habitat terms: none (M0), tree and scrub cover (M1), spatial covariance at one of three scales (M2a, M2b, M2c), or both (M3a, M3b, M3c). All eight were ranked once by [[AICc]].

**The answer.** Habitat explained richness far better than property identity alone, supporting H2 (local habitat) over H1 (property identity). All-species richness was highest near tree-grass boundaries and rose slightly with tree and scrub cover, because edges add woodland and shrubland birds. Focal grassland species did the opposite: about 35% fewer per [[Standard Deviation|standard deviation]] of tree cover. Adding habitat removed about half of the variation among properties (52% for all species, 58% for [[Focal Species|focal species]]).

**The caveats.** Each property was surveyed in one year, on its own dates, and partly by its own observers, so whatever difference among properties remains cannot be explained. Richness counts detections, not true presence. The counts were less variable than a Poisson model expects ([[Underdispersion|underdispersed]]), which makes the confidence intervals conservative. Nearby points had weakly similar residuals ([[Spatial Autocorrelation|spatial autocorrelation]]), and the all-species residuals showed a hump suggesting some nonlinearity the models miss.

![[Project Deep Dive Fig 0.1.png|700]]

*Figure 0.1. The data pipeline. The wrangling script turns two raw files into ptClean, one row per survey point, which the analysis script models.*

**Numbers worth memorizing.**

|                                                   | **All species**                    | **Focal species**                       |
|---------------------------------------------------|------------------------------------|-----------------------------------------|
| Survey points used                                | 376                                | 376                                     |
| Richness per point: range (mean)                  | 3 to 22 (11.3)                     | 0 to 4 (0.97)                           |
| Best model ([[Akaike Weight\|AICc weight]])                          | M3c (0.97)                         | M3a (0.58), with M1 close behind (0.24) |
| Best model’s lead over the property-only model M0 | 29.5 AICc units                    | 42.7 AICc units                         |
| Main habitat effect ([[Rate Ratio\|rate ratio]] per SD)           | Spatial covariance, 65.61 ha: 0.94 | Tree cover within 50 m: 0.65            |
| Among-property variance removed by habitat        | 52%                                | 58%                                     |
| [[check_overdispersion()\|Dispersion ratio]] of the best model                | 0.73                               | 0.61                                    |
| Moran’s I of the residuals                        | 0.050                              | 0.042                                   |

> [!tip] Key idea
> Your project is a comparison of explanations. “Property” is a bundle of many things (habitat, management, year, survey dates, observers). Habitat measured at each point is a specific, testable explanation. The models ask how much of the bundle the specific explanation can replace.

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Akaike Weight]], [[Breeding Season Timing]], [[Focal Species]], [[Mixed Effects Model]], [[Random Intercept]], [[Rate Ratio]], [[Sampling Unit]], [[Spatial Autocorrelation]], [[Spatial Covariance]], [[Standard Deviation]], [[Underdispersion]], [[check_overdispersion()]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive - How to Use This Guide]]
- **Next:** [[Project Deep Dive 01 - The Ecology Behind the Question]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
