# 🚗 Uber Trip Analysis Dashboard — Power BI

<div align="center">

![Overview Dashboard](Overview%20dachbord.png)

[![Power BI](https://img.shields.io/badge/Built%20with-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Total Trips](https://img.shields.io/badge/Total%20Trips-104K-0078D4?style=for-the-badge)](.)
[![Revenue](https://img.shields.io/badge/Total%20Revenue-%241.6M-28A745?style=for-the-badge)](.)
[![Avg Fare](https://img.shields.io/badge/Avg%20Fare-%2415-FF6B35?style=for-the-badge)](.)

> **A 3-page interactive Uber trip analytics dashboard** uncovering ride patterns, revenue drivers, peak demand windows, and location hotspots across 104,000 trips — built to help operations and strategy teams make smarter decisions.

</div>

---

## 📊 Dashboard Previews

| Overview | Time Analysis | Trip Details |
|----------|---------------|--------------|
| ![Overview](Overview%20dachbord.png) | ![Time Analysis](Time%20Analysis%20dachbord.png) | ![Details](Details%20dachbord.png) |
| KPIs, payment methods & top locations | Hourly trends & weekday heatmap | Drill-through individual trip records |

---

## 🔍 Project Overview

Uber generates millions of data points every day — but raw trip logs alone tell you nothing. This dashboard was built to transform trip-level data into operational intelligence, answering the questions that actually matter for a ride-hailing business:

When are riders most active? Where do they go? What are they paying with? And which car types are pulling the most revenue?

### 🎯 Business Questions Answered
- What are our total trips, revenue, and average fare performance?
- When is peak demand — by hour, day, and day/night split?
- Which pickup and drop-off locations drive the most volume?
- How does car type affect revenue and trip frequency?
- What payment methods do riders prefer?

---

## 📈 Key Metrics Summary

| Metric | Value |
|---|---|
| 🚗 **Total Trips** | 104,000 |
| 💰 **Total Revenue** | $1.6M |
| 💵 **Average Trip Fare** | $15 |
| 📍 **Average Trip Distance** | 3 Miles |
| ⏱️ **Average Trip Duration** | 16 Minutes |
| 💳 **Top Payment Method** | Uber Pay (67%) |
| 🏆 **Most Used Car Type** | UberX |
| 📌 **Top Pickup Location** | Penn Station / Madison Sq West |
| 📌 **Top Drop-off Location** | Upper East Side North |

---

## 🗂️ Dashboard Pages Breakdown

### 📄 Page 1 — Overview Analysis
The command center for the entire operation:

```
💰 Revenue Breakdown
────────────────────────────────────
Uber Pay      →   67%   🥇 Dominant
Cash          →   ~20%
Other Methods →   ~13%
```

```
🌙 Day vs Night Trips
────────────────────────────────────
Daytime Trips   →  Higher volume
Night Trips     →  Longer distances, higher fares
```

- **Top Pickup Hotspot:** Penn Station / Madison Sq West — the single busiest origin point
- **Top Drop-off Hotspot:** Upper East Side North — premium residential destination
- **Car Type Breakdown:** UberX dominates volume; premium tiers contribute higher per-trip revenue

---

### 📄 Page 2 — Time Analysis
Uncovering exactly when demand spikes and when it drops:

```
⏰ Peak Demand by Hour
────────────────────────────────────
Morning Rush   (7–9 AM)    →  🟡 Moderate
Midday         (12–2 PM)   →  🟢 Steady
Evening Rush   (3–6 PM)    →  🔴 PEAK DEMAND
Late Night     (9 PM+)     →  🟡 Weekend spike
```

```
📅 Busiest Days of the Week
────────────────────────────────────
Saturday   →  62K trips   🔴 PEAK
Sunday     →  62K trips   🔴 PEAK
Weekdays   →  Gradual decline toward Friday
```

**Heatmap Insight:** The strongest demand window is **weekday evenings (3–6 PM)** — the classic commuter rush. Weekends show sustained high volume throughout the day, not just evenings.

---

### 📄 Page 3 — Trip Details
A full drill-through page for deep operational analysis:

Every individual trip record is accessible with:
- Trip ID, Pickup & Drop-off locations
- Trip distance, fare amount, duration
- Payment type & car type used
- Filterable by city, car type, or date range

**Use case:** Identifying fare outliers, validating data accuracy, and investigating specific route performance.

---

## 💡 Key Insights & Recommendations

**1. 🕒 Staff for the 3–6 PM Window**
Evening rush is peak demand by a wide margin. Driver availability and surge pricing strategy should be optimized specifically for this window, especially on weekdays.

**2. 📅 Weekends Are a Goldmine**
Saturday and Sunday each hit 62K trips — the highest of any day. Weekend-specific promotions or loyalty incentives could push this even higher.

**3. 💳 Uber Pay is King (67%)**
With two-thirds of riders paying through Uber Pay, in-app payment experience is critical. Any friction in this flow directly impacts the majority of revenue.

**4. 📍 Penn Station = Highest Priority Zone**
Penn Station / Madison Sq West is the #1 pickup location. Driver positioning strategy, real-time allocation, and wait time reduction here will have outsized impact on customer satisfaction.

**5. 🚘 UberX Carries the Volume**
UberX is the dominant car type. While premium tiers earn more per trip, volume growth strategies should remain UberX-focused to maximize total revenue.

**6. 🌙 Night Trips = Higher Value Per Ride**
Night trips tend to cover longer distances and carry higher fares. A targeted campaign to grow night-time ride frequency could significantly boost average revenue per trip.

---

## 🛠️ Technical Stack

```
📁 Project Structure
├── 📊 new project.pbix                # Main Power BI file (3 pages)
├── 📂 Uber Trip Details.xlsx          # Raw trip data source
├── 📂 Location Table.xlsx             # Location reference table
├── 🖼️ Overview dachbord.png           # Page 1 screenshot
├── 🖼️ Time Analysis dachbord.png      # Page 2 screenshot
├── 🖼️ Details dachbord.png            # Page 3 screenshot
└── 📖 README.md
```

### Tools & Technologies
- **Power BI Desktop** — 3-page interactive dashboard
- **DAX** — KPI calculations and dynamic measures
- **Power Query** — Data cleaning and transformation
- **Excel** — Source data (trip details + location table)

---

## ⚙️ Key DAX Measures Used

```dax
-- Total Revenue
Total Revenue =
SUM(UberTrips[Fare Amount])

-- Average Trip Duration (Minutes)
Avg Trip Duration =
AVERAGE(UberTrips[Duration_Minutes])

-- Peak Hour Flag
Is Peak Hour =
IF(
    HOUR(UberTrips[Pickup Time]) >= 15 &&
    HOUR(UberTrips[Pickup Time]) <= 18,
    "Peak", "Off-Peak"
)

-- Day vs Night Classification
Day Night =
IF(
    HOUR(UberTrips[Pickup Time]) >= 6 &&
    HOUR(UberTrips[Pickup Time]) < 20,
    "Day", "Night"
)

-- Revenue by Car Type
Revenue by Car Type =
CALCULATE([Total Revenue], ALLEXCEPT(UberTrips, UberTrips[Car Type]))
```

---

## 🚀 How to Use

1. **Clone this repository**
   ```bash
   git clone https://github.com/mostafarabee742-create/-Uber-Trip-Analysis-Dashboard-Power-BI-Project-.git
   ```

2. **Open the dashboard**
   - Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
   - Open `new project.pbix`

3. **Explore the data**
   - **Page 1 — Overview:** Get the high-level picture of trips, revenue, and locations
   - **Page 2 — Time Analysis:** Use the heatmap to spot demand patterns by hour and day
   - **Page 3 — Details:** Filter by car type, city, or date to drill into specific records

4. **Connect your own data** *(optional)*
   - Go to `Transform Data > Data Source Settings`
   - Replace `Uber Trip Details.xlsx` with your own trip dataset following the same schema

---

## 🎓 Skills Demonstrated

- **Data Visualization** — Multi-page dashboard design with drill-through functionality
- **Time Intelligence** — Hourly, daily, and day/night trend analysis
- **Geospatial Analysis** — Location-based pickup and drop-off hotspot identification
- **DAX** — Dynamic KPIs, time-based segmentation, revenue measures
- **Power Query** — Data cleaning, type casting, and table merging
- **Business Intelligence** — Translating trip data into operational strategy

---

## 📬 Contact

**Author:** Mostafa Rabee
**Role:** Data Analyst
**LinkedIn:** [linkedin.com/in/mostafa-rabee74](https://www.linkedin.com/in/mostafa-rabee74)
**Email:** [mostafarabee742@gmail.com](mailto:mostafarabee742@gmail.com)
**GitHub:** [github.com/mostafarabee742-create](https://github.com/mostafarabee742-create)

---

<div align="center">

⭐ **If you found this project useful, please give it a star!** ⭐

*Built with ❤️ by Mostafa Rabee | Data Analyst*
*Turning 104,000 Trips into Operational Intelligence*

</div>
