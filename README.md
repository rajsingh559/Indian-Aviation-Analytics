# ✈️ Indian Aviation Analytics Dashboard

An interactive data analytics project built using **Tableau Public** to explore India's domestic aviation industry through passenger traffic, airline performance, route analysis, operational efficiency, and reliability.

## 📊 Project Overview

The Indian Aviation Analytics Dashboard provides insights into India's domestic aviation sector using data visualization and analytical techniques.

The project focuses on understanding passenger demand, comparing airline performance, identifying busy domestic routes, and analyzing operational metrics.

The project includes:
- 16 Analytical Worksheets
- 4 KPI Worksheets
- 3 Interactive Dashboards
- Multiple aviation datasets from DGCA and Rajya Sabha reports

## 🎯 Project Objectives

- Analyze domestic passenger traffic across Indian airlines.
- Identify the busiest domestic city routes.
- Compare passenger traffic and airline market share.
- Analyze passenger load factors across airlines.
- Evaluate airline cancellations and on-time performance.
- Explore aircraft utilization and aircraft kilometres.
- Visualize passenger traffic distribution across Indian cities.
- Present aviation insights through interactive dashboards.

## 🖥️ Interactive Dashboards

### 1. Indian Aviation Overview

[View Dashboard 1 – Indian Aviation Overview](https://public.tableau.com/app/profile/raj.singh4693/viz/IndianAviationAnalyticsDashboard/1_01-IndianAviationOverview?publish=yes)

**Key Highlights:**
- Total passenger traffic
- Unique airlines in the dataset
- Total unique city routes
- Average passenger load factor
- Monthly passenger traffic trends
- Top 10 busiest city routes
- Passenger traffic by city
- Airline performance comparison

### 2. Detailed Airline & Route Analysis

[View Dashboard 2 – Detailed Airline & Route Analysis](https://public.tableau.com/app/profile/raj.singh4693/viz/IndianAviationAnalyticsDashboard/02-DetailedAirlineRouteAnalysis?publish=yes)

**Key Highlights:**
- Airline-wise passenger traffic
- Airline passenger traffic share
- Top 10 busiest domestic routes
- Passenger traffic distribution across cities
- Airline on-time performance
- Airline cancellation analysis
- Aircraft utilization

### 3. Aviation Trends & Operational Efficiency

[View Dashboard 3 – Aviation Trends & Operational Efficiency](https://public.tableau.com/app/profile/raj.singh4693/viz/IndianAviationAnalyticsDashboard/03-AviationTrendsOperationalInsights?publish=yes)

**Key Highlights:**
- Passenger load factor by airline
- Airline reliability comparison
- Monthly passenger traffic trends
- Average passenger load factor
- Average aircraft utilization
- Total aircraft kilometres

## 📈 Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Passengers | 1,459.8 Million |
| Unique Airlines in Dataset | 28 |
| Unique City Routes | 2,131 |
| Average Passenger Load Factor | 70.02 |

*Note: The unique airline count includes historical airline names present in the dataset and does not represent only currently operating airlines.*

## 🧹 Data Collection & Preparation

The project uses aviation datasets and information extracted from DGCA and Rajya Sabha reports.

Data preparation activities included:

- Collecting aviation datasets in CSV and PDF formats.
- Extracting relevant information from aviation reports.
- Cleaning airline and city-route datasets.
- Preparing separate datasets for passenger traffic, cancellations, on-time performance, and passenger load factor.
- Removing aggregate records where necessary to avoid double counting.
- Organizing datasets for Tableau analysis and visualization.

## 📂 Dataset Description

| Dataset | Description |
|---|---|
| `carrier.csv` | Airline information |
| `city.csv` | City information |
| `carrier_scheduled_domestic_clean.csv` | Cleaned scheduled domestic airline data |
| `city_routes_clean.csv` | Cleaned domestic city-route data |
| `dgca_otp_dec_2025.csv` | December 2025 on-time performance |
| `dgca_cancellations_dec_2025.csv` | December 2025 airline cancellations |
| `dgca_passenger_load_factor_2025.csv` | Passenger load factor data |
| `dgca_airline_monthly_2025.csv` | Monthly airline statistics |
| `rajya_sabha_monthly_passengers_2024_25.csv` | Monthly passenger statistics from Rajya Sabha report |

## 📊 Analytical Worksheets

The project contains 16 analytical worksheets covering:

1. Total Passengers by Airline
2. Monthly Passenger Trend
3. Passenger Load Factor by Airline
4. Airline Cancellation Analysis
5. Airline On-Time Performance Comparison
6. Top 10 Busiest City Routes in India
7. Passenger Traffic by City
8. Passenger Traffic Comparison by Airline
9. Airline-wise Passenger Traffic Share (%)
10. Airline Reliability Comparison
11. Airline On-Time Performance – December 2025
12. Airport Coverage by Airline
13. Monthly Passenger Traffic Trend
14. Average Passenger Load Factor by Airline
15. Average Aircraft Utilization by Airline
16. Total Aircraft Kilometres by Airline

Additionally, 4 KPI worksheets were created for the dashboard overview.

## 🛠️ Tools & Technologies

- **Tableau Public:** Interactive dashboards and data visualization
- **CSV / Excel:** Dataset storage and preparation
- **Python / Pandas:** Data cleaning and preparation
- **PDF Reports:** DGCA and Rajya Sabha data sources

## 🔍 Important Data Limitations

- On-time performance data represents a December 2025 snapshot covering six metro airports and five airlines.
- Cancellation data represents a December 2025 snapshot.
- Historical airline names may appear in the passenger dataset.
- Dataset coverage varies across different aviation metrics.
- Passenger load factor values and calculations should be interpreted according to their respective source datasets.

## 📁 Project Structure

```text
Indian-Aviation-Analytics/
│
├── README.md
│
├── Indian_Aviation_Analytics_Dashboard_03.twbx
├── Indian_Aviation_Analytics_2nd.twbx
├── Indian Aviation Analytics Dashboard.twbx
│
├── DGCA_Report.pdf
├── Rajya_Sabha_Report.pdf
│
├── carrier.csv
├── city.csv
├── carrier_scheduled_domestic_clean.csv
├── city_routes_clean.csv
│
├── dgca_otp_dec_2025.csv
├── dgca_cancellations_dec_2025.csv
├── dgca_passenger_load_factor_2025.csv
├── dgca_airline_monthly_2025.csv
├── rajya_sabha_monthly_passengers_2024_25.csv
│
├── indian_airlines_pdf_extracted_datasets.zip
└── PDF_extraction_notes.txt
```

## 🚀 How to Explore the Project

1. Open any of the three Tableau Public dashboard links.
2. Explore the interactive charts and visualizations.
3. Use airline filters to compare different airlines.
4. Analyze passenger traffic, routes, and operational performance.
5. Explore the different dashboard sections for aviation insights.

## 👨‍💻 Author

**Raj Singh**

GitHub: [raj singh559](https://github.com/rajsingh559)

Project Repository: [Indian Aviation Analytics](https://github.com/rajsingh559/Indian-Aviation-Analytics)

---

⭐ If you find this project useful, consider giving this repository a star!
