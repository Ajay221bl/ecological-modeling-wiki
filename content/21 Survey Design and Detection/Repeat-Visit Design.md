---
type: atomic
tags:
  - survey-design
  - study-design
  - flashcards/eco/survey
description: "A repeat-visit design surveys the same points several times within one season; the repeats reveal how often present animals are missed, but visits to the same point are not independent."
aliases:
  - "repeat visits"
  - "repeated visits"
  - "survey rounds"
status: seedling
---

# Repeat-Visit Design

> **You need first:** [[Point Count Survey]] (one visit to one point) · [[Detection Probability]] (the chance of noticing a species that is there) · [[Independence of Observations]] (one result tells you nothing extra about another)

**In one line:** you go back to the same points two or more times in one season; the repeats show how often birds that are really there get missed, but the visits to a point are not independent pieces of evidence.

**The picture.** You count birds at a stake, come back a week later, then a third time. Visit 1: a Dickcissel sings. Visit 2: nothing. Visit 3: it sings again. It almost certainly didn't leave and come back; on visit 2 it was there but silent. You just watched detection fail.

**Build it from zero, with numbers.** Dickcissel at three points, three visits each:

| Point | Visit 1 | Visit 2 | Visit 3 | What it tells you |
|---|---|---|---|---|
| P1 | 1 | 0 | 1 | present, missed once |
| P2 | 0 | 1 | 0 | present, missed twice |
| P3 | 0 | 0 | 0 | absent, *or* present and missed 3 times? |

At P1 and P2 the bird was surely present (assuming it stayed all season, the [[Closure Assumption]]), yet it was missed on 3 of 6 visits: detection per visit about 0.5. Then a present bird would be missed on all three visits 0.5 × 0.5 × 0.5 = 12.5% of the time, so P3's zeros aren't proof of absence. That's the logic an [[Occupancy Model|occupancy model]] formalizes.

**In your project.** Each of your 376 points was visited three times in one season (the script keeps the first visit of each round). The repeats show detection clearly: on a single visit a point had on average **6.0** species; across three visits, **11.3**. Most species found at a point were detected on only one of the three visits, and for focal species 194 of 365 species-at-point combinations (53%) were seen on only one visit ([[Project Deep Dive 03 - From Raw Records to One Row per Point]]). Even three visits probably miss some species ([[Why observed richness is not true richness]]).

**The cost: visits aren't independent.** Visits to one point share the same habitat, the same territorial birds and often the same observer. Treating 1,128 visits as 1,128 separate samples pretends you have about three times as much information as you do ([[Pseudoreplication]]). Your Project Report kept visits as rows with a random intercept for point; following Dr. Roberts' feedback, the **Final Draft combines each point's three visits into one row** (cumulative richness, mean wind, mean sky), so the point is the [[Sampling Unit|sampling unit]].

**Watch out.**
- *Three visits ≠ three times the data.* They're worth less than three separate points.
- *A within-season miss is usually a detection failure*, but only if the closure assumption holds; birds arriving late in the season break it.
- *Repeats in different years are different*: the population itself may change, so each of your properties (surveyed in one year only) can't separate place from year ([[Why site and year cannot be separated]]).
- *Equal effort matters.* That's why the script keeps exactly three visits per point, even at the two points that had four.

```r
p <- 0.5; (1 - p)^3                                 # 0.125: chance a present bird is missed on all 3 visits
1 - (1 - p)^c(1, 2, 3, 5)                           # chance of detecting it at least once: 0.50 0.75 0.875 0.97
dh <- rbind(P1 = c(1, 0, 1), P2 = c(0, 1, 0), P3 = c(0, 0, 0))   # detection histories
present <- rowSums(dh) > 0
sum(dh[present, ]) / length(dh[present, ])          # 0.5: naive detection rate at points known to be occupied
```

**Use it.** A species has detection probability 0.3 per visit. (1) With one visit, what's the chance you miss it where it is present? (2) With three visits? (3) How many visits to get the miss chance below 10%?
*Answers:* (1) 0.70. (2) 0.7³ = 0.34. (3) 0.7⁷ = 0.082, so 7 visits (0.7⁶ = 0.118 is not enough).

**Explain it back:** how can visiting the same spot three times tell you something about birds you *didn't* see?

## Connections
- **Builds on:** [[Point Count Survey]], [[Detection Probability]], [[Independence of Observations]], [[Closure Assumption]], [[Probability]]
- **Leads to:** [[Occupancy Model]], [[Detection History]], [[Imperfect Detection]], [[Pseudoreplication]], [[Repeated Measures]], [[Sampling Unit]]
- **Used in the project:** [[Project Deep Dive 02 - How the Data Were Collected]], [[Project Deep Dive 03 - From Raw Records to One Row per Point]], [[Why observed richness is not true richness]], [[Why site and year cannot be separated]]
- **Go deeper:** [[Hobbs and Hooten 2015 Ch6]], [[Hurlbert 1984]]
- **Part of:** [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]]

## Flashcards

What two things does a repeat-visit design do?
??
It reveals imperfect detection (present species missed on some visits), and it creates non-independent visits that must not be treated as separate replicates.
++++

With detection 0.5 per visit, how likely is a present species to be missed on all 3 visits?
??
0.5³ = 0.125.
++++

How did the Final Draft deal with the three visits per point?
??
It combined them into one row per point (cumulative richness, mean wind, mean sky), making the point the sampling unit.
++++

What is the closure assumption?
??
Presence doesn't change between visits within the season, so a miss is a detection failure, not a departure.
++++
