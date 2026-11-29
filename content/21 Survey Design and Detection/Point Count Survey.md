---
type: atomic
tags:
  - survey-design
  - field-methods
  - flashcards/eco/survey
description: "A point count means standing at one fixed spot for a set time and recording every bird species seen or heard, with how many individuals and roughly how far away; the list holds birds detected, not every bird present."
aliases:
  - "point count"
  - "point counts"
  - "point-count survey"
status: seedling
---

# Point Count Survey

> **You need first:** [[Sample]] (a small, well-defined piece used to learn about the whole) · [[Sampling Unit]] (the thing each measurement is about)

**In one line:** an observer stands at a fixed, marked spot for a set period and writes down every bird species seen or heard, how many, and in which distance band, so every spot is surveyed the same way.

**The picture.** A grassy field at sunrise. You walk to a stake, wait quietly, and listen and look. A meadowlark sings to your left, two crows fly over, something rustles in the grass but you never see it. You write down each species you identified and how far away it was. That's one point count. Repeat it at hundreds of stakes and you have a comparable list of birds for each spot.

**Build it from zero: one sheet from your data.** Each species gets counts in three [[Distance Bands|distance bands]], plus a fly-over column:

| Species | 0–50 m | 51–100 m | 101–400 m | Fly-over |
|---|---|---|---|---|
| Barn Swallow | 5 | 0 | 0 | 4 |
| Indigo Bunting | 1 | 1 | 0 | 0 |
| Yellow-breasted Chat | 0 | 1 | 1 | 0 |

(Point BK1001, visit 1, July 8, 2022.) A species counts as present "on the ground" if at least one bird is in a distance band. The Barn Swallow counts, because 5 birds were within 50 m even though 4 more flew over. A species seen *only* flying over is dropped, because a bird passing between two other places tells you little about the habitat at the point ([[Fly-over Detections]]). In your data, 119 of 7,742 records were fly-over only, mostly Chimney Swifts and Turkey Vultures ([[Project Deep Dive 03 - From Raw Records to One Row per Point]]).

**Your survey in numbers.** 416 points on 5 properties, each visited three times in one breeding season (414 points had 3 visits, 2 had 4); 39 survey dates across 2022 and 2023; at each visit the observer also recorded a wind code and a sky code, conditions that affect how easily birds are heard and seen ([[Why include wind and sky]]). Each row of the raw file is one species at one point-visit, so a visit with nine species takes nine rows ([[Roberts et al. 2025]]).

**Why do it this way?** Nobody can count every bird on a whole refuge, so we take fixed, repeatable samples. Same method, same spot, same effort means a point with more species isn't just one where someone looked longer ([[Sampling Effort]]). The catch: you only record birds you *detect*. Silent, hidden or distant birds are missed, and how many are missed depends on wind, noise, the observer and the species ([[Imperfect Detection]]). Hobbs and Hooten make the same point: when we count animals, some are overlooked ([[Hobbs and Hooten 2015 Ch1]]).

**Watch out.**
- *The list is a minimum.* It's what was detected, not everything that lives there. Say "species detected".
- *One row is not one bird.* In your file, one row is one species at one point-visit.
- *A point is not a property.* BK1001 is one point at Bald Knob (BK).
- *Distance bands aren't exact distances.* They're coarse classes, good enough to drop far-off birds if needed.

```r
sheet <- data.frame(species = c("BARS", "INBU", "YBCH", "TUVU"),
                    d50 = c(5, 1, 0, 0), d100 = c(0, 1, 1, 0), d400 = c(0, 0, 1, 0), flyover = c(4, 0, 0, 2))
sheet$ground <- sheet$d50 + sheet$d100 + sheet$d400
sheet[sheet$ground > 0, "species"]          # BARS INBU YBCH: the vulture only flew over, so it is dropped
sum(sheet$ground > 0)                       # 3 species on the ground at this visit
```

**Use it.** A visit records: Dickcissel 2 birds at 0–50 m; Chimney Swift 6 fly-over only; Northern Bobwhite 1 at 101–400 m; American Crow 1 at 51–100 m and 2 fly-over. (1) How many species count on the ground? (2) Which one is dropped and why?
*Answers:* (1) 3: Dickcissel, Bobwhite and Crow. (2) Chimney Swift, because it was only flying over; the crow stays because one bird was in a distance band.

**Explain it back:** why does a point count give a list of birds *detected* rather than birds *present*?

## Connections
- **Builds on:** [[Sample]], [[Sampling Unit]], [[Population and Sample]]
- **Leads to:** [[Distance Bands]], [[Fly-over Detections]], [[Repeat-Visit Design]], [[Species Richness]], [[Imperfect Detection]], [[Detection Probability]], [[Sampling Effort]]
- **Used in the project:** [[Project Deep Dive 02 - How the Data Were Collected]], [[Project Deep Dive 03 - From Raw Records to One Row per Point]], [[Why include wind and sky]]
- **Go deeper:** [[Roberts et al. 2025]], [[Berry et al. 2026]], [[Hobbs and Hooten 2015 Ch1]]
- **Part of:** [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]]

## Flashcards

What is a point count?
??
Standing at a fixed spot for a set time and recording every bird species seen or heard, with counts by distance band.
++++

What are the project's three distance bands?
??
0–50 m, 51–100 m and 101–400 m, plus a separate fly-over column.
++++

Why are fly-over-only records dropped?
??
A bird only passing over says little about the habitat at the point.
++++

What does one row of the raw bird file represent?
??
One species at one point-visit.
++++
