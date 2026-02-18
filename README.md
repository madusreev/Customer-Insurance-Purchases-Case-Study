# Customer-Insurance-Purchases-Case-Study
Machine Learning project developed as a Bank Insurance Analyst to predict customer insurance purchases based on age and estimated salary. Multiple classification algorithms (Logistic Regression, KNN, SVM, Decision Tree, and Random Forest) are implemented and compared to identify the best model with high accuracy and good generalization.

#  Insurance Purchase Prediction using Machine Learning

##  Project Overview

This project is developed from the perspective of a **Data Analyst at a Bank Insurance Company**. The objective is to build a Machine Learning model that predicts whether a customer will purchase insurance based on key attributes such as **Age** and **Estimated Salary**, while excluding sensitive personal data like passwords or account numbers.

The project focuses on comparing multiple classification algorithms to determine the most accurate and generalized model for real-world deployment.

---

##  Business Goal

The goal is to leverage customer demographic data to:

- Predict potential insurance buyers  
- Improve targeted marketing strategies  
- Support data-driven decision-making  
- Increase conversion rates and reduce marketing costs  

By analyzing patterns in age and salary, the company can proactively identify customers likely to purchase insurance.

---

##  Problem Statement

The primary challenge is to implement and compare multiple Machine Learning classification algorithms to:

- Evaluate performance metrics (Accuracy, Precision, Recall, F1-score)  
- Analyze model complexity and overfitting  
- Identify the most suitable model  
- Balance prediction accuracy with generalization capability  

The final objective is to select the best-performing algorithm that fits the data without overfitting.

---

##  Methodology

### 1️ Data Preparation

- Dataset cleaning and preprocessing  
- Feature selection (Age & Estimated Salary)  
- Train-test split  
- Feature scaling using StandardScaler  

### 2️ Exploratory Data Analysis

- Scatter plot visualization of purchasing behavior  
- Understanding age-salary impact on buying decisions  

### 3️ Machine Learning Algorithms Used

- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest (Ensemble Learning)  

### 4️ Model Training & Evaluation

Each model is evaluated using:

- Accuracy Score  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  

### 5️ Comparative Analysis

Models are compared based on:

- Accuracy  
- Generalization performance  
- Overfitting risk  
- Model complexity  

---

##  Graphical Analysis & Predictions

The dataset is visualized using scatter plots to observe patterns in customer purchasing behavior based on age and salary.

Predictions were tested for the following scenarios:

### Scenario 1

| Age | Salary    | Prediction      |
| --- | --------- | --------------- |
| 30  | 87,000    | Likely Purchase |
| 40  | No Salary | Unlikely        |
| 40  | 100,000   | Likely Purchase |
| 50  | No Salary | Unlikely        |


### Scenario 2

| Age | Salary      | Prediction  |
| --- | ----------- | ----------- |
| 18  | No Salary   | Unlikely    |
| 22  | 600,000     | Likely      |
| 35  | 2,500,000   | Very Likely |
| 60  | 100,000,000 | Likely      |


The trained model predicts whether each profile is likely to purchase insurance.

---

##  Hypotheses & Assumptions

Based on data analysis, the following assumptions were tested:

- Younger individuals with higher salaries are more likely to purchase insurance.  
- Older individuals with lower salaries are less likely to purchase insurance.  
- Salary may have a stronger influence than age in predicting insurance purchases.  

These assumptions were validated using the trained Machine Learning models and feature importance analysis.

---

##  Final Model Selection

After comparing all classification algorithms, the optimal model was selected based on:

- Highest accuracy  
- Balanced precision and recall  
- Strong generalization ability  
- Low overfitting risk  

Ensemble methods such as **Random Forest** typically demonstrated superior performance.

---

##  Lessons Learned

- Feature scaling significantly improves model performance.  
- Ensemble models enhance prediction stability.  
- Proper model evaluation prevents overfitting.  
- Data-driven decisions improve business efficiency.  

---

##  Real-Life Applications

### Case Study 1: Banking & Insurance

Predict customers likely to purchase:

- Health insurance  
- Loan protection insurance  
- Investment-linked policies  

### Case Study 2: Marketing Analytics

Customer segmentation for:

- Targeted campaigns  
- Personalized recommendations  
- Premium plan promotions  

---

##  Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

##  Conclusion

This project demonstrates how Machine Learning classification algorithms can be effectively applied in the insurance domain to predict customer purchasing behavior. By comparing multiple models and selecting the most suitable one, the system ensures high accuracy while maintaining strong generalization performance.

The approach aligns with the business objective of enhancing strategic decision-making and improving customer targeting efficiency.
