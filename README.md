# Breast_cancer-Detectection
A Machine Learning-based breast cancer detection system using Logistic Regression for tumor classification and performance evaluation.
## Breast Cancer Detection System using Machine Learning
## Project Overview

This project implements a Breast Cancer Detection System using Logistic Regression to classify tumors as Malignant (1) or Benign (0) based on medical diagnostic features.

The goal is to demonstrate how Machine Learning can assist in early breast cancer detection by analyzing numerical features extracted from digitized images of breast cell nuclei.

## Objectives

Perform data exploration and preprocessing

Train a Logistic Regression classification model

Evaluate model performance using key metrics

Visualize feature relationships

Build a clean, structured ML workflow

## Technologies & Tools

Python

Pandas & NumPy – Data manipulation

Matplotlib – Data visualization

Scikit-learn – Machine Learning (Logistic Regression)

Train/Test Split & Model Evaluation Metrics

## Dataset

The dataset contains multiple numerical features such as:

radius_mean

texture_mean

smoothness_mean

compactness_mean

and more...

Target column:

M → Malignant → 1

B → Benign → 0

## Project Workflow
## 1- Data Loading & Exploration

Load dataset using Pandas

Display structure and statistical summary

Check for missing values

## 2- Data Preprocessing

Remove unnecessary columns (id)

Encode diagnosis labels (M → 1, B → 0)

Separate features (X) and target (Y)

## 3- Train-Test Split

80% training data

20% testing data

random_state=42 for reproducibility

## 4- Model Training

Logistic Regression model

Fit model on training data

## 5- Model Evaluation

Accuracy Score

Confusion Matrix

Classification Report (Precision, Recall, F1-Score)

** Data Visualization **

The project includes feature visualization using scatter plots to analyze relationships such as:

smoothness_mean vs compactness_mean

This helps understand how different features contribute to tumor classification.

** Results**

The model outputs:

Overall Accuracy

Confusion Matrix

Precision, Recall, F1-Score

This provides insight into the model’s ability to correctly classify malignant and benign tumors.

#### How to Run the Project
# 1- Clone the repository
git clone https://github.com/your-username/breast-cancer-detection.git

# 2- Navigate to the project directory
cd breast-cancer-detection

# 3- Install required libraries
pip install -r requirements.txt

# 4- Run the main file
python Main.py

** Future Improvements**

Add Feature Scaling (StandardScaler)

Try advanced models (SVM, Random Forest, Neural Networks)

Build a Web Interface (Flask / FastAPI)

Deploy the model online

Add cross-validation for better performance evaluation

 **Author**

Abdelrhman Fahmy
Artificial Intelligence Student
Machine Learning Enthusiast
