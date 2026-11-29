---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 5"
status: growing
---

# Project Deep Dive 05 - Choosing Among Models with AICc

> [!summary] In plain words
> How AIC and [[AICc]] work, with your models' real log-likelihoods, how K and n are counted, [[Akaike Weight|Akaike weights]] and [[Evidence Ratio|evidence ratios]], the uninformative-parameter trap, and why the eight models were fixed in advance.

← [[Project Deep Dive 04 - Statistics from the Ground Up|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 06 - Checking the Models|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 5. Choosing among models with AICc.*

## 5.1 Why compare models at all

Any data set can be described by many models. A model with more parameters always fits the data in hand at least as well, because it has more freedom to bend toward every quirk. But a model that bends toward the quirks of one sample (**overfitting**) predicts new data badly and describes noise as if it were pattern. The principle of **parsimony** says to prefer the simplest model that explains the data well. [[Model Selection|Model selection]] puts a number on that trade-off between fit and complexity.

## 5.2 Inference with a candidate set chosen in advance

Models are built for different goals: exploration, inference or prediction (Tredennick et al. 2021). Your project is about **inference**: it asks which explanation of richness the data support. For inference, the recommended approach is to write down a small set of **[[Candidate Model Set|candidate models]] in advance**, each representing a hypothesis, fit them all to the same data, and compare them once (Johnson and Omland 2004). Your eight models were specified this way, before looking at which fit best.

## 5.3 AIC from first principles

The **[[AIC|Akaike Information Criterion]]** (AIC) scores each model as

AIC = −2 log L + 2K

where log L is the model’s maximized [[Log-likelihood|log-likelihood]] (Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.9 Likelihood and maximum likelihood|4.9]]) and K is its [[Number of Parameters|number of estimated parameters]].

- **−2 log L** measures lack of fit: the better the model makes the data probable, the smaller it is.

- **2K** is a penalty of 2 points per parameter, so extra parameters must earn their place.

The penalty is not arbitrary. Akaike (1974) showed that AIC estimates how much information is lost when the model is used to approximate the unknown process that really produced the data (the [[Kullback-Leibler Information|Kullback-Leibler information]]). The model with the **lowest AIC** is the one expected to lose the least, which is closely related to [[Predicting New Data|predicting new data]] best. AIC values have no meaning on their own: only differences between models fit to the same response and the same rows of data mean anything.

## 5.4 AICc: the small-sample correction

With limited data, AIC still favors models that are too complex. **AICc** (Hurvich and Tsai 1989) adds a correction that grows when the number of parameters is large relative to the [[Sample Size|sample size]] n:

AICc = AIC + 2K(K + 1) / (n − K − 1)

**Worked example: M3c for all species.** From ModelSelection_Richness.csv, log L = −938.385 and K = 7, with n = 376 points.

| **Step**    | **Calculation**                       | **Result**    |
|-------------|---------------------------------------|---------------|
| Lack of fit | −2 × (−938.385)                       | 1,876.770     |
| Penalty     | 2 × 7                                 | 14            |
| AIC         | 1,876.770 + 14                        | 1,890.770     |
| Correction  | 2 × 7 × 8 / (376 − 7 − 1) = 112 / 368 | 0.304         |
| **AICc**    | 1,890.770 + 0.304                     | **1,891.074** |

The same steps for the [[Null Model|null model]] M0 (log L = −956.212, K = 4) give AIC = 1,920.425, a correction of 40 / 371 = 0.108, and AICc = 1,920.533, exactly the values in the file.

> [!example] In your project
> With 376 points and at most 7 parameters, the corrections are tiny (0.11 to 0.30 units), so AICc and AIC rank your models the same way. Burnham and Anderson (2002) recommend AICc whenever n / K is small (below about 40); here it is about 54 for the largest models. Because AICc approaches AIC as n grows, using it routinely does no harm, and it is what Dr. Roberts asked for after the Project Report.

## 5.5 Counting K and n in your models

**K** counts every estimated parameter: each fixed-effect coefficient, including the intercept, plus the property variance σ<sup>2</sup><sub>property</sub>.

| **Model**     | **[[Fixed Effect\|Fixed effects]]**                                         | **Variance**                     | **K** |
|---------------|-----------------------------------------------------------|----------------------------------|-------|
| M0            | intercept, wind, sky                                      | σ<sup>2</sup><sub>property</sub> | 4     |
| M1            | intercept, wind, sky, tree, scrub                         | σ<sup>2</sup><sub>property</sub> | 6     |
| M2a, M2b, M2c | intercept, wind, sky, one [[Spatial Covariance\|spatial covariance]]              | σ<sup>2</sup><sub>property</sub> | 5     |
| M3a, M3b, M3c | intercept, wind, sky, one spatial covariance, tree, scrub | σ<sup>2</sup><sub>property</sub> | 7     |

