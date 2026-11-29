---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 4"
status: growing
---

# Project Deep Dive 04 - Statistics from the Ground Up

> [!summary] In plain words
> Statistics from zero with your own numbers: mean and variance, the [[Poisson Distribution|Poisson distribution]], why richness is [[Underdispersion|underdispersed]], [[Generalized Linear Model|GLMs]] and the [[Log Link|log link]], [[Interpreting Poisson Coefficients|rate ratios]], likelihood, confidence intervals, [[Random Intercept|random intercepts]], [[Partial Pooling|partial pooling]], and your full model.

← [[Project Deep Dive 03 - From Raw Records to One Row per Point|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 05 - Choosing Among Models with AICc|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 4. Statistics from the ground up.*

This part builds the statistics your paper uses, one idea at a time: from an average to a [[GLMM|generalized linear mixed model]]. Each section uses your own numbers.

## 4.1 What a statistical model is

A **[[Statistical Model|statistical model]]** is a description of how data are produced, with two parts (Hobbs and Hooten 2015):

- a **deterministic part**: what you *expect* to see, given the conditions. For example, “expected richness is lower where tree-grass boundaries are weaker”.

- a **[[Stochastic Component|stochastic part]]** (the random part): how real observations *scatter* around that expectation. Even two points with identical habitat will not have the same [[Species Richness|number of species]].

[[Parameter Estimation|Fitting a model]] means finding the values of its unknown numbers, the **parameters**, that make the observed data most plausible. Comparing models means asking which description of the data-producing process is best supported.

## 4.2 Describing a set of numbers: mean, variance and standard deviation

Three summaries are used everywhere.

mean: x̄ = (Σ x<sub>i</sub>) / n variance: s<sup>2</sup> = Σ (x<sub>i</sub> − x̄)<sup>2</sup> / (n − 1) SD: s = √s<sup>2</sup>

The **mean** is the center. The **variance** is the average squared distance from the mean, a measure of spread (dividing by n − 1 rather than n corrects for the mean itself having been estimated from the same data). The **[[Standard Deviation|standard deviation]] (SD)** is the [[Square Root|square root]] of the variance, which puts the spread back into the original units.

> [!example] In your project
> All-species richness across the 376 points has mean 11.26, SD 3.52 and variance 12.39 (from the data). At Dark Corner alone the mean is 12.54 and the variance 8.01 (RichnessBySite_Summary.csv).

## 4.3 Random variables and probability distributions

A **[[Random Variable|random variable]]** is a quantity whose value is not known until it is observed, such as “the number of species that will be detected at this point”. A **[[Probability Distribution|probability distribution]]** says how likely each possible value is.

Distributions come in two kinds. **Continuous** distributions describe measurements that can take any value, like body mass. The most famous is the **[[Normal Distribution|normal distribution]]**, the symmetric bell curve, described by a mean and an SD. **Discrete** distributions describe counts: 0, 1, 2, 3 and so on.

Species richness is a **count**, and counts have three properties that a normal distribution does not respect:

1. They are whole numbers.

2. They cannot be negative.

3. Their spread usually grows with their mean. Points averaging 2 species cannot vary much; points averaging 20 can vary a lot.

## 4.4 The Poisson distribution

The **Poisson distribution** is the basic distribution for counts. It describes how many times something happens when events occur independently at a constant average rate. It has a single parameter, λ (lambda), the expected count:

P(Y = k) = λ<sup>k</sup> e<sup>−λ</sup> / k! for k = 0, 1, 2, …

Here e ≈ 2.718 and k! (“k [[Factorial|factorial]]”) is 1 × 2 × … × k. The key property is that **the mean and the variance are both equal to λ**. One number sets both the center and the spread.

![[Project Deep Dive Fig 4.1.png|700]]

*Figure 4.1. Poisson distributions with expected counts of 1, 4 and 11.3. Small means give skewed distributions piled up near zero; larger means give more symmetric, wider ones. In every case the variance equals the mean.*

With λ = 11.3 (close to your average richness), the most likely single value is about 11, with probability 0.12, while 5 or fewer species has probability 0.03 and 18 or more has probability 0.04.

## 4.5 Overdispersion, underdispersion and why richness is underdispersed

Real counts often break the “variance equals mean” rule. The **[[check_overdispersion()|dispersion ratio]]** (variance divided by mean) measures by how much:

- **ratio = 1:** exactly as a Poisson expects.

- **ratio \> 1, [[Overdispersion|overdispersion]]:** more spread than a Poisson. It usually means clumping or unmeasured differences among [[Sampling Unit|sampling units]]. The usual fix is a **negative binomial** model, which adds a parameter allowing extra spread.

- **ratio \< 1, underdispersion:** less spread than a Poisson. The counts are more regular than chance alone would make them.

Species richness is naturally underdispersed, and you can see why from first principles. Richness is a sum of yes-or-no outcomes: species A is either found or not, species B is either found or not, and so on, and each species counts at most once. If each of S possible species is found with probability p<sub>i</sub>, independently, then

mean = Σ p<sub>i</sub> variance = Σ p<sub>i</sub> (1 − p<sub>i</sub>), which is always smaller than the mean

For example, 20 possible species each found with probability 0.5 give a mean of 10 but a variance of only 20 × 0.5 × 0.5 = 5, a ratio of 0.5. A point cannot have more species than the regional pool, and that ceiling squeezes the spread.

![[Project Deep Dive Fig 4.2.png|700]]

*Figure 4.2. Underdispersion in your data. Bars show how many Dark Corner points had each richness; the orange line shows what a Poisson distribution with the same mean would predict. The real counts are bunched more tightly around the middle.*

> [!example] In your project
> Within properties, the variance-to-mean ratio of all-species richness was 0.61 to 0.70 at four properties and 1.59 at Bald Knob (RichnessBySite_Summary.csv), whose points differ among themselves more than the others do. Pooled over all 376 points the ratio is 1.10, because points also differ by property and habitat; the models explain that part with their [[Predictor Variable|predictors]] and random intercept. What is left over after fitting was clearly underdispersed (dispersion ratios 0.73 and 0.61; Section [[Project Deep Dive 06 - Checking the Models#6.3 Dispersion: is the spread what a Poisson expects?|6.3]]). Since there was no overdispersion, a negative binomial model, which can only add spread, was not needed.

## 4.6 The straight-line model, and why it fails for counts

The simplest regression is the **[[Linear Model|linear model]]**:

y<sub>i</sub> = β<sub>0</sub> + β<sub>1</sub> x<sub>i</sub> + ε<sub>i</sub>, ε<sub>i</sub> ~ Normal(0, σ<sup>2</sup>)

β<sub>0</sub> is the **intercept** (the expected y when x = 0), β<sub>1</sub> is the **slope** (how much y changes per one-unit increase in x) and ε<sub>i</sub> is the **residual**, the gap between an observation and the line, assumed to come from a normal distribution with [[Homogeneity of Variance|constant variance]]. The β values are usually found by **[[Least Squares|least squares]]**: the line that makes the [[Residual Sum of Squares|sum of squared residuals]] as small as possible.

For counts this breaks in three ways. A [[Equation of a Line|straight line]] can predict negative counts. It assumes the spread is the same everywhere, but count spread grows with the mean. And it assumes symmetric, continuous scatter, while counts are whole numbers and skewed when small.

## 4.7 Generalized linear models and the log link

A **generalized linear model (GLM)** keeps the convenient straight-line form but fixes these problems. It has three parts:

1. **A distribution for the response** that suits the data: here, Poisson.

2. **A [[Linear Predictor|linear predictor]]**, η (eta), built exactly like a straight-line model: η = β<sub>0</sub> + β<sub>1</sub>x<sub>1</sub> + β<sub>2</sub>x<sub>2</sub> + …

3. **A [[Link Function|link function]]** that connects the expected count λ to η. For counts the standard choice is the **log link**:

log(λ) = η or equivalently λ = e<sup>η</sup> = e<sup>β0</sup> × e<sup>β1x1</sup> × e<sup>β2x2</sup> × …

The log link guarantees that λ is always positive, because e to any power is positive. It also turns *adding* on the log scale into *multiplying* on the count scale, which is the natural way for counts to change: “10% more species” rather than “1.3 more species” whatever the starting point.

![[Project Deep Dive Fig 4.3.png|700]]

*Figure 4.3. The log link, using your best all-species model with the other covariates at their averages. Left: on the log scale the model is a straight line. Right: on the count scale the same model is a curve that can never go below zero. A one-SD increase in [[Spatial Covariance|spatial covariance]] moves log(λ) down by 0.061 and multiplies λ by 0.94, from 11.29 to 10.62.*

## 4.8 Rate ratios: how to read a Poisson coefficient

Because of the log link, a coefficient β is an additive change in log(λ). Exponentiating it gives the **[[Rate Ratio|rate ratio]]** (RR):

RR = e<sup>β</sup> percent change = 100 × (RR − 1)

A rate ratio of 1 means no effect. A rate ratio of 0.94 means expected richness is multiplied by 0.94, a 6% decrease, for each one-unit increase in the predictor. A rate ratio of 1.05 means a 5% increase. Effects compound: two units means multiplying twice.

> [!example] In your project
> In model M3c (all species), the intercept is 2.470, so e<sup>2.470</sup> = 11.8 species is the expected richness at an average property with average habitat (all z-scores 0) and calm, clear weather (wind and sky codes 0). With the average mean wind (0.37) and mean sky (0.45), the expected richness is 11.29. The spatial covariance coefficient is −0.0611, so RR = e<sup>−0.0611</sup> = 0.94: each 1-SD increase (243 covariance units) multiplies expected richness by 0.94, from 11.29 to 10.62. Two SDs multiply it by 0.94 × 0.94 = 0.885, to 9.99. The wind coefficient is −0.182, so RR = 0.83: each one-step increase in mean wind means 17% fewer species detected, and two steps mean 0.83 × 0.83 = 0.69, or 31% fewer.

**Per SD versus per unit.** Habitat coefficients are per SD because the covariates were [[Standardizing|standardized]]. To get the effect per original unit, divide β by the SD before exponentiating. For [[Focal Species|focal species]], tree cover has β = −0.4335 per SD (34.8 percentage points), so per 10 percentage points the rate ratio is e<sup>(−0.4335 × 10 / 34.8)</sup> = 0.88, about 12% fewer focal species for every additional 10% of tree cover within 50 m.

## 4.9 Likelihood and maximum likelihood

How does R find the β values? Not by least squares, but by **[[Maximum Likelihood Estimation|maximum likelihood]]**.

The **likelihood** of a set of parameter values is the probability of the observed data if those values were true. Imagine three points, all with the same expected richness λ, whose observed counts were 9, 12 and 13. If the counts are independent Poisson counts, the likelihood is the product of the three Poisson probabilities:

L(λ) = P(9 \| λ) × P(12 \| λ) × P(13 \| λ)

Products of many small probabilities get tiny, so we work with the **[[Log-likelihood|log-likelihood]]**, log L, which turns the product into a sum. Trying a few values:

| **λ** | **log L** |
|-------|-----------|
| 10    | −7.053    |
| 11.33 | −6.798    |
| 13    | −7.133    |

The log-likelihood is highest at λ = 11.33, which is exactly the mean of 9, 12 and 13. For a single Poisson mean, the **maximum likelihood estimate** is always the [[Mean|sample mean]]. With many parameters there is no such shortcut, so the computer searches over all combinations of parameter values for the highest log-likelihood (Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.15 How glmer fits a GLMM|4.15]]).

> [!example] In your project
> The `logLik` column in ModelSelection_Richness.csv is each model’s maximized log-likelihood. M3c has −938.38 and the [[Null Model|null model]] M0 has −956.21. Higher (less negative) means the model makes the observed data more probable. Log-likelihoods can only be compared between models fit to exactly the same data, and they always improve when parameters are added, which is why [[Model Selection|model selection]] needs a penalty for complexity (Part [[Project Deep Dive 05 - Choosing Among Models with AICc|5]]).

## 4.10 Standard errors, confidence intervals and p-values

An estimate from one data set is not the truth; another sample would give a slightly different value. The **[[Standard Error|standard error]] (SE)** measures how much the estimate would vary from sample to sample.

A **Wald [[Confidence Interval|95% confidence interval]]** (CI) is the estimate plus or minus 1.96 standard errors. The 1.96 comes from the normal distribution: 95% of its values lie within 1.96 SDs of its mean. For a Poisson model you build the interval on the log scale and then exponentiate both ends:

β ± 1.96 × SE then RR interval = (e<sup>lower</sup>, e<sup>upper</sup>)

For spatial covariance in M3c, β = −0.0611 and SE = 0.0173, so the interval on the log scale is −0.0951 to −0.0271, and the rate ratio interval is 0.91 to 0.97. Because the whole interval lies below 1, the data are not consistent with “no effect” at the 95% level.

The **p-value** answers a narrower question: if the true effect were zero, how surprising would an estimate this far from zero be? Here z = β / SE = −3.53 and p = 0.0004 (the `Pr(>|z|)` column of TopModel_Coefficients.csv). Your paper reports confidence intervals instead of p-values because an interval shows the [[Effect Size|size of an effect]] and its uncertainty together.

> [!warning] Watch out
> A 95% CI does not mean “95% probability that the true value is inside”. It means that the *method* captures the true value in 95% of repeated samples. In practice, read it as the range of values reasonably consistent with your data. And “the CI overlaps 1” does not prove there is no effect; it means the data cannot rule out no effect.

## 4.11 Independence and pseudoreplication, revisited

Standard errors are only right if each observation brings independent information. Section [[Project Deep Dive 03 - From Raw Records to One Row per Point#3.5 Why combine the visits: the sampling unit|3.5]] explained the two layers of [[Independence of Observations|non-independence]] in your design: visits within points (removed by combining visits) and points within properties. Points on the same property share management, surrounding landscape, survey year, survey dates and often observers, so they tend to be more alike than points on different properties. If the model ignored this, it would treat 376 points as fully independent, and its standard errors would be too small. The next two sections show how a random intercept fixes this.

## 4.12 Random effects and the random intercept for property

There are two ways to let properties differ in a model.

- As a **[[Fixed Effect|fixed effect]]**: a separate, freely estimated intercept for each property. The model learns nothing about properties in general, only about these five.

- As a **[[Random Effect|random effect]]**: each property’s deviation from the average, u<sub>j</sub>, is treated as a draw from a normal distribution with mean 0 and variance σ<sup>2</sup><sub>property</sub>. The model estimates σ<sup>2</sup><sub>property</sub>, which describes how much properties differ in general, and predicts each property’s u<sub>j</sub>.

A **random intercept** gives each property its own intercept, β<sub>0</sub> + u<sub>j</sub>. All properties share the same slopes for habitat, wind and sky. In R this is written `(1|Site)`: “1” means the intercept, and “\| Site” means “varying by Site”.

**What σ<sup>2</sup><sub>property</sub> means.** Because the model is on the log scale, a property’s u<sub>j</sub> multiplies its expected richness by e<sup>u</sup>. The SD of the u<sub>j</sub> (σ) therefore describes how much a typical property differs from average. In the null model M0 for all species, σ<sup>2</sup> = 0.017, so σ = 0.13 and about 95% of properties would lie between ×0.78 and ×1.29 of the average. In M3c, after habitat is added, σ<sup>2</sup> = 0.008 (σ = 0.090), and the range narrows to ×0.84 to ×1.19. For focal species the property variance is much larger: 0.216 in M0 (×0.40 to ×2.49) and 0.090 in M3a (×0.56 to ×1.80) (SiteVariance_Explained.csv).

> [!tip] Key idea
> The drop in σ<sup>2</sup><sub>property</sub> from the null model to the habitat model measures how much of the difference among properties the habitat variables account for. That is how your paper answers its second question: 1 − 0.0081 / 0.0169 = 52% for all species, and 1 − 0.090 / 0.216 = 58% for focal species.

## 4.13 Partial pooling: how the property effects are estimated

There are three ways to estimate how a property differs from the rest:

1. **[[Complete Pooling|Complete pooling]]:** ignore property, one intercept for everything. This pretends points are independent.

2. **[[No Pooling|No pooling]]:** a separate fixed intercept for each property, estimated only from that property’s points.

3. **Partial pooling:** the random intercept. Each property’s estimate is a compromise between its own data and the average of all properties. Properties with fewer points, or more noise, are pulled more strongly toward the average. This pulling is called **[[Shrinkage|shrinkage]]**.

The predicted u<sub>j</sub> values are saved in PropertyEffects.csv, and Figure 4.4 shows what they do in the best all-species model: each property gets its own curve, shifted up or down by the same factor at every value of the habitat covariates.

![[Project Deep Dive Fig 4.4.png|700]]

*Figure 4.4. The random intercepts of model M3c. Each line is the expected all-species richness on one property across the observed range of spatial covariance at 65.61 ha (other covariates at their averages). The numbers are each property’s multiplier relative to an average property.*

Rate ratios of each property relative to an average property (PropertyEffects.csv):

| **Property** | **All species, M0** | **All species, M3c** | **Focal, M0** | **Focal, M3a** |
|--------------|---------------------|----------------------|---------------|----------------|
| BK           | 0.82                | 0.89                 | 1.94          | 1.44           |
| CR           | 1.19                | 1.11                 | 0.85          | 0.98           |
| DC           | 1.05                | 1.03                 | 0.94          | 0.94           |
| HB           | 1.05                | 1.06                 | 0.52          | 0.65           |
| HO           | 0.93                | 0.93                 | 1.29          | 1.20           |

Adding habitat pulled most properties toward 1. Bald Knob’s focal advantage fell from ×1.94 to ×1.44, and Holla Bend’s focal deficit from ×0.52 to ×0.65, because both are partly explained by their tree cover. For all species, Holla Bend and Howell barely changed, so their differences are not explained by the measured habitat.

## 4.14 Your model, written out in full

Putting the pieces together, here is the best all-species model, M3c, for point i on property j:

CumRichness<sub>ij</sub> ~ Poisson(λ<sub>ij</sub>)

log(λ<sub>ij</sub>) = β<sub>0</sub> + β<sub>1</sub> SpCov27_z<sub>ij</sub> + β<sub>2</sub> Tree50_z<sub>ij</sub> + β<sub>3</sub> Scrub50_z<sub>ij</sub> + β<sub>4</sub> WindMean<sub>ij</sub> + β<sub>5</sub> SkyMean<sub>ij</sub> + u<sub>j</sub>

u<sub>j</sub> ~ Normal(0, σ<sup>2</sup><sub>property</sub>)

Read it line by line. The first line says the observed richness is a Poisson count with [[Expected Value|expected value]] λ<sub>ij</sub>. The second line is the linear predictor on the log scale: an intercept, three habitat effects, two detection effects and the property’s random intercept. The third line says the property intercepts come from a normal distribution with variance σ<sup>2</sup><sub>property</sub>. The model has seven parameters: six β values and σ<sup>2</sup><sub>property</sub>. In R:

```r
# Needs the project data (ptClean), so run it in RStudio with the project scripts.
glmer(CumRichness ~ SpCov27_z + Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site),
      family = "poisson", data = ptClean,
      control = glmerControl(optimizer = "bobyqa"))
```

This model is a **generalized linear mixed model (GLMM)**: “generalized” because of the Poisson distribution and log link, “mixed” because it mixes fixed effects (the β values) and a random effect (u<sub>j</sub>). All 16 of your models have this form; they differ only in which habitat terms appear.

## 4.15 How glmer fits a GLMM

Fitting a GLMM is harder than fitting a GLM, because the property effects u<sub>j</sub> are unknown. The likelihood has to average over all the values each u<sub>j</sub> could take, which means solving an integral with no exact formula. The `glmer()` function in the [[lmer()|lme4 package]] (Bates et al. 2015) approximates this integral with the **[[Laplace Approximation|Laplace approximation]]** (its default).

An **[[Numerical Optimization|optimizer]]** then searches for the parameter values that maximize the approximate log-likelihood. Your scripts use **[[Convergence Warnings|bobyqa]]**, a search method that does not need derivatives and tends to be more reliable for these models than the default. Two things can go wrong.

- **Convergence warnings.** The optimizer stopped but could not confirm it reached the top. Estimates may be unreliable.

- **Singular fits.** A variance was estimated at exactly zero (or at another boundary). The model is more complex than the data can support. In your Project Report, the random intercept for point had a variance of zero for all-species richness, which made those fits singular.

Your analysis script records both for every model in ModelConvergence.csv. In the Final Draft all 16 models [[Convergence|converged]], with no singular fits and no convergence messages.

## 4.16 Wind and sky: detection covariates

Mean wind and mean sky are in every model, but they are not part of the scientific question. They are **[[Detection Covariates|detection covariates]]** (sometimes called nuisance variables): they affect how many species the observer detects, not how many species live at the point. Including them in every model means that habitat effects are estimated as if all points were surveyed in the same conditions, and that the model comparison is about habitat, not weather.

The wind effect was real for all-species richness: a rate ratio of 0.83 (0.77 to 0.90) per step of mean wind. Wind is unlikely to change which species live at a point from one morning to the next, so this 17% drop is mostly birds being missed, a reminder that richness is a count of detections. Sky had no clear effect (1.05, 0.98 to 1.13), and neither wind nor sky had a clear effect on focal richness.

## 4.17 Confounding: what the random intercept can and cannot do

The random intercept absorbs *every* property-level difference at once: management, survey year, survey dates, and the part of observer differences that lines up with property. It does this without identifying which one is responsible. That has two consequences.

- **The habitat effects are reasonably protected.** Habitat varies within every property, so most of the information about habitat effects comes from comparing points within the same property, surveyed in the same year and season.

- **The leftover property differences cannot be interpreted.** Whatever remains in σ<sup>2</sup><sub>property</sub> after habitat is added could be due to management, year, dates or observers. With each property surveyed in only one year, these can never be separated in this data set (Section [[Project Deep Dive 02 - How the Data Were Collected#2.5 What is tangled up with what|2.5]]).

> [!question] Check yourself (Q4)
> In model M3c, the intercept is 2.470. What is the expected all-species richness, in species, at a point with average habitat on an average property, surveyed on calm, clear mornings? Why is this different from the 11.29 quoted in Section [[Project Deep Dive 04 - Statistics from the Ground Up#4.8 Rate ratios: how to read a Poisson coefficient|4.8]]?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q4|Q4 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

> [!question] Check yourself (Q5)
> Focal richness has a rate ratio of 0.65 per SD of tree cover. A point has tree cover 2 SDs above average. Compared with an otherwise identical point with average tree cover, what is its expected focal richness, as a multiplier and as a percent change?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q5|Q5 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

> [!question] Check yourself (Q6)
> Why is species richness expected to be underdispersed relative to a Poisson distribution, and what does underdispersion do to the confidence intervals of a Poisson model?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q6|Q6 in Part [[Project Deep Dive 14 - Answers to the Self-test Questions|14]]]]

## Connections
- **Concept notes linked in this part:** [[Complete Pooling]], [[Confidence Interval]], [[Convergence]], [[Convergence Warnings]], [[Detection Covariates]], [[Effect Size]], [[Equation of a Line]], [[Expected Value]], [[Factorial]], [[Fixed Effect]], [[Focal Species]], [[GLMM]], [[Generalized Linear Model]], [[Homogeneity of Variance]], [[Independence of Observations]], [[Interpreting Poisson Coefficients]], [[Laplace Approximation]], [[Least Squares]], [[Linear Model]], [[Linear Predictor]], [[Link Function]], [[Log Link]], [[Log-likelihood]], [[Maximum Likelihood Estimation]], [[Mean]], [[Model Selection]], [[No Pooling]], [[Normal Distribution]], [[Null Model]], [[Numerical Optimization]], [[Overdispersion]], [[Parameter Estimation]], [[Partial Pooling]], [[Poisson Distribution]], [[Predictor Variable]], [[Probability Distribution]], [[Random Effect]], [[Random Intercept]], [[Random Variable]], [[Rate Ratio]], [[Residual Sum of Squares]], [[Sampling Unit]], [[Shrinkage]], [[Spatial Covariance]], [[Species Richness]], [[Square Root]], [[Standard Deviation]], [[Standard Error]], [[Standardizing]], [[Statistical Model]], [[Stochastic Component]], [[Underdispersion]], [[check_overdispersion()]], [[lmer()]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 03 - From Raw Records to One Row per Point]]
- **Next:** [[Project Deep Dive 05 - Choosing Among Models with AICc]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
