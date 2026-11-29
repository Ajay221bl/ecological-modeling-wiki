---
type: project
tags:
  - project
  - grassland-bird-richness
  - deep-dive
aliases:
  - "Deep Dive Part 10"
status: growing
---

# Project Deep Dive 10 - The R Code Line by Line

> [!summary] In plain words
> The two R scripts, line by line: just enough R to read them, the wrangling script, the analysis script, every output file, and how to rerun the project.

← [[Project Deep Dive 09 - Limitations Honestly|previous part]] · [[MOC 27 - Project Deep Dive and Presentation|map of the Deep Dive]] · [[Project Deep Dive 11 - How the Project Changed and Why|next part]] →

*From the First Principles Guide to your grassland bird project (written Nov 20, 2026 from the Final Draft and the Nov 19 run of your R scripts). Original heading: Part 10. The R code, line by line.*

Every code block in this part is copied automatically from the final scripts in Final_Draft_Submission/GrasslandBirdRichness, with the real line numbers on the left. The tables explain each line or group of lines. The listings are shown as plain text so the line numbers stay with the code; they are for reading, not for running here. To run the code, open the scripts in RStudio as in Section [[Project Deep Dive 10 - The R Code Line by Line#10.6 How to run the project, and what to check|10.6]].

## 10.1 Just enough R to read the scripts

R is a programming language for statistics; RStudio is the program in which you write and run it. These are the building blocks your scripts use.

| **Building block**     | **Example from your scripts**                 | **What it means**                                                                         |
|------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------------|
| Assignment `<-`        | `DataPath <- "GrasslandBirdRichness_Data"`    | Store a value under a name. The named thing is an **object**                              |
| Function call          | `read_csv(...)`                               | A named action. Its inputs go in parentheses                                              |
| Argument               | `quiet = TRUE`                                | A named input to a function                                                               |
| `c()`                  | `c("DICK", "NOBO", "EAME")`                   | Combine values into a **vector**, an ordered set of values                                |
| [[Data Frame\|Data frame]] or tibble   | `rawDat`, `ptClean`                           | A table: columns are variables, rows are observations                                     |
| `$`                    | `ptClean$Site`                                | Take one column from a table                                                              |
| `[[ ]]`                | `fitsRich[["M0_Null"]]`, `ptClean[[v]]`       | Take one element by name, including a name stored in another object                       |
| `%in%`                 | `SpeciesCode %in% focalSpecies`               | TRUE where a value is one of a set                                                        |
| `!`, `&`               | `!is.na(SpCov3)`, `PtNum == "HO55" & ...`     | NOT, and AND                                                                              |
| `==`                   | `Survey == "3"`                               | “Is equal to” (one `=` sets an argument; two compare)                                     |
| `NA`                   | `replace_na(Richness, 0)`                     | A missing value                                                                           |
| `#`                    | `# Load data`                                 | A comment: R ignores the rest of the line                                                 |
| The pipe `%>%`         | `rawDat %>% mutate(...)`                      | Pass the result on the left into the function on the right. Read it as “then”             |
| A function you write   | `fitCandidates <- function(response) {...}`   | Package steps so they can be reused with different inputs                                 |
| `lapply()`, `sapply()` | `lapply(mods, function(f) ...)`               | Apply a function to every element of a list; `sapply()` simplifies the result to a vector |
| Model formula `~`      | `CumRichness ~ WindMean + SkyMean + (1|Site)` | “Response explained by [[Predictor Variable\|predictors]]”                                                        |
| Factor                 | `factor(Site)`                                | A [[Categorical Variable\|categorical variable]] with fixed levels                                                  |
| `paste()`              | `paste(response, "~", habTerms, ...)`         | Join pieces of text                                                                       |
| `tryCatch()`           | in `getNum()`                                 | Try some code, and do something else if it fails                                          |

The **tidyverse** is a family of packages (dplyr, readr, tidyr, [[Strings in R|stringr]], ggplot2 and others) that share a style. These are the verbs your scripts use.

| **Verb**                                                      | **What it does**                                                                                                 |
|---------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| `read_csv()` / `write_csv()`                                  | Read a CSV file into a tibble, or save a tibble as CSV. `read_csv()` trims spaces at the ends of text by default |
| `mutate()`                                                    | Add new columns or change existing ones                                                                          |
| `filter()`                                                    | Keep the rows that meet a condition                                                                              |
| `select()`, `rename()`                                        | Keep, order or rename columns                                                                                    |
| `group_by()` + `summarize()`                                  | Collapse each group of rows into one summary row                                                                 |
| `n()`, `n_distinct()`, `first()`                              | Number of rows; number of different values; first value in the group                                             |
| `left_join()`                                                 | Add matching columns from a second table, keeping every row of the first                                         |
| `semi_join()`                                                 | Keep rows of the first table that have a match in the second, without adding columns                             |
| `distinct()`                                                  | Keep only the first row for each unique combination of the named columns                                         |
| `arrange()`                                                   | Sort rows                                                                                                        |
| `across()`                                                    | Apply the same function to several columns                                                                       |
| `replace_na()`, `coalesce()`                                  | Replace [[Missing Values\|missing values]]                                                                                           |
| `str_trim()`, `str_extract()`                                 | Trim spaces from text; pull out the part of text that matches a pattern                                          |
| `bind_rows()`                                                 | Stack tables on top of each other                                                                                |
| `pivot_longer()`                                              | Turn several columns into rows ([[pivot_longer()\|wide to long]])                                                                    |
| `recode()`                                                    | Rename values                                                                                                    |
| `rownames_to_column()`                                        | Turn row names into an ordinary column                                                                           |
| `tibble()`                                                    | Make a new table                                                                                                 |
| `ggplot()`, `aes()`, `geom_...()`, `facet_wrap()`, `ggsave()` | Build a plot layer by layer, split it into panels, save it                                                       |

## 10.2 The project folder and how here() finds files

Your project copies the structure of Dr. Roberts’ example project.

```text
GrasslandBirdRichness/
├── GrasslandBirdRichness.Rproj          <- open this first
├── GrasslandBirdRichness_Wrangling.R    <- builds ptClean from the raw data
├── GrasslandBirdRichness_Analysis.R     <- sources the wrangling script, fits and checks the models
├── README_for_GrasslandBirdSpeciesRichness.txt   <- data dictionary and file list
├── GrasslandBirdRichness_Data/          <- the two raw CSV files
├── GrasslandBirdRichness_Results/       <- 11 output files, made by the analysis script
└── GrasslandBirdRichness_Figures/       <- 5 PNG figures, made by the analysis script
```

The `.Rproj` file tells RStudio “this folder is the project”. The `here()` function then builds file paths starting from that folder, for example `here("GrasslandBirdRichness_Data", "SSP_AllBirdData_NewPointNums_NAOMIT.csv")`. Because no path mentions your Mac’s folders, the code runs unchanged on Dr. Roberts’ computer. If you open a script without opening the `.Rproj`, `here()` may start from the wrong folder and the data files will not be found.

## 10.3 The wrangling script

### Lines 1 to 17: header

```text
  1  ###############################################################################
  2  ##### Grassland Bird Richness - Data Wrangling #################################
  3  ###############################################################################
  4
  5  # Purpose
  6  # Build a clean dataset of grassland bird species richness from raw
  7  # point-count detection records, join it to habitat covariates measured at
  8  # each survey point, and keep the points with complete habitat data, for use
  9  # in GrasslandBirdRichness_Analysis.R. Two versions are made: one row per
 10  # point-visit (datClean, an intermediate step used for checks) and one row
 11  # per point, combining its three visits (ptClean, used for the models).
 12
 13  # Citation
 14  # Bird detection and habitat data: Roberts, Berry and DeGregorio (2025) USGS
 15  # data release, https://doi.org/10.5066/P1IL2ZRC
 16  # See README for full data provenance and the published study this dataset
 17  # supports (Berry et al. 2026, Ecosphere).
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 to 3      | A banner naming the script, in the style of Dr. Roberts’ example project                                                                                                                                           |
| 5 to 11     | Purpose: build richness per point from raw detections, join habitat, keep complete points. Two tables are made: `datClean` (one row per point-visit, for checks) and `ptClean` (one row per point, for the models) |
| 13 to 17    | Where the data come from: the USGS data release and the paper it supports                                                                                                                                          |

### Lines 19 to 42: preparations

```text
 19  #=============================================================================
 20  ## Preparations
 21
 22  # If librarian package not installed, install it.
 23  list.of.packages <- c("librarian")
 24  new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
 25  if(length(new.packages)) install.packages(new.packages)
 26
 27  # Loading librarian
 28  require(librarian, quietly = TRUE)
 29
 30  # installing packages
 31  shelf(tidyverse,
 32        here,
 33        lib = tempdir(),
 34        quiet = TRUE)
 35
 36  # Set some paths
 37  DataPath <- "GrasslandBirdRichness_Data"
 38
 39  # The six focal grassland species from Berry et al. (2026), as 4-letter codes:
 40  # Dickcissel, Northern Bobwhite, Eastern Meadowlark, Scissor-tailed
 41  # Flycatcher, Eastern Kingbird, Loggerhead Shrike
 42  focalSpecies <- c("DICK", "NOBO", "EAME", "STFL", "EAKI", "LOSH")
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                     |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 23 to 25    | Check whether the [[librarian shelf()\|librarian package]] is installed and install it if not. `installed.packages()[,"Package"]` lists installed packages; `!(... %in% ...)` finds missing ones; `if(length(new.packages))` installs only when something is missing |
| 28          | Load librarian                                                                                                                                                                                                                                |
| 31 to 34    | `shelf()` installs (if needed) and loads the tidyverse and here. `lib = tempdir()` puts any newly installed package in a temporary folder; `quiet = TRUE` reduces messages                                                                    |
| 37          | `DataPath` holds the data folder’s name, used to build file paths                                                                                                                                                                             |
| 39 to 42    | `focalSpecies`: the [[Focal Species\|six focal species]] codes, used later to count focal richness                                                                                                                                                               |

### Lines 44 to 61: load and look at the data

```text
 44  #=============================================================================
 45  ## Load data
 46
 47  # Raw point-count detection data: one row per species detected at a given
 48  # point, on a given date/survey round.
 49  rawDat <-
 50    read_csv(here(DataPath, "SSP_AllBirdData_NewPointNums_NAOMIT.csv"))
 51
 52  # Habitat covariates: one row per survey point (PtNum).
 53  habDat <-
 54    read_csv(here(DataPath, "FieldVeg50m_RemoteVeg_JUNMASK_forDataRelease.csv"))
 55
 56  #=============================================================================
 57  ## Wrangling bird data
 58
 59  # Let's explore the data
 60  str(rawDat)
 61  sort(unique(rawDat$PtNum))
```

| **Line(s)** | **What it does, and why**                                                                                                                 |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| 49 to 50    | Read the bird file into `rawDat`. `here(DataPath, "...csv")` joins the project folder, the data folder and the file name into a [[Absolute Path\|full path]] |
| 53 to 54    | Read the habitat file into `habDat`                                                                                                       |
| 60          | `str()` shows the structure: the numbers of [[Data Table Rows and Columns\|rows and columns]] and each column’s type                                                       |
| 61          | List the point names, sorted, as a quick look at the codes                                                                                |

### Lines 63 to 72: clean the codes and add the property

```text
 63  # A few species and observer codes have stray spaces (" FISP", "EUST ",
 64  # "EAL "), which would make R treat "FISP" and " FISP" as two different
 65  # species. Trim them off.
 66  # Also pull the site/property code out of the point
 67  # number (the letters at the start of PtNum, e.g. "BK1001" -> "BK").
 68  rawDat <-
 69    rawDat %>%
 70    mutate(SpeciesCode = str_trim(SpeciesCode),
 71           Obs = str_trim(Obs),
 72           Site = str_extract(PtNum, "^[A-Za-z]+"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                                                                                                                                                                           |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 68 to 72    | `mutate()` changes three columns and saves the result back into `rawDat`. `str_trim()` removes spaces at both ends of `SpeciesCode` and `Obs` (a safety net, since `read_csv()` already trims by default; Section [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks\|2.6]]). `str_extract(PtNum, "^[A-Za-z]+")` pulls out the letters at the start of the point name: `^` means “start of the text”, `[A-Za-z]` means “any letter” and `+` means “one or more”, so “BK1001” becomes “BK” |

### Lines 74 to 84: keep birds detected on the ground

```text
 74  # Keep a species at a point-visit if at least one individual was counted on
 75  # the ground, in any distance band. Birds that were ONLY flying over were not
 76  # necessarily using the habitat there, so they don't count toward richness.
 77  # (Filtering on FlyOver == 0 instead would wrongly drop 90 rows where a
 78  # species was seen both on the ground and flying over.) coalesce() turns the
 79  # one missing Dist_50 value into 0 so the sum still works.
 80  groundDat <-
 81    rawDat %>%
 82    mutate(GroundCount = coalesce(Dist_50, 0) + coalesce(Dist_100, 0) +
 83             coalesce(Dist_400, 0)) %>%
 84    filter(GroundCount > 0)
```

| **Line(s)** | **What it does, and why**                                                                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 82 to 83    | `GroundCount` adds up the three [[Distance Bands\|distance bands]]. `coalesce(x, 0)` replaces a missing value with 0, because in R anything plus `NA` is `NA`                          |
| 84          | Keep records with at least one bird on the ground. This drops 119 records (117 fly-over-only records and 2 with every count 0) but keeps the 90 records with birds both on the ground and flying over |

### Lines 86 to 96: list every point-visit

```text
 86  # Every point-visit that happened, with its detection conditions. A
 87  # "point-visit" is a unique combination of PtNum, Date, and Survey round.
 88  # (Visits are combined to one row per point further down; the point is the
 89  # sampling unit.) Wind and Sky are constant within a point-visit, so take
 90  # the first value per group.
 91  visitDat <-
 92    rawDat %>%
 93    group_by(PtNum, Site, Date, Survey) %>%
 94    summarize(Wind = first(Wind),
 95              Sky = first(Sky),
 96              .groups = "drop")
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 91 to 96    | One row per point-visit. `group_by(PtNum, Site, Date, Survey)` forms one group per visit, and `summarize()` keeps that visit’s wind and sky (`first()`, since they are the same on every record of a visit). It starts from `rawDat`, not `groundDat`, so a visit where every bird was a fly-over still appears. `.groups = "drop"` removes the grouping afterward |

### Lines 98 to 119: richness per visit

```text
 98  # Summarize species richness per point-visit: all species, and the six
 99  # focal grassland species only.
100  richnessSum <-
101    groundDat %>%
102    group_by(PtNum, Date, Survey) %>%
103    summarize(Richness = n_distinct(SpeciesCode),
104              FocalRichness = n_distinct(SpeciesCode[SpeciesCode %in% focalSpecies]),
105              .groups = "drop")
106
107  # Join richness to the visit list. A visit where every bird was a fly-over
108  # has no row in richnessSum, so its richness is set to 0 instead of being
109  # dropped (it was still surveyed).
110  birdVisits <-
111    left_join(visitDat, richnessSum, by = c("PtNum", "Date", "Survey")) %>%
112    mutate(Richness = replace_na(Richness, 0),
113           FocalRichness = replace_na(FocalRichness, 0),
114           Date = as.Date(Date, format = "%m/%d/%Y"),
115           Year = as.numeric(format(Date, "%Y")))
116
117  # Quick sanity check: 1,250 point-visits at 416 points.
118  nrow(birdVisits)
119  n_distinct(birdVisits$PtNum)
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                         |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 100 to 105  | For each visit, `n_distinct(SpeciesCode)` counts the different species on the ground. For focal richness, `SpeciesCode[SpeciesCode %in% focalSpecies]` keeps only the focal codes before counting |
| 110 to 111  | `left_join()` keeps every visit in `visitDat` and adds its richness. A visit with no ground species has no match and gets `NA`                                                                    |
| 112 to 113  | Replace those `NA` values with 0, because the visit was surveyed but had no ground species                                                                                                        |
| 114         | Convert the date text (“6/20/2022”) into a real date. `"%m/%d/%Y"` describes the text: month, day, four-digit year                                                                                |
| 115         | Extract the year as a number                                                                                                                                                                      |
| 117 to 119  | Sanity check: 1,250 point-visits at 416 points                                                                                                                                                    |

### Lines 121 to 145: the habitat data

```text
121  #=============================================================================
122  ## Wrangling habitat data
123
124  # Rename the spatial covariance columns. Names that start with a number
125  # (e.g. 30m_PFG_TRE_27W_22) need backticks in R, so giving them simple names.
126  # These are the spatial covariance between perennial forb/grass cover and
127  # tree cover (2022 Rangeland Analysis Platform imagery, 30-m pixels) in
128  # moving windows of 3x3 pixels (0.81 ha), 9x9 (7.29 ha) and 27x27 (65.61 ha).
129  # Then build tree cover (woodland + forest) and scrub cover within 50 m of
130  # the point. The field vegetation columns (ROBEL_AVG, DENS_NO101, DENS_101,
131  # DBH_AVG) are missing at 112 to 224 points, mostly roadside points, so they
132  # are not used.
133  habClean <-
134    habDat %>%
135    rename(SpCov3 = `30m_PFG_TRE_3W_22`,
136           SpCov9 = `30m_PFG_TRE_9W_22`,
137           SpCov27 = `30m_PFG_TRE_27W_22`) %>%
138    mutate(Tree50 = WD50 + FO50,
139           Scrub50 = SC50) %>%
140    select(PtNum, Roadside, latitude, longitude,
141           SpCov3, SpCov9, SpCov27, Tree50, Scrub50)
142
143  # How many points are missing each habitat covariate? (Spatial covariance
144  # is missing where flooded pixels were masked out.)
145  colSums(is.na(habClean))
```

| **Line(s)** | **What it does, and why**                                                                                                                             |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| 135 to 137  | Rename the three [[Spatial Covariance\|spatial covariance]] columns. Their original names start with a number, which R only accepts inside backticks, so they get short names |
| 138 to 139  | Build `Tree50` (woodland + forest) and `Scrub50` (scrub) within 50 m                                                                                  |
| 140 to 141  | Keep only the columns needed                                                                                                                          |
| 145         | Count missing values per column: 39 for each spatial covariance column and 2 for tree and scrub cover                                                 |

### Lines 147 to 175: join, keep complete points, standardize

```text
147  #=============================================================================
148  ## Join bird and habitat data
149
150  # Join by point, then keep only points with complete habitat data. Every
151  # model must be fit to the same rows, or AIC comparisons are meaningless.
152  datClean <-
153    left_join(birdVisits, habClean, by = "PtNum") %>%
154    filter(!is.na(SpCov3), !is.na(SpCov9), !is.na(SpCov27),
155           !is.na(Tree50), !is.na(Scrub50))
156
157  # Standardize the habitat covariates (subtract the mean, divide by the
158  # standard deviation) so their effects are on the same scale and can be
159  # compared. The standardized versions end in "_z".
160  datClean <-
161    datClean %>%
162    mutate(across(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
163                  ~ as.numeric(scale(.x)),
164                  .names = "{.col}_z"),
165           Site = factor(Site),
166           Survey = factor(Survey))
167
168  # Quick sanity check: should be 1,130 point-visits at 376 points, with no
169  # missing values.
170  nrow(datClean)
171  n_distinct(datClean$PtNum)
172  datClean %>%
173    group_by(Site) %>%
174    summarize(Points = n_distinct(PtNum), Visits = n())
175  colSums(is.na(datClean))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                                                                                                                 |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 152 to 153  | Join the habitat values to every visit, matching on `PtNum`                                                                                                                                                                                                                                                                                                               |
| 154 to 155  | Keep only rows where all five habitat covariates are present, so every model uses the same 376 points (Section [[Project Deep Dive 05 - Choosing Among Models with AICc#5.11 Every model must use the same rows\|5.11]])                                                                                                                                                                                                                                                      |
| 160 to 164  | [[Standardizing\|Standardize]] the five habitat columns. `across()` applies the same function to each; `~ as.numeric(scale(.x))` is a short way to write a function, where `.x` stands for each column in turn; `scale()` subtracts the mean and divides by the SD; `as.numeric()` turns its output into a plain vector; `.names = "{.col}_z"` names the new columns, for example `Tree50_z` |
| 165 to 166  | Make `Site` and `Survey` factors (categories)                                                                                                                                                                                                                                                                                                                             |
| 168 to 175  | Sanity checks: 1,130 visits at 376 points, points and visits per property, and no missing values                                                                                                                                                                                                                                                                          |

> [!warning] Watch out
> The `~` in line 163 is not a model formula. Inside `across()`, `~ something(.x)` is shorthand for “a function of .x”. The same symbol means “is explained by” in a model formula and “is distributed as” in statistical notation. Context tells you which.

### Lines 177 to 201: exactly three visits per point

```text
177  #=============================================================================
178  ## Combine visits to one row per point
179
180  # The models use one row per point, not one row per visit. Visits to the
181  # same point are not independent, and combining them removes that problem
182  # so a random intercept for Site can handle the more important one: points
183  # on the same property are more alike than points on different properties.
184
185  # Use the same survey effort at every point: three visits, one per survey
186  # round. Two points had an extra visit:
187  # - DC67 was surveyed twice in round 1 (June 7 and 8, 2022). Keep the first
188  #   visit of each survey round (by date).
189  # - HO55 has one extra record labeled round 3 on June 20, 2022: a single
190  #   fly-over, on the same day and by the same observer as its round 2 visit.
191  #   Its real round 3 visit was on July 6, 2022. This looks like a data-entry
192  #   error, so drop that record first; otherwise the "first visit" rule
193  #   would keep it and lose the July 6 visit.
194  ptVisits <-
195    datClean %>%
196    filter(!(PtNum == "HO55" & Date == as.Date("2022-06-20") & Survey == "3")) %>%
197    arrange(PtNum, Date) %>%
198    distinct(PtNum, Survey, .keep_all = TRUE)
199
200  # Check: every point should now have exactly 3 visits
201  table(table(ptVisits$PtNum))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                  |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 180 to 193  | Comments explaining why visits are combined, and the two points with an extra visit (DC67 and HO55; Section [[Project Deep Dive 02 - How the Data Were Collected#2.6 The two data files and their quirks\|2.6]])                                                                                                                                           |
| 196         | Drop the single mislabeled HO55 record. The condition inside `!( )` is TRUE only for the row that matches all three parts (`&` means AND), so `filter()` removes exactly that row                                                                          |
| 197         | Sort each point’s visits by date                                                                                                                                                                                                                           |
| 198         | `distinct(PtNum, Survey, .keep_all = TRUE)` keeps the first row for each point and round, which after sorting is the earliest visit of the round. This is the “first visit” rule; for DC67 it keeps June 7. `.keep_all = TRUE` keeps all the other columns |
| 201         | `table(table(...))`: the inner `table()` counts visits per point, and the outer one counts how many points have each number of visits. The output “3: 376” confirms that every point has exactly three                                                     |

### Lines 203 to 231: cumulative richness and one row per point

```text
203  # Cumulative richness: the number of different species counted on the
204  # ground at the point across its three visits (all species, and the six
205  # focal species). groundDat still has text dates, so convert them to dates
206  # (and Survey to text on both sides) before matching to the kept visits.
207  ptRichness <-
208    groundDat %>%
209    mutate(Date = as.Date(Date, format = "%m/%d/%Y"),
210           Survey = as.character(Survey)) %>%
211    semi_join(ptVisits %>% mutate(Survey = as.character(Survey)),
212              by = c("PtNum", "Date", "Survey")) %>%
213    group_by(PtNum) %>%
214    summarize(CumRichness = n_distinct(SpeciesCode),
215              CumFocalRichness = n_distinct(SpeciesCode[SpeciesCode %in% focalSpecies]),
216              .groups = "drop")
217
218  # One row per point: average wind and sky over the three visits (detection
219  # conditions), plus the habitat covariates, which don't change between
220  # visits. A point with no focal species gets 0.
221  ptClean <-
222    ptVisits %>%
223    group_by(PtNum, Site, Year, Roadside, latitude, longitude,
224             SpCov3, SpCov9, SpCov27, Tree50, Scrub50) %>%
225    summarize(nVisits = n(),
226              WindMean = mean(Wind),
227              SkyMean = mean(Sky),
228              .groups = "drop") %>%
229    left_join(ptRichness, by = "PtNum") %>%
230    mutate(CumRichness = replace_na(CumRichness, 0),
231           CumFocalRichness = replace_na(CumFocalRichness, 0))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                                                |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 208 to 210  | Start again from the ground records. Their dates are still text and their survey round a number, so convert the dates to real dates and the round to text. Line 211 also turns the round in `ptVisits` (a factor) into text, so the two match                                                                                                                                                                     |
| 211 to 212  | `semi_join()` keeps only the ground records that belong to a kept visit (matching point, date and round) without adding any columns                                                                                                                                                                      |
| 213 to 216  | For each point, count the different species across its kept visits (`CumRichness`) and the different focal species (`CumFocalRichness`)                                                                                                                                                                  |
| 221 to 228  | One row per point. Grouping by `PtNum` *and* by columns that never change within a point (site, year, roadside, coordinates, raw habitat) is a trick to keep those columns, since `summarize()` keeps only grouping columns and new summaries. It records the number of visits and the mean wind and sky |
| 229 to 231  | Add the cumulative richness and replace any missing value with 0 (a safety step; every point here had at least 3 species)                                                                                                                                                                                |

### Lines 233 to 248: standardize across points and check

```text
233  # Standardize the habitat covariates again, now across points (each point
234  # counts once).
235  ptClean <-
236    ptClean %>%
237    mutate(across(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
238                  ~ as.numeric(scale(.x)),
239                  .names = "{.col}_z"))
240
241  # Quick sanity check: should be 376 points, 3 visits each, no missing values.
242  nrow(ptClean)
243  ptClean %>%
244    group_by(Site) %>%
245    summarize(Points = n(),
246              MeanRichness = mean(CumRichness),
247              MeanFocal = mean(CumFocalRichness))
248  colSums(is.na(ptClean))
```

| **Line(s)** | **What it does, and why**                                                                                                                      |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| 235 to 239  | Standardize the habitat covariates again, now across the 376 points, so each point counts once. These `_z` columns are the ones the models use |
| 242 to 248  | Sanity checks: 376 rows, points and mean richness per property, and no missing values                                                          |

## 10.4 The analysis script

### Lines 1 to 26: header

```text
  1  ###############################################################################
  2  ########### Grassland Bird Richness - Analysis #################################
  3  ###############################################################################
  4
  5  # Purpose
  6  # Test whether grassland bird species richness at a survey point is
  7  # explained by the habitat around the point, and how much of the difference
  8  # among five Arkansas properties that habitat accounts for. Richness is the
  9  # number of species detected at a point across its three visits. Every model
 10  # has a random intercept for Site (property), because points on the same
 11  # property are likely more alike than points on different properties, and
 12  # controls for weather-related detectability (mean Wind, mean Sky). The same
 13  # candidate models are fit to two responses: all-species richness and focal
 14  # grassland species richness.
 15
 16  # Changes since the Project Report (following Dr. Roberts' feedback)
 17  # - Visits are combined to one row per point, and Site is a random intercept
 18  #   (instead of a random intercept for point).
 19  # - All candidate models are written down and fit at once, then compared one
 20  #   time (no stepwise choice of the best habitat model first).
 21  # - Models are ranked by AICc instead of AIC.
 22  # - The script records whether each model converged.
 23
 24  # Citation
 25  # See README. Builds on Berry, DeGregorio, Uden, and Roberts (2026, Ecosphere)
 26  # and the USGS data release by Roberts, Berry, and DeGregorio (2025).
```

| **Line(s)** | **What it does, and why**                                                                                            |
|-------------|----------------------------------------------------------------------------------------------------------------------|
| 5 to 14     | Purpose: the question, the two responses, and the model structure ([[Random Intercept\|random intercept]] for property, mean wind and sky) |
| 16 to 22    | The changes made after Dr. Roberts’ feedback on the Project Report (Part [[Project Deep Dive 11 - How the Project Changed and Why\|11]])                                         |
| 24 to 26    | Citation pointer                                                                                                     |

### Lines 28 to 66: preparations

```text
 28  #=============================================================================
 29  ## Preparations
 30
 31  # If librarian package not installed, install it.
 32  list.of.packages <- c("librarian")
 33  new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
 34  if(length(new.packages)) install.packages(new.packages)
 35
 36  # Load librarian ...
 37  require(librarian, quietly = TRUE)
 38
 39  # .. and then install packages
 40  shelf(tidyverse,
 41        lme4,
 42        MuMIn,
 43        performance,
 44        DHARMa,
 45        glmmTMB,
 46        here,
 47        lib = tempdir(),
 48        quiet = TRUE)
 49
 50  # Set the random seed so anything random (DHARMa's simulated residuals, the
 51  # jittered points in the plots) comes out the same every time.
 52  set.seed(580)
 53
 54  # Set some paths
 55  DataPath <- "GrasslandBirdRichness_Data"
 56  ResultsPath <- "GrasslandBirdRichness_Results"
 57  FiguresPath <- "GrasslandBirdRichness_Figures"
 58
 59  # Make the Results and Figures folders if they don't exist yet (write_csv()
 60  # and ggsave() can't create folders on their own).
 61  dir.create(here(ResultsPath), showWarnings = FALSE)
 62  dir.create(here(FiguresPath), showWarnings = FALSE)
 63
 64  # Source the data wrangling script. This creates ptClean: one row per
 65  # point, 376 points with complete habitat data, three visits each.
 66  source(here("GrasslandBirdRichness_Wrangling.R"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                      |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 32 to 37    | Install librarian if needed, then load it (as in the wrangling script)                                                                                                                                                                                         |
| 40 to 48    | Install if needed and load the packages: tidyverse (data handling, plots), lme4 (`glmer()`), MuMIn (`model.sel()`, [[AICc]]), performance (`check_overdispersion()`), DHARMa (simulated residuals, Moran’s I), glmmTMB (generalized Poisson) and here (file paths) |
| 52          | `set.seed(580)` fixes R’s [[Random Numbers and set.seed()\|random number generator]], so DHARMa’s simulations and the jittered plot points come out the same on every run                                                                                                                         |
| 55 to 57    | Folder names                                                                                                                                                                                                                                                   |
| 61 to 62    | Create the Results and Figures folders if they do not exist; `showWarnings = FALSE` stays quiet if they do                                                                                                                                                     |
| 66          | `source()` runs the whole wrangling script, which creates `ptClean`                                                                                                                                                                                            |

### Lines 68 to 112: data exploration

```text
 68  #=============================================================================
 69  ## Data exploration
 70
 71  # Check data structure
 72  str(ptClean)
 73
 74  # How many points per site?
 75  table(ptClean$Site)
 76
 77  # Histograms - richness is discrete, positive counts.
 78  hist(ptClean$CumRichness,
 79       main = "All-species richness per point (3 visits)",
 80       xlab = "Richness")
 81  hist(ptClean$CumFocalRichness,
 82       main = "Focal species richness per point (3 visits)",
 83       xlab = "Focal richness")
 84
 85  # Mean and variance of richness by site - checking whether a Poisson
 86  # error distribution (mean ~ variance) is reasonable here.
 87  siteSummary <-
 88    ptClean %>%
 89    group_by(Site) %>%
 90    summarize(n = n(),
 91              Mean = mean(CumRichness),
 92              Variance = var(CumRichness),
 93              Ratio = Variance / Mean,
 94              FocalMean = mean(CumFocalRichness),
 95              FocalVariance = var(CumFocalRichness),
 96              FocalRatio = FocalVariance / FocalMean)
 97  siteSummary
 98  write_csv(siteSummary, here(ResultsPath, "RichnessBySite_Summary.csv"))
 99  # Ratios below 1 at most sites mean there is no overdispersion, so a Poisson
100  # GLMM is reasonable (no need to jump straight to negative binomial).
101
102  # Correlation among the habitat covariates (Spearman, one value per point).
103  # The three spatial covariance scales are correlated with each other, which
104  # is why no model has more than one scale (to avoid collinearity).
105  habCor <-
106    ptClean %>%
107    select(SpCov3, SpCov9, SpCov27, Tree50, Scrub50) %>%
108    cor(method = "spearman") %>%
109    round(2)
110  habCor
111  write_csv(habCor %>% as.data.frame() %>% rownames_to_column("Covariate"),
112            here(ResultsPath, "HabitatCorrelations_Spearman.csv"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 72          | Structure of `ptClean`                                                                                                                                                                                                                             |
| 75          | Points per property                                                                                                                                                                                                                                |
| 78 to 83    | Histograms of the two responses. They appear in RStudio’s Plots pane and are not saved                                                                                                                                                             |
| 87 to 98    | `siteSummary`: for each property, the number of points and the mean, variance and variance-to-mean ratio of both responses. Printed and saved as RichnessBySite_Summary.csv                                                                        |
| 99 to 100   | Why those ratios matter: values below 1 mean no [[Overdispersion\|overdispersion]]                                                                                                                                                                                     |
| 105 to 112  | `habCor`: Spearman correlations among the five habitat covariates (`cor(method = "spearman")`), rounded to two decimals, printed and saved as HabitatCorrelations_Spearman.csv. `rownames_to_column("Covariate")` keeps the row labels in the file |

### Lines 114 to 156: the candidate models

```text
114  #=============================================================================
115  ## Model selection
116
117  # Candidate models. Every model has mean Wind and mean Sky (weather-related
118  # detectability) and a random intercept for Site (points on the same
119  # property are not independent). All eight are fit together and compared
120  # once with AICc.
121  #   M0: weather and site only (null)
122  #   M1: local cover only - tree and scrub cover within 50 m
123  #   M2a/b/c: spatial covariance only, at one window size: 3x3 pixels
124  #            (0.81 ha), 9x9 (7.29 ha) or 27x27 (65.61 ha)
125  #   M3a/b/c: spatial covariance at one window size + tree and scrub cover
126  habTerms <-
127    c(M0_Null          = "",
128      M1_Cover         = "Tree50_z + Scrub50_z +",
129      M2a_SpCov0.81ha  = "SpCov3_z +",
130      M2b_SpCov7.29ha  = "SpCov9_z +",
131      M2c_SpCov65.61ha = "SpCov27_z +",
132      M3a_Hab0.81ha    = "SpCov3_z + Tree50_z + Scrub50_z +",
133      M3b_Hab7.29ha    = "SpCov9_z + Tree50_z + Scrub50_z +",
134      M3c_Hab65.61ha   = "SpCov27_z + Tree50_z + Scrub50_z +")
135
136  # A function that fits the whole candidate set for one response variable,
137  # so the same models can be fit to both responses.
138  fitCandidates <- function(response) {
139
140    # Model formulas, written as text
141    mods <- paste(response, "~", habTerms, "WindMean + SkyMean + (1|Site)")
142    names(mods) <- names(habTerms)
143
144    # Fit the models! (Poisson GLMMs.) The "bobyqa" optimizer is a more
145    # reliable search method than the default.
146    fits <-
147      lapply(mods, function(f) glmer(as.formula(f), family = "poisson", data = ptClean,
148                                     control = glmerControl(optimizer = "bobyqa")))
149    names(fits) <- names(mods)
150
151    return(fits)
152  }
153
154  # Fit the candidate set for each response
155  fitsRich <- fitCandidates("CumRichness")
156  fitsFocal <- fitCandidates("CumFocalRichness")
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                                                                                                                                                                          |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 117 to 125  | Comments listing the eight models                                                                                                                                                                                                                                                                                                                                                                                                  |
| 126 to 134  | `habTerms`: a named vector holding the habitat part of each model’s formula. Each ends in “+” so the shared terms can be added after it; M0’s is empty                                                                                                                                                                                                                                                                             |
| 138 to 152  | `fitCandidates()` fits the whole set for one response. Line 141 pastes the response, “~”, each habitat part and “WindMean + SkyMean + (1\|Site)” into eight formulas at once (for M1 and all species: `CumRichness ~ Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site)`). Lines 146 to 148 fit each formula with `glmer()`: Poisson family, data `ptClean`, [[Convergence Warnings\|bobyqa]] [[Numerical Optimization\|optimizer]]. The result is a [[Lists in R\|named list]] of eight fitted models |
| 155 to 156  | Fit the eight models for each response: 16 models in all                                                                                                                                                                                                                                                                                                                                                                           |

> [!tip] Key idea
> Lines 126 to 156 are where Dr. Roberts’ “no [[Stepwise Selection|stepwise selection]]” fix lives. All eight models are written down in one place and fitted by the same function, so none of them is built from the results of another.

### Lines 158 to 173: did every model converge?

```text
158  # Did every model converge? A "singular" fit means a variance was estimated
159  # at exactly zero, and any convergence message means the optimizer did not
160  # settle on a solution. Both columns should be FALSE / empty.
161  convCheck <- function(fits, response) {
162    tibble(Model = names(fits),
163           Response = response,
164           Singular = sapply(fits, isSingular),
165           ConvergenceMessage = sapply(fits, function(m) {
166             msg <- m@optinfo$conv$lme4$messages
167             if (is.null(msg)) "" else paste(msg, collapse = "; ")
168           }))
169  }
170  convergence <- bind_rows(convCheck(fitsRich, "All species"),
171                           convCheck(fitsFocal, "Focal species"))
172  convergence
173  write_csv(convergence, here(ResultsPath, "ModelConvergence.csv"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 161 to 169  | `convCheck()` makes a small table for a list of models: `isSingular()` is TRUE if a variance was estimated at a boundary such as zero, and `m@optinfo$conv$lme4$messages` holds any convergence warnings (`@` reaches inside a fitted lme4 object). An empty message means none |
| 170 to 173  | Combine both responses, print, and save as ModelConvergence.csv                                                                                                                                                                                                                 |

### Lines 175 to 192: model selection

```text
175  # Model selection tables (ranked by AICc, which corrects AIC for sample
176  # size; lowest AICc = best supported)
177  selRich <- model.sel(fitsRich, rank = "AICc")
178  selRich
179  selFocal <- model.sel(fitsFocal, rank = "AICc")
180  selFocal
181
182  # Save the model selection tables (keep the model names as a column)
183  write_csv(selRich %>% as.data.frame() %>% rownames_to_column("Model"),
184            here(ResultsPath, "ModelSelection_Richness.csv"))
185  write_csv(selFocal %>% as.data.frame() %>% rownames_to_column("Model"),
186            here(ResultsPath, "ModelSelection_FocalRichness.csv"))
187
188  # Pull out the top-ranked model for each response
189  topRich <- fitsRich[[rownames(selRich)[1]]]
190  topFocal <- fitsFocal[[rownames(selFocal)[1]]]
191  summary(topRich)
192  summary(topFocal)
```

| **Line(s)** | **What it does, and why**                                                                                                                                                     |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 177 to 180  | `model.sel(..., rank = "AICc")` from MuMIn builds the [[Model Ranking Tables\|model selection table]], sorted by AICc, with each model’s coefficients, `df` (K), `logLik`, `AICc`, `delta` and `weight` |
| 183 to 186  | Save both tables, turning the row names (model names) into a `Model` column                                                                                                   |
| 189 to 190  | `rownames(selRich)[1]` is the name of the best model; `fitsRich[[...]]` takes that model from the list                                                                        |
| 191 to 192  | Print the full summaries of the two best models                                                                                                                               |

### Lines 194 to 226: diagnostics

```text
194  #=============================================================================
195  ## Model diagnostics
196
197  # Overdispersion check. If the dispersion ratio is well above 1, refit the
198  # models as negative binomial (glmer.nb() or glmmTMB) instead of Poisson.
199  odRich <- check_overdispersion(topRich)
200  odFocal <- check_overdispersion(topFocal)
201  odRich
202  odFocal
203
204  # DHARMa simulated residuals. For a good model, these residuals are
205  # uniform (flat) and the QQ plot follows the line.
206  simRich <- simulateResiduals(fittedModel = topRich, n = 250)
207  simFocal <- simulateResiduals(fittedModel = topFocal, n = 250)
208  dispRich <- testDispersion(simRich)
209  dispFocal <- testDispersion(simFocal)
210  dispRich
211  dispFocal
212
213  png(here(FiguresPath, "DHARMa_Residuals_Richness.png"), width = 8, height = 4.5, units = "in", res = 300)
214  plot(simRich)
215  dev.off()
216  png(here(FiguresPath, "DHARMa_Residuals_FocalRichness.png"), width = 8, height = 4.5, units = "in", res = 300)
217  plot(simFocal)
218  dev.off()
219
220  # Spatial autocorrelation check. There is now one row (and one residual)
221  # per point, so the residuals can be tested with Moran's I directly, using
222  # each point's coordinates.
223  moranRich <- testSpatialAutocorrelation(simRich, x = ptClean$longitude, y = ptClean$latitude)
224  moranFocal <- testSpatialAutocorrelation(simFocal, x = ptClean$longitude, y = ptClean$latitude)
225  moranRich
226  moranFocal
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 199 to 202  | `check_overdispersion()` (performance) on each best model, saved as `odRich` and `odFocal` and printed                                                                                                                         |
| 206 to 207  | `simulateResiduals(n = 250)`: DHARMa’s [[Randomized Quantile Residuals\|scaled residuals]] from 250 simulations (Section [[Project Deep Dive 06 - Checking the Models#6.5 DHARMa simulated residuals\|6.5]])                                                                                                                                     |
| 208 to 211  | `testDispersion()`: DHARMa’s dispersion test                                                                                                                                                                                   |
| 213 to 218  | `png()` opens an image file 8 × 4.5 inches at 300 dots per inch, `plot()` draws DHARMa’s two-panel plot into it, and `dev.off()` closes and saves it                                                                           |
| 223 to 226  | `testSpatialAutocorrelation()`: Moran’s I of the scaled residuals with inverse-distance weights, using longitude as x and latitude as y. This works because `ptClean` has one row per point in the same order as the residuals |

### Lines 228 to 262: the generalized Poisson sensitivity check

```text
228  # Sensitivity check for underdispersion. The Poisson models are
229  # underdispersed (dispersion ratio below 1), which makes their confidence
230  # intervals wider than necessary. A generalized Poisson distribution can
231  # handle under- or overdispersion. Refit the same eight models with it
232  # (glmmTMB) and check whether the AICc ranking changes.
233  fitCandidatesGP <- function(response) {
234    mods <- paste(response, "~", habTerms, "WindMean + SkyMean + (1|Site)")
235    names(mods) <- names(habTerms)
236    fits <- lapply(mods, function(f) glmmTMB(as.formula(f), family = genpois(), data = ptClean))
237    names(fits) <- names(mods)
238    return(fits)
239  }
240  fitsRichGP <- fitCandidatesGP("CumRichness")
241  fitsFocalGP <- fitCandidatesGP("CumFocalRichness")
242
243  # Did the generalized Poisson models converge? (pdHess = TRUE means yes.)
244  sapply(fitsRichGP, function(m) m$sdr$pdHess)
245  sapply(fitsFocalGP, function(m) m$sdr$pdHess)
246
247  selRichGP <- model.sel(fitsRichGP, rank = "AICc")
248  selRichGP
249  selFocalGP <- model.sel(fitsFocalGP, rank = "AICc")
250  selFocalGP
251
252  # Dispersion parameter of the top generalized Poisson models (sigma below 1
253  # would mean underdispersion is being modeled)
254  sigma(fitsRichGP[[rownames(selRichGP)[1]]])
255  sigma(fitsFocalGP[[rownames(selFocalGP)[1]]])
256
257  write_csv(bind_rows(selRichGP %>% as.data.frame() %>% rownames_to_column("Model") %>%
258                        mutate(Response = "All species"),
259                      selFocalGP %>% as.data.frame() %>% rownames_to_column("Model") %>%
260                        mutate(Response = "Focal species")) %>%
261              select(Response, Model, df, logLik, AICc, delta, weight),
262            here(ResultsPath, "ModelSelection_GenPoisson_Sensitivity.csv"))
```

| **Line(s)** | **What it does, and why**                                                                                            |
|-------------|----------------------------------------------------------------------------------------------------------------------|
| 233 to 239  | `fitCandidatesGP()`: the same eight formulas, fitted with `glmmTMB(family = genpois())`                              |
| 240 to 241  | Fit them for both responses                                                                                          |
| 244 to 245  | Print whether each fit’s [[Hessian Matrix\|Hessian]] is positive definite (`pdHess` TRUE means a clean fit)                              |
| 247 to 250  | AICc tables for the generalized Poisson models                                                                       |
| 254 to 255  | `sigma()` gives the dispersion index of each best generalized Poisson model; below 1 means [[Underdispersion\|underdispersion]]           |
| 257 to 262  | Save both tables in one file with a `Response` column, keeping `Model`, `df`, `logLik`, `AICc`, `delta` and `weight` |

### Lines 264 to 288: the diagnostics table

```text
264  # Save the diagnostics of the top models in one table, so the numbers
265  # reported in the paper are in a file and not only in the console.
266  # getNum() pulls one number out of a test result (NA if it is not there).
267  getNum <- function(x, name) {
268    v <- tryCatch(x[[name]], error = function(e) NULL)
269    if (is.null(v)) NA_real_ else as.numeric(v)[1]
270  }
271  diagnostics <-
272    tibble(Response = c("All species", "Focal species"),
273           TopModel = c(rownames(selRich)[1], rownames(selFocal)[1]),
274           DispersionRatio = c(getNum(odRich, "dispersion_ratio"),
275                               getNum(odFocal, "dispersion_ratio")),
276           Dispersion_p = c(getNum(odRich, "p_value"), getNum(odFocal, "p_value")),
277           DHARMa_Dispersion_p = c(getNum(dispRich, "p.value"), getNum(dispFocal, "p.value")),
278           DHARMa_Uniformity_p = c(getNum(testUniformity(simRich, plot = FALSE), "p.value"),
279                                   getNum(testUniformity(simFocal, plot = FALSE), "p.value")),
280           MoransI_Observed = c(getNum(moranRich$statistic, "observed"),
281                                getNum(moranFocal$statistic, "observed")),
282           MoransI_Expected = c(getNum(moranRich$statistic, "expected"),
283                                getNum(moranFocal$statistic, "expected")),
284           MoransI_p = c(getNum(moranRich, "p.value"), getNum(moranFocal, "p.value")),
285           GenPois_DispersionIndex = c(sigma(fitsRichGP[[rownames(selRichGP)[1]]]),
286                                       sigma(fitsFocalGP[[rownames(selFocalGP)[1]]])))
287  diagnostics
288  write_csv(diagnostics, here(ResultsPath, "TopModel_Diagnostics.csv"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                             |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 267 to 270  | `getNum()` safely pulls one number out of a test result: `tryCatch()` returns `NULL` instead of stopping if something goes wrong, and the function returns `NA` when the value is missing                                             |
| 271 to 286  | One row per response: the best model’s name, the [[check_overdispersion()\|dispersion ratio]] and its p-value, DHARMa’s dispersion and uniformity (KS) p-values, Moran’s I observed and expected values and p-value, and the generalized Poisson dispersion index |
| 287 to 288  | Print and save as TopModel_Diagnostics.csv, so every diagnostic number in the paper is in a file                                                                                                                                      |

### Lines 290 to 322: coefficients and rate ratios

```text
290  #=============================================================================
291  ## Estimates from the top models
292
293  # Coefficient table for a model, with 95% confidence intervals. Because of
294  # the log link, exp(estimate) is a rate ratio: the multiplicative change in
295  # expected richness for a one-unit change in the predictor (one standard
296  # deviation for the _z habitat covariates). E.g. 1.10 = 10% more species.
297  coefTable <- function(fit, response, model) {
298    summary(fit)$coefficients %>%
299      as.data.frame() %>%
300      rownames_to_column("Covariate") %>%
301      mutate(CI_0.025 = Estimate - (`Std. Error` * 1.96),
302             CI_0.975 = Estimate + (`Std. Error` * 1.96),
303             RateRatio = exp(Estimate),
304             RR_0.025 = exp(CI_0.025),
305             RR_0.975 = exp(CI_0.975),
306             Response = response,
307             Model = model)
308  }
309
310  # Estimates for every model within 2 AICc of the best one (models that are
311  # about equally well supported), for each response.
312  closeModels <- function(sel, fits, response) {
313    keep <- rownames(sel)[sel$delta < 2]
314    bind_rows(lapply(keep, function(m) coefTable(fits[[m]], response, m)))
315  }
316  coefRich <- closeModels(selRich, fitsRich, "All species")
317  coefFocal <- closeModels(selFocal, fitsFocal, "Focal species")
318  coefRich
319  coefFocal
320
321  write_csv(bind_rows(coefRich, coefFocal),
322            here(ResultsPath, "TopModel_Coefficients.csv"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 297 to 308  | `coefTable()` takes the coefficient table from `summary(fit)` (Estimate, [[Standard Error\|Std. Error]], [[z-test\|z value]], Pr(\>\|z\|)), adds the Wald 95% CI on the log scale (estimate ± 1.96 SE), the [[Rate Ratio\|rate ratio]] `exp(Estimate)` and the exponentiated CI, and labels the response and model |
| 312 to 315  | `closeModels()` keeps every model with [[Delta AIC\|ΔAICc]] below 2 and stacks their coefficient tables                                                                                                                                                                           |
| 316 to 322  | For all species only M3c qualifies; for focal species, M3a and M1. Saved as TopModel_Coefficients.csv                                                                                                                                                              |

### Lines 324 to 355: property variance and property effects

```text
324  # How much of the difference among properties does habitat explain? Compare
325  # the Site random intercept variance in the null model with the variance in
326  # the top model. The percent drop is the share of among-property variance
327  # that the habitat covariates account for.
328  siteVar <- function(fit) as.data.frame(VarCorr(fit))$vcov[1]
329  siteVariance <-
330    tibble(Response = c("All species", "Focal species"),
331           TopModel = c(rownames(selRich)[1], rownames(selFocal)[1]),
332           SiteVar_Null = c(siteVar(fitsRich$M0_Null), siteVar(fitsFocal$M0_Null)),
333           SiteVar_Top = c(siteVar(topRich), siteVar(topFocal))) %>%
334    mutate(PercentExplained = 100 * (1 - SiteVar_Top / SiteVar_Null))
335  siteVariance
336  write_csv(siteVariance, here(ResultsPath, "SiteVariance_Explained.csv"))
337
338  # The estimated effect of each property (its random intercept), as a rate
339  # ratio relative to an average property (1 = average; 0.90 = 10% fewer
340  # species), in the null model and in the top model.
341  propEffects <- function(fit, response, model) {
342    re <- ranef(fit)$Site
343    tibble(Response = response,
344           Model = model,
345           Site = rownames(re),
346           RandomIntercept = re[["(Intercept)"]],
347           RateRatio = exp(re[["(Intercept)"]]))
348  }
349  propertyEffects <-
350    bind_rows(propEffects(fitsRich$M0_Null, "All species", "M0_Null"),
351              propEffects(topRich, "All species", rownames(selRich)[1]),
352              propEffects(fitsFocal$M0_Null, "Focal species", "M0_Null"),
353              propEffects(topFocal, "Focal species", rownames(selFocal)[1]))
354  propertyEffects
355  write_csv(propertyEffects, here(ResultsPath, "PropertyEffects.csv"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                         |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 328         | `siteVar()` extracts the property random intercept variance from `VarCorr()`                                                                                      |
| 329 to 336  | Variance in the [[Null Model\|null model]] and in the best model, and `PercentExplained = 100 × (1 − top / null)`. Saved as SiteVariance_Explained.csv                            |
| 341 to 348  | `propEffects()`: `ranef(fit)$Site` gives each property’s predicted random intercept; its exponential is the property’s rate ratio relative to an average property |
| 349 to 355  | For the null and best models of both responses; saved as PropertyEffects.csv                                                                                      |

### Lines 357 to 391: the rate ratio dot plot

```text
357  #=============================================================================
358  ## Make plots
359
360  # Dot plot of rate ratios (with 95% CIs) from the top model of each
361  # response. Values right of the dashed line (1) mean more species; left
362  # means fewer.
363  # Readable names for the covariates in the plot
364  covNames <- c(SpCov3_z = "Spatial covariance, 0.81 ha (per SD)",
365                SpCov9_z = "Spatial covariance, 7.29 ha (per SD)",
366                SpCov27_z = "Spatial covariance, 65.61 ha (per SD)",
367                Tree50_z = "Tree cover within 50 m (per SD)",
368                Scrub50_z = "Scrub cover within 50 m (per SD)",
369                WindMean = "Mean wind code (per step)",
370                SkyMean = "Mean sky code (per step)")
371
372  dotplotDF <-
373    bind_rows(coefTable(topRich, "All species", rownames(selRich)[1]),
374              coefTable(topFocal, "Focal species", rownames(selFocal)[1])) %>%
375    filter(Covariate != "(Intercept)") %>%
376    mutate(Label = unname(covNames[Covariate]))
377
378  coefPlot <-
379    ggplot(dotplotDF,
380           aes(x = RateRatio, y = Label,
381               xmin = RR_0.025, xmax = RR_0.975)) +
382    geom_errorbar(width = 0.1) +
383    geom_point(size = 2) +
384    geom_vline(xintercept = 1, linetype = 2, color = "darkred") +
385    facet_wrap(~ Response, scales = "free") +
386    theme_bw() +
387    theme(axis.title = element_text(size = 14),
388          axis.text = element_text(size = 9)) +
389    xlab("Rate ratio (multiplicative change in expected richness)") +
390    ylab("Covariate")
391  coefPlot
```

| **Line(s)** | **What it does, and why**                                                                                                                                                   |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 364 to 370  | `covNames`: readable labels for the plot                                                                                                                                    |
| 372 to 376  | Coefficient tables of both best models, without the intercept, with a label for each covariate                                                                              |
| 378 to 391  | The plot: rate ratio on the x axis, covariate on the y axis, [[Error Bars\|error bars]] for the CIs, a dashed line at 1, and one panel per response with its own scales (`scales = "free"`) |

### Lines 393 to 421: how the prediction curves are calculated

```text
393  # Predicted richness from the top model across each habitat covariate in
394  # it, holding the other covariates at their mean (0 for the _z covariates)
395  # and leaving out the Site effect (an average property), with a 95%
396  # confidence band from the fixed effects. The x axis is in the covariate's
397  # original units. Raw point values are shown behind.
398  predCurve <- function(fit, response) {
399    habVars <- intersect(c("SpCov3_z", "SpCov9_z", "SpCov27_z", "Tree50_z", "Scrub50_z"),
400                         names(fixef(fit)))
401    bind_rows(lapply(habVars, function(v) {
402      newDat <- tibble(x = seq(min(ptClean[[v]]), max(ptClean[[v]]), length.out = 100),
403                       SpCov3_z = 0, SpCov9_z = 0, SpCov27_z = 0, Tree50_z = 0, Scrub50_z = 0,
404                       WindMean = mean(ptClean$WindMean), SkyMean = mean(ptClean$SkyMean))
405      newDat[[v]] <- newDat$x
406      # Back to original units: x * SD + mean of the unstandardized column
407      rawCol <- sub("_z", "", v)
408      # Prediction on the log scale and its standard error, from the model
409      # matrix (X) and the covariance matrix of the fixed effects (V):
410      # SE = sqrt(diagonal of X V X')
411      X <- model.matrix(delete.response(terms(fit, fixed.only = TRUE)), newDat)
412      eta <- as.vector(X %*% fixef(fit))
413      se <- sqrt(rowSums((X %*% as.matrix(vcov(fit))) * X))
414      tibble(Covariate = rawCol,
415             Value = newDat$x * sd(ptClean[[rawCol]]) + mean(ptClean[[rawCol]]),
416             Predicted = exp(eta),
417             Lower = exp(eta - 1.96 * se),
418             Upper = exp(eta + 1.96 * se),
419             Response = response)
420    }))
421  }
```

This is the most mathematical code in the project.

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                             |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 399 to 400  | The habitat covariates in the model (`intersect()` of a list with the names of the model’s [[Fixed Effect\|fixed effects]])                                                                                                                                                                             |
| 401 to 405  | For each one, `newDat` holds 100 evenly spaced values from its minimum to its maximum, with the other habitat z-scores at 0 and wind and sky at their means                                                                                                                           |
| 407         | The name of the unstandardized column (“Tree50_z” becomes “Tree50”)                                                                                                                                                                                                                   |
| 411         | `X`, the [[Model Matrix\|model matrix]]: one row per prediction, with a column of 1s for the intercept and one column per predictor                                                                                                                                                                     |
| 412         | `eta = X β`: the predicted log richness for each row                                                                                                                                                                                                                                  |
| 413         | The standard error of each prediction on the log scale: the [[Square Root\|square root]] of the diagonal of X V X<sup>T</sup>, where V = `vcov(fit)` is the [[Variance-Covariance Matrix\|covariance matrix]] of the estimated coefficients. `rowSums((X %*% V) * X)` computes exactly that diagonal without building the whole matrix |
| 414 to 419  | Convert x back to original units (z × SD + mean), and the predictions and band ends back to species with `exp()`                                                                                                                                                                      |

The curves leave out the property random intercept (an average property), and the band shows the uncertainty of the fixed effects only.

### Lines 423 to 460: the prediction plot

```text
423  predDF <- bind_rows(predCurve(topRich, "All species"),
424                      predCurve(topFocal, "Focal species"))
425
426  rawDF <-
427    ptClean %>%
428    select(SpCov3, SpCov9, SpCov27, Tree50, Scrub50, CumRichness, CumFocalRichness) %>%
429    pivot_longer(c(CumRichness, CumFocalRichness), names_to = "Response", values_to = "Count") %>%
430    mutate(Response = recode(Response,
431                             CumRichness = "All species",
432                             CumFocalRichness = "Focal species")) %>%
433    pivot_longer(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
434                 names_to = "Covariate", values_to = "Value") %>%
435    semi_join(predDF %>% distinct(Covariate, Response), by = c("Covariate", "Response"))
436
437  # Clearer names for the plot panels
438  covLabels <- c(SpCov3 = "Spatial covariance (0.81 ha)",
439                 SpCov9 = "Spatial covariance (7.29 ha)",
440                 SpCov27 = "Spatial covariance (65.61 ha)",
441                 Tree50 = "Tree cover within 50 m (%)",
442                 Scrub50 = "Scrub cover within 50 m (%)")
443
444  predPlot <-
445    ggplot() +
446    geom_jitter(data = rawDF, aes(x = Value, y = Count),
447                height = 0.15, width = 0, alpha = 0.2) +
448    geom_ribbon(data = predDF, aes(x = Value, ymin = Lower, ymax = Upper),
449                fill = "darkred", alpha = 0.2) +
450    geom_line(data = predDF, aes(x = Value, y = Predicted),
451              color = "darkred", linewidth = 1) +
452    facet_wrap(~ Response + Covariate, scales = "free", nrow = 2,
453               labeller = labeller(Covariate = covLabels, .multi_line = FALSE)) +
454    theme_bw() +
455    theme(axis.title = element_text(size = 14),
456          axis.text = element_text(size = 9),
457          strip.text = element_text(size = 9)) +
458    xlab("Covariate value") +
459    ylab("Species per point (3 visits)")
460  predPlot
```

| **Line(s)** | **What it does, and why**                                                                                                                          |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| 423 to 424  | Prediction curves for both best models                                                                                                             |
| 426 to 435  | The observed values in “long” form (one row per point, response and covariate), keeping only the covariates in each response’s best model          |
| 438 to 442  | Panel titles                                                                                                                                       |
| 444 to 460  | The plot: jittered observed points, the [[Confidence Envelopes\|confidence band]] (`geom_ribbon`), the prediction line, and one panel per response and covariate in two rows |

### Lines 462 to 486: the boxplot and saving the figures

```text
462  # Boxplot of richness by site.
463  richnessPlot <-
464    ptClean %>%
465    pivot_longer(c(CumRichness, CumFocalRichness), names_to = "Response", values_to = "Count") %>%
466    mutate(Response = recode(Response,
467                             CumRichness = "All species",
468                             CumFocalRichness = "Focal species")) %>%
469    ggplot(aes(x = Site, y = Count)) +
470    geom_boxplot(fill = "grey85", outlier.shape = NA) +
471    geom_jitter(width = 0.15, height = 0.1, alpha = 0.3) +
472    facet_wrap(~ Response, scales = "free_y") +
473    theme_bw() +
474    theme(axis.title = element_text(size = 14),
475          axis.text = element_text(size = 11)) +
476    xlab("Property") +
477    ylab("Species per point (3 visits)")
478  richnessPlot
479
480  # Save figures
481  ggsave(here(FiguresPath, "RichnessBySite_Boxplot.png"),
482         plot = richnessPlot, width = 9, height = 4.5, dpi = 300)
483  ggsave(here(FiguresPath, "TopModel_RateRatios_Dotplot.png"),
484         plot = coefPlot, width = 9, height = 4.5, dpi = 300)
485  ggsave(here(FiguresPath, "TopModel_PredictedRichness.png"),
486         plot = predPlot, width = 10, height = 6, dpi = 300)
```

| **Line(s)** | **What it does, and why**                                                                                                                                             |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 463 to 478  | Boxplots of richness by property for both responses, with every point drawn and jittered (`outlier.shape = NA` stops the [[Boxplot\|boxplot]] from drawing [[Outlier\|outliers]] a second time) |
| 481 to 486  | `ggsave()` saves the three ggplot figures at 300 dots per inch                                                                                                        |

### Lines 488 to 494: record the software versions

```text
488  #=============================================================================
489  ## Record the R and package versions used (for the citations in the paper)
490  pkgs <- c("lme4", "MuMIn", "performance", "DHARMa", "glmmTMB", "tidyverse", "here")
491  pkgVersions <- sapply(pkgs, function(p) tryCatch(as.character(getNamespaceVersion(p)),
492                                                   error = function(e) NA_character_))
493  writeLines(c(R.version.string, paste(pkgs, pkgVersions)),
494             here(ResultsPath, "SessionInfo.txt"))
```

| **Line(s)** | **What it does, and why**                                                                                                                                                                                                                                                                                       |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 490 to 494  | Look up each package’s version (`NA` if a package is missing) and write the R version and [[Session Info\|package versions]] to SessionInfo.txt: R 4.5.1, lme4 2.0-6, MuMIn 1.48.19, performance 0.18.1, DHARMa 0.5.1, glmmTMB 1.1.14, tidyverse 2.0.0 and here 1.0.2 in your run. The citations in your paper use these versions |

## 10.5 Every output file

| **File**                                  | **Made by (analysis script lines)** | **What is in it**                                                                                          |
|-------------------------------------------|-------------------------------------|------------------------------------------------------------------------------------------------------------|
| RichnessBySite_Summary.csv                | 87 to 98                            | Points, mean, variance and variance-to-mean ratio of both responses by property                            |
| HabitatCorrelations_Spearman.csv          | 105 to 112                          | Spearman correlations among the five habitat covariates                                                    |
| ModelConvergence.csv                      | 161 to 173                          | `Singular` and `ConvergenceMessage` for all 16 Poisson models                                              |
| ModelSelection_Richness.csv               | 177, 183 to 184                     | AICc table, all species: coefficients, df, logLik, AICc, delta, weight                                     |
| ModelSelection_FocalRichness.csv          | 179, 185 to 186                     | AICc table, focal species                                                                                  |
| ModelSelection_GenPoisson_Sensitivity.csv | 240 to 262                          | AICc tables of the generalized Poisson refits, both responses                                              |
| TopModel_Diagnostics.csv                  | 267 to 288                          | Dispersion ratio and p, DHARMa dispersion and KS p-values, Moran’s I, generalized Poisson dispersion index |
| TopModel_Coefficients.csv                 | 297 to 322                          | Estimates, SEs, z, p, CIs and [[Interpreting Poisson Coefficients\|rate ratios]] for every model within 2 AICc of the best                        |
| SiteVariance_Explained.csv                | 328 to 336                          | Property variance in the null and best models, and the percent explained                                   |
| PropertyEffects.csv                       | 341 to 355                          | Each property’s random intercept and rate ratio, null and best models                                      |
| SessionInfo.txt                           | 490 to 494                          | R and package versions                                                                                     |
| DHARMa_Residuals_Richness.png             | 213 to 215                          | DHARMa plot, best all-species model                                                                        |
| DHARMa_Residuals_FocalRichness.png        | 216 to 218                          | DHARMa plot, best focal model                                                                              |
| TopModel_RateRatios_Dotplot.png           | 483 to 484                          | Rate ratio dot plot (paper Figure 2)                                                                       |
| TopModel_PredictedRichness.png            | 485 to 486                          | Prediction curves (paper Figure 3)                                                                         |
| RichnessBySite_Boxplot.png                | 481 to 482                          | Richness by property (paper Figure 1)                                                                      |

## 10.6 How to run the project, and what to check

1. In Finder, open Final_Draft_Submission/GrasslandBirdRichness and double-click **GrasslandBirdRichness.Rproj**. RStudio opens with the project folder set.

2. In the Files pane, open **GrasslandBirdRichness_Analysis.R**.

3. Click **Source** (or press Cmd + Shift + S). The analysis script runs the wrangling script itself. The whole run takes about a minute; the first run can take longer if packages need installing.

4. Check the [[Console|console]] for the sanity checks: 1,250 visits at 416 points, then 1,130 visits at 376 points, “3: 376” from the visit table, and 376 rows in `ptClean` with no missing values.

5. Open ModelConvergence.csv and confirm that every `Singular` is FALSE and every message is empty.

6. Compare the results files with the numbers in this guide and in the paper. With `set.seed(580)`, a re-run gives the same numbers.

**Common problems and fixes.**

| **Message or symptom**                                 | **Likely cause**                                                                   | **Fix**                                                              |
|--------------------------------------------------------|------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| A file “does not exist” in the data folder             | The script was opened without the `.Rproj`, so `here()` starts in the wrong folder | Close RStudio, open the `.Rproj`, run again                          |
| `could not find function "shelf"`                      | librarian could not be installed (no internet)                                     | Connect to the internet, or run `install.packages("librarian")`      |
| A package fails to install                             | No internet, or an old R version                                                   | Update R, then install the package by hand with `install.packages()` |
| Many messages about column types when reading the CSVs | Normal `read_csv()` messages                                                       | Nothing to fix                                                       |
| Convergence warnings in the console                    | The optimizer had trouble                                                          | Check ModelConvergence.csv; in the final run there were none         |

> [!question] Check yourself (Q14)
> In `fitCandidates()`, why is the formula built as text with `paste()` and then turned into a formula with `as.formula()`, instead of writing eight `glmer()` calls by hand?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q14|Q14 in Part 14]]

> [!question] Check yourself (Q15)
> Line 198 keeps the *first* visit of each round. Why must line 196 come before line 198 rather than after it?
> Answer: [[Project Deep Dive 14 - Answers to the Self-test Questions#Q15|Q15 in Part 14]]

## Connections
- **Concept notes linked in this part:** [[AICc]], [[Absolute Path]], [[Boxplot]], [[Categorical Variable]], [[Confidence Envelopes]], [[Console]], [[Convergence Warnings]], [[Data Frame]], [[Data Table Rows and Columns]], [[Delta AIC]], [[Distance Bands]], [[Error Bars]], [[Fixed Effect]], [[Focal Species]], [[Hessian Matrix]], [[Interpreting Poisson Coefficients]], [[Joins]], [[Lists in R]], [[Missing Values]], [[Model Matrix]], [[Model Ranking Tables]], [[Null Model]], [[Numerical Optimization]], [[Outlier]], [[Overdispersion]], [[Point Count Survey]], [[Predictor Variable]], [[Random Intercept]], [[Random Numbers and set.seed()]], [[Randomized Quantile Residuals]], [[Rate Ratio]], [[Session Info]], [[Spatial Covariance]], [[Square Root]], [[Standard Error]], [[Standardizing]], [[Stepwise Selection]], [[Strings in R]], [[Underdispersion]], [[Variance-Covariance Matrix]], [[check_overdispersion()]], [[librarian shelf()]], [[pivot_longer()]], [[z-test]]
- **Part of:** [[MOC 27 - Project Deep Dive and Presentation|MOC - Project Deep Dive and Presentation]]
- **Previous:** [[Project Deep Dive 09 - Limitations Honestly]]
- **Next:** [[Project Deep Dive 11 - How the Project Changed and Why]]
- **For the talk:** [[Presentation Study Guide - Dec 3]]
