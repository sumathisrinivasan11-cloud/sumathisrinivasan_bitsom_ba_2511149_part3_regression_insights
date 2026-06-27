# **📘 Task 9 — Final Recommendation **

This recommendation summarizes the key findings from the regression analysis and provides actionable guidance for leadership based on statistical evidence and business interpretation.

---

# **1. Factors Most Strongly Associated with Monthly Sales**

Based on the multiple regression model (R² = 0.858), the following variables show the **strongest and most reliable association** with monthly sales:

### **Top Positive Drivers**
- **Footfall (+27.42 AED per visitor)**  
  The strongest predictor. More visitors consistently lead to higher sales.

- **Inventory Availability % (+3,004.91 AED per 1% increase)**  
  Stores with better stock availability generate significantly higher revenue.

- **Marketing Spend (+1.24 AED per 1 AED spent)**  
  Marketing continues to have a positive and measurable impact.

- **Customer Rating (+12,330 AED per rating point)**  
  Higher customer satisfaction strongly boosts sales.

- **Holiday Months (+16,990 AED)**  
  Seasonal demand spikes drive higher revenue.

### **Location & Store Type Effects**
- **South and West regions outperform East**  
- **Residential and High Street stores underperform compared to Airport stores**

These patterns are consistent and statistically significant.

---

# **2. Variables Leadership Should Focus On**

### **Operational Drivers**
- **Footfall**  
  Improve store visibility, signage, and local marketing to increase visitor traffic.

- **Inventory Availability**  
  Prioritize supply chain reliability, stock planning, and replenishment processes.

### **Customer Experience**
- **Customer Rating**  
  Invest in staff training, service quality, and store cleanliness.

### **Marketing Efficiency**
- **Marketing Spend**  
  Continue investing, but optimize campaigns to maximize ROI.

### **Location Strategy**
- **Region and Store Type Performance**  
  - Expand in **South and West** regions  
  - Reassess strategy for **Residential** and **High Street** stores  

---

# **3. Variables That Should NOT Be Over‑Interpreted**

These variables have **weak or non‑significant p‑values** and should not drive major decisions:

- **avg_discount_pct**  
- **month_num**  
- **region_North**  
- **store_type_Mall**  
- **year** (borderline)

These variables do not reliably explain sales variation in this dataset.

---

# **4. Recommended Business Actions**

### **A. Improve Footfall**
- Local advertising  
- Partnerships with nearby businesses  
- Events and in‑store promotions  

### **B. Strengthen Inventory Management**
- Reduce stockouts  
- Improve forecasting  
- Prioritize high‑demand SKUs  

### **C. Enhance Customer Experience**
- Staff training  
- Faster checkout  
- Better store layout  
- Customer feedback programs  

### **D. Optimize Marketing Spend**
- Focus on campaigns that drive measurable footfall  
- Use data to target high‑performing regions  

### **E. Reassess Underperforming Store Types**
- Residential stores show the largest negative impact  
- Consider operational changes, repositioning, or consolidation  

---

# **5. Risks and Limitations Leadership Should Consider**

### **A. Regression Shows Association, Not Causation**
- Just because footfall is associated with higher sales does **not** prove footfall *causes* sales.  
- Other unmeasured factors (weather, competitor promotions, local events) may influence results.

### **B. Missing External Variables**
- Economic conditions  
- Competitor pricing  
- Tourism patterns  
- Local demographics  

These were not included in the dataset.

### **C. Multicollinearity Risk**
- High condition number (9.08e+05) suggests some predictors may be correlated.  
- Coefficients may shift if new variables are added.

### **D. Model Assumes Linear Relationships**
- Real‑world retail behavior may be nonlinear (e.g., diminishing returns on marketing).

### **E. Data Quality**
- Outliers or missing values may affect predictions.

---

# **6. Final Model Selected**

### **Selected Model:**  
✔ **Multiple Regression Model (R² = 0.858)**

### **Reason for Selection**
- Highest explanatory power  
- Includes multiple business drivers  
- Identifies both strong and weak store types  
- Provides actionable insights for operations, marketing, and strategy  
- More reliable than simple one‑variable models  

This model gives leadership the **most complete and accurate understanding** of what drives monthly sales.

---
