---
type: project
tags:
  - project
  - grassland-bird-richness
  - presentation
  - flashcards/eco/project
aliases:
  - "Presentation Prep"
  - "Presentation Study Guide"
status: growing
---

# Presentation Study Guide - Dec 3

> [!summary] In plain words
> A four-day path to understanding **your own project** well enough to present it and answer questions, without doing the homeworks. Part 1 tells the whole project as one story, built from zero with your real numbers. Part 2 is the reading list: your [[MOC 27 - Project Deep Dive and Presentation|Project Deep Dive]] first, then the concept notes for when you get stuck. Part 3 is a Sunday to Thursday plan. Part 4 is a bank of likely questions with short answers. Part 5 is a slide outline with a speaking script. Part 6 is one page of numbers to know cold.

**What the talk has to be** (from the syllabus): 5 to 7 minutes of speaking plus 2 minutes of questions, with points taken off for running short or long. Slides are required. Dr. Roberts wants most of the talk on **Methods and Results**, because the course is about modeling. It is worth 5 points of the 30-point final draft.

---

## 0. Before you start: how to learn this without the homeworks

The homeworks taught each tool on a different data set. You don't need that now. You need to understand one data set and one analysis deeply, and you already have both, plus a textbook written about exactly your analysis: the **Project Deep Dive** ([[Project Deep Dive 00 - The Whole Project on One Page|Deep Dive Part 0]] to [[Project Deep Dive 14 - Answers to the Self-test Questions|Deep Dive Part 14]], from your First Principles Guide). Use these five techniques. For this goal they are faster than homeworks.

1. **Follow one point.** Take one real survey point, BK1001, and walk it through the whole pipeline: field visits, species list, richness, habitat values, model, prediction. If you can do that, you understand the analysis. Section 1.4 below and [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.3 A worked example: point BK1001|Deep Dive 3.3]] do it with you.
2. **Teach it back (the Feynman test).** After each section of Part 1, close the guide and explain that idea out loud to an imaginary first-year student in under a minute. Wherever you stumble is exactly what to reread. Each section ends with a "say it back" prompt.
3. **Read your own figures.** For each figure, practise three sentences: what the axes are, what pattern you see, and what it means for the hypotheses. Most questions after a talk point at a figure.
4. **Drill the questions out loud.** Reading an answer is not the same as saying it. Use Part 4 like flashcards: read the question, answer aloud in under 30 seconds, then check. The cards at the bottom of this note do the same in Obsidian's spaced repetition.
5. **Answer the Deep Dive's self-test questions.** There are 16 "Check yourself" questions spread through the Deep Dive, with answers in [[Project Deep Dive 14 - Answers to the Self-test Questions|Deep Dive Part 14]]. Try each one before peeking.

> [!tip] When you get stuck on a word
> Look it up in [[Project Deep Dive 13 - Glossary|Deep Dive Part 13]] first. It gives a one-line plain meaning for every term in your project, and each term links to its full concept note.

> [!warning] Folder 18 describes your October Report, not this final draft
> The notes in `18 Grassland Bird Project` were written for the Oct 13 Project Report. Since then the analysis changed in three big ways ([[Project Deep Dive 11 - How the Project Changed and Why|Deep Dive Part 11]]). Read those notes only as history.
>
> | | October Report (old notes) | Final draft (what you present) |
> |---|---|---|
> | One row of data | one **visit** (1,130 visits) | one **point**, three visits combined (376 points) |
> | Property | **fixed effect** in some models | **random intercept** in every model |
> | Point | random intercept (repeat visits) | not needed: each point is one row |
> | Model building | two steps: best habitat model, then add property | **eight models fixed in advance**, compared once with AICc |
> | Result | property + habitat model won (weight 1.00) | habitat beats property-only and removes about half of the property differences |
>
> Out of date for your talk: [[Analysis Plan]], [[Preliminary Results]], [[Hypotheses]] (its H3 about repeat visits is gone), [[Next Steps]], [[Project Overview]], [[Why the point-visit is the sampling unit]], [[Why a random intercept for point]], [[Why Site is fixed not random]] and [[Why the Report keeps the Poisson model despite the diagnostics]]. Their reasoning is still right for the old design, so they are worth reading as history, but don't quote their numbers. Each now carries a note at the top saying so.
>
> Still accurate: [[Dataset]], [[Study Sites]], [[Proposal Feedback from Dr Roberts]], and every concept note in folders `19`, `20` and `21`.

---

## Part 1. Your project, built from zero

### 1.1 The whole story in 60 seconds (learn this first, nearly word for word)

> Grassland birds are among the fastest-declining birds in North America, mostly because grasslands are being lost and trees are spreading into them. I used point counts from five Arkansas grassland properties to ask a simple question: is the number of bird species at a point explained by the habitat right around that point, or by which property the point is on? I modelled species richness at 376 points with Poisson mixed models that gave each property its own baseline, and compared eight models chosen in advance with AICc. Local habitat won clearly. All species together were richest near tree-grass edges, but the six declining grassland species dropped by about a third for every extra 35 percentage points of tree cover. Habitat explained about half of the differences among properties. The lesson for managers: total bird richness is the wrong target for grassland conservation, because the richest points are often the worst places for grassland specialists.

