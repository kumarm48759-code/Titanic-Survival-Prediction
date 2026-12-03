# Titanic Survival Prediction

## Project Overview
This project focuses on predicting passenger survival on the Titanic using Machine Learning classification algorithms. It involves data cleaning, exploratory data analysis (EDA), feature preprocessing, model training, and performance comparison.

## Objectives
- Explore and understand the Titanic dataset using Pandas.
- Identify and handle missing values using statistical imputation.
- Encode categorical features using Label Encoding and One-Hot Encoding.
- Visualize passenger age distribution using Matplotlib and Seaborn.
- Train multiple Machine Learning classification algorithms.
- Compare model performance using evaluation metrics.

## Dataset
**Source:** [Titanic Dataset – Kaggle](https://www.kaggle.com/competitions/titanic/data)

The dataset contains passenger information, including:
- PassengerId
- Pclass
- Name
- Sex
- Age
- SibSp
- Parch
- Ticket
- Fare
- Cabin
- Embarked
- Survived (Target Variable)

## Technologies and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Exploration
- Load the dataset using Pandas.
- Examine dataset structure using `info()` and `describe()`.
- Identify missing values and understand feature distributions.

### 2. Data Cleaning and Preprocessing
- Handle missing Age values using median imputation.
- Handle missing Embarked values using mode imputation.
- Remove the Cabin column due to a high proportion of missing values.
- Encode Sex using Label Encoding.
- Encode Embarked using One-Hot Encoding.

### 3. Exploratory Data Analysis
- Visualize passenger age distribution.
- Analyze data distributions using Matplotlib and Seaborn.

### 4. Feature Selection and Data Splitting
- Separate independent features (X) and target variable (y).
- Remove irrelevant columns for the initial model.
- Split the dataset into training and testing sets (80:20).
- Apply StandardScaler for feature scaling.

### 5. Model Training and Comparison

The following classification algorithms are implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)

### 6. Model Evaluation
Evaluate the trained models using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Compare the performance of different algorithms to identify the best-performing model based on evaluation metrics.

## Repository Structure

```text
Titanic-Survival-Prediction/
│
└── prediction/
    ├── Titanic_Survival_Prediction.ipynb
    ├── titanic_cleaned.csv
    └── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Download the original Titanic training dataset from Kaggle.
3. Place `train.csv` in the appropriate working directory.
4. Install the required dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

5. Open the Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `Titanic_Survival_Prediction.ipynb`.
7. Execute the notebook cells sequentially.

## Expected Outcome
- A cleaned and preprocessed Titanic dataset.
- Visualizations showing passenger age distribution.
- Trained classification models.
- A comparative analysis of different algorithms using evaluation metrics.

## Author
Manoj