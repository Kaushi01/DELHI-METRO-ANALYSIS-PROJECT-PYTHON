# 🚇 Delhi Metro Ridership Analysis — Python EDA Project

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-lightblue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project performs an in-depth **Exploratory Data Analysis (EDA)** on Delhi Metro ridership data spanning **3 years (2022–2024)**. The goal is to uncover operational patterns, identify peak stations, analyze fare structures, and generate actionable insights for metro management and urban planning.

---

## 📊 Dataset Summary

| Feature | Details |
|---|---|
| Total Records | 1,50,000+ trip records |
| Time Period | January 2022 – December 2024 |
| Total Passengers Analyzed | 2.97 Million+ |
| Total Fare Revenue Analyzed | ₹1.57 Crore+ |
| Unique Stations | 663 |
| Features | 10 columns |

### Columns:
`TripID`, `Date`, `From_Station`, `To_Station`, `Distance_km`, `Fare`, `Cost_per_passenger`, `Passengers`, `Ticket_Type`, `Remarks`

---

## 🎯 Key Objectives

- Identify the **busiest metro stations** by trip count
- Analyze **peak vs off-peak** travel patterns
- Understand **ticket type distribution** across passengers
- Examine **fare and distance** relationships
- Detect and handle **missing/null values** in the dataset
- Visualize **seasonal and time-based trends** in ridership

---

## 🔍 Key Findings

- 🏆 **Rajiv Chowk** is the busiest station with **15,593+ trips** — highest in the network
- 🥈 **Noida City Centre** ranks 2nd with **12,049+ trips**
- 🎫 **Tourist Card** is the most popular ticket type, accounting for **39.5%** of all trips
- 📅 Data covers **5 travel categories**: Peak, Off-Peak, Weekend, Festival, Maintenance
- 💰 Average fare per trip: **₹105.12**
- 📏 Average trip distance: **5.49 km**
- ⚠️ Identified and documented **1,500 missing values (1%)** in Passengers & Ticket_Type columns
- 📊 Off-peak hours account for the **largest share of trips (24,859 trips)**

---

## 🛠️ Tools & Technologies

- **Python 3.x**
- **Pandas** — Data loading, cleaning, manipulation
- **NumPy** — Numerical operations
- **Matplotlib** — Static visualizations
- **Seaborn** — Statistical plots and heatmaps
- **Jupyter Notebook** — Interactive analysis environment

---

## 📁 Project Structure

```
DELHI-METRO-ANALYSIS-PROJECT-PYTHON/
│
├── delhi_metro_project.ipynb       # Main EDA notebook
├── delhi_metro_updated.csv         # Raw dataset
├── delhi_metro_cleaned_Dataset.csv # Cleaned dataset
└── README.md                       # Project documentation
```

---

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone https://github.com/Kaushi01/DELHI-METRO-ANALYSIS-PROJECT-PYTHON.git
cd DELHI-METRO-ANALYSIS-PROJECT-PYTHON
```

2. **Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. **Launch Jupyter Notebook**
```bash
jupyter notebook delhi_metro_project.ipynb
```

---

## 📈 Sample Visualizations

The notebook includes:
- 📊 Bar charts of top 10 busiest stations
- 🥧 Pie chart of ticket type distribution
- 📉 Line graph of monthly ridership trends (2022–2024)
- 🔥 Heatmap of travel patterns by day and time
- 📦 Box plots of fare distribution by ticket type

---

## 💡 Business Insights & Recommendations

1. **Rajiv Chowk and Noida City Centre** need increased frequency during peak hours to handle demand
2. **Tourist Card promotion** can be leveraged — it's already the most preferred ticket type
3. **Off-peak discounts** can be introduced to distribute passenger load more evenly
4. **Festival periods** show ridership spikes — additional coaches should be deployed proactively
5. **Data quality improvement** needed — 1% missing passenger data should be captured at entry gates

---

## 👩‍💻 Author

**Kaushiki Sharma**
- 📧 kaushikisharma.999@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/kaushiki-sharma-)
- 🐙 [GitHub](https://github.com/Kaushi01)

---

## ⭐ If you found this project helpful, please give it a star!
