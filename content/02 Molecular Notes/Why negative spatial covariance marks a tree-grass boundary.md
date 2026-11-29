---
type: molecular
tags:
  - molecular
  - landscape-ecology
  - remote-sensing
  - flashcards/eco/why
aliases:
  - "Reading the sign of spatial covariance"
  - "Negative covariance means boundary"
status: seedling
---

# Why negative spatial covariance marks a tree-grass boundary

> [!summary] In plain words
> Inside a square window of map, spatial covariance asks: where grass is high, is tree cover high or low? At a forest edge one side is grass and the other trees, so wherever one is high the other is low, and the covariance is negative. Where there are no trees, tree cover never varies and the covariance is zero. So a negative value says "a boundary is inside this window"; near zero says "no tree-grass contrast", which can be a grassland core but can also be a crop field or solid forest.

> **You need first:** [[Spatial Covariance]] (the measure itself) · [[Covariance]] (do two numbers move together?) · [[Edge Effects]] (why boundaries matter to birds)

**In one line:** a boundary sorts trees and grass into separate zones, and "high here, low there" is exactly what a negative covariance measures.

**The reasoning, with four made-up pixels each.** For each pixel take (grass − window average) × (tree − window average), then average the products.

| Window | Pixels (grass %, tree %) | Averages | Products | Covariance |
|---|---|---|---|---|
| Forest edge | (90, 0), (90, 0), (10, 80), (10, 80) | 50, 40 | (+40)(−40) and (−40)(+40) = −1,600 each | **−1,600** |
| Open grass | (90, 0), (85, 0), (95, 0), (90, 0) | 90, 0 | tree never moves from 0, so all 0 | **0** |
| Mixed together | (70, 40), (70, 40), (20, 5), (20, 5) | 45, 22.5 | (+25)(+17.5) and (−25)(−17.5) = +437.5 each | **+437.5** |

1. **Opposite deviations give negative products.** At an edge, grassy pixels have low tree cover and wooded pixels low grass, every product is negative, so the average is negative.
2. **A missing ingredient gives zero.** With no trees, tree cover can't vary, so every product is zero. The same happens in unbroken forest (grass never varies) or a uniform crop field.
3. **Moving together gives positive.** Where grass and trees both rise in some pixels and both fall in others (say, open woodland next to bare ground), the products are positive.
4. **Bigger magnitude, sharper contrast.** Full forest beside full grass gives a large negative number; a few scattered trees a small one.

The data release states the reading: negative = trees and grass spatially separated, as at a tree-grass boundary; near zero = no relationship, which *can* indicate a grassland core; positive = trees and grass co-occur ([[Roberts et al. 2025]]).

**In your project.** Across your 376 points, most values are negative: 60% at 0.81 ha, 66% at 7.29 ha and 71% at 65.61 ha, more in bigger windows because they reach farther and are more likely to include a woodland edge. Camp Robinson has the most negative mean at 65.61 ha (−349) and the most species overall (14.4); Bald Knob one of the least negative (−117) and the most focal species. In the models, all-species richness had a rate ratio of **0.94 (0.91 to 0.97) per SD at 65.61 ha**: about 6% more species per SD *more negative*, i.e. toward boundaries. Focal richness had 1.15 (0.99 to 1.34) per SD at 0.81 ha, toward cores, but that interval includes 1, so it's a suggestion, not a clear result ([[Project Deep Dive 01 - The Ecology Behind the Question]], [[Project Deep Dive 07 - Every Result Explained]]).

**Watch out.**
- *"Near zero = good grassland."* Near zero means *no tree-grass contrast*. A treeless crop field also scores zero; whether the open ground is grassland needs the land-cover data.
- *"Negative = bad habitat."* It describes arrangement, not quality: boundaries are bad for grassland specialists but add edge species.
- *It's not percent cover.* Units are percent × percent and depend on window size, so −40 doesn't mean "40% less grass". Compare values only within one window size.
- *The 0.81 ha values are skewed*: half the points lie between −76 and +0.7, but a few go down to −934. A handful of extreme points carry a lot of weight in that focal result.
- *Flooded pixels were masked*, leaving 39 points without values ([[Flood Masking]]).

```r
covw <- function(g, t) mean((g - mean(g)) * (t - mean(t)))
c(edge  = covw(c(90, 90, 10, 10), c(0, 0, 80, 80)),
  open  = covw(c(90, 85, 95, 90), c(0, 0, 0, 0)),
  mixed = covw(c(70, 70, 20, 20), c(40, 40, 5, 5)))     # -1600  0  437.5
(0.94 - 1) * 100                                         # -6% per SD: more species toward boundaries
```

**Use it.** A window holds pixels (grass, tree): (80, 10), (80, 10), (80, 10), (20, 70). (1) Is the covariance positive or negative? (2) Compute it.
*Answers:* (1) Negative: the one wooded pixel has low grass. (2) Averages 65 and 25; products (+15)(−15) = −225 three times and (−45)(+45) = −2,025 once; mean = (−675 − 2,025)/4 = **−675**.

**Explain it back:** why do both a pure grassland and an unbroken forest give a spatial covariance of zero?

## Connections
- **Built from:** [[Spatial Covariance]], [[Covariance]], [[Mean]], [[Percent Cover]], [[Plant Functional Groups]], [[Pixels and Spatial Resolution]], [[Moving Window Analysis]], [[Rangeland Analysis Platform]]
- **Leads to:** [[Edge Effects]], [[Grassland Core Habitat]], [[Why grassland birds avoid trees]], [[Why the window size is a choice of scale]], [[Why all-species and focal-species richness can disagree]]
- **Used in the project:** [[Project Deep Dive 01 - The Ecology Behind the Question]], [[Project Deep Dive 07 - Every Result Explained]], [[Flood Masking]]
- **Go deeper:** [[Roberts et al. 2025]], [[Berry et al. 2026]]
- **Part of:** [[MOC 25 - Landscape and Remote Sensing|MOC - Landscape and Remote Sensing]]

## Flashcards

Why does a tree-grass boundary give a negative spatial covariance?
??
Grassy pixels have below-average tree cover and wooded pixels below-average grass, so every product of deviations is negative.
++++

What does near-zero spatial covariance mean, and what doesn't it guarantee?
??
No tree-grass contrast in the window; it can be a grassland core, but a treeless crop field or unbroken forest also scores zero.
++++

What share of points had negative spatial covariance at 65.61 ha, and why more than at 0.81 ha?
??
71% (vs 60%): bigger windows reach farther and are more likely to include a woodland edge.
++++
