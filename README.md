# Analyzing-and-Predicting-Student-Performance-in-an-Online-Education-Platform

Project Overview
This project focuses on analyzing and predicting student performance within a simulated online education environment. Leveraging a synthetically generated dataset of 10,000 students, the project addresses key data science challenges including data generation, cleaning, and predictive modeling. The goal is to demonstrate a typical data science workflow, from raw data to insights and a predictive model.

Dataset
The project utilizes a synthetically generated dataset of 10,000 students. The dataset includes the following columns:

student_id: Unique identifier for each student.
enrollment_date: Date when the student enrolled.
course_id: Identifier for the course the student is enrolled in.
grades: Student grades (0-100).
attendance_rate: Student attendance rate.
assignment_completion: Rate of assignment completion.
study_hours: Number of hours studied.
demographic_category: Age group of the student (e.g., 18-24, 25-34).
tuition_fees: Tuition fees for the course.
pass_status: Binary indicator of whether the student passed the course (0 for fail, 1 for pass).
The dataset was designed to include common data quality issues such as:

Approximately 10% missing values across various columns.
Outliers (e.g., unrealistic grades).
Inconsistent date formats in enrollment_date.
Temporal trends (semester-based performance).
Project Structure
The project is organized as a Jupyter Notebook (or Google Colab notebook). The notebook is structured into the following main sections:

Setup: Installing necessary libraries (pandas, faker, scikit-learn, plotly, sqlite3).
Data Generation: Generating the synthetic dataset with specified characteristics and saving it as student_performance.csv.
Data Cleaning: Cleaning the generated dataset by handling missing values, standardizing date formats, removing outliers, and encoding categorical variables. The cleaned data is saved as cleaned_student_performance.csv and loaded into an SQLite database (student_performance.db).
Predictive Modeling: Training a logistic regression model to predict student pass status, including feature engineering and data splitting.
Model Evaluation and Interpretation: Evaluating the trained model using various metrics (accuracy, precision, F1-score, ROC AUC) and interpreting the model coefficients.
Business Intelligence (BI) Visualizations: Creating interactive visualizations using Plotly to explore the cleaned data and model performance.
Methodology
The project follows a standard data science workflow:

Data Simulation: Utilizing the Faker library to generate a synthetic dataset that mimics real-world student performance data with intentional data quality issues.
Data Preprocessing: Employing Pandas for data loading, cleaning, and transformation. Techniques include median and mode imputation for missing values, date format standardization using pd.to_datetime, outlier removal through filtering, and one-hot encoding for categorical features. Numerical features are scaled using StandardScaler.
Feature Engineering: Creating relevant features like an 'engagement score' and extracting temporal features from enrollment dates to enhance the predictive power of the model.
Model Training: Using Scikit-learn's LogisticRegression to build a classification model.
Model Evaluation: Assessing model performance using a range of metrics appropriate for classification tasks, including metrics suitable for potentially imbalanced datasets.
Visualization: Generating informative and interactive plots using Plotly to visualize data distributions, relationships, and model results (e.g., confusion matrix, pass rates by demographic, grades over time).
Results and Findings
The synthetic dataset successfully simulates common data quality challenges found in educational data.
The data cleaning process effectively handles missing values, inconsistent date formats, and outliers, resulting in a clean dataset suitable for analysis and modeling.
The initial logistic regression model's performance highlights the challenges of predicting pass status in this simulated dataset, particularly regarding class imbalance, as indicated by the evaluation metrics and confusion matrix.
The BI visualizations provide insights into student performance trends, demographic impacts, and the potential revenue at risk from failing students.
(Note: You can expand on the specific findings from your model evaluation and visualizations here based on the actual output from your notebook.)
