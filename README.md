# Hospital_Data_Dashboard---Power-BI
# Hospital Data Analysis Dashboard (Power BI)

An interactive Power BI dashboard designed to track hospital operations, patient volume, department performance, and medical expenses across locations.

## 📌 Project Overview
This project transforms raw hospital records into an executive-level dashboard. It helps identify high-demand departments, monitor monthly patient trends, evaluate doctor-to-patient load, and track total medical expenses against patient targets.

## 📊 Dataset Summary
The dashboard is built using the `Hospital_Data` table, which includes the following key columns:
- **Hospital Name** – Name of the healthcare facility
- **Location** – City/area where the hospital is situated
- **Department** – Medical department (e.g., Cardiology, Neurology, etc.)
- **Admission Date / Discharge Date** – Dates used for time-series and length-of-stay analysis
- **Patients Count** – Number of patients admitted
- **Doctors Count** – Number of doctors assigned
- **Medical Expense** – Total billing/expense amount
- **Discount** – Discount applied to medical bills

## 📈 Key Metrics & KPIs
- **Total Medical Expenses** – Sum of `Medical Expense` across all hospitals and departments (e.g., `2.72M`).
- **Total Patients Count** – Overall patient volume tracked across time and departments.
- **Total Doctors Count** – Total medical staff available.
- **Target Patients (DAX Measure):**
  ```dax
  Target Patients = SUM(Hospital_Data[Patients Count]) * 1.1




  🗂️ Dashboard VisualsThe report is structured as a single-page interactive dashboard (with 8 visuals):   Top KPI & Summary Cards: Total Medical Expenses, Total Patients, Total Doctors, and Patient KPI vs. Target.Patients Count by Department: Column chart highlighting the busiest departments.Medical Expenses by Location: Breakdown of healthcare expenses across different locations.Hospital Data Matrix: Detailed tabular view comparing hospitals, expenses, discounts, and patient counts.Patients Count by Month: Trend visual showing monthly admission patterns.🛠️ Tools & TechnologiesMicrosoft Power BI Desktop (Data modeling, DAX measures, and report design)Theme: Fluent2 Base Theme with Divergent built-in theme styling   🚀 How to UseDownload the .pbix file from this repository.Open it in Power BI Desktop.Use the interactive visuals and filters to slice the data by department, location, hospital, or month.👤 AuthorMohit RaoAspiring Data Analyst | Excel • SQL • Python • Power BI • Tableau
