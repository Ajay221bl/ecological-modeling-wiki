---
type: molecular
tags:
  - molecular
  - landscape-ecology
  - remote-sensing
  - flashcards/eco/why
aliases:
  - "Choosing the window size"
  - "Which spatial covariance scale"
status: seedling
---

# Why the window size is a choice of scale

> [!summary] In plain words
> Spatial covariance depends on how big a square of land you look at. A small window sees only what's right next to the point; a big one reaches out to woodland edges hundreds of metres away. Nobody knows in advance which distance matters to a bird, so your project computed the measure at three window sizes, put each in its own model, and let AICc say which fit best. All-species richness was explained best by the largest window (65.61 ha); focal richness, weakly, by the smallest (0.81 ha).

> **You need first:** [[Spatial Covariance]] (whether trees and grass are separated inside a window) · [[Spatial Scale]] (the size of area a measurement describes) · [[AICc]] (the score used to compare models)

**In one line:** the window size decides *how far from the point* you're describing the landscape, and different birds may respond at different distances, so scale is something to test, not assume.

**The reasoning, step by step.**
1. **Same place, different zoom.** Zoomed in, a point sits in pure grass. Zoom out and a forest appears at the edge of the map. Neither view is wrong; they answer different questions.
2. **The three windows, worked out.** Pixels are 30 m wide.

| Window | Side | Area | Reaches about |
|---|---|---|---|
| 3 × 3 (`SpCov3`) | 90 m | 0.81 ha | 45 m from the point |
| 9 × 9 (`SpCov9`) | 270 m | 7.29 ha | 135 m |
| 27 × 27 (`SpCov27`) | 810 m | 65.61 ha | 405 m |

Each step is 3 times wider and 9 times the area. For comparison, a 50 m circle around the observer is 3.14 × 50² = 7,850 m² ≈ 0.79 ha, almost the 3 × 3 window, and the largest window reaches about as far as birds were counted (400 m).
3. **Bigger windows catch more edge.** Most of your points have negative values at every scale, and the share rises with window size: 60%, 66% and 71% of points. A bigger square is more likely to include a woodland edge.
4. **The values aren't on one ruler.** −100 in a 7.29 ha window doesn't mean the same as −100 in a 0.81 ha window. Compare points within one scale.
5. **So test it.** Fit the same model at each scale and compare. Don't put all three in one model: they overlap, so they're correlated (Spearman's ρ = 0.62, 0.76 and 0.47 between pairs), and the model can't separate their effects ([[Collinearity]]).

**In your project.** Each candidate model used one scale only: M2a, M2b, M2c (spatial covariance alone) and M3a, M3b, M3c (plus tree and scrub cover), at 0.81, 7.29 and 65.61 ha.

| | All species (AICc) | Focal species (AICc) |
|---|---|---|
| 0.81 ha (M3a) | 1,903.3 | **858.8 (best)** |
| 7.29 ha (M3b) | 1,899.5 | 862.5 |
| 65.61 ha (M3c) | **1,891.1 (best)** | 862.5 |

For all species, support rose clearly with scale (M3c 8.4 units ahead of M3b), and the rate ratio of 0.94 per SD means more species toward boundaries in the wider neighbourhood. For focal species the order reversed, smallest best, but the margin is small (3.7 units) and the 0.81 ha effect itself is uncertain (1.15, 0.99 to 1.34). A plain reading: the total count reflects how much woodland edge is in the wider area, because woodland birds come in from it, while specialists respond, if at all, to what's right beside them ([[Project Deep Dive 07 - Every Result Explained]], [[Why all-species and focal-species richness can disagree]]).

**Why this isn't data dredging.** All three scales were named before fitting, each in its own model, all fit once and all reported. Picking the best of three pre-planned options is a legitimate test of scale ([[Why build the candidate model set before seeing the data]]).

**Watch out.**
- *"The biggest window is best for everything."* It was best for all species, not for focal species.
- *Big windows overlap.* With neighbouring points often about 400 m apart, 810 m windows around them share much of their area, so their values aren't independent ([[Spatial Autocorrelation]]).
- *All three use 2022 imagery*, including the two properties surveyed in 2023; change between years is assumed small.

```r
side <- 30 * c(3, 9, 27); data.frame(side_m = side, ha = side^2 / 10000, reach_m = side / 2)
pi * 50^2 / 10000                                   # 0.785 ha: a 50 m circle, close to the 3x3 window
c(all_M3b_minus_M3c = 1899.5 - 1891.1, focal_M3b_minus_M3a = 862.5 - 858.8)   # 8.4 vs 3.7 AICc units
```

**Use it.** A colleague puts `SpCov3 + SpCov9 + SpCov27` in one model and finds none significant. Why might that be, and what should they do?
*Answer:* The three are correlated (they overlap), so they compete for the same variation and their standard errors balloon. Fit one scale per model and compare the models.

**Explain it back:** why did the project need to test three window sizes instead of just choosing one?

## Connections
- **Built from:** [[Spatial Covariance]], [[Spatial Scale]], [[Pixels and Spatial Resolution]], [[Moving Window Analysis]], [[Collinearity]], [[AICc]]
- **Leads to:** [[Why all-species and focal-species richness can disagree]], [[Why build the candidate model set before seeing the data]], [[Area Sensitivity]], [[Spatial Autocorrelation]]
- **Used in the project:** [[Project Deep Dive 05 - Choosing Among Models with AICc]], [[Project Deep Dive 07 - Every Result Explained]], [[Candidate Model Set]]
- **Go deeper:** [[Berry et al. 2026]], [[Roberts et al. 2025]]
- **Part of:** [[MOC 25 - Landscape and Remote Sensing|MOC - Landscape and Remote Sensing]]

## Flashcards

What areas do the three spatial covariance windows cover?
??
0.81 ha (3×3, 90 m), 7.29 ha (9×9, 270 m) and 65.61 ha (27×27, 810 m).
++++

Why does each model contain only one window size?
??
The three scales overlap and are correlated (ρ up to 0.76), so together they would compete for the same variation (collinearity).
++++

Which scale was best for each response?
??
All species: 65.61 ha, clearly (8.4 AICc ahead). Focal species: 0.81 ha, weakly (3.7 ahead, effect uncertain).
++++
