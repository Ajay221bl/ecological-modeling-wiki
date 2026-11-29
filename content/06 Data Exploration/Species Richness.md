---
type: atomic
tags:
  - exploration
  - flashcards/eco/exploration
description: "Species richness is the number of different species recorded in a sample or place; in the grassland bird project it is cumulative richness, the number of different species detected at a point across its three visits."
aliases:
  - "Richness"
  - "Number of species"
status: seedling
---

# Species Richness

> **You need first:** [[Point Count Survey]] (stand at a spot and record every bird) · [[Count Data]] (whole numbers 0, 1, 2, …)

**In one line:** species richness is simply *how many different kinds* of species were recorded, no matter how many individuals of each.

**The picture.** An ice-cream shop with 30 flavours has higher richness than one with 5, even if the second sells far more ice cream. Richness counts the flavours on the board, not the scoops sold. Four meadowlarks, two Dickcissels and one Field Sparrow are 7 birds (abundance) but 3 species (richness).

**Build it from zero, with your data: point BK1001.** Bald Knob point BK1001 was visited on July 8, 11 and 12, 2022.

| Visit | Species detected on the ground | Richness that visit |
|---|---|---|
| 1 | Barn Swallow, Blue Jay, Common Yellowthroat, Indigo Bunting, Red-winged Blackbird, Yellow-breasted Chat | 6 |
| 2 | Bell's Vireo, Blue Grosbeak, Carolina Chickadee, Common Yellowthroat, Field Sparrow, Indigo Bunting, Red-winged Blackbird | 7 |
| 3 | Blue Grosbeak, Common Yellowthroat, Field Sparrow, Indigo Bunting, Northern Cardinal, Yellow-breasted Chat | 6 |

Your response is **cumulative richness**: list every species seen on *any* visit, once each. That gives 11 species, **not 6 + 7 + 6 = 19**, because Common Yellowthroat and Indigo Bunting turned up every time and others twice. Focal richness at BK1001 is 0: none of the six focal grassland species was found ([[Focal Species]]).

Across your 376 points, all-species richness ranged from **3 to 22 (mean 11.3)** and focal richness from **0 to 4 (mean 0.97)** ([[Project Deep Dive 01 - The Ecology Behind the Question]]).

**Why it is modelled as a count.** Richness is a whole number that can't go below zero, so it gets a count model such as [[Poisson Regression|Poisson regression]] rather than a straight line ([[Why Poisson instead of linear regression for richness]]). It also has a ceiling, since a point can't hold more species than the regional pool, which is why richness tends to be *less* variable than a Poisson count ([[Underdispersion]]).

**What richness hides.**
1. *Identity:* 11 woodland species and 11 grassland species both score 11. That's why you also modelled focal richness.
2. *Abundance:* one Dickcissel and thirty Dickcissels both count as one species.
3. *Detection:* richness counts species *detected*, not species present. A quiet bird that was missed doesn't count ([[Why observed richness is not true richness]]).
4. *Effort:* more visits, longer counts or a bigger radius always add species, so compare richness only at equal effort ([[Sampling Effort]]). Your script keeps exactly three visits per point for this reason.

**Watch out.**
- *"Richness = diversity."* Richness is one part; diversity indices also weigh how evenly individuals are spread among species ([[Diversity Index]]).
- *"More species = better habitat."* Not for grassland birds: edges add woodland species, so all-species richness can rise while grassland specialists fall ([[Why all-species and focal-species richness can disagree]]). In your data the two were weakly *negatively* correlated (Spearman's ρ = −0.21).
- *Say "species detected"*, not "species present", when you present.

```r
library(dplyr)
bk1001 <- data.frame(
  visit   = rep(1:3, c(6, 7, 6)),
  species = c("BARS","BLJA","COYE","INBU","RWBL","YBCH",
              "BEVI","BLGR","CACH","COYE","FISP","INBU","RWBL",
              "BLGR","COYE","FISP","INBU","NOCA","YBCH"))
bk1001 |> count(visit)                    # 6, 7, 6 species per visit
n_distinct(bk1001$species)                # 11: cumulative richness, not 19
```

**Use it.** At one point, visit 1 found Dickcissel and Northern Bobwhite; visit 2 found Dickcissel only; visit 3 found Dickcissel, Eastern Meadowlark and an Indigo Bunting. (1) Cumulative all-species richness? (2) Focal richness?
*Answers:* (1) 4 (Dickcissel, Bobwhite, Meadowlark, Indigo Bunting). (2) 3 (Dickcissel, Bobwhite, Meadowlark are focal; Indigo Bunting is not).

**Explain it back:** why is BK1001's cumulative richness 11 and not 19?

## Connections
- **Builds on:** [[Point Count Survey]], [[Count Data]]
- **Leads to:** [[Poisson Regression]], [[Underdispersion]], [[Sampling Effort]], [[Detection Probability]], [[Diversity Index]], [[Focal Species]]
- **Used in the project:** [[Project Deep Dive 01 - The Ecology Behind the Question]], [[Project Deep Dive 03 - From Raw Records to One Row per Point]], [[Why observed richness is not true richness]], [[Why all-species and focal-species richness can disagree]], [[Why Poisson instead of linear regression for richness]]
- **Go deeper:** [[Course Website]], [[Data Exploration]]
- **Part of:** [[MOC 04 - Data Exploration|MOC - Data Exploration]]

## Flashcards

What is species richness?
??
The number of different species recorded in a sample or place, regardless of how many individuals of each.
++++

What is cumulative richness in the grassland bird project?
??
The number of different species detected on the ground at a point across its three visits, each species counted once.
++++

BK1001 had 6, 7 and 6 species on its visits. Why is its cumulative richness 11?
??
Several species were found on more than one visit, and each is counted only once.
++++

Name three things richness hides.
??
Species identity, abundance, and imperfect detection (also effort).
++++
