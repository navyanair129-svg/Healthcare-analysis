# Healthcare Operations & Resource Analysis

## 1. Project Aim

To analyse hospital operations and patient visit data to uncover patterns in patient demographics, departmental workload, critical resource consumption, and 30-day readmission rates, and derive actionable healthcare management recommendations through systematic data preprocessing, exploratory data analysis, and data visualization.

### Why I Chose This Project

I chose this project to explore how clinical and hospital operational data can be transformed into meaningful healthcare insights. This project belongs to the **Healthcare Analytics and Hospital Operations Management** domain, focusing on patient demographics, admission streams, case severity, bed turnover, oxygen utilization, and readmission risk to support data-driven clinical resource allocation.

## 2. Tools and Techniques

### Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- OpenPyXL (Excel Export)

### Techniques
- Data Inspection and Exploration
- Data Cleaning and Preprocessing
- Duplicate Detection and Removal
- Text Whitespace and Casing Standardization
- Date-Time Parsing and Feature Derivation
- Domain-Specific Outlier and Logical Anomaly Handling
- Grouped Missing Value Imputation
- Statistical Summary Analysis (Numerical and Categorical)
- Grouping, Aggregation, and Pivot Table Analysis
- Data Visualization

## 3. Project Pipeline / Workflow

| Workflow Stage | Activities Performed |
|---|---|
| **1. Data Loading and Initial Operations** | Loaded the raw hospital operations dataset (`hospital_operations_dataset.csv`, 5,075 rows × 22 columns) using Pandas. Examined column structure, data types, non-null counts, and baseline numerical distributions using `info()` and `describe()`. |
| **2. Data Cleaning and Preprocessing** | Checked and removed duplicate records (`drop_duplicates()`); stripped whitespace and standardized text casing while preserving clinical acronyms (`ICU`, `OPD`); parsed `Visit_Date` and derived `Month` and `Day_of_Week`; handled outliers and logical inconsistencies (nullified unrealistic `Age > 100` and `Length_of_Stay >= 90`, enforced `Length_of_Stay = 0` for `OPD` visits, and corrected erroneous `Oxygen_Units_Used` where `Oxygen_Required == "No"`); imputed missing values using domain-aware grouped medians and modes (`Gender`, `Department` by `Disease`, `Length_of_Stay` by `Admission_Type` & `Severity`, and `Oxygen_Units_Used` by `Oxygen_Required` & `Severity`); enforced final integer data types and exported the 5,000-record cleaned dataset to `cleaned_data.xlsx`. |
| **3. Exploratory Data Analysis (EDA)** | **Without Visualization:** Generated numerical and categorical statistical summaries (`describe()`), aggregated departmental metrics (`Total_Visits`, `Avg_LOS`, `Avg_Oxygen`), and built multi-dimensional pivot tables comparing `Disease × Severity` average length of stay and `Department × Admission_Type` 30-day readmission rates. **With Visualization:** Created histograms with KDE curves, box plots, pie charts, count plots, horizontal bar charts, multi-series line charts, grouped bar plots, scatter plots, and annotated heatmaps using Matplotlib and Seaborn to analyse patient age spread, stay skewness, admission types, seasonal fluctuations, oxygen usage, and readmission hotspots. |
| **4. Key Insights and Recommendations** | **Key Insights:** Identified balanced patient demographics (median age 51), right-skewed stay duration driven by 0-day `OPD` visits vs. extended `Inpatient`/`Emergency` stays, high-footfall (`General Medicine` — 1,508 visits) vs. high-duration (`ICU` — 12.68 avg days) departments, peak oxygen consumption in `ICU` (117.03 avg units) and `Pulmonology` (47.08 avg units), and elevated 30-day readmission rates (13.8% overall; ~16–18% in `ICU`, `Cardiology`, `Neurology`, and `Emergency Pulmonology`). **Recommendations:** Separate fast-track `OPD`/short-stay workflows from critical care wards, align staffing with `Winter` and `Friday` visit surges, maintain dedicated oxygen buffer stocks for `ICU` and `Pulmonology`, implement targeted 7- and 14-day post-discharge follow-ups for high-readmission cohorts, and enforce automated EHR input validation rules. |

## 4. Repository Structure

    Healthcare-Operations-Data-Analysis/
    │
    ├── data/
    │   ├── raw/
    │   │   └── hospital_operations_dataset.csv
    │   │
    │   └── processed/
    │       └── cleaned_data.xlsx
    │
    ├── notebooks/
    │   └── Healthcare_Analysis.ipynb
    │
    ├── presentations/
    │   └── Healthcare_Analysis_EDA_Presentation.pptx
    │
    └── README.md

## 5. What I Gained from This Project

Through this project, I gained practical, hands-on experience working with real-world healthcare operational data and executing an end-to-end data analytics workflow, from raw data cleaning to actionable hospital management recommendations.

I developed my skills in:

- **Data Handling:** Loading, inspecting, and validating multi-dimensional clinical and operational datasets using Pandas and NumPy.
- **Domain-Aware Data Cleaning:** Resolving missing values, inconsistent casing, date-time mismatches, and clinical logic anomalies (such as `OPD` stay durations and oxygen unit inconsistencies).
- **Statistical & Pivot Analysis:** Computing descriptive statistics, departmental aggregations, and multi-dimensional pivot tables to evaluate length of stay and 30-day readmission rates.
- **Data Visualization:** Designing cohesive, publication-ready univariate, bivariate, and multivariate charts using Matplotlib and Seaborn.
- **Healthcare Operational Insight:** Translating analytical patterns into practical recommendations for bed turnover, oxygen supply management, seasonal staffing, and post-discharge patient care.

Overall, this project strengthened my Python-based data analytics capabilities and demonstrated how structured exploratory analysis can directly support hospital efficiency and patient outcomes.


   
