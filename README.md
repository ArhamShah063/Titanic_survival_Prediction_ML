# Titanic Survival Prediction using Machine Learning

## Project Overview

This project predicts whether a passenger survived the Titanic disaster using machine learning techniques.

The project demonstrates the complete machine learning workflow including:
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Machine Learning Model Training
- Model Evaluation
- Model Comparison

The project is implemented using Python and Jupyter Notebook.

---

## Dataset

The dataset used in this project is from the Kaggle Titanic competition:

https://www.kaggle.com/c/titanic

The dataset contains passenger information such as:
- Age
- Gender
- Passenger Class
- Fare
- Family Information
- Embarked Port
- Survival Status

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Machine Learning Model Training
7. Model Evaluation
8. Model Comparison

---

## Exploratory Data Analysis (EDA)

The following analyses were performed:
- Survival Distribution
- Gender vs Survival
- Passenger Class vs Survival
- Age Distribution
- Fare Distribution
- Family Analysis
- Correlation Heatmap

---

## Data Cleaning and Preprocessing

The following preprocessing steps were performed:
- Removed the Cabin column due to excessive missing values
- Filled missing Age values using median
- Filled missing Embarked values using mode
- Removed unnecessary columns such as Name and Ticket
- Encoded categorical features into numerical format

---

## Feature Engineering

New features created:
- FamilySize
- IsAlone
- AgeGroup

These features help improve machine learning model performance.

---

## Machine Learning Models Used

The following machine learning models were trained and evaluated:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## Model Evaluation

Models were evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Project Screenshots

### Survival Distribution
![Survival Distribution](/Users/apple/Desktop/Titanic-ML-project/screenshots/Screenshot 2026-05-20 at 18.31.53.png)

### Gender vs Survival
![Gender vs Survival](/Users/apple/Desktop/Titanic-ML-project/screenshots/Screenshot 2026-05-20 at 18.32.19.png)

### Correlation Heatmap
![Correlation Heatmap](/Users/apple/Desktop/Titanic-ML-project/screenshots/Screenshot 2026-05-20 at 18.32.47.png)

### Model Accuracy Comparison
![Model Comparison](/Users/apple/Desktop/Titanic-ML-project/screenshots/Screenshot 2026-05-20 at 18.33.17.png)

---

## Project Structure

```text
titanic-ml-project/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
│
├── screenshots/
│
├── titanic_analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Results

- Successfully built multiple machine learning models
- Compared model performances using accuracy metrics
- Random Forest achieved the best overall performance

---

## Future Improvements

- Hyperparameter tuning
- Advanced feature engineering
- Streamlit deployment
- Cross-validation
- Deep learning approaches

---

## Learning Outcomes

Through this project, I learned:
- Data preprocessing techniques
- Exploratory data analysis
- Feature engineering
- Machine learning workflows
- Model evaluation techniques
- GitHub project organization

---

## Author

Arham Shah