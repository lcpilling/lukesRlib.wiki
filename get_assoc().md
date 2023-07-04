## Get modified tidy model output - good for PheWASing

To easily get tidy model output for a categorical or continuous exposure, including sample size, outcome, and model info. Idea is to make quick loops easy. For all exposures, it gets the N. For categorical exposures, the N is split by group, and a row is included for the reference category

Returns a tibble - summary statistics from a model 

### Options

 - `x` A string or vector of strings. The exposure variable name(s), found in `d`
 - `y` A string. The outcome variable name, found in `d` – if model is "coxph" then paste the survival object here e.g., "Surv(time, event)" where `time` and `event` are variables in `d`
 - `z` A string. The covariate formula (e.g., " + age + sex"), found in `d`
 - `d` A data.frame or tibble. The data
 - `model` A string. Default is "lm". The type of model to perform. Can also be "logistic" or "coxph"
 - `af` Logical. Default is FALSE. Should `x` be treated included in formula as `as.factor(x)` i.e., categorical
 - `note` A string. If you want to include a note like "All", "Males", "C282Y homozygotes" to describe the model or sample.
 - `get_fit` Logical. Default is FALSE. Get model fit? (for each model: lm=R2, logistic=McFadden's pseudo-R2, coxph=Harrell's c-statistic)
 - `scale_x` Logical. Default is FALSE. Apply scale() function to exposure?
 - `scale_y` Logical. Default is FALSE. Apply scale() function to outcome?
 - `inv_norm_x` Logical. Default is FALSE. Apply inv_norm() function to exposure?
 - `inv_norm_y` Logical. Default is FALSE. Apply inv_norm() function to outcome?
 - `subset_d` Logical. Default is TRUE. Subset `d` before passing to analysis (much quicker when multiple exposures/outcomes used)
 - `progress` Logical. Default is TRUE. Show progress bar from {purrr} `map()` function (useful when multiple exposures/outcomes provided)
 - `extreme_ps` Logical. Default is FALSE. If p==0 then return "extreme p-values" as strings.
 - `...` Other `tidy_ci()` options

### Examples

#### Categorical exposure in logistic regression - stratified analysis 

```R
get_assoc(x="smoking_status", y="chd", z="+age", d=ukb |> filter(sex==1), model="logistic", af=TRUE, note="Males")
#> A tibble: 3 x 12
#>   outcome exposure         estimate std.error statistic p.value conf.low conf.high     n n_cases model    note 
#>   <chr>   <chr>               <dbl>     <dbl>     <dbl>   <dbl>    <dbl>     <dbl> <dbl>   <dbl> <chr>    <chr>
#> 1 chd     smoking_status-0    NA       NA         NA    NA        NA         NA     1073     146 logistic Males
#> 2 chd     smoking_status-1     1.24     0.126      1.72  0.0852    0.970      1.59   918     180 logistic Males
#> 3 chd     smoking_status-2     1.48     0.181      2.16  0.0311    1.04       2.11   285      52 logistic Males
```

In the above example, the `estimate` is the Odds Ratio from a logistic regression model. The `n` and `n_cases` are directly from the model object and reflect those included in the model after excluding missing participants. The exposure is categorical, and a reference category line has been added to include the N and Ncases for that group. 

A vector of exposure or outcomes can be used to perform a "PheWAS".


#### Multiple exposures (e.g., proteins) and single outcome in CoxPH PheWAS

```R
x_vars = c("protein1", "protein2", "protein3","protein4")
get_assoc(x=x_vars, y="Surv(dementia_time,dementia)", z="+age+sex", d=ukb, model="coxph")
# A tibble: 4 × 12
#>   outcome  exposure estimate std.error statistic     p.value conf.low conf.high     n n_cases model
#>   <chr>    <chr>       <dbl>     <dbl>     <dbl>       <dbl>    <dbl>     <dbl> <int>   <dbl> <chr>
#> 1 dementia protein1    1.03     0.0296    1.08   0.280          0.974      1.09 51413    1328 coxph
#> 2 dementia protein2    1.05     0.0478    1.10   0.272          0.960      1.16 51173    1327 coxph
#> 3 dementia protein3    1.15     0.0261    5.22   0.000000181    1.09       1.21 51246    1321 coxph
#> 4 dementia protein4    0.996    0.0878   -0.0434 0.965          0.839      1.18 50991    1309 coxph
```

In the above example, the `estimate` is the Hazard Ratio from the CoxPH model. The `n` and `n_cases` are directly from the model object and reflect those included in the model after excluding missing participants.

