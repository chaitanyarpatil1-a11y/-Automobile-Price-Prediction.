Automobile Price Prediction 🚗

Project Overview

This project develops a Machine Learning model to predict automobile prices based on vehicle specifications and characteristics.

The objective is to understand how different automobile features influence vehicle prices and build a predictive model that can estimate prices for new vehicles.

Objectives

* Perform Exploratory Data Analysis (EDA).
* Identify missing values, outliers and relationships between features.
* Apply appropriate data preprocessing techniques.
* Build and compare multiple regression models.
* Perform hyperparameter tuning.
* Evaluate the final model using independent test data.
* Identify important features influencing automobile prices.

Dataset

The dataset contains automobile specifications, including:

* Car manufacturer
* Fuel type
* Body style
* Engine size
* Horsepower
* Curb weight
* Mileage
* Vehicle dimensions
* Automobile price (target variable)

Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Jupyter Notebook

Machine Learning Algorithms

The following models were implemented and compared:

1. Dummy Regressor
2. Linear Regression
3. Ridge Regression
4. Decision Tree Regressor
5. Random Forest Regressor
6. Gradient Boosting Regressor

RandomizedSearchCV and nested cross-validation were also used during model evaluation.

Best Model Performance

The tuned Gradient Boosting Regressor achieved the following independent test results:

Evaluation Metric	Score
MAE	1713.14
RMSE	2561.41
R² Score	0.9464

The model achieved a validation MAE of approximately 1496.59.

Note: The independent test dataset contains 41 observations, so further evaluation on larger datasets is recommended.

Important Features

The most influential features identified by the trained model include:

* Curb Weight
* Engine Size
* City MPG
* Highway MPG
* Horsepower

Project Files

* Automobile_Price_Prediction.ipynb – Complete project notebook.
* automobile_price_prediction_model.pkl – Trained machine learning model.
* README.md – Project documentation.

Future Improvements

* Evaluate the model using larger and more recent automobile datasets.
* Improve prediction accuracy across different price segments.
* Explore additional regression algorithms.
* Validate performance using external market data.

Author

Chaitanya Rajendra Patil

B.Tech – Artificial Intelligence and Machine Learning