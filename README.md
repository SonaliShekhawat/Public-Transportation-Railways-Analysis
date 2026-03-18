# Public Transportation Railways Analysis

## 🚆 Project Overview
This project analyzes public transportation (railways) trip data to uncover key travel patterns, fare insights, and route demand. It uses data sourced from **Kaggle**, cleans it using **Excel / Power Query Editor**, and performs the core analysis inside **Excel** (charts, pivot tables, KPIs).

## 📦 Repository Structure
- `Raw Data/` – Original dataset as downloaded from Kaggle.
- `Clean Data/` – Data after cleaning and transformation (Excel workbook with applied Power Query steps).
- `Result/` – Output artifacts (charts, dashboards, images) generated from the analysis.
- `Description/` – Quick summary of analysis findings and key takeaways.

## 🗃️ Data Source
**Kaggle dataset:** the raw trip data comes from a public Kaggle dataset for railway transportation (downloaded manually and stored in `Raw Data/`).

## 🧹 Data Cleaning (Excel + Power Query)
All data preparation was performed in Excel using Power Query Editor. Typical steps included:
1. Importing the raw dataset (`public_transportation_data Raw data.xlsx`).
2. Removing duplicates and irrelevant columns.
3. Normalizing column names and data types (dates, times, numeric fields).
4. Handling missing values (filtering, filling, or removing as appropriate).
5. Exporting a cleaned dataset (`public_transportation_data.xlsx`) to `Clean Data/` for analysis.

## 📊 Analysis (Excel)
The analysis was completed inside Excel with pivot tables, charts, and summary metrics. Key areas explored include:
- **High-level metrics:** total trips, average fare, and peak travel hour.
- **Route demand:** most popular destinations and busiest routes.
- **Price vs class:** comparing ticket prices across train classes (e.g., Turista vs Preferente).
- **Time patterns:** identifying peak travel hours and travel distribution throughout the day.
- **Fare types:** understanding the distribution of fare categories.

## 🔍 Key Findings (From Dashboard)
- **Total Trips:** 1,000
- **Average Price:** 74.48 (currency not specified in source data)
- **Peak Travel Hour:** 14:00 (2 PM)
- **Top Route / Destination:** Madrid (450 trips)

### Additional insights
- **Most used class:** Turista is the most popular (707 trips) and has a lower average ticket price (72.70) compared to Preferente (102.50).
- **Demand distribution:** Barcelona is the second-busiest destination (327 trips).
- **Travel patterns:** The busiest hour is 14:00, with a secondary peak around 09:00.
- **Fare dominance:** One fare category (likely Promo) dominates the ticket sales.


