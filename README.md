# Heart Attack Risk: Key Health Indicators & Predictive Insights

A Power BI dashboard that explores patient health and lifestyle data to uncover the factors most strongly associated with heart attack risk. The report combines demographic, clinical, and behavioral indicators into a 3-page interactive dashboard with KPI cards, comparative charts, and a built-in Q&A narrative for each visual.

## 📊 Project Overview

This project analyzes a patient-level dataset (`heart_attack_prediction_dataset`) of **8,760 patients** to answer key questions about who is at risk of a heart attack and why. It blends raw clinical fields (cholesterol, BMI, triglycerides, exercise habits) with custom DAX measures to surface prevalence rates, risk lift, and group-level comparisons — all wrapped in a clean, themed Power BI report.

**Target variable:** `Heart Attack Risk` (0 = No Risk, 1 = At Risk)
**Class balance:** 64.18% at risk vs. 35.82% not at risk (moderate class imbalance)

## 🗂️ Report Pages

### 1. Heart Attack Risk Analysis Dashboard (Main)
The primary overview page combining KPIs and exploratory visuals:
- **KPI Cards:** Total Patients, Prevalence Rate, High Risk Count, Diabetic Risk Rate, Avg High-Risk Age, Obesity Risk Lift, Heart Attack Risk Rate
- **Distribution of Heart Attack Risk in Patient Population** — Pie chart
- **Heart Attack Risk Prevalence by Age Group** — Column chart
- **Heart Attack Risk Distribution by Sex** — Clustered column chart
- **Average Cholesterol Levels by Heart Attack Risk Status** — Line chart
- **Exercise Hours vs. Sedentary Hours: Impact on Heart Attack Risk** — Scatter chart
- **Avg BMI & Triglycerides by Heart Attack Risk** — Pivot table
- Slicers for filtering by age group and other dimensions

### 2. Demographics Deep-Dive
Focused view of the risk distribution, age, and sex-based breakdowns paired with narrative Q&A callouts explaining each chart's takeaway.

### 3. Cholesterol, Lifestyle & Metabolic Indicators
Focused view of cholesterol, exercise/sedentary behavior, BMI, and triglycerides in relation to heart attack risk — again paired with narrative Q&A callouts.

## 🔑 Key Insights

| Question | Insight |
|---|---|
| **Target distribution** | 5,620 patients (64.18%) are flagged at risk; 3,140 (35.82%) are not — a moderate class imbalance toward risk. |
| **Age vs. risk** | Risk increases steadily with age. The 60+ group has the highest count of at-risk patients, while 18–30 year-olds are predominantly low-risk. |
| **Sex vs. risk** | Males show a higher number of heart attack risk cases than females, suggesting sex is a meaningful risk factor. |
| **Cholesterol vs. risk** | Counterintuitively, average cholesterol is *slightly lower* for at-risk patients (258.71) than for not-at-risk patients (261.97) — cholesterol alone isn't a strong standalone predictor in this dataset. |
| **Exercise & sedentary behavior** | More weekly exercise hours and fewer daily sedentary hours correlate with lower heart attack risk — an inverse relationship between activity and cardiovascular risk. |
| **BMI & triglycerides** | Average BMI is virtually identical across risk groups (28.89 both), while triglycerides are modestly higher in at-risk patients (420.81 vs. 415.93). |

## 🧮 Data Model

**Table:** `heart_attack_prediction_dataset`

**Key raw fields used in the report:**
- `Patient ID`
- `Heart Attack Risk` *(target variable)*
- `Sex`
- `Exercise Hours Per Week`
- `Sedentary Hours Per Day`

**Custom calculated column:**
- `Age Group (Manual)` — buckets patients into age bands (e.g. 18–30, 31–45, 46–60, 60+) for the age-prevalence visuals

**DAX measures:**
- `Heart Attack Prevalence Rate`
- `Diabetic Risk Rate`
- `Obesity Risk Lift`
- `Avg BMI`
- `Avg Cholesterol`
- `Avg Triglycerides`
- `Avg Age High Risk`
- `High Risk Patients`

## 🎨 Design

- Built on Power BI's **Bloom** theme
- Visual types used: pie chart, column chart, clustered column chart, line chart, scatter chart, pivot tables, KPI cards, slicers, and text-based Q&A callouts
- Each analytical page pairs a chart with a plain-language "Q&A" textbox explaining what the chart shows and why it matters — designed to make the dashboard readable by non-technical stakeholders

## 🛠️ Tools & Tech

- **Power BI Desktop** — data modeling, DAX measures, and report design
- **DAX (Data Analysis Expressions)** — for prevalence rates, risk lift, and group-level averages
- Single fact table data model (no relationships required)

## 📁 Repository Contents

```
├── Heart_Attack_Risk_Key_Health_Indicators_Predictive_Insights.pbix   # Power BI report file
└── README.md                                                          # Project documentation
```

## 🚀 How to Use

1. Download `Heart_Attack_Risk_Key_Health_Indicators_Predictive_Insights.pbix`
2. Open it in **Power BI Desktop** (free download from Microsoft)
3. Use the slicers on the main dashboard page to filter by age group or other dimensions
4. Navigate between the three report pages using the page tabs at the bottom

## 📌 Notes

- This dataset and report are intended for **exploratory and educational analysis** of cardiovascular risk patterns — not for clinical diagnosis or medical decision-making.
- The dataset name and structure align with the publicly available "Heart Attack Risk Prediction" dataset commonly used for health analytics practice projects.

---

*Feel free to fork this project, swap in your own dataset, or extend the DAX measures to explore additional risk factors.*
