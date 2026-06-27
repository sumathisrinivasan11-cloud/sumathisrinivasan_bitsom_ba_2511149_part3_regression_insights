# ⭐ **📘 Task 6 — Model Comparison **

---

# **📊 Model Comparison: Simple vs Multiple Regression**

This section compares the performance, usefulness, and limitations of the regression models built in Tasks 4 and 5.

---

# **1. Model Names & Variables Used**

| Model Name | Dependent Variable | Independent Variables |
|------------|-------------------|------------------------|
| **Simple Regression 1** | monthly_sales | marketing_spend |
| **Simple Regression 2** | monthly_sales | footfall |
| **Multiple Regression** | monthly_sales | marketing_spend, footfall, avg_discount_pct, staff_count, inventory_availability_pct, competitor_distance_km, holiday_flag, customer_rating, year, month_num, region dummies, store_type dummies |

---

# **2. R‑Squared Comparison (Explanatory Power)**

| Model | R‑squared | Interpretation |
|--------|-----------|----------------|
| **Simple Regression 1** | 0.167 | Marketing spend explains **16.7%** of sales variation. |
| **Simple Regression 2** | 0.736 | Footfall explains **73.6%** of sales variation. |
| **Multiple Regression** | 0.858 | All predictors together explain **85.8%** of sales variation. |

### ✔ The multiple regression model has the **highest explanatory power**.  
### ✔ Footfall alone explains far more than marketing spend.

---

# **3. Significant Variables (Based on p‑values)**

### **Simple Regression 1**
- marketing_spend → **Significant (p = 0.000)**

### **Simple Regression 2**
- footfall → **Highly significant (p = 0.000)**

### **Multiple Regression — Significant Predictors**
| Variable | Significance | Meaning |
|----------|--------------|---------|
| footfall | ✔ | Strongest driver of sales |
| inventory_availability_pct | ✔ | Stock availability boosts sales |
| marketing_spend | ✔ | Marketing increases sales |
| competitor_distance_km | ✔ | Closer competitors reduce sales |
| holiday_flag | ✔ | Holidays increase sales |
| customer_rating | ✔ | Better experience → higher sales |
| region_South, region_West | ✔ | These regions outperform East |
| store_type_High Street, Residential | ✔ | These store types underperform |

### **Statistically Weak Variables (p > 0.05)**
- avg_discount_pct  
- month_num  
- region_North  
- store_type_Mall  
- year (borderline)

These variables do **not** meaningfully explain sales.

---

# **4. Business Usefulness of Each Model**

### **Simple Regression 1 (Marketing Spend)**
- Useful for understanding **ROI of marketing**  
- Weak explanatory power (16.7%)  
- Not suitable for forecasting

### **Simple Regression 2 (Footfall)**
- Strong predictor of sales  
- Good for **store operations and staffing decisions**  
- Still too simple for full forecasting

### **Multiple Regression**
- Best model for **decision‑making**  
- Explains 85.8% of sales variation  
- Identifies **key drivers**: footfall, inventory, marketing, customer rating  
- Helps with **budgeting, staffing, promotions, and store strategy**

---

# **5. Limitations of the Models**

| Limitation | Explanation |
|------------|-------------|
| Missing external factors | Weather, competitor promotions, macroeconomic trends not included |
| Multicollinearity risk | High condition number (9.08e+05) suggests correlated predictors |
| Linear assumption | Models assume linear relationships, which may not always hold |
| Dummy variable interpretation | Some categories are not significant |
| Data quality | Outliers or missing values may affect results |

---
