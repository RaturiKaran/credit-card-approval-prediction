# Credit Card Approval Prediction System  

## Project Overview  
This project focuses on building a **machine learning-based Credit Card Approval Prediction System**. The goal is to automate and streamline the decision-making process for approving or rejecting credit card applications by analyzing applicant information such as income, employment status, credit history, and other demographic/financial attributes.  

The model leverages **classification algorithms** to predict approval outcomes based on historical application data.  

---

## Objectives  
- Predict whether a credit card application should be **approved** or **rejected**.  
- Reduce manual processing time and human errors in application evaluation.  
- Improve consistency in decision-making using data-driven insights.  

---

## Dataset  
The dataset contains applicant details such as:  
- **Demographics**: Age, Gender, Education level, Marital status  
- **Financial Information**: Annual income, Debt-to-income ratio, Loan history  
- **Credit History**: Credit score, Previous defaults, Number of open credit lines  
- **Application Outcome**: Approved (1) or Not Approved (0)  

**Source**: *Kaggle : https://www.kaggle.com/datasets/rikdifos/credit-card-approval-prediction/data*  

---


## Project Files

| File / Folder       | Description |
|---------------------|-------------|
| `/data/`            | Dataset used for the project |
| `/presentation/`    | Final presentation deck in PDF format |
| `/notebook/`        | Jupyter Notebook with the code |
| `/images/`          | Screenshots confusion matrix and notebook |
| `readme.md`         | Project overview |

##  Tools & Technologies  
- **Programming Language**: Python  
- **Libraries**: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn  
- **Modeling**: Logistic Regression, Decision Trees, Random Forest, Support Vector Machines(SVM)
- **Environment**: Jupyter Notebook / VS Code  

---

## Project Workflow  
1. **Data Collection & Loading** – Load dataset from CSV/Excel file.  
2. **Data Cleaning** – Handle missing values, remove duplicates, treat outliers.  
3. **Exploratory Data Analysis (EDA)** – Visualize feature distributions, relationships, and class balance.  
4. **Feature Engineering** – Encode categorical variables, normalize/scale numerical features.  
5. **Model Selection & Training** – Test multiple algorithms to find the best-performing one.  
6. **Model Evaluation** – Evaluate performance using Accuracy, Precision, Recall and Confusion Matrix.  
7. **Prediction** – Predict approval status for new applications.  
8. **Results & Insights** – Document key findings and recommendations.  

---

## Results  
- Best model achieved **XX% accuracy** on the test set.  
- Feature importance analysis revealed that **credit score, income level, and debt ratio** were the strongest predictors.  
- Suggested threshold adjustments to minimize false approvals while maximizing approval rate for eligible customers.  

---