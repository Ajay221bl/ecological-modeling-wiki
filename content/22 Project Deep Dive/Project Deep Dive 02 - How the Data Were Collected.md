---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 2"
status: growing
---

# Project Deep Dive 02 - How the Data Were Collected

> [!summary] In plain words
> How [[Point Count Survey|point counts]] work, what wind and sky codes mean, which observers surveyed where, what is [[Confounding|confounded]] with what, and the quirks in the two data files.

← [[Project Deep Dive 01 - The Ecology Behind the Question|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 03 - From Raw Records to One Row per Point|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 2. How the data were collected.*

## 2.1 Point counts

Your bird data come from **point counts**, the standard way to survey breeding birds. An observer walks to a fixed **survey point**, stands there for a set period, and records every bird seen or heard. For each species, the observer writes down how many individuals were in each of three **[[Distance Bands|distance bands]]** from the point:

- 0 to 50 m (`Dist_50`),

- 51 to 100 m (`Dist_100`),

- 101 to 400 m (`Dist_400`),

plus the number seen only **flying over** the point (`FlyOver`), rather than using the habitat there.

Each row of the bird file is one species at one **point-visit** (one point on one date in one survey round), so a visit where nine species were found takes nine rows. The file has 7,742 such rows from 416 points.

## 2.2 Visits and survey rounds

Each point was surveyed in one [[Breeding Season Timing|breeding season]], usually three times. The column `Survey` gives the **survey round** (1, 2 or 3). In the raw data there are 1,250 point-visits: 414 points had three visits and two points, DC67 and HO55, had four (Section [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks|2.6]]). The surveys took place on 39 different dates (from the data).

## 2.3 Detection conditions: wind and sky

At each visit the observer recorded two weather codes that affect how easily birds are detected.

- **Wind** (`Wind`), on the **Beaufort scale**: 0 = calm, 1 = light air, 2 = light breeze, 3 = gentle breeze. Wind adds noise and moves vegetation, so birds are harder to hear and see.

- **Sky** (`Sky`), a sky-condition code. The [[README]] lists 0 = clear or a few clouds, 1 = partly cloudy, 2 = cloudy or overcast, 4 = fog or smoke, 5 = drizzle or light rain. Higher codes generally mean poorer viewing conditions.

Across the 1,128 visits your models use (from the data):

| **Code**                | **0** | **1** | **2** | **3** | **4**    | **5**    |
|-------------------------|-------|-------|-------|-------|----------|----------|
| Wind (number of visits) | 814   | 215   | 92    | 7     | not used | not used |
| Sky (number of visits)  | 725   | 328   | 55    | 6     | 13       | 1        |

Most visits were calm or nearly calm and clear or partly cloudy. Six visits have sky code 3, which the README does not define; with so few visits it has little influence.

For each point, the analysis uses the **mean** of the three codes. Mean wind ranges from 0 to 2.33 (average 0.37), and mean sky from 0 to 2.67 (average 0.45). Because each visit’s code is a whole number, the means come in steps of one third.

> [!warning] Watch out
> Sky codes are categories, not amounts: fog (4) is not “twice as bad” as overcast (2). Averaging them treats them as a rough index of viewing conditions, which is how your paper describes it. This is an honest simplification, not an error, and it is worth saying so if asked.

## 2.4 Observers

The column `Obs` holds the initials of the observer or observers. The table counts the 1,250 raw visits by observer code and property (from the data; codes are written as in the file).

| **Observer code**              | **BK** | **CR** | **DC** | **HB** | **HO** |
|--------------------------------|--------|--------|--------|--------|--------|
| LLB                            | 39     | 50     | 176    | 125    | 42     |
| KAS                            | 191    | 0      | 55     | 0      | 75     |
| ARB                            | 58     | 0      | 35     | 0      | 171    |
| EAL                            | 0      | 50     | 0      | 127    | 0      |
| CPR                            | 0      | 28     | 0      | 0      | 0      |
| LBB/EAL                        | 0      | 13     | 0      | 0      | 0      |
| Two or more observers together | 0      | 0      | 14     | 0      | 1      |

One observer (LLB) surveyed at all five properties, but the others did not: EAL surveyed only at the two 2023 properties, and KAS and ARB only at the three 2022 properties. Observers therefore overlap with property only *partly*. Your models do not include observer, because with this layout its effect could not be separated from property and year.

## 2.5 What is tangled up with what

Some features of the design can never be separated in this data set. Statisticians call this **confounding**: two variables change together, so their effects cannot be told apart.

| **Property** | **Year** | **Survey dates** | **Main observers** |
|--------------|----------|------------------|--------------------|
| BK           | 2022     | Jun 24 to Jul 12 | KAS, ARB, LLB      |
| DC           | 2022     | Jun 7 to Jul 12  | LLB, KAS, ARB      |
| HO           | 2022     | Jun 6 to Jul 12  | ARB, KAS, LLB      |
| CR           | 2023     | May 16 to 22     | LLB, EAL, CPR      |
| HB           | 2023     | Jun 1 to 9       | EAL, LLB           |

- **Property and year are fully confounded.** Each property was surveyed in only one year.

- **Property and survey dates are fully confounded.** Camp Robinson was surveyed in mid-May, Holla Bend in early June, and the three 2022 properties from early June to mid-July.

- **Property and observers are partly confounded,** as described above.

So if Camp Robinson has more species, it could be because of its habitat, its management, the 2023 season, the mid-May dates (when some migrants may still be passing through and many birds sing more) or who surveyed it. Habitat is the only one of these that was measured at each point, which is why your project focuses on it.

> [!tip] Key idea
> No statistical method can separate two things that always change together. The [[Random Intercept|random intercept]] for property absorbs *all* of the property-level differences at once, without saying which cause is responsible. Only a different design (for example, surveying every property in both years) could separate property from year.

## 2.6 The two data files and their quirks

**The bird file**, `SSP_AllBirdData_NewPointNums_NAOMIT.csv`: one row per species per point-visit (7,742 rows, 416 points).

| **Column**                        | **Meaning**                                                                                             |
|-----------------------------------|---------------------------------------------------------------------------------------------------------|
| `Obs`                             | Initials of the observer or observers                                                                   |
| `Date`                            | Survey date, written as month/day/year text                                                             |
| `PtNum`                           | Survey point. The leading letters are the property (BK, CR, DC, HB, HO); the numbers identify the point |
| `Survey`                          | Survey round within the season (1, 2 or 3)                                                              |
| `StartTime`                       | Time the count began                                                                                    |
| `Wind`, `Sky`                     | Detection conditions (Section [[Project Deep Dive 02 - How the Data Were Collected#2.3 Detection conditions: wind and sky|2.3]])                                                                      |
| `SpeciesCode`                     | Four-letter species code                                                                                |
| `Dist_50`, `Dist_100`, `Dist_400` | Individuals counted 0 to 50 m, 51 to 100 m and 101 to 400 m from the point                              |
| `FlyOver`                         | Individuals seen only flying over                                                                       |

**The habitat file**, `FieldVeg50m_RemoteVeg_JUNMASK_forDataRelease.csv`: one row per point (416 points). Your scripts use these columns.

| **Column**                                                     | **Meaning**                                                                                                                                                                       |
|----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PtNum`                                                        | Survey point, the key used to join the two files                                                                                                                                  |
| `Roadside`                                                     | 1 if the point was a [[Roadside Surveys\|roadside survey]], 0 if not                                                                                                                                    |
| `latitude`, `longitude`                                        | Location in decimal degrees                                                                                                                                                       |
| `30m_PFG_TRE_3W_22`, `30m_PFG_TRE_9W_22`, `30m_PFG_TRE_27W_22` | [[Spatial Covariance\|Spatial covariance]] between tree cover and perennial [[Plant Functional Groups\|forb]] and grass cover in 3 × 3, 9 × 9 and 27 × 27 windows of 30-m pixels, 2022 imagery (renamed `SpCov3`, `SpCov9`, `SpCov27`) |
| `WD50`, `FO50`, `SC50`                                         | Percent woodland, forest and scrub within 50 m                                                                                                                                    |

The file also has field vegetation columns (`ROBEL_AVG`, `DENS_NO101`, `DENS_101`, `DBH_AVG`). They are missing at 112 to 224 points, mostly roadside points, so the project does not use them.

**Quirks that the wrangling script handles.** Real data always have a few problems. Yours had five.

1. **Stray spaces in codes.** Two [[Four-Letter Species Codes|species codes]] (” FISP” and “EUST”) and one observer code (“EAL”) contain a space. To a computer, ” FISP” and “FISP” are different words, so the raw file shows 91 species codes instead of 89. The `read_csv()` function used in your script removes spaces at the start and end of text by default, and the script’s `str_trim()` then makes sure. That second step also protects you if the file is ever read another way: base R’s `read.csv()` keeps the spaces and finds 91 codes (from the data).

2. **Missing counts.** Despite “NAOMIT” (NA omitted) in the file name, `Dist_50` is missing once (an American Crow record at HB94 with 2 birds at 101 to 400 m) and `FlyOver` five times. The script treats a missing band count as 0 when adding up the bands, so those records still count correctly.

3. **An extra visit at DC67.** DC67 was surveyed twice in round 1, on June 7 and June 8, 2022. The script keeps the first visit of each round.

4. **A mislabeled record at HO55.** HO55 has one record labeled round 3 on June 20, 2022: a single Chimney Swift fly-over, on the same day and by the same observer as its round 2 visit. Its real round 3 visit was on July 6. This looks like a data-entry error, so the script drops that record before applying the first-visit rule. Without this step the rule would keep the one-record “visit” and throw away the real July 6 visit.

5. **Missing habitat.** Spatial covariance is missing (NA) at 39 points where flooded pixels were masked out of the imagery, and land cover is missing at 2 points (HB51 and HB72; HB72 lacks both). Removing these leaves 376 of the 416 points: 2 points were dropped at Bald Knob, 12 at Camp Robinson, 22 at Holla Bend, 4 at Howell and none at Dark Corner (from the data).

![[Project Deep Dive Fig 2.1.png|700]]

*Figure 2.1. Where the 376 survey points lie within each property, from the coordinates in the habitat file. Orange triangles are roadside points (212) and blue circles are off-road points (164). Each panel has its own kilometer scale.*

> [!question] Check yourself (Q2)
> Fixing HO55 raised its all-species richness from 10 to 12 but left its focal richness at 2, and its mean wind and sky stayed the same, so the focal results did not change at all. What does that tell you about the species recorded on the real July 6 visit?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q2|Q2 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[Breeding Season Timing]], [[Confounding]], [[Distance Bands]], [[Four-Letter Species Codes]], [[Plant Functional Groups]], [[Point Count Survey]], [[README]], [[Random Intercept]], [[Roadside Surveys]], [[Spatial Covariance]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 01 - The Ecology Behind the Question]]
- **Next:** [[Project Deep Dive 03 - From Raw Records to One Row per Point]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
