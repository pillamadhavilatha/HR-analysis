<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9+-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-1.0+-orange?style=for-the-badge&logo=scikit-learn" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-HR%20Analytics-purple?style=for-the-badge" />
</p>

# 👥 HR Employee Attrition Analysis & Prediction

> **Data Analyst Internship Project** — Identifying the key drivers of employee attrition and predicting which employees are at risk of leaving, using the IBM HR Analytics dataset.

---

## 📌 Project Overview

Employee attrition — when employees voluntarily leave an organization — costs companies an average of **6–9 months of the departing employee's salary** in recruitment and retraining costs. For large organizations, unmanaged attrition can cost **millions annually**.

This project applies exploratory data analysis and machine learning to:
- **Understand** what factors drive employees to leave
- **Predict** which employees are at risk of attrition
- **Recommend** targeted HR interventions to improve retention

The analysis covers 1,470 employees across 35 HR attributes including compensation, job satisfaction, overtime, work-life balance, and career growth.

---

## 🗂️ Repository Structure

```
hr-attrition-analysis/
│
├── HRays.ipynb                              # Main Jupyter Notebook (full pipeline)
├── README.md                                # Project documentation
├── requirements.txt                         # Python dependencies
└── images/                                  # Saved plot outputs
    ├── attrition_distribution.png
    ├── age_vs_attrition.png
    ├── salary_vs_attrition.png
    ├── job_satisfaction_vs_attrition.png
    ├── worklife_balance_vs_attrition.png
    ├── jobrole_vs_attrition.png
    ├── promotion_vs_attrition.png
    ├── correlation_heatmap.png
    ├── confusion_matrix.png
    └── feature_importance.png
```

---

## 📊 Dataset

| Property | Details |
|----------|---------|
| **Source** | [Kaggle — IBM HR Analytics Employee Attrition](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) |
| **File** | `WA_Fn-UseC_-HR-Employee-Attrition.csv` |
| **Rows** | 1,470 employees |
| **Columns** | 35 features |
| **Target** | `Attrition` — `Yes` = left company, `No` = stayed |
| **Attrition Rate** | ~16.1% |

> ⚠️ The dataset is not included in this repository. Download it from Kaggle and place `WA_Fn-UseC_-HR-Employee-Attrition.csv` in the project root.

### Key Feature Glossary

| Feature | Description |
|---------|-------------|
| `Age` | Employee age |
| `MonthlyIncome` | Monthly salary |
| `OverTime` | Whether employee works overtime (Yes/No) |
| `JobSatisfaction` | Rating 1 (Low) to 4 (Very High) |
| `WorkLifeBalance` | Rating 1 (Bad) to 4 (Best) |
| `YearsSinceLastPromotion` | Years since last promotion |
| `TotalWorkingYears` | Total career experience |
| `JobRole` | Employee's job title/role |
| `Department` | Employee's department |
| `Attrition` | **Target** — did the employee leave? |

---

## 🔍 Exploratory Data Analysis (EDA)

### Attrition Overview
- **~83.9%** of employees stayed; **~16.1%** left
- Class imbalance present — important context for model evaluation

### Key Visual Findings

**1. Age vs Attrition**
- Younger employees (typically 25–35) show significantly higher attrition
- Older, more experienced employees tend to stay — potentially due to seniority, benefits, and career stability

**2. Monthly Income vs Attrition**
- Employees who left have a **noticeably lower median salary** than those who stayed
- Compensation is a strong retention lever — underpaid employees actively seek better opportunities

**3. Job Satisfaction vs Attrition**
- Employees with **Job Satisfaction = 1 (Low)** have the highest attrition counts
- Higher satisfaction scores correlate strongly with retention

**4. Work-Life Balance vs Attrition**
- Employees rating Work-Life Balance as **1 (Bad)** churn at the highest rate
- Even a move from "Bad" to "Fair" shows a significant improvement in retention

**5. Job Role vs Attrition**
- **Sales Representatives** and **Laboratory Technicians** have disproportionately high attrition
- **Managers** and **Research Directors** show the lowest attrition — likely due to seniority and compensation

**6. Years Since Last Promotion vs Attrition**
- Employees who have **gone longer without a promotion** are more likely to leave
- Stagnant career growth is a significant attrition driver

**7. Overtime vs Attrition**
- Employees working overtime: **~31% attrition rate**
- Employees not working overtime: **~11% attrition rate**
- Overtime is one of the strongest binary predictors of attrition

---

## ⚙️ Methodology

### 1. Data Cleaning
- Filled missing `MonthlyIncome` and `TotalWorkingYears` with **column medians**
- Filled missing `JobRole` values with the **mode**
- Verified zero remaining nulls before modeling

### 2. Feature Encoding
- Mapped `Attrition` → `Yes=1`, `No=0`
- Applied `LabelEncoder` to all remaining categorical columns

