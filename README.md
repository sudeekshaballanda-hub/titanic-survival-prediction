# 🚢 Titanic Survival Prediction

### Machine Learning from Disaster | Kaggle Competition

Predicting passenger survival aboard the Titanic using Machine Learning and Python.

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Kaggle-Competition-20BEFF?logo=kaggle&logoColor=white](https://img.shields.io/badge/Kaggle-Competition-20BEFF?logo=kaggle\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" />
\</p>

---

## 📌 About the Project

This project is based on the famous **Titanic – Machine Learning from Disaster** competition hosted on Kaggle.

The objective is to build a Machine Learning model that predicts whether a passenger survived the Titanic disaster using information such as age, gender, passenger class, fare, and other passenger details.

This was my first Kaggle Machine Learning competition, where I explored the complete workflow of a supervised learning problem — from understanding the dataset to training a model and submitting predictions.

## 🎯 Problem Statement

Given passenger information, predict the survival outcome:

- `0` – Did not survive
- `1` – Survived

This is a **Binary Classification** problem.

## 🛠️ Tech Stack

| Technology           | Purpose                        |
| -------------------- | ------------------------------ |
| Python               | Programming language           |
| Pandas               | Data manipulation and analysis |
| NumPy                | Numerical operations           |
| Matplotlib / Seaborn | Data visualization             |
| Scikit-learn         | Machine Learning               |
| Kaggle Notebooks     | Development environment        |

## 📂 Dataset

The dataset is provided by Kaggle and consists of two files:

| Dataset     | Description                               | Records |
| ----------- | ----------------------------------------- | ------: |
| `train.csv` | Passenger details with survival labels    |     891 |
| `test.csv`  | Passenger details without survival labels |     418 |

The training dataset is used to train and validate the model, while the test dataset is used to generate predictions for Kaggle submission.

**Dataset:** [Titanic Competition – Kaggle](https://www.kaggle.com/competitions/titanic/data)

## ⚙️ Project Workflow

The project follows these major steps:

1. **Data Loading** – Imported the Titanic datasets using Pandas.
2. **Exploratory Data Analysis (EDA)** – Examined the dataset, its features, distributions, and missing values.
3. **Data Preprocessing** – Prepared the data for Machine Learning.
4. **Feature Preparation** – Selected and prepared the input features and target variable.
5. **Model Training** – Trained a Logistic Regression classifier.
6. **Model Evaluation** – Evaluated the model using validation data and classification metrics.
7. **Prediction** – Generated survival predictions for the test dataset.
8. **Kaggle Submission** – Created and submitted the required `submission.csv` file.

## 🤖 Machine Learning Model

**Algorithm: Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm commonly used for binary classification problems.

It estimates the probability of an outcome belonging to a particular class and predicts whether a passenger survived or did not survive.

## 📊 Results

| Evaluation Metric               |   Score |
| ------------------------------- | ------: |
| Validation Accuracy             |     80% |
| Kaggle Public Leaderboard Score | 0.77033 |

**Kaggle Score:** 77.033%

The model successfully generated predictions for all 418 passengers in the test dataset.

## 📁 Repository Structure

```text
titanic-survival-prediction/
│
├── titanic_survival_prediction.ipynb
└── README.md
```

## 🚀 How to Explore This Project

1. Clone or download this repository.
2. Open `titanic_survival_prediction.ipynb` using Jupyter Notebook or Google Colab.
3. Download the Titanic dataset from the Kaggle competition.
4. Upload the dataset to your notebook environment.
5. Execute the notebook cells in order to explore the implementation.

## 🏆 Kaggle Submission

The trained Logistic Regression model was used to generate predictions for the competition's test dataset.

**My Kaggle Competition:**
[View Titanic – Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)

**Public Leaderboard Score:** `0.77033`

## 📚 Key Learning Outcomes

Through this project, I gained practical experience in:

- Understanding supervised Machine Learning.
- Working with structured datasets using Pandas.
- Exploring and preprocessing real-world data.
- Implementing Logistic Regression.
- Evaluating classification models.
- Generating predictions for unseen data.
- Participating in a real-world Kaggle competition.

## 🔮 Future Improvements

- Experiment with Decision Tree and Random Forest classifiers.
- Explore feature engineering techniques.
- Compare multiple classification algorithms.
- Improve model performance through hyperparameter tuning.
- Perform deeper exploratory data analysis.

---

\<p align="center">   \<b>My first step into the world of Machine Learning 🚀\</b>   \<br/>   Learning by building, experimenting, and improving. \</p>
