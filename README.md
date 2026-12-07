# Reanalysis of Rodrigues et al., Eur J Clin Nutr 2026

Code for the Correspondence "Dietary convergence precludes conclusions about macronutrient
composition" by Adrián Soto-Mota, commenting on:

Rodrigues IG, et al. A 6-month randomized clinical trial to test the effect of different
dietary interventions on abdominal fat components and cardiometabolic profile in overweight
adults. Eur J Clin Nutr. 2026. https://doi.org/10.1038/s41430-026-01845-9

## Contents

| File | Description |
|---|---|
| `ejcn_rodrigues_reanalysis.Rmd` | Reproduces every number in the Correspondence (Tables 1 and 2 and the text) |
| `ejcn_rodrigues_reanalysis.html` | Knitted output of the Rmd |

## How to run

Open the Rmd in RStudio and knit it, or run:

```r
rmarkdown::render("ejcn_rodrigues_reanalysis.Rmd")
```

Only base R and `rmarkdown` are required. No data files are needed.

## Data

All inputs are summary statistics typed from Tables 2 to 4 of the original article. No
individual participant data were used.

## What the Rmd contains

1. Achieved versus prescribed dietary contrast (Table 1 of the Correspondence).
2. The authors' post hoc power, shown to be observed power.
3. Reconstruction of the SD of change, which the article does not report.
4. Between-diet differences, minimum detectable differences and power (Table 2).
5. Sensitivity analyses: equivalence tests (TOST) and Bayes factors (Table 2).
6. The effect of the full prescription that the trial would have needed to reach 80% power
   (Table 2 and text).

## Contact

Adrián Soto-Mota, adrian.sotom@incmnsz.mx
