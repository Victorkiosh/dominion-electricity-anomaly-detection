# 🔎 Anomaly Detection in Dominion Virginia Electricity Demand

## 📌 Project Overview
This project analyzes hourly electricity demand for **Dominion Virginia Power (2005–2018)** to uncover **unusual demand events** (anomalies).  
By decomposing the time series into **trend, seasonality, and residuals**, and applying statistical anomaly detection, we identified **extreme demand surges and drops** that highlight stress points in the power grid.

---

## 🗂️ Dataset
- **Source:** [Kaggle – Hourly Energy Consumption](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption)  
- **Period Covered:** 2005 – 2018  
- **Granularity:** Hourly demand values (MW)  
- **Region Focused:** Dominion Virginia Power (DOM)

---

## 🔬 Methodology
1. **Exploratory Data Analysis (EDA)**  
   - Identified seasonal and holiday patterns  
   - Compared weekday vs weekend usage  
   - Examined yearly demand trends  

2. **Time Series Decomposition**  
   - Weekly cycle: Weak weekday/weekend effect  
   - Yearly cycle: Strong summer/winter peaks, spring/fall troughs  

3. **Residual Extraction**  
   - Isolated irregular demand after removing trend & seasonality  

4. **Anomaly Detection**  
   - Applied statistical thresholding (z-score method)  
   - Flagged extreme positive (surges) and negative (drops) events  

5. **Visualization & Insights**  
   - Zoomed into key anomalies (2009 demand drop, 2015 surge)  
   - Counted anomalies per year to assess grid stress trends  

---

## 📊 Key Findings
- **Yearly seasonality dominates:** clear peaks in summer (cooling) and winter (heating).  
- **2009 anomaly:** sudden, sharp drop — likely outage or extreme weather.  
- **2015 anomaly:** extreme surge in demand — linked to winter cold snap.  
- **Rising anomaly counts post-2014**, peaking in 2017 → suggests increasing grid stress.  

---

## 📊 Visuals

- **Normal Demand Patterns**  
  ![Normal Demand Patterns](visuals/overall.png)

- **Example Anomaly – 2009 Demand Drop**  
  ![Normal Demand Patterns](visuals/2009.png)

- **Example Anomaly – 2015 Demand Surge**  
 ![Normal Demand Patterns](visuals/2015.png)

- **Yearly Anomaly Counts**  
  ![Normal Demand Patterns](visuals/yearly_count.png)
 

---

## 🎤 Presentation
A non-technical **PowerPoint presentation** summarizing the project is included in the `presentation/` folder.  
It explains findings for decision-makers in simple, clear terms.

---

## ⚙️ Tools & Libraries
- **Python**: pandas, numpy, matplotlib, seaborn, statsmodels, scikit-learn  
- **Jupyter Notebook** for analysis  
- **PowerPoint** for final presentation  

---

## 📌 Takeaways
- Electricity demand is highly seasonal but anomalies reveal **hidden stress points**.  
- Monitoring these anomalies can support **better grid planning** and **resilience strategies**.  
- The approach can be adapted for **other utilities and regions**.

  ---

## Author
Victor Kioko Mutua | kiokovictor78@gmail.com | ![LinkedIn](www.linkedin.com/in/mutuavictor)

