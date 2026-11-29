---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive how to use"
status: growing
---

# Project Deep Dive - How to Use This Guide

> [!summary] In plain words
> How the Deep Dive is organized, short reading paths for different goals, and a dictionary from the names in the R code to the words in the paper.

[[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 00 - The Whole Project on One Page|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: How to use this guide.*

This guide teaches your whole project from zero. It assumes you know no statistics, no ecology and no R. Each idea is built from simpler ideas that come before it, so the parts are meant to be read in order the first time. By the end you should be able to explain every sentence of your Final Draft, every line of your two R scripts and every number in your results files, and to answer questions about them in your presentation.

**How it is organized.** The guide climbs from the foundations to advanced material.

| **Level**             | **Parts** | **What you learn**                                                                                           |
|-----------------------|-----------|--------------------------------------------------------------------------------------------------------------|
| The big picture       | 0         | The whole project on one page                                                                                |
| Foundations           | 1 to 3    | The ecology, how the data were collected, and how raw records became one row per survey point                |
| Core methods          | 4 to 6    | Statistics from the ground up: counts, the [[Poisson Distribution\|Poisson distribution]], [[Generalized Linear Model\|GLMs]], [[Mixed Effects Model\|mixed models]], [[AICc]] and [[Model Validation\|model checking]] |
| Your project in depth | 7 to 10   | Every result explained, what it means, its limitations, and the R code line by line                          |
| Advanced and context  | 11 to 12  | How the project changed after Dr. Roberts’ feedback, and the advanced methods that could come next           |
| Reference             | 13 to 15  | Glossary, answers to the self-test questions, and references                                                 |

**Short reading paths.**

- *Thirty minutes before a meeting:* Part [[Project Deep Dive 00 - The Whole Project on One Page|0]], then Part [[Project Deep Dive 07 - Every Result Explained|7]].
- *Preparing the presentation:* Part [[Project Deep Dive 00 - The Whole Project on One Page|0]], Sections [[Project Deep Dive 01 - The Ecology Behind the Question#1.9 The research question and hypotheses|1.9]] and [[Project Deep Dive 05 - Choosing Among Models with AICc#5.9 The candidate set and what each comparison tests|5.9]], then Parts [[Project Deep Dive 07 - Every Result Explained|7]], [[Project Deep Dive 08 - What the Results Mean|8]] and [[Project Deep Dive 09 - Limitations Honestly|9]].
- *Understanding the statistics properly:* Parts [[Project Deep Dive 04 - Statistics from the Ground Up|4]], [[Project Deep Dive 05 - Choosing Among Models with AICc|5]] and [[Project Deep Dive 06 - Checking the Models|6]], in order.
- *Explaining any line of code:* Part [[Project Deep Dive 10 - The R Code Line by Line|10]], with Part [[Project Deep Dive 03 - From Raw Records to One Row per Point|3]] for the reasoning behind the wrangling.

**The boxes.** Four kinds of box appear throughout.

> [!tip] Key idea
> The one thing to remember from a section.

> [!warning] Watch out
> A common mistake, or a trap that is easy to fall into.

> [!example] In your project
> Where the general idea shows up in your data, code or paper.

**Check yourself.** A numbered question to test your understanding. Answers to all the numbered questions are in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]].

**Where the numbers come from.** Every number about your project comes from one of four places: the Final Draft (Bedi_FinalDraft_EcoModeling.docx), the two R scripts, the eleven files in GrasslandBirdRichness_Results from the run on November 19, 2026, or a check made on the same data after running your own wrangling script (these are labeled “from the data”). Rounded numbers are rounded from the values in those files. General statistics and ecology are explained from first principles. The reference list at the end separates the sources your paper cites from extra background reading.

**Words in the code versus words in the paper.** The scripts use short names that the paper spells out. Keep this small dictionary in mind.

| **In the code**               | **In the paper and this guide**                                                          |
|-------------------------------|------------------------------------------------------------------------------------------|
| `Site` (BK, CR, DC, HB, HO)   | Property (Bald Knob, Camp Robinson, Dark Corner, Holla Bend, Howell)                     |
| `PtNum`                       | Survey point                                                                             |
| `CumRichness`                 | Cumulative all-species richness (species detected on the ground across the three visits) |
| `CumFocalRichness`            | Cumulative focal richness (the six focal grassland species only)                         |
| `SpCov3`, `SpCov9`, `SpCov27` | [[Spatial Covariance\|Spatial covariance]] in windows of 0.81, 7.29 and 65.61 ha                                 |
| `Tree50`, `Scrub50`           | Tree cover and scrub cover within 50 m of the point (%)                                  |
| `WindMean`, `SkyMean`         | Mean wind code and mean sky code over the three visits                                   |
| `_z` at the end of a name     | The [[Standardizing\|standardized]] version (mean 0, [[Standard Deviation\|standard deviation]] 1)                                  |
| `(1\|Site)`                    | A [[Random Intercept\|random intercept]] for property                                                          |

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Generalized Linear Model]], [[Mixed Effects Model]], [[Model Validation]], [[Poisson Distribution]], [[Random Intercept]], [[Spatial Covariance]], [[Standard Deviation]], [[Standardizing]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Next:** [[Project Deep Dive 00 - The Whole Project on One Page]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
