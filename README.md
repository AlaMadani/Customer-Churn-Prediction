# Customer Churn Prediction 📊

This project is a complete data science workflow aimed at predicting customer churn for a telecommunications company.

## 🎯 Project Goal

The goal of this project is to build and evaluate several machine learning models (like Logistic Regression, Random Forest, and SVM) to predict which customers are most likely to churn from a telecommunications service.

## 🚀 Methodology

The project followed these key steps:

1.  **Data Cleaning & EDA:** Loaded the Telco Churn dataset, handled missing values (like in 'TotalCharges'), and visualized key relationships to understand predictors of churn.
2.  **Feature Engineering:** Converted categorical data (like 'Contract' and 'InternetService') into numerical formats using one-hot encoding and scaled numerical features.
3.  **Handling Imbalanced Data:** Explored the impact of the imbalanced dataset (more non-churners than churners) and tested three different resampling techniques:
    * Oversampling (SMOTE)
    * Undersampling (RandomUnderSampler)
    * Combined Sampling (SMOTEENN)
4.  **Model Training & Evaluation:** Trained and compared several classification models, evaluating them based on the **F1-Score for the minority (Churn) class**. Models tested include:
    * Logistic Regression
    * Random Forest (with `GridSearchCV` for hyperparameter tuning)
    * Support Vector Machine (SVM)
    * XGBoost

## 📈 Key Findings & Conclusion

* **On the original, imbalanced data:** **Logistic Regression** performed the best.
* **On balanced data (using Oversampling - SMOTE):** A **fine-tuned Random Forest** performed the best.
* **On balanced data (using Combined Sampling - SMOTEENN):** All models tested showed similar performance.
* **On balanced data (using Undersampling - RandomUnderSampler):** All models tested showed similar performance, with **SVM** performing slightly better.

This analysis shows that the choice of resampling technique is just as important as the choice of model, with **SMOTE oversampling** providing the best-performing model overall.

## 🛠️ How to Run This Project

1.  Clone this repository to your local machine.
2.  Install the required libraries by running:
    ```
    pip install -r requirements.txt
    ```
3.  Open and run the `churn_analysis.ipynb` Jupyter Notebook.

## Libraries Used
* Pandas
* Scikit-learn
* Matplotlib
* Seaborn
* XGBoost
* Imbalanced-learn (for SMOTE, SMOTEENN, etc.)