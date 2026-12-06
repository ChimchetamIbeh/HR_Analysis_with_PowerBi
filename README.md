# HR Analytics Dashboard | AdventureWorks

An interactive, four-page Power BI report exploring workforce demographics, department structure, employee compensation and sales performance using the AdventureWorks sample database. This project was completed as my AltSchool Africa Data Analysis capstone project.

## Dashboard Preview

### 1. Workforce Overview
![Workforce Overview](https://github.com/ChimchetamIbeh/HR_Analysis_with_PowerBi/blob/0eb6f71ced653fbc55c8dbf63777d25ff237687ecb5af284948aa83d9a5f1525/Workforce_Overview.png)

Highlights include 290 employees across 16 departments, an average workforce age of 47, gender distribution, age bands and workforce growth over time.

### 2. Department Analysis
![Department Analysis](https://github.com/ChimchetamIbeh/HR_Analysis_with_PowerBi/blob/0eb6f71ced653fbc55c8dbf63777d25ff237687ecb5af284948aa83d9a5f1525/Department_Analysis.png)

Explores employee headcount by department, average tenure, shift distribution, gender by department and leave hours.

### 3. Pay & Compensation
![Pay and Compensation](https://github.com/ChimchetamIbeh/HR_Analysis_with_PowerBi/blob/0eb6f71ced653fbc55c8dbf63777d25ff237687ecb5af284948aa83d9a5f1525/Pay_and_Compensation.png)

Examines average pay rate, hourly versus salaried employees, top earners, pay rates by department and pay patterns by tenure.

### 4. Sales Performance
![Sales Performance](https://github.com/ChimchetamIbeh/HR_Analysis_with_PowerBi/blob/0eb6f71ced653fbc55c8dbf63777d25ff237687ecb5af284948aa83d9a5f1525/Sales_Performance.png)

Provides supporting business context through sales revenue trends, territory performance and salesperson contribution.

## Tools & Technologies

- **Microsoft Power BI Desktop** — report development, data modelling and visualisation
- **Power Query** — data cleaning and transformation
- **DAX** — calculated measures and analytical metrics
- **AdventureWorks sample database** — source data

## Data Preparation & Methodology

1. Imported nine relevant tables: `HR.Employee`, `HR.Department`, `HR.EmployeePayHistory`, `HR.Shift`, `HR.EmployeeDepartmentHistory`, `SalesOrderHeader`, `SalesPerson`, `SalesTerritory` and `Person.Person`.
2. Removed irrelevant columns and corrected text values such as `NULL` in the middle-name field using Power Query conditional logic.
3. Standardised gender and marital-status values.
4. Created analytical fields including age, tenure in years, full name, hire year and age group.
5. Filtered employee department history to current assignments and filtered person records to the employee and salesperson types required for the analysis.
6. Created relationships across the nine tables to support analysis across employee, department, shift, pay and sales information.
7. Developed DAX measures for workforce, tenure, leave, compensation and sales metrics.

## Selected DAX Measures

- Average Workforce Age
- Average Pay Rate
- Average Sales per Representative
- Cumulative Employees
- Total Departments
- Total Employees
- Total Hourly Employees
- Total Leave Hours
- Total Pay Cost
- Total Salaried Employees
- Total Sales Revenue
- Yearly Revenue

## Key Findings

- **Workforce size:** 290 employees across 16 departments.
- **Age profile:** Average workforce age was 47, with the largest groups concentrated in the 35–44 and 45–54 age ranges.
- **Gender representation:** 206 employees (71.03%) were male and 84 (28.97%) were female.
- **Department and tenure:** Production was the largest department, and average employee tenure was approximately 16.7 years.
- **Shift distribution:** The Day shift accounted for the largest share of employees (approximately 61%).
- **Leave patterns:** Shipping and Receiving and Facilities and Maintenance showed comparatively high average combined sick and vacation leave.
- **Employment type:** 238 employees (82.07%) were hourly, while 52 (17.93%) were salaried.
- **Sales context:** Historical sales revenue attributed to salespeople totalled approximately $109.85 million. The top 10 salespeople contributed approximately $95.35 million, indicating potential key-person dependency.

## Recommendations

- Develop succession planning and mentorship programmes to support knowledge transfer.
- Review recruitment and retention practices to improve gender representation.
- Investigate workload, working conditions and leave patterns in departments with higher leave levels.
- Review shift allocation against operational demand.
- Conduct a compensation and pay-equity review across departments and tenure levels.
- Create clear progression pathways for high-performing hourly employees.
- Reduce dependence on a small number of sales representatives through account-sharing and client relationship processes.
- Investigate the apparent decline in 2014 sales, taking the incomplete reporting period into account.

## Assumptions & Limitations

- The analysis uses the AdventureWorks sample database and reflects the fields and records available in that dataset.
- `SalariedFlag` values were interpreted as 1 = salaried and 0 = hourly.
- `CurrentFlag` values were interpreted as 1 = active and 0 = inactive.
- `PersonType` values `EM` and `SP` were interpreted as Employee and Salesperson.
- Tenure was calculated from hire date to June 2026.
- The 2014 sales period is partial and should not be compared directly with complete annual periods.
- Sales analysis is included as supporting business context; the main focus of the project is workforce and HR analytics.

## Files in This Repository

- `HR_Analytics_Dashboard.pbix` — interactive Power BI report file.
- `Screenshots/` — preview images of the four report pages.

## How to View the Project

1. Download `HR_Analytics_Dashboard.pbix`.
2. Open it using **Power BI Desktop**.
3. Use the page tabs and available filters to explore the report.

## Author

**Chimchetam Christabel Ibeh**  
AltSchool Africa — Diploma in Data Analysis  
[GitHub](https://github.com/ChimchetamIbeh/) · [LinkedIn](https://www.linkedin.com/in/ibeh-chimchetam/)
