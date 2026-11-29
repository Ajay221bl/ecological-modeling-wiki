---
type: moc
tags:
  - moc
  - project
  - deep-dive
aliases:
  - "MOC - Project Deep Dive and Presentation"
  - "Deep Dive MOC"
status: growing
---

# MOC 27 - Project Deep Dive and Presentation

Everything you need to understand your **final** grassland bird project (the Nov 19 Final Draft) and present it on Thu Dec 3. The Deep Dive is your First Principles Guide to the project, split into one note per part. It builds every idea from zero with your own data, code and results. The study guide on top of it is the four-day plan for the talk.

> [!important] Which project notes are current?
> This map describes the **Final Draft**: one row per survey point, a random intercept for property in every model, and eight models compared once with AICc. The notes in [[MOC 23 - Grassland Bird Richness Project|MOC 23]] were written for the October Project Report and are kept as history ([[Project Deep Dive 11 - How the Project Changed and Why|what changed and why]]).

## Start here for the presentation
- [[Presentation Study Guide - Dec 3]]: the 60-second story, the project built from zero, the reading list, a Sunday to Thursday plan, a Q&A bank, a slide outline with a script, and the numbers to know cold.

## The Deep Dive, in reading order
**The big picture**
- [[Project Deep Dive - How to Use This Guide]]: reading paths, and a dictionary from the names in the R code to the words in the paper.
- [[Project Deep Dive 00 - The Whole Project on One Page]]: question, data, design, models, answer and caveats on one page.

**Foundations**
- [[Project Deep Dive 01 - The Ecology Behind the Question]]: grassland bird decline, trees and edges, species richness, spatial covariance, the five properties and the hypotheses.
- [[Project Deep Dive 02 - How the Data Were Collected]]: point counts, wind and sky codes, observers, what is confounded with what, and the quirks in the data files.
- [[Project Deep Dive 03 - From Raw Records to One Row per Point]]: from 7,742 records to 376 rows, with point BK1001 worked through.

**Core methods**
- [[Project Deep Dive 04 - Statistics from the Ground Up]]: Poisson counts, underdispersion, the log link, rate ratios, likelihood, confidence intervals, random intercepts and partial pooling.
- [[Project Deep Dive 05 - Choosing Among Models with AICc]]: AIC and AICc with your real log-likelihoods, Akaike weights, the uninformative-parameter trap.
- [[Project Deep Dive 06 - Checking the Models]]: dispersion, the generalized Poisson check, DHARMa residuals, Moran's I.

**Your project in depth**
- [[Project Deep Dive 07 - Every Result Explained]]: every number in the Results.
- [[Project Deep Dive 08 - What the Results Mean]]: habitat vs property, opposite responses to trees, the scale result, management.
- [[Project Deep Dive 09 - Limitations Honestly]]: each limitation, what it does to the results, and the fix.
- [[Project Deep Dive 10 - The R Code Line by Line]]: both scripts, line by line.

**Advanced and context**
- [[Project Deep Dive 11 - How the Project Changed and Why]]: from the Project Report to the Final Draft.
- [[Project Deep Dive 12 - Advanced Topics and Next Steps]]: occupancy, Bayesian, GAMs, other distributions, model averaging, better design.

**Reference**
- [[Project Deep Dive 13 - Glossary]]: every term in plain words, each linked to its concept note.
- [[Project Deep Dive 14 - Answers to the Self-test Questions]]: answers to the 16 "Check yourself" questions.
- [[Project Deep Dive 15 - References]]: the paper's sources and extra reading.

## Related MOCs
[[MOC 23 - Grassland Bird Richness Project|MOC - Grassland Bird Richness Project]] · [[MOC 24 - Grassland Bird Ecology|MOC - Grassland Bird Ecology]] · [[MOC 25 - Landscape and Remote Sensing|MOC - Landscape and Remote Sensing]] · [[MOC 26 - Survey Design and Detection|MOC - Survey Design and Detection]] · [[MOC 00 - Ecological Modeling Course|MOC - Ecological Modeling Course]]