### 3. Correlation Analysis
- Generated full correlation heatmap across all 35 features
- Isolated `Attrition` correlations — `OverTime`, `MonthlyIncome`, `JobSatisfaction`, `TotalWorkingYears` were top correlated features

### 4. Feature Selection via Random Forest Importance
- Ran an initial Random Forest to rank feature importances before final model training
- Top 10 features used to validate selection

### 5. Train-Test Split
```
Train: 80%  |  Test: 20%  |  random_state=42
```

### 6. Model — Random Forest Classifier
```python
RandomForestClassifier(n_estimators=100, random_state=42)
```

---

## 📈 Results

| Metric | Score |
|--------|-------|
| **Accuracy** | ~85–87% |

### Top 10 Features Driving Attrition

| Rank | Feature | Why It Matters |
|------|---------|----------------|
| 1 | `MonthlyIncome` | Direct compensation signal |
| 2 | `Age` | Career stage and stability |
| 3 | `OverTime` | Workload and burnout risk |
| 4 | `TotalWorkingYears` | Experience and career maturity |
| 5 | `JobSatisfaction` | Engagement and fulfilment |
| 6 | `YearsAtCompany` | Company loyalty tenure |
| 7 | `YearsSinceLastPromotion` | Career growth signal |
| 8 | `WorkLifeBalance` | Personal wellbeing |
| 9 | `DistanceFromHome` | Commute stress |
| 10 | `JobLevel` | Seniority and compensation tier |

### Overtime × Attrition Breakdown
| Overtime Status | Attrition Rate |
|----------------|---------------|
| Works Overtime | ~31% |
| No Overtime | ~11% |

---

## 💡 Key Findings & HR Recommendations

### Finding 1: Overtime doubles attrition risk
> **Recommendation:** Reduce excessive overtime through better workforce planning and workload distribution. Implement mandatory overtime caps and monitor burnout indicators. Consider compensatory time-off policies.

### Finding 2: Low salary drives employees away
> **Recommendation:** Benchmark salaries against industry standards. Implement performance-based incentives and annual salary reviews. Prioritize compensation reviews for roles with high attrition rates (Sales Reps, Lab Technicians).

### Finding 3: Poor work-life balance increases attrition
> **Recommendation:** Introduce flexible work arrangements, hybrid/remote options, and employee wellness programs. Survey employees on WLB pain points quarterly.

### Finding 4: Low job satisfaction contributes to leaving
> **Recommendation:** Launch employee recognition programs. Conduct regular 1:1 feedback sessions and pulse surveys. Strengthen onboarding and engagement initiatives for the first 12 months.

### Finding 5: Lack of promotions pushes employees out
> **Recommendation:** Develop transparent career progression frameworks. Create internal mobility programs and promotion calendars. Offer training and upskilling opportunities tied to advancement.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core language |
| Pandas | Data loading, cleaning, manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | EDA visualizations |
| Scikit-learn | Encoding, Random Forest, evaluation metrics |
| Jupyter Notebook | Interactive development environment |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/hr-attrition-analysis.git
cd hr-attrition-analysis
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the dataset
Download `WA_Fn-UseC_-HR-Employee-Attrition.csv` from [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) and place it in the project root. Update the path in the notebook:
```python
df = pd.read_csv("WA_Fn-UseC_-HR-Employee-Attrition.csv")
```

### 4. Launch the notebook
```bash
jupyter notebook HRays.ipynb
```

---

## 🔮 Future Improvements

- [ ] Apply **SMOTE** to address the 84/16 class imbalance and improve recall on attrition cases
- [ ] Add full **Precision, Recall, F1, and ROC-AUC** evaluation
- [ ] Test **Logistic Regression**, **XGBoost**, and **LightGBM** for comparison
- [ ] Build an **employee attrition risk dashboard** in Streamlit or Power BI
- [ ] Perform **hyperparameter tuning** with GridSearchCV
- [ ] Add **SHAP values** for explainable AI — understand individual prediction reasoning

---

## 📋 Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
notebook
```

---

## 📝 Conclusion

This project demonstrates how data analytics can transform raw HR data into meaningful business decisions. By analyzing 1,470 employee records across 35 attributes, we identified **overtime, low compensation, poor work-life balance, job dissatisfaction, and stagnant career growth** as the primary drivers of attrition.

The **Random Forest classifier** achieved ~85–87% accuracy, and the feature importance analysis confirmed that `MonthlyIncome`, `Age`, `OverTime`, and `TotalWorkingYears` are the strongest predictors of whether an employee will leave.

The five HR recommendations derived from this analysis provide a direct, data-backed roadmap for reducing employee turnover and improving organizational health.

---

## 🙋 Author

**[Your Name]**  
Data Analyst Intern  
[LinkedIn](https://linkedin.com/in/yourprofile) • [GitHub](https://github.com/yourusername)

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).
