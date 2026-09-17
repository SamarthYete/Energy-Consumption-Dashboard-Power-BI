# ⚡ Energy Consumption Dashboard (Power BI)

> Interactive Power BI dashboard for tracking energy utilization, peak load demands, utility cost distribution, and sustainability metrics across multi-facility operations.

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Analytics-DAX-00599C?style=for-the-badge)

---

## 💡 Overview

Energy optimization is critical for reducing operational costs and carbon footprints. This Power BI project provides facility managers and operations teams with real-time tracking of kilowatt-hour (kWh) consumption metrics.

---

## 🏗️ Data Architecture Pipeline

```
+---------------------------+
| Meter Telemetry CSV/DB    |
| (Hourly Reading Logs)     |
+-------------+-------------+
              |
              v
+-------------+-------------+
| Power Query ETL Clean-up  |
| (Pivot, Type Formatting)  |
+-------------+-------------+
              |
              v
+-------------+-------------+
| DAX Analytics Engine      |
| (Rolling Averages & Peak) |
+-------------+-------------+
              |
              v
+-------------+-------------+
| Power BI Executive Report |
+---------------------------+
```

---

## ⭐ Star Schema (Energy & Utilities Data Warehouse)

```
                            +-----------------------------------+
                            |          Dim_Facility             |
                            +-----------------------------------+
                            | FacilityID (PK)                   |
                            | FacilityName                      |
                            | Region                            |
                            | SquareFootage                     |
                            | BuildingType                      |
                            +-----------------+-----------------+
                                              | 1
                                              |
                                              | N
+-----------------------+   +-----------------+-----------------+   +-----------------------+
|  Dim_Calendar         | 1 |         Fact_EnergyUsage          | 1 |  Dim_MeterType        |
+-----------------------+---+-----------------------------------+---+-----------------------+
| DateKey (PK)          | N | ReadingID (PK)                    | N | MeterID (PK)          |
| Date                  |   | DateKey (FK)                      |   | MeterName             |
| MonthName             |   | FacilityID (FK)                   |   | UtilityType (Elec/Gas)|
| Quarter / Year        |   | MeterID (FK)                      |   | Unit_Of_Measure       |
+-----------------------+   | kWh_Consumed (Measure)            |   +-----------------------+
                            | PeakDemand_kW (Measure)           |
                            | UtilityCost_USD (Measure)         |
                            | CarbonEmission_Kg (Measure)       |
                            +-----------------------------------+
```

### Custom DAX Calculations Schema
```dax
Total kWh = SUM(Fact_EnergyUsage[kWh_Consumed])
Peak Demand kW = MAX(Fact_EnergyUsage[PeakDemand_kW])
Avg Daily kWh = AVERAGE(Fact_EnergyUsage[kWh_Consumed])
YoY Consumption Growth % = 
VAR PrevYear = CALCULATE([Total kWh], SAMEPERIODLASTYEAR(Dim_Calendar[Date]))
RETURN DIVIDE([Total kWh] - PrevYear, PrevYear, 0)
```

---

## 🚀 Usage
1. Install [Power BI Desktop](https://powerbi.microsoft.com/).
2. Clone this repository and open `Energy_Consumption_Dashboard.pbix`.
