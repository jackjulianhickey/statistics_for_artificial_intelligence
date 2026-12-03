# ST5001 — Statistics for Artificial Intelligence

Coursework, lecture scripts, and assignments for **ST5001: Statistics for Artificial Intelligence**, completed as part of the **MSc in Artificial Intelligence** at the **University of Galway** (Semester 1).

## Repository Structure

```text
.
├── week_02/
│   ├── week_02_circles_clt.Rmd       # Central Limit Theorem simulation & sampling distributions
│   └── diameters.csv                 # Circle diameter dataset
├── week_04/
│   ├── week_04_distributions.Rmd     # Binomial and Poisson distribution exercises
│   └── week_04_lectures.R            # Lecture scratch script
├── assignment_03/
│   ├── ST5001_assignment_03.Rmd      # Ankle fracture RCT analysis (AOFAS scores, 1/2-sample inference, tolerance intervals)
│   └── Ankle_Fractures.csv           # Trial dataset (60 patients, Cast Immobilisation vs. Early Mobilisation)
├── assignment_04/
│   ├── ST5001_assignment_04_ab_test.Rmd  # Website A/B experiment (Welch t-test, bootstrap CIs, two-proportion test, tolerance intervals)
│   ├── ST5001_assignment_04_brief.pdf    # Assignment brief
│   └── ab_test.csv                       # A/B test dataset
├── certificates/
│   └── intro_to_r_cert.pdf           # Introduction to R completion certificate
├── .gitignore
└── README.md
```

## Contents

### Weekly Labs & Lectures
- **`week_02/`** — Central Limit Theorem (CLT) exploration using random samples from the `diameters.csv` population.
- **`week_04/`** — Discrete probability distributions in R (Binomial and Poisson distributions, including football goal modelling).

### Assignments
- **`assignment_03/`** — Statistical analysis of a 60-patient randomised controlled trial comparing Cast Immobilisation vs. Early Mobilisation after ankle fracture fixation, using 24-week AOFAS scores, numerical/graphical summaries, one- and two-sample inference, and tolerance intervals.
- **`assignment_04/`** — End-to-end analysis of a website A/B test comparing visit times and query resolution rates across Variants A and B using Welch's *t*-test, two-proportion tests, bootstrap confidence intervals, probability estimates, and 95%/95% tolerance intervals.

### Certificates
- **`certificates/`** — Supporting module certificates (`intro_to_r_cert.pdf`).

## Getting Started

### Prerequisites
- [R](https://cran.r-project.org/) (4.x recommended)
- [RStudio](https://posit.co/download/rstudio-desktop/) (optional, for knitting `.Rmd` files)

### Required R Packages

```r
install.packages(c(
  "tidyverse",
  "ggridges",
  "viridis",
  "ggpubr",
  "infer",
  "table1",
  "tolerance",
  "knitr",
  "rmarkdown",
  "devtools"
))

# Optional (used in week_04_distributions.Rmd):
# devtools::install_github("jalapic/engsoccerdata")
```

### Rendering Reports

Knitted `.html` outputs are excluded via `.gitignore` to keep the repository source-only. To render any report locally, open the `.Rmd` file in RStudio and click **Knit**, or run from the file's directory:

```r
rmarkdown::render("ST5001_assignment_04_ab_test.Rmd")
```
