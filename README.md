# TELECOM_CHURN_PREDICTION
# Telecom Customer Churn Prediction Using Machine Learning and Artificial Neural Network (ANN)

## 1. Project Overview

Telecom Customer Churn Prediction is a Machine Learning project that aims to predict whether a telecom customer will remain active or leave the company.

Customer churn is a major challenge for telecom companies because losing existing customers can negatively affect business revenue. This project uses customer data to identify potential churners and help businesses take preventive actions.

The project explores traditional Machine Learning algorithms and Artificial Neural Networks (ANN) to build and evaluate predictive models.

## 2. Objectives

- Analyze telecom customer data.
- Perform data cleaning and preprocessing.
- Handle missing values in the target variable.
- Separate features (X) and target (y).
- Split the dataset into training and testing sets.
- Build and compare Machine Learning models.
- Develop an Artificial Neural Network (ANN).
- Evaluate models using classification metrics.
- Identify the most suitable model for churn prediction.

## 3. Dataset Information

The dataset contains telecom customer information with 31,789 records and 21 columns before removing records with missing churn labels.

Target variable: `churn`

The target variable contains two classes:

- **Active:** Customers who continue using the telecom service.
- **Churned:** Customers who have left the telecom service.

During preprocessing:
- 20 records with missing churn labels were identified.
- 31,769 labelled records were retained for model development.

## 4. Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## 5. Project Workflow

### Step 1: Data Loading and Exploration
- Load the original dataset.
- Examine dataset dimensions.
- Inspect column names and data types.
- Understand the distribution of customer churn.

### Step 2: Data Cleaning and Preprocessing
- Identify missing values.
- Handle missing churn labels.
- Separate labelled and unlabelled records.
- Prepare the dataset for machine learning.

### Step 3: Feature and Target Separation

The independent variables (features) and dependent variable (target) were separated.

```python
X = labelled_df.drop(columns=['churn'])
y = labelled_df['churn']
```

Here:
- `X` contains the input features.
- `y` contains the target variable (churn).

### Step 4: Train-Test Split

The labelled dataset was divided into training and testing sets using an 80:20 ratio.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
```

- 80% of the data is used for training.
- 20% of the data is used for testing.
- `random_state=42` ensures reproducibility.
- `stratify=y` maintains the approximate class distribution.

### Step 5: Machine Learning Model Development

Traditional Machine Learning algorithms are trained and evaluated to predict customer churn.

### Step 6: Artificial Neural Network (ANN)

A neural network is developed using TensorFlow and Keras to learn patterns from customer data and predict churn.

### Step 7: Model Evaluation and Comparison

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

Special attention is given to Recall for the Churned class because identifying customers likely to leave is important for telecom businesses.

## 6. Expected Project Outcome

The project aims to develop a reliable churn prediction model that can:

- Identify customers who are likely to churn.
- Compare traditional ML models with ANN.
- Help telecom companies understand customer churn patterns.
- Support customer retention strategies.

## 7. Repository Structure

```text
Telecom-Customer-Churn-Prediction/
│
├── TELECOM_CHURN_PREDICTION.ipynb
├── README.md
└── dataset/
    └── telecom_customer_churn.csv
```

*Note: Update the dataset filename and folder structure according to your actual repository.*

## 8. How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Telecom-Customer-Churn-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `TELECOM_CHURN_PREDICTION.ipynb` and execute the cells sequentially.

## 9. Future Improvements

- Hyperparameter tuning for better model performance.
- Feature importance analysis.
- Model deployment using Streamlit or Flask.
- Real-time customer churn prediction.
- Interactive dashboard for business insights.

## 10. Conclusion

This project demonstrates the application of Machine Learning and Artificial Neural Networks in solving a real-world telecom business problem. By analyzing customer data and predicting churn, the project aims to help telecom companies improve customer retention and make data-driven decisions.

---

**Project Domain:** Machine Learning | Deep Learning | Data Analytics

**Developed using:** Python, Scikit-learn, TensorFlow and Jupyter Notebook
