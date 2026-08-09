# Hospital Data Analysis (SQL)

## Overview
This repository contains a comprehensive SQL data analysis project based on hospital administration records. The analysis explores key healthcare metrics such as patient counts, doctor-to-hospital distribution, departmental workloads, length of patient stay, and overall medical expenses.

## Dataset Schema
The project utilizes a table named `hospital` with the following structure:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `sr_no` | SERIAL | Primary Key |
| `Hospital_name` | VARCHAR(50) | Name of the hospital facility[cite: 1] |
| `Location` | VARCHAR(50) | City/Location of the facility[cite: 1] |
| `Department` | VARCHAR(50) | Medical department[cite: 1] |
| `Doctor_count` | INT | Number of doctors available[cite: 1] |
| `Patients_count` | INT | Total number of patients admitted[cite: 1] |
| `Admission_date` | DATE | Date of patient admission[cite: 1] |
| `Discharge_date` | DATE | Date of patient discharge[cite: 1] |
| `Medicine_expensives` | NUMERIC(10,2) | Total cost incurred for medicine/treatment[cite: 1] |

## Key Analytical Questions Solved
1. **Total Patient Count:** Calculated cumulative patient counts across all locations[cite: 1].
2. **Doctor Allocation:** Measured average doctor availability per hospital[cite: 1].
3. **Top Departments:** Identified top 3 departments with the highest patient volume[cite: 1].
4. **Expense Analysis:** Evaluated facilities with maximum medical expenditure[cite: 1].
5. **Length of Stay:** Computed patient duration of stay and daily cost metrics[cite: 1].
6. **Geographic Distribution:** Aggregated patient volume by city[cite: 1].
7. **Monthly Trends:** Analyzed monthly expenditure trends[cite: 1].

## How to Run the Queries
1. Import `data/Hospital.csv` into your preferred SQL relational database management system (PostgreSQL, SQLite, MySQL, etc.)[cite: 1].
2. Run the table creation and analytical scripts located in `scripts/hospital_analysis.sql`[cite: 1].
