---
type: molecular
tags:
  - molecular
  - confounding
  - study-design
  - flashcards/eco/why
aliases:
  - "Site-year confounding"
  - "site and year confounded"
status: seedling
---

# Why site and year cannot be separated

> [!summary] In plain words
> Each property was surveyed in only one year: Bald Knob, Dark Corner and Howell in 2022, Camp Robinson and Holla Bend in 2023, each on its own dates and partly by its own observers. Once you know the property you already know the year and the dates, so no model can tell a "property effect" from a "year effect" or a "date effect". The random intercept absorbs them all together. That's why the leftover property differences can't be interpreted, and why the habitat effects, measured within properties, are the stronger evidence.

> **You need first:** [[Confounding]] (two causes that always move together) · [[Random Intercept]] (each property's own baseline) · [[Collinearity]] (predictors carrying the same information)

**In one line:** if two things always change together in your data, no statistics can say which one caused a difference; only a different design can.

**The reasoning, step by step.**
1. **An everyday version.** Your two best exam scores came from morning exams in Room A, your two worst from afternoon exams in Room B. Was it the time or the room? With this schedule you can't tell; you'd need a morning exam in Room B.
2. **The facts of your design** ([[Project Deep Dive 02 - How the Data Were Collected]]):

| Property | Year | Survey dates | Main observers |
|---|---|---|---|
| BK | 2022 | Jun 24 to Jul 12 | KAS, ARB, LLB |
| DC | 2022 | Jun 7 to Jul 12 | LLB, KAS, ARB |
| HO | 2022 | Jun 6 to Jul 12 | ARB, KAS, LLB |
| CR | 2023 | May 16 to 22 | LLB, EAL, CPR |
| HB | 2023 | Jun 1 to 9 | EAL, LLB |

3. **Know the property, know the year and the dates.** Property and year are fully confounded; property and dates are fully confounded; property and observers partly (only LLB surveyed all five).
4. **What it does in a model.** A Year column would equal "is it CR or HB?" exactly. Even in your mixed model, a Year effect could only be estimated by comparing the three 2022 properties with the two 2023 properties, so it would be a property difference under another name.
5. **So Camp Robinson's high richness (14.4) has many possible causes**: its habitat, its management, the 2023 season, mid-May dates (when migrants may still pass through and many birds sing more), or who surveyed it.

**In your project.** The [[Random Intercept|random intercept]] for property absorbs every property-level difference at once, without naming the cause. That has two consequences ([[Project Deep Dive 04 - Statistics from the Ground Up]]):
- **The habitat effects are reasonably protected.** Habitat varies *within* every property, so most of the information about tree cover and spatial covariance comes from comparing points in the same property, surveyed in the same year, season and mostly by the same people.
- **The leftover property differences can't be interpreted.** After habitat, property effects still range from 0.89 (BK) to 1.11 (CR) for all species and 0.65 (HB) to 1.44 (BK) for focal species. These could reflect management, year, dates or observers, and this data set can never say which.

Your paper states this as a limitation. Only a different design, such as surveying every property in both years and spreading observers across properties, could separate them.

**Watch out.**
- *"CR is the richest property"* as a fact about the place: it could be a 2023 or mid-May effect.
- *"Add Year as a random effect."* Two levels is far too few to estimate a variance ([[How Many Levels for a Random Effect]]).
- *Don't overstate the habitat result either*: within-property comparisons are cleaner, but habitat could still stand in for something correlated with it ([[Correlation vs Causation]]).

```r
d <- data.frame(property = c("BK", "DC", "HO", "CR", "HB"), year = c(2022, 2022, 2022, 2023, 2023))
d$CR <- d$property == "CR"; d$HB <- d$property == "HB"
all((d$year == 2023) == (d$CR | d$HB))        # TRUE: year is exactly "CR or HB"
table(d$property, d$year)                      # every property sits in only one year
```

**Use it.** A reviewer asks: "Couldn't the lower focal richness at Holla Bend just be a 2023 effect?" Give a two-sentence answer.
*Answer:* Yes, Holla Bend's leftover property effect can't be separated from year, dates or observers, and the paper says so. But the tree-cover effect is estimated mainly from differences between points *within* properties, where year is constant, so it doesn't depend on that confounding.

**Explain it back:** why can no statistical method separate property from year in this data set, and what design would?

## Connections
- **Built from:** [[Confounding]], [[Collinearity]], [[Random Intercept]], [[Correlation vs Causation]], [[Observer Effects]], [[Breeding Season Timing]]
- **Leads to:** [[Why site identity is a weak test of a habitat hypothesis]], [[How Many Levels for a Random Effect]], [[Pseudoreplication]]
- **Used in the project:** [[Project Deep Dive 02 - How the Data Were Collected]], [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Project Deep Dive 09 - Limitations Honestly]]
- **Go deeper:** [[Hurlbert 1984]], [[Harrison et al. 2018]]
- **Part of:** [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]]

## Flashcards

Why can't property and year be separated in the grassland bird data?
??
Each property was surveyed in only one year (and on its own dates), so knowing the property tells you the year.
++++

What does the property random intercept absorb?
??
All property-level differences at once (habitat not in the model, management, year, dates, observers), without saying which caused them.
++++

Why are the habitat effects still informative despite the confounding?
??
Habitat varies within each property, so most of the information comes from comparing points in the same property and year.
++++
