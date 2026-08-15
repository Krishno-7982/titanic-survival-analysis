# Titanic Survival — Data Cleaning & Exploratory Analysis

A beginner data analysis project exploring what factors were associated with
passenger survival on the Titanic, using the classic Kaggle Titanic dataset.
This project covers data cleaning, handling missing values, feature
preparation, and visual exploratory data analysis (EDA).

## 📊 Project Overview

- **Dataset:** [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data) (Kaggle)
- **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
- **Goal:** Clean a real-world messy dataset and explore which passenger
  characteristics were associated with higher survival rates.

## 🧹 Data Cleaning

- Handled missing values in `Age` (filled with median) and `Embarked`
  (filled with mode)
- Dropped the `Cabin` column (majority missing values)
- Dropped non-predictive identifier columns: `Name`, `Ticket`, `PassengerId`
- Encoded `Sex` as a binary numeric column (0 = male, 1 = female)
- One-hot encoded `Embarked` into `Embarked_Q` / `Embarked_S`
- Engineered a new `FamilySize` feature from `SibSp` + `Parch` + 1

## 📈 Exploratory Analysis

The notebook explores survival rate against:
- Sex
- Passenger class (`Pclass`)
- Age distribution
- Fare
- Family size
- A full correlation heatmap across all cleaned features

## 🔑 Key Findings

- **Sex was the strongest single predictor of survival.** Females survived
  at ~74%, compared to ~19% for males (correlation with survival: 0.54,
  the highest of any feature).
- **Passenger class mattered a lot.** Survival dropped steadily from 1st
  class (~63%) to 2nd class (~47%) to 3rd class (~24%).
- **Younger children had a higher share of survivors**, consistent with a
  "children first" evacuation pattern, even though this doesn't show up
  strongly in the overall Age correlation (-0.06) since the effect is
  concentrated in a narrow age range.
- **Higher fares were associated with higher survival**, largely because
  fare is a proxy for class (Fare–Pclass correlation: -0.55).
- **Small families (2-4 people) survived better than solo travelers or
  large families.** Survival peaked at family size 2-4 (~55-73%, with solid
  sample sizes of 29-161 passengers). Solo travelers had a lower rate
  (~30%, n=537). Family sizes 5+ show declining survival, but with much
  smaller sample sizes (5-22 passengers), and family sizes 8 and 11
  (0% survival) are too small (n=6, n=7) to draw reliable conclusions from.
- `SibSp`, `Parch`, and `FamilySize` are highly correlated with each other
  (as expected, since `FamilySize` is derived from the other two) — worth
  noting for anyone extending this into a predictive model, to avoid
  multicollinearity.

## 🚀 How to Run

1. Clone this repository
   ```bash
   git clone https://github.com/<your-username>/titanic-survival-analysis.git
   cd titanic-survival-analysis
   ```
2. Install dependencies
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter and open the notebook
   ```bash
   jupyter notebook titanic_analysis.ipynb
   ```

## 📁 Project Structure

```
titanic-survival-analysis/
├── titanic_analysis.ipynb    # Main analysis notebook
├── Titanic-Dataset.csv       # Raw dataset
└── README.md
```

## 🙋 About

This was my first end-to-end data analysis project, built as part of a
self-study data science roadmap (Month 1: Python + Math Foundations).
Feedback and suggestions welcome!
