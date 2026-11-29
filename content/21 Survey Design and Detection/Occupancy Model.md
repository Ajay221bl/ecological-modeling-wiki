---
type: atomic
tags:
  - survey-design
  - detection
  - hierarchical-models
  - flashcards/eco/survey
description: "An occupancy model uses repeat visits to estimate two separate probabilities: ψ, that a species really occupies a site, and p, that you detect it on one visit when it is there."
aliases:
  - "occupancy models"
  - "site occupancy model"
status: seedling
---

# Occupancy Model

> **You need first:** [[Repeat-Visit Design]] (several visits to the same site in one season) · [[Detection Probability]] (p, the chance of noticing a species that is there) · [[Probability]] (a number from 0 to 1 for how likely something is)

**In one line:** an occupancy model splits "did we see it?" into two questions, "is it really there?" (ψ, psi) and "if it's there, do we notice it on a visit?" (p), and uses repeat visits to estimate both.

**The picture.** You record no Dickcissel at a point. Two stories fit: it isn't there, or it's there and kept quiet. One visit can't tell them apart. But if, at other points, Dickcissels often show up on only some visits, you learn how often a present bird is missed, and you can judge how believable an all-zeros point is.

**Build it from zero, with numbers.** Write each point's **[[Detection History|detection history]]** as 1 (seen) or 0 (not) per visit. Then:
- History **1 0 1**: the species must be present and was seen, missed, seen: probability ψ × p × (1 − p) × p.
- History **0 0 0**: either present and missed three times, *or* absent: ψ × (1 − p)³ + (1 − ψ).

Try p = 0.5 and 3 visits. A present bird is missed all three times with chance 0.5³ = 0.125, so 87.5% of occupied sites show at least one detection. If 40 of 100 sites had at least one detection, about 40 / 0.875 ≈ **46** sites are really occupied: true occupancy about 0.46, not the naive 0.40 ([[Naive vs Estimated Occupancy]]). Real software finds the ψ and p that make all the histories most probable, but that's the logic.

**Why two layers?** It's the same split Hobbs and Hooten use for hierarchical models: a [[Process Model|process model]] for what is true (occupied or not) and a [[Data Model|data model]] for how we observed it ([[Hobbs and Hooten 2015 Ch6]], [[Hierarchical Model]]). A plain "seen or not" model estimates ψ × p mixed together, so anything that lowers detection (wind, a quieter observer) looks as if it lowers presence ([[Imperfect Detection]]). Covariates can go on either layer: habitat on ψ, weather or observer on p ([[Detection Covariates]]).

**In your project.** Occupancy models were *not* used in the Final Draft; they are the main "next step". Your richness counts mix presence and detection, and your data show detection is often low: most species at a point were seen on only one of three visits, and 53% of focal species-at-point records were single-visit detections. Dickcissel, the most widespread focal species, was detected at 149 of 376 points; an occupancy model would ask how many more points it really used. Berry et al. (2026) fit a **[[Multi-species Occupancy Model|multi-species occupancy model]]** to these same surveys, which also estimates true richness as the sum of occupancy across species ([[Project Deep Dive 12 - Advanced Topics and Next Steps]], [[Berry et al. 2026]]).

**Watch out.**
- *Occupancy is not abundance.* It's yes-or-no presence, not how many ([[Occupancy vs Abundance vs Richness]]).
- *Zeros aren't absences* until detection is accounted for.
- *Visits must be close enough in time that presence doesn't change* ([[Closure Assumption]]).
- *Notation clash:* occupancy papers use ψ for occupancy, but in one of Hobbs and Hooten's examples ψ is a detection probability. Check which a source means.

```r
p <- 0.5; K <- 3
1 - (1 - p)^K                                   # 0.875: chance an occupied site shows at least one detection
40 / (1 - (1 - p)^K)                            # about 46 occupied sites out of 100
psi <- 0.46
c(h101 = psi * p * (1 - p) * p,                 # probability of history 1 0 1
  h000 = psi * (1 - p)^K + (1 - psi))           # probability of history 0 0 0
# Fitting one for real (needs the unmarked package):
# library(unmarked); umf <- unmarkedFrameOccu(y = dh, siteCovs = habitat, obsCovs = list(wind = wind))
# occu(~ wind ~ tree, data = umf)               # detection formula first, then occupancy
```

**Use it.** A species has ψ = 0.6 and p = 0.4, with 2 visits per site. (1) Probability of history 1 1? (2) Probability of 0 0? (3) What fraction of sites would look empty though occupied?
*Answers:* (1) 0.6 × 0.4 × 0.4 = 0.096. (2) 0.6 × 0.6² + 0.4 = 0.616. (3) 0.6 × 0.36 = 0.216, so about 22% of all sites (36% of the occupied ones).

**Explain it back:** why can't a single visit tell "absent" from "present but missed", and how do repeat visits fix that?

## Connections
- **Builds on:** [[Repeat-Visit Design]], [[Detection Probability]], [[Probability]], [[Detection History]], [[Closure Assumption]], [[Occupancy]]
- **Leads to:** [[Naive vs Estimated Occupancy]], [[Multi-species Occupancy Model]], [[Detection Covariates]], [[Occupancy Workflow in R]], [[Occupancy vs Abundance vs Richness]]
- **Builds on the idea of:** [[Hierarchical Model]], [[Process Model]], [[Data Model]], [[Imperfect Detection]]
- **Used in the project:** [[Project Deep Dive 12 - Advanced Topics and Next Steps]], [[Why observed richness is not true richness]], [[How the project could grow into Bayesian and occupancy models]]
- **Go deeper:** [[Hobbs and Hooten 2015 Ch6]], [[Berry et al. 2026]]
- **Part of:** [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]]

## Flashcards

What two probabilities does an occupancy model estimate?
??
ψ, the probability a site is occupied, and p, the probability of detecting the species on one visit when it is present.
++++

What is the probability of detection history 0 0 0 with 3 visits?
??
ψ(1 − p)³ + (1 − ψ): present and missed three times, or absent.
++++

Why does a plain seen/not-seen model mislead?
??
It estimates ψ × p together, so lower detection looks like lower presence.
++++

Did the grassland bird Final Draft use occupancy models?
??
No. Occupancy (especially multi-species, as in Berry et al. 2026) is the main next step for separating presence from detection.
++++
