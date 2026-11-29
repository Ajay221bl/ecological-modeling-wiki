---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 11"
status: growing
---

# Project Deep Dive 11 - How the Project Changed and Why

> [!summary] In plain words
> How the analysis changed from the Project Report to the Final Draft after Dr. Roberts' feedback, and why each change matters.

← [[Project Deep Dive 10 - The R Code Line by Line|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 12 - Advanced Topics and Next Steps|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 11. How the project changed, and why.*

Your project went through three written stages. Knowing how it changed, and why, helps you answer the question “why did you do it this way?”.

| **Stage**                       | **Design**                                                                                                                                                                                                 | **What changed it**                                                                                                                                                                                                                                   |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Proposal** (September)        | Does richness per point-visit differ among the five properties? Property as a [[Fixed Effect\|fixed effect]], wind and sky for detection, and a [[Random Intercept\|random intercept]] for point, because each point was visited about three times | Dr. Roberts confirmed the random intercept for point and suggested adding real habitat data (tree cover, shrub cover or the [[Spatial Covariance\|spatial covariance metric]] from his paper): if property predicts better than habitat, the property hypothesis is supported |
| **Project Report** (October 13) | Point-visits as rows, a random intercept for point, habitat covariates added, models selected in two steps: the best habitat model first, then combined with property                                      | Dr. Roberts’ comments on the Report (below)                                                                                                                                                                                                           |
| **Final Draft** (November 19)   | One row per point, a random intercept for property, eight models specified in advance and ranked once by [[AICc]], convergence recorded, and the [[Residual Diagnostics\|diagnostics]] and sensitivity checks of Part [[Project Deep Dive 06 - Checking the Models\|6]]                  | A final audit also found and fixed the HO55 data-entry problem (Section [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks\|2.6]])                                                                                                                                                                          |

**How each comment on the Project Report was handled.** The header of your analysis script (lines 16 to 22) lists the changes.

| **Comment on the Report**                                                                                          | **What changed in the Final Draft**                                         | **Where**                               |
|--------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------|
| Use AICc rather than AIC                                                                                           | Models ranked by AICc                                                       | Analysis lines 177 to 180; Part [[Project Deep Dive 05 - Choosing Among Models with AICc\|5]]       |
| Selecting the habitat model first and then combining it with property biased the ranking toward the combined model | All eight models written down in advance, fitted together and compared once | Analysis lines 117 to 156; Section [[Project Deep Dive 05 - Choosing Among Models with AICc#5.8 Why the models were not chosen step by step\|5.8]]  |
| Some fits were singular                                                                                            | Convergence and singularity recorded for every model; none in the final run | Analysis lines 158 to 173; Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.15 How glmer fits a GLMM\|4.15]] |
| Using visits as the units ignored the [[Independence of Observations\|non-independence]] of points within a property                                 | Visits combined to one row per point, with a random intercept for property  | Wrangling lines 177 to 231; Section [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.5 Why combine the visits: the sampling unit\|3.5]] |

Dr. Roberts also noted that [[Occupancy Model|occupancy models]] would handle detection directly but that your approach was acceptable for the course. That is why occupancy models appear in your paper as the next step (Section [[Project Deep Dive 12 - Advanced Topics and Next Steps#12.1 Detection and occupancy models|12.1]]).

**What changed in the answer.** The Report’s property-plus-habitat model won with weight 1.00. The Final Draft’s answer is more modest: habitat clearly matters and removes about half of the property differences, the best model is clear for all species but not for [[Focal Species|focal species]], and the leftover property differences cannot be interpreted. Section [[Project Deep Dive 08 - What the Results Mean#8.5 Why this answer is more cautious than the Project Report’s|8.5]] explains why the earlier answer was partly an artifact.

**The presentation** is part of the Final Draft grade: 5 to 7 minutes on December 1 or 3, mostly methods and results, plus 2 minutes of questions. Section [[Project Deep Dive 08 - What the Results Mean#8.7 The project in one minute (for your presentation)|8.7]] is a one-minute version of the story, and Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]’s answers are good practice for the questions.

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Fixed Effect]], [[Focal Species]], [[Independence of Observations]], [[Occupancy Model]], [[Random Intercept]], [[Residual Diagnostics]], [[Spatial Covariance]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 10 - The R Code Line by Line]]
- **Next:** [[Project Deep Dive 12 - Advanced Topics and Next Steps]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
