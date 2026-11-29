---
type: molecular
tags:
  - molecular
  - grassland-ecology
  - behaviour
  - flashcards/eco/why
aliases:
  - "Tree avoidance by grassland birds"
  - "Boundary avoidance"
status: seedling
---

# Why grassland birds avoid trees

> [!summary] In plain words
> Grassland birds nest on or near the ground in open country, where their defence is staying hidden and spotting danger early. Trees give predators perches and cover and block the view, so over many generations birds that settled away from trees raised more young. In your data, focal grassland species were about 35% fewer per SD of tree cover within 50 m, the strongest effect in the project.

> **You need first:** [[Habitat Selection]] (animals choose where to settle using cues) · [[Edge Effects]] (what changes near a boundary between habitats) · [[Focal Species]] (the six declining grassland birds you modelled)

**In one line:** trees turn a safe open field into a risky one for ground-nesting birds, so grassland specialists have evolved to settle away from them, while woodland and edge birds do the opposite.

**The picture.** Imagine hiding in an open field where you can see anyone coming from far away. Now plant a row of trees: suddenly there are lookout posts above you and hiding places nearby for anything that wants to find you. A ground-nesting bird is in exactly that position.

**The reasoning, step by step.**
1. **Grassland birds nest low.** Meadowlarks and bobwhite nest on the ground; Dickcissels in grass and low shrubs. A nest in the grass is defended only by being hidden and by adults seeing danger early.
2. **Trees help their enemies.** Trees give hawks, crows and nest parasites such as cowbirds perches to watch from, and wooded strips give cover to nest predators ([[Brood Parasitism]]).
3. **Selection turns risk into preference.** Made-up numbers: pairs nesting near trees fledge young from 30 of 100 nests, pairs far from trees from 50 of 100. Over generations, more of the young come from the pairs that settle away from trees, so the habit spreads ([[Habitat Selection]]).
4. **The cue becomes a rule of thumb.** Birds may avoid tree lines even where predators happen to be scarce, because a tree line usually signals risk.
5. **Not every woody plant is the same.** A lone shrub or fence post is a useful hunting perch for a shrike, kingbird or Scissor-tailed Flycatcher. A forest wall is different: a boundary that shelters predators and cuts the view.
6. **Species differ.** [[Northern Bobwhite]] use shrubby cover to hide from hawks and weather; kingbirds often nest in trees. "Grassland birds avoid trees" is an average with real variation.

**In your project.** The literature in your Introduction: many grassland specialists avoid trees and the edges they create (Thompson et al. 2014), and Berry et al. (2026) found six declining Arkansas grassland species avoided tree-grass boundaries and were most likely to occur in grassland cores ([[Berry et al. 2026]]). Your Final Draft results (Table 3):

| Response | Tree cover within 50 m (rate ratio per SD) | In words |
|---|---|---|
| Focal species (M3a) | **0.65 (0.56 to 0.75)** | about 35% fewer per 35 percentage points of tree cover |
| All species (M3c) | 1.05 (1.01 to 1.08) | slightly *more* species with more trees |

Predicted focal richness falls from about 1.2 species with no tree cover nearby to about 0.35 with complete tree cover. Every focal model containing tree cover beat every model without it by more than 30 AICc units ([[Project Deep Dive 07 - Every Result Explained]]). The property pattern agrees: Bald Knob has the least tree cover (15%) and the most focal species (1.64 per point); Holla Bend has the most tree cover (56%) and the fewest (0.35).

**Watch out.**
- *"More trees, more habitat."* True for woodland and edge birds (all-species richness rose slightly), false for the declining specialists.
- *"All grassland birds avoid trees equally."* Bobwhite use some shrub cover; managing for zero woody plants would not suit them.
- *Small numbers:* Loggerhead Shrike was found at only 8 points and Eastern Kingbird at 7, so their individual responses rest on very little data.
- *Pattern, not proof of mechanism:* your data show where birds were detected, not why. The predator mechanism comes from other studies.

```r
1.21 * 0.65^(c(0, 36.4, 100) / 34.8)            # 1.21 0.77 0.35: focal species at 0%, 36% and 100% tree cover
(0.65 - 1) * 100; (1.05 - 1) * 100              # -35% focal vs +5% all species per SD of tree cover
```

**Use it.** A manager says "this refuge has more bird species than ever since the hedgerows grew up, so it's better for birds". Using your results, give a one-sentence reply.
*Answer:* More hedgerows add edge and woodland species, which raises total richness, but each extra 35 points of tree cover means about 35% fewer of the declining grassland species, so it can be worse for the birds that most need the refuge.

**Explain it back:** why would natural selection make a ground-nesting bird avoid trees even where there happen to be few predators?

## Connections
- **Built from:** [[Habitat Selection]], [[Edge Effects]], [[Focal Species]], [[Grassland Specialists vs Generalists]], [[Area Sensitivity]], [[Woody Encroachment]], [[Brood Parasitism]]
- **Leads to:** [[Why all-species and focal-species richness can disagree]], [[Why negative spatial covariance marks a tree-grass boundary]], [[Grassland Bird Decline]], [[Grassland Core Habitat]]
- **Used in the project:** [[Project Deep Dive 01 - The Ecology Behind the Question]], [[Project Deep Dive 07 - Every Result Explained]], [[Rate Ratio]]
- **Go deeper:** [[Berry et al. 2026]], [[Roberts et al. 2025]], [[Northern Bobwhite]]
- **Part of:** [[MOC 24 - Grassland Bird Ecology|MOC - Grassland Bird Ecology]]

## Flashcards

Why do ground-nesting grassland birds avoid trees?
??
Trees give predators and nest parasites perches and cover and block the view, so nests near trees fail more often; selection favoured settling away from them.
++++

What was the focal-species rate ratio for tree cover within 50 m?
??
0.65 per SD (0.56 to 0.75): about 35% fewer focal species per 35 percentage points of tree cover.
++++

Did all-species richness also fall with tree cover?
??
No: it rose slightly (1.05 per SD), because trees add woodland and edge species.
++++
