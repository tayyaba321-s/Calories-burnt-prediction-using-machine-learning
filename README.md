# Calories Burn Prediction Using Machine Learning
## problem statement:
The objective of this project is to predict the number of calories burned during physical exercise using personal and physiological attributes of individuals.The dataset contains information such as gender, age, height, weight, exercise duration, heart rate, and body temperature. Using these features, a supervised machine learning regression model is developed to estimate the calories burned by an individual during exercise.Accurate calorie prediction can help in fitness tracking, health monitoring, and personalized workout planning.
### Dataset
- exercise.csv: Contains exercise and body-related features
- calories.csv: Contains target variable (Calories)
## Features
Input:
- Gender
- Age
- Height
- Weight
- Duration
- Heart Rate
- Body Temperature

Output:
- Calories Burned
## Data Preprocessing
- Handling missing values
- Encoding categorical variables
- Feature scaling
- Merging datasets
- Train-test split
## Data Visualization
Count Plot
Used for:Gender distribution
Histogram 
Used for:Age, Height, Width
Scatter Plot
Used for:Exercise Duration vs Calories
Heart Rate vs Calories
Heatmap (Correlation Matrix)
Used for:
Relationship among numerical features
## Models Used
- XGBoost regression
## Evaluation
- R squared used  to check variance between train_data_prediction and test_daat_prediction
- MAE used to check model performance and accuracy
## Model Deployment?
Model deployment is the process of using a trained machine learning model in a real-world environment so it can make predictions on new data.
- use pickle library save the trained ml model for future prediction on new unseen data without training model.