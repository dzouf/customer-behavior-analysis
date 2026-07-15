# Customer Behavior Analysis — Big Data Internship Project

> **Data analysis pipeline** built with Python , Pandas , Matplotlib ,
> Seaborn and Plotly. Data Analyst Internship at Talys Consulting from
> June to August 2025.

---

## Project Overview

Analysis of customer behavioral patterns from a dataset of 10,000+ records.
The goal was to extract actionable insights on customer demographics ,
spending habits , loyalty and churn risk to support business decisions.

**All data is synthetic** : generated to replicate real-world structure
without exposing any sensitive information.

---

## Pipeline Structure

```
1. Data Generation     → realistic synthetic dataset (10,000 customers)
2. Data Cleaning       → duplicates, nulls, type fixing, validation
3. Exploratory EDA     → distributions, city profiles, channel analysis
4. Customer Segments   → age groups, spending tiers, churn analysis
5. SQL-style Queries   → aggregations, rankings, cross-segment analysis
6. Insights            → findings and business recommendations
```

---

## Dataset Schema

| Column | Type | Description |
|--------|------|-------------|
| customer_id | int | Unique customer identifier |
| name | str | Customer first name |
| gender | str | Male / Female |
| age | int | Customer age (18–65) |
| city | str | City of residence |
| email | str | Email address |
| registration_date | date | Account creation date |
| preferred_category | str | Most purchased product category |
| purchase_channel | str | Online / In-Store / Mobile App / Phone |
| num_purchases | int | Total number of purchases |
| total_spending | float | Total amount spent (TND) |
| avg_order_value | float | Average value per order |
| loyalty_tier | str | Bronze / Silver / Gold / Platinum |
| satisfaction_score | float | Rating 1.0–5.0 |
| is_churned | int | 1 = churned, 0 = active |

---

## Key Findings

| Metric | Value |
|--------|-------|
| Customers analyzed | ~9,500 |
| Average age | ~40 years |
| Average spending | ~350 TND |
| Churn rate | ~20% |
| Top channel | Online (40%) |
| Top category | Electronics |

- **Premium customers** (~10%) drive disproportionate revenue
- **Bronze-tier aged 18-25** have the highest churn rate (~25%)
- **Mobile App** channel shows the strongest retention rate
- **Sfax and Gabes** show high spending per customer , growth opportunity

---

## Visualizations Produced

- Age distribution histogram + age group bar chart
- Gender split pie chart + spending by gender
- Top cities by customer count and average spending
- Purchase channel and category distribution
- Spending tier distribution
- Loyalty tier + satisfaction score analysis
- Segmentation heatmap (age group × spending tier)
- Churn rate by loyalty tier , age group and channel
- Monthly registration trend line
- Spending by loyalty tier × category heatmap
- Correlation matrix
- Spending vs purchases scatter plot

---

## Tech Stack

| Tool | Role |
|------|------|
| Python 3.10 | Core language |
| Pandas | Data manipulation & SQL-style queries |
| NumPy | Numerical operations |
| Matplotlib | Base visualizations |
| Seaborn | Statistical plots |
| Scikit-learn | Preprocessing utilities |
| Google Colab | Development environment |

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/dzouf/customer-behavior-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn faker

# Open the notebook
jupyter notebook customer_behavior_analysis.ipynb
```

Or open directly in Google Colab :
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

## Author

**Sofien Ayari**
Data Analyst Intern at Talys Consulting , June to August 2025
Licence Big Data & Analyse de Données
Université Centrale , École IT , 2025/2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sofien--ayari-blue)](https://linkedin.com/in/sofien-ayari-98208639a/)
[![GitHub](https://img.shields.io/badge/GitHub-dzouf-black)](https://github.com/dzouf)
