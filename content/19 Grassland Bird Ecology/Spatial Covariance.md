---
type: atomic
tags:
  - grassland-bird-ecology
  - landscape-ecology
  - remote-sensing
  - flashcards/eco/grassland
description: "Spatial covariance is a number from satellite cover maps that says whether, inside a square window of land, trees and grass sit in separate zones (negative: a tree-grass boundary), are unrelated (near zero), or rise together (positive)."
aliases:
  - "spatial covariance"
  - "spatial covariance metric"
status: seedling
---

# Spatial Covariance

> **You need first:** [[Covariance]] (do two numbers go up and down together?) · [[Percent Cover]] (how much of a patch of ground a plant group covers) · [[Pixels and Spatial Resolution]] (a satellite map is a grid of 30 m squares)

**In one line:** spatial covariance takes the tree cover and grass cover of every pixel in a square window and asks "where trees are high, is grass low?"; a negative answer means trees and grass are sorted into separate zones, which is what a tree-grass boundary looks like from space.

**The picture.** Imagine two fields, each half covered in grass. In the first, the grass is one solid block and a wood fills the other half: there is a sharp edge between them. In the second, the grass is one block and the rest is bare soil, with no trees anywhere. A map of "how much grass" can't tell these two fields apart. Spatial covariance can, because it looks at *how trees and grass are arranged against each other*.

**Build it from zero, with numbers.** Take a window of 4 pixels. For each pixel, a satellite product (the [[Rangeland Analysis Platform]]) gives grass cover and tree cover in percent.

| Window | Grass in the 4 pixels | Trees in the 4 pixels | Product (grass − mean) × (tree − mean), averaged |
|---|---|---|---|
| A: boundary | 80, 80, 10, 10 (mean 45) | 5, 5, 85, 85 (mean 45) | (+35)(−40) and (−35)(+40) = −1,400 each, so **−1,400** |
| B: no trees | 80, 85, 75, 80 | 0, 0, 0, 0 | trees never move from their mean, every product is 0, so **0** |

So the formula is just: Cov(T, G) = (1/n) × Σ (Tᵢ − T̄)(Gᵢ − Ḡ). For each pixel ask "is tree above or below its average, and is grass?" Opposite answers give a negative product; matching answers a positive one ([[Covariance]]).

The data release reads the sign like this (Roberts et al. 2025): **negative** = trees and grass are separated, as at a tree-grass boundary; **near zero** = no relationship, which *can* indicate a grassland core; **positive** = trees and grass occur together.

![[Project Deep Dive Fig 1.1.png|700]]
*What to look at:* panel A (a column of trees next to grass) gives a negative value, B (no trees) gives exactly zero, C (trees and grass rising together) gives a positive value.

**In your project.** The windows are 3 × 3, 9 × 9 and 27 × 27 pixels of 30 m, so 90, 270 and 810 m on a side, covering **0.81, 7.29 and 65.61 ha**. The columns were renamed `SpCov3`, `SpCov9`, `SpCov27`. Across your 376 points: 0.81 ha mean −56 (SD 132), 7.29 ha mean −149 (SD 218), 65.61 ha mean −220 (SD 243). Bigger windows are more negative because a bigger square is more likely to reach a woodland edge ([[Why the window size is a choice of scale]]). Final results: all-species richness had a [[Rate Ratio|rate ratio]] of **0.94 (0.91 to 0.97) per SD at 65.61 ha**, so about 6% more species per SD *more negative*, that is, toward edges; focal species had 1.15 (0.99 to 1.34) per SD at 0.81 ha, toward cores, but that interval includes 1 ([[Project Deep Dive 07 - Every Result Explained]]).

**Watch out.**
- *"Negative is bad, positive is good."* No. Negative means a boundary is inside the window; it's a description, not a verdict.
- *"Near zero means grassland core."* Only sometimes. A treeless crop field or an unbroken forest also gives zero, because one of the two covers never varies.
- *Not the same as [[Correlation]].* Correlation is covariance rescaled to −1 to +1. Covariance keeps units (percent × percent, "covariance units"), so only compare values from the same window size.
- *Not the same as [[Spatial Autocorrelation]].* That compares one variable with itself at nearby places; this compares two variables within one place.

```r
grass <- c(80, 80, 10, 10); tree <- c(5, 5, 85, 85)       # window A: boundary
mean((grass - mean(grass)) * (tree - mean(tree)))         # -1400
cov(grass, tree)                                          # R divides by n - 1: -1866.7, same sign
grass2 <- c(80, 85, 75, 80); tree2 <- c(0, 0, 0, 0)       # window B: no trees
cov(grass2, tree2)                                        # 0
cor(grass, tree)                                          # -1: correlation is covariance rescaled
c(window_m = 30 * c(3, 9, 27), hectares = (30 * c(3, 9, 27))^2 / 10000)   # 90 270 810 m; 0.81 7.29 65.61 ha
```

**Use it.** A point sits in the middle of a large hayfield with no trees for a kilometre in every direction. (1) What is its spatial covariance at 65.61 ha? (2) A second point is 100 m from a forest edge. Would you expect its value at 65.61 ha to be above or below the first point's?
*Answers:* (1) About zero, because tree cover never varies in the window. (2) Below (negative), because the window now holds a block of trees next to a block of grass.

**Explain it back:** why can two windows with exactly the same amount of grass have very different spatial covariance?

## Connections
- **Builds on:** [[Covariance]], [[Percent Cover]], [[Pixels and Spatial Resolution]], [[Rangeland Analysis Platform]], [[Plant Functional Groups]], [[Mean]], [[Moving Window Analysis]]
- **Leads to:** [[Grassland Core Habitat]], [[Edge Effects]], [[Rate Ratio]], [[Standardizing]], [[Flood Masking]], [[Regime Shifts and Spatial Early Warning Signals]]
- **Compare with:** [[Correlation]], [[Spatial Autocorrelation]]
- **Used in the project:** [[Project Deep Dive 01 - The Ecology Behind the Question]], [[Project Deep Dive 07 - Every Result Explained]], [[Why negative spatial covariance marks a tree-grass boundary]], [[Why the window size is a choice of scale]], [[Why all-species and focal-species richness can disagree]]
- **Go deeper:** [[Berry et al. 2026]], [[Roberts et al. 2025]]
- **Part of:** [[MOC 24 - Grassland Bird Ecology|MOC - Grassland Bird Ecology]], [[MOC 25 - Landscape and Remote Sensing|MOC - Landscape and Remote Sensing]]

## Flashcards

What does a negative spatial covariance mean?
??
Within the window, tree cover is high where grass is low and vice versa: trees and grass are in separate zones, as at a tree-grass boundary.
++++

Why is spatial covariance exactly zero in a window with no trees?
??
Tree cover never differs from its mean, so every product (tree − mean)(grass − mean) is zero.
++++

What areas do the 3×3, 9×9 and 27×27 windows of 30 m pixels cover?
??
0.81 ha, 7.29 ha and 65.61 ha (90 m, 270 m and 810 m on a side).
++++

What was the all-species rate ratio for spatial covariance at 65.61 ha, and what does it mean?
??
0.94 per SD (0.91 to 0.97): about 6% more species per SD more negative, i.e. more species toward tree-grass edges.
++++
