# 🔢 Pendigit Analysis & Visualization - Handwritten Digit Recognition with Ensemble Methods

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-latest-F7931E.svg)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-latest-0080FF.svg)](https://xgboost.ai/)
[![Pandas](https://img.shields.io/badge/Pandas-latest-150458.svg)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Pendigit Analysis & Visualization** explores the Pendigit handwritten-digits dataset (UCI) — numeric pen-stroke samples for digits 0–9 — through exploratory data analysis, rich visualizations, and a suite of ensemble machine-learning models. It compares Decision Trees, Bagging, Random Forest, Boosting, and PCA/feature-selection pipelines to evaluate accuracy and overfitting trade-offs.

---

## ✨ Key Features

### 🎯 1. Exploratory Data Analysis
- Inspects dataset structure, checks for empty values, and identifies the most influential features.
- Detects redundant features to guide preprocessing decisions.

### ⚡ 2. Data Visualization
- Scatter plots for every feature against the digit class, plus a feature correlation heatmap.
- Sample digit representations and confusion matrices for each trained model.

### 🔍 3. Ensemble & Tree Models
- **Decision Tree**: explores tree-depth effects on accuracy and compares training and test accuracy to show overfitting.
- **Bagging**: compares hard vs. soft voting (with SVM and Decision Tree estimators).
- **Random Forest**: sweeps 5 values of `n_estimators` and plots accuracy vs. estimator count.
- **Boosting**: GradientBoosting with grid-searched hyperparameters plus an XGBoost comparison.

### 📊 4. PCA & Feature Selection
- Standardizes features, selects the top features with `SelectKBest`, and applies PCA for dimensionality reduction.
- Retrains models on the reduced space, which lowers accuracy on this dataset.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Pendigit CSVs train/test] --> B[Pandas Load & Inspection]
    B --> C[EDA & Visualization]
    C --> D[Separate Train and Test Files]
    D --> E[Decision Tree & Pruning]
    D --> F[Bagging Hard/Soft Voting]
    D --> G[Random Forest Estimator Sweep]
    D --> H[Boosting & XGBoost]
    E --> I[Accuracy & Confusion Matrices]
    F --> I
    G --> I
    H --> I
    D --> J[PCA & Feature Selection]
    J --> K[Retrain Models on Reduced Features]
    K --> I
```

---

## 🛠️ Technology Stack

### Backend / Core
- **Language**: Python
- **Data Manipulation**: Pandas, NumPy

### Data & Processing
- **Machine Learning**: Scikit-learn (DecisionTree, Bagging, RandomForest, GradientBoosting, PCA, SelectKBest), XGBoost
- **Visualization**: Matplotlib, Seaborn
- **Notebook Environment**: Jupyter Notebook

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.x** with `pip`
- **Jupyter Notebook**

### 1. Repository Setup
```bash
git clone https://github.com/MarwanAbdellah/Pendigit_Analysis_and_Visualization.ipynb.git
cd Pendigit_Analysis_and_Visualization.ipynb
```

### 2. Install Dependencies
```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
```

### 3. Run
Open and run the notebook:
```bash
jupyter notebook Pendigit_Analysis_and_Visualization.ipynb
```

---

## 📏 Results

Trained on 7,494 digits and scored on the 3,498 digits of the separate UCI test file, which come from other writers.

| Model | Test accuracy |
|---|---|
| **Bagging with SVM** | **98.20%** |
| XGBoost | 96.66% |
| Bagged random forest | 96.3% |
| GradientBoosting | 96.23% |
| Soft voting | 96.03% |
| Hard voting | 91.94% |
| SVC after feature selection and PCA | 91.77% |
| Decision tree, no depth limit | 91.77% |
| Random forest after feature selection and PCA | 91.17% |
| Bagging with decision trees | 89.14% |
| Decision tree, depth 7 | 87.48% |

An earlier version loaded the training file as the test file too, so it reported scores up to 100%.

---

## 🧪 Testing & Verification

No automated test suite is included. Verify the analysis by re-running the notebook cells end-to-end with `pendigits-tra.csv` and `pendigits-tes.csv` in the same folder, and compare the scores with the table above.

---

## 📁 Project Structure

```text
Pendigit_Analysis_and_Visualization.ipynb/
├── Pendigit_Analysis_and_Visualization.ipynb   # Analysis & modeling notebook
└── README.md                                   # Project documentation
```

---

## 👤 Author

**Marwan Abdellah**
- **GitHub**: [@MarwanAbdellah](https://github.com/MarwanAbdellah)
- **LinkedIn**: [Marwan Abdellah](https://www.linkedin.com/in/marwan-abdellah/)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
