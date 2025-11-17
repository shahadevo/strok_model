#🧠 Stroke Prediction: Machine Learning Classifier
##📋 Overview
This project develops and evaluates several machine learning models to predict a patient's risk of suffering a stroke based on health and demographic features. The goal is to create a robust classification system for early risk identification in healthcare settings.

##💾 Dataset
The analysis uses the Healthcare Dataset for Stroke Prediction (healthcare-dataset-stroke-data.csv).

Target Variable: stroke (0 or 1). Key Predictors: age, hypertension, heart_disease, avg_glucose_level, bmi, etc.

##⚙️ Methodology
Preprocessing: Handling missing values, Label Encoding for categorical features, and Standard Scaling for numerical features.

Data Splitting: Stratified split into 70% Training and 30% Testing sets to maintain class balance.

Models Tested:

Logistic Regression (class_weight='balanced')

Random Forest Classifier

K-Nearest Neighbors (KNN)

Evaluation: Performance assessment using ROC-AUC Score, Recall (specifically for the stroke class), and Classification Report to account for high class imbalance.

##✨ Results Highlights
The Logistic Regression model showed the most balanced performance after optimization:

ROC-AUC Score: 0.823

Recall (Stroke Class): 0.71 (Successfully identifies 71% of actual stroke cases in the test set).

##🚀 How to Run
The entire workflow is contained within the Final_projectNEW(1).ipynb Jupyter Notebook.

Clone this repository.

Install dependencies: pandas, numpy, scikit-learn, seaborn, matplotlib.

Run the cells sequentially in the provided notebook.
