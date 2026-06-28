# Titanic Survival Prediction 🚢

A Machine Learning project that predicts whether a passenger survived the Titanic disaster using passenger details. This project focuses on data preprocessing, feature engineering, and classification using the Titanic dataset.

## 📌 Project Overview

The goal of this project is to build a machine learning model that predicts passenger survival based on features such as:

- Passenger class
- Gender
- Age
- Fare paid

The dataset is cleaned and transformed before training the model.

---

## 📂 Dataset

The project uses the Titanic dataset containing information about passengers aboard the RMS Titanic.

### Features Used:

| Feature | Description |
|--------|-------------|
| Pclass | Passenger class (1st, 2nd, 3rd) |
| Sex | Gender of passenger |
| Age | Passenger age |
| Fare | Ticket fare |

### Target:

| Target | Description |
|--------|-------------|
| Survived | 0 = Did not survive, 1 = Survived |

---

## 🛠️ Data Preprocessing

The following preprocessing steps were performed:

- Removed unnecessary columns:
  - PassengerId
  - Name
  - SibSp
  - Parch
  - Ticket
  - Cabin
  - Embarked

- Converted categorical data into numerical form using:
