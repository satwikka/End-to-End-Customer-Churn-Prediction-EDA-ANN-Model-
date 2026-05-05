# End-to-End-Customer-Churn-Prediction-EDA-ANN-Model-
I’ll tailor it specifically to your notebook (ANN + EDA based churn project) with more concrete, resume-ready details.

---

# Customer Churn Prediction using ANN

## Overview

This project builds a Customer Churn Prediction system using an Artificial Neural Network (ANN). The objective is to predict whether a customer will leave a telecom service based on historical customer data.

The project covers the full machine learning lifecycle:

* Data cleaning
* Exploratory Data Analysis (EDA)
* Feature engineering
* Model training using ANN
* Model evaluation

---

## Problem Statement

Customer churn is a major challenge in subscription-based businesses. Predicting churn helps companies:

* Improve customer retention
* Reduce revenue loss
* Design targeted marketing strategies

---

## Dataset Description

The dataset contains customer information including:

* Customer demographics (gender, senior citizen, etc.)
* Account details (tenure, contract type)
* Services subscribed (internet service, phone service, etc.)
* Billing information (monthly charges, total charges)
* Target variable: `Churn` (Yes/No)

---

## Project Workflow

### 1. Data Preprocessing

* Removed unnecessary columns (e.g., customerID)
* Converted categorical variables into numerical format using encoding
* Handled missing or inconsistent values
* Scaled features using normalization techniques

---

### 2. Exploratory Data Analysis (EDA)

* Analyzed churn distribution
* Compared churn across:

  * Contract types
  * Tenure groups
  * Monthly charges
* Identified key patterns influencing churn

Key insights:

* Customers with month-to-month contracts have higher churn
* Higher monthly charges are associated with increased churn
* Short-tenure customers are more likely to churn

---

### 3. Feature Engineering

* Encoded categorical features using Label Encoding / One-Hot Encoding
* Standardized numerical features for ANN performance

---

### 4. Model Building (ANN)

* Built an Artificial Neural Network using TensorFlow/Keras
* Architecture:

  * Input layer
  * Hidden layers with activation functions (ReLU)
  * Output layer with Sigmoid activation (binary classification)

---

### 5. Model Evaluation

Evaluated the model using:

* Accuracy Score
* Confusion Matrix
* Precision and Recall
* F1 Score

The model predicts whether a customer will churn based on input features.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* TensorFlow / Keras

---

## How to Run the Project

### 1. Clone the repository

```
git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction
```

### 2. Create and activate virtual environment

```
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```
pip install -r requirements.txt
```

### 4. Run the notebook

```
jupyter notebook
```

Open:

```
ANN_Customer_Churn_Prediction_EDA_+_Model_Training.ipynb
```

---

## Results

* The ANN model successfully classifies customers into churn/non-churn categories
* Performance improves with proper feature scaling and tuning
* Provides a strong baseline for churn prediction problems

---

## Future Improvements

* Hyperparameter tuning for ANN
* Compare with other models (Logistic Regression, Random Forest, XGBoost)
* Deploy using Streamlit or Flask
* Integrate with real-time customer data pipelines

---

## Use Cases

* Telecom companies
* Subscription platforms
* SaaS businesses
* Banking and financial services

---

## Author

Alluri Venkata Satwika

-
