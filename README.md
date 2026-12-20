# 📊 Customer Analytics & Segmentation Report

An Exploratory Data Analysis (EDA) and customer profiling project built on a dataset of 2,000 customer records. This repository contains the Jupyter Notebook, data preprocessing pipeline, visualizations, and a comprehensive PDF report uncovering demographic, income, and spending behavior patterns.

## 🔗 Project Links
* **Kaggle Dataset:** [User Data by Profession](https://www.kaggle.com/datasets/ikramrind/user-data-by-profession)
* **Kaggle Notebook:** [User Data by Profession Analysis](https://www.kaggle.com/code/ikramrind/user-data-by-profession-analysis)
* **Full Report:** Included in this repository (`customer_analysis_report.pdf`)

---

## 📌 Key Insights
* **Profession Distribution:** Artists make up the largest customer segment (612), followed by Healthcare (339) and Entertainment (234).
* **Top Spenders:** Entertainment professionals lead with the highest average spending score (52.94), closely followed by Artists (52.68) and Doctors (51.90).
* **Income vs. Spending:** The average annual income is **$110,732**, but correlation analysis reveals virtually no linear relationship (`r = 0.02`) between annual income and spending score.
* **Gender Parity:** Female customers represent 59.3% of the dataset (1,186) compared to 40.7% Male (814), yet both groups maintain nearly identical average spending scores (~50.9) and annual incomes (~$110.5K–$111.0K).

---

## 🛠️ Data Preprocessing & Feature Engineering
1. **Missing Values:** Imputed 35 missing `Profession` entries with `'Unknown'`.
2. **Outlier & Anomaly Removal:** Filtered out records with `Annual Income <= 0` and extreme `Family Size >= 8`.
3. **Encoding & Binning:**
   * Label-encoded `Gender`.
   * Categorized `Spending Score (1-100)` into four tiers (`low`, `Medium`, `average`, `high`).
   * Categorized `Annual Income ($)` into four income brackets (`normal`, `average`, `high`, `super`).
   * One-hot encoded spending categories for correlation analysis.

---

## 💻 Tech Stack
* **Language:** Python
* **Libraries:** `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `Scikit-Learn`

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/ikrmrind/Customer-Analytics-Segmentation-Report.git](https://github.com/ikrmrind/Customer-Analytics-Segmentation-Report.git)
   cd Customer-Analytics-Segmentation-Report
