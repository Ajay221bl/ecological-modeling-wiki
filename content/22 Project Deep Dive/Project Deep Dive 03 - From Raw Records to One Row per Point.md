---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 3"
status: growing
---

# Project Deep Dive 03 - From Raw Records to One Row per Point

> [!summary] In plain words
> How 7,742 detection records became 376 rows, one per survey point, with a full worked example (point BK1001), why [[Fly-over Detections|fly-overs]] are dropped, why visits are combined, and why covariates are [[Standardizing|standardized]].

← [[Project Deep Dive 02 - How the Data Were Collected|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 04 - Statistics from the Ground Up|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 3. From raw records to one row per point.*

This part explains *what* the wrangling script does and *why*, with real numbers. Part [[Project Deep Dive 10 - The R Code Line by Line|10]] goes through the same script line by line.

## 3.1 Tidy data and the unit of a table

Most data handling in R follows the idea of **[[Tidy Data|tidy data]]**: each column is one variable, each row is one observation, and each table has one kind of observation. The important question for any table is “what is one row?”, because that is the **unit** the table describes. Your project moves through four units:

1. one **detection record** (a species at a point-visit), in the raw bird file;

2. one **point-visit**, after counting species per visit;

3. one **survey point**, after combining the three visits;

4. one **property**, which never becomes a table but enters the models as a grouping (the [[Random Intercept|random intercept]]).

## 3.2 The pipeline, step by step

Figure 0.1 shows the flow. The table gives the row count at each step (from the scripts’ sanity checks and from the data).

| **Step** | **Object in R** | **Rows**                   | **What happens**                                                                                   |
|----------|-----------------|----------------------------|----------------------------------------------------------------------------------------------------|
| 1        | `rawDat`        | 7,742 records              | Read the bird file; trim stray spaces from codes; take the property code from the start of `PtNum` |
| 2        | `groundDat`     | 7,623 records              | Keep records with at least one bird in a [[Distance Bands\|distance band]]; this drops 119 records: 117 fly-over-only records and 2 with every count at 0   |
| 3        | `visitDat`      | 1,250 visits               | One row per point-visit with its wind and sky, built from *all* records so that no visit is lost   |
| 4        | `richnessSum`   | 1,249 visits               | [[Species Richness\|Number of species]] (all and focal) per visit, from the ground records                               |
| 5        | `birdVisits`    | 1,250 visits at 416 points | Join steps 3 and 4. A visit with no ground species gets 0 (there is one: HO55’s mislabeled record) |
| 6        | `habClean`      | 416 points                 | Rename the [[Spatial Covariance\|spatial covariance]] columns; build `Tree50` and `Scrub50`                                |
| 7        | `datClean`      | 1,130 visits at 376 points | Join habitat to visits; drop the 40 points with any missing habitat; standardize                   |
| 8        | `ptVisits`      | 1,128 visits               | Drop the HO55 record; keep the first visit of each round, so every point has exactly 3             |
| 9        | `ptRichness`    | 376 points                 | Count the different species at each point across its three kept visits                             |
| 10       | `ptClean`       | 376 points                 | One row per point: mean wind and sky, habitat, cumulative richness; standardize across points      |

`ptClean` is the only table the models use.

## 3.3 A worked example: point BK1001

Point BK1001 at Bald Knob was surveyed on July 8, 11 and 12, 2022. These are its ground records (from the data; counts are individuals in each distance band, and the last column is fly-overs).

| **Visit**  | **Species**                 | **0 to 50 m** | **51 to 100 m** | **101 to 400 m** | **Fly-over** |
|------------|-----------------------------|---------------|-----------------|------------------|--------------|
| 1 (Jul 8)  | Barn Swallow (BARS)         | 5             | 0               | 0                | 4            |
| 1          | Blue Jay (BLJA)             | 0             | 1               | 0                | 0            |
| 1          | Common Yellowthroat (COYE)  | 2             | 0               | 0                | 0            |
| 1          | Indigo Bunting (INBU)       | 1             | 1               | 0                | 0            |
| 1          | Red-winged Blackbird (RWBL) | 3             | 0               | 0                | 0            |
| 1          | Yellow-breasted Chat (YBCH) | 0             | 1               | 1                | 0            |
| 2 (Jul 11) | Bell’s Vireo (BEVI)         | 0             | 1               | 0                | 0            |
| 2          | Blue Grosbeak (BLGR)        | 1             | 0               | 0                | 0            |
| 2          | Carolina Chickadee (CACH)   | 1             | 0               | 0                | 0            |
| 2          | Common Yellowthroat (COYE)  | 1             | 0               | 0                | 0            |
| 2          | Field Sparrow (FISP)        | 0             | 0               | 1                | 0            |
| 2          | Indigo Bunting (INBU)       | 1             | 1               | 1                | 0            |
| 2          | Red-winged Blackbird (RWBL) | 0             | 1               | 0                | 0            |
| 3 (Jul 12) | Blue Grosbeak (BLGR)        | 0             | 1               | 0                | 0            |
| 3          | Common Yellowthroat (COYE)  | 0             | 1               | 0                | 0            |
| 3          | Field Sparrow (FISP)        | 0             | 0               | 1                | 0            |
| 3          | Indigo Bunting (INBU)       | 2             | 0               | 0                | 0            |
| 3          | Northern Cardinal (NOCA)    | 1             | 0               | 0                | 0            |
| 3          | Yellow-breasted Chat (YBCH) | 1             | 0               | 0                | 0            |

- **Richness per visit:** 6, 7 and 6 species.

- **Cumulative richness:** list every species found on any visit, once: BARS, BEVI, BLGR, BLJA, CACH, COYE, FISP, INBU, NOCA, RWBL, YBCH. That is **11** species, not 6 + 7 + 6 = 19, because Common Yellowthroat and Indigo Bunting were found every time and four others twice.

- **Focal richness:** none of the [[Focal Species|six focal species]] was found, so 0.

- **Weather:** wind was 0 on all three visits and sky was 1, 0 and 1, so `WindMean` = 0 and `SkyMean` = 0.67.

The Barn Swallow shows the ground rule at work: five birds were within 50 m and four more flew over. Because at least one individual was recorded in a distance band, the species counts.

## 3.4 Why only birds on the ground count

A bird that only flies over the point may be passing between two other places; it tells you little about the habitat at the point. The 117 fly-over-only records were mostly aerial species: Chimney Swift (51 records), Turkey Vulture (19), Barn Swallow (12), American Crow (11) and Mississippi Kite (5) (from the data). Two more records had every count at 0 and were dropped by the same step.

The script keeps a species at a visit if its *ground count* (the three bands added together) is above zero. A tempting shortcut, keeping rows where `FlyOver` is 0, would be wrong: it would throw away 90 records where a species was seen *both* on the ground and flying over, like the Barn Swallow at BK1001.

## 3.5 Why combine the visits: the sampling unit

The **[[Sampling Unit|sampling unit]]** is the thing your conclusions are about and the thing that is independently replicated. In your project it is the survey point: habitat is measured once per point, and the question is about points.

Two records are **independent** if knowing one tells you nothing extra about the other. Visits to the same point are not independent: they share the same habitat, the same birds holding territories and often the same observer. Treating 1,128 visits as 1,128 independent pieces of evidence would pretend you have about three times more information than you do. Hurlbert (1984) named this mistake **[[Pseudoreplication|pseudoreplication]]**.

Your Project Report kept visits as rows and dealt with this using a random intercept for point. Following Dr. Roberts’ feedback, the Final Draft combines each point’s three visits into one record (cumulative richness, mean wind, mean sky). That removes the first layer of [[Independence of Observations|non-independence]] completely, and it lets the random intercept handle the second, more important layer: points on the same property are more alike than points on different properties (Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.12 Random effects and the random intercept for property|4.12]]).

