# 🧠 Breast Cancer Classification using Random Forest

## 📌 Project Overview

Breast cancer is one of the most common cancers worldwide.
Early detection plays a crucial role in improving survival rates.

This project builds a **Machine Learning model** that classifies tumors as:

* **Malignant (Cancerous)**
* **Benign (Non-Cancerous)**

The model is trained using the **Breast Cancer Wisconsin Diagnostic Dataset** and implemented using a **Random Forest Classifier**.

---

# 📊 Dataset

Dataset Source:

Breast Cancer Wisconsin (Diagnostic) Dataset

Total Samples: **569**

Features: **30 numerical features**

Classes:

* **Malignant**
* **Benign**

Each feature describes characteristics of cell nuclei present in digitized images of breast masses.

Examples of features:

* radius
* texture
* perimeter
* area
* smoothness
* concavity
* symmetry

---

# ⚙️ Technologies Used

Python

Libraries:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* joblib

---

# 🔍 Project Workflow

The project follows a complete **Machine Learning pipeline**:

1️⃣ Data Loading

2️⃣ Exploratory Data Analysis (EDA)

3️⃣ Data Visualization

4️⃣ Feature Selection

5️⃣ Train/Test Split

6️⃣ Model Training

7️⃣ Model Evaluation

8️⃣ Model Saving

---

# 📈 Exploratory Data Analysis

EDA was performed to understand the dataset and feature relationships.

Visualizations include:

* Class distribution
* Feature histograms
* Correlation heatmap
* Pair plots
* Box plots

These visualizations help reveal patterns and correlations between tumor characteristics.

---

# 🧠 Machine Learning Model

Algorithm used:

Random Forest Classifier

Why Random Forest?

* Handles high dimensional data
* Reduces overfitting
* Works well for classification problems
* Provides feature importance

---

# 📊 Model Evaluation

Several metrics were used to evaluate model performance:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* ROC Curve
* Precision-Recall Curve

Example performance:

Accuracy ≈ **97% – 99%**

---

# 📉 Confusion Matrix

The confusion matrix shows how well the model predicts each class:

Actual vs Predicted classification of tumors.

It helps identify:

* True Positives
* True Negatives
* False Positives
* False Negatives

In medical problems, **False Negatives are the most critical errors**.

---

# 📈 ROC Curve

The **Receiver Operating Characteristic (ROC)** curve measures the ability of the model to distinguish between classes.

Metric used:

**AUC – Area Under Curve**

A model with AUC close to **1.0** indicates excellent classification performance.

---

# 📊 Feature Importance

Random Forest allows identification of the most important features affecting predictions.

Examples of important features:

* mean radius
* mean concavity
* worst perimeter
* worst radius

These features contribute significantly to distinguishing malignant tumors.

---

# 🗂 Project Structure

```
Breast-Cancer-Random-Forest/

│
├── data
│   └── dataset.csv
│
├── notebooks
│   └── breast_cancer_analysis.ipynb
│
├── model
│   └── rf_model.pkl
│
├── images
│   └── visualizations
│
├── requirements.txt
│
└── README.md
```

---

# 🚀 How to Run the Project

Clone the repository:

```
git clone https://github.com/yourusername/breast-cancer-random-forest.git
```

Install dependencies:

```
pip install -r requirements.txt
```

Run the notebook:

```
jupyter notebook
```

---

# 💡 Future Improvements

Possible enhancements for this project:

* Hyperparameter tuning (GridSearchCV)
* Cross-validation
* Feature engineering
* Model comparison (SVM, XGBoost)
* Deployment using Streamlit

---

# 📚 References

Dataset:

UCI Machine Learning Repository
Breast Cancer Wisconsin Dataset

---

# 👨‍💻 Author

Machine Learning Project by **Heema**

---

⭐ If you like this project, feel free to **star the repository**.
