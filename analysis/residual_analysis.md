# **📘 Task 7 — Residual Analysis **

Residual analysis helps evaluate how well the final multiple regression model predicts monthly sales. Residuals are calculated as:

\[
\text{Residual} = \text{Actual Sales} - \text{Predicted Sales}
\]

A **positive residual** means the model **under‑predicted** sales.  
A **negative residual** means the model **over‑predicted** sales.

---

# **1. Predicted Sales & Residual Calculation (Code Used)**

```python
# Predicted sales from final model
df_numeric['predicted_sales'] = multi_model.predict(X_multi)

# Residuals
df_numeric['residual'] = df_numeric['monthly_sales'] - df_numeric['predicted_sales']

# Top 5 positive residuals (under-prediction)
top_positive = df_numeric.nlargest(5, 'residual')[['monthly_sales','predicted_sales','residual']]
print(top_positive)

# Top 5 negative residuals (over-prediction)
top_negative = df_numeric.nsmallest(5, 'residual')[['monthly_sales','predicted_sales','residual']]
print(top_negative)
```

---

# **2. Top 5 Positive Residuals (Model Under‑Predicted Sales)**

These are cases where **actual sales were much higher** than predicted.

| Index | Actual Sales | Predicted Sales | Residual |
|-------|--------------|-----------------|----------|
| 229 | 870,937.40 | 759,333.05 | **+111,604.35** |
| 111 | 713,611.16 | 614,519.27 | **+99,091.89** |
| 290 | 813,316.71 | 724,431.93 | **+88,884.78** |
| 201 | 787,715.51 | 700,152.66 | **+87,562.85** |
| 117 | 820,519.04 | 736,664.43 | **+83,854.61** |

### **Business Interpretation**
These stores performed **far better** than the model expected.

Possible reasons:
- Local promotions not captured in the dataset  
- Exceptional store management  
- High tourist traffic  
- Seasonal spikes  
- Competitor closures  

These stores may represent **high‑potential locations** worth studying.

---

# **3. Top 5 Negative Residuals (Model Over‑Predicted Sales)**

These are cases where **actual sales were much lower** than predicted.

| Index | Actual Sales | Predicted Sales | Residual |
|-------|--------------|-----------------|----------|
| 89 | 627,171.90 | 764,503.11 | **–137,331.21** |
| 66 | 685,379.08 | 808,772.02 | **–123,392.94** |
| 25 | 800,451.94 | 913,542.14 | **–113,090.20** |
| 44 | 595,467.60 | 707,323.36 | **–111,855.76** |
| 236 | 721,079.35 | 802,866.47 | **–81,787.12** |

### **Business Interpretation**
These stores performed **worse** than the model predicted.

Possible reasons:
- Poor staff performance  
- Stock shortages  
- Strong nearby competitors  
- Low customer satisfaction  
- Operational issues (layout, staffing, maintenance)  

These stores may require **investigation or corrective action**.

---

# **4. Under‑Prediction vs Over‑Prediction Patterns**

### **Under‑Prediction (Positive Residuals)**  
The model tends to under‑predict for:
- High‑performing stores  
- Stores with high footfall  
- Stores with strong customer ratings  
- Stores in strong regions (South, West)

This suggests the model may not fully capture:
- Local events  
- Exceptional store management  
- Seasonal demand spikes  

---

### **Over‑Prediction (Negative Residuals)**  
The model tends to over‑predict for:
- Residential store types  
- Stores close to competitors  
- Stores with low inventory availability  
- Stores with low customer ratings  

This indicates:
- These stores consistently underperform  
- The model expects them to do better than they actually do  

---

# **5. Business Meaning of Residual Patterns**

### ✔ High positive residuals  
→ Stores are **outperforming expectations**  
→ Opportunity to **learn best practices** from these stores  

### ✔ High negative residuals  
→ Stores are **underperforming expectations**  
→ Opportunity to **investigate and fix issues**  

### ✔ Overall model behavior  
- Strong model (R² = 0.858)  
- Slight tendency to **under‑predict high performers**  
- Slight tendency to **over‑predict weak stores**  

This is typical in retail forecasting.

---
