# 📊 Gold Price Prediction using Random Forest Regressor 🪙🌟

## 📌 Project Overview

This project demonstrates how to build a **machine learning model** that predicts gold prices using financial indicators such as **SPX, USO, SLV, and EUR/USD**. The model leverages the **Random Forest Regressor** for accurate predictions. 🚀

The dataset consists of **2290 entries** with no missing values. Through **exploratory data analysis (EDA)**, correlations, and distribution visualizations, we uncover insights into how these financial factors influence gold prices.

---

## 🛠️ Tech Stack

* **Python** 🐍
* **NumPy & Pandas** 📑 (data handling)
* **Matplotlib & Seaborn** 📈 (data visualization)
* **Scikit-Learn** 🤖 (machine learning)

---

## 📂 Dataset Details

* **Columns:** `Date`, `SPX`, `GLD`, `USO`, `SLV`, `EUR/USD`
* **Target Variable:** `GLD` (Gold Price)
* **Shape:** (2290, 6)

✅ No missing values were found in the dataset.

---

## 🔎 Exploratory Data Analysis (EDA)

* Correlation heatmap shows strong positive correlation between **GLD** and **SLV** (0.86).
* Distribution plots reveal the spread of gold prices.
* Feature-target relationships explored via visualization.

📊 Example:

* `SPX` ↔ weak correlation (0.04)
* `SLV` ↔ strong correlation (0.86)

---

## ⚙️ Model Training

* Model used: **Random Forest Regressor 🌲**
* **Train-Test Split:** 80% training, 20% testing
* **Features (X):** SPX, USO, SLV, EUR/USD
* **Target (Y):** GLD

```python
regressor = RandomForestRegressor()
regressor.fit(X_train, Y_train)
```

---

## 📈 Model Evaluation

* **Training R² Score:** 0.998 ✅ (excellent fit)
* **Testing R² Score:** 0.988 ✅ (high generalization)

The model demonstrates excellent performance with minimal overfitting.

---

## 🎨 Visualization

* Plotted **Actual vs Predicted Gold Prices** 📉
* Blue Line 🔵 → Actual Values
* Green Line 🟢 → Predicted Values

This helps to visually validate the accuracy of predictions.

---

## 🚀 Results

* The Random Forest model provides **highly accurate predictions** of gold prices.
* Strong correlation with silver prices suggests dependency between precious metals.
* Model can be further tuned with **hyperparameter optimization** for even better results.

---

## 🏆 Key Takeaways

1. **Random Forest Regressor** is highly effective for financial prediction tasks. 🌲
2. **SLV (Silver Price)** is the strongest predictor of gold price.
3. Visualization confirms close alignment between **actual vs predicted values**. ✅

---

## 📌 Future Improvements

* Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
* Try other models (XGBoost, LSTM for time-series)
* Incorporate more financial indicators for robustness

---

## 👨‍💻 Author

Created with ❤️ and Python 🐍 to explore **financial data science** and **machine learning applications** in commodity price prediction.

✨ Predicting the future of gold, one dataset at a time! ✨
