# 🏡 California Housing Price Prediction

## 📌 Summary

- Developed a Linear Regression model to predict median house values in California using the California Housing dataset and supervised machine learning techniques.
- Implemented a complete machine learning pipeline, including data exploration, missing-value handling, categorical feature encoding, model training, and prediction using Scikit-learn.
- Evaluated the model on unseen test data using Mean Absolute Error (MAE), achieving an average absolute prediction error of **$50,670.49**.

## 🎯 Project Objective

The main objective is to build a machine learning model that estimates the median house value in California based on available housing and demographic features.

## 🛠️ Technologies & Libraries

- **Python** – Programming language
- **Jupyter Notebook** – Interactive development environment
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Scikit-learn** – Data preprocessing, model training, and evaluation
- **Git & GitHub** – Version control and project management

## 📂 Project Structure

```text
California-Housing-ML/
│
├── data/
│   └── housing.csv
│
├── notebooks/
│   └── housing_analysis.ipynb
│
├── README.md
└── .gitignore
```

## 📊 Project Workflow

### 🔍 1. Data Exploration

- Loaded the California Housing dataset.
- Examined the dataset's structure and dimensions.
- Reviewed descriptive statistics.
- Identified missing values.

### 📈 2. Exploratory Data Analysis (EDA)

- Visualized the distribution of median house values using a histogram.
- Investigated the relationship between median income and median house values using a scatter plot.
- Identified a positive association between median income and housing prices.
- Observed an apparent upper limit around $500,000 in the recorded house values.

### ⚙️ 3. Data Preprocessing

Prepared the dataset for machine learning by:

- Separating input features from the target variable.
- Splitting the data into training and testing sets (80% training and 20% testing).
- Handling missing numerical values using median imputation.
- Handling missing categorical values using the most frequent value.
- Applying One-Hot Encoding to categorical features.
- Combining preprocessing operations using Scikit-learn's `ColumnTransformer`.

### 🤖 4. Model Development & Training

- Selected **Linear Regression** as the baseline regression algorithm.
- Built a machine learning pipeline using `make_pipeline`.
- Trained the model using the training dataset.
- Generated predictions for the test dataset.

### 📏 5. Model Evaluation

Evaluated the model using **Mean Absolute Error (MAE)**.

| Evaluation Metric         |     Result |
| ------------------------- | ---------: |
| Mean Absolute Error (MAE) | $50,670.49 |

The MAE represents the average absolute difference between the actual and predicted house prices.

The actual and predicted values were also compared using a scatter plot to visually examine the model's prediction performance.

### ⚠️ 6. Model Limitations

Although the model provides a useful starting point, it has several limitations:

- **Linear Relationship Assumption:** Linear Regression may not capture complex, non-linear relationships between housing features and prices.
- **Prediction Errors:** The model's MAE of approximately $50,670 indicates that its predictions still have considerable errors.
- **Extreme Values:** The model has difficulty accurately predicting some unusually low- or high-priced properties.
- **Dataset Limitations:** The apparent upper recording limit around $500,000 may prevent the model from learning the actual differences between more expensive properties.

More advanced algorithms, additional feature engineering, and further experimentation could potentially improve prediction performance.

## 🧠 Key Learning Outcomes

Through this project, I practiced:

- Exploring and understanding a real-world dataset.
- Performing Exploratory Data Analysis (EDA).
- Preparing numerical and categorical data.
- Building preprocessing pipelines with Scikit-learn.
- Training a Linear Regression model.
- Evaluating regression performance using MAE.
- Interpreting actual-versus-predicted visualizations.
- Identifying machine learning model limitations.

## 🏁 Conclusion

This project provided practical experience with the fundamental stages of a supervised machine learning workflow, from data exploration and preprocessing to model training and evaluation.

It also demonstrated the importance of evaluating model performance critically and understanding the limitations of a chosen algorithm.
