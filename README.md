<!-- Student Performance Predictor -->

Project Overview

The Student Performance Predictor is a Data Science and Machine Learning project developed as part of the Sqrock IT Solutions Data Science Internship – Task 2.

The project analyzes student performance factors, identifies relationships between different academic and personal factors, and uses Machine Learning regression models to predict students' exam scores.

The system also compares multiple Machine Learning models and analyzes feature importance to identify the factors that have the greatest influence on predicted exam performance.

Problem Statement

Student performance can be affected by various academic, personal, and behavioral factors.

This project uses student performance data to analyze these factors and build Machine Learning models that can predict a student's exam score.

The prediction can help understand student performance patterns and identify important factors associated with academic results.

Dataset

The project uses the Student Performance Factors dataset stored in:

Student Performance Factors.csv

The dataset contains information related to student performance and includes numerical and categorical factors such as:

Hours Studied

Attendance

Previous Scores

Parental Involvement

Access to Resources

Extracurricular Activities

Sleep Hours

Motivation Level

Internet Access

Tutoring Sessions

Physical Activity

Learning Disabilities

Other student-related factors

The target variable used for prediction is:

Exam_Score

Project Workflow

1. Data Collection

The Student Performance Factors CSV dataset is loaded using Pandas.

df = pd.read_csv("Student Performance Factors.csv")

A relative file path is used so that the project can run on different computers.

2. Data Cleaning

The following data-cleaning operations are performed:

Check dataset information and dimensions

Check missing values

Check duplicate records

Identify numerical columns

Identify categorical columns

Handle missing numerical values

Handle missing categorical values

Missing numerical values are handled using the median, while missing categorical values are handled using the mode.

3. Exploratory Data Analysis

Several analyses and visualizations are performed to understand student performance and identify relationships between different factors and exam scores.

The project analyzes:

Study Hours vs Exam Score

Attendance vs Exam Score

Distribution of Exam Scores

Correlation between numerical features

Parental Involvement and Exam Score

Visualizations include:

Scatter plots

Histograms

Box plots

Correlation heatmap

4. Data Preprocessing

The dataset contains both numerical and categorical features.

The following preprocessing techniques are applied:

Missing-value handling

One-Hot Encoding for categorical variables

StandardScaler for numerical features

Separation of input features and target variable

Categorical variables are converted into numerical values using One-Hot Encoding.

Numerical features are standardized using StandardScaler.

5. Train-Test Split

The processed dataset is divided into training and testing datasets.

80% — Training data

20% — Testing data

The models are trained using the training data and evaluated using the unseen testing data.

Machine Learning Models

Three regression models are trained and compared:

1. Linear Regression

Linear Regression is used as the baseline regression model for predicting students' exam scores.

2. Decision Tree Regressor

A Decision Tree Regressor is used to model non-linear relationships between student performance factors and exam scores.

The model is trained with:

max_depth = 6
random_state = 42

3. Random Forest Regressor

A Random Forest Regressor is used as an ensemble Machine Learning model for predicting exam scores.

The model is trained using:

n_estimators = 200
max_depth = 10
random_state = 42

The three models are compared using the same testing dataset.

Model Evaluation

The Machine Learning models are evaluated using:

MAE — Mean Absolute Error

MSE — Mean Squared Error

R² Score — Coefficient of Determination

The results of all three models are compared to identify the best-performing model.

A higher R² Score indicates better explanatory performance, while lower MAE and MSE indicate lower prediction errors.

Exam Score Prediction

The trained Machine Learning models are used to predict students' exam scores.

The project compares:

Actual Exam Scores

Predicted Exam Scores

An Actual vs Predicted Exam Score visualization is used to understand the model's prediction performance.

Feature Importance

Feature importance is analyzed using the Random Forest Regressor.

The feature importance analysis identifies the top factors that contribute to the prediction of student exam scores.

The project visualizes the Top 10 Important Features using a bar chart.

Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

Project Structure

Student-Performance-Predictor/
│
├── Student_Performance_Predictor.ipynb
├── Student Performance Factors.csv
├── README.md
├── requirements.txt
└── .gitignore

How to Run the Project

1. Clone the repository

git clone <your-github-repository-url>

2. Open the project folder

cd Student-Performance-Predictor

3. Install the required libraries

pip install -r requirements.txt

4. Open Jupyter Notebook

jupyter notebook

5. Open

Student_Performance_Predictor.ipynb

6. Run all cells

Make sure Student Performance Factors.csv is available in the same project folder.

Output

The project produces:

Dataset information and preprocessing results

Missing-value analysis

Study Hours vs Exam Score visualization

Attendance vs Exam Score visualization

Exam Score distribution

Correlation heatmap

Parental Involvement analysis

Actual vs Predicted Exam Score visualization

Model comparison

MAE, MSE, and R² evaluation

R² model comparison visualization

Top 10 feature importance visualization

Limitations

The model is based on the available student performance factors in the dataset.

It does not currently include additional external factors such as:

Detailed teacher information

School infrastructure

Individual learning behavior over time

Real-time academic records

Psychological assessment data

Long-term historical performance

Therefore, predictions may not represent every factor that can influence a student's actual academic performance.

Future Improvements

The project can be improved by:

Applying hyperparameter tuning

Using cross-validation

Creating a complete Scikit-learn Pipeline

Testing additional Machine Learning algorithms

Using a larger and more diverse student dataset

Adding additional academic and behavioral features

Deploying the prediction model as a web application

Creating a user interface for entering student information

Saving the trained model for future predictions

Conclusion

The Student Performance Predictor demonstrates how historical student performance data can be cleaned, analyzed, and transformed into useful features for Machine Learning-based exam score prediction.

The project compares Linear Regression, Decision Tree Regressor, and Random Forest Regressor using MAE, MSE, and R² Score.

The project also uses Random Forest feature importance to identify the most influential factors associated with predicted student exam performance.