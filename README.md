## Project Overview
The goal of this project is to conduct an exploratory data analysis (EDA) of the World Health Organization (WHO) Life Expectancy dataset to examine how health, nutritional, immunization, mortality, and socioeconomic indicators relate to global life expectancy across **Developed** and **Developing** nations between 2000 and 2015.

- **Chosen Dataset:** World Health Organization (WHO) Global Life Expectancy Dataset (`Life_Expectancy_Data.csv`).
- **Central Research Questions:**
  1. How are population-level nutritional indicators (`BMI`, `thinness 1-19 years`, `thinness 5-9 years`) related to `Life expectancy`, and does this relationship differ between Developed and Developing countries?
  2. Is higher `Alcohol` consumption associated with lower `Life expectancy` and higher `Adult Mortality`, or is the observed relationship confounded by a country's development status (`Status`)?
  3. Which countries recorded the largest increase or sharpest decline in `Life expectancy` over time (2000–2015), and which other variables shifted concurrently in those nations?

## Dataset Description
- **Source:** [Life Expectancy (WHO) Dataset on Kaggle](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who), compiled and published by Kumar Rajarshi from the World Health Organization's Global Health Observatory (GHO) and the United Nations (UN) databases.
- **Dataset Size:** **2,938 observations** (rows) and **22 variables** (columns), covering **193 countries** over a 16-year period (**2000–2015**).
- **Key Variables (Grouped by Analytical Role & Research Questions):**
  - **Target & Structural Variables (Core Framework):**
    - `Life expectancy` *(Target Variable)* — Average life expectancy at birth (in years).
    - `Status` — Development status of the country (`Developed` or `Developing`), serving as the primary stratification and confounding variable.
    - `Country` & `Year` — Name of the country (193 countries) and year of observation (2000–2015), used to track longitudinal changes.
  - **Nutritional Indicators (Research Question 1):**
    - `BMI` — Average Body Mass Index of the entire population.
    - `thinness 1-19 years` & `thinness 5-9 years` — Prevalence of thinness among children and adolescents aged 10–19 and 5–9 (%).
  - **Alcohol & Mortality Indicators (Research Question 2):**
    - `Alcohol` — Recorded per capita (15+) alcohol consumption (in liters of pure alcohol).
    - `Adult Mortality` — Probability of dying between ages 15 and 60 per 1,000 population.
  - **Longitudinal & Socioeconomic Indicators (Research Question 3):**
    - `HIV/AIDS` — Deaths per 1,000 live births due to HIV/AIDS (ages 0–4).
    - `GDP` — Gross Domestic Product per capita (in USD).
    - `Schooling` — Average number of years of formal schooling (years).

## Tools and Libraries
- **Programming Language:** Python 3
- **Development Environment:** Google Colab (Jupyter Notebook)
- **Libraries Used:**
  - `pandas` — Data loading, cleaning, handling missing values and outliers, grouped aggregations, and correlation matrices.
  - `numpy` — Numerical operations (`np.nan` handling) and statistical metrics (mean, standard deviation, median, percentiles, and IQR).
  - `matplotlib` (`matplotlib.pyplot`) — Customizing visualizations, figure layouts, subplots, reference lines, labels, and titles.
  - `seaborn` — Statistical visualizations, including distributions, boxplots, scatter plots with regression trendlines.

## Analysis

### Analysis Steps
1. **Data Inspection & Quality Audit:** Normalized column names (removing extra/double spaces), checked dimensions, data types, unique values, duplicate rows (`0` exact or `(Country, Year)` duplicates), missing-value patterns across `Status`, `Year`, and `Country`, suspicious default zeros, and year-by-year dropped-zero / reporting-drop anomalies across `BMI`, `Adult Mortality`, `Polio`, and `thinness 1-19 years`.
2. **Targeted Data Cleaning:** Restored the dropped-zero digit in **283 rows (`BMI < 10`)** while preserving all `2,938` observations, and flagged sudden single-year reporting drops in `Adult Mortality` (`310` rows), `Polio` (`144` rows), and `thinness 1-19 years` (`15` rows) using a 5-year rolling median threshold (`< 0.3 × median`) for sensitivity checks.
3. **Univariate & Bivariate Exploration:** Examined distributions of key numerical (`Life expectancy`, restored `BMI`, `Alcohol`) and categorical (`Status`, `Country`, `Year`) variables, analyzed stratified relationships across development groups (`BMI`, `thinness 1-19 years`, `Alcohol`, `Adult Mortality`), and tracked longitudinal shifts in `Life expectancy` (2000–2015).
4. **Robustness Testing & Manual Validation:** Challenged key conclusions through sensitivity experiments (before-and-after cleaning checks, outlier/drop masking, and subgroup comparisons) and manually verified summary statistics via Python loops against built-in `pandas` functions.