> [!tip] Key idea
> There are two layers of non-independence: visits within points, and points within properties. Combining visits handles the first; the random intercept for property handles the second.

## 3.6 How much does a single visit miss?

Combining visits also helps with detection. On a single visit, a point had on average 6.0 species; across three visits, 11.3. Of all the species-at-point combinations in your final data (4,235 of them, the sum of the cumulative richness values), most were detected on only one of the three visits (from the data):

![[Project Deep Dive Fig 3.1.png|700]]

*Figure 3.1. For each species found at a point, on how many of the three visits it was detected. Most species were caught on only one visit, so a single visit misses many species, and even three visits probably miss some.*

For the focal species the picture is similar: 194 of the 365 focal species-at-point combinations (53%) were detected on only one visit. This is direct evidence of **[[Imperfect Detection|imperfect detection]]**. Three visits catch far more species than one, but the steep drop from “one visit” to “all three” suggests that some species present at a point were missed on all three visits. [[Occupancy Model|Occupancy models]], which estimate detection directly, are the formal way to deal with this (Section [[Project Deep Dive 12 - Advanced Topics and Next Steps#12.1 Detection and occupancy models|12.1]]).

## 3.7 Standardizing the habitat covariates

The habitat covariates are on very different scales: tree cover runs from 0 to 100 percent, while spatial covariance runs from about −1,200 to +185 covariance units. To put them on a common scale, the script **standardizes** each one, turning each value x into a **z-score**:

z = (x − mean) / SD

A z-score says how many standard deviations a value lies above (positive) or below (negative) the average. For tree cover within 50 m (mean 36.4%, SD 34.8 percentage points across your 376 points):

| **Tree cover** | **z-score**                 |
|----------------|-----------------------------|
| 0%             | (0 − 36.4) / 34.8 = −1.05   |
| 36.4%          | 0                           |
| 50%            | (50 − 36.4) / 34.8 = +0.39  |
| 100%           | (100 − 36.4) / 34.8 = +1.83 |

Standardizing does three useful things.

1. **Comparable effects.** Every habitat effect is “per one [[Standard Deviation|standard deviation]]”, so you can compare them directly.

2. **A meaningful intercept.** When every habitat z-score is 0, the point is average in every habitat variable, so the model’s intercept describes a point with average habitat.

3. **Easier fitting.** The fitting algorithm works more reliably when [[Predictor Variable|predictors]] are on similar, modest scales.

The script standardizes twice: once in `datClean` (one row per visit, used only for checks) and again in `ptClean`, where each point counts once. The models use the second set, so “one SD” means one standard deviation across the 376 points: 243 covariance units for `SpCov27`, 132 for `SpCov3`, 35 percentage points of tree cover and 20 of scrub cover (Table 3 of your paper). Wind and sky are not standardized; their effects are per one step of the mean code.

> [!warning] Watch out
> A standardized effect depends on the spread of your data. “Per SD of tree cover” means per 35 percentage points *in this data set*. If you compared it with a study whose tree cover varied much less, the same per-SD number would mean a different change in real units. When you talk about effects, give both: “35% fewer focal species per SD of tree cover, that is, per 35 percentage points”.

> [!question] Check yourself (Q3)
> A point has a cumulative richness of 0 for focal species. Was it surveyed less, or does it simply have no focal species detected? How does the code make sure such a point is still in `ptClean`?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q3|Q3 in Part 14]]

## Connections
- **Concept notes linked in this part:** [[Distance Bands]], [[Fly-over Detections]], [[Focal Species]], [[Imperfect Detection]], [[Independence of Observations]], [[Occupancy Model]], [[Predictor Variable]], [[Pseudoreplication]], [[Random Intercept]], [[Sampling Unit]], [[Spatial Covariance]], [[Species Richness]], [[Standard Deviation]], [[Standardizing]], [[Tidy Data]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 02 - How the Data Were Collected]]
- **Next:** [[Project Deep Dive 04 - Statistics from the Ground Up]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
