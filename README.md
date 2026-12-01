# Global Life Expectancy — Exploratory Data Analysis (EDA)

An exploratory data analysis of the World Health Organization (WHO) Life Expectancy dataset, investigating demographic, socioeconomic, and lifestyle factors across `Developed` and `Developing` nations.

## Repository Structure
* `life_expectancy_eda.ipynb` — Complete Google Colab notebook containing data cleaning, outlier detection, statistical analysis, visualizations, and conclusions.
* `Life_Expectancy_Data.csv` — The dataset used for the analysis (`2,928` country-year records across `22` variables).
* `README.md` — Project overview, key findings, and instructions.

## Key Insights & Recommendations
1. **Structural Development Gap:** `Developed` countries (`n = 512`) achieve a high, tightly clustered life expectancy (mean `79.20`, SD `3.93`), whereas `Developing` countries (`n = 2,416`, `82.57%` of the dataset) average `67.11` years with a much wider spread (SD `9.01`, IQR `12.9`).
2. **Simpson's Paradox in `Alcohol` Consumption:** While the overall correlation between `Alcohol` and `Life expectancy` appears positive (`r = 0.4049`), stratifying by `Status` reveals a negative correlation within `Developed` countries (`r = -0.2878`) and a weak positive trend within `Developing` countries (`r = 0.2034`), largely driven by development confounding and unrecorded/near-zero reporting in developing nations.
3. **Context-Dependent `BMI` & Data Quality:** Removing `1,422` implausible `BMI` records leaves a moderate positive correlation (`r = 0.5272`) driven almost entirely by `Developing` countries (`r = 0.5531`), while `Developed` countries (`n = 29`) show virtually no linear trend (`r = 0.0069`).
4. **Actionable Recommendation:** Replace one-size-fits-all global health targets with a `Status`-stratified budget and intervention strategy—focusing on core healthcare infrastructure, sanitation, and nutrition in `Developing` countries while targeting lifestyle risk reduction in `Developed` countries.

## How to Run
1. Download both `life_expectancy_eda.ipynb` and `Life_Expectancy_Data.csv` (or open the notebook directly in **Google Colab**).
2. Ensure `Life_Expectancy_Data.csv` is located in the same working directory as the notebook.
3. Run all cells sequentially (`Runtime` -> `Run all`).
