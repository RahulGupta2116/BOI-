## 2. AI/ML-Based Classification of Suspicious Mule Accounts

### Problem Description

Banks are facing a growing number of cyber-enabled financial frauds involving mule accounts used to receive, transfer, and conceal fraudulent funds across multiple banking channels. Traditional rule-based monitoring systems are often unable to identify evolving fraud patterns and suspicious account behavior in real time.

The proposed solution aims to develop an **AI/ML-powered classification system** capable of **identifying suspicious and mule accounts** by analyzing features from financial transaction data **provided in this portal**.

Using the data provided, the solution should build AI/ML models that learn behavioural and transactional patterns to identify **suspicious and mule accounts**. The system should leverage machine learning techniques for anomaly detection, predictive risk scoring, and intelligent alert generation to help banks proactively detect and prevent the misuse of mule accounts in fraudulent fund movements.

The objective is to perform feature engineering on this data to identify the most relevant features for fraud and mule account detection, and build a classification model to accurately distinguish suspicious accounts from legitimate ones.

---

### Note

In the dataset, **feature 3924** is the target variable. The following are some commonly used features utilized by banks for fraud detection.

```text
F115
F321
F527
F531
F670
F1692
F2082
F2122
F2582
F2678
F2737
F2956
F3043
F3836
F3887
F3889
F3891
F3894
```

Create a professional Jupyter Notebook (.ipynb) for this project.

Project: BOI – AI/ML-Based Classification of Suspicious Mule Accounts

The notebook should be well structured with Markdown explanations and Python code cells. It should be production-quality, easy to understand, and ready to run once the dataset is added.

Structure the notebook with the following sections:

1. Project Overview
   - Title
   - Objective
   - Problem Statement

2. Import Required Libraries

3. Load Dataset

4. Dataset Overview
   - Shape
   - Data Types
   - Missing Values
   - Duplicate Rows
   - Summary Statistics

5. Exploratory Data Analysis (EDA)
   - Explore the dataset
   - Analyze the target variable
   - Visualize important distributions
   - Identify potential issues in the data

6. Data Preprocessing
   - Clean the dataset
   - Handle missing values appropriately
   - Handle duplicates if present
   - Perform any necessary transformations
   - Engineer useful features if beneficial

7. Model Development
   - Analyze the dataset and determine the most suitable machine learning approach.
   - Select, train, tune, and compare appropriate models based on the characteristics of the data.
   - Justify the choices through comments and markdown explanations.

8. Model Evaluation
   - Use appropriate evaluation metrics based on the problem.
   - Include relevant visualizations and performance analysis.

9. Model Explainability
   - Explain the predictions using suitable techniques where appropriate.
   - Show feature importance or other interpretability methods if applicable.

10. Prediction
   - Demonstrate predictions on sample data.
   - Generate confidence or risk scores if appropriate.

11. Conclusion
   - Summarize findings.
   - Discuss strengths, limitations, and possible future improvements.

Requirements:
- Make decisions based on the dataset rather than assumptions.
- Choose preprocessing techniques, feature engineering methods, models, and evaluation metrics automatically according to the data.
- Write clean, modular, well-commented code.
- Add Markdown explanations before every major section.
- Follow machine learning best practices.
- The notebook should be reproducible and ready for future improvements.
