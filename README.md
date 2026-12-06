# Manager Gender and Technology Adoption in Peruvian Firms, 2010–2023

Code for my final project in **KAN-CEAPV2505U Econometric Analysis of Firm Data** at Copenhagen Business School.

**Research question:** Are Peruvian formal firms with a female top manager less likely to adopt technology once unobserved, time-constant firm differences are taken into account, and how did this gap change between 2010, 2017 and 2023?

Technology adoption is measured by two binary outcomes:
- the firm has its own **website**
- the firm holds an internationally recognised **quality certification**

## What the analysis does

All of the analysis is in one R Markdown notebook, `peru_gender_technology_panel.Rmd`. It:

1. **Builds the panel.** It links three waves of the World Bank Enterprise Surveys for Peru (2010, 2017, 2023) through the 2017 firm identifier, which is the same in both source files. The result is an unbalanced panel of 2,258 firms and 2,990 firm-year observations.
2. **Estimates linear probability models** with pooled OLS, random effects and fixed effects. Standard errors are clustered by firm.
3. **Checks the functional form with a probit.** It reports average partial effects, with standard errors from a firm-cluster bootstrap.
4. **Tests RE against FE with the Mundlak test.** This is a cluster-robust Wald test on the firm averages.
5. **Runs selection tests for unbalanced panels:**
   - FE with a lead of the selection indicator
   - FE with a lag of the selection indicator
   - RE with the number of waves observed (T_i)
6. **Runs robustness checks:**
   - all three estimators on a common sample
   - sector and region added to FE
   - survey weights
   - a separate 2017 gap
   - a lead of manager gender as a strict-exogeneity diagnostic
7. **Writes every table and figure** used in the paper.

`peru_gender_technology_panel.html` is the rendered notebook. You can read it without running anything.

## Repository structure

```
.
├── peru_gender_technology_panel.Rmd    # full analysis
├── peru_gender_technology_panel.html   # rendered output
├── data/                               # survey files go here (not included, see below)
├── tables/                             # created by the notebook
└── figures/                            # created by the notebook
```

## Data

The survey microdata are **not included** in this repository, because the World Bank's terms of use don't allow it. To get them:

1. Register for a free account at https://www.enterprisesurveys.org and request access to the Peru microdata.
2. Download the **Stata (.dta)** versions of these two files:

   | File | Contents | World Bank reference |
   |---|---|---|
   | `Peru_2006_2010_2017.dta` | Peru Enterprise Survey 2006–2017, panel data (the 2010 wave is used) | PER_2006-2017_ES-P_v01_M |
   | `Peru_2017_2023.dta` | Peru 2017–2023 panel file (2017 wave and the 2023 WBES) | PER_2023_WBES_v01_M |

3. Put both files in `data/` and keep the file names exactly as shown above.

## Running the analysis

You need R with these packages installed:

```r
install.packages(c("haven", "dplyr", "tidyr", "plm", "sandwich", "lmtest",
                   "ggplot2", "scales", "knitr", "rmarkdown"))
```

The notebook calls `tidyr` and `scales` with `::` and doesn't attach them, but they still need to be installed.

From the repository folder, render the notebook:

```r
rmarkdown::render("peru_gender_technology_panel.Rmd")
```

## Output

The notebook writes:
- the LaTeX tables, `tables/tab1_desc.tex` to `tables/tab4_robust.tex`
- the figure, `figures/fig1_outcomes.pdf`

The LaTeX paper reads these files from `paper/tables/` and `paper/figures/`. After rendering, copy them there:

```bash
cp tables/* ../paper/tables/ && cp figures/* ../paper/figures/
```

## Author

Carla de Erausquin, Copenhagen Business School, 2026