### Key Statistical Methods Used
- **Descriptive Statistics (Univariate):**
  - *Measures of Center & Spread:* Mean, median (`Q2`), minimum, maximum, range, standard deviation, variance, quartiles (`Q1`, `Q3`), interquartile range (`IQR`), and skewness.
  - *Categorical Distributions:* Absolute frequency and relative frequency (`%`) tables.
- **Correlation Analysis (Bivariate):**
  - **Pearson correlation ($r$):** Used to measure linear relationships (including before-and-after cleaning checks for `BMI` vs. `Life expectancy`).
  - **Spearman rank correlation ($\rho$):** Compared against Pearson for `BMI`, `thinness 1-19 years`, and `Adult Mortality` to capture monotonic/non-linear patterns.
  - **Kendall's tau ($\tau$):** Compared against Pearson for `Alcohol` vs. `Life expectancy` to assess rank-based association under skewness and ties.
- **Group Comparison & Stratification:**
  - Compared distributions across `Developed` vs. `Developing` countries using **boxplots** and group summary statistics.
  - **Stratified Correlation Analysis:** Split global relationships by `Status` to detect confounding effects (identifying Simpson's Paradox in `Alcohol` consumption).
- **Sensitivity & Robustness Checks:**
  - Before-and-after data cleaning impact analysis (`BMI`), flagged-drop masking (`Adult Mortality`, `thinness 1-19 years`), and subgroup comparison.
  - **Manual Statistical Computation:** Implemented mean, population variance, and standard deviation from scratch using Python loops to compare against `pandas` default sample estimators.
- **Statistical Visualizations:** Histograms (with mean/median reference lines), scatter plots, and boxplots.

## Key Findings

1. **~10–12 Year Life Expectancy Gap Between Development Groups:**
   - Globally, `Life expectancy` is left-skewed (mean: **69.22 years**, median: **72.10**, range: **36.30–89.00**).
   - `Developed` countries (`n = 512`, **17.43%** of the dataset) record a mean of **79.20 years** (median: **79.25**, SD: **3.93**, IQR: **4.9**), compared to **67.11 years** (median: **69.00**, SD: **9.01**, IQR: **12.9**) in `Developing` countries (`n = 2,416` valid target records, **82.57%** of all rows)—more than double the dispersion.

2. **Correlation Reversal in `Alcohol` Relationships After Stratification (Simpson's Paradox):**
   - Across the full dataset (`n = 2,735`), `Alcohol` and `Life expectancy` show a positive correlation (Pearson `r = 0.4049`, Kendall `τ = 0.2952`). After stratifying by `Status`, the correlation reverses to **negative** within `Developed` countries (`n = 484`; `r = -0.2878`, `τ = -0.2573`) and drops by half within `Developing` countries (`n = 2,251`; `r = 0.2034`, `τ = 0.1486`), as `Developed` nations average nearly 3× higher recorded alcohol consumption (**9.83** vs. **3.49 liters**) alongside ~12 years higher average life expectancy (**79.12** vs. **67.03 years**).
   - The same reversal appears in `Alcohol` vs. `Adult Mortality` (after masking `310` flagged sudden drops, `n = 2,435`): the global correlation is negative (`r = -0.2228`, `ρ = -0.2622`), but flips to **positive** within `Developed` countries (`n = 431`; `r = 0.1960`, `ρ = 0.3436`) and nears zero within `Developing` countries (`n = 2,004`; `r = -0.0292`, `ρ = -0.0611`).

3. **Dropped-Zero Restoration in `BMI`, Subgroup Divergence, and `thinness 1-19 years`:**
   - Rather than applying a `10–50` range filter (which discards most of the column and leaves only `n = 29` `Developed` rows from Japan and Singapore), restoring the dropped-zero digit in **283 rows (`BMI < 10`)** preserves all **2,904** valid `BMI` values (**2,896** complete `BMI`–`Life expectancy` pairs) and raises the overall correlation by **+0.1516**—from raw `r = 0.5677` (`ρ = 0.5853`) to **Pearson `r = 0.7192`** (**Spearman `ρ = 0.7209`**).
   - Within the restored dataset, `Developing` countries (`n = 2,384` pairs, **82.3%**) maintain a strong positive correlation (`r = 0.6899`, `ρ = 0.7016`, up `+0.1342` from raw `r = 0.5557`), whereas `Developed` countries (`n = 512` pairs, **17.7%**) show virtually no correlation both before (`r = -0.0440`) and after (`r = -0.0665`, `ρ = 0.0938`) cleaning.
   - **Variable Meaning Caveat:** Even after restoration, the exact definition of the `BMI` column remains unclear—values in the **60–90** range cannot represent average human BMI, so this feature should be interpreted cautiously as an empirical dataset indicator rather than literal mean BMI.
   - In contrast, `thinness 1-19 years` (after masking `15` flagged sudden drops, `n = 2,881`) shows a consistent negative correlation with `Life expectancy` both overall (`r = -0.4888`, `ρ = -0.6224`) and within **both** `Developed` (`n = 512`; `r = -0.5881`, `ρ = -0.5389`) and `Developing` (`n = 2,369`; `r = -0.3799`, `ρ = -0.4771`) countries.

4. **Extreme Shifts in `Life expectancy` Over Time (2000–2015):**
   - The largest net gains occurred in Sub-Saharan African countries recovering from early-2000s mortality crises: **Zimbabwe (+21.0 years)**, **Eritrea (+19.4)**, and **Zambia (+18.0)**, coinciding with steep drops in `HIV/AIDS` mortality (`-35.8` in Zimbabwe, `-14.3` in Zambia) and `Adult Mortality` (`-294.0` and `-297.0`), alongside rising `Schooling` (`+0.5` to `+2.7` years).
   - The sharpest declines occurred in **Syrian Arab Republic (-8.1 years)**, **Saint Vincent and the Grenadines (-5.8)**, and **Libya (-5.3)**, reflecting conflict and instability alongside falling `Schooling` (`-1.1` in Syria, `-2.3` in Libya) and surging `Adult Mortality` in Syria (`+158.0`). Notably, `GDP` data is missing (`NaN`) for four of these six countries (Eritrea, Syria, Saint Vincent and the Grenadines, and Libya).

<img width="1535" height="657" alt="image" src="https://github.com/user-attachments/assets/43dcc376-b8b0-4c45-a6b3-8e96e8c1af30" />

## How to Run

### Option 1: Run in Google Colab (Recommended)
1. **Open the Notebook:**
   - Click here to launch directly: [Open `life_expectancy_eda.ipynb` in Google Colab](https://colab.research.google.com/github/galmaimon2002-max/life-expectancy-eda/blob/main/life_expectancy_eda.ipynb)
   - Alternatively, open [Google Colab](https://colab.research.google.com/), go to **File → Open notebook → GitHub**, paste `https://github.com/galmaimon2002-max/life-expectancy-eda`, and select `life_expectancy_eda.ipynb`.
2. **Run the Full Analysis:**
   - In the top menu, click **Runtime → Run all** to execute all cells in order and reproduce the full analysis, tables, and charts.
   - *Note:* When running a notebook loaded from GitHub for the first time, Google Colab displays a standard security prompt (*"Warning: This notebook was not authored by Google"*). Click **Run anyway** to proceed.
3. **Dataset & Libraries:**
   - **Automatic Data Loading:** No manual file upload is needed. The first code cell loads `Life_Expectancy_Data.csv` directly from this GitHub repository via its raw URL.
   - **Pre-installed Libraries:** All required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`) are pre-installed in Google Colab.

### Option 2: Run Locally (Optional)
1. Clone or download this repository (both `life_expectancy_eda.ipynb` and `Life_Expectancy_Data.csv` are included).
2. Install the required libraries if needed:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open `life_expectancy_eda.ipynb` in Jupyter Notebook or VS Code and run all cells.

## Limitations
- **Dropped-Zero Artifacts & Unclear `BMI` Definition:** Year-by-year sequence checks reveal recurring dropped-zero / digit-truncation errors across multiple columns. While restoring the missing zero for `BMI < 10` (`283` rows) preserves all `2,904` valid observations (avoiding a `10–50` filter that would leave only `n = 29` `Developed` rows from Japan and Singapore), the exact definition and units of the `BMI` column remain unclear—values spanning `60–90` cannot represent average human BMI and should be treated cautiously as an empirical dataset indicator. Similar sudden drops were flagged (rather than blindly overwritten) in `Adult Mortality` (`310` rows), `Polio` (`144` rows), and `thinness 1-19 years` (`15` rows) using a 5-year rolling median threshold (`< 0.3 × median`).
- **High Heterogeneity & Group Imbalance (`Developing` Countries):** `Developing` countries account for `82.57%` of all observations and exhibit a very wide dispersion in `Life expectancy` (`SD = 9.01`, spanning `36.3` to `89.0` years). Grouping them under a single binary `Status` label masks substantial regional and economic differences within the group.
- **Missing Values & Reporting Bias:** Several key indicators contain substantial missingness (such as `Population`, `Hepatitis B`, and `GDP`—including missing `GDP` records for four of the six extreme-shift nations between 2000 and 2015: Eritrea, Syria, Saint Vincent and the Grenadines, and Libya), and `Alcohol` includes over `600` near-zero observations alongside unrecorded consumption—which can distort raw global correlations.
- **Observational & Aggregated Data (Correlation vs. Causation):** Because the dataset consists of observational, country-year aggregated records rather than individual-level data, the findings reflect macro-level statistical associations and cannot be interpreted as causal relationships.
