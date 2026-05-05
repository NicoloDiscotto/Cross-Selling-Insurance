# Cross Selling Insurance

## Project Description
Building a predictive model to identify customers interested in purchasing additional vehicle insurance, starting from real data on customers with health insurance.

## Objective
Build a predictive model capable of:
- Identify customers potentially interested in a new policy
- Support targeted marketing strategies
- Improve conversion rate and customer lifetime value

## Dataset
The dataset contains customer information, including:
- Demographic data (age, gender)
- Vehicle information (vehicle age, previous damage)
- Current insurance
- Sales channels and interactions
- TARGET: Response 1 if the customer is interested, 0 otherwise

## Library
- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`

## Approach
1. Data Preprocessing
- Missing values ​​
- Encoding categorical variables
- Feature scaling
- Class Imbalance Management via **SMOTE

2. Exploratory Data Analysis (EDA)
- Distribution analysis
- Correlations between features
- Identifying relevant patterns

3. Feature Engineering
- Transformations on relevant variables

4. Modeling
- Logistic Regression
- Random Forest
  
5. Rating
Key metrics:
- Accuracy
- Precision / Recall
- F1-score
- ROC-AUC


### Notes
This project was developed for educational and demonstration purposes for Data Science applications in the insurance industry.
