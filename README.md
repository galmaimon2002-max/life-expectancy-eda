## Project Overview
The goal of this project is to conduct an exploratory data analysis (EDA) of the World Health Organization (WHO) Life Expectancy dataset to examine how health, nutritional, immunization, mortality, and socioeconomic indicators relate to global life expectancy across **Developed** and **Developing** nations between 2000 and 2015.

* **Chosen Dataset:** World Health Organization (WHO) Global Life Expectancy Dataset (`Life_Expectancy_Data.csv`).
* **Central Research Questions:**
  1. How are population-level nutritional indicators (`BMI`, `thinness 1-19 years`, `thinness 5-9 years`) related to `Life expectancy`, and does this relationship differ between Developed and Developing countries?
  2. Is higher `Alcohol` consumption associated with lower `Life expectancy` and higher `Adult Mortality`, or is the observed relationship confounded by a country's development status (`Status`)?
  3. Which countries recorded the largest increase or sharpest decline in `Life expectancy` over time (2000–2015), and which other variables shifted concurrently in those nations?

## Dataset Description
* **Source:** [Life Expectancy (WHO) Dataset on Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who), compiled and published by Kumar Rajarshi from the World Health Organization's Global Health Observatory (GHO) and the United Nations (UN) databases.
* **Dataset Size:** **2,938 observations** (rows) and **22 variables** (columns), covering **193 countries** over a 16-year period (**2000–2015**).
* **Key Variables (Grouped by Analytical Role & Research Questions):**
  * **Target & Structural Variables (Core Framework):**
    * `Life expectancy` *(Target Variable)* — Average life expectancy at birth (in years).
    * `Status` — Development status of the country (`Developed` or `Developing`), serving as the primary stratification and confounding variable.
    * `Country` & `Year` — Name of the country (193 countries) and year of observation (2000–2015), used to track longitudinal changes.
  * **Nutritional Indicators (Research Question 1):**
    * `BMI` — Average Body Mass Index of the entire population.
    * `thinness 1-19 years` & `thinness 5-9 years` — Prevalence of thinness among children and adolescents aged 10–19 and 5–9 (%).
  * **Alcohol & Mortality Indicators (Research Question 2):**
    * `Alcohol` — Recorded per capita (15+) alcohol consumption (in liters of pure alcohol).
    * `Adult Mortality` — Probability of dying between ages 15 and 60 per 1,000 population.
  * **Longitudinal & Socioeconomic Indicators (Research Question 3):**
    * `HIV/AIDS` — Deaths per 1,000 live births due to HIV/AIDS (ages 0–4).
    * `GDP` — Gross Domestic Product per capita (in USD).
    * `Schooling` — Average number of years of formal schooling (years).

## Tools and Libraries
* **Programming Language:** Python 3
* **Development Environment:** Google Colab (Jupyter Notebook)
* **Libraries Used:**
  * `kagglehub` & `os` — Programmatic downloading of the dataset directly from Kaggle and file path management.
  * `pandas` — Data loading, cleaning, handling missing values and outliers, grouped aggregations, and correlation matrices.
  * `numpy` — Numerical operations (`np.nan` handling) and statistical metrics (mean, standard deviation, median, percentiles, and IQR).
  * `matplotlib` (`matplotlib.pyplot`) — Customizing visualizations, figure layouts, subplots, reference lines, labels, and titles.
  * `seaborn` — Statistical visualizations, including distributions, boxplots, scatter plots with regression trendlines, and heatmaps.

    ## Analysis

### Analysis Steps
1. **Data Inspection & Quality Audit:** Checked dimensions, data types, unique values, duplicate rows (`0` exact or `(Country, Year)` duplicates), missing-value patterns across `Status`, `Year`, and `Country`, suspicious default zeros, unit inconsistencies, and biologically implausible values (`1,422` records with `BMI < 10` or `BMI > 50`).
2. **Targeted Data Cleaning:** Replaced implausible `BMI` values (`< 10` or `> 50`) with `NaN` in a cleaned copy (`df_bmi_clean`) without dropping rows, preserving all `2,938` observations.
3. **Univariate & Bivariate Exploration:** Examined distributions of key numerical (`Life expectancy`, cleaned `BMI`, `Alcohol`) and categorical (`Status`, `Country`, `Year`) variables, and analyzed relationships between variable pairs and across development groups.
4. **Robustness Testing & Manual Validation:** Challenged a key conclusion through sensitivity experiments (excluding outliers and comparing population subgroups) and manually verified summary statistics via Python loops against built-in `pandas` functions.

### Key Statistical Methods Used
* **Descriptive Statistics (Univariate):**
  * *Measures of Center & Spread:* Mean, median (`Q2`), minimum, maximum, range, standard deviation, variance, quartiles (`Q1`, `Q3`), interquartile range (`IQR`), and skewness.
  * *Categorical Distributions:* Absolute frequency and relative frequency (`%`) tables.
* **Correlation Analysis (Bivariate):**
  * **Pearson correlation ($r$):** Used to measure linear relationships (including before-and-after cleaning checks for `BMI` vs. `Life expectancy`).
  * **Spearman rank correlation ($\rho$):** Compared against Pearson for `BMI` vs. `Life expectancy` to capture monotonic/non-linear patterns.
  * **Kendall's tau ($\tau$):** Compared against Pearson for `Alcohol` vs. `Life expectancy` to assess rank-based association under skewness and ties.
