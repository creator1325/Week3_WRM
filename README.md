# Week3_WRM

# 💧 Global Water Consumption Analysis (WRM Project)

## 🎯 Objective
Analyze global water consumption patterns and apply Machine Learning to **predict and forecast Total Water Consumption** using sectoral usage, rainfall, and groundwater depletion data.


## 📂 Dataset
**File:** cleaned_global_water_consumption.csv 
**Columns include:**
- Year  
- Agricultural Water Use (%)  
- Industrial Water Use (%)  
- Household Water Use (%)  
- Rainfall Impact (Annual Precipitation in mm)  
- Groundwater Depletion Rate (%)  
- **Target:** Total Water Consumption (Billion Cubic Meters)  



## 🛠 Tools & Libraries
- Python (Google Colab / Jupyter)  
- pandas, numpy  
- matplotlib, seaborn  
- scikit-learn (Linear Regression, Random Forest Regressor)  



## 📖 Workflow & Progress
1. **Data Cleaning & EDA (30%)**  
   - Loaded dataset  
   - Checked missing/duplicate values, outliers  
   - Plotted correlation heatmap, histograms, boxplots  

2. **Linear Regression (20%)**  
   - Trained Linear Regression model  
   - Evaluated with R², MAE, RMSE  
   - Plotted Actual vs Predicted consumption  

3. **Random Forest Regressor (30%)**  
   - Trained Random Forest model  
   - Compared results with Linear Regression  
   - Visualized Feature Importance  

4. **Forecasting & Final Insights (20%)**  
   - Forecasted water consumption up to 2035  
   - Plotted Historical vs Forecasted trends  
   - Exported predictions to `forecast_results.csv`  

---

## 📊 Deliverables
- Graphs: Correlation heatmap, feature distributions, Actual vs Predicted, Feature Importance, Historical vs Forecasted.  
- ML Results: Linear Regression vs Random Forest performance.  
- Forecast: Future predictions saved in `forecast_results.csv`.  
- Final Report: Insights and recommendations for water resource management.  



## 🚀 How to Run (Colab)
1. Open Google Colab.  
2. Upload cleaned_global_water_consumption.csv.  
3. Run all cells **from top to bottom** in order.  
4. Outputs generated:  
   - Graphs (inline in notebook)  
   - Model metrics (printed)  
   - forecast_results.csv (downloadable)  



## 📌 Key Insights
- Agriculture is the largest global consumer of water.  
- Linear Regression fails to capture non-linear relationships (low R²).  
- Random Forest significantly improves accuracy and reveals key drivers.  
- Rainfall and groundwater depletion strongly impact total consumption.  
- Forecast suggests rising global water demand through 2035.  
