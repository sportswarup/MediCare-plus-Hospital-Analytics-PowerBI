# 🏥 MediCare Plus Hospital Analytics | Power BI

An end-to-end Power BI project analyzing hospital operations, revenue, clinical KPIs, and payer mix for **MediCare Plus Health Network**. It covers data cleaning in Power Query, a star schema data model, 30+ DAX measures, and 4 role-based interactive dashboards.

## 📌 Project Overview
Hospital management needs a clear view of revenue, patient volume, care quality, and doctor performance. This project turns raw hospital data into dashboards that help executives, finance teams, and associates track performance and make decisions.

## 🎯 Business Questions Answered
- How are revenue and patient encounters trending over time (YoY, MTD, QTD, YTD)?
- Which hospitals, departments, and doctors drive the most revenue?
- What is the average length of stay, readmission rate, and patient satisfaction?
- How does revenue split between Insurance, Cash, and Government schemes?

## 📊 Dashboards
| Dashboard | Purpose |
|---|---|
| **Executive** | High-level KPIs: revenue, encounters, patients, satisfaction |
| **Financial** | Revenue trends, payer mix, revenue per encounter and per patient |
| **Associate** | Doctor and department performance, rankings, procedures |
| **[4th dashboard name]** | [one-line purpose] |

## 🛠️ Tools & Technologies
- **Power BI Desktop**: visualization and data modeling
- **Power Query (M)**: data cleaning and transformation
- **DAX**: measures and time intelligence
- **CSV**: 7 source files

## 🧹 Data Cleaning (Power Query)
- Removed **150 duplicate** encounter records
- Fixed negative values in length of stay
- Handled revenue outliers
- Handled null values in satisfaction scores
- Standardized text casing (e.g., encounter type) and trimmed spaces
- Set correct data types across all tables

## 🧱 Data Model
Star schema with **Fact_Encounters** (one row per encounter) connected to 6 dimension tables:
`Dim_Date` · `Dim_Patient` · `Dim_Doctor` · `Dim_Hospital` · `Dim_Department` · `Dim_Payer`

All relationships are one-to-many with single-direction filtering. `Dim_Date` is marked as the date table.

## 🧮 DAX Measures (30+)
- **Base:** Total Encounters, Gross Revenue, Patients, Doctors, Procedures, Avg Length of Stay, Avg Satisfaction
- **Revenue analytics:** Revenue LY, YoY %, MTD, QTD, YTD, 3-Month Moving Average, Revenue per Encounter/Patient
- **Clinical KPIs:** Readmission Rate, IPD/OPD/Emergency Encounters, IPD Share %, ALOS (IPD only)
- **Payer mix:** Insurance, Cash, and Government Share %
- **Advanced:** Doctor ranking (RANKX), Top 10 doctors (TOPN), dynamic titles, conditional formatting (KPI colors, satisfaction bands)


## 📁 Repository Structure
```
├── data/            # Source CSV files
├── powerbi/         # .pbix file
├── images/          # Dashboard screenshots
└── README.md
```

## ▶️ How to Use
1. Clone this repository
2. Open the `.pbix` file in Power BI Desktop
3. If prompted, update the data source path to the `data/` folder
4. Refresh and explore the dashboards

## 👤 Author
**Swarup Sandesh Jadhav**
[LinkedIn](https://linkedin.com/in/Swarup-Jadhav) | [GitHub](https://github.com/sportswarup)

## 📝 Note
The dataset used in this project is synthetic and was created for learning and portfolio purposes.
