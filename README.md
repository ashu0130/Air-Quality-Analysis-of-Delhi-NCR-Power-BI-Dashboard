# 🌍 Delhi NCR Air Quality Analysis – Power BI Dashboard

## 📌 Project Overview
This project analyzes the Air Quality Index (AQI) of Delhi NCR using Power BI. The dashboard helps identify pollution trends, compare AQI across cities and stations, and analyze the impact of pollutants and environmental factors.

---

## 🎯 Objectives
- Analyze AQI trends over time  
- Compare AQI across cities and monitoring stations  
- Study pollutant contribution (PM2.5, PM10, NO2, SO2, CO, O3)  
- Build an interactive dashboard using Power BI and DAX  

---

## 📂 Dataset Information
- Source: Kaggle  
- Records: 201,664  
- Region: Delhi NCR  
- Key columns: AQI, PM2.5, PM10, NO2, SO2, CO, O3, temperature, humidity, wind_speed, city, station, date, season  

---

## 🏗 Data Modeling
Star schema approach was used:
- Fact Table: AQI data with pollutants and environmental factors  
- Dimension Table: Date table for time-based analysis  
- Relationship: Date → AQI data (One-to-Many)

---

## 📐 DAX Measures
- Average AQI = AVERAGE(delhi_ncr_aqi[aqi])
- Average PM2.5 = AVERAGE(delhi_ncr_aqi[pm2.5])
- Max AQI = MAX(delhi_ncr_aqi[aqi])
- Month Sort = MONTH([date])
- Count of pm10 average per year = 
  AVERAGEX(
	KEEPFILTERS(VALUES('delhi_ncr_aqi'[year])),
	CALCULATE(COUNTA('delhi_ncr_aqi'[pm10])))
- Parameter field = {
    ("temperature", NAMEOF('delhi_ncr_aqi'[Temparature]), 0),
    ("humidity", NAMEOF('delhi_ncr_aqi'[humidity]), 1),
    ("wind_speed", NAMEOF('delhi_ncr_aqi'[wind_speed]), 2)}

## 📊 Dashboard Features
- KPI Cards (Avg, Max AQI)
- AQI trend line chart
- City and station comparison
- Pollutant analysis using scatter plot
- Interactive slicers (City, Year, Season)

## 🛠 Tools Used
- Power BI
- DAX
- Data Modeling
- Data Visualization

## 👨‍💻 Author
 Ashutosh Singh
 Aspiring Data Analyst

## 📊 Dashboard Preview
- ![Dashboard 1](AQIOverviewDashboard.png)
- ![Dashboard 2](AQIDetailedAnalysis.png)
