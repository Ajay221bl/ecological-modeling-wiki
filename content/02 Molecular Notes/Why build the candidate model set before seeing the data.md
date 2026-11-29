---
type: molecular
tags:
  - flashcards/eco/why
  - molecular
  - selection
aliases: []
status: seedling
---

# Why build the candidate model set before seeing the data

> [!summary] In plain words
> If you choose which models to compare after looking at the data, you use the data twice: once to pick the contestants and again to judge them. The winner then looks better supported than it really is. Writing the models down first, fitting them all and comparing them once keeps the comparison honest. Your Final Draft fixed its eight models in advance, which also fixed a problem Dr. Roberts found in the Project Report.

> **You need first:** [[Candidate Model Set]] (the models you compare) · [[AICc]] (the score used to compare them) · [[Overfitting]] (fitting noise as if it were pattern)

**In one line:** let the data *judge* the models, not *choose* them; otherwise the winner partly reflects luck in this sample.

**The reasoning, step by step.**
1. **Every model you consider is another chance to fit noise.**
2. **Looking first adds hidden comparisons.** When you scan plots and keep the patterns that look strong, you've already compared many ideas in your head, and the rejected ones never appear in the AICc table.
3. **So the table overstates support.** Akaike weights assume the set was fixed; they ignore the hidden comparisons ([[Akaike Weight]]).
4. **A number example.** Test one pure-noise response against 40 pure-noise predictors with 100 observations: you expect about 2 of them to reach p < 0.05 by chance alone (40 × 0.05). Build a model around those and it ranks well on these data and fails on new data ([[Data Dredging]]).
5. **Fix the set first and the comparison is fair.** Johnson and Omland (2004) recommend a small set of models, each representing a hypothesis, written down in advance and compared once; Tredennick et al. (2021) stress this for *inference*, the goal of your project ([[Johnson and Omland 2004]], [[Tredennick et al. 2021]]).
6. **Data-inspired ideas aren't banned.** Label them post hoc and test them on new data ([[Post hoc Analysis]]).

**In your project.** In the Project Report, models were chosen in two steps: first the best habitat model, then that winner combined with property in a new model. Dr. Roberts pointed out this **stepwise** selection is biased: the combined model inherited the luck of the first comparison on the same data, and its weight of 1.00 was partly an artifact. The Final Draft fixes it by writing all **eight models** down in advance (lines 117 to 134 of the analysis script), fitting all of them and comparing them once with AICc ([[Project Deep Dive 05 - Choosing Among Models with AICc]]):

| Model | Habitat terms (all also have wind, sky and the property random intercept) | Question it answers |
|---|---|---|
| M0 | none | property identity alone (H1) |
| M1 | tree + scrub cover | local cover within 50 m |
| M2a, b, c | spatial covariance at 0.81, 7.29 or 65.61 ha | tree-grass arrangement at one scale |
| M3a, b, c | spatial covariance at one scale + tree + scrub | arrangement and cover together |

Because the set was fixed, picking the best of three planned window sizes is a fair test of scale, not dredging ([[Why the window size is a choice of scale]]).

**Watch out.**
- *"Adding one more model that the plots suggest can't hurt."* It quietly turns a confirmatory comparison into an exploratory one.
- *"A fixed set guarantees a good model."* AICc still only ranks the set; checking fit is a separate job ([[DHARMa Simulated Residuals]]).
- *Report the whole set*, including models that did poorly (M2a for all species was even worse than M0).

```r
set.seed(2); y <- rnorm(100); X <- matrix(rnorm(100 * 40), 100, 40)
p <- apply(X, 2, function(x) summary(lm(y ~ x))$coef[2, 4])
sum(p < 0.05); round(min(p), 3)        # 3 "significant" predictors from pure noise (other seeds usually give 0 to 4)
40 * 0.05                              # 2 expected by chance
```

**Use it.** After seeing that focal richness drops with tree cover, a student adds a model with tree cover squared and it wins by 1 AICc unit. How should they report it?
*Answer:* As a post hoc model suggested by the data, separate from the planned comparison, with a note that its support is likely overstated and it should be tested on new data.

**Explain it back:** why does looking at the data before choosing models make the winning model look better than it is?

## Connections
- **Built from:** [[Candidate Model Set]], [[AICc]], [[Akaike Weight]], [[Overfitting]], [[Data Dredging]], [[Post hoc Analysis]], [[Model Selection Uncertainty]]
- **Leads to:** [[Why the window size is a choice of scale]], [[Uninformative Parameters]], [[Model Selection]]
- **Used in the project:** [[Project Deep Dive 05 - Choosing Among Models with AICc]], [[Project Deep Dive 11 - How the Project Changed and Why]]
- **Go deeper:** [[Johnson and Omland 2004]], [[Tredennick et al. 2021]], [[Anderson and Burnham 2002]]
- **Part of:** [[MOC 10 - Model Selection|MOC - Model Selection]]

## Flashcards

Why should the candidate model set be fixed before looking at the data?
??
Choosing models after seeing the data uses the data twice, adding hidden comparisons, so the winner's support is overstated.
++++

What was wrong with the Project Report's model selection?
??
It was stepwise: the best habitat model was then combined with property and re-compared on the same data, so the combined model inherited the earlier comparison's luck.
++++

How many models did the Final Draft compare per response, and how?
??
Eight (M0, M1, M2a–c, M3a–c), all written in advance, fit, and compared once with AICc.
++++
