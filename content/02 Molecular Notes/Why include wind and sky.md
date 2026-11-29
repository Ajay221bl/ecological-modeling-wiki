---
type: molecular
tags:
  - molecular
  - detection
  - survey-design
  - flashcards/eco/why
aliases:
  - "Why weather covariates"
  - "Why Wind and Sky"
status: seedling
---

# Why include wind and sky

> [!summary] In plain words
> A point count records birds *detected*, and weather changes how many you detect: wind drowns out songs, and cloud or drizzle can quiet birds. Putting mean wind and mean sky in every model means habitat effects are estimated "at the same weather" and the model comparison is about habitat, not weather. It paid off: all-species richness was about 17% lower per one-step rise in mean wind.

> **You need first:** [[Imperfect Detection]] (present birds can be missed) · [[Detection Covariates]] (things that change detection, not presence) · [[Confounding]] (two causes tangled so the data can't tell them apart)

**In one line:** wind and sky change how many birds the observer *hears and sees*, not how many *live* at the point, so they go in every model to keep weather from being mistaken for habitat.

**The reasoning, step by step.**
1. **Most birds on a point count are heard.** Wind adds noise and shakes the grass, so quiet songs vanish. Cloud and drizzle can reduce singing and visibility.
2. **So a count mixes two things**: species present, and species detected given present ([[Why observed richness is not true richness]]). Weather changes the second.
3. **A made-up example.** Two identical fields each hold 8 species. On a calm morning the observer detects 7; on a windy morning, 5. The fields are the same; the counts differ because of wind.
4. **If weather lines up with a predictor, it fakes an effect.** Suppose points with more trees happened to be surveyed on windier mornings: fewer detections there would look like a tree effect.
5. **Including weather separates them.** With wind and sky in the model, each habitat effect is estimated as if all points had been surveyed in the same conditions. It also soaks up some noise, which can sharpen the other estimates.

**In your project.** Observers recorded a Wind code and a Sky code at every visit (most visits were calm or nearly calm: 814 visits at wind 0, 215 at 1, 92 at 2, 7 at 3). Because the Final Draft has one row per point, each point gets the **mean** of its three codes: mean wind from 0 to 2.33 (average 0.37), mean sky from 0 to 2.67 (average 0.45), in steps of one third. They are not standardized, so their effects are per one step of the mean code. Every one of the eight models, including the null model M0, contains `WindMean + SkyMean`, so the comparison among models is purely about habitat ([[Project Deep Dive 02 - How the Data Were Collected]], [[Project Deep Dive 04 - Statistics from the Ground Up]]).

| Rate ratio per step | All species (M3c) | Focal species (M3a) |
|---|---|---|
| Wind (mean) | **0.83 (0.77 to 0.90)** | 1.02 (0.82 to 1.28) |
| Sky (mean) | 1.05 (0.98 to 1.13) | 1.02 (0.78 to 1.35) |

The wind effect on all species is real: about **17% fewer species detected** per step. Wind is unlikely to change which species live at a point from one morning to the next, so this is mostly birds being missed, a reminder that richness counts detections. Sky and the focal-species effects are unclear: their intervals include 1.

**Watch out.**
- *"Sky had no effect, so drop it."* It was planned in advance as a detection covariate; dropping it after seeing the result would be [[Data Dredging|data dredging]].
- *Codes as numbers assume equal steps:* going from wind 0 to 1 is assumed to matter as much as 1 to 2. Treating them as categories would be a sensible check.
- *Averages hide extremes:* a point with codes 0, 0, 3 and one with 1, 1, 1 both average 1.
- *Weather can't fix everything.* Observer and date also affect detection, but they are tangled with property ([[Why site and year cannot be separated]]).

```r
wind_codes <- c(0, 1, 2); mean(wind_codes)          # a point's mean wind: 1
(0.83 - 1) * 100                                    # -17% per step of mean wind
0.83^(2.33 - 0)                                     # windiest vs calmest point: about 0.65, i.e. 35% fewer detected
```

**Use it.** Two points have identical habitat. One was surveyed with wind codes 0, 0, 0, the other with 1, 1, 2. (1) What's the difference in mean wind? (2) How many fewer species would the model expect to be *detected* at the windier point?
*Answers:* (1) 4/3 = 1.33 steps. (2) 0.83^1.33 = 0.78, about 22% fewer, even though the habitat is the same.

**Explain it back:** why does wind belong in a model of habitat effects even though wind doesn't change where birds live?

## Connections
- **Built from:** [[Imperfect Detection]], [[Detection Covariates]], [[Confounding]], [[Point Count Survey]], [[Predictor Variable]]
- **Leads to:** [[Why observed richness is not true richness]], [[Occupancy Model]], [[Data Dredging]], [[Why site and year cannot be separated]]
- **Used in the project:** [[Project Deep Dive 02 - How the Data Were Collected]], [[Project Deep Dive 04 - Statistics from the Ground Up]], [[Rate Ratio]], [[Candidate Model Set]]
- **Part of:** [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]]

## Flashcards

Why are wind and sky in every model?
??
They affect detection, not presence; including them keeps weather from being mistaken for habitat and makes the model comparison about habitat.
++++

What was the wind effect on all-species richness?
??
Rate ratio 0.83 (0.77 to 0.90) per step of mean wind: about 17% fewer species detected.
++++

How do wind and sky enter the Final Draft models?
??
As the mean of each point's three visit codes (WindMean, SkyMean), unstandardized, in all eight models.
++++
