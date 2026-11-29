---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 8"
status: growing
---

# Project Deep Dive 08 - What the Results Mean

> [!summary] In plain words
> What the results mean: habitat versus property, opposite responses of all species and [[Focal Species|focal species]], the scale result, why leftover property differences can't be interpreted, and the management message.

← [[Project Deep Dive 07 - Every Result Explained|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 09 - Limitations Honestly|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 8. What the results mean.*

## 8.1 Habitat explains richness far better than property identity

The central result is that local habitat explained bird richness at survey points far better than property identity alone, supporting H2 over H1. Habitat also appeared to account for roughly half of the variation among properties. The word “roughly” matters: that share rests on a variance estimated from only five properties, so it is a rough guide (Harrison et al. 2018). Some variation among properties remained, especially for focal species.

## 8.2 Two groups of birds, opposite responses to trees

The two responses behaved as predicted, in opposite directions.

- **All species** were most numerous near large-scale tree-grass edges and rose slightly with tree and scrub cover close to the point. The likely reason is visible in Section [[Project Deep Dive 01 - The Ecology Behind the Question#1.3 Generalists, specialists and what your data are made of|1.3]]: most of the species at your points are birds of shrubs, edges and woodland, so places where woody and open habitat meet add those species to the grassland community.

- **Focal grassland species** dropped by about a third per SD of tree cover within 50 m. This fits tree avoidance by [[Grassland|prairie]] birds (Thompson et al. 2014) and the avoidance of tree-grass boundaries by these same six species (Berry et al. 2026).

So total richness is a poor measure of grassland quality. The two measures were weakly negatively correlated (ρ = −0.21), and the richest points were generally not those with the most [[Habitat Specialist|grassland specialists]].

## 8.3 Scale: the wider landscape for all species, small cores for specialists

**All species.** [[Spatial Covariance|Spatial covariance]] in the largest window (65.61 ha) explained all-species richness best, and support declined steadily at smaller windows. This suggests that the wider landscape around a point, including woodland several hundred meters away, shapes the overall [[Ecological Community|bird community]] there. The largest window extends about 400 m from the point, the same distance to which birds were counted, so it roughly matches the area each count sampled.

**Focal species.** The best [[Spatial Scale|spatial scale]] was the smallest (0.81 ha), which fits the idea that grassland specialists respond to small cores (Berry et al. 2026). But three facts call for caution:

1. The cover-only model M1 was within 2 [[AICc]] units of the best model, and the spatial covariance interval overlapped 1, so that parameter may be uninformative ([[Uninformative Parameters|Arnold 2010]]).

2. Tree cover within 50 m and spatial covariance in a 90 m window both describe trees close to the point, so they overlap (ρ = −0.29).

3. Focal richness only ranges from 0 to 4, which may carry too little information to separate two overlapping [[Predictor Variable|predictors]].

Tree cover, not spatial covariance, is the clear focal result.

## 8.4 Why the leftover property differences cannot be interpreted

Property is fully [[Confounding|confounded]] with survey year and survey dates, and partly with observers (Section [[Project Deep Dive 02 - How the Data Were Collected#2.5 What is tangled up with what|2.5]]). Camp Robinson, for example, was surveyed in mid-May, when some migrants may still be passing through and many breeding birds sing more than in June and July, so species are likely detected at different rates there. Its high all-species richness, and the low focal richness at Holla Bend, could therefore reflect when and by whom the points were surveyed rather than anything about the properties themselves.

## 8.5 Why this answer is more cautious than the Project Report’s

In the Project Report, the property-plus-habitat model won with weight 1.00. That ranking was partly an artifact of building the combined model from the winner of an earlier comparison, and of habitat-only models that left property out and so treated points within a property as independent. Specifying all models in advance, comparing them once with AICc and accounting for the clustering of points within properties removed both problems. The answer is more modest but more trustworthy: habitat matters, the best model is clear for all species but not for focal species, and the property question is answered by how much variation habitat removes rather than by a single winning model.

## 8.6 What it means for management

Managers conserving declining grassland birds should not use total bird richness as their target. Reducing tree cover within grassland patches may *lower* total richness, by removing woodland and edge species, while improving conditions for the focal grassland species. Protecting the open cores that remain is consistent with the habitat these species used.

## 8.7 The project in one minute (for your presentation)

> Grassland birds are declining, partly because trees invade grasslands. I asked whether the number of bird species at a survey point depends more on the local habitat or on which of five Arkansas properties the point is on. I combined three visits per point, used a Poisson [[Mixed Effects Model|mixed model]] with a [[Random Intercept|random intercept]] for property, and compared eight models chosen in advance with AICc. Habitat won clearly: total [[Species Richness|species richness]] was highest near tree-grass edges, because edges add woodland birds, while the six focal grassland species declined by about a third for each [[Standard Deviation|standard deviation]] of tree cover. Habitat explained about half of the differences among properties. What remains cannot be separated from survey year and dates, because each property was surveyed in only one year. The message for management is that total richness is the wrong target: removing trees may lower it while helping the birds that need open grassland.

> [!question] Check yourself (Q12)
> Someone asks: “If removing trees lowers species richness, isn’t removing trees bad for [[Biodiversity|biodiversity]]?” How do your results answer this?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q12|Q12 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Biodiversity]], [[Confounding]], [[Ecological Community]], [[Focal Species]], [[Grassland]], [[Habitat Specialist]], [[Mixed Effects Model]], [[Predictor Variable]], [[Random Intercept]], [[Spatial Covariance]], [[Spatial Scale]], [[Species Richness]], [[Standard Deviation]], [[Uninformative Parameters]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 07 - Every Result Explained]]
- **Next:** [[Project Deep Dive 09 - Limitations Honestly]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
