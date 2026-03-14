---

# Exploratory Data Analysis and Machine Learning Case Study

## Project Overview

This project demonstrates **data analysis, visualization, data merging techniques, and a machine learning pipeline using Python**.
It includes multiple examples of **Exploratory Data Analysis (EDA)**, **data preprocessing**, **data visualization**, and **model training** using popular Python libraries such as **Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn**.

The project showcases how real-world datasets can be cleaned, analyzed, visualized, merged, and used for predictive modeling.

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* CSV Data Handling

---

# Project Components

## 1. E-Commerce Sales Data Analysis

### Dataset

The dataset `ecommerce_sales.csv` contains information about:

* Product Name
* Category
* Price
* Quantity
* Date

### Data Cleaning Steps

* Converted **Date column** to datetime format.
* Handled missing values using **median imputation**.
* Created a new feature **TotalSales = Price × Quantity**.

### Visualizations Generated

1. **Total Sales by Category (Bar Chart)**
2. **Daily Sales Trend (Line Chart)**
3. **Price vs Quantity Relationship (Scatter Plot)**

### Additional Insights

* Average price per category
* Top 5 selling products by quantity

Generated images:

* `sales_by_category.png`
* `daily_sales_trend.png`
* `price_vs_quantity.png`

---

# 2. Student Performance Visualization

A **Polar Chart** compares:

* Planned Grades
* Actual Grades

Subjects included:

* C Programming
* Numerical Methods
* Operating Systems
* DBMS
* Computer Networks

This visualization helps understand **performance differences across subjects**.

---

# 3. Histogram Data Distribution

A **random dataset** is generated using NumPy and visualized using a **Histogram** to demonstrate:

* Data distribution
* Frequency analysis

---

# 4. Email Data Analysis (Mailbox Processing)

This module processes a **Gmail mailbox (.mbox) file** and converts it into a CSV file.

### Steps

1. Extract email metadata:

   * Subject
   * Sender
   * Date
   * Receiver
   * Labels
   * Thread ID
2. Convert data into a Pandas DataFrame
3. Perform analysis:

   * Descriptive statistics
   * Top email senders
4. Visualize:

   * **Monthly email counts**

---

# 5. Data Merging Examples

This project also demonstrates **data merging using Pandas**.

## Example 1: Stock Market Data

Two datasets are merged:

* Stock prices
* Trading volume

Merged dataset:

* `market_df`

Shows how to merge **MultiIndex DataFrames**.

---

## Example 2: Weather Data

Datasets merged:

* Temperature data
* Rainfall data

Output dataset:

* `weather_df`

Demonstrates **left join operations**.

---

## Example 3: Student Enrollment

Demonstrates **many-to-many merging**:

Datasets:

* Student Enrollment
* Class Textbooks

Output:

* Student enrollment with textbooks.

---

# 6. Machine Learning Pipeline (Unit 5)

This section demonstrates a **complete ML workflow**.

## Dataset Features

Input Features:

* Age
* Salary
* Gender
* City

Target Variable:

* Purchased

---

## Data Preprocessing

The pipeline handles:

### Numerical Features

* Missing values → Mean Imputation
* Feature Scaling → StandardScaler

### Categorical Features

* Missing values → Most Frequent
* Encoding → One Hot Encoding

---

## Model Used

Logistic Regression Classifier

---

## Training Process

Steps included:

1. Train-Test Split
2. Model Training
3. Prediction
4. Confusion Matrix
5. Classification Report

---

## Cross Validation

5-Fold Cross Validation is used to evaluate model performance.

Metric used:

* Precision Score

---

## Model Deployment

The trained pipeline is saved using **Joblib**:

```
unit5_model_pipeline.joblib
```

This allows the model to be reused for predictions.

---

## Example Prediction

A new user input:

```
Age: 29
Salary: 60000
Gender: Female
City: A
```

The saved model predicts whether the user is likely to **purchase**.

---

# How to Run the Project

## Step 1: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## Step 2: Run the Script

Run the Python file:

```bash
python eda_case_study.py
```

Or execute it in **Google Colab / Jupyter Notebook**.

---

# Project Learning Outcomes

This project demonstrates:

* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Data visualization techniques
* Dataset merging strategies
* Handling missing values
* Machine learning pipeline design
* Model evaluation
* Model deployment using Joblib

---

# Future Improvements

Possible improvements include:

* Using real-world large datasets
* Adding more machine learning models
* Building dashboards using Plotly or Power BI
* Deploying the model using Flask or FastAPI
