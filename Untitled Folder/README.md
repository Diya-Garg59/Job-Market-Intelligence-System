# Job Market Intelligence & Salary Analytics for Data & AI Roles

##  Overview
This project analyzes real-world job market data for Data & AI roles to
identify in-demand skills, salary trends, and hiring patterns using
data analytics and machine learning.

The goal is to simulate how companies use data to make
talent acquisition and compensation decisions.

---

##  Business Questions Answered
- What skills are most in demand for Data & AI roles?
- How does salary change with experience?
- Do remote jobs pay differently?
- Which company sizes offer higher salaries?
- Can salary be predicted using job attributes?

---

##  Tech Stack
- Python
- Pandas, NumPy
- Regex (skill extraction)
- Matplotlib, Seaborn
- Scikit-learn

---

##  Project Structure

Job-Market-Intelligence-System/
│
├── data/
│ ├── raw_jobs.csv
│ └── cleaned_jobs.csv
│
├── notebooks/
│ ├── 1_data_cleaning.ipynb
│ ├── 2_eda.ipynb
│ └── 3_modeling.ipynb
│
├── images/
│ ├── top_skills.png
│ ├── salary_vs_experience.png
│ ├── remote_ratio_distribution.png
│ └── feature_importance.png
│
├── models/
│ └── salary_prediction_model.pkl
│
├── requirements.txt
└── README.md

---

##  Key Insights
- Python, SQL, and Machine Learning are the most demanded skills
- Salary increases significantly with experience
- Remote roles offer competitive salaries
- Larger companies tend to pay higher salaries
- Random Forest outperforms Linear Regression in salary prediction

---

##  Machine Learning
- Models Used: Linear Regression, Random Forest
- Evaluation Metrics: R² Score, Mean Absolute Error (MAE)
- Features: Experience, Company Size, Remote Ratio

---

##  Outcome
This project demonstrates an end-to-end data analytics workflow —
from raw data to business insights and predictive modeling —
similar to real-world industry applications.
