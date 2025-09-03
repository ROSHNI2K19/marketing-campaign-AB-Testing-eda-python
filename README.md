# 📊 Marketing Campaign Performance Analysis  

## 🏢 Business Problem  
A retail company was investing in both **Facebook Ads** and **Google AdWords** campaigns but struggled to determine:  
- Which platform provides **higher conversion efficiency**?  
- How do **cost-per-conversion trends** vary across months?  
- Where should marketing teams **allocate budget** for maximum ROI?  

---

## 🎯 Objective  
To compare Facebook and AdWords campaign performance using historical campaign data, focusing on **conversion efficiency, cost per conversion (CPC), and trend analysis**.  

---

## 🔍 Approach  
1. **Data Preparation**  
   - Cleaned and formatted campaign data (clicks, conversions, costs, CTR, CPC).  
   - Converted dates for time-series analysis.  

2. **Exploratory Data Analysis (EDA)**  
   - Compared distribution of clicks and conversions across platforms.  
   - Categorized conversions into frequency bins (low, medium, high).  
   - Calculated correlations between clicks and conversions.  

3. **Cost & ROI Evaluation**  
   - Analyzed monthly CPC trends.  
   - Identified seasonal spikes in conversion costs.  

---

## 📈 Key Findings  
- **Conversion Efficiency**  
  - Facebook Ads showed a **strong correlation (~0.87)** between clicks and conversions, meaning clicks effectively translated into sales.  
  - AdWords had only a **moderate correlation**, suggesting weaker efficiency in converting clicks to sales.  

- **Conversion Categories**  
  - Facebook recorded **more high-conversion days** (10–15+ conversions).  
  - AdWords conversions were mostly **under 10 per day**, highlighting a lower volume impact.  

- **Cost per Conversion (CPC)**  
  - Facebook CPC was generally **lower than AdWords**, making it more cost-effective.  
  - Seasonal spikes were observed in **May and November**, indicating periods where Facebook conversions became more expensive.  

---

## 💡 Business Impact  
✔️ Facebook Ads emerged as the **primary channel for better ROI**.  
✔️ Google AdWords may be retained for **specific targeted or seasonal campaigns**.  
✔️ Reallocating a larger share of the marketing budget toward Facebook could **optimize ad spend**.  

---

## 🛠️ Tools & Technologies  
- **Python**: Pandas, NumPy, Seaborn, Matplotlib  
- **Scipy**: Hypothesis testing  
- **Jupyter Notebook**: Analysis & storytelling  


