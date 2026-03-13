# Housing Price Prediction using Machine Learning

## Project Overview

This project focuses on predicting housing prices using machine learning regression techniques. The goal is to analyze how housing characteristics such as area, number of bedrooms, bathrooms, and amenities influence property prices.

The project follows a standard data science workflow including exploratory data analysis, data preprocessing, model building, and model evaluation.

---

## Objective

The main objective of this project is to build regression models that can estimate house prices based on multiple housing features and evaluate how different variables contribute to price prediction.

---

## Dataset

The dataset contains housing-related features that influence property prices.

Key features include:

* **price** – Target variable representing the house price
* **area** – Total area of the house
* **bedrooms** – Number of bedrooms
* **bathrooms** – Number of bathrooms
* **stories** – Number of floors
* **parking** – Number of parking spaces
* **mainroad** – Whether the property is connected to a main road
* **guestroom** – Availability of guest room
* **basement** – Presence of basement
* **airconditioning** – Availability of AC
* **furnishingstatus** – Furnishing level of the house

---

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset and identify patterns using:

* Summary statistics
* Distribution plots
* Boxplots
* Correlation heatmaps

### 2. Univariate Analysis

Individual variables were analyzed to understand their distributions.

Examples:

* Price distribution
* Area distribution
* Bedrooms and bathrooms count
* Housing amenities

### 3. Bivariate Analysis

Relationships between variables were explored to identify factors influencing housing prices.

Examples:

* Area vs Price
* Price vs housing amenities
* Correlation between numerical features

### 4. Data Preprocessing

The dataset was prepared for machine learning by:

* Converting categorical variables into numerical form
* Applying one-hot encoding to categorical features
* Cleaning and restructuring the dataset

### 5. Model Building

Three Linear Regression models were created:

**Model 1:** Price vs Area
**Model 2:** Price vs Key Numerical Variables

* Area
* Bedrooms
* Bathrooms
* Stories

**Model 3:** Price vs All Available Features

### 6. Model Evaluation

Model performance was evaluated using regression metrics:

* **Mean Absolute Error (MAE)**
* **Mean Squared Error (MSE)**
* **Root Mean Squared Error (RMSE)**
* **R² Score**

---

## Key Insights

* House **area** has a strong influence on price.
* Adding more relevant features improves model performance.
* Housing amenities and structural characteristics also contribute to property valuation.

---

## Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Future Improvements

Possible improvements to the project include:

* Using advanced models such as Random Forest or Gradient Boosting
* Performing feature selection
* Applying hyperparameter tuning
* Building a deployable price prediction application

---

## Author

**Shubham**
Master’s in Data Science & Artificial Intelligence