# Explainable AI for Wind Turbine Damage Prediction

## 📌 Project Overview
This project develops a machine learning framework to predict and interpret structural damage in offshore wind turbines using operational and environmental data.

The objective is to improve damage prediction accuracy while ensuring model interpretability and alignment with physical principles.

---

## 📊 Data
The model is trained on real-world wind turbine data, including:

- SCADA data (operational parameters)
- Meteorological data (wind, wave, environmental conditions)
- Structural health monitoring data

Data was preprocessed and normalized for model training and evaluation.

---

## ⚙️ Methodology

### 1. Damage Prediction Model
- Used a **Random Forest regression model** to predict **Damage Equivalent Load (DEL)**
- Model applied on normalized SCADA and environmental data
- Achieved strong predictive performance (**R² ≈ 0.90 on test data**)

### 2. Prediction Analysis
- Generated predictions for multiple turbines
- Compared turbine behavior using time-series and cumulative damage analysis
- Identified differences in fatigue accumulation across assets

### 3. Explainability (SHAP)
- Applied **SHAP (Shapley values)** for model interpretability
- Computed feature importance using mean absolute SHAP values
- Visualized global feature impact using summary plots
- Identified key drivers influencing damage predictions

---

## 📈 Results & Insights

- The model accurately predicts turbine structural damage (DEL)  
- SHAP analysis revealed key environmental and operational drivers  
- Predictions were consistent with engineering domain knowledge  
- The approach enables better understanding of fatigue behavior across turbines  

---

## 🧠 Key Takeaways

- Machine learning can effectively model complex structural behavior  
- Explainability techniques are critical for trust in engineering applications  
- Data-driven insights can support predictive maintenance strategies  

---

## 🛠️ Tech Stack

- Python  
- scikit-learn  
- SHAP  
- pandas, numpy  
- matplotlib  

---

## 📂 Repository Structure
