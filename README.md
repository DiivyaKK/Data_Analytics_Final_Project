## **Data-Analytics-Final-Project-( Python)**

**🌍 Urban India Air Quality Analysis & Public Health Impact (2015–2024)**


**📌 Project Overview**

An end-to-end Exploratory Data Analysis (EDA) and visual analytics project examining **10 years of daily air quality records (2015–2024)** across five major Indian metropolitan cities: **Bangalore, Chennai, Delhi, Kolkata, and Mumbai**.

This project investigates primary pollutant drivers, seasonal and weekly emission cycles, World Health Organization (WHO) guideline compliance, and public health exposure risks to support targeted urban pollution control strategies.

---

**📊 Dataset Summary**

* **Source Scope:** Daily city-level air quality monitoring data (`2015–2024`)
* **Dimensions:** **18,265 records** × **13 original columns** (expanded to **25 analytical features** through feature engineering)
* **Cities Covered:** Bangalore, Chennai, Delhi, Kolkata, Mumbai
* **Core Pollutants Tracked:** `PM25`, `PM10`, `NO`, `NO2`, `NOx`, `NH3`, `CO`, `SO2`, `O3`, alongside `AQI` and `AQI_Bucket`

---

**🛠️ Project Workflow & Methodology**

**1. Data Understanding & Initial Inspection**

* Inspected schema structure, data types, summary statistics.
* Audited missing values (`0` nulls) and duplicate entries (`0` duplicates).

**2. Data Cleaning & Feature Engineering**

* Standardized `Date` into `datetime64` format and validated outlier ranges against physical sensor ceilings.
* Engineered **12 domain-specific features**:
  * **Temporal Features:** `Year`, `Month_Name`, `Day_Name`, `Day_Types`,`Weekday` vs. `Weekend`, Indian `Season` and `Pandemic Timeline Phases`.
  * **Pollutant Source Loads:** `Total_Particulate` (`PM25 + PM10`) and `Traffic_Gases` (`NO + NO2 + CO`).
  * **Health & Regulatory Benchmarks:** `Health_Impact` (CPCB risk tiers), `Mask_Recommended` (`AQI > 200`), and `WHO_air_quality` (`PM25 <= 15 µg/m³`).

**3. Exploratory Data Analysis (EDA)**

* Conducted univariate distributions, bivariate, multivariate,and Pearson correlation analysis across all 12 numerical metrics.

**4. Visual Analytics Suite**

* Built **15 distinct visualizations** using **Matplotlib, Seaborn, and Plotly Express**.

---

**🔍 Key Analytical Findings**

1. **Chronic Unhealthy Air Quality:** Overall `AQI` remains heavily elevated, with the majority of days falling into the **Very Poor** and **Severe** categories and only a tiny fraction achieving `Good` air quality.
2. **Nationwide Metropolitan Challenge:** All five metros recorded nearly identical 10-year average `AQI` levels, with **Kolkata** and **Chennai** logging the highest counts of extreme `'Severe'` days.
3. **Widespread Health & WHO Exceedances:** Daily `AQI` breached the `200` outdoor N95 mask advisory threshold across most of the decade, while `PM25` consistently violated the WHO 24-hour safe guideline (`15 µg/m³`).
4. **Particulate Dust (`PM10`) as the Primary `AQI` Driver:** `PM10` showed the strongest linear correlation with `AQI`, setting a hard minimum floor that locks `AQI` above `200` whenever `PM10` exceeds `250 µg/m³`. Average `Total_Particulate` was **3× heavier** than `Traffic_Gases`.
5. **Independent Pollutant Behavior & Year-Round Persistence:** `Total_Particulate` and `Traffic_Gases` exhibited **`0.00` correlation**, proving that construction/road dust and vehicle combustion gases pollute the air independently and persist across every season and day of the week (`NO2` stayed ~3× above the WHO `25 µg/m³` limit Monday through Sunday).

---

**💡 Recommendations & Next Steps**

* **Prioritize Particulate & Dust Suppression:** Enforce construction dust barriers, mechanized road sweeping, and industrial particulate filters to curb `PM10` and `PM25`.
* **Parallel Vehicular & Industrial Gas Controls:** Expand electric public transit, enforce stricter vehicle pollution (PUC) checks, and switch factories from coal and diesel to cleaner fuels like natural gas (PNG) and electricity.
* **Automated Public Health Alerts:** Trigger real-time municipal SMS/app alerts whenever local `AQI` exceeds `200` or `PM25` crosses `15 µg/m³`.
  
**📂 Repository Structure**
---

├── Air_Quality_Analysis_India.ipynb  ----Jupyter Notebook 

├── air_quality_data.csv              ----Source dataset (2015–2024)

└── README.md                         ---Project documentation & key findings

---
---

## ** SRS**

### **Air Quality Analysis Across Major Indian Cities (2015–2024)**

1. Project Overview:

     A Python data cleaning, exploratory data analysis (EDA), and visualization project using the AQI Air Quality Data (India, 2015–2024) dataset. Analyses 10           years of daily air quality measurements across major Indian cities (Delhi, Mumbai, Kolkata, Chennai, and Bangalore) to evaluate pollutant
  	 distributions, identify peak pollution months and seasonal spikes, and provide data-driven insights for air quality monitoring.

2. Tools & Libraries
   
   •  Language: Python 3

   • Environment: Jupyter Notebook

   • Libraries: pandas, NumPy, matplotlib, seaborn

3.	Problem Statement & Objectives:
   
    • Rapid urbanization, industrial growth, and seasonal weather changes have made air pollution a major environmental concern across Indian cities.

    • Analyzing 10 years of historical air quality data (2015–2024) is essential to understand how pollution levels have evolved, which cities are most affected,         and which pollutants poses the greatest risk.

     • Analyse how India's overall AQI has changed from 2015 to 2024

4.	Data Specifications:
   
     • Document the raw CSV records, Pollutant Variables and known data issues.

5.	Functional Pipeline:
    
      • Data Ingestion & Cleaning

      • Trend & Pattern Analysis

      • Visual Reporting

6.	Expected Output:

     • Data visualizations and summarized findings presenting key AQI patterns and data-driven insights for pollution control across Indian cities.

