# Loan Prediction Analysis

## 📌 Project Overview

**Loan Prediction Analysis** is a machine learning project that analyzes loan application data and predicts whether a loan application is likely to be approved or rejected.

The project explores applicant demographics, income, loan details, credit history, and property area to identify patterns associated with loan approval outcomes.

## 🎯 Objectives

* Analyze the factors associated with loan approval decisions.
* Explore patterns and relationships within applicant and loan data.
* Preprocess and prepare the dataset for machine learning.
* Build and compare multiple classification models.
* Identify the best-performing model for predicting loan approval status.

## 📊 Dataset

The dataset contains **614 loan applications** with **13 attributes**. The variables include applicant information such as gender, marital status, dependents, education, employment status, income, loan amount, loan term, credit history, property area, and loan status.

### Key Features

* `Gender`
* `Married`
* `Dependents`
* `Education`
* `Self_Employed`
* `ApplicantIncome`
* `CoapplicantIncome`
* `LoanAmount`
* `Loan_Amount_Term`
* `Credit_History`
* `Property_Area`

### Target Variable

`Loan_Status`

* `Y` → Loan Approved
* `N` → Loan Not Approved

## 🛠️ Technologies & Libraries

* **Python**
* **Jupyter Notebook**
* **NumPy**
* **Pandas**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**

## 🔄 Methodology

### 1. Data Exploration

The dataset was examined to understand its structure, data types, descriptive statistics, missing values, and relationships between numerical variables.

### 2. Data Preprocessing

Missing values were handled using appropriate imputation techniques, including mode-based imputation for categorical variables and mean imputation for `LoanAmount`. The `Dependents` variable was also transformed by replacing `3+` with `3`.
Categorical variables were converted into numerical features using one-hot encoding.

### 3. Feature Scaling & Data Splitting

The features were standardized using `StandardScaler`, and the dataset was divided into training and testing sets using an 80:20 split.

* **Training samples:** 491
* **Testing samples:** 123

### 4. Machine Learning Models

Three classification algorithms were evaluated:

* Logistic Regression
* Random Forest Classifier
* Decision Tree Classifier

### 5. Model Evaluation

The models were evaluated using accuracy, confusion matrices, precision, recall, and F1-score.

## 📈 Results

| Model                   | Accuracy |
| ----------------------- | -------: |
| **Logistic Regression** |  **79%** |
| Random Forest           |      77% |
| Decision Tree           |      67% |

Logistic Regression achieved the highest accuracy of **79%** among the three evaluated models.

## 💡 Key Insights

The analysis highlights the relevance of applicant financial information and **credit history** in understanding loan approval outcomes. The project demonstrates how exploratory data analysis and machine learning can be combined to support data-driven lending analysis.

## 📁 Project Structure

```text
Loan-Prediction-Analysis/
│
├── Loan_Prediction_Analysis_Minor_Project.ipynb
├── Loan_prediction.csv
└── README.md
```

## 🚀 How to Run

1. Clone or download the repository.
2. Install the required Python libraries.
3. Place `Loan_prediction.csv` in the same directory as the notebook.
4. Open `Loan_Prediction_Analysis_Minor_Project.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the notebook cells sequentially.

## 👤 Author

**Prathamesh Waghmare**

B.Sc. Data Science | MBA – Business Analytics

---

*Academic minor project demonstrating the application of data analysis and machine learning to loan approval prediction.*
