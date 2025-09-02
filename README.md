# ⚡ Energy Consumption Prediction with Random Forest

This project applies a **Random Forest Regressor** to predict building energy consumption based on features such as temperature, humidity, occupancy, renewable energy usage, HVAC operation, lighting, weekdays, and holidays.  

The goal is to analyze how different factors affect energy usage and to build a machine learning model capable of estimating consumption with good accuracy.  

---

## 🚀 Project Workflow
1. **Data loading**: Dataset from Kaggle 👉 [Energy Consumption Prediction](https://www.kaggle.com/datasets/mrsimple07/energy-consumption-prediction)  
2. **Preprocessing**: Cleaning and preparing variables (temperature, occupancy, HVAC, lighting, etc.).  
3. **Model training**: Using `RandomForestRegressor` from `scikit-learn`.  
4. **Evaluation**: Metrics such as RMSE, MAE, and R² are computed.  
5. **Visualization**: Scatter plots and error distribution to understand model performance.  

---

## 📊 Model Evaluation
- **MSE (Mean Squared Error)**: Measures the squared error average.  
- **RMSE (Root Mean Squared Error)**: Error in the same unit as consumption.  
- **MAE (Mean Absolute Error)**: Average absolute error.  
- **R² Score**: Proportion of variance explained by the model.  

