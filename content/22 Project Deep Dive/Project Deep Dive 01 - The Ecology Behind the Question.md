---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 1"
status: growing
---

# Project Deep Dive 01 - The Ecology Behind the Question

> [!summary] In plain words
> Why grassland birds are declining, why trees matter to them, what [[Species Richness|species richness]] hides, how [[Spatial Covariance|spatial covariance]] is built from satellite pixels, the five properties, and the two hypotheses.

← [[Project Deep Dive 00 - The Whole Project on One Page|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 02 - How the Data Were Collected|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 1. The ecology behind the question.*

## 1.1 Grasslands and why their birds are in trouble

A **grassland** is an ecosystem dominated by grasses and [[Plant Functional Groups|forbs]] (non-woody flowering plants) with few trees. Grasslands stay open because something keeps trees out: fire, grazing, mowing, flooding or a dry climate. When that pressure stops, shrubs and trees move in. Ecologists call this **[[Woody Encroachment|woody encroachment]]**.

**Grassland birds** are species that need open grassland to breed: they nest on or near the ground in grass and feed on insects and seeds there. Your paper’s first sentence states the problem. Grassland birds have declined faster than almost any other group of North American birds since 1970, mainly because grassland was converted to crops and other uses and because trees and shrubs spread into what was left (Brennan and Kuvlesky 2005; Rosenberg et al. 2019). Rosenberg et al. (2019) estimated that North American grassland birds lost more than half of their breeding population over that period.

What remains is often **fragmented**: small patches of grassland separated by woodland, farmland and roads. Your five properties are fragments of this kind on conservation land in Arkansas.

## 1.2 Why trees matter to grassland birds

Trees change a grassland in several ways at once. They take up space that was open, they create **edges** (boundaries between two habitat types), and they can give perches and cover to predators. Two ideas from the literature in your Introduction follow from this.

- **Tree avoidance.** Many [[Habitat Specialist|grassland specialists]] avoid trees and the edges they create (Thompson et al. 2014).

- **[[Area Sensitivity|Area sensitivity]].** Many grassland species occur less often or at lower density in small patches than in large ones. [[Edge Effects|Edge effects]] are one proposed reason: a small patch is “all edge” (Ribic et al. 2009).

Berry et al. (2026), the study your data come from, showed that six declining grassland species in Arkansas avoided tree-grass boundaries and were most likely to occur in grassland **cores**: the parts of a patch far from trees.

> [!tip] Key idea
> Trees are bad news for grassland specialists but good news for woodland and shrubland birds. A point next to a forest edge can hold birds of both habitats, so it may have *more* species in total even though it is *worse* for grassland birds. Your two responses were chosen to separate these two stories.

## 1.3 Generalists, specialists and what your data are made of

Most of the birds at your points are not grassland specialists. The table below lists the ten species found at the most points (from the data, 376 points).

| **Rank** | **Code** | **Species**          | **Points where detected** | **Typical habitat**                           |
|----------|----------|----------------------|---------------------------|-----------------------------------------------|
| 1        | INBU     | Indigo Bunting       | 325                       | Brushy edges and shrubby fields               |
| 2        | NOCA     | Northern Cardinal    | 312                       | Thickets and woodland edges                   |
| 3        | AMCR     | American Crow        | 275                       | Almost anywhere (a [[Habitat Generalist\|generalist]])                |
| 4        | YBCH     | Yellow-breasted Chat | 225                       | Dense shrubby thickets                        |
| 5        | RWBL     | Red-winged Blackbird | 221                       | Marshes, wet fields and open country          |
| 6        | COYE     | Common Yellowthroat  | 205                       | Dense low vegetation, often wet               |
| 7        | TUTI     | Tufted Titmouse      | 193                       | Deciduous woodland                            |
| 8        | DICK     | Dickcissel           | 149                       | Grasslands and hayfields (a [[Focal Species\|focal species]])    |
| 9        | FISP     | Field Sparrow        | 143                       | Old fields and shrubby grassland              |
| 10       | [[Northern Bobwhite\|NOBO]]     | Northern Bobwhite    | 130                       | Grassland and shrub mosaics (a focal species) |

Seven of the ten are birds of shrubs, edges and woodland, or generalists. The first true grassland specialist, the Dickcissel, is eighth. So a count of *all* species at a point is mostly a count of edge and woodland birds, which is why your hypotheses predicted that all-species richness would rise near trees.

Birds in the data are recorded by **four-letter [[Four-Letter Species Codes|alpha codes]]** (DICK = Dickcissel, NOBO = Northern Bobwhite). Each code stands for one species, which is why a stray space in a code (” FISP” instead of “FISP”) would make R count one species as two (Section [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks|2.6]]).

## 1.4 Species richness: what it measures and what it hides

**Species richness** is simply the number of different species. In your project it is **cumulative richness**: the number of different species detected on the ground at a point across its three visits. The point BK1001, for example, had 6, 7 and 6 species on its three visits, but some species repeated, so its cumulative richness was 11 (worked through in Section [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.3 A worked example: point BK1001|3.3]]).

Richness is easy to understand, but it hides three things.

1. **Identity.** Eleven woodland species and eleven grassland species both give a richness of 11.

2. **Abundance.** One Dickcissel and thirty Dickcissels both count as one species.

3. **Detection.** Richness counts species that were *detected*, not species that were *present*. A quiet bird that was missed does not count. This is **[[Imperfect Detection|imperfect detection]]**, and it is why your models include wind and sky, the conditions that affect how well observers detect birds (Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.16 Wind and sky: detection covariates|4.16]]).

> [!warning] Watch out
> “Observed richness” is always an underestimate of true richness, by an unknown amount that can differ between places and days. Your paper is careful to say “species detected”, and you should say the same in your presentation.

## 1.5 Two responses: all species and the six focal species

Your models are fit twice, to two different **responses** (the variable a model tries to explain).

- **All-species richness** (`CumRichness`): every species detected on the ground. It ranged from 3 to 22 species per point, with a mean of 11.3.

- **Focal richness** (`CumFocalRichness`): only the six declining grassland species studied by Berry et al. (2026). It ranged from 0 to 4, with a mean of 0.97. At 147 points none of the six was detected, 115 points had one, 93 had two, 20 had three and one point had four (from the data).

| **Code** | **Species**               | **Points where detected (of 376)** |
|----------|---------------------------|------------------------------------|
| DICK     | Dickcissel                | 149                                |
| NOBO     | Northern Bobwhite         | 130                                |
| [[Eastern Meadowlark\|EAME]]     | Eastern Meadowlark        | 55                                 |
| [[Scissor-tailed Flycatcher\|STFL]]     | Scissor-tailed Flycatcher | 16                                 |
| [[Loggerhead Shrike\|LOSH]]     | Loggerhead Shrike         | 8                                  |
| [[Eastern Kingbird\|EAKI]]     | Eastern Kingbird          | 7                                  |

Dickcissel and Northern Bobwhite together make up 76% of all focal detections at points, and adding Eastern Meadowlark brings this to 92% (from the data). In practice, focal richness is mostly “how many of Dickcissel, Bobwhite and Meadowlark were found here”.

> [!example] In your project
> Across points, the two responses were weakly *negatively* correlated (Spearman’s ρ = −0.21, in the Results). The points with the most species overall were generally not the points with the most grassland specialists. This single number is the simplest evidence that total richness is a poor measure of grassland quality.

## 1.6 Spatial covariance: measuring whether trees and grass are separated

Your habitat data include an unusual variable, **spatial covariance**, taken from Berry et al. (2026) and the data release (Roberts et al. 2025). To understand it, build it up in three steps.

**Step 1: cover maps.** The [[Rangeland Analysis Platform]] (RAP) produces maps that estimate, for every 30 m × 30 m square of ground (a **pixel**), the [[Percent Cover|percent cover]] of different plant groups. Two of them matter here: tree cover and perennial forb and grass cover (called “grass” below for short). Your values come from the 2022 maps.

**Step 2: a window around each point.** Around each survey point, take a square block of pixels: 3 × 3, 9 × 9 or 27 × 27 pixels. Because each pixel is 30 m wide, these windows are 90 m, 270 m and 810 m on a side, covering 0.81, 7.29 and 65.61 hectares (ha). The largest window reaches about 405 m from the point, close to the 400 m distance to which birds were counted.

