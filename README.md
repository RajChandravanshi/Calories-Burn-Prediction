# Calories Burn Prediction

A machine learning project that predicts the number of calories burned during physical activity based on various physiological and activity-related features.  
This model can be used in **fitness trackers**, **health monitoring apps**, and **sports performance analysis** tools to provide accurate calorie estimates.

---

## Objective
- Build and evaluate a **regression-based machine learning model** to predict calories burned using features such as:
  - Age
  - Gender
  - Height
  - Weight
  - Activity Duration
  - Heart Rate
  - Body Temperature
- Optimize the model for accuracy and reliability while addressing **multicollinearity** and other data quality issues.

---

## Dataset Description
The dataset contains the following features:

| Feature           | Description |
|-------------------|-------------|
| **Gender**        | Male or Female |
| **Age**           | Age in years |
| **Height**        | Height in centimeters |
| **Weight**        | Weight in kilograms |
| **Duration**      | Duration of activity in minutes |
| **Heart Rate**    | Average heart rate during the activity |
| **Body Temperature** | Average body temperature during the activity |
| **Calories**      | Target variable — total calories burned |

---

## Tech Stack
- **Python** – Core language
- **Pandas, NumPy** – Data processing and manipulation
- **Matplotlib, Seaborn** – Data visualization
- **Scikit-learn** – Model building, cross-validation, and evaluation
- **Pickle** – Model serialization for deployment

---
## Workflow
1. **Data Loading & Cleaning**
   - Handled missing values
   - Corrected data types
2. **Exploratory Data Analysis**
   - Visualized distributions, outliers, and relationships
3. **Feature Engineering**
   - Encoded categorical features
   - Created BMI feature
   - Scaled continuous variables when needed
4. **Multicollinearity Check**
   - Correlation heatmap & VIF calculation
   - Removed redundant features if necessary
5. **Model Training**
   - Linear Regression
   - Random Forest Regressor
   - Gradient Boosting Regressor
6. **Model Evaluation**
   - R² Score
   - Mean Squared Error (MSE)
   - Mean Absolute Error (MAE)
7. **Cross-Validation**
   - 5-fold cross-validation to ensure generalization
8. **Model Selection**
   - Chose the best-performing model based on evaluation metrics

---

## Exploratory Data Analysis (EDA)
Key findings from the EDA:
- **Gender Distribution**: Males and females are well represented in the dataset.
- **BMI Analysis**: On average, **males have a higher BMI than females**.
- **Feature Correlation**:
  - Height, weight, and BMI are **strongly correlated**.
  - This indicates **strong multicollinearity**, which can negatively affect certain regression models.
- **Target Variable (Calories)**:
  - Positively correlated with duration, heart rate, and body temperature.
  - Highly influenced by physical characteristics such as weight and height.

**Action Taken**:
- Checked **Variance Inflation Factor (VIF)** to confirm multicollinearity.
- Considered feature selection and dimensionality reduction to mitigate its effects.

---



## 📈 Model Performance (Example)
| Model                   |  R² Score |   MSE    |   MAE   |
|-------------------------|-----------|----------|---------|
| Lasso Regression        | 0.9638    | 141.0607 | 8.7620  |
| DecisionTreeRegressor   | 0.9916    |  32.7414 | 3.7911  |
| Gradient Boosting       | 0.9947    |  20.3192 | 3.2577  |
| Random Forest Regressor | 0.9964    |  13.7922 | 2.4981  |
| Extra Trees Regressor   | 0.9967    |  12.8084 | 2.4197  |
| XGB Regressor           | 0.9968    |  12.2951 | 2.3980  |

---

## 📜 Results & Insights
- **Strong Multicollinearity**: Strong multicollinearity between the features of the dataset.
- **Best model**:  XGB Regressor achieved the highest R² score with the lowest errors.

---

## 💡 Future Improvements
- Incorporate more activity-specific features (e.g., activity type, intensity level).
- Use deep learning for improved predictions on larger datasets.
- Deploy as an API for integration with fitness applications.
