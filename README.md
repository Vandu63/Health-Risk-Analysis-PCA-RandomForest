📊 Health Risk Analysis using PCA and Random Forest
📌 Project Overview

This project performs comprehensive data analysis and interpretation on a health risk dataset containing biometric and biochemical indicators. The objective is to identify feature redundancy, apply Principal Component Analysis (PCA) for dimensionality reduction, and evaluate classification performance using a Random Forest model.

🎯 Objectives

Perform Exploratory Data Analysis (EDA)

Analyze feature correlations using heatmaps

Identify redundant variables

Apply PCA to reduce dimensionality

Generate Scree Plot to retain 95% variance

Compare Random Forest performance before and after PCA

📂 Dataset Features

The dataset includes:

Demographic features (Age)

Body metrics (BMI, Waist Circumference)

Cardiovascular indicators (Blood Pressure measures)

Metabolic indicators (Glucose levels, HbA1c)

Lipid profile metrics (Cholesterol levels)

Heart rate metrics

Target variable: Risk Label (0 = Low Risk, 1 = High Risk)

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

📊 Methodology

Data Cleaning and Preprocessing

Correlation Analysis and Visualization

PCA Implementation and Scree Plot Analysis

Model Training using Random Forest

Performance Comparison (Accuracy & Computation Time)

📈 Results

PCA reduced feature redundancy.

Achieved dimensionality reduction while retaining 95% variance.

Compared classification accuracy and computational efficiency between original and PCA-transformed datasets.

🚀 Conclusion

Applying PCA helped reduce dimensionality and improve computational efficiency without significantly affecting model accuracy.