**Step 3: covariance within the window.** **Covariance** measures whether two quantities go up and down together. For the n pixels in a window, with tree cover T and grass cover G,

Cov(T, G) = (1/n) × Σ (T<sub>i</sub> − T̄) × (G<sub>i</sub> − Ḡ)

where T̄ and Ḡ are the window averages and Σ means “add up over all pixels”. For each pixel you ask: is tree cover above or below average, and is grass cover above or below average? If the answers are opposite (lots of tree where there is little grass, and the reverse), each product is negative and the covariance is negative. If they match, it is positive. If one of them does not vary at all, every product is zero.

![[Project Deep Dive Fig 1.1.png|700]]

*Figure 1.1. Three made-up 3 × 3 windows showing how the sign of spatial covariance arises. A: trees in one column and grass in the others, a tree-grass boundary, gives a negative value. B: no trees at all, so tree cover never varies, gives exactly zero. C: tree and grass cover rise together, giving a positive value.*

The data release defines the meaning of the sign, and your paper repeats it (Roberts et al. 2025):

| **Value** | **Meaning**                                                               |
|-----------|---------------------------------------------------------------------------|
| Negative  | Tree and grass cover are spatially separated, as at a tree-grass boundary |
| Near zero | No spatial relationship between them; can indicate a grassland core       |
| Positive  | Trees and grass co-occur                                                  |

> [!warning] Watch out
> “Near zero” means *no relationship*, and that has more than one cause. A pure grassland with no trees gives zero (Figure 1.1B), but so would an unbroken forest (grass never varies) or a uniform crop field. That is why the data release says near-zero values *can* indicate a core, not that they always do. In your models, a lower (more negative) value simply means a stronger tree-grass boundary in the window.

**Units and ranges in your data.** Cover is in percent, so covariance is in percent × percent, called “covariance units” in your paper. The values are large because percentages are large numbers. Across your 376 points (from the data):

| **Variable** | **Window**         | **Mean** | **SD** | **Minimum** | **Maximum** |
|--------------|--------------------|----------|--------|-------------|-------------|
| `SpCov3`     | 3 × 3 (0.81 ha)    | −56      | 132    | −934        | 185         |
| `SpCov9`     | 9 × 9 (7.29 ha)    | −149     | 218    | −1,209      | 168         |
| `SpCov27`    | 27 × 27 (65.61 ha) | −220     | 243    | −1,007      | 181         |

Most points have negative values (60% of points at 0.81 ha, 66% at 7.29 ha and 71% at 65.61 ha; from the data), so at most points some separation of trees and grass lies inside the window, more often in the larger windows that reach farther out. `SpCov3` is strongly **skewed**: half the points lie between −76 and +0.7, but a few are far below, down to −934, which is 6.7 standard deviations below the mean (from the data). Keep that in mind when you read the focal result for `SpCov3` in Part [[Project Deep Dive 07 - Every Result Explained|7]].

## 1.7 Tree cover and scrub cover within 50 m

The habitat file also gives the percent of woodland (`WD50`), forest (`FO50`) and scrub (`SC50`) within 50 m of each point. Your wrangling script builds two covariates from them:

- **Tree cover** (`Tree50`) = woodland + forest within 50 m.

- **Scrub cover** (`Scrub50`) = scrub within 50 m.

In the data these values come in steps of 10 percentage points (0, 10, 20 and so on up to 100). Tree cover averaged 36% (SD 35); 135 points had none and 41 points were completely surrounded by trees within 50 m. Scrub cover was usually absent: 314 of the 376 points had none, so its mean is only 7.5% (SD 20) (from the data).