Everything below unpacks one sentence of this paragraph. A second version, slightly different, is in [[Project Deep Dive 08 - What the Results Mean#8.7 The project in one minute (for your presentation)|Deep Dive 8.7]]. Pick the one that sounds like you.

### 1.2 The ecology: why trees matter, and what "spatial covariance" measures

*Deep Dive: [[Project Deep Dive 01 - The Ecology Behind the Question#1.1 Grasslands and why their birds are in trouble|Deep Dive 1.1]] to [[Project Deep Dive 01 - The Ecology Behind the Question#1.7 Tree cover and scrub cover within 50 m|Deep Dive 1.7]].*

**The picture.** Picture a big open prairie. Now picture a prairie with a line of trees along one side. The second one has an **edge**, where grass meets woods. Woodland birds such as cardinals and titmice come to the edge from the tree side, so an edge holds *more species in total*. But many grassland specialists, like the Eastern Meadowlark, avoid trees. Trees hide predators, give perches to hawks and cowbirds, and break up the open space these birds need ([[Why grassland birds avoid trees]], [[Edge Effects]]). So an edge can be rich in species and poor for grassland birds at the same time. That tension is the heart of your project.

**Your data are mostly edge birds.** The ten most widespread species at your 376 points are led by Indigo Bunting (325 points), Northern Cardinal (312) and American Crow (275). The first true grassland specialist, the Dickcissel, is only eighth (149 points). So "all species" is mostly a count of edge, shrub and woodland birds ([[Project Deep Dive 01 - The Ecology Behind the Question#1.3 Generalists, specialists and what your data are made of|Deep Dive 1.3]]). Focal richness is mostly "how many of Dickcissel, Bobwhite and Meadowlark were found here": those three make up 92% of focal detections ([[Project Deep Dive 01 - The Ecology Behind the Question#1.5 Two responses: all species and the six focal species|Deep Dive 1.5]]).

**The measure.** Dr. Roberts' group measures this from satellite maps with **spatial covariance** ([[Spatial Covariance]]). Lay a square window over the map around a survey point. Each 30 m pixel in it has a percent grass cover and a percent tree cover ([[Rangeland Analysis Platform]], [[Pixels and Spatial Resolution]]). Covariance asks: when grass is above its average in a pixel, is tree cover usually above or below its own average?

A tiny example with four pixels:
- **Boundary window.** Grass = 80, 80, 10, 10 and trees = 5, 5, 85, 85. Both averages are 45. In every pixel one is above average while the other is below, so each product (grass − 45) × (tree − 45) is −1,400. Covariance is **strongly negative**: grass and trees sit in separate zones, which means a tree-grass boundary runs through the window.
- **Core window.** Grass = 80, 85, 75, 80 and trees = 0, 0, 0, 0. Tree cover never changes, so every product is zero. Covariance is **about zero**: no boundary nearby. That is a grassland core *if* the open ground is grass.
- **Positive** values mean trees and grass rise together (a scattered, savanna-like mix).

So in your paper, *more negative = stronger tree-grass boundary* and *near zero = no boundary* ([[Why negative spatial covariance marks a tree-grass boundary]], and Figure 1.1 in [[Project Deep Dive 01 - The Ecology Behind the Question#1.6 Spatial covariance: measuring whether trees and grass are separated|Deep Dive 1.6]]).

**The window size is a choice of scale.** The window can be 3 × 3 pixels (90 m across, 0.81 ha), 9 × 9 (270 m, 7.29 ha) or 27 × 27 (810 m, 65.61 ha). A small window asks "is there a tree line right here?". A big one asks "is this point in a wooded neighbourhood?". You didn't assume which matters. You tested all three ([[Why the window size is a choice of scale]], [[Scale of Effect]], [[Moving Window Analysis]]).

**Common confusion.** Spatial covariance is not spatial *autocorrelation*. Covariance here compares two things (grass and trees) inside one window. Autocorrelation compares one thing with itself at nearby places. Your paper uses both words, for different jobs.

> **Say it back:** Why does a strongly negative spatial covariance mean "edge", and why might edges have more species but fewer grassland specialists?

### 1.3 The question and the two hypotheses

*Deep Dive: [[Project Deep Dive 01 - The Ecology Behind the Question#1.8 The five properties|Deep Dive 1.8]], [[Project Deep Dive 01 - The Ecology Behind the Question#1.9 The research question and hypotheses|Deep Dive 1.9]], [[Project Deep Dive 02 - How the Data Were Collected#2.5 What is tangled up with what|Deep Dive 2.5]].*

Points sit inside properties, and properties differ in many things at once: management, landscape, survey year, survey dates and observers. If richness differs among properties, that alone can't tell you *why*. Habitat measured at each point is more specific, and it varies *within* each property ([[Why site identity is a weak test of a habitat hypothesis]]).

- **H1, property identity.** Richness differs among properties for reasons beyond the measured habitat. *Prediction:* habitat models barely beat the property-only model, and most of the variation among properties remains after adding habitat.
- **H2, local habitat.** Richness depends on the habitat around each point, and property differences mostly reflect habitat. *Prediction:* habitat models are much better, and the variation among properties shrinks a lot. Direction: all-species richness goes *up* at edges and with tree cover. Focal richness goes *down* with tree cover and *up* in cores.
- Plus an open question with no predicted direction: which of the three window sizes explains richness best?

You ran everything twice: for **all species** (88 species detected on the ground, including woodland and edge birds) and for the **six focal grassland species**: Dickcissel, Northern Bobwhite, Eastern Meadowlark, Scissor-tailed Flycatcher, Eastern Kingbird and Loggerhead Shrike ([[Focal Species]], [[Why all-species and focal-species richness can disagree]]).

> **Say it back:** What result would have supported H1 instead of H2?

### 1.4 The data: follow point BK1001 from the field to one number

*Deep Dive: [[Project Deep Dive 02 - How the Data Were Collected#2.1 Point counts|Deep Dive 2.1]] to [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks|Deep Dive 2.6]], [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.2 The pipeline, step by step|Deep Dive 3.2]], [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.3 A worked example: point BK1001|Deep Dive 3.3]].*

**Where it comes from.** A USGS data release by Roberts et al. (2025): 7,742 detection records of 89 species at 416 points on five properties. Bald Knob, Dark Corner and Howell were surveyed between June 6 and July 12, **2022**. Camp Robinson was surveyed May 16 to 22, **2023**, and Holla Bend June 1 to 9, **2023**. Each point was visited three times in one breeding season ([[Point Count Survey]], [[Repeat-Visit Design]], [[Study Sites]], [[Dataset]]).

**Follow one real point: BK1001 at Bald Knob, surveyed July 8, 11 and 12, 2022.**

1. *The visits.* An observer stood at the point for a few minutes on three mornings. Each time they recorded every bird by species and distance band (0 to 50 m, 51 to 100 m, 101 to 400 m), plus a wind code (Beaufort 0 to 3) and a sky code (0 to 5) ([[Distance Bands]]).
2. *Visit lists.* Visit 1 found 6 species, visit 2 found 7 and visit 3 found 6.
3. *Cumulative richness.* List every species detected on the ground on *any* visit, once each: Barn Swallow, Bell's Vireo, Blue Grosbeak, Blue Jay, Carolina Chickadee, Common Yellowthroat, Field Sparrow, Indigo Bunting, Northern Cardinal, Red-winged Blackbird and Yellow-breasted Chat. That is **11 species**, not 6 + 7 + 6 = 19, because some species were found on more than one visit. A species seen *only* flying over wouldn't count, because it may not use the habitat. The Barn Swallow counts because five birds were within 50 m, even though four more flew over ([[Why exclude fly-overs]], [[Fly-over Detections]], [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.4 Why only birds on the ground count|Deep Dive 3.4]]).
4. *Focal richness.* None of the six focal species was found at BK1001, so **focal richness = 0**. A 0 here means "none detected", not "less effort": every point has exactly three visits.
5. *Weather.* Wind was 0 on all three visits and sky was 1, 0 and 1, so mean wind = 0 and mean sky = 0.67. Sky codes are categories, but higher means worse viewing, so their average is used as a rough index.
6. *Habitat.* From the habitat file: spatial covariance in each of the three windows, percent tree cover (woodland + forest) within 50 m, and percent scrub within 50 m.
7. *Standardize.* Each habitat value becomes a z-score: how many standard deviations (SD) above or below the average point it is ([[Standardizing]], [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.7 Standardizing the habitat covariates|Deep Dive 3.7]]). For tree cover (mean 36.4%, SD 34.8 points), 0% trees gives z = −1.05, and 100% gives z = +1.83.

Result: **one row per point** with two responses (11 and 0), two weather values and five habitat values. The model predicted about 10.2 species for BK1001, close to the 11 observed. That prediction is used again in [[Project Deep Dive 06 - Checking the Models#6.5 DHARMa simulated residuals|Deep Dive 6.5]].

**Why combine the three visits into one row?** Visits to a point aren't independent: same place, same habitat, mostly the same territorial birds, often the same observer. Treating 1,128 visits as 1,128 separate pieces of evidence would pretend you have about three times more information than you do. That is **pseudoreplication** (Hurlbert 1984; [[Pseudoreplication]], [[Sampling Unit]], [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.5 Why combine the visits: the sampling unit|Deep Dive 3.5]]). One row per point removes the problem at its root. It also gives a fuller count of the community: a single visit found 6.0 species on average, while three visits found 11.3 ([[Project Deep Dive 03 - From Raw Records to One Row per Point#3.6 How much does a single visit miss?|Deep Dive 3.6]]).

**Why 376 and not 416?** Spatial covariance was missing at 39 flood-masked points, and land cover at 2 (HB72 lacked both), so 40 points were dropped: 2 at Bald Knob, 12 at Camp Robinson, 22 at Holla Bend, 4 at Howell and none at Dark Corner. Every model must use exactly the same rows, because AICc scores computed on different data can't be compared ([[Complete-Case Analysis]], [[Flood Masking]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.11 Every model must use the same rows|Deep Dive 5.11]]).

**Data cleaning** (worth one line if asked): stray spaces in species codes would have split two species into duplicates, so they were trimmed. DC67 had an extra round-1 visit, so the first visit of each round was kept. One record at HO55 labelled round 3 was a single fly-over logged on the same day as its round 2 visit. It was removed so the real July 6 visit was kept. Every point then had exactly three visits ([[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks|Deep Dive 2.6]]).

> **Say it back:** Why is the point, not the visit, the sampling unit in the final draft? And why is BK1001's richness 11 and not 19?

### 1.5 The model, built from zero

*Deep Dive: [[Project Deep Dive 04 - Statistics from the Ground Up#4.4 The Poisson distribution|Deep Dive 4.4]] to [[Project Deep Dive 04 - Statistics from the Ground Up#4.17 Confounding: what the random intercept can and cannot do|Deep Dive 4.17]]. This is the most important block of the talk.*

You can build the whole model in four steps. Each step fixes a problem the previous step leaves.

**Step 1: richness is a count, so use a Poisson distribution.** Richness is a whole number (0, 1, 2, ...), it can't be negative, and counts with bigger averages vary more. A straight-line model with normal errors gets all three wrong: it can predict −2 species, and it assumes the same spread everywhere. The **Poisson distribution** is the natural model for counts. One number, λ (lambda), is both its mean and its variance ([[Poisson Distribution]], [[Why Poisson instead of linear regression for richness]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.4 The Poisson distribution|Deep Dive 4.4]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.6 The straight-line model, and why it fails for counts|Deep Dive 4.6]]).

**Step 2: connect λ to habitat through a log, so effects multiply.** You can't write λ = β₀ + β₁ × tree cover, because that could go negative. Instead you model log(λ) as a straight line, and λ = exp(line) is always positive ([[Log Link]], [[Why GLMs need a link function]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.7 Generalized linear models and the log link|Deep Dive 4.7]]). The side effect is useful: **effects multiply**. exp(β) is the **rate ratio**, the factor by which expected richness changes for a one-unit increase in a predictor, here one SD ([[Rate Ratio]], [[Interpreting Poisson Coefficients]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.8 Rate ratios: how to read a Poisson coefficient|Deep Dive 4.8]]).
- A rate ratio of 0.94 multiplies richness by 0.94, so **6% fewer** species per SD.
- 1.05 means **5% more**. 0.65 means **35% fewer**.
- Effects stack by multiplying. A point one SD more edge-like (× 1/0.94 = × 1.064) and half an SD more wooded (× 1.05^0.5 = × 1.025) is predicted to have 1.064 × 1.025, about **9% more species**, than an average point on the same property in the same weather.
- To check you understand it, reproduce the paper's Figure 3 claim yourself. Spatial covariance at 65.61 ha runs from about −1,000 to +180, about 1,180 units or 4.9 SD. Then 0.94^4.9 ≈ 0.74, and 14 species × 0.74 ≈ 10 species. That is exactly the "about 14 down to about 10" in your Results.

**Step 3: points on the same property are alike, so give each property its own baseline.** Points on Bald Knob share management, landscape, survey year, dates and observers. If the model ignored that, it would treat 94 Bald Knob points as 94 independent pieces of evidence about habitat, when part of their similarity is just "being on Bald Knob". The fix is a **random intercept** for property. Each property j gets its own shift uⱼ in baseline log-richness, and the shifts are assumed to come from a bell curve with spread σ²_property ([[Random Intercept]], [[Random Effect]], [[GLMM]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.12 Random effects and the random intercept for property|Deep Dive 4.12]]).
- "Random" doesn't mean the effect is noise. It means the model *estimates the spread* of property baselines, instead of five unrelated numbers, and pulls each property's estimate a little toward the overall average. That pull is **partial pooling** ([[Partial Pooling]], [[Complete, No and Partial Pooling]], [[Shrinkage]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.13 Partial pooling: how the property effects are estimated|Deep Dive 4.13]]).
- σ²_property is the key to your H1 vs H2 test. It measures how different properties are *after* accounting for whatever is already in the model. If adding habitat makes σ² shrink a lot, habitat explains the property differences ([[Variance Components]]).
- Translate σ² into words. σ² = 0.017 means σ = 0.13, so about 95% of properties would sit between × 0.78 and × 1.29 of average all-species richness. After adding habitat, σ² = 0.008 (σ = 0.09) narrows that to × 0.84 to × 1.19.

**Step 4: weather changes what observers detect, so hold it constant everywhere.** Wind drowns out songs, and birds sing less when it's windy. Poor sky conditions make birds harder to see. Mean wind and mean sky are in **every** model, so every comparison is "habitat, with weather held equal" ([[Why include wind and sky]], [[Detection Covariates]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.16 Wind and sky: detection covariates|Deep Dive 4.16]]).

**The full model, one line at a time** ([[Project Deep Dive 04 - Statistics from the Ground Up#4.14 Your model, written out in full|Deep Dive 4.14]]). For point i on property j:

Richnessᵢⱼ ~ Poisson(λᵢⱼ)
log(λᵢⱼ) = β₀ + β_wind × wind + β_sky × sky + (habitat terms) + uⱼ
uⱼ ~ Normal(0, σ²_property)

In words: *richness at a point is a Poisson count whose log-average is a baseline, plus weather, plus habitat, plus a shift for the property the point is on.* This is a **Poisson generalized linear mixed model (GLMM)** ([[How LM, GLM and GLMM are one family]]), fitted in R with `lme4::glmer(..., family = "poisson")`.

**One more data check: collinearity.** The three window sizes were correlated with each other (Spearman ρ = 0.47 to 0.76), because bigger windows contain smaller ones. Two strongly correlated predictors in one model fight over the same signal and make each other's estimates unstable, so **no model contains more than one scale** ([[Collinearity]], [[Why collinearity inflates standard errors]], [[Spearman Rank Correlation]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.10 Collinearity: why each model has only one spatial scale|Deep Dive 5.10]]). Spatial covariance and the two cover variables were only weakly correlated (|ρ| ≤ 0.39), so they can share a model.

> **Say it back:** What does a rate ratio of 0.65 for tree cover mean for a point that goes from no trees to complete tree cover? (Answer: 100% tree cover is 100/35 ≈ 2.9 SD above 0%, and 0.65^2.9 ≈ 0.29. So focal richness falls to about 29% of its open-grassland value, from about 1.2 to about 0.35 species. That matches your Results.)

### 1.6 Comparing models: eight candidates fixed in advance, ranked by AICc

*Deep Dive: [[Project Deep Dive 05 - Choosing Among Models with AICc#5.2 Inference with a candidate set chosen in advance|Deep Dive 5.2]] to [[Project Deep Dive 05 - Choosing Among Models with AICc#5.9 The candidate set and what each comparison tests|Deep Dive 5.9]].*

**Why a candidate set fixed in advance?** If you build model 2 from the winner of model 1, you are partly fitting the noise in your data and then testing on the same data. Your October Report did exactly that, and its "weight 1.00" was partly an artifact. Writing all eight models down *before* fitting them, and comparing them *once*, prevents it ([[Candidate Model Set]], [[Why build the candidate model set before seeing the data]], [[Data Dredging]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.8 Why the models were not chosen step by step|Deep Dive 5.8]]).

| Model | Habitat terms added (all models also have wind, sky and the property random intercept) | K |
|---|---|---|
| M0 Null | none: this is the "property only" model, H1's model | 4 |
| M1 Cover | tree cover + scrub cover | 6 |
| M2a, M2b, M2c | spatial covariance at 0.81, 7.29 or 65.61 ha | 5 |
| M3a, M3b, M3c | spatial covariance at one scale + tree + scrub | 7 |

K counts estimated parameters. M0 has 4: the intercept, wind, sky and σ²_property ([[Project Deep Dive 05 - Choosing Among Models with AICc#5.5 Counting K and n in your models|Deep Dive 5.5]]).

**What AIC does, in one picture.** AIC is a score: *badness of fit plus a penalty for complexity*, AIC = −2 × log-likelihood + 2K. Lower is better. Every extra parameter must improve the fit by more than it costs ([[AIC]], [[Why AIC rewards fit but punishes complexity]], [[Parsimony]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.3 AIC from first principles|Deep Dive 5.3]]). **AICc** adds a small-sample correction, 2K(K+1)/(n − K − 1) ([[AICc]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.4 AICc: the small-sample correction|Deep Dive 5.4]]). With n = 376 that correction is tiny (0.30 units for K = 7), so AIC and AICc give the same answer here. AICc is simply the safe default.

Here is your own table, unpacked with the real log-likelihoods ([[Project Deep Dive 05 - Choosing Among Models with AICc#5.4 AICc: the small-sample correction|Deep Dive 5.4]]):
- **M3c, all species:** log L = −938.385, so lack of fit = 1,876.77. The penalty is 14 plus the 0.30 correction, giving AICc = **1,891.07**.
- **M0, all species:** log L = −956.212, so lack of fit = 1,912.42. The penalty is 8 plus 0.11, giving AICc = **1,920.53**.
- The three habitat terms bought 35.65 units of better fit for about 6.2 units of extra penalty. Net gain: **29.5 AICc units**, which is overwhelming.
- **M2a, all species** (small-window covariance alone) raised log L by only 0.16, so lack of fit fell by just 0.32, less than the extra penalty of 2. So M2a scores *worse* than the null model. That is AIC working as intended: a useless predictor makes the score go up.
- **ΔAICc** is each model's distance from the best ([[Delta AIC]]). An **Akaike weight** w turns those distances into relative support that adds up to 1, w ∝ exp(−Δ/2) ([[Akaike Weight]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.6 ΔAICc and Akaike weights|Deep Dive 5.6]]). For all species, M3c has w = 0.97. Its nearest rival, M3b, is 8.4 units behind, an **evidence ratio** of exp(8.4/2) ≈ 66 to 1 ([[Evidence Ratio]]).

**The uninformative parameter trap (Arnold 2010).** Add one useless predictor to a good model and the fit can't get worse, so the new model lands about 2 AICc units behind, close enough to look "similarly supported" ([[Uninformative Parameters]], [[Project Deep Dive 05 - Choosing Among Models with AICc#5.7 Rules of thumb, and the uninformative-parameter trap|Deep Dive 5.7]]). So you didn't trust Δ < 2 alone. You also checked whether each rate ratio's 95% confidence interval excluded 1 ([[Wald Confidence Interval]], [[Confidence Interval]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.10 Standard errors, confidence intervals and p-values|Deep Dive 4.10]]). This matters for your focal result. M3a (cover + covariance at 0.81 ha) beats M1 (cover only) by just 1.8 units, an evidence ratio of only 2.4, and the covariance rate ratio's CI, 0.99 to 1.34, just touches 1. So the evidence for small-scale spatial covariance in focal richness is **weak**, and tree cover is the clear focal result.

> **Say it back:** Why can a model with one more predictor score worse on AICc than the model without it?

### 1.7 Results: three findings

*Deep Dive: [[Project Deep Dive 07 - Every Result Explained|Deep Dive Part 7]] (every number) and [[Project Deep Dive 08 - What the Results Mean|Deep Dive Part 8]] (what they mean).*

**Finding 1: habitat beats property alone, which supports H2 over H1.** The best habitat model beat the property-only model by **29.5 AICc units for all species** and **42.7 for focal species**. Adding habitat shrank σ²_property by **52%** for all species (0.017 → 0.008) and **58%** for focal species (0.216 → 0.090). So habitat accounts for roughly half of the differences among properties. The **caveat**, which you state yourself: a variance estimated from only five properties is rough ([[How Many Levels for a Random Effect]]).

**Finding 2: the two groups respond to trees in opposite ways** (your Figures 2 and 3).

| Predictor (per 1 SD) | All species, M3c | Focal species, M3a |
|---|---|---|
| Spatial covariance | **0.94** (0.91 to 0.97) at 65.61 ha: more species at stronger edges | 1.15 (0.99 to 1.34) at 0.81 ha: weak, CI touches 1 |
| Tree cover within 50 m | **1.05** (1.01 to 1.08) | **0.65** (0.56 to 0.75): 35% fewer per 35 points of tree cover |
| Scrub cover within 50 m | **1.05** (1.02 to 1.09) | 1.01 (0.91 to 1.12) |
| Wind (mean) | **0.83** (0.77 to 0.90): 17% fewer per step | 1.02 (0.82 to 1.28) |
| Sky (mean) | 1.05 (0.98 to 1.13) | 1.02 (0.78 to 1.35) |

In plain words: all-species richness is highest near big tree-grass edges and rises slightly with tree and scrub cover, because edges add woodland and shrubland birds. Focal grassland richness falls by about a third per SD of tree cover, and the cover-only model M1 gives nearly the same estimate (0.63), so this doesn't depend on which model you pick. Across points the two measures are weakly *negatively* correlated (ρ = −0.21), and the properties nearly flip. Bald Knob has the **lowest** all-species richness (9.0) but the **highest** focal richness (1.64). Camp Robinson has the highest all-species richness (14.4), and Holla Bend the lowest focal richness (0.35).

**Finding 3: the best scale differs between the groups.** Dr. Roberts wrote "This is very interesting!" here. For all species, support rose steadily with window size (M2a < M2b < M2c, and M3a < M3b < M3c), and the 65.61 ha window won clearly. That window is 810 m across, so it reaches about **400 m** from the point, the same distance birds were counted to. The window matches the area the count sampled. For focal species the smallest window (0.81 ha) ranked best, which fits "specialists respond to small cores" (Berry et al. 2026), but the evidence is weak, as 1.6 explains ([[Project Deep Dive 08 - What the Results Mean#8.3 Scale: the wider landscape for all species, small cores for specialists|Deep Dive 8.3]]).

> **Say it back:** Give Dr. Roberts' style of topic sentence for the all-species result. ("Tree-grass boundary strength at 65.61 ha, percent tree cover and percent shrub cover best explained patterns in all-species richness.")

### 1.8 Checking the model: is it trustworthy?

*Deep Dive: [[Project Deep Dive 06 - Checking the Models|Deep Dive Part 6]], especially the summary table in [[Project Deep Dive 06 - Checking the Models#6.8 All the checks in one table|Deep Dive 6.8]].*

A model is only as good as its assumptions, so you checked three things ([[Residual Diagnostics]]).

**1. Dispersion: the counts vary *less* than Poisson expects (underdispersion).** A Poisson model assumes variance = mean. Your best models had dispersion ratios of **0.73** (all species) and **0.61** (focal), so the counts are tamer than Poisson ([[Underdispersion]], [[Overdispersion]], [[Project Deep Dive 06 - Checking the Models#6.3 Dispersion: is the spread what a Poisson expects?|Deep Dive 6.3]]).

*Why would richness be underdispersed? From first principles* ([[Project Deep Dive 04 - Statistics from the Ground Up#4.5 Overdispersion, underdispersion and why richness is underdispersed|Deep Dive 4.5]]): richness is a sum of yes/no outcomes, one per species ("was species k detected here?"). If species k is found with probability pₖ, it adds pₖ to the mean but only pₖ(1 − pₖ) to the variance, which is always smaller. Example: 20 possible species, each found with probability 0.5, give a mean of 10 but a variance of only 5. A Poisson count has no ceiling, while richness has one, because each species can only count once.

*What does it do to your results?* The model assumes more noise than there is, so **standard errors and CIs are too wide**. The results are conservative: they err on the cautious side. To be sure the rankings didn't depend on this, you **refit all eight models with a generalized Poisson distribution** (in glmmTMB), which allows variance below the mean ([[Project Deep Dive 06 - Checking the Models#6.4 The generalized Poisson check|Deep Dive 6.4]]). It estimated variance-to-mean ratios of 0.74 and 0.78 and gave **the same rankings** (M3c w = 0.99; focal M3a 0.64 and M1 0.21). Its AICc was also lower than the Poisson version (1,877.8 vs 1,891.1 for M3c), which confirms the underdispersion is real. A negative binomial model would not help, because it can only handle *over*dispersion ([[Poisson vs Negative Binomial]], [[What to do about overdispersion]]).

**2. Residual shape: DHARMa.** DHARMa simulates many fake data sets from the fitted model (your script uses 250) and asks where each real observation falls among them ([[Project Deep Dive 06 - Checking the Models#6.5 DHARMa simulated residuals|Deep Dive 6.5]]). If the model is right, those positions ("scaled residuals") are spread evenly between 0 and 1 ([[DHARMa Simulated Residuals]], [[Residual Tests in DHARMa]]). Your residuals bunched toward the middle, which is underdispersion again (uniformity test p = 0.11 for all species, 0.017 for focal). The quantile test against predicted values also flagged a **hump-shaped pattern for all species**: the model over-predicts at low and high predicted values and under-predicts in the middle. That hints at a curved relationship the straight-line model doesn't capture. A smooth term in a GAM would be the fix ([[Generalized Additive Model]]).

**3. Spatial autocorrelation: Moran's I.** Nearby points might share unmeasured conditions, so their residuals could be alike ([[Spatial Autocorrelation]], [[Moran's I]], [[Project Deep Dive 06 - Checking the Models#6.6 Spatial autocorrelation and Moran’s I|Deep Dive 6.6]]). Moran's I for the residuals was **0.050** (all) and **0.042** (focal), against an expected value of −0.003 if there were no pattern. Both were significant (p < 0.001), but the effect is small: with 376 points even a tiny pattern is detectable ([[Statistical vs Biological Significance]]). Most of it is among nearby points within the same property, since neighbours are usually about 400 m apart while properties are 18 to 164 km apart. Positive autocorrelation makes CIs slightly **too narrow**, which partly offsets underdispersion making them too wide. The proper fix would be a spatial smooth of the point coordinates ([[Spatial Smooths]], [[Hierarchical GAM]], [[Why residual autocorrelation can mean a missing covariate]]).

All 16 models converged, with no singular fits ([[Project Deep Dive 06 - Checking the Models#6.7 Convergence and singular fits|Deep Dive 6.7]]).

> **Say it back:** Underdispersion and spatial autocorrelation push your confidence intervals in opposite directions. Which way does each push, and why?

### 1.9 Limitations, in order of importance

*Deep Dive: [[Project Deep Dive 09 - Limitations Honestly|Deep Dive Part 9]], which also says what each limitation could do to the results.*

1. **Detection is imperfect.** Your richness counts *detected* species, so some species present at a point are missed. Three visits reduce this but don't remove it: most species found at a point were detected on only one of its three visits ([[Project Deep Dive 03 - From Raw Records to One Row per Point#3.6 How much does a single visit miss?|Deep Dive 3.6]]). If detection itself changes with habitat or conditions, part of a "habitat effect" could be a "detection effect". The 17% drop per step of wind shows that detection conditions matter. **Occupancy models** estimate detection directly from the repeat visits, and Dr. Roberts calls them the "gold standard" for habitat associations of unmarked animals ([[Imperfect Detection]], [[Why observed richness is not true richness]], [[Occupancy Model]], [[Multi-species Occupancy Model]], [[Project Deep Dive 12 - Advanced Topics and Next Steps#12.1 Detection and occupancy models|Deep Dive 12.1]]).
2. **Property is confounded with year, dates and partly with observers.** Each property was surveyed in only one year, so a property difference could be a year difference. Camp Robinson was surveyed in mid-May, when migrants may still pass through and breeding birds sing more, which could inflate its richness. So the *remaining* property differences can't be interpreted ([[Why site and year cannot be separated]], [[Confounding]], [[Observer Effects]], [[Project Deep Dive 02 - How the Data Were Collected#2.5 What is tangled up with what|Deep Dive 2.5]], [[Project Deep Dive 04 - Statistics from the Ground Up#4.17 Confounding: what the random intercept can and cannot do|Deep Dive 4.17]]).
3. **Only five properties**, so σ²_property, and the "about half" built from it, are rough.
4. **Underdispersion** (handled by the generalized Poisson check) and **weak spatial autocorrelation** (not modelled).
5. **Possible nonlinearity** (the hump in the all-species residuals).
6. **Habitat maps are from 2022** but were applied to the 2023 surveys too. This assumes tree cover changed little in one year.
7. **Richness ignores abundance.** It counts each species once, so it can't show whether habitat changes how many individuals are present.
8. **Observational data.** These are associations, not experiments. Habitat is linked to richness, but the study can't prove that trees *cause* the drop ([[Correlation vs Causation]], [[Observational vs Experimental Study]]). Berry et al. (2026) and Thompson et al. (2014) supply the mechanism.

**Next steps, as you wrote them** ([[Project Deep Dive 12 - Advanced Topics and Next Steps|Deep Dive Part 12]]): a multi-species occupancy model (as Berry et al. 2026 did), a Bayesian version that gives full uncertainty for the property variance, a hierarchical GAM with a spatial smooth and smooth habitat terms, and surveys of the same properties in more than one year.

### 1.10 What changed since the Report, and why (have this ready)

*Deep Dive: [[Project Deep Dive 11 - How the Project Changed and Why|Deep Dive Part 11]].*

In the Report, each visit was the sampling unit, and the property-plus-habitat model was built from the winner of an earlier comparison. Some habitat-only models also left property out, which treated points on the same property as independent. Following feedback, you now combine the three visits per point, include a property random intercept in every model, and compare one set of eight models chosen in advance. The answer is, in your words, "more modest but more trustworthy": habitat matters, the best model is clear for all species but not for focal species, and the property question is answered by how much variation habitat removes.

### 1.11 The explain-it-back test for the whole project

Close everything and answer these aloud. If you can answer all ten, you are ready.

1. What is spatial covariance, and what do negative and near-zero values mean?
2. What were H1 and H2, and what result would have supported each?
3. Why is one point, not one visit, a single observation?
4. Why Poisson, and why a log link?
5. What is a rate ratio? Interpret 0.94 and 0.65.
6. What does the property random intercept do, and how did you use σ²_property to test H1 vs H2?
7. How does AICc pick a model, and why did you also check CIs?
8. What were the three main findings?
9. What is underdispersion, why does richness show it, and what did you do about it?
10. What is the biggest limitation, and what would you do next?

---

## Part 2. The reading list, in order, tied to the paper

Start each block with the **Deep Dive part**, which teaches it with your own data. Use the **concept notes** under it only when a word or idea in the Deep Dive is unclear. ★ marks the concept notes most worth reading if you have time.

**A. Introduction and hypotheses (the ecology)**
- Deep Dive: [[Project Deep Dive 00 - The Whole Project on One Page|Deep Dive Part 0]], then [[Project Deep Dive 01 - The Ecology Behind the Question|Deep Dive Part 1]]
- Concept notes: ★ [[Why grassland birds avoid trees]], ★ [[Spatial Covariance]], ★ [[Why negative spatial covariance marks a tree-grass boundary]], ★ [[Why all-species and focal-species richness can disagree]], [[Grassland Bird Decline]], [[Edge Effects]], [[Grassland Core Habitat]], [[Focal Species]], [[Area Sensitivity]], [[Why site identity is a weak test of a habitat hypothesis]]

**B. Methods: data**
- Deep Dive: [[Project Deep Dive 02 - How the Data Were Collected|Deep Dive Part 2]], then [[Project Deep Dive 03 - From Raw Records to One Row per Point|Deep Dive Part 3]]
- Concept notes: ★ [[Point Count Survey]], ★ [[Repeat-Visit Design]], ★ [[Species Richness]], ★ [[Pseudoreplication]], ★ [[Why the window size is a choice of scale]], ★ [[Standardizing]], [[Sampling Unit]], [[Why exclude fly-overs]], [[Complete-Case Analysis]], [[Flood Masking]]

**C. Methods: statistical analysis (the core of the talk)**
- Deep Dive: [[Project Deep Dive 04 - Statistics from the Ground Up|Deep Dive Part 4]], then [[Project Deep Dive 05 - Choosing Among Models with AICc|Deep Dive Part 5]]
- Concept notes: ★ [[Why Poisson instead of linear regression for richness]], ★ [[Log Link]], ★ [[Rate Ratio]], ★ [[Random Intercept]], ★ [[Partial Pooling]], ★ [[How Many Levels for a Random Effect]], ★ [[Why include wind and sky]], ★ [[Why build the candidate model set before seeing the data]], ★ [[AIC]], ★ [[AICc]], ★ [[Akaike Weight]], ★ [[Uninformative Parameters]], [[Poisson Distribution]], [[Interpreting Poisson Coefficients]], [[GLMM]], [[Variance Components]], [[Fixed vs Random Effects]], [[Why use a random effect instead of a fixed effect]], [[Collinearity]], [[Spearman Rank Correlation]], [[Delta AIC]], [[Evidence Ratio]], [[Model Ranking Tables]], [[Null Model]], [[Wald Confidence Interval]], [[Wald, Profile and Bootstrap Intervals]]

**D. Results and model checks**
- Deep Dive: [[Project Deep Dive 06 - Checking the Models|Deep Dive Part 6]], then [[Project Deep Dive 07 - Every Result Explained|Deep Dive Part 7]]
- Concept notes: ★ [[Underdispersion]], ★ [[DHARMa Simulated Residuals]], ★ [[Moran's I]], [[Residual Tests in DHARMa]], [[Spatial Autocorrelation]], [[Statistical vs Biological Significance]]

**E. Discussion: meaning, limitations and next steps**
- Deep Dive: [[Project Deep Dive 08 - What the Results Mean|Deep Dive Part 8]], [[Project Deep Dive 09 - Limitations Honestly|Deep Dive Part 9]], [[Project Deep Dive 11 - How the Project Changed and Why|Deep Dive Part 11]], then [[Project Deep Dive 12 - Advanced Topics and Next Steps|Deep Dive Part 12]] if you have time
- Concept notes: ★ [[Why observed richness is not true richness]], ★ [[Occupancy Model]], ★ [[Why site and year cannot be separated]], [[Imperfect Detection]], [[Detection Probability]], [[Multi-species Occupancy Model]], [[Occupancy vs Abundance vs Richness]], [[Confounding]], [[Observer Effects]], [[Breeding Season Timing]], [[Hierarchical GAM]], [[Spatial Smooths]], [[Why residual autocorrelation can mean a missing covariate]], [[Correlation vs Causation]]

**Only if someone asks about your code:** [[Project Deep Dive 10 - The R Code Line by Line|Deep Dive Part 10]] explains both R scripts line by line.

**Source notes, if someone cites a paper at you:** [[Berry et al. 2026]], [[Roberts et al. 2025]], [[Harrison et al. 2018]], [[Bolker et al. 2009]], [[Johnson and Omland 2004]], [[Tredennick et al. 2021]], [[Anderson and Burnham 2002]], [[Hurlbert 1984]], [[Zuur et al. 2010]], and the full list in [[Project Deep Dive 15 - References|Deep Dive references]].

---

## Part 3. Day-by-day plan (Sunday Nov 29 to Thursday Dec 3)

About 10 hours in total. Each day ends with a short "say it back" check, because explaining out loud is what you'll do on Thursday.

**Sunday evening (about 1.5 h): the big picture**
- Read [[Project Deep Dive 00 - The Whole Project on One Page|Deep Dive Part 0]] and Part 1, sections 1.1 to 1.4, of this guide (40 min).
- Read your paper once, start to finish, with a pen. Mark every sentence you couldn't explain to a friend (30 min).
- Learn the 60-second story (1.1) until you can say it without looking (20 min).

**Monday (about 3 h): the data and the model**
- Deep Dive [[Project Deep Dive 03 - From Raw Records to One Row per Point|Deep Dive Part 3]] (skim the tables) and [[Project Deep Dive 04 - Statistics from the Ground Up|Deep Dive Part 4]], sections 4.4 to 4.17. Skip 4.1 to 4.3 if mean and variance already feel easy (90 min).
- Part 1, sections 1.5 and 1.6, of this guide, then Deep Dive [[Project Deep Dive 05 - Choosing Among Models with AICc|Deep Dive Part 5]] (50 min).
- Do two calculations by hand: the 14 → 10 species and the 1.2 → 0.35 focal species. If your numbers match, you understand rate ratios (15 min).
- Answer self-test Q3 to Q8 in the Deep Dive, then say back questions 1 to 7 of 1.11 (25 min).

**Tuesday (about 2.5 h): results, checks, slides**
- **Go to class.** Tuesday Dec 1 is also a presentation day. Watch what Dr. Roberts asks the other students and note any question that could apply to you. This is the best preparation for your own Q&A.
- Deep Dive [[Project Deep Dive 06 - Checking the Models|Deep Dive Part 6]], [[Project Deep Dive 07 - Every Result Explained|Deep Dive Part 7]], [[Project Deep Dive 08 - What the Results Mean|Deep Dive Part 8]], [[Project Deep Dive 09 - Limitations Honestly|Deep Dive Part 9]] and [[Project Deep Dive 11 - How the Project Changed and Why|Deep Dive Part 11]], plus sections 1.7 to 1.10 of this guide (75 min).
- Build the slides from Part 5, reusing your three paper figures (60 min).
- Answer self-test Q9 to Q13, then say back questions 8 to 10 of 1.11 (15 min).

**Wednesday (about 2.5 h): rehearse**
- Run the full talk with a timer **three times**. Aim for 6 minutes, so nerves don't push you past 7. If you run over, cut words, not slides (60 min).
- Drill Part 4 out loud: the Top 12 twice, then the rest once. Star any answer you fumbled and drill it again (60 min).
- Ideal if possible: present once to a friend, or record yourself and listen back (20 min).
- Read Part 6 before bed (10 min).

**Thursday morning (20 min)**
- Read Part 6 once, say the 60-second story once, and run slides 6 to 8 (the results) once.

---

## Part 4. Q&A bank

You have about **2 minutes** for questions, so expect 1 to 3, very likely from Dr. Roberts. Keep each answer to about 20 to 30 seconds, with this shape: **a direct answer, then one reason or number, then a limitation or next step.** If you don't know, say so honestly and bridge to what you do know: "I didn't test that directly, but what I can say is ...". More practice answers are in the Deep Dive's self-test ([[Project Deep Dive 14 - Answers to the Self-test Questions|Deep Dive Part 14]]).

### Top 12 most likely (drill these first)

**1. "Your richness counts don't account for imperfect detection. Why not use an occupancy model?"** *(Dr. Roberts wrote this on your draft, so it's the most likely question.)*
"You're right, richness here is detected species, not true species. Combining three visits reduces missed species, and every model includes wind and sky. Wind clearly mattered. But my models don't estimate detection directly. A multi-species occupancy model would, using the three visits as a detection history for each species, and it can estimate true richness too. That's the clear next step. Reassuringly, Berry et al. 2026 used that kind of model on these data and also found that the focal species avoid tree-grass boundaries, so my tree result agrees with the detection-corrected analysis."

**2. "Why is property a random effect with only five levels?"**
"Five is about the minimum usually recommended (Harrison et al. 2018). The fit wasn't singular, so the variance was estimable. The random intercept's main job is to stop points on the same property from counting as independent evidence about habitat, and that works even with few levels (Oberpriller et al. 2022). What's imprecise is the variance itself, so I treat the 'about half' figure as a rough guide. A Bayesian version would give its full uncertainty."

**3. "Why not just use property as a fixed effect?"**
"A fixed effect would also control for property, but then I couldn't answer my second question: how much of the difference among properties habitat accounts for. With a random intercept, σ²_property measures that difference directly, so I can watch it shrink, by 52% and 58%, when habitat is added. The random intercept also partially pools properties toward the average, which is sensible when Camp Robinson has only 35 points."

**4. "Why Poisson and not negative binomial?"**
"Negative binomial only handles counts that are *more* variable than Poisson. Mine were *less* variable, with dispersion ratios of 0.73 and 0.61. That makes the Poisson intervals conservative, too wide rather than overconfident. To check the rankings weren't an artifact, I refit all eight models with a generalized Poisson, which allows less variation, and got the same rankings."

**5. "Why would richness be underdispersed?"**
"Because richness is a sum of yes/no outcomes, one per species, and each species can only count once. A common species found almost everywhere adds nearly one to the mean but almost nothing to the variance. So richness has a soft ceiling, unlike a Poisson count, and naturally varies less than its mean."

**6. "What does spatial covariance actually measure, and why is negative good for all species?"**
"It's the covariance between tree cover and grass cover across the pixels of a window. Strongly negative means grass and trees sit in separate zones, so a tree-grass boundary runs through the window. Near zero means no boundary. Negative isn't 'good' in itself. All-species richness is higher at edges because edges add woodland birds to the grassland community."

**7. "Why did the largest window work best for all species?"**
"The 65.61 ha window is 810 m across, so it reaches about 400 m from the point. That's the same distance birds were counted to, so the window roughly matches the area the count sampled. Support rose steadily from the smallest to the largest window, which suggests that woodland several hundred metres away shapes the overall community."

**8. "For focal species, is the small-scale spatial covariance effect real?"**
"The evidence is weak. The model with it, M3a, beat cover-only by just 1.8 AICc units, and its rate ratio CI, 0.99 to 1.34, touches 1. The 0.81 ha values are also strongly skewed, with a few extreme points. So I don't lean on it. Both variables describe trees within about 50 m, and focal richness only ranges from 0 to 4, so there may not be enough information to separate them. Tree cover is the clear focal result: 35% fewer focal species per SD."

**9. "Could the remaining property differences be real management effects?"**
"They could be, but I can't tell. Each property was surveyed in only one year, on different dates, and partly by different observers. Camp Robinson, for example, was surveyed in mid-May, when migrants may still be around and birds sing more. So the remaining property effects are confounded with year, date and observer. Surveying the same properties in several years, with observers rotated, would separate them."

**10. "How do you know habitat 'explained' property differences?"**
"I compared σ²_property, the spread of property baselines, in the null model and in the best habitat model. It fell from 0.017 to 0.008 for all species and from 0.216 to 0.090 for focal species, about half each time. You can see it in the property effects: Bald Knob's focal advantage fell from about × 1.9 to × 1.4 once tree cover was in the model."

**11. "Your residuals were spatially autocorrelated. Doesn't that invalidate the results?"**
"It's weak: Moran's I was 0.05 against an expected −0.003. It's significant mostly because 376 points can detect a tiny pattern. Positive autocorrelation makes intervals slightly too narrow, which partly offsets underdispersion making them too wide. The effects I emphasize have CIs well away from 1. The proper fix would be a spatial smooth in a hierarchical GAM."

**12. "What should a manager take from this?"**
"Don't use total bird richness as the target for grassland conservation. Points near tree-grass edges have the most species, but the six declining grassland specialists drop sharply with tree cover. Reducing trees inside grassland patches may lower total richness while improving conditions for the birds that need help. Protecting the open cores that remain fits the habitat these species used."

### Methods details

**"Why combine the three visits instead of modelling visits with a random effect for point?"**
"Visits to the same point aren't independent, so treating each as its own observation is pseudoreplication. Combining them makes the point the sampling unit, removes that dependence at its root, and gives a fuller count of the community: a single visit found 6 species on average, three visits found 11. The cost is that visit-level weather gets averaged, and the visit-by-visit information an occupancy model would use is collapsed. In the Report, the point random intercept was also estimated at zero for all species, so those fits were singular."

**"Why AICc instead of p-values or likelihood ratio tests?"**
"I had several competing hypotheses, including non-nested ones like the three window sizes, which likelihood ratio tests can't compare. AICc ranks them all on one scale by balancing fit against complexity. I still checked the 95% CIs, so that an uninformative parameter couldn't count as support."

**"Why AICc rather than AIC?"**
"AICc corrects for small samples. With 376 points and at most 7 parameters, n/K is about 54 and the correction is at most 0.3 units, so both give the same ranking. AICc is the safe default."

**"What does a weight of 0.97 mean?"**
"Given these eight models and these data, M3c carries 97% of the support, so it is almost certainly the best model *in the set*. That doesn't make it the true model, only the best of the ones I compared. Its nearest rival is 8.4 units behind, about 66 to 1."

**"Why didn't you average models?"**
"For all species there was nothing to average: M3c has 97% of the weight. For focal species, M3a and M1 share the support, but both give essentially the same tree-cover effect (0.65 vs 0.63). Averaging would mostly shrink the weak spatial covariance coefficient, which I already treat as uncertain."

**"Why were wind and sky in every model?"**
"They affect detection, not habitat. Holding them in every model means each comparison is 'habitat, with weather held equal'. Wind mattered: about 17% fewer species detected per step of the wind code. Wind can't change which species live at a point overnight, so that drop is birds being missed."

**"How did you check for collinearity?"**
"With Spearman correlations. The three window sizes were correlated (0.47 to 0.76), so no model has more than one. Spatial covariance and the two cover variables were only weakly correlated (|ρ| ≤ 0.39), and tree and scrub cover were almost unrelated (−0.02), so they share models safely."

**"Why Spearman rather than Pearson?"**
"Spearman uses ranks, so skew and outliers don't throw it off. Spatial covariance has a big pile of values near zero and a long negative tail."

**"Why standardize the covariates?"**
"Their units are wildly different: covariance units versus percent cover. Standardizing puts every effect on a 'per standard deviation' scale so they can be compared, it makes the intercept describe a point with average habitat, and it helps the model fit. Table 3 converts each SD back: 243 covariance units at 65.61 ha, 35 percentage points of tree cover and 20 of scrub."

**"Why Wald confidence intervals?"**
"They're the standard quick interval: the estimate ± 1.96 standard errors on the log scale, then exponentiated. With 376 points they should be close to profile intervals. Profile or bootstrap intervals would be more exact, especially for the property variance."

**"What happened to the 40 points you dropped? Could that bias things?"**
"39 were flood-masked, so the satellite product has no cover values there, and 2 lacked land cover (one point lacked both). AICc needs every model fitted to the same rows, so I used the 376 complete points. Holla Bend lost the most, 22 of its 84 points. The results describe the non-flooded points, so wetter points are under-represented."

**"Why average the sky code when it's categorical?"**
"Higher codes mean poorer viewing, so the mean works as a rough ordered index. It had no clear effect on either response, so this choice doesn't drive any conclusion."

**"Could observer be a random effect?"**
"Observers changed between visits and are partly tied to properties: only one observer surveyed all five. After combining visits there isn't one observer per point. In an occupancy model, observer would belong in the detection part of the model."

**"Did roadside versus off-road points matter?"**
"I didn't model it. 212 of the 376 points were roadside. It's in the data and would be a sensible detection covariate to explore, since roads add noise and edges."

**"How did you compute Moran's I?"**
"With DHARMa's spatial test on the scaled residuals, using inverse-distance weights from each point's coordinates. The distances came from longitude and latitude as flat coordinates, which slightly stretches east-west distances, but a check with Pearson residuals gave the same Moran's I to two decimals in kilometres as in degrees."

### Results and interpretation

**"What does a rate ratio of 0.94 mean?"**
"For each standard deviation increase in spatial covariance at 65.61 ha, which is 243 units, expected all-species richness is multiplied by 0.94, so 6% fewer species. Across the observed range that's about 14 species at the strongest edges down to about 10 where trees and grass aren't separated."

**"Why does all-species richness go up with tree cover but focal richness goes down?"**
"Trees add woodland and edge species, so the total rises. Grassland specialists avoid trees, which bring predators, cowbirds and perches for hawks and break up open space, so focal richness falls. It's the same habitat feature seen from two points of view."

**"Why is Bald Knob lowest in all species but highest in focal species?"**
"Bald Knob is the most open property, with about 15% tree cover on average, so few woodland and edge birds add to the total, while open ground suits species like Dickcissel. One caution: near-zero spatial covariance only means 'no boundary'. A treeless crop field scores zero too, and part of Bald Knob is cropland, so 'near zero' is a grassland core only if the open ground is grass."

**"Is the hump in the all-species residuals a problem?"**
"It suggests at least one relationship is curved rather than straight on the log scale. I didn't add a quadratic after seeing the residuals, because that would mean building the model from the data. The planned fix is smooth terms in a GAM, which let the data show the shape."

**"If removing trees lowers species richness, isn't that bad for biodiversity?"**
"Biodiversity isn't just the number of species. The extra species at wooded edges are mostly common woodland and shrubland birds, while the six focal species are declining grassland specialists. Removing trees from grassland may lower the total but help the species of conservation concern."

**"What was your biggest surprise?"**
"How strongly the best spatial scale differed between the groups, the largest window for all species and the smallest for focal species, and how clearly the two groups responded to trees in opposite directions."

**"Why are your results more cautious than your Project Report?"**
(Use 1.10.) "The Report built its combined model from the winner of an earlier step, and some models ignored the clustering of points within properties, which inflated the support. Fixing both gave a more modest but more trustworthy answer."

### What Dr. Roberts' comments mean for Thursday

| His comment | What it means for Thursday |
|---|---|
| "Great job responding to the feedback!" (on the Report to Final changes) | Have 1.10 ready in two sentences in case he asks what changed. |
| Occupancy is the "gold standard", and richness doesn't account for imperfect detection | Expect Question 1 above. Answer it confidently, mention Berry et al. 2026, and present it as the next step, not a weakness you're hiding. |
| "Save your due diligence in the code and only mention the method you landed on" (about the generalized Poisson refit) | In the talk, present only the final model. Put the generalized Poisson check on a backup slide and mention it only if asked about dispersion. |
| A suggested topic sentence: "Tree-grass boundary strength at 65.61 ha, percent tree cover, and percent shrub cover best explained patterns in all-species richness." | Title every results slide with an **ecological** sentence, not a model name. "M3c had w = 0.97" goes in the body of the slide. |
| "This is very interesting!" (on the 65.61 ha scale result) | Give the scale result its own moment on a slide, with the 400 m explanation. |

---

## Part 5. Slide outline with speaking script (about 6 to 7 minutes)

Ten slides plus a title slide and backups. The times add up to 410 seconds, just under 7 minutes, so treat them as upper limits. Methods and Results (slides 4 to 8) take most of it, as the syllabus asks. The script lines are suggestions: say them in your own words.

**Slide 0. Title (5 s).** "Habitat, not property, explains grassland bird richness in Arkansas." Your name, the course and the date.

**Slide 1. Why it matters (35 s).** A simple picture of open prairie vs prairie with a tree line, plus one line on the decline (Rosenberg et al. 2019).
*Say:* "Grassland birds have declined faster than almost any other group of North American birds since 1970, largely because of habitat loss and trees and shrubs spreading into open grassland. Many grassland specialists avoid trees and the edges they create. Berry and colleagues showed that six declining grassland species here in Arkansas avoided tree-grass boundaries and did best in grassland cores. They found those cores with spatial covariance, a satellite measure of how tree and grass cover are arranged around a point."

**Slide 2. Spatial covariance in one picture (30 s).** Figure 1.1 from [[Project Deep Dive 01 - The Ecology Behind the Question#1.6 Spatial covariance: measuring whether trees and grass are separated|Deep Dive 1.6]], or the two 4-pixel windows from section 1.2, with "negative = boundary, near zero = core".
*Say:* "Here is that measure in one picture. Take a small window of satellite pixels around a point. In a boundary window, wherever grass cover is high, tree cover is low, and the other way round, so the covariance is strongly negative. In an open core, tree cover is near zero everywhere, so it never varies, and the covariance is near zero. So negative means an edge, and near zero means a core."

**Slide 3. Question and hypotheses (40 s).** H1 vs H2 with their predictions. Two responses: all species and the six focal species, with small photos or names.
*Say:* "The five properties differ in management, survey year, dates and observers, so a difference among properties doesn't tell you why richness differs. So I asked how much of the variation is explained by the habitat around each point, and how much of the difference among properties habitat accounts for. If properties still differ a lot after habitat is in the model, that supports H1, property identity. If habitat absorbs most of the difference, that supports H2, local habitat. I also predicted opposite responses: more species overall near edges, fewer specialists near trees."

**Slide 4. Data (40 s).** The point map (Figure 2.1 in [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks|Deep Dive 2.6]]) or a list of the five properties, with 376 points and 3 visits combined per point. Cumulative richness: all species 3 to 22 (mean 11.3), focal 0 to 4 (mean 0.97). Covariates: spatial covariance at three window sizes, tree and scrub cover within 50 m, mean wind and sky.
*Say:* "The data are point counts from 2022 and 2023: 376 points, each visited three times. I combined the three visits into one count per point, the number of species detected on the ground across all three, so repeat visits aren't treated as independent data. Birds seen only flying over were excluded. All-species richness ranged from 3 to 22, with a mean of about 11; focal richness ranged from 0 to 4, with a mean of about 1. For habitat I used spatial covariance at three window sizes, plus tree and scrub cover within 50 metres of the point."

**Slide 5. Model and candidate set (60 s).** The model in words plus Table 1.
*Say:* "Richness is a count, so I used Poisson models with a log link, which means each effect multiplies richness by a rate ratio. A rate ratio of 0.9, for example, means 10% fewer species per standard deviation of that variable. Every model has a random intercept for property, so points on the same property aren't treated as independent, plus mean wind and sky for detection conditions. I wrote eight models down in advance: property only, cover only, spatial covariance at each of three scales, and covariance plus cover at each scale. I compared them once with AICc, which is AIC corrected for sample size, where lower is better. And I checked that each effect's confidence interval excluded 1, so an uninformative variable couldn't sneak in."

**Slide 6. Results 1: which model wins (55 s).** Title: *"Tree-grass boundary strength at 65.61 ha, tree cover and shrub cover best explained all-species richness."* A simplified Table 2 showing ΔAICc only, or Figure 5.1 from [[Project Deep Dive 05 - Choosing Among Models with AICc#5.6 ΔAICc and Akaike weights|Deep Dive 5.6]], with the best rows highlighted.
*Say:* "Habitat beat the property-only model by about 30 AICc units for all species and 43 for focal species, which is overwhelming support. For all species, the largest window won clearly, with 97% of the weight, and support rose steadily with window size. That 810-metre window reaches about 400 metres from the point, the same distance birds were counted to. For focal species, every model with tree cover was more than 30 units ahead of every model without it. The smallest window ranked first, but the cover-only model was within 2 units, so the focal result is really about tree cover, not boundary strength."

**Slide 7. Results 2: opposite responses (60 s).** Title: *"All species gain at edges; grassland specialists lose with trees."* Your Figure 3, or Figure 2 if time is tight.
*Say:* "Here are the effects from the best models. All-species richness was 6% lower per SD of spatial covariance, so it was highest at strong tree-grass edges, falling from about 14 species to 10 across the range. Tree and scrub cover each added about 5%. Focal richness did the opposite: 35% lower per SD of tree cover, from about 1.2 species with no trees nearby to about 0.35 under full tree cover. All of these intervals exclude 1. Wind also cut detected richness by 17% per step, which is why it's in every model. So the two groups move in opposite directions with trees, just as predicted."

**Slide 8. Results 3: property differences (30 s).** Title: *"Habitat accounts for about half of the differences among properties."* Show σ²_property: 0.017 → 0.008 (−52%) for all species and 0.216 → 0.090 (−58%) for focal species. Figure 4.4 from [[Project Deep Dive 04 - Statistics from the Ground Up#4.13 Partial pooling: how the property effects are estimated|Deep Dive 4.13]] makes this visual.
*Say:* "Adding habitat roughly halved the variance among properties, which supports H2 over H1. Even so, some difference remains: after habitat, focal richness was about 44% higher than at a typical property at Bald Knob and 35% lower at Holla Bend. Those leftover differences can't be interpreted, because property is tangled up with survey year, dates and observers."

**Slide 9. Checks and limitations (35 s).** Three bullets: underdispersion (intervals conservative, and an alternative distribution gave the same ranking), weak spatial autocorrelation, and detection not modelled, with occupancy as the next step.
*Say:* "Three checks. The counts were less variable than Poisson assumes, which makes my intervals conservative, and a generalized Poisson refit, which allows that, gave the same model ranking. There was weak spatial autocorrelation in the residuals. Most importantly, richness here is detected species, not true species. A multi-species occupancy model would separate detection from presence, and that's my next step."

**Slide 10. Take-home (20 s).** Title: *"Total richness is the wrong target for grassland conservation."*
*Say:* "The richest points were generally not the best for grassland specialists, so total richness is the wrong target. Reducing trees inside grassland may lower total richness while helping the birds that are actually declining. If you manage for those birds, measure success with them. Thank you."

**Backup slides (show only if asked):** the full Table 2 with AICc and weights; Table 3 with rate ratios; DHARMa plots (Figures 6.2 and 6.3 in [[Project Deep Dive 06 - Checking the Models#6.5 DHARMa simulated residuals|Deep Dive 6.5]]) and the generalized Poisson refit; what changed from the Report (1.10); how the three windows map onto the ground.

**Delivery tips.** Speak at about 140 words per minute. The script is about 840 words, about 6.0 minutes at that pace, which leaves room for pauses and for pointing at each figure inside the 7-minute limit. Time one full run-through out loud: if you land under 5 minutes, slow down on slides 6 and 7; if you pass 7, trim slide 3. Point at the figure as you describe it. When a question comes, pause one second, repeat the question in your own words, then answer in the three-part shape.

---

## Part 6. Numbers to know cold (one page)

| Thing | Number |
|---|---|
| Data | 7,742 records, 89 species, 416 points → **376 complete points**; 88 species on the ground |
| Points per property | BK 94, CR 35, DC 93, HB 62, HO 92 |
| Years | BK, DC and HO in 2022 (Jun 6 to Jul 12); CR in 2023 (May 16 to 22); HB in 2023 (Jun 1 to 9) |
| Visits | 3 per point, combined; 6.0 species per single visit vs 11.3 over three |
| All-species richness | 3 to 22, mean **11.3**; lowest BK 9.0, highest CR 14.4 |
| Focal richness | 0 to 4, mean **0.97**; highest BK 1.64, lowest HB 0.35; most widespread: Dickcissel (149 points), Bobwhite (130) |
| All vs focal correlation | Spearman ρ = **−0.21** |
| Window sizes | 3×3, 9×9 and 27×27 pixels of 30 m = **0.81, 7.29 and 65.61 ha** (90, 270 and 810 m across) |
| Scale correlations | ρ = 0.47 to 0.76; covariance vs cover \|ρ\| ≤ 0.39 |
| Within-property variance/mean | 0.61 to 0.70 at four properties, 1.59 at Bald Knob |
| Best models | All species **M3c** (w = 0.97); focal **M3a** (w = 0.58) ≈ **M1** (ΔAICc 1.8, w = 0.24) |
| Habitat vs property-only | ΔAICc **29.5** (all), **42.7** (focal) |
| AICc worked example | M3c: log L −938.385, K 7 → AICc 1,891.07; M0: log L −956.212, K 4 → 1,920.53 |
| All species, M3c | covariance **0.94**, tree **1.05**, scrub **1.05**, wind **0.83**, sky 1.05 (no clear effect) |
| Focal, M3a | tree **0.65** (0.56 to 0.75), same in M1 (0.63); covariance 1.15 (0.99 to 1.34, weak) |
| Per 1 SD | 243 (65.61 ha) and 132 (0.81 ha) covariance units; tree 35 points; scrub 20 points |
| Predicted ranges | all species ~14 → ~10 across covariance; focal ~1.2 → ~0.35 from 0 to 100% tree cover |
| Average point | about 11.3 species at average conditions; 11.8 on calm, clear mornings (intercept 2.470) |
| σ²_property | all 0.017 → 0.008 (**−52%**); focal 0.216 → 0.090 (**−58%**) |
| Remaining property effects | all: −11% (BK) to +11% (CR); focal: −35% (HB) to +44% (BK) |
| Dispersion ratios | **0.73** (all), **0.61** (focal); generalized Poisson 0.74 and 0.78, same rankings |
| DHARMa uniformity (KS) | p = 0.11 (all), 0.017 (focal); hump in all-species residuals |
| Moran's I | **0.050** (all), **0.042** (focal), expected −0.003, p < 0.001 |
| Software | R; lme4 `glmer()` with the bobyqa optimizer; MuMIn (AICc); performance and DHARMa (checks); glmmTMB (generalized Poisson) |

---

## Connections
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **The textbook for your project:** [[Project Deep Dive 00 - The Whole Project on One Page|Deep Dive Part 0]] to [[Project Deep Dive 15 - References|Deep Dive references]]
- **The paper's source notes:** [[Berry et al. 2026]], [[Roberts et al. 2025]]
- **Course requirements:** [[Final Project]]
- **The October version of the project, for history:** [[MOC 23 - Grassland Bird Richness Project|MOC - Grassland Bird Richness Project]]

## Flashcards

Your richness counts don't account for imperfect detection. Why not an occupancy model?
??
Richness here is detected species. Three visits and wind/sky reduce the problem but don't estimate detection. A multi-species occupancy model would, and it can estimate true richness. It's the next step. Berry et al. 2026 used one on these data and also found the focal species avoid tree-grass boundaries.
++++

Why is property a random intercept with only five levels?
??
Five is about the minimum recommended (Harrison 2018), and the fit wasn't singular. Its main job, stopping points on a property counting as independent, works with few levels. The variance itself is imprecise, so the "about half" figure is a rough guide; a Bayesian model would give its full uncertainty.
++++

Why not property as a fixed effect?
??
Then σ²_property wouldn't exist, and you couldn't measure how much of the among-property difference habitat removes (52% and 58%). The random intercept also partially pools small properties like Camp Robinson (35 points) toward the average.
++++

Why Poisson and not negative binomial?::The counts were underdispersed (0.73 and 0.61), and negative binomial only handles overdispersion. A generalized Poisson refit, which allows underdispersion, gave the same rankings.

Why is species richness underdispersed?::It's a sum of yes/no outcomes, one per species, each counted once. Each adds p to the mean but only p(1 − p) to the variance, so the variance is below the mean.

What does underdispersion do to a Poisson model's confidence intervals?::Makes them too wide, so the results are conservative.

What does strongly negative spatial covariance mean?::Tree and grass cover are separated in the window: a tree-grass boundary runs through it.

Why did the 65.61 ha window fit all-species richness best?::It is 810 m across, reaching about 400 m from the point, the same distance birds were counted to. Support rose steadily with window size.

Is the focal spatial covariance effect at 0.81 ha real?::Weak evidence: M3a beat cover-only M1 by just 1.8 AICc (evidence ratio 2.4), and the rate ratio CI (0.99 to 1.34) touches 1. Tree cover is the clear focal result.

Interpret a rate ratio of 0.65 for tree cover in the focal model.::Each extra SD (35 percentage points) of tree cover within 50 m multiplies expected focal richness by 0.65, which is 35% fewer focal species.

Interpret a rate ratio of 0.94 for spatial covariance at 65.61 ha.::Each SD (243 units) increase multiplies all-species richness by 0.94 (6% fewer), so there are more species where tree-grass boundaries are stronger.

How did you test H1 against H2?::Habitat models vs the property-only model M0 (habitat won by 29.5 and 42.7 AICc), and the drop in σ²_property when habitat was added (52% and 58%).

Why can't the remaining property differences be interpreted?::Each property was surveyed in one year, on its own dates and partly by its own observers, so property is confounded with year, date and observer.

Why combine the three visits at each point?::Visits to one point aren't independent (pseudoreplication). Combining them makes the point the sampling unit and gives a fuller species count (6.0 per visit vs 11.3 over three).

Why are wind and sky in every model?::They affect detection, not habitat, so holding them in every model makes each comparison about habitat with weather held equal. Wind cut detected richness by 17% per step.

Your residuals show Moran's I = 0.05. Is that a problem?::Weak but significant because n = 376. It makes CIs slightly too narrow, partly offsetting underdispersion. The fix would be a spatial smooth in an HGAM.

Why did you also check confidence intervals, not just ΔAICc?::Because a model with one uninformative extra parameter lands within about 2 AICc of a good model (Arnold 2010). If the CI includes 1, the extra term isn't real support.

What should managers take from the project?::Total bird richness is the wrong target. Edges have the most species, but grassland specialists drop sharply with tree cover, so removing trees can lower total richness while helping declining birds.

What changed from the Project Report, and why?::Visits combined per point, a property random intercept in every model, and eight models fixed in advance and compared once with AICc. This removed the stepwise-selection bias and the pseudoreplication behind the Report's weight of 1.00.