The generalized Poisson versions (Section [[Project Deep Dive 06 - Checking the Models#6.4 The generalized Poisson check|6.4]]) each have one more parameter, a [[Dispersion Parameter|dispersion parameter]], so their K values are 5, 7, 6 and 8. The **n** in the AICc correction is the number of observations, 376 points.

## 5.6 ΔAICc and Akaike weights

Two quantities turn AICc values into evidence.

**[[Delta AIC|ΔAICc]]** is each model’s AICc minus the lowest AICc in the set. The best model has Δ = 0.

**Akaike weights** convert the Δ values into the relative support for each model, scaled to add up to 1:

w<sub>i</sub> = e<sup>(−Δi / 2)</sup> / Σ<sub>j</sub> e<sup>(−Δj / 2)</sup>

A weight can be read as the probability that a model is the best of the set for these data (always “of the set”: a model not in the set gets no weight).

**Worked example: all species.** The Δ values in ModelSelection_Richness.csv are 0, 8.389, 8.825, 10.147, 12.192, 21.014, 29.459 and 31.189. Their values of e<sup>(−Δ/2)</sup> are 1, 0.0151, 0.0121, 0.0063, 0.0023 and three numbers below 0.0001, which add up to 1.0357. The weight of M3c is 1 / 1.0357 = 0.97.

The **evidence ratio** of two models is the ratio of their weights, which equals e<sup>(ΔΔ/2)</sup>. M3c is e<sup>(8.389/2)</sup> = 66 times better supported than the second model, M3b. For [[Focal Species|focal species]], M3a is only e<sup>(1.778/2)</sup> = 2.4 times better supported than M1.

![[Project Deep Dive Fig 5.1.png|700]]

*Figure 5.1. AICc weights of the eight candidate models for each response, with ΔAICc in brackets. All-species richness has one clear winner (M3c); focal richness has two similarly supported models (M3a and M1), both containing tree cover.*

## 5.7 Rules of thumb, and the uninformative-parameter trap

A common rule of thumb treats models within about 2 AICc units of the best as similarly supported (Burnham and Anderson 2002). But there is a trap. If you take a good model and add one parameter that explains nothing, its log-likelihood barely changes while its penalty rises by 2, so the new model lands within about 2 units of the original, and may even rank first by a hair. A model that ranks near the top because of an **[[Uninformative Parameters|uninformative parameter]]** looks supported when it is not (Anderson and Burnham 2002; Arnold 2010).

The defense is to look at the extra parameter itself: if its [[Confidence Interval|confidence interval]] comfortably includes “no effect” (a [[Rate Ratio|rate ratio]] of 1), the extra term is probably uninformative.

> [!example] In your project
> For focal richness, M3a is M1 plus one term, spatial covariance at 0.81 ha. M3a ranks first, but only 1.8 units ahead of M1, and the spatial covariance rate ratio is 1.15 with a 95% CI of 0.99 to 1.34, which slightly overlaps 1. This is close to the uninformative-parameter pattern, so your paper concludes that tree cover, not spatial covariance, is the clear focal result. For all species there is no such issue: M3c leads by 8.4 units, and all three habitat terms have intervals that exclude 1.

## 5.8 Why the models were not chosen step by step

In the Project Report, models were selected in two steps: first the best habitat model was chosen, and then that winner was combined with property in a new model. Dr. Roberts pointed out that this kind of **stepwise** selection is biased. The combined model was built from the winner of an earlier comparison on the same data, so it inherited that comparison’s luck, and the final ranking favored it. The Report’s property-plus-habitat model won with weight 1.00 partly as an artifact of this, and partly because the habitat-only models left property out and treated points within a property as independent.

The Final Draft fixes this by writing all eight models down in advance (lines 117 to 134 of the analysis script), fitting all of them, and comparing them once with AICc. Every model contains the property [[Random Intercept|random intercept]], so every comparison is fair.

## 5.9 The candidate set and what each comparison tests

| **Model** | **Habitat terms (all models also have wind, sky and the property random intercept)** | **What it represents**                               |
|-----------|--------------------------------------------------------------------------------------|------------------------------------------------------|
| M0        | none                                                                                 | Property identity alone: H1’s model                  |
| M1        | tree cover + scrub cover                                                             | Local cover within 50 m                              |
| M2a       | spatial covariance, 0.81 ha                                                          | Tree-grass arrangement at the smallest scale         |
| M2b       | spatial covariance, 7.29 ha                                                          | Arrangement at the middle scale                      |
| M2c       | spatial covariance, 65.61 ha                                                         | Arrangement at the largest scale                     |
| M3a       | spatial covariance, 0.81 ha + tree + scrub                                           | Arrangement and local cover together, smallest scale |
| M3b       | spatial covariance, 7.29 ha + tree + scrub                                           | The same, middle scale                               |
| M3c       | spatial covariance, 65.61 ha + tree + scrub                                          | The same, largest scale                              |

Because every model includes the property random intercept, the comparisons answer specific questions.

- **Any habitat model versus M0:** does habitat explain richness beyond property identity? (H1 versus H2.)

- **M1 versus M2:** is local cover or tree-grass arrangement the better single description?

- **M3 versus M1 and M2:** do arrangement and local cover each add something the other lacks?

- **a versus b versus c:** at which [[Spatial Scale|spatial scale]] does arrangement matter most?

## 5.10 Collinearity: why each model has only one spatial scale

Two [[Predictor Variable|predictors]] are **collinear** when they carry nearly the same information. In a model together, collinear predictors fight over the same variation: their estimates become unstable and their standard errors balloon. The three spatial covariance scales are moderately to strongly correlated, because the larger windows contain the smaller ones. Spearman’s ρ, a correlation computed on ranks (from HabitatCorrelations_Spearman.csv):

|         | **SpCov3** | **SpCov9** | **SpCov27** | **Tree50** | **Scrub50** |
|---------|------------|------------|-------------|------------|-------------|
| SpCov3  | 1          | 0.62       | 0.47        | −0.29      | −0.28       |
| SpCov9  | 0.62       | 1          | 0.76        | −0.39      | −0.28       |
| SpCov27 | 0.47       | 0.76       | 1           | −0.34      | −0.24       |
| Tree50  | −0.29      | −0.39      | −0.34       | 1          | −0.02       |
| Scrub50 | −0.28      | −0.28      | −0.24       | −0.02      | 1           |

So no model contains more than one scale. Correlations between spatial covariance and the two cover variables are weak (\|ρ\| ≤ 0.39), and tree and scrub cover are almost unrelated (−0.02), so those may share a model. The negative signs make sense: more tree cover near a point tends to go with more negative spatial covariance, a stronger tree-grass boundary.

## 5.11 Every model must use the same rows

AICc values are only comparable between models fit to exactly the same observations. If one model used 376 points and another 390, the second would have more data to be “wrong” about and its log-likelihood would not be comparable. This is why the wrangling script drops every point with any missing habitat value, even a value that a particular model does not use (lines 150 to 155 of the wrangling script).

## 5.12 What AICc cannot tell you

AICc is a *relative* measure. It picks the best model in the set, even if every model in the set is poor. It says nothing about whether the best model fits well; that is the job of [[Residual Diagnostics|diagnostics]] (Part [[Project Deep Dive 06 - Checking the Models|6]]). And a well-supported model is not proof of cause and effect: habitat may stand in for something correlated with it.

> [!question] Check yourself (Q7)
> Model M2a (spatial covariance at 0.81 ha) has a *higher* AICc for all-species richness than the null model M0 (1,922.3 versus 1,920.5). How can adding a predictor make a model worse?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q7|Q7 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

> [!question] Check yourself (Q8)
> For focal species, every model containing tree cover is more than 30 AICc units ahead of every model without it. What does that tell you, and why does your paper still describe the best *model* for focal species as unclear?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q8|Q8 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[AIC]], [[AICc]], [[Akaike Weight]], [[Candidate Model Set]], [[Confidence Interval]], [[Delta AIC]], [[Dispersion Parameter]], [[Evidence Ratio]], [[Fixed Effect]], [[Focal Species]], [[Kullback-Leibler Information]], [[Log-likelihood]], [[Model Selection]], [[Null Model]], [[Number of Parameters]], [[Predicting New Data]], [[Predictor Variable]], [[Random Intercept]], [[Rate Ratio]], [[Residual Diagnostics]], [[Sample Size]], [[Spatial Covariance]], [[Spatial Scale]], [[Uninformative Parameters]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 04 - Statistics from the Ground Up]]
- **Next:** [[Project Deep Dive 06 - Checking the Models]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
