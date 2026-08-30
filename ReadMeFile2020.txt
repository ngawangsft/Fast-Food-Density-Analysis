# Fast Food Density, Socioeconomic Factors & Obesity Rates in U.S. Counties

**TruBridge Healthcare Data Analytics Externship · 2025–2026**
**Analyst:** Ngawang Rinchen
---

## Research Question
> **Does the density of fast-food restaurants in a county predict obesity rates — and does that relationship differ by income level and demographic characteristics?**

---

## What's in This Repo

| File                                 | Description                                                                        |
| ------------------------------------ | ---------------------------------------------------------------------------------- |
| `Finished_Data_work_TruBridge.ipynb` | Full analysis notebook covering data cleaning, EDA, visualizations, and regression |
| `StateAndCountyData.csv`             | Raw USDA Food Environment Atlas data in long format (850,000+ rows)                |
| `obesity_dashboard.html`             | Interactive data dashboard — opens directly in any browser                         |
| `Presentation_Slides/`               | Final presentation slides (Gamma/PDF)                                              |
| `Research_Report.pdf`                | Full written report covering methodology, findings, and limitations                |

---

## Project Summary

This project analyzes **2,929 U.S. counties** using data from the **USDA Food Environment Atlas** to investigate whether fast-food availability or socioeconomic conditions better explain differences in county-level obesity rates.
The analysis combines exploratory data analysis, correlation analysis, statistical testing, and multiple linear regression to examine relationships between obesity, fast-food restaurant density, income, poverty, and demographic characteristics.

---

## Key Findings

### 1. Fast-Food Density Was a Weak Predictor of Obesity

Fast-food restaurant density had a **weak negative correlation** with county-level obesity:
**Pearson correlation: `r = -0.1245`**
Counties with more fast-food restaurants did **not** consistently have higher obesity rates.
Additionally, counties that experienced greater increases in fast-food restaurant density between 2011–2016 did not show greater increases in obesity:

**Correlation: `r ≈ 0.005`**

---

### 2. Income Was a Much Stronger Predictor

Average county income showed a substantially stronger relationship with obesity:
**Pearson correlation: `r = -0.297`**
Obesity rates followed a clear pattern across income brackets:

| Income Group   | Average Obesity Rate |
| -------------- | -------------------: |
| Lowest Income  |            **34.8%** |
| Highest Income |            **28.2%** |

The relationship formed a consistent **staircase pattern**, with average obesity decreasing as income increased.

---

### 3. Income Remained Significant in the Regression Model

The multiple linear regression model achieved:
**R² = 0.096**
Income remained statistically significant:

**`p < 0.001`**
However, poverty lost statistical significance once income was included in the model. This suggests that **income captures much of the relationship between poverty and obesity** in this dataset.

---

### 4. Demographic and Geographic Differences Reinforced the Income Story

Differences between **metro and non-metro counties**, as well as differences in demographic composition, generally reinforced the socioeconomic relationship rather than revealing a separate strong relationship between fast-food density and obesity.
---

## Bottom Line

> **County-level obesity differences track socioeconomic conditions — especially income — far more closely than fast-food restaurant density.**
The findings do **not** support the idea that simply having more fast-food restaurants in a county is a strong predictor of higher obesity rates.
Instead, socioeconomic conditions, particularly income, showed a substantially stronger association with county-level obesity.

---

## Methods

| Technique                      | Purpose                                                                                  |
| ------------------------------ | ---------------------------------------------------------------------------------------- |
| **Data Reshaping (Pivot)**     | Convert the 850,000+ row long-format dataset into a 2,929-row wide-format county dataset |
| **Pearson Correlation**        | Measure pairwise relationships between key variables                                     |
| **OLS Regression**             | Test the joint predictive relationship of fast-food density, income, and poverty         |
| **Independent-Samples T-Test** | Compare obesity rates between metro/non-metro and high/low poverty groups                |
| **Sensitivity Analysis**       | Evaluate whether the weak fast-food correlation was influenced by outliers               |
| **Scatter Plots**              | Visualize relationships between continuous variables                                     |
| **Bar Charts**                 | Compare obesity rates across income groups                                               |
| **Box Plots**                  | Examine distributions and group-level differences                                        |

---

## Tech Stack

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **Statsmodels**
* **SciPy**

---

## Data Source

Data comes from the **USDA Economic Research Service (ERS) Food Environment Atlas**.
**Dataset:** USDA Food Environment Atlas (2020)
The dataset incorporates variables from:

* U.S. Department of Agriculture (USDA)
* Centers for Disease Control and Prevention (CDC)
* U.S. Census Bureau

The analysis uses county-level variables covering approximately **2010–2017**, depending on the measure.
**Suggested citation:**
> U.S. Department of Agriculture (USDA), Economic Research Service (ERS). 2020. *Food Environment Atlas.*

---

## Limitations

### Cross-Sectional Analysis
The analysis identifies **associations rather than causal relationships**. The results cannot establish that income, poverty, or fast-food availability directly causes changes in obesity.

### Limited Time Points
Only two relevant time periods were available for some measures (**2011–2012 and 2016–2017**), limiting the ability to analyze continuous year-over-year trends.

### Missing Variables
The dataset does not directly measure several potentially important factors, including:

* Physical activity
* Healthcare access
* Food quality
* Food prices
* Other behavioral and environmental factors

### County-Level Aggregation
The analysis uses county-level averages. These aggregates may mask important differences between individuals and communities within the same county.

---

## How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy
```

### 3. Open the Notebook
```bash
jupyter notebook Finished_Data_work_TruBridge.ipynb
```

The notebook expects `StateAndCountyData.csv` to be located in the **same directory**.

---

## Interactive Dashboard

The project includes an interactive dashboard:
```text
obesity_dashboard.html
```

No server is required.
Simply open `obesity_dashboard.html` in any modern web browser to explore the visualizations.

---

## Project Deliverables

This project includes:

* **Exploratory Data Analysis**
* **Statistical Analysis**
* **OLS Regression Model**
* **Sensitivity Analysis**
* **Interactive Data Dashboard**
* **Research Report**
* **Presentation Slides**
* **Video Presentation**
* **Reproducible Python Notebook**

---

## About This Project

This analysis was completed as part of the **TruBridge Healthcare Data Analytics Externship**, a program focused on applying data analytics techniques to real-world healthcare and public health datasets.
The project demonstrates an end-to-end analytics workflow, including **data cleaning, transformation, exploratory analysis, statistical testing, regression modeling, visualization, dashboard development, and communication of findings**.
The goal was not simply to determine whether fast-food availability and obesity were related, but to investigate whether **socioeconomic factors provided a stronger explanation for differences in obesity rates across U.S. counties**.

