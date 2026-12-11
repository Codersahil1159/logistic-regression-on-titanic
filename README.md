# Logistic Regression – Titanic Survival Prediction

## Project Overview

This project uses Machine Learning (Logistic Regression) to predict whether a passenger survived the Titanic accident or not.

The objective is to build a classification model using passenger information such as age, gender, passenger class, fare and family details.

## Dataset Information

The dataset used in this project is `Titanic train dataset.csv`.

### Features

| Feature | Description |
|---|---|
| Pclass | Passenger class |
| Gender | Passenger gender |
| Age | Passenger age |
| SibSp | Number of siblings/spouses aboard |
| Parch | Number of parents/children aboard |
| Fare | Ticket fare |
| Embarked | Port of embarkation |
| Survived | Target variable |

## Project Workflow

1. Import required libraries.
2. Load the Titanic dataset.
3. Understand the dataset.
4. Check missing values.
5. Handle missing values using median and mode.
6. Remove unnecessary columns.
7. Check and remove duplicate records.
8. Perform Exploratory Data Analysis (EDA).
9. Perform univariate analysis.
10. Perform bivariate analysis.
11. Detect and remove outliers using IQR.
12. Perform categorical encoding.
13. Analyze the correlation matrix.
14. Separate independent and dependent variables.
15. Split the dataset into training and testing sets.
16. Apply feature scaling using StandardScaler.
17. Build a Logistic Regression model.
18. Make predictions.
19. Evaluate model performance.
20. Predict survival probability for a new passenger.

## Data Preprocessing

The following preprocessing techniques are used:

- Missing value handling using median and mode.
- Removal of unnecessary columns.
- Duplicate value removal.
- Outlier detection using IQR.
- Manual encoding for Gender.
- One-Hot Encoding for Embarked.
- Feature scaling using StandardScaler.

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification problems.

In this project, it predicts two classes:

- 0 – Not Survived
- 1 – Survived

## Model Training

The dataset is divided into:

- 80% Training Data
- 20% Testing Data

The Logistic Regression model is trained using the scaled training data.

## Model Evaluation

The model performance is evaluated using:

- Confusion Matrix
- Accuracy Score
- Precision Score
- Recall Score
- F1-Score

## Prediction

The trained model is used to predict whether a new passenger would survive.

The project also calculates the survival probability using `predict_proba()`.

### Sample Prediction

For a sample passenger:

- Predicted Class: Not Surviving
- Survival Probability: 19.6%
- Non-Survival Probability: 80.3%

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

Logistic-Regression-Titanic/
│
├── README.md
├── logistic regression on titanic.ipynb
└── Titanic train dataset.csv

## Conclusion

This project demonstrates the use of Logistic Regression for binary classification.

It covers data cleaning, exploratory data analysis, outlier detection, categorical encoding, feature scaling, model training, evaluation and survival prediction.

## Author

Sahil Tambe
