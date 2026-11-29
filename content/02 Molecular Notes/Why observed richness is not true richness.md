---
type: molecular
tags:
  - molecular
  - detection
  - survey-design
  - flashcards/eco/why
aliases:
  - "Observed vs true richness"
  - "apparent richness"
status: seedling
---

# Why observed richness is not true richness

> [!summary] In plain words
> A point count lists species *detected*, not species *present*. Quiet, rare or distant birds get missed, so observed richness is always a minimum. Your own data show how much one visit misses: about 6 species per visit but 11.3 across three, and most species at a point were caught on only one visit. Say "species detected" when you present, and know that occupancy models are the formal fix.

> **You need first:** [[Species Richness]] (the number of species recorded) · [[Imperfect Detection]] (present species can be missed) · [[Detection Probability]] (the chance of noticing a species that is there)

**In one line:** observed richness = species present *and* detected, which is always less than or equal to the species really present, by an amount that can change from place to place and day to day.

**The reasoning, step by step.**
1. **Each species has its own chance of being detected.** A loud, common bird might be detected on 90% of visits; a quiet, rare one on 20%.
2. **Missing any present species lowers the count.** If a point really holds 12 species and you miss two quiet ones, you record 10.
3. **A number example (made-up).** A point has 10 species, each detected with probability 0.5 per visit. One visit detects on average 10 × 0.5 = 5. Three visits detect each species at least once with probability 1 − 0.5³ = 0.875, so on average 8.75. Even three visits miss about 1.25 species.
4. **If detection differs between points, comparisons are biased.** Windier mornings, noisier roadside points or different observers lower detection, which looks like lower richness ([[Why include wind and sky]]).

**In your project.** Your data show detection is far from perfect ([[Project Deep Dive 03 - From Raw Records to One Row per Point]]):
- A single visit found **6.0** species per point on average; the three visits together found **11.3**.
- Most species found at a point were detected on only **one** of the three visits; for focal species, 194 of 365 species-at-point records (**53%**) were one-visit detections.
- The steep drop from "one visit" to "all three" suggests some species were missed on all three visits.
- Wind cut all-species detections by about 17% per step of mean wind (rate ratio 0.83).

What you did about it: kept exactly three visits per point so effort is equal, combined them into cumulative richness, and put wind and sky in every model. What you didn't do: estimate detection directly. That's the job of [[Occupancy Model|occupancy models]], and a multi-species occupancy model like Berry et al.'s estimates true richness as the sum of occupancy probabilities across species ([[Multi-species Occupancy Model]], [[Project Deep Dive 12 - Advanced Topics and Next Steps]]).

**Watch out.**
- *"Richness at BK is 9.0."* Say "9.0 species detected per point".
- *Equal effort helps but doesn't fix it.* Equal effort makes the *rules* the same everywhere; detection can still differ by habitat (a bird is easier to hear in open grass than in a thicket).
- *Habitat effects could partly be detection effects.* If birds are harder to detect near trees, part of the "fewer focal species with more trees" could be fewer *detections*. The effect is large (35% per SD), but this is a limitation worth naming.

```r
S <- 10; p <- 0.5
c(one_visit = S * p, three_visits = S * (1 - (1 - p)^3))     # 5 and 8.75 species detected on average
p_det <- c(0.9, 0.9, 0.6, 0.5, 0.3, 0.2)                      # six species, different detectability
round(sum(1 - (1 - p_det)^3), 2)                              # expected detected over 3 visits: 4.95 of 6
```

**Use it.** At a point with 8 species, each detected with probability 0.4 per visit: (1) expected species detected on one visit? (2) Over three visits? (3) How many missed entirely?
*Answers:* (1) 8 × 0.4 = 3.2. (2) 8 × (1 − 0.6³) = 8 × 0.784 = 6.27. (3) About 1.7 species.

**Explain it back:** why is observed richness a minimum, and why does that matter more when detection differs between places?

## Connections
- **Built from:** [[Species Richness]], [[Imperfect Detection]], [[Detection Probability]], [[Repeat-Visit Design]], [[Point Count Survey]]
- **Leads to:** [[Occupancy Model]], [[Multi-species Occupancy Model]], [[Why include wind and sky]], [[Sampling Effort]]
- **Used in the project:** [[Project Deep Dive 03 - From Raw Records to One Row per Point]], [[Project Deep Dive 09 - Limitations Honestly]], [[Project Deep Dive 12 - Advanced Topics and Next Steps]]
- **Go deeper:** [[Berry et al. 2026]], [[Hobbs and Hooten 2015 Ch6]]
- **Part of:** [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]]

## Flashcards

Why is observed richness not true richness?
??
It counts species detected; present species that were missed are not counted, so it is a minimum.
++++

How many species did one visit vs three visits find per point on average?
??
6.0 on a single visit vs 11.3 across three visits.
++++

What share of focal species-at-point records came from only one visit?
??
53% (194 of 365).
++++

What model separates presence from detection?
??
An occupancy model (multi-species occupancy models can estimate true richness).
++++
