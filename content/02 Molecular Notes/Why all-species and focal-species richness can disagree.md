---
type: molecular
tags:
  - molecular
  - grassland-ecology
  - community-ecology
  - flashcards/eco/why
aliases:
  - "All-species vs focal richness"
  - "Focal richness vs total richness"
status: seedling
---

# Why all-species and focal-species richness can disagree

> [!summary] In plain words
> Counting every species and counting only grassland specialists answer different questions. A point near a woodland edge collects birds from both habitats, so it scores high on all-species richness while holding few grassland specialists. In your data the two measures were weakly negatively correlated (ρ = −0.21), and habitat pushed them in opposite directions: all species rose toward tree-grass boundaries and with tree cover, focal species fell sharply with tree cover.

> **You need first:** [[Species Richness]] (the number of species detected) · [[Focal Species]] (the six declining grassland birds) · [[Grassland Specialists vs Generalists]] (birds that need open grass vs birds that live almost anywhere)

**In one line:** richness counts names, not *which* names, and since most bird species are not grassland birds, anything that adds woodland and edge species raises total richness even while it pushes grassland specialists out.

**The reasoning, step by step.**
1. **Every species adds 1.** A meadowlark and a crow count the same.
2. **Most species at your points aren't grassland birds.** Of the ten species found at the most points, seven are birds of shrubs, edges and woodland, or generalists; the first grassland specialist, Dickcissel, is eighth (149 of 376 points) ([[Project Deep Dive 01 - The Ecology Behind the Question]]).
3. **Edges add species from both sides.** Stand where a hayfield meets woods and you hear woodland birds behind you, shrub birds in the hedge, maybe a grassland bird in front. In the middle of a big field you hear mainly grassland birds.
4. **A tiny made-up example:**

| Point | Species detected | All-species | Focal |
|---|---|---|---|
| Edge | Indigo Bunting, Cardinal, Yellow-breasted Chat, Yellowthroat, Titmouse, Field Sparrow, Crow | 7 | 0 |
| Core | Dickcissel, Meadowlark, Bobwhite, Red-winged Blackbird | 4 | 3 |

The edge "wins" on richness and loses on grassland birds.

**In your project.** The property means (376 points, cumulative richness) nearly flip between the two measures:

| Property | All species | Focal | Mean tree cover |
|---|---|---|---|
| BK | 9.0 (lowest) | 1.64 (highest) | 15% |
| HO | 10.3 | 1.09 | 32% |
| HB | 12.4 | 0.35 (lowest) | 56% |
| DC | 12.5 | 0.72 | 43% |
| CR | 14.4 (highest) | 0.63 | 54% |

And the models (Final Draft, Table 3) show habitat pulling the two in opposite directions:

| Effect per SD | All species (M3c) | Focal species (M3a) |
|---|---|---|
| Tree cover within 50 m | 1.05: a little higher | **0.65: 35% lower** |
| Spatial covariance | 0.94 at 65.61 ha: higher toward boundaries | 1.15 at 0.81 ha: toward cores, but unclear (0.99 to 1.34) |

Even the best scale differed: the largest window for all species, the smallest for focal species ([[Why the window size is a choice of scale]], [[Project Deep Dive 07 - Every Result Explained]]).

**Why you modelled both.** If you reported only all-species richness, woodland spreading into grassland could look *good* for birds, the opposite of the conservation message. Modelling focal richness too lets both stories be told: edges add species overall, and specialists avoid trees.

**Watch out.**
- *"Highest richness = best grassland."* Camp Robinson has the most species and among the fewest focal species.
- *"Most focal species = intact grassland core."* Bald Knob's points are mostly open and treeless, but near-zero spatial covariance means "no tree-grass contrast", which open farmland also gives. Its focal score is mostly Dickcissel and Eastern Meadowlark, which together make up 78% of its focal detections.
- *Property differences are tangled with year, dates and observers* ([[Why site and year cannot be separated]]). The point-level habitat effects are the stronger evidence.

```r
rich  <- c(BK = 9.0, HO = 10.3, HB = 12.4, DC = 12.5, CR = 14.4)
focal <- c(BK = 1.64, HO = 1.09, HB = 0.35, DC = 0.72, CR = 0.63)
cor(rich, focal, method = "spearman")                  # -0.7 across the 5 properties (points: -0.21)
c(all_tree = (1.05 - 1) * 100, focal_tree = (0.65 - 1) * 100)   # +5% vs -35% per SD of tree cover
```

**Use it.** A new point gains 35 percentage points of tree cover after years without fire. Using the rate ratios, what happens to its expected all-species and focal richness, other things equal?
*Answer:* All species × 1.05 (about 5% more); focal × 0.65 (about 35% fewer). Total richness barely moves, while grassland specialists drop sharply.

**Explain it back:** how can a change in habitat raise total species richness and still be bad news for grassland birds?

## Connections
- **Built from:** [[Species Richness]], [[Focal Species]], [[Grassland Specialists vs Generalists]], [[Edge Effects]], [[Biodiversity]], [[Correlation vs Causation]], [[Confounding]]
- **Leads to:** [[Why grassland birds avoid trees]], [[Why negative spatial covariance marks a tree-grass boundary]], [[Why the window size is a choice of scale]], [[Grassland Bird Decline]]
- **Used in the project:** [[Project Deep Dive 01 - The Ecology Behind the Question]], [[Project Deep Dive 07 - Every Result Explained]], [[Spearman Rank Correlation]]
- **Go deeper:** [[Berry et al. 2026]], [[Roberts et al. 2025]]
- **Part of:** [[MOC 24 - Grassland Bird Ecology|MOC - Grassland Bird Ecology]]

## Flashcards

Why can all-species and focal richness disagree?
??
Edges add woodland and shrub species, raising total richness, while grassland specialists avoid trees and edges.
++++

What was the point-level correlation between all-species and focal richness?
??
Spearman's ρ = −0.21: weakly negative.
++++

Which property had the most species overall and which the most focal species?
??
Camp Robinson (14.4) overall; Bald Knob (1.64) focal, though BK had the fewest species overall (9.0).
++++
