Kaggle competition: Spaceship Titanic
link: https://www.kaggle.com/c/spaceship-titanic


#  Spaceship Titanic

A machine learning solution for the **Kaggle Spaceship Titanic** competition.

The project explores the complete ML workflow: exploratory data analysis, feature engineering, model comparison, ensemble methods, and leaderboard evaluation. The main objective was not only to maximize prediction accuracy but also to understand how data preprocessing and feature engineering affect model performance.

![Kaggle Leaderboard](kaggle_place.png)

##  Project Workflow

### 1. Exploratory Data Analysis (EDA)

* Analyzed feature distributions and missing values
* Removed non-informative features
* Created new features, including:

  * `TotalSpend`
  * Cabin decomposition (`Deck`, `CabinNum`, `Side`)
  * Passenger group ID
  * `IsChild`
  * `LuxurySpend`
  * Log-transformed spending features
* Imputed missing values for both categorical and numerical features
* Applied One-Hot Encoding
* Analyzed feature correlations and feature importance

### 2. Random Forest

* Built a baseline model
* Performed hyperparameter tuning
* Improved validation accuracy from **0.78** to **0.80** through feature engineering

### 3. CatBoost

* Trained a gradient boosting model designed for categorical data
* Achieved **0.82** validation accuracy after additional feature engineering

### 4. Stacking

Combined multiple models into a stacking ensemble.

Although the validation score remained close to CatBoost, the ensemble produced a stronger Kaggle leaderboard result.

### 5. Blending

Tested a blending ensemble to compare different ensembling strategies.

The local validation score was similar to previous models, while the public leaderboard score improved.

---

##  Results

* **Top 25%** on the Kaggle leaderboard
* **Best public score:** **0.8476**
* Demonstrated the impact of feature engineering and ensemble learning on competition performance

---

##  Additional Investigation

As part of the project, I also reproduced the solution of a Kaggle medalist to understand the performance gap.

I compared:

* My feature engineering + their model
* Their feature engineering + my model
* Their complete pipeline

Despite reproducing the preprocessing as closely as possible, the results remained different, highlighting the importance of subtle implementation details, preprocessing decisions, and reproducibility in machine learning competitions.

---

##  Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* CatBoost
* Matplotlib
* Seaborn
* Jupyter Notebook

---

##  Project Structure

```text
1) Analysis + EDA.ipynb      # Data exploration and feature engineering
2) Random Forest.ipynb       # Baseline model
3) CatBoost.ipynb            # Gradient boosting model
4) Stacking.ipynb            # Stacking ensemble
5) Blending.ipynb            # Blending ensemble
```

---

##  Skills Demonstrated

* Exploratory Data Analysis (EDA)
* Feature Engineering
* Missing Value Handling
* Categorical Feature Encoding
* Ensemble Learning
* Model Selection
* Hyperparameter Tuning
* Kaggle Competition Workflow
* Performance Analysis and Model Interpretation
