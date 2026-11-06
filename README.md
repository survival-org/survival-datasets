# survival-datasets

A collection of 34 publicly available, low-dimensional, right-censored survival datasets, together with the outer resampling splits used to evaluate models on them.

These are exactly the datasets and splits used in the benchmark by [Burk et al. (2026)](https://doi.org/10.1093/bioinformatics/btag186):

> L. Burk, J. Zobolas, B. Bischl, A. Bender, M. N. Wright, and R. Sonabend, "A Large-Scale Neutral Comparison Study of Survival Models on Low-Dimensional Data", Bioinformatics, vol. 42, no. 5, p. btag186, May 2026, doi: [10.1093/bioinformatics/btag186](https://doi.org/10.1093/bioinformatics/btag186).

The benchmark code lives at [slds-lmu/paper_2023_survival_benchmark](https://github.com/slds-lmu/paper_2023_survival_benchmark).
For the earlier version of the datasets and resamplings (arXiv preprint, 2024), use the [`v2024` tag](https://github.com/survival-org/survival-datasets/tree/v2024).

## Contents

- `datasets/<name>.csv`: one dataset per file, with the outcome in columns `time` (observed time, > 0) and `status` (1 = event, 0 = censored); all other columns are features.
  Rows with missing values have been removed.
  CSV does not preserve column types, so factor columns are read as character and need to be converted as appropriate.
- `resamplings/<name>.csv`: the outer resampling splits, in long format with columns `set` (`train` or `test`), `iteration`, and `row_id`.
  `row_id` is the 1-based row number in the corresponding dataset CSV.
  Splits are 3-fold cross-validation stratified by `status`, repeated 10, 5, or 1 times for datasets with fewer than 500, 500 to 2500, or more than 2500 events, respectively, giving 30, 15, or 3 iterations.

For example, the training and test data of the first iteration in R:

```r
data = read.csv("datasets/lung.csv")
splits = read.csv("resamplings/lung.csv")

train = data[splits$row_id[splits$set == "train" & splits$iteration == 1], ]
test = data[splits$row_id[splits$set == "test" & splits$iteration == 1], ]
```

## Datasets

| Dataset | Source | License | n | Features | Events | OpenML ID |
|---|---|---|--:|--:|--:|--:|
| aids.id | [JM](https://cran.r-project.org/package=JM) | GPL (>= 2) | 467 | 5 | 188 | [46130](https://www.openml.org/d/46130) |
| aids2 | [MASS](https://cran.r-project.org/package=MASS) | GPL-2 \| GPL-3 | 2814 | 4 | 1733 | [46158](https://www.openml.org/d/46158) |
| bladder0 | [frailtyHL](https://cran.r-project.org/package=frailtyHL) | Unlimited | 397 | 3 | 206 | [46172](https://www.openml.org/d/46172) |
| CarpenterFdaData | [simPH](https://cran.r-project.org/package=simPH) | GPL-3 | 408 | 25 | 262 | [46159](https://www.openml.org/d/46159) |
| cat_adoption | [modeldata](https://cran.r-project.org/package=modeldata) | MIT | 2257 | 18 | 1434 | [47176](https://www.openml.org/d/47176) |
| channing | [KMsurv](https://cran.r-project.org/package=KMsurv) | GPL (>= 3) | 458 | 2 | 176 | [46154](https://www.openml.org/d/46154) |
| check_times | [modeldata](https://cran.r-project.org/package=modeldata) | MIT | 13626 | 22 | 13523 | [47177](https://www.openml.org/d/47177) |
| child | [eha](https://cran.r-project.org/package=eha) | GPL (>= 2) | 26574 | 4 | 5616 | [46147](https://www.openml.org/d/46147) |
| colrec | [relsurv](https://cran.r-project.org/package=relsurv) | GPL | 5578 | 5 | 4602 | [46145](https://www.openml.org/d/46145) |
| cost | [pec](https://cran.r-project.org/package=pec) | GPL (>= 2) | 518 | 13 | 404 | [46148](https://www.openml.org/d/46148) |
| dataFTR | [RISCA](https://cran.r-project.org/package=RISCA) | GPL (>= 2) | 2206 | 2 | 300 | [46149](https://www.openml.org/d/46149) |
| dataSTR | [RISCA](https://cran.r-project.org/package=RISCA) | GPL (>= 2) | 546 | 4 | 101 | [46150](https://www.openml.org/d/46150) |
| e1684 | [smcure](https://cran.r-project.org/package=smcure) | GPL-2 | 284 | 3 | 196 | [46157](https://www.openml.org/d/46157) |
| flchain | [survival](https://cran.r-project.org/package=survival) | LGPL (>= 2) | 4000 | 7 | 1082 | [46161](https://www.openml.org/d/46161) |
| gbsg | pycox (Python) | BSD-2 | 2232 | 7 | 1267 | [46131](https://www.openml.org/d/46131) |
| grace | [mlr3proba](https://cran.r-project.org/package=mlr3proba) | LGPL-3 | 1000 | 6 | 324 | [46168](https://www.openml.org/d/46168) |
| hdfail | [frailtySurv](https://cran.r-project.org/package=frailtySurv) | LGPL-2 | 52410 | 5 | 2881 | [46167](https://www.openml.org/d/46167) |
| kidtran | [KMsurv](https://cran.r-project.org/package=KMsurv) | GPL (>= 3) | 863 | 3 | 140 | [46155](https://www.openml.org/d/46155) |
| liver | [joineR](https://cran.r-project.org/package=joineR) | GPL-3 | 488 | 2 | 292 | [46160](https://www.openml.org/d/46160) |
| lung | [survival](https://cran.r-project.org/package=survival) | LGPL (>= 2) | 167 | 8 | 120 | [46162](https://www.openml.org/d/46162) |
| metabric | pycox (Python) | BSD-2 | 1903 | 9 | 1103 | [46142](https://www.openml.org/d/46142) |
| mgus | [survival](https://cran.r-project.org/package=survival) | LGPL (>= 2) | 176 | 7 | 165 | [46163](https://www.openml.org/d/46163) |
| nafld1 | [survival](https://cran.r-project.org/package=survival) | LGPL (>= 2) | 12588 | 5 | 1018 | [46164](https://www.openml.org/d/46164) |
| nwtco | [survival](https://cran.r-project.org/package=survival) | LGPL (>= 2) | 4028 | 3 | 571 | [46165](https://www.openml.org/d/46165) |
| ova | [dynpred](https://cran.r-project.org/package=dynpred) | GPL (>= 2) | 358 | 5 | 266 | [46151](https://www.openml.org/d/46151) |
| rdata | [relsurv](https://cran.r-project.org/package=relsurv) | GPL | 1040 | 3 | 547 | [46146](https://www.openml.org/d/46146) |
| std | [KMsurv](https://cran.r-project.org/package=KMsurv) | GPL (>= 3) | 877 | 21 | 347 | [46156](https://www.openml.org/d/46156) |
| support | pycox (Python) | BSD-2 | 4000 | 14 | 2705 | [46144](https://www.openml.org/d/46144) |
| tumor | [pammtools](https://cran.r-project.org/package=pammtools) | MIT | 776 | 7 | 375 | [46171](https://www.openml.org/d/46171) |
| uis | [quantreg](https://cran.r-project.org/package=quantreg) | GPL (>= 2) | 575 | 12 | 464 | [46153](https://www.openml.org/d/46153) |
| veteran | [survival](https://cran.r-project.org/package=survival) | LGPL (>= 2) | 137 | 6 | 128 | [46166](https://www.openml.org/d/46166) |
| wa_churn | [modeldata](https://cran.r-project.org/package=modeldata) | MIT | 7032 | 18 | 1869 | [47178](https://www.openml.org/d/47178) |
| wbc1 | [dynpred](https://cran.r-project.org/package=dynpred) | GPL (>= 2) | 190 | 2 | 109 | [46152](https://www.openml.org/d/46152) |
| whas | [mlr3proba](https://cran.r-project.org/package=mlr3proba) | LGPL-3 | 481 | 9 | 249 | [46169](https://www.openml.org/d/46169) |

Features are counted before any encoding of categorical variables.
Licenses are those of the source packages.

## Preprocessing

The datasets were retrieved from the listed R packages (and the Python package pycox) and minimally preprocessed: recoding outcome variables to `time` and `status`, removing identifier and post-baseline variables, recoding some categorical variables, coarsening time in `hdfail` (days) and `nafld1` (weeks), and removing observations with missing values or `time` equal to 0.
The code for this is in [`scripts/import_datasets.R`](https://github.com/slds-lmu/paper_2023_survival_benchmark/blob/main/scripts/import_datasets.R) of the benchmark repository.

The files in this repository are the reference versions.
Re-running the preprocessing code with current package versions does not reproduce all of them exactly:

- `flchain` is a random subsample of 4000 of the 7871 complete observations, for which no code or seed has been preserved.
- `colrec` and `rdata` require [relsurv](https://cran.r-project.org/package=relsurv) 2.2-9 or earlier, as later versions changed the date class of the `diag` and `year` columns.
