# 🤖 Week 4 Supervised Learning

> AnalystLab Africa Data Science Internship first machine learning models, built and evaluated on two datasets using Linear Regression and Logistic Regression.

---

## 📋 Project Overview

This project applies supervised learning to two labeled datasets: a **regression task** predicting house prices, and a **classification task** predicting Titanic passenger survival. The goal was to learn the full ML workflow — preparing data, splitting it into training and testing sets, training a model, and evaluating performance with the appropriate metric for each task type.

---

## 📁 Repository Structure

```
# AnalystLabs_Week_4_Analysis

## Repository Structure

| File | Description |
|------|-------------|
| 📄 `Housing_Cleaned.csv` | Cleaned Housing dataset from Week 1 used for the Linear Regression model. |
| 📄 `Titanic_Cleaned.csv` | Cleaned Titanic dataset from Week 1 used for the Logistic Regression model. |
| 📓 `Week4_Supervised_Learning.ipynb` | Complete Jupyter Notebook containing data preprocessing, feature engineering, model building, evaluation, and visualizations for both projects. |
| 📝 `Week4_Model_Evaluation_Report.docx` | Detailed report summarizing model performance, evaluation metrics, key findings, and recommendations. |
| 📘 `README.md` | Documentation providing the project overview, repository structure, objectives, and usage instructions. |
**Dataset links:**
- [House Prices Dataset (Kaggle)](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)
- [Titanic Dataset (Kaggle)](https://www.kaggle.com/c/titanic/data)

---

## 🎯 Objective

Understand how to build predictive models using labeled datasets — preparing data, splitting into train/test sets, building regression and classification models, and evaluating their performance.

---

## 🔬 Task 1  Regression: Predicting House Prices

**Dataset:** Housing_Cleaned.csv (545 rows, 12 features)
**Target:** `price` (continuous)
**Model:** Linear Regression
**Evaluation Metric:** RMSE

### Steps
1. Loaded the cleaned dataset and verified zero missing values
2. Selected 12 numeric/encoded features and `price` as target
3. Split 80/20 into training and testing sets
4. Trained a Linear Regression model
5. Generated predictions on the test set
6. Evaluated using RMSE (and supplementary R²)

### Result

| Metric | Value |
|--------|-------|
| RMSE | £1,331,071 |
| R² | 0.65 |

**Interpretation:** The model explains 65% of the variance in house prices, with an average prediction error of ~28% of the mean price. Bathrooms was the strongest individual price driver, followed by air conditioning and preferred area.

---

## 🔬 Task 2  Classification: Predicting Titanic Survival

**Dataset:** Titanic_Cleaned.csv (891 rows, 9 features)
**Target:** `Survived` (binary: 0 = Died, 1 = Survived)
**Model:** Logistic Regression
**Evaluation Metric:** Accuracy Score

### Steps
1. Loaded the cleaned dataset and verified zero missing values
2. Confirmed `Sex` and `Embarked` were already label-encoded from Week 1
3. Selected 9 features and `Survived` as target
4. Split 80/20 into training and testing sets (stratified to preserve class balance)
5. Applied StandardScaler for feature scaling
6. Trained a Logistic Regression model
7. Generated predictions and survival probabilities on the test set
8. Evaluated using Accuracy Score (plus confusion matrix and classification report)

### Result

| Metric | Value |
|--------|-------|
| Accuracy | 80.45% |
| Baseline Accuracy | 61.62% |
| Improvement | +18.83 percentage points |

**Interpretation:** The model substantially outperforms the naive baseline of always predicting "Died." Sex was overwhelmingly the strongest predictor, consistent with the historical "women and children first" evacuation protocol. The model is more reliable at predicting deaths (88% recall) than survivals (68% recall).

---

## 📊 Model Performance Summary

| Model | Dataset | Task | Metric | Result |
|-------|---------|------|--------|--------|
| Linear Regression | Housing | Regression | RMSE | £1,331,071 (R²=0.65) |
| Logistic Regression | Titanic | Classification | Accuracy | 80.45% |

---

## 🔑 Key Insights

1. **Bathrooms is the strongest price driver** in the Housing model — even outranking Area on a per-unit basis
2. **Sex is the dominant survival predictor** in the Titanic model — by a wide margin over all other features
3. **Both models comfortably beat their respective baselines**, confirming they learned genuine signal rather than noise
4. **Feature scaling was essential** for Logistic Regression — coefficients were only meaningful after standardizing Fare, Age, and binary features onto the same scale
5. **Evaluation metric choice matters** — RMSE only makes sense in context of the mean price; Accuracy only makes sense compared to the baseline rate

---

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas / NumPy** — data manipulation
- **Scikit-learn** — LinearRegression, LogisticRegression, train_test_split, StandardScaler, metrics
- **Matplotlib / Seaborn** — visualizations
- **Jupyter Notebook** — interactive analysis environment

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Run the Analysis

```bash
git clone https://github.com/YOUR_USERNAME/week4-supervised-learning.git
cd week4-supervised-learning
jupyter notebook Week4_Supervised_Learning.ipynb
```

---

## 📄 Outputs

| File | Description |
|------|-------------|
| `Week4_Supervised_Learning.ipynb` | Full notebook covering both tasks — data loading, preprocessing, train/test split, model training, predictions, evaluation, comments throughout |
| `Week4_Model_Evaluation_Report.docx` | Dataset descriptions, steps taken, model performance, challenges encountered, key insights |

---

## 🤝 Contributing

Pull requests are welcome. For major changes, open an issue first.

---

## 📝 License

Open source under the [MIT License](LICENSE).

---

*Part of the AnalystLab Africa Data Science Internship Program — Batch B (June–August)*
