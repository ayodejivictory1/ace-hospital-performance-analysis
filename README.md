# ACE Hospital Performance & Financial Analysis

## Overview
This project is a multi-page interactive Power BI dashboard analyzing financial and operational performance for **ACE Hospital** across 3 years (2021–2023). It evaluates transactions, revenue, expenses, profitability, doctor performance by specialty and gender, patient demographics, medical procedures, and hospital locations.

## Data Model & Power Query Preparation
The dataset is structured using a **star-schema data model** consisting of:
- **Fact Table:** `FactTransaction` (230 transactions containing `TransactionID`, `Date`, `RevenueAmount`, `ExpensesAmount`, `DoctorID`, `PatientID`, `ProcedureID`, and `LocationID`)
- **Dimension Tables:** `Dim Doctors Table`, `Dim Patient's Table`, `Dim Procedure's Table`, `Dim Location's Table`, and `Calendar`
- **Measures:** Dedicated `All Measures` table for KPI calculations
- **Cleaning Steps (Power Query):** Removed duplicates, filtered out null dates (`Table.SelectRows(..., each ([Date] <> null))`), and verified 100% valid / 0% error / 0% empty records across the transaction fields.

## Key Headline KPIs
- **Total Transactions:** 230
- **Total Revenue:** 274K
- **Total Expenses:** 189K
- **Total Profit:** 84K
- **Doctors:** 81 (42 Male, 39 Female)
- **Patients:** 86 (47 Female, 39 Male; Average Age: 39.81)
- **Procedures:** 10
- **Locations:** 2 (Los Angeles & New York)

## Report Pages & Key Insights
1. **Overview:** High-level summary of hospital KPIs, revenue/expenses/profit by medical specialty (Dermatologist, Cardiologist, Neurologist, Orthopedic, Ophthalmologist, Pediatrician), and revenue split by doctor gender.
2. **Transaction Analysis:** Tracks 230 transactions across 3 years (2021–2023), showing expenses by day of the week (peaking on Tuesday at 32.4K) and annual revenue trends.
3. **Doctor's Performance Analysis:** Evaluates the 81 doctors across 6 specialties, comparing revenue, expenses, and profit by doctor gender and year.
4. **Patient's Performance Analysis:** Profiles 86 patients (Average Revenue per Patient: 3.18K, Average Profit per Patient: 978.37), gender revenue split (50%/50% at 138K each), and age group distribution.
5. **Procedure and Location Analysis:** Compares location performance (**Los Angeles:** 142K revenue / 44K profit vs. **New York:** 132K revenue / 40K profit), top procedures (including Appendectomy, Cataract Surgery, Dental Cleaning, General Checkup), and profit margin (0.31 overall).

## Tools Used
- Microsoft Power BI (Power Query, Star Schema Data Modeling, DAX Measures, & Multi-Page Interactive Report Design)
-
