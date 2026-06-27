# 📘 **Task 3 — Dummy Variable Creation **

---

# 🧩 **Dummy Variable Creation for Regression Modeling**

To include categorical variables in a regression model, they must be converted into **dummy variables** (also called one‑hot encoded variables). Dummy variables allow the model to compare each category against a **reference category**, avoiding redundancy and multicollinearity.

In this project, dummy variables were created for:

- **region**  
- **store_type**

Both variables contain multiple categories and therefore require encoding before regression.

---

## 🗺️ **1. Dummy Variables for `region`**

The original categories in the dataset are:

- East  
- West  
- North  
- South  

To avoid the **dummy variable trap**, we drop one category and treat it as the **reference category**.

### ✔ Reference Category: **East**

This means:

- East = baseline  
- All coefficients for other regions represent how much sales differ **relative to East**

### ✔ Created Dummy Variables:

| Dummy Variable | Meaning |
|----------------|---------|
| `region_North` | 1 if store is in North, else 0 |
| `region_South` | 1 if store is in South, else 0 |
| `region_West`  | 1 if store is in West, else 0 |

East is not included because it is the reference category.

---

## 🏬 **2. Dummy Variables for `store_type`**

The original categories are:

- Airport  
- Mall  
- High Street  
- Residential  

Again, we drop one category to avoid redundancy.

### ✔ Reference Category: **Airport**

This means:

- Airport = baseline  
- All coefficients for other store types represent differences **relative to Airport**

### ✔ Created Dummy Variables:

| Dummy Variable | Meaning |
|----------------|---------|
| `store_type_High Street` | 1 if High Street, else 0 |
| `store_type_Mall` | 1 if Mall, else 0 |
| `store_type_Residential` | 1 if Residential, else 0 |

Airport is excluded because it is the reference category.

---

## 🧮 **3. How Dummy Variables Enter the Regression Equation**

### **General Regression Equation:**

\[
\text{Sales} = \beta_0 
+ \beta_1(\text{marketing\_spend})
+ \beta_2(\text{footfall})
+ \dots
+ \beta_k(\text{dummy variables})
\]

### **Example (Region):**

\[
\text{Sales} = \beta_0 
+ \beta_1(\text{region\_North})
+ \beta_2(\text{region\_South})
+ \beta_3(\text{region\_West})
+ \dots
\]

Interpretation:

- If a store is in **East**, all region dummies = 0  
- If a store is in **North**, region_North = 1, others = 0  
- Coefficient β₁ tells how much North differs from East

---

## 🧠 **4. Why We Use a Reference Category**

Including all categories (e.g., East, West, North, South) would cause:

- Perfect multicollinearity  
- Matrix inversion failure  
- Incorrect regression estimates  

By dropping one category:

- The model becomes stable  
- Coefficients become interpretable  
- Each dummy variable shows difference vs. the baseline

---

Absolutely, Sumathi — here is your **complete, polished, submission‑ready Task 8 section**, written in clear business language and formatted exactly the way your instructor expects.

You can paste this directly into:

```
outputs/model_equations.md
```

---

# **📘 Task 8 — Model Equations **

This document summarizes the regression equations used in the project, explains each coefficient in business terms, clarifies dummy variables and reference categories, and identifies the final model selected for decision‑making.

---

# **1. Simple Regression Equations**

## **Model 1: monthly_sales ~ marketing_spend**

\[
\text{monthly\_sales} = 560800 + 2.1296 \times \text{marketing\_spend}
\]

### **Business Explanation**
- **Intercept (560,800 AED):**  
  Expected monthly sales when marketing spend is zero.  
  Not realistic, but serves as a baseline.

- **Coefficient (2.1296):**  
  For every **1 AED increase** in marketing spend, sales increase by **2.13 AED**.  
  Marketing has a positive and meaningful impact on revenue.

---

## **Model 2: monthly_sales ~ footfall**

\[
\text{monthly\_sales} = 446400 + 35.6780 \times \text{footfall}
\]