Tree cover within 50 m and spatial covariance measure different things. Tree cover is *how much* tree is right next to the point. Spatial covariance is *how trees and grass are arranged* across a larger window. They were only weakly correlated (Spearman’s ρ = −0.24 to −0.39 between the cover variables and the three scales; Section [[Project Deep Dive 05 - Choosing Among Models with AICc#5.10 Collinearity: why each model has only one spatial scale|5.10]]), which is why it makes sense to put both in the same model.

> [!question] Check yourself (Q1)
> A point sits in the middle of a large hayfield with no trees for a kilometer in any direction. What would you expect for its tree cover within 50 m and for its spatial covariance at 65.61 ha, and why?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q1|Q1 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## 1.8 The five properties

The five properties are national wildlife refuges and a military training area that manage grassland. Each was surveyed in only one year. The table combines the [[README]], the data release and your results files.

| **Code** | **Property**                        | **Year** | **Survey dates** | **Points used (of points surveyed)** | **Mean all-species richness** | **Mean focal richness** | **Mean tree cover (%)** | **Mean** `SpCov27` |
|----------|-------------------------------------|----------|------------------|--------------------------------------|-------------------------------|-------------------------|-------------------------|--------------------|
| BK       | Bald Knob National Wildlife Refuge  | 2022     | Jun 24 to Jul 12 | 94 (96)                              | 9.0                           | 1.64                    | 15                      | −117               |
| CR       | Camp Robinson Special Use Area      | 2023     | May 16 to 22     | 35 (47)                              | 14.4                          | 0.63                    | 54                      | −349               |
| DC       | Dark Corner tract, Cache River NWR  | 2022     | Jun 7 to Jul 12  | 93 (93)                              | 12.5                          | 0.72                    | 43                      | −337               |
| HB       | Holla Bend National Wildlife Refuge | 2023     | Jun 1 to 9       | 62 (84)                              | 12.4                          | 0.35                    | 56                      | −122               |
| HO       | Howell tract, Cache River NWR       | 2022     | Jun 6 to Jul 12  | 92 (96)                              | 10.3                          | 1.09                    | 32                      | −225               |

Look at the pattern before any model is fit. Bald Knob has the least tree cover and the most focal species but the fewest species overall. Holla Bend has the most tree cover and the fewest focal species. Camp Robinson has the most negative spatial covariance (the strongest tree-grass boundaries) and the most species overall. Habitat lines up with the property differences, which is a first hint that habitat can explain part of them. The models in Parts [[Project Deep Dive 05 - Choosing Among Models with AICc|5]] to [[Project Deep Dive 07 - Every Result Explained|7]] test this properly.

## 1.9 The research question and hypotheses

Your paper asks how much of the variation in the number of bird species at a survey point is explained by the habitat around the point, and how much of the difference among properties that habitat accounts for. It sets up two competing hypotheses and a question about scale.

|                            | **H1, property identity**                                                                                                  | **H2, local habitat**                                                                                                |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| The claim                  | Richness differs among properties for reasons beyond the measured habitat, such as management history                      | Richness depends on the habitat around each point, and property differences mostly reflect habitat                   |
| What the models would show | Habitat models improve little on M0 (property only), and most of the among-property variation remains after adding habitat | Habitat models are much better supported than M0, and adding habitat removes most of the among-property variation    |
| What actually happened     | Not supported as the main explanation                                                                                      | Supported: habitat models beat M0 by 29.5 and 42.7 [[AICc]] units and removed 52% and 58% of the among-property variance |

Under H2 you also predicted the *direction* of the effects, opposite for the two responses:

- **All species:** higher at tree-grass edges (more negative spatial covariance) and with more tree cover, because edges add woodland birds.

- **Focal species:** higher in [[Grassland Core Habitat|grassland cores]] and lower with more tree cover (Thompson et al. 2014; Berry et al. 2026).

The **scale question**, with no prediction: at which of the three window sizes does spatial covariance best explain richness?

> [!tip] Key idea
> H1 and H2 are not tested with a single p-value. They are tested by *comparing models*: does adding habitat make the model much better (H2), and does it shrink the leftover differences among properties (H2), or not (H1)?

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Area Sensitivity]], [[Eastern Kingbird]], [[Eastern Meadowlark]], [[Edge Effects]], [[Focal Species]], [[Four-Letter Species Codes]], [[Grassland Core Habitat]], [[Habitat Generalist]], [[Habitat Specialist]], [[Imperfect Detection]], [[Loggerhead Shrike]], [[Northern Bobwhite]], [[Percent Cover]], [[Plant Functional Groups]], [[README]], [[Rangeland Analysis Platform]], [[Scissor-tailed Flycatcher]], [[Spatial Covariance]], [[Species Richness]], [[Woody Encroachment]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 00 - The Whole Project on One Page]]
- **Next:** [[Project Deep Dive 02 - How the Data Were Collected]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
