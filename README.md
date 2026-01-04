Zenvy Task - Payroll Risk Scoring System
Hi, this is my submission for the Data Science Intern task.

The goal of this project was to build a system that can flag High-Risk payroll records. Since I didn't have a real dataset, I wrote a script to generate my own synthetic data to simulate employees with different attendance, leave, and salary patterns.




What is in this repository?
Payroll_Risk_Analysis.ipynb: The main Jupyter Notebook containing all the code, from data generation to model testing.

README.md: This file.

What I did
Data Generation: I created a dataset of 1,000 employees. I defined High Risk logic based on people who take too many leaves but still get high salary hikes.


Feature Engineering: I added new columns to see how much an employee costs versus how much they actually work.

Modeling: I trained and compared three different models to see which one predicted risk the best: Logistic Regression, Random Forest, and XGBoost.

Evaluation: I checked the accuracy and created a table to compare the models, along with checking feature importance.

Results
Best Model: The XGBoost and Random Forest models performed much better than Logistic Regression.

Key Findings: The derived cost metrics and salary changes were the strongest indicators of risk in my simulated data.

How to run it
You just need Python and a few standard libraries.

Download the Payroll_Risk_Analysis.ipynb file.

Install libraries if you don't have them: pip install pandas numpy scikit-learn seaborn matplotlib xgboost

Open the notebook in Jupyter or Google Colab and run all cells.