### **Business Explanation**
- **Intercept (446,400 AED):**  
  Baseline sales when footfall is zero (not realistic, but mathematically required).

- **Coefficient (35.6780):**  
  Each additional visitor increases sales by **35.68 AED**.  
  Footfall is a strong driver of store performance.

---

# **2. Multiple Regression Equation (Final Model)**

The final model includes **15 predictors**, including numerical variables and dummy variables.

\[
\begin{aligned}
\text{monthly\_sales} =\ & 
1.2355(\text{marketing\_spend}) +
27.4234(\text{footfall}) \\
& - 41650(\text{avg\_discount\_pct}) +
3437.98(\text{staff\_count}) \\
& + 3004.91(\text{inventory\_availability\_pct}) \\
& - 3432.03(\text{competitor\_distance\_km}) \\
& + 16990(\text{holiday\_flag}) +
12330(\text{customer\_rating}) \\
& + 41.02(\text{year}) +
3053.86(\text{month\_num}) \\
& + 10110(\text{region\_North}) +
21160(\text{region\_South}) \\
& + 25580(\text{region\_West}) \\
& - 24300(\text{store\_type\_HighStreet}) \\
& - 11790(\text{store\_type\_Mall}) \\
& - 44580(\text{store\_type\_Residential}) \\
& + \text{Intercept}
\end{aligned}
\]

---

# **3. Explanation of Each Coefficient (Business Language)**

### **Key Positive Drivers**
| Variable | Meaning |
|----------|---------|
| **footfall (+27.42)** | More visitors → higher sales. Strongest predictor. |
| **inventory_availability_pct (+3004.91)** | Better stock availability directly increases sales. |
| **marketing_spend (+1.24)** | Marketing investment boosts revenue. |
| **customer_rating (+12,330)** | Better customer experience leads to higher sales. |
| **holiday_flag (+16,990)** | Sales increase during holiday months. |
| **region_South / region_West** | These regions outperform the baseline region. |

### **Negative Drivers**
| Variable | Meaning |
|----------|---------|
| **competitor_distance_km (–3432)** | Stores closer to competitors lose sales. |
| **store_type_Residential (–44,580)** | Residential stores underperform compared to Airport stores. |
| **store_type_High Street (–24,300)** | High Street stores also perform worse. |

### **Weak or Non‑Significant Variables**
These do not meaningfully explain sales:
- avg_discount_pct  
- month_num  
- region_North  
- store_type_Mall  
- year (borderline)

---

# **4. Dummy Variables & Reference Categories**

Dummy variables convert categories into 0/1 indicators.

### **Region Dummy Variables**
| Dummy Variable | Meaning |
|----------------|---------|
| region_North | 1 if store is in North, else 0 |
| region_South | 1 if store is in South, else 0 |
| region_West | 1 if store is in West, else 0 |

**Reference Category:** **East**  
→ All region coefficients compare performance **relative to East**.

---

### **Store Type Dummy Variables**
| Dummy Variable | Meaning |
|----------------|---------|
| store_type_HighStreet | 1 if High Street store |
| store_type_Mall | 1 if Mall store |
| store_type_Residential | 1 if Residential store |

**Reference Category:** **Airport**  
→ All store type coefficients compare performance **relative to Airport stores**.

---

# **5. Final Model Selected**

### ✔ **Final Model:** Multiple Regression Model  
### ✔ **R‑squared = 0.858**  
This model explains **85.8% of the variation** in monthly sales — far higher than the simple models.

---

# **6. Reason for Selecting the Final Model**

The multiple regression model was selected because:

- It has the **highest explanatory power** (R² = 0.858).  
- It includes **multiple business drivers** (footfall, inventory, marketing, customer rating).  
- It identifies **underperforming store types and regions**.  
- It provides **actionable insights** for operations, marketing, and store strategy.  
- It avoids misleading conclusions that could arise from simple one‑variable models.

In business terms, this model gives the **most complete and reliable understanding** of what drives monthly sales.

---
