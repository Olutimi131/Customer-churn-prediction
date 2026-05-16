 HOUSE PRICE PREDICTION USING XGBoost

This project uses a Machine Learning regression model to predict housing prices based on various city and demographic features.

PERFORMANCE  RESULTS
I evaluated the model using R-Squared($R^2$) and Mean Absolute Error(MAE)

|Dataset  | R-Squared | Mean Absolute Error |

| **Training Data** | 0.999 | 0.006|
| **Testing Data** | **0.847** | **2.254** |

TECH STACK
**Language:** Python 3.14
**Environment:** Managed with 'uv'
**Libraries:** XGBoost, pandas, Sckit-learn, Matplotlib

FEATURES
**Data Cleaning:** Handled missing values('NaN') in the dataset
**Feature Engineering:** Renamed and scaled the target variables to actual USD values.
**Model:** Utilized 'XGBRegressor' for high-performance gradient boosting.