* **Group Comparison & Stratification:**
  * Compared distributions across `Developed` vs. `Developing` countries using **boxplots** and group summary statistics.
  * **Stratified Correlation Analysis:** Split global relationships by `Status` to detect confounding effects (identifying Simpson's Paradox in `Alcohol` consumption).
* **Sensitivity & Robustness Checks:**
  * Before-and-after data cleaning impact analysis (`BMI`), outlier-exclusion recalculation, and subgroup comparison.
  * **Manual Statistical Computation:** Implemented mean, population variance, and standard deviation from scratch using Python loops to compare against `pandas` default sample estimators.
* **Statistical Visualizations:** Histograms (with mean/median reference lines), scatter plots, and boxplots.

## Key Findings

1. **~10–12 Year Life Expectancy Gap Between Development Groups:**
   * Globally, `Life expectancy` is left-skewed (mean: **69.22 years**, median: **72.10**, range: **36.30–89.00**).
   * `Developed` countries (`n = 512`, **17.43%** of the dataset) record a mean of **79.20 years** (median: **79.25**, SD: **3.93**, IQR: **4.9**), compared to **67.11 years** (median: **69.00**, SD: **9.01**, IQR: **12.9**) in `Developing` countries (`n = 2,416` valid target records, **82.57%** of all rows)—more than double the dispersion.

2. **Correlation Reversal in `Alcohol` vs. `Life expectancy` After Stratification (Simpson's Paradox):**
   * Across the full dataset (`n = 2,735`), `Alcohol` and `Life expectancy` show a positive correlation (Pearson `r = 0.4049`, Kendall `τ = 0.2952`).
   * After stratifying by `Status`, the correlation reverses to **negative** within `Developed` countries (`n = 484`; `r = -0.2878`, `τ = -0.2573`) and drops by half within `Developing` countries (`n = 2,251`; `r = 0.2034`, `τ = 0.1486`).
   * `Developed` nations average nearly 3× higher recorded alcohol consumption (**9.83** vs. **3.49 liters**) alongside ~12 years higher average life expectancy (**79.12** vs. **67.03 years**).

3. **Widespread `BMI` Anomalies and Subgroup Divergence:**
   * **1,422 out of 2,938 records (48.4%)** contain biologically implausible `BMI` values (`< 10` or `> 50`). Replacing them with `NaN` shifts the overall `BMI`–`Life expectancy` Pearson correlation slightly from `r = 0.5677` to `r = 0.5272` (`n = 1,482`, Spearman `ρ = 0.5429`), while `1.5 × IQR` outlier filtering removes `0` additional rows.
   * Within the cleaned subset, `Developing` countries account for **98.0%** of valid observations (`n = 1,453`) with a moderate positive correlation (`r = 0.5531`, `ρ = 0.5527`), whereas `Developed` countries drop to **2.0%** (`n = 29`) with virtually no linear correlation (`r = 0.0069`, `ρ = 0.1131`).
  
<img width="756" height="535" alt="image" src="https://github.com/user-attachments/assets/444ffb2d-da49-44f9-ba34-d4e6d21bd7df" />

## How to Run
1. **Open the Notebook in Google Colab:**
   * Click here to open directly: [Open `life_expectancy_eda.ipynb` in Google Colab](https://colab.research.google.com/github/galmaimon2002-max/life-expectancy-eda/blob/main/life_expectancy_eda.ipynb)
   * Alternatively, open [Google Colab](https://colab.research.google.com/), go to **File → Open notebook → GitHub**, enter `https://github.com/galmaimon2002-max/life-expectancy-eda`, and select `life_expectancy_eda.ipynb`.
2. **Load the Dataset:**
   * **Automatic (Default):** No manual upload is required. The first code cell automatically downloads the dataset from Kaggle (`kumarajarshi/life-expectancy-who`) using `kagglehub` and loads `Life Expectancy Data.csv`.
   * **Offline Backup:** A copy of the dataset (`Life_Expectancy_Data.csv`) is also included in this repository if you prefer to load it locally.
3. **Required Libraries:**
   * **In Google Colab:** All required libraries (`kagglehub`, `os`, `pandas`, `numpy`, `matplotlib`, `seaborn`) are pre-installed. If `kagglehub` is missing, run `!pip install kagglehub` in a code cell.
   * **Running Locally (Optional):** Install the required libraries using `pip install kagglehub pandas numpy matplotlib seaborn`.
4. **Run the Analysis:**
   * In Google Colab, click **Runtime → Run all** from the top menu to execute all cells in order and reproduce the full analysis and charts.

## Limitations
* **Severe Data-Quality Anomalies (`BMI`):** Nearly half of the dataset (`1,422` out of `2,938` rows) contained biologically implausible `BMI` values (`< 10` or `> 50`). Replacing these values with `NaN` leaves only `n = 29` valid `BMI` observations for `Developed` countries (`2.0%` of the cleaned subset), resulting in an unrepresentative sample with limited statistical power for that group.
* **High Heterogeneity & Group Imbalance (`Developing` Countries):** `Developing` countries account for `82.57%` of all observations and exhibit a very wide dispersion in `Life expectancy` (`SD = 9.01`, spanning `36.3` to `89.0` years). Grouping them under a single binary `Status` label masks substantial regional and economic differences within the group.
* **Missing Values & Reporting Bias:** Several key indicators contain substantial missingness (such as `Population`, `Hepatitis B`, and `GDP`), and `Alcohol` includes over `600` near-zero observations alongside unrecorded consumption—which can distort raw global correlations.
* **Observational & Aggregated Data (Correlation vs. Causation):** Because the dataset consists of observational, country-year aggregated records rather than individual-level data, the findings reflect macro-level statistical associations and cannot be interpreted as causal relationships.

