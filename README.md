Overview

This project explores India's census dataset to uncover demographic, educational, and workforce patterns across districts. It combines exploratory data analysis (EDA) with machine learning models to understand and predict workforce participation.

Objectives
Analyze relationships between population, literacy, gender, and employment
Identify key factors affecting workforce participation
Build ML models to predict workforce size
Detect and handle data leakage for realistic modeling

Dataset Features
Population & Gender: Population, Male, Female
Workforce: Workers, Male_Workers, Female_Workers
Occupation Types: Agricultural_Workers, Household_Workers
Education: Literate, Secondary_Education, Graduate_Education
Religion: Hindus, Muslims, etc.
Age Groups

Key Challenge: Data Leakage (Critical Insight)

Initial models produced:

Linear Regression R² = 1.0

Solution

Removed leakage features:

Male_Workers
Female_Workers
Cultivator_Workers
Agricultural_Workers
Household_Workers

Machine Learning Models
Model	Before Fix	After Fix
Linear Regression	R² = 1.0	Realistic
Random Forest	R² ≈ 0.996	Lower but meaningful

Key Insights
Literacy has a moderate relationship with workforce participation
Significant gender gap in employment
Workforce distribution varies strongly by district demographics
Population-heavy districts dominate workforce size

Visualizations
Correlation Heatmap
Literacy vs Workforce scatter plots
Religion distribution
Feature importance (Random Forest)

Tech Stack
Python (Pandas, NumPy)
Visualization: Matplotlib, Seaborn
ML: Scikit-learn
Dashboard: Streamlit

