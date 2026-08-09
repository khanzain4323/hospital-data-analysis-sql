# Hospital Data Analysis (SQL)

## Overview
This repository contains a comprehensive SQL data analysis project based on hospital administration records. The analysis explores key healthcare metrics such as patient counts, doctor-to-hospital distribution, departmental workloads, length of patient stay, and overall medical expenses.

## Dataset Schema
The project utilizes a table named `hospital` with the following structure:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `sr_no` | SERIAL | Primary Key |
| `Hospital_name` | VARCHAR(50) | Name of the hospital facility |
| `Location` | VARCHAR(50) | City/Location of the facility |
| `Department` | VARCHAR(50) | Medical department|
| `Doctor_count` | INT | Number of doctors available |
| `Patients_count` | INT | Total number of patients admitted |
| `Admission_date` | DATE | Date of patient admission |
| `Discharge_date` | DATE | Date of patient discharge|
| `Medicine_expensives` | NUMERIC(10,2) | Total cost incurred for medicine/treatment|

## Key Analytical Questions Solved
1. **Total Patient Count:** Calculated cumulative patient counts across all locations.
2. **Doctor Allocation:** Measured average doctor availability per hospital.
3. **Top Departments:** Identified top 3 departments with the highest patient volume.
4. **Expense Analysis:** Evaluated facilities with maximum medical expenditure.
5. **Length of Stay:** Computed patient duration of stay and daily cost metrics.
6. **Geographic Distribution:** Aggregated patient volume by city.
7. **Monthly Trends:** Analyzed monthly expenditure trends.

## How to Run the Queries
1. Import `data/Hospital.csv` into your preferred SQL relational database management system (PostgreSQL, SQLite, MySQL, etc.).
2. Run the table creation and analytical scripts located in `scripts/hospital_analysis.sql`